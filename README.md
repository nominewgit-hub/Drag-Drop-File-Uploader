# Drag and drop image picker

A drop zone with checks, a progress animation and an instant preview, in plain JavaScript.

**[Open the live demo](https://nominewgit-hub.github.io/Drag-Drop-File-Uploader/)**

![Drop zone with a chosen image, progress bar and preview](docs/screenshot.png)

This is an interface demo. The progress bar is simulated, and your image never leaves your browser.

## What it does

- Accepts an image by drag and drop, click or keyboard
- Checks the type (JPG, PNG or GIF) and size (up to 5 MB), and explains any problem
- Shows a preview with buttons to replace or remove it; Escape also removes it
- Keeps smaller images after a refresh, and tells you when one is too large to keep

## How it works

The File API reads the dropped image, and `FileReader` turns it into a preview. Browsers allow about 5 MB of saved data per site, and an image grows by about a third when saved as text. Larger images are therefore shown but not kept.

## Run it

Download the files and open `index.html` in a browser. There is nothing to install.

## Next step

Replace `simulateUpload()` in `script.js` with a real request to a server.

## Credits

Icons by Font Awesome, typeface Inter. This project started as a task in the Internee.pk frontend internship, 2026.
