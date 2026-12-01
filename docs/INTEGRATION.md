# Adding NotiHelper support to your app

NotiHelper is an optional companion for J2ME apps on the Nokia E51 / S60 3rd
FP1. The phone's Java runtime has neither Nokia soft notifications nor Pigler,
so the app sends a title and a text over a local socket and the native process
turns them into a system note plus an Inbox entry.

Your app must keep working when NotiHelper is not installed: treat a failed
connection as "no system notifications" and keep whatever in-app indicator you
already have.

Contents:

1. [What you need](#what-you-need)
2. [Protocol in one paragraph](#protocol-in-one-paragraph)
3. [Java client](#java-client)
4. [Wiring it into the app](#wiring-it-into-the-app)
5. [Testing](#testing)
6. [Troubleshooting](#troubleshooting)
7. [Rules of thumb](#rules-of-thumb)

The exact byte layout and limits are in [PROTOCOL.md](PROTOCOL.md).

## What you need

* MIDP 2.0 / CLDC 1.1 (the E51 runtime).
* Socket permission in the JAD **and** the manifest:

  ```
  MIDlet-Permissions: javax.microedition.io.Connector.socket
  ```

  If you prefer the user to be asked at first use, use
  `MIDlet-Permissions-Opt` instead. Without either, `Connector.open` throws
  `SecurityException` and the Settings screen should say so rather than
  "NotiHelper not installed".
* NotiHelper installed and started once on the phone (its icon must show the
  running spinner). Installation and the Open4All requirement are covered in
  the main [README](../README.md#install).
* No extra library. The client is one class and uses only CLDC APIs.

## Protocol in one paragraph

Open `socket://127.0.0.1:4711`, write `writeUTF(title)` then
`writeUTF(text)`, read one byte. `1` means accepted; `0` or an exception means
the notification was not delivered. Retry `socket://localhost:4711` if the
first address fails, because some S60 Java stacks route loopback through the
selected access point. Close everything in `finally`. The full wire format is
in [PROTOCOL.md](PROTOCOL.md).

## Java client

Drop this in your source tree. It is deliberately CLDC-safe: it does not
reference `DataOutputStream`/`DataInputStream`, because those drag
`java.io.FilterOutputStream`/`FilterInputStream` (J2SE-only) into some CLDC API
checks. It writes Java modified UTF-8 itself, trims by encoded byte count and
caps the reply wait so a wedged bridge cannot freeze the caller.

```java
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import javax.microedition.io.Connector;
import javax.microedition.io.SocketConnection;

/**
 * Client for the native NotiHelper bridge (resymbian/NotiHelper).
 * One connection per notification; safe to call from a background thread.
 */
public final class NotiHelperClient {

    private static final String[] URLS = {
        "socket://127.0.0.1:4711",
        "socket://localhost:4711"
    };

    // Wire cap is 8192 bytes per field. Stay well below it.
    private static final int MAX_TITLE_BYTES = 256;
    private static final int MAX_TEXT_BYTES = 1536;
    private static final int REPLY_TIMEOUT_MS = 25000;

    /** Last failure, for a Settings/status dialog. Null after a success. */
    public static String lastError;

    private NotiHelperClient() {}

    /** @return true when the bridge accepted the notification. */
    public static synchronized boolean post(String title, String text) {
        if (title == null) title = "MyApp";
        if (text == null) text = "";
        lastError = null;

        for (int i = 0; i < URLS.length; i++) {
            if (postTo(URLS[i], title, text)) return true;
            // A refused note means the socket worked; the other alias will not help.
            if (lastError != null && lastError.indexOf("refused") >= 0) break;
        }
        if (lastError == null) lastError = "no notification bridge";
        return false;
    }

    private static boolean postTo(String url, String title, String text) {
        SocketConnection connection = null;
        OutputStream out = null;
        InputStream in = null;

        try {
            connection = (SocketConnection) Connector.open(url,
                    Connector.READ_WRITE, true);
            out = connection.openOutputStream();
            writeUtf(out, trimUtf(title, MAX_TITLE_BYTES));
            writeUtf(out, trimUtf(text, MAX_TEXT_BYTES));
            out.flush();

            in = connection.openInputStream();
            final SocketConnection conn = connection;
            final boolean[] done = new boolean[1];
            Thread watchdog = new Thread(new Runnable() {
                public void run() {
                    try {
                        Thread.sleep(REPLY_TIMEOUT_MS);
                        if (!done[0] && conn != null) conn.close();
                    } catch (Throwable ignored) {}
                }
            });
            watchdog.start();

            int reply = in.read();
            done[0] = true;

            if (reply != 1) {
                lastError = "the bridge refused the note";
                return false;
            }
            return true;
        } catch (Throwable t) {
            // Keep the exact reason: SecurityException means a missing JAD
            // permission, not a missing bridge.
            lastError = t.toString();
            return false;
        } finally {
            closeQuietly(in);
            closeQuietly(out);
            if (connection != null) {
                try { connection.close(); } catch (Throwable ignored) {}
            }
        }
    }

    private static void closeQuietly(Object stream) {
        if (stream == null) return;
        try {
            if (stream instanceof InputStream) ((InputStream) stream).close();
            else if (stream instanceof OutputStream) ((OutputStream) stream).close();
        } catch (Throwable ignored) {}
    }

    /** Java modified UTF-8 with a two-byte big-endian length prefix. */
    private static void writeUtf(OutputStream out, String value)
            throws IOException {
        byte[] body = new byte[value.length() * 3];
        int at = 0;
        for (int i = 0; i < value.length(); i++) {
            at = appendUtf(body, at, value.charAt(i));
        }
        out.write((at >> 8) & 0xFF);
        out.write(at & 0xFF);
        out.write(body, 0, at);
    }

    private static int appendUtf(byte[] body, int at, char c) {
        if (c >= 1 && c < 0x80) {
            body[at++] = (byte) c;
        } else if (c < 0x800) {
            body[at++] = (byte) (0xC0 | ((c >> 6) & 0x1F));
            body[at++] = (byte) (0x80 | (c & 0x3F));
        } else {
            body[at++] = (byte) (0xE0 | ((c >> 12) & 0x0F));
            body[at++] = (byte) (0x80 | ((c >> 6) & 0x3F));
            body[at++] = (byte) (0x80 | (c & 0x3F));
        }
        return at;
    }

    private static int utfBytes(char c) {
        return (c >= 1 && c < 0x80) ? 1 : (c < 0x800 ? 2 : 3);
    }

    /** Fold newlines and cut on an encoded-byte boundary, not a char count. */
    private static String trimUtf(String value, int maxBytes) {
        if (value == null) return "";
        StringBuffer folded = new StringBuffer(value.length());
        for (int i = 0; i < value.length(); i++) {
            char c = value.charAt(i);
            folded.append(c == '\n' || c == '\r' ? ' ' : c);
        }

        int budget = maxBytes - 3; // room for the ellipsis, worst case
        int used = 0;
        for (int i = 0; i < folded.length(); i++) {
            used += utfBytes(folded.charAt(i));
            if (used > budget) {
                return folded.substring(0, i) + "...";
            }
        }
        return folded.toString();
    }
}
```

If your target accepts `DataOutputStream`, replacing the two `writeUtf` calls
with `new DataOutputStream(out).writeUTF(...)` is equivalent. The class above
works both ways and avoids the extra object.

## Wiring it into the app

Call `post` from a **worker thread**, never from the command handler or the
paint thread. A socket connect on a dead bridge waits for the OS timeout and
would freeze the UI.

A practical pattern:

```java
// Background poller, after new messages have been collected.
if (notificationsEnabled && hasNewMessages()) {
    String title = unreadChatName;       // e.g. "Ana" or "Discord"
    String text  = firstLineOfPreview;   // e.g. "3 new messages"
    boolean sent = NotiHelperClient.post(title, text);
    if (!sent) {
        // Not fatal: keep the in-app badge. Optionally show an alert once.
        System.out.println("NotiHelper: " + NotiHelperClient.lastError);
    }
}
```

Guidance:

* **One notification per batch**, not one per message. The reference clients
  collect the new messages for a poll and post one summary, which keeps the
  Inbox readable and the note from flickering.
* **Filter before posting.** Muting belongs to your app, not to NotiHelper.
  Discofi and ResyGram keep a muted-chat/server set and never call `post` for
  those conversations. NotiHelper has no idea what a chat or a server is.
* **Do not require the bridge.** If `post` returns false, the app must keep its
  own unread indicators working. Show `lastError` in a diagnostics/Settings
  screen, not as a modal on every poll.
* **Do not post the same text repeatedly.** If the poll runs every minute and
  nothing changed, there is nothing to notify.
* **Keep the title short.** The note uses the first 32 characters; the Inbox
  sender shows the full title. A chat name is a good title; the app name works
  when there is no chat.
* **The user can stop it** by closing NotiHelper (task manager or reboot). There
  is no way for the app to restart it. Treat `-34` (`KErrCouldNotConnect`) as
  "bridge not running", not as a bug.

## Testing

1. Install NotiHelper, open it once from the menu and confirm the
   `NotiHelper: Started` note. Its task icon must show the running spinner.
2. On the phone, use your app's own "Send test notification" action if it has
   one. The reference clients have it in Settings → Notifications.
3. The note appears over the current screen and the same text appears in
   **Messaging → Inbox** as an unread entry.
4. If nothing appears, pull `C:\Data\NotiHelper.log` (Open4All) and read the
   last lines. `listening` means the port is open; `accept` means a client
   connected; `reply=1` means the bridge accepted the request.

From a development machine with the phone reachable (USB port forwarding or a
local test build), the Python snippet in [PROTOCOL.md](PROTOCOL.md) is the
quickest way to isolate client vs. bridge.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `SecurityException` in `lastError` | JAD/manifest lacks `javax.microedition.io.Connector.socket`. |
| `-34` / `Connection refused` on both URLs | NotiHelper is not running. Open its icon; check the spinner. |
| Connection succeeds, reply is `0` | Field too long or malformed UTF-8. Trim by encoded bytes. |
| Reply is `1`, no note | The note server was busy. Check `note=<error>` in the log; the Inbox copy may still be there. |
| Note appears, Inbox entry does not | Message store unavailable or no SMS service. `msv=<error>` in the log. The notification still counts as sent. |
| `localhost` works but `127.0.0.1` does not | The Java stack routes loopback through the IAP; keep the fallback URL order. |
| Works once, then never again | The MIDlet leaked the connection. Close input, output and `SocketConnection` in `finally`. |

## Rules of thumb

* Local only: never expose port 4711 or forward it from outside the phone.
* One connection per notification; do not pool sockets.
* Title ≤ 256 encoded bytes, text ≤ 1536; the bridge hard-stops at 8192.
* Reply `1` = accepted, not "shown".
* Muting and batching are the client's job.
* A missing bridge is a normal state, not an error the user must fix to use
  your app.
