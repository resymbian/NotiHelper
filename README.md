# NotiHelper

Background notification helper for Nokia S60 3rd Edition (E51). Gives J2ME apps (ResyGram, SymCord) native system notes and Messaging Inbox entries.

## Features

- Shows an Avkon global note on screen when a message arrives.
- Saves an unread entry in **Messaging → Inbox**.
- Listens locally on `127.0.0.1:4711` and auto-starts on Symbian boot.

## Install

1. Requires a hacked Symbian phone (Open4All + `installserver`).
2. Download `NotiHelper.sisx` from [Releases](../../releases), copy it to the phone (`C:` / Phone memory), and install it.
3. Reboot (or open **NotiHelper** from the menu once).

## Build

Requires the S60 3rd FP1 SDK Docker image:

```sh
docker build -t notihelper-sdk:latest -f docker/Dockerfile .
docker run --rm -v "$PWD:/src:ro" -v "$PWD/out:/out" notihelper-sdk:latest
```
