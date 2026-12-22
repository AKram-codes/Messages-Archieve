# Message Archive

A small standalone web app that reads chat messages from a plain text file
(`messages.txt`), sorts them by date and time, removes exact duplicates, and
lets you navigate day by day and search.

## Files

- `index.html` — the app (HTML, CSS, and JavaScript in one file)
- `messages.txt` — your messages, in the format below

## Message format

Paste chunks into `messages.txt` in any order. The app sorts them.

```text
25 November 2021

8:09 pm, aachi_18: Hii
8:19 pm, Akram: Hello
```

Other date headers also work: `2021-11-25`, `25/11/2021`, `November 25, 2021`.
Times can be 12-hour (`8:09 pm`) or 24-hour (`20:09`).

## Run it on your laptop

Browsers block a page opened from disk from reading `messages.txt`
automatically, so either:

1. Open `index.html` and use **Open .txt file** to pick `messages.txt`, or
2. Run a local server in this folder and open the address it prints:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy on GitHub Pages

1. Create a GitHub repository and add `index.html` and `messages.txt`.
2. In the repo, go to **Settings → Pages**.
3. Under "Build and deployment", choose **Deploy from a branch**, pick your
   main branch and the root folder, and save.
4. GitHub gives you a link like
   `https://<username>.github.io/<repo>/` — share that.

## Privacy warning

If the repository or the Pages site is public, **anyone with the link can
read everything in `messages.txt`**. Keep the repo private, or share only the
app code with an empty/example `messages.txt` and keep your real messages out
of the public repo.
