# Inkventory

A swatch book for fountain pen inks, and the pens they're filled with.

<p align="center"><a href="https://ecnot.github.io/inkventory/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/open-dark.png"><img alt="Open Inkventory" src="assets/open-light.png" width="354"></picture></a></p>

![The shelf: nine inks with their generated swatches and tags](screenshots/shelf.webp)

## Inks

Each ink gets a generated watercolour swatch with its shading, colour shift, edge halo, sheen and shimmer. Move over the swatch to tilt the light and watch sheen and shimmer catch it.

Start from a photo of a real swatch, uploaded or from a link: the app matches its colours, then you fine-tune with the eyedroppers. Tag your inks however you like and filter the shelf by brand, colour or tag.

![Editing Wearingeul A Dream within a Dream, a shimmering purple](screenshots/editor.webp)

## Pens

Add your pens with a photo, uploaded or from a link. The pen is cut out with an AI model that runs right in your browser, so the photo never leaves your device (about 176 MB, downloaded once), and laid at the same angle across the swatch of the ink it's filled with, nib resting in the ink. Pens photographed with the cap on work too. Resting pens lie flat on their own card.

Pen and cap side by side, or other clutter in the shot? **Crop photo** narrows it down to the pen. On a plain background, **Quick cut-out** skips the AI.

Pick the ink by typing to search, and Inkventory keeps a history of what each pen has held. Use the ⋯ menu to resize the cards.

![Inked pens laid across their inks, resting pens below](screenshots/pens.webp)

![A Pilot Kakuno filled with Wearingeul Hades](screenshots/pen-editor.webp)

## Your data

There are no accounts. Everything you add is saved in your own browser's local storage, so it stays on your device and only you see it. Clearing site data for this page, or switching browsers, starts you with an empty book, so use **⋯ → Download backup** now and then: it saves your inks, pens and photos to one file that **Restore from backup** brings back.

## Credits

The AI cut-out uses [U²-Net](https://github.com/xuebinqin/U-2-Net) (Apache-2.0, [ONNX conversion](https://huggingface.co/BritishWerewolf/U-2-Net)) running on [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT).
