# AFTER WAX

A private digital workshop for trying folded and cracked batik on screen before working with real cloth.
It is a single page, `index.html` (a refined second version is in `after-wax-refined.html`, see below), so open it in any browser. Nothing is installed and nothing is sent anywhere.

## How it works

You make a design in six steps, then reveal and save it:

| Step | What you do |
|---|---|
| Cloth | Choose a piece of cloth: square sample, stole, scarf, large cloth or your own size. Choose its colour. |
| Print | Choose a block and tap the cloth to stamp it, or repeat it in rows, staggered, diagonal, circle or border. A print can be wax (stays light after dye) or colour. Set block size, turning (0°, 45°, 90°, 180°, or patterns like every other upside down or mirrored) and a second colour that takes turns. For borders, choose which sides, how wide, how far from the edge, one or two rows, which way it faces, and a corner block. The **Block library** adds blocks to your tray from the same section. |
| Fold | Pick a fold: half, quarters, accordion, diagonal, corner, many directions. Watch the cloth fold, and drag on it to move the last fold. |
| Wax | Drag the folded cloth into the wax pot to choose how deep it goes. You can also print or paint with wax. |
| Crack | The cloth opens and the wax cracks. Drag a finger to make your own cracks. Choose **Try another** or **Keep this one**. |
| Colour | Choose dye pots, mix your own colour, set light, medium or deep, and add more dye stages. |

After the six steps comes the reveal, where you can look closer with a magnifier. Then **Save this design** and give it a name and collection, with an optional voice note.

Other parts of the workshop:

- **My designs**: collections, favourites, copy, rename, compare two designs, and delete with a recently deleted bin.
- **Real cloth photos**: a photo of a physical sample linked to a digital design, always labelled.
- **My blocks**: demo blocks, plus **Add a block** in six steps: photo, crop, print shape, check, size, save.
- **Help**: picture guides and a short practice run on a demo cloth that you can skip or replay.
- **Settings**: language, larger text, less movement, spoken guidance, privacy, and preview screens for error and empty states.

The interface uses two colours only: rust `#A4441F` on light mint `#E2F2E6`. Gujarati comes first, then Hindi, then English. "More control" adds finer options to the same design.

## Honest limits of this prototype

- Sign-in is a preview. No accounts are checked.
- Designs, blocks, photos and voice notes are kept only in this browser on this device. There are no public pages, feeds, sharing links or downloads.
- The demo blocks are synthetic shapes made for testing. They are not traditional motifs.
- Screen colours are close, but they are not exact dye recipes.
- Spoken guidance needs a voice for that language on the device. Voice notes need microphone permission.
- A fluent speaker and the artisan should review all Gujarati and Hindi text, especially the craft words.
- The interface has not been tested with artisans yet.

The earlier experiment, Batik Fold Lab, is kept in `fold-lab.html`.

## Refined version: `after-wax-refined.html` (Wax and Crack: A Batik Experimentation Tool)

This is a separate second file. It does the same work as `index.html`, reorganised to be more compact, with the cloth placed first. `index.html` is unchanged. Both files read the same designs, blocks and photos when they are opened from the same place in the same browser. The refined file only adds some extra fields.

