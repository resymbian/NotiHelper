# NotiHelper wire protocol

This is the contract between a client application and the NotiHelper process.
It is deliberately small so it can be implemented from J2ME, Python, a shell
script or native Symbian code.

## Transport

* TCP, local device only.
* Listener: `0.0.0.0:4711` (all local interfaces). Clients normally connect to
  `socket://127.0.0.1:4711`.
* One connection per notification. The server closes it after the reply.
* No authentication beyond the peer check: NotiHelper accepts only loopback or
  the phone's own local address. A request from another device is dropped.
* No keep-alive, no TLS, no framing beyond the two length-prefixed fields.

Some S60 Java stacks route a literal `127.0.0.1` through the selected IAP. If
the first connection fails, retry `socket://localhost:4711`; NotiHelper binds
all local interfaces for exactly this reason.

## Request

Two fields, written back to back:

```
+--------+--------+-----------------------------+
| len_hi | len_lo | len bytes of modified UTF-8 |
+--------+--------+-----------------------------+
        field 1: title (may be empty)
        field 2: text  (may be empty)
```

Each length is a 16-bit unsigned big-endian byte count of the encoded body.
The encoding is **Java modified UTF-8**, as produced by
`DataOutputStream.writeUTF`:

* `U+0001..U+007F` - one byte;
* `U+0000` and `U+0080..U+07FF` - two bytes;
* `U+0800..U+FFFF` - three bytes;
* no four-byte sequences. Supplementary characters (emoji, etc.) are written
  as a UTF-16 surrogate pair and therefore as two three-byte sequences.

If you write plain UTF-8, ASCII-only notifications still work; anything above
`U+007F` can be decoded as the wrong character or rejected. Use modified UTF-8
for non-ASCII text.

### Limits

| Item | Value |
| --- | --- |
| Maximum encoded length of one field | 8192 bytes |
| Title characters used in the note | first 32 |
| Note body | 160 characters total (title included) |
| Inbox sender (`iDetails`) | full title |
| Inbox preview (`iDescription`) | first 12 characters of text |

The bridge replies `0` and drops the request if a length exceeds 8192 bytes.
Clients should trim well below that: the reference clients use 256 bytes for
the title and 1536 bytes for the text, measured **after** encoding, and replace
newlines with spaces.

## Response

One byte:

| Byte | Meaning |
| --- | --- |
| `1` | Request parsed; the global note was shown and the Inbox write was attempted. |
| `0` | Error (bad length, malformed encoding, connection/IO error, server problem). |

The reply is sent **before** the note and the Inbox write. A `1` therefore
means "accepted", not "the user saw it": a busy note server or a message store
that refuses the write does not change the reply. Check
`C:\Data\NotiHelper.log` on the phone when the note does not appear.

## Side effects

For each accepted notification, in this order:

1. a global Avkon information note, formatted `title: text` (title omitted when
   empty); newlines are not interpreted by the note;
2. an SMS-DELIVER entry in **Messaging → Inbox**, unread, with the title as the
   sender and the text as the body. It is a local log entry, never sent over
   the network. The user may see a Reply action; a reply would be a real SMS,
   so clients should tell users that the Inbox copy is not a conversation.

If the message store is unavailable, step 1 still happens and the client still
receives `1`; the log contains `msv=<error>`.

## Reference encoders

### Python (test harness)

```python
import socket, struct

def mutf8(s: str) -> bytes:
    out = bytearray()
    for ch in s:
        c = ord(ch)
        if 1 <= c < 0x80:
            out.append(c)
        elif c < 0x800:
            out += bytes((0xC0 | (c >> 6), 0x80 | (c & 0x3F)))
        else:
            out += bytes((0xE0 | (c >> 12),
                          0x80 | ((c >> 6) & 0x3F),
                          0x80 | (c & 0x3F)))
    return bytes(out)

def notify(title: str, text: str, host="127.0.0.1", port=4711) -> bool:
    t, b = mutf8(title), mutf8(text)
    with socket.create_connection((host, port), timeout=10) as s:
        s.sendall(struct.pack(">H", len(t)) + t)
        s.sendall(struct.pack(">H", len(b)) + b)
        return s.recv(1) == b"\x01"
```

`socket.create_connection` also handles the `localhost` retry.

### J2ME

See [INTEGRATION.md](INTEGRATION.md) for a complete MIDP class. `writeUTF` from
`DataOutputStream` is correct where it is available; the class in that document
includes a CLDC-safe implementation that does not reference
`java.io.DataOutputStream`.
