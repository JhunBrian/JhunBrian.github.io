# Putting the Redstone editor online (free)

`index.html` in this folder is the whole online editor: one file, no
server, no build step. Any free static web host can serve it.

It is the JavaScript version of Redstone (the same one as the claude.ai
artifact). Its output matches the Flex/Bison program on all three
samples, but your **graded program is still the C code in `src/`**.

---

## Option 1: GitHub Pages (recommended — free, permanent link)

You only need a web browser. No Git commands.

1. Create a free account at **github.com** (skip if you have one).
2. Click **+** (top right) → **New repository**.
   - Repository name: `redstone`
   - Visibility: **Public** (GitHub Pages is free for public repositories)
   - Click **Create repository**.
3. On the new repository's page, click **uploading an existing file**.
   Drag `index.html` from this folder onto the page, then click
   **Commit changes**.
4. Go to **Settings** → **Pages** (left sidebar).
   - Under **Build and deployment**, set **Source** to
     **Deploy from a branch**.
   - Set **Branch** to **main** and the folder to **/ (root)**, then
     click **Save**.
5. Wait 1–2 minutes and refresh the Pages settings page. It shows your
   link: **`https://<your-username>.github.io/redstone/`**

### Updating it later
Open the repository → click `index.html` → the pencil icon (or
**Add file → Upload files** and drop a new `index.html`) → **Commit
changes**. The site updates within a minute or two.

---

## Option 2: Netlify or Cloudflare Pages (drag and drop)

Both have free plans where you sign up, then drag this `web` folder onto
their "deploy" page and get a link. Use this if you'd rather not use
GitHub.

---

## Things to know before you share the link

- **Anyone with the link can use it**, and with GitHub Pages anyone can
  also see `index.html` in the public repository. Upload **only**
  `index.html`, not your `src/` folder, unless you're happy for the C
  source to be public before you submit it.
- **Numbers:** the JavaScript version uses JavaScript numbers, so
  results are exact up to about 9 quadrillion (2^53). The C version uses
  full 64-bit integers. Normal class programs never get near that.
- **Saving `.s` files works here.** The **Save .s for EduMIPS64**
  button downloads the MIPS64 tab as a file for EduMIPS64. (The same
  button can't work inside the claude.ai artifact, which blocks
  downloads.)
- **For the survey:** students can paste their answer to Question 17
  into the editor and click **Run** to check that it prints 1 to 5.
