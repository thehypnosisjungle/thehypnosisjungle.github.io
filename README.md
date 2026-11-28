# The Hypnosis Jungle website

Files:
- `index.html`: the whole site
- `favicon.png`, `apple-touch-icon.png`: the browser-tab and phone home-screen icons
- `img/`: the pictures (keep the folder name as it is)
- `robots.txt`, `sitemap.xml`: help Google find and read the site

## Updating the content

Open `index.html` in any text editor and scroll to the section marked
`Edit these to update the site`, near the bottom.

- `FILES`: one entry per trance. To link a video directly, paste its link as the last item, e.g.
  `L('Zombie Time', ..., 'description', 'https://youtu.be/XXXXXXXXXXX')`.
- `FEATURED`: the exact title of the file shown in the Featured trance section.

## Putting it online free with GitHub Pages

The site goes live at https://thehypnosisjungle.github.io/ (if your GitHub username is
`thehypnosisjungle`). No domain purchase is needed.

1. Create a GitHub account with the username `thehypnosisjungle`. In Settings → Emails,
   tick "Keep my email addresses private."
2. Create a new public repository named exactly `thehypnosisjungle.github.io`.
3. Click "uploading an existing file" and drag in the contents of this folder: `index.html`,
   `favicon.png`, `apple-touch-icon.png`, `robots.txt`, `sitemap.xml`, `README.md` and the whole `img` folder. Commit changes.
4. Settings → Pages → "Deploy from a branch" → branch `main`, folder `/ (root)` → Save.
5. Wait a minute or two, then open https://thehypnosisjungle.github.io/

If you choose a different username, the address becomes https://YOUR-USERNAME.github.io/ and the
repository must be named `YOUR-USERNAME.github.io`. In `index.html`, replace
`thehypnosisjungle.github.io` with your address (it appears three times near the top).

## Adding a domain later

Buy the domain, then in Settings → Pages type it under "Custom domain" and save. Then add DNS
records at your registrar: four A records for `@` pointing to 185.199.108.153, 185.199.109.153,
185.199.110.153 and 185.199.111.153, and a CNAME record for `www` pointing to
`YOUR-USERNAME.github.io`. Tick "Enforce HTTPS" once the DNS check passes.
