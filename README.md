# Salavatar — landing page

Single-file static site. No build step, no dependencies beyond Google Fonts and
the Buy Me a Coffee widget.

---

## ⚠ Read this before you push

**`Salavatar-0.1.0-win-x64.exe` is 127 MB. Do not commit it.** GitHub hard-blocks
any file over 100 MB — the push will be rejected outright, and if the file is
already in a commit you'll be rewriting history to get it out. A `.gitignore` in
this folder excludes `*.exe` for exactly that reason.

The binary goes up as a **Release asset** instead (2 GB limit there), which also
gives you download counts and a URL that survives version bumps.

## Deploy

1. Create the repo and push everything **except** the `.exe`:
   `index.html`, `README.md`, `.gitignore`.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)`.
3. Releases → **Draft a new release** → tag `v0.1.0` → attach
   `Salavatar-0.1.0-win-x64.exe` → publish.
4. In `index.html`, replace `YOUR_GITHUB` in the `#downloadBtn` href.

Live at `https://<user>.github.io/salavatar/`. For a custom domain, add a `CNAME`
file containing the domain and point a CNAME record at `<user>.github.io`.

### On the download URL

It currently reads:

```
https://github.com/YOUR_GITHUB/salavatar/releases/latest/download/Salavatar-0.1.0-win-x64.exe
```

`latest/download/<filename>` always resolves to the newest release — but only if
the **filename stays identical**. The moment you ship `0.1.1` under a new name,
this 404s. Two ways out, pick one and be consistent:

- Name every release asset `Salavatar-Setup.exe` and never touch the href again.
  Users lose the version in their downloads folder.
- Keep versioned filenames and update the href each release. One line, but it's
  a step you have to remember.

## What the build actually is

Checked, so the page doesn't lie about it:

- NSIS installer, not a portable executable. The "no installer" line has been
  removed from the copy.
- **Unsigned.** No certificate table in the PE header, so SmartScreen will show
  "Windows protected your PC" on first run. The page says so plainly and gives
  the SHA-256 rather than pretending it won't happen — streamers are careful
  about unsigned binaries, and being upfront costs less trust than being caught.
- SHA-256 `748c7532ae3e6c5a15a8f801f90524696a5e6fd3055b9b2b3d623b91952af5ba`

**Regenerate that hash on every rebuild**, or it's worse than useless:
`Get-FileHash .\Salavatar-0.1.0-win-x64.exe`. It's marked with an `EDIT ME`
comment in `index.html`.

Code signing, when you're ready: an OV certificate runs roughly €200–400/year and
still needs reputation to build before SmartScreen goes quiet; EV is instant but
dearer. Not urgent for a beta, worth planning for a v1.

## Custom domain — salavatar.com on Cloudflare

A `CNAME` file containing `salavatar.com` is already committed; that's what tells
GitHub Pages to answer for the domain.

**In Cloudflare → DNS**, for the apex (`@`), add four A records, all with the
proxy **off** (grey cloud, "DNS only"):

```
A   @   185.199.108.153
A   @   185.199.109.153
A   @   185.199.110.153
A   @   185.199.111.153
CNAME  www   e1nh.github.io
```

Optionally add AAAA records for IPv6: `2606:50c0:8000::153` through
`...:8003::153`.

**In Cloudflare → SSL/TLS**, set the encryption mode to **Full** or **Full
(strict)**. If it's left on *Flexible* you get an infinite redirect loop — the
single most common way this setup fails.

Grey cloud matters at first: GitHub validates the domain over plain HTTP to issue
the certificate, and Cloudflare's proxy intercepts that. Once GitHub Pages
settings shows the domain as verified and **Enforce HTTPS** becomes tickable,
tick it. You can turn the orange cloud back on afterwards if you want
Cloudflare's caching, but only with SSL mode on Full (strict).

DNS usually resolves in minutes; the certificate can take up to an hour.

Optional but worth doing: **Settings → Pages → Verify domain** adds a
`_github-pages-challenge-E1NH` TXT record and stops anyone else claiming the
domain on their own GitHub account if you ever remove it from yours.

## About section — the photo

`#about` expects **`norbert.jpg` sitting beside `index.html`**. It isn't in the
repo yet — save it there before you push.

If the file is missing the layout degrades to a labelled dashed placeholder
rather than a broken image icon, so a forgotten upload won't visibly break the
page. Resize to roughly 900px on the long edge and save at JPEG quality 80; the
original off a phone is several megabytes and this is above the fold on the
about section.

The bio copy is a draft written to be safely non-specific. Replace it with your
own words — it's the one part of the page that shouldn't sound like it was
written by someone else.

## Ad slots

`#pairs` holds the partner cards. Slot 1 is 3SDragon; slot 2 is a commented-out
template right beneath it — uncomment, fill in, done. The grid is
`auto-fit / minmax(320px, 1fr)`, so one card spans full width, two split, three
wrap. No JS involved.

The 3SDragon card carries a "Same maker" chip. That disclosure is deliberate:
readers work out the connection anyway, and saying it first reads as candour
rather than a plug.

## Notes

- Uploaded images are read with `FileReader` and never leave the browser. Worth
  keeping true, it's stated on the page.
- **No permissions are ever requested.** The preview runs on a synthetic voice
  envelope built from three stacked periods (phrasing, words, syllables) with a
  silence gate, so the mouth timing reads as speech rather than a metronome. See
  the `bus` object — one function, easy to retune.
- All three previews share that one signal, so they stay in sync with each other.
- Buy Me a Coffee: handle `salamander`, wired into the `#get` button, the footer
  link, and the floating widget loaded last thing before `</body>`.
- Respects `prefers-reduced-motion` by killing transitions and the headline cycle.

## Claims to check before launch

Things I wrote that I can't verify from here. Confirm or correct:

- **"Right-click the tray icon to swap sets or open settings"** — invented
  interaction detail. Change it to whatever the tray menu actually offers.
- **"Your sets live in the app. Import once and Salavatar keeps them."** — my
  reading of "it can handle assets". If it's a single active set rather than a
  library, that note needs rewriting.
- **The two-frame fallback** (blink states borrowing from the drawn pair). The
  page demonstrates this behaviour, so the app should do it too.
- **"512×512 is plenty"** and the same-canvas-size requirement.
- **Reward names** — Bonk, Boing, Spin, Wiggle, Hydrate are illustrative. If the
  app ships with named preset motions, use those names instead.
- **3SDragon pitch** — "encodes once, relays out" matches a relay architecture,
  but you know the actual product.