- **Layout**: 56 px top bar, 48 px process strip with seven pictograms on one line (done steps get a tick), and the cloth across about 75% of the width. The tool panel is 320 px and can be folded into a narrow rail. On phones and portrait tablets the panel is a bottom sheet you can raise, and Undo and Next stay within thumb reach.
- **Viewing the cloth**: zoom in and out, fit to screen, a close-up, and a turned view (only the view turns, never the cloth). You can pan with the hand tool, the Space bar, two fingers or the mouse wheel. When zoomed in, an overview in the corner shows where you are and you can tap it to move. Keys: `+`, `-` and `0`.
- **Printing**: clear **Print**, **Move** and **Repeat** modes on the cloth. Print shows a see-through block under the pointer and stamps on a tap. It does not stamp on top of another print unless *Prints may overlap* is on. Move picks up a print to drag, turn, resize, duplicate or remove it. Repeat only changes the repeat; single prints stay. More control adds across and down spacing, a row shift, turn patterns, a second colour and border details. Number boxes and +/− buttons appear with More control.
- **Block library**: All, Favourites, Recent and categories, with a larger preview and the block's size.
- **Print options**: the print panel has five groups. *Layout*: place by hand, rows, staggered, diagonal, circle, scattered or border. *Mix blocks*: add up to three more blocks to a layout, mixed by taking turns, by row, by column or at random. *Density*: touching, close, medium or loose, with a fine slider. *Rotation*: size and turn sliders, quick angles (0°, 45°, 90°, 180°, 270°) and turning patterns (all the same, every other upside down, each one turned, mirrored, random turns). *Colours*: for colour prints in a layout, pick up to four colours that take turns, by row, by column or at random. Wax prints have no colour, so the panel explains that and offers colour print. Random choices are fixed for each design, so a pattern looks the same every time you open it.
- **Blocks**: every block comes from textiles shared by Shakil Ahmed, Kutch, Gujarat, India, and was drawn by Suhani Gupta and Jay Hong. Each block's details show the original textile photo as its source, with the credit. Block sizes are placeholders (10 cm wide), and the source match for "small rings" is still to be confirmed. The earlier made-up demonstration blocks are hidden, kept only so older saved designs still draw. These are real artisan motifs, so they must not be shared beyond the project without his permission.
- **Fonts**: Tiro Gujarati and Tiro Devanagari Hindi for the interface (Tiro Gujarati also covers English); Instrument Serif for the wordmark.
- **Fold**: Fold again, Undo fold and Clear folds; angles only with More control.
- **Wax**: view the cloth, the wax alone, or both.
- **Crack**: grouped into *How to open*, *How much to crack* and *What the cracks look like*, each with real previews. *Try another* keeps a row of earlier tries to go back to. A design's crack pattern has its own number, so changing colours or prints never re-rolls it. New designs use a second crack drawing: cracks stop where they meet another crack, gather in places, branch and include hairline cracks. More control adds branching, grouping, hairlines, direction and the pattern number. Designs saved before keep the first drawing, so they look exactly as they did. These cracks are a digital experiment that suggests plausible results. They do not predict real wax.
- **Variations**: make 3, 6, 9 or 12 versions at once, choosing what changes (cracks, colours, block arrangement, folding, wax, or everything) while everything else stays the same. *Use this* replaces the working design and can be undone. *Keep* saves a new design and never overwrites one. *More like this* makes new versions around the one you pick.
- **Colour**: dye baths, dye pots, recent and saved colours, colour pairs to try, depth, *Compare colours*, and with More control separate colours for the cloth, block prints, border and cracks.
- **My designs**: sort by newest, oldest, name or favourites, and switch on larger previews. Compare 2 to 4 designs side by side with one zoom for all of them, plus short labels for what changed (more cracks, different colour, wider spacing and so on). The full table only appears when you ask for it.
- **Settings**: 18 two-colour screen themes plus high contrast, each shown as a small screen preview with its contrast ratio. Every pair passes WCAG AA for normal text. You can try a theme before using it. The theme never changes cloth or dye colours, and the device's dark mode does not override it. There is also *Spacing and size* (Compact, Comfortable, Large), plus larger text, less movement, spoken guidance and More control.
- **Save status**: the panel always says whether the draft is kept on this device, saved in My designs, changed since saving, or could not be kept.

Checked in Chromium at 1920×1080, 1440×900, 1280×800, 1024×768, 768×1024, 390×844 and 360×800, with no console errors. The new Gujarati and Hindi labels are first drafts and need the same review as the rest.

---

Traditional Batik block patterns courtesy of Artisan Shakil Ahmed, Kutch, India. Co-designed by Artisan Shakil Ahmed, Jay Hong, and Suhani Gupta for Craft Systems, RISD Fall 2026. Intended for educational and non-commercial use only. Permission from the artisan and agreement with the student co-designers must be obtained prior to external distribution, reproduction, or commercial application.

## Publishing the website and app

The website is built into `docs/` by `build-site.py`. After changing `after-wax-refined.html`, run `python3 build-site.py`. It copies the app to `docs/index.html` and adds what makes it an installable app: `manifest.webmanifest` (name, colours, icons), the icons in `docs/icons/`, and `sw.js`, which lets the app open without internet after the first visit. Each build gives `sw.js` a new version, so installed copies update on their next online visit.

- **GitHub Pages**: in the repository's Settings → Pages, choose "Deploy from a branch", pick the branch, choose the `/docs` folder and save. The site appears at `https://suhanii20.github.io/suhani-/`.
- **Netlify**: import this repository in Netlify. `netlify.toml` tells it to publish the `docs` folder; there is no build step.

**Installing the app** (needs the https site, not the file opened from disk):
- Android (Chrome): open the site, then menu → *Install app* or *Add to Home screen*.
- iPhone/iPad (Safari): Share → *Add to Home Screen*.
- Computer (Chrome or Edge): the install icon at the right of the address bar.

It is not in the App Store or Google Play. That would need developer accounts (Apple charges yearly) and a store review.

Before publishing, get permission from Artisan Shakil Ahmed and agreement from Jay Hong. The blocks and source photos are his textiles, and the app has no real sign-in.
