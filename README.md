# Message Archive

A small standalone web app that reads chat messages from a text file, sorts
them by date and time, removes exact duplicates, and lets you navigate day by
day and search. It can also read an encrypted archive
(`messages.enc.json`) that unlocks with a passphrase in the browser.

## Files

- `index.html` — the app (HTML, CSS, and JavaScript in one file)
- `messages.txt` — plain messages (keep private), or
- `messages.enc.json` — encrypted messages, safe to publish with a strong passphrase

## Message format

Paste chunks into `messages.txt` in any order. The app sorts them.

```text
25 November 2021

8:09 pm, Alex: Hii
8:19 pm, Sam: Hello
```

## Private archive on a public link (recommended)

1. Open the app and press **Encrypt a .txt**.
2. Pick your local `messages.txt` and set a long passphrase (at least 12
   characters; a sentence is best). Encryption happens only in your browser.
3. Put the downloaded `messages.enc.json` beside `index.html` in the repo.
4. Remove the plain `messages.txt` from the repo.
5. Anyone opening the link sees only a lock screen. The passphrase decrypts
   the messages locally in their browser; it is never sent anywhere.

Warnings: anyone can download the encrypted file and guess passphrases
offline, so a short or reused password is not enough. If you forget the
passphrase, the archive cannot be recovered. Keep your plain file and
passphrase somewhere safe.

## Run it on your laptop

Open `index.html` and use **Open .txt file**, or run a local server:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy on GitHub Pages

Add `index.html` and `messages.enc.json` to the repo, then enable
**Settings → Pages → Deploy from a branch** (main, root).
