# Poster Tiler

Print a photo as a big poster on ordinary paper. Open a picture, choose how large you want it,
check the preview, and save a PDF with one page per sheet, ready to print, trim and tape together.

**[Open Poster Tiler in your browser](https://cephalopod-ay.github.io/poster-tiler/)**, or [download it](https://github.com/cephalopod-ay/poster-tiler/archive/refs/heads/main.zip) and use it offline.

It is **one HTML file**. Nothing to install, works offline, and your photos never leave your computer.

![Poster Tiler with a sample picture split across four Letter sheets](docs/screenshot.png)

## Use it

1. Open the [web version](https://cephalopod-ay.github.io/poster-tiler/). Or, to keep your own
   offline copy, **[download the ZIP](https://github.com/cephalopod-ay/poster-tiler/archive/refs/heads/main.zip)**,
   unzip it, and double-click `index.html`.<br>
   Want only that one file? Open [`index.html`](index.html) here and click the
   <img src="docs/download-icon.svg" width="16" height="16" alt="download icon"> button (**Download raw file**) above the code, on the right.
2. Click **Open a photo**, or drag or paste one in.
3. Set the size, paper and overlap, then click **Save PDF**.
4. Print the PDF at **Actual size** or **100%**, never "Fit to page".

## What you can set

- **Poster size:** a percentage of the original, a width or height, or the largest that fits on up
  to 1, 2, 4, 6 or 9 sheets.
- **Units:** inches or millimeters.
- **Paper:** Letter, Legal, Tabloid, Super B, A4, A3 or your own size, in portrait, landscape, or
  whichever needs fewer sheets.
- **Overlap:** how much neighboring sheets share, so there are no gaps when you tape them.
- **Printer margin:** the edge your printer can't reach. The picture stays inside it, so the
  overlap is never cut short.
- **Alignment guides:** a dashed line and a label such as "Sheet 2 starts 1/8 in above this line",
  printed in the overlap where the next sheet hides them.
- **Seams:** drag the poster in the preview to move a seam off a face or other detail.

Settings are remembered in your browser. The photo is not.

## Putting the poster together

1. Cut the white edge off the top or left of a sheet wherever it meets an earlier sheet.
2. In page order, lay each sheet over the one before so the picture matches. Its edge goes just
   above or left of the dashed line, as the label says, so the line is hidden.
3. Tape the seams from behind, then trim the outside.

If your printer cuts off part of the picture or the dashed line, raise **Printer margin** and save
the PDF again.

## Good to know

- **What 100% means.** It comes from the resolution stored in the photo: 3000 pixels at 300 dpi is
  10 inches. Many phones write 72 dpi as a placeholder, so the app uses 300 dpi for those and says
  so. You can change it under **Photo resolution**.
- **Sharpness.** The app shows the dpi you will actually print at. Around 150 or more looks good up
  close; big posters seen from a distance can go lower.
- **Quality.** Ordinary JPEGs go into the PDF without being compressed again, with their color
  profile. PNG, WebP and CMYK pictures are converted to high-quality JPEG first, and transparent
  areas become white.
- **HEIC photos** only open in browsers that can read them. If yours can't, save the photo as a JPG.
- **Limit:** 200 sheets.

## Browsers

Needs a browser from about mid-2024 or later. Tested on macOS in Chrome, Firefox and WebKit (the
engine behind Safari). Windows and real phones have not been tested yet;
[reports are welcome](https://github.com/cephalopod-ay/poster-tiler/issues).

## Privacy

Your photo is opened, split and saved by your own browser. The app has no code that sends it
anywhere, in the web version or the downloaded one. As a safety net, the page also carries a
`Content-Security-Policy` that tells the browser not to load or send data for it.

The saved PDF contains the picture, but not the hidden details photos often carry, such as where
it was taken, the camera model, or comments. The color profile is kept so the colors print right, and
it can name the company that made the phone or software.

The web version is hosted on GitHub Pages. GitHub delivers the page and, like any web host, can see
that you visited, but it does not receive your photos.

## How it works

Everything is in [`index.html`](index.html), in plain JavaScript with no libraries and no build
step. One layout function works out the sheets, and both the preview and the PDF are drawn from it,
so they always match. The PDF stores the photo once, and each page shows its own part.

This project was created using an AI agent.

## Feedback and contributing

Found a bug or have an idea? [Open an issue](https://github.com/cephalopod-ay/poster-tiler/issues).
Issues are public, so please don't attach private photos. To change the code, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Similar tools

- [PosteRazor](https://github.com/aportale/posterazor): the long-standing open-source desktop app
  for this, with a step-by-step wizard.
- [Planar](https://github.com/Mason363/Planar): arranges, crops and tiles images on sheets, in the
  browser.

## License

[MIT](LICENSE)
