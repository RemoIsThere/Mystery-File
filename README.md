# Extension Shift — Issue 001

A single-screen, comic-book styled landing page for one offline PNG/ZIP polyglot file.

## Contents

- `index.html` — the full, responsive one-hero website.
- `SHIFT-001.png` — the only downloadable sample file. It is a PNG image with a ZIP archive appended after the PNG end marker.

## Run locally

Open `index.html` in a modern browser. The Three.js floating-card enhancement loads from jsDelivr; if the CDN is unavailable, the static comic artwork remains visible. The downloaded `SHIFT-001.png` file itself does not use JavaScript, network access, macros, or an installer.

## Test the one file

1. Open `SHIFT-001.png` in an image viewer. It displays the comic cover.
2. Make a copy and rename the copy to `SHIFT-001.zip`.
3. Open the renamed copy using the operating system's archive utility.
4. The archive contains `002-the-second-identity.png` and `DOSSIER.txt`.

**Linux note:** Some Linux desktops classify files by their leading signature, so a renamed copy may still be associated with the image viewer. In that case, right-click it and choose **Open With → Archive Manager**. The ZIP directory itself is valid and extracts correctly.

The PNG image and ZIP archive are both present in the same byte stream. The PNG reader stops at the PNG `IEND` chunk; ZIP readers find the end-of-central-directory record at the end of the file.

Verified in this build with Pillow PNG decoding, Python `zipfile`, and the `unzip -t` command. The `unzip` utility reports a leading-data warning because the ZIP archive is intentionally appended after the PNG; it nevertheless validates and extracts the archive entries. Some desktop file managers may choose the default app from the PNG signature even after a rename; use **Open With → Archive Manager** in that case. Different third-party archive tools may vary in how they handle prepended data.

## Deploy

This is a static site. Upload `index.html` and `SHIFT-001.png` to the same directory on Vercel, Netlify, GitHub Pages, or any static host. Before posting, replace `https://YOUR-DOMAIN/SHIFT-001.png` in the Open Graph image tag with the public URL of the file. For a production deployment, ensure the host serves `.png` as `image/png` and permits downloads.

## Supported interpretations

- `.png` — comic cover image.
- `.zip` — archive containing the second comic page and field dossier.

Renaming the file to unrelated extensions such as `.pdf`, `.html`, `.json`, or `.exe` will not convert it into those formats. The sample is a PNG/ZIP polyglot, not an arbitrary extension converter.
