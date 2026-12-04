# PixelPlanner

Plan multiscreen video layouts for live events: LED walls, projection screens and monitors. PixelPlanner works out each screen's pixels, builds the content canvas, and exports the guides and templates your content, playback and switcher teams need.

**Disclaimer:** PixelPlanner was created by AI and tested by live event industry professionals. Check its numbers against your equipment's specifications before you rely on them for a show.

**Open the app:** https://videostuff.github.io/PixelPlanner/

It is a single web page (`index.html`). Nothing to install: open it in a current Chrome, Edge, Firefox or Safari. Your work is saved in your browser, and each show can be saved as a file on your computer.

## Install it

PixelPlanner can be installed as an app, so it opens in its own window with its own icon and works without internet:

- **Chrome or Edge (Windows, Mac, Android):** click the install icon at the right end of the address bar, or open the browser's menu and choose **Install PixelPlanner** (on Android: **Add to Home screen** or **Install app**).
- **Safari on iPhone or iPad:** tap **Share**, then **Add to Home Screen**.
- **Safari on Mac:** choose **File → Add to Dock**.

Once it has been opened with internet at least once, PixelPlanner, its fonts and its Excel and PowerPoint exports work offline. When you're online it picks up the latest version by itself. Your work is saved in the browser the same way as on the website.

## Shows: New, Open and Save

A show is everything you've built: every layout, the Preset Guide's presets and its pictures. The **New**, **Open** and **Save** buttons at the top work with show files on your computer (`.json` files).

- **Signed in to BOHtools** (PixelPlanner at bohtools.com/pixelplanner/, with an approved account): **Save** puts the show in your BOHtools account instead, so it's there on any computer you sign in on, and **Open** lists the shows in your account as well as the ones in your shows folder. The first time you save a show, a Save as window asks for its name; after that **Save** updates it. **Save as** (the button next to Save, Ctrl+Shift+S, or Options → Save show as…) saves it under another name, or on this computer. The New, Open and Save windows look the same in every BOHtools tool, and the Open window is where you open a file from anywhere or change the shows folder. Not signed in (or anywhere other than bohtools.com), everything works as described below.
- **Save** (Ctrl+S): the first time, PixelPlanner asks you to choose a folder for your shows. In the window that opens, pick a folder, or click **New Folder** to make one (for example "PixelPlanner Shows" in Documents). You only do this once. The show is saved there, named after the show name at the top. After that, **Save** saves over the same file. A dot on the Save button means the show has changes that aren't saved to a file yet.
- **Open** (Ctrl+O): lists the shows in your shows folder, newest first. Click one to open it, or use **Browse…** to open a show from anywhere else.
- **New**: starts a blank show. If the open show has unsaved changes, it offers to save it first.
- **Save as** (the button next to Save, Ctrl+Shift+S, or **Options → Save show as…**) saves a copy under a new name or in another folder, and that copy becomes the open show. **Options → Shows folder → Choose folder…** changes the folder. **Options → Open a .json file…** opens any saved show file.
- After a reload or restart, the browser may ask once for your OK to use the shows folder again: choose **Allow** (or **Edit files**).
- Choosing a folder works in Chrome and Edge on a computer. In Safari, Firefox, on phones and tablets, and when PixelPlanner is opened inside another page, **Save** downloads the show to your Downloads folder instead, and **Open** asks you to pick the file.
- Your work is also kept in the browser as you go, so closing the page doesn't lose it, but only a saved show file is safe from clearing the browser or **Reset app**.

## What it does

### Screen Builder
- Add LED walls (by cabinet, columns and rows) and projection screens or displays (by size or diagonal).
- **LED wall cutouts**: remove cabinets in a wall's **Cutouts** map (or right-click a cabinet). They become holes, as if the cabinets weren't there: a screen placed behind the wall (lower in the Screens list) shows through them on the layout, in every export and in the Preset Guide, and PiPs in the hole count on the screen behind. Overlaps leave out the holes in either wall: only the strips where the screen behind tucks under remaining cabinets count, each measured across its narrow side, with one label per pair of screens.
- **Curved and reshaped projection screens**: in a screen's **Shape** section, bow each end out (+) or in (−) by typing an amount or using its slider (from fully in to fully out: half the end's length, so ±7.5 ft on a 15 ft high screen), and move any corner by an exact amount. Or turn on **Corner handles** (also in the screen's right-click menu) and drag the corners on the layout, to the nearest inch. The width, height and pixels you type are the flat face; PixelPlanner works out the projector raster (the upright box around the shape, at the face's pixel density) and uses it for the canvas and every export, with the part off the screen face shaded.
- **Pixel density matching**: resizes every screen's content so one pixel covers the same physical area as on a reference screen, then lays all screens out on one content canvas.
- Arrange screens on a to-scale layout with snapping, spacing, row alignment, a ground line, rulers and a measure tool. Dragging near the canvas centre snaps to it and shows a centre line.
- Objects in front of the screens: lecterns, stages, ADA ramps (with handrails), custom rectangles, shapes you draw point by point, and a 6 ft person for scale. Option to keep objects centred on the canvas as screens change.
- Notes, multiple layouts per guide, undo and redo.
- **Options → Clear layout…** (or right-click the layout or its tab) removes every screen, object and note from the open layout after you confirm, so you can build it again from the first screen. A layout can have no screens.
- Units in feet, feet and inches, inches or meters.

### Preset Guide
- Uses the screens from the Screen Builder. Each Screen Builder layout has its own presets, so changes in one layout don't affect another.
- Build presets of PiPs on each screen, with mirroring and aspect ratio lock. **+ New** and **Duplicate** ask for the preset's name; leave it blank for "Preset" and its number.
- Quick layouts: right-click a screen and choose **Create… → Quick layout** to fill it with PiPs (full screen, halves, thirds, 2 × 2, 3 × 3, one large + two small, corner inset), cut on whole pixels.
- **Fill a screen**: right-click a PiP and choose **Fill screen** to make it cover the whole screen it is on, whatever its shape. The PiP stays on the same layer.
- **Backgrounds**: right-click a PiP and choose **Make background** to fill its screen and send it to the back, behind every other PiP. **Make all backgrounds** fills every screen with it (one copy per screen), all at the back, in the preset you're on. Right-click a PiP in the **PiP library** for **Make all backgrounds** too. A PiP of the same name that already fills a screen is reused rather than doubled.
- Shift- or Ctrl-click to pick several PiPs, then move them together or line them up, space them out and match their sizes. Snap lines show what a PiP snaps to.
- **Preset groups**: put presets in named groups, such as *Keynote presets* or *Dinner presets*. **+ Group** makes a group with the selected preset in it; type its name. Drag presets into or out of a group (or right-click a preset and choose **Move to…** or **Take out of…**), drag a group's header to move the whole group, click its arrow to hide or show its presets, double-click its name to rename it, and click **×** to remove the group (its presets stay). **+ New** adds to the same group as the last preset you made (or to no group, if that one isn't in a group), and **Duplicate** adds the copy to the group of the preset it copies. Groups show in the Excel export (a Group column), the PNG sheet (a heading above each group), the PDF summary (a Group column on the cover, and the group on each preset's page) and in PowerPoint, where the Export window lets you add a title slide for each group, the group's name after each preset's name, or both.
- Deleting a screen (the **Delete** key, its right-click menu or **Remove screen**) asks first, since every preset uses it. Undo brings it back.
- **Page Up / Page Down** step through presets.
- Size a PiP by exact resolution or percentage of its screen, and see or set its X, Y position in that screen's own pixels.
- **Ruler** (or press **M**): drag on the layout to measure a distance in the screen's own pixels: its length, how far across and down, and where each end sits on the screen. Ends snap to screen, PiP and object edges, centres and other rulers (choose which under **Snap ruler ends to** in the inspector); hold Shift for a straight line. A zoom loupe beside the pointer magnifies the spot where each end lands and shows its X, Y in the screen's pixels. Placed rulers stay in the preset and PiPs snap to their ends. An end that snaps to a PiP, screen or object stays attached to it (a small ring shows this): move or resize that PiP or screen and the ruler follows, growing or shrinking to keep measuring. **Lock** a ruler (in the inspector or its right-click menu) to keep it exactly where it is. To set an exact size, type its **Length**, **Across** or **Down** in pixels in the inspector: it grows from left to right, then top to bottom. Click a ruler to move it, drag its ends, nudge it with the arrow keys or delete it. Each preset has its own rulers (Duplicate copies them). Tick **Include ruler measurements** in the Export window to draw them, with their readings, on the Excel thumbnails, PowerPoint slides, PNG sheet and PDF pages.
- **Picture library**: add pictures (or drop image files) and put them in PiPs, shared by every preset. Fill, fit or stretch each one, and choose per PiP type (all PiPs with the same name) whether the name shows on the picture. Pictures are shrunk to at most 1920 px, kept in your browser, saved inside the show file, and shown in the PowerPoint and Excel exports.
- Works with touch: pinch to zoom, drag to scroll, double-tap the background to fit, press and hold for the menu.
- **Export** (at the top of the page, while you're in the Preset Guide) lets you choose: Excel, PowerPoint, a PNG sheet with every preset of the layout one under the other, or a PDF summary (which opens the Edit PDF window first): a cover listing every preset (PiPs, screens used, notes), then a page per preset with its picture, notes and a table of its PiPs in each screen's pixels. On the PowerPoint slides, a long PiP list spreads over up to three columns, and the layout picture gets a little shorter when it needs the room, so the text always stays on the slide.

### Exports
- Canvas export PNG at exact pixel size, layout snapshot, layout summary and test patterns.
- PDF spec pack (opens the **Edit PDF** window first, see below), PowerPoint template, layered PSD and SVG.
- **Client content guide** (Export tab → **Content guide creator…**): a plain-language PDF for the client's content team, for the layout you're on. It lists every screen's size in pixels: with one file for the full canvas, at its content resolution (its area on the canvas, never its native resolution, so clients aren't confused) and its place on the canvas; with a file per screen, at the screen's own native resolution, with no canvas shown, the video format to send, PowerPoint slide sizes and setup, tips for great-looking content, and how to send files. Choose the video codec (ProRes 422, NotchLC, DXV or H.264), the frame rate, and whether to deliver one file for the full canvas, a file per screen, or **Only the screens I choose**: tick the screens the client makes content for, and the guide covers just those, each at its native resolution, with no canvas size, canvas picture or canvas advice (the room picture shows the other screens faded, without their sizes). Add the event name, a contact and a due date. For PowerPoint, list a slide size for each screen, choose one slide shape for every slide (a ratio like 3 : 1 or a pixel size, for slides that play in a PiP on a wide canvas), or leave PowerPoint out. **Edit the guide** like a document: click any text to change it, hover a block to move it up or down, delete it, copy it or add a heading, text or page break below it, and use **Put back something you deleted** in the Add menu to bring a deleted block back. The tables and pictures are made from your layout, so they stay correct; you can move or delete them. Text you haven't changed follows your settings, and **Reset text** brings back the default. **Page preview** shows how the pages will print; **Reset guide** (at the top, next to Save as template…) goes back to the standard order and text. **Pictures**: Add below → **Picture…** puts one of your pictures (a logo, a sample slide, a map) in the guide; pick its size and type a caption, or use **Replace picture**. Pictures are shrunk to a small size and saved inside the guide file. **Templates**: **Save as template…** keeps this guide's order, text, headings and pictures (not the event name, contact, due date or video settings) in this browser, ready for your next show; under **Templates…** you can **Use** one, mark it **Use for new guides** (a guide you haven't changed yet then starts from it), **Download** it as a file, or **Open a template file…** to bring one in from another browser or computer. Resetting the app erases the saved templates, so download the ones you want to keep. The guide warns you about sizes H.264 can't handle.
- **Edit PDF window**: the spec pack, the preset PDF summary and the content guide all open the same window before they are saved, with a preview of the pages on the right that updates as you type. On the spec pack and the preset PDF, **Cover note** is printed under the title on the first page, and **Closing notes** on a page at the end (start a line with - for a bullet point; leave a box empty to leave it out). The spec pack has a **note for each layout** and the preset PDF a **note for each preset**, printed above the picture on that page. **Logo**: choose a PNG, JPEG or WebP picture and pick its size; it is placed at the top right of every page. One logo is shared by all three PDFs; it is shrunk to a small size and saved inside the guide file. Everything you type is saved with the guide.
- Spec sheet as CSV.
- Switcher planning `.xml` (screens, layers and auxes).
- **Advanced → EDID (experimental):** an EDID `.bin` for a screen, with connector, refresh rate, CVT blanking and a split across outputs. Check results on your hardware before you rely on them.

## Using it

1. Open the app link above.
2. You start with a blank layout. The first time, a welcome box offers to load an example layout instead (it's also in **Options → Load example**): an LED wall standing on its ground support on the ground line, with a projection screen each side. Add your screens on the left.
3. Arrange them on the layout, then switch to **Preset Guide** to plan PiPs.
4. Use the **Export** tab under the layout for files, and **Save** at the top to keep your show as a file on your computer.

Hover over (or tap) a circled **i** to see what a section does. The **?** at the top right opens Help: a quick start and a searchable reference made from this README. Press the **?** key for the keyboard shortcuts. The gear (**Options**) in the top bar holds the settings: **Theme** (Dark, the default; Light; or System, which follows your computer; on bohtools.com it's one setting for the whole site, shared with the homepage and the other tools), **Layout text size** to make the labels on both layouts smaller or larger, and the Screen Builder's **Layout view** switches (ground line, all dimensions, rulers, lock objects to canvas center). On bohtools.com, **Options → What's new** shows what changed in each version of PixelPlanner, newest first; the notes for every BOHtools tool are at bohtools.com/release-notes/.

**Options → Reset app** clears everything PixelPlanner has saved in this browser and starts again with a blank layout and the welcome box.

## Hosting

The repository serves the app with GitHub Pages (Settings → Pages → deploy from branch `live`, folder `/ (root)`). The app is `index.html`. Next to it, `manifest.webmanifest`, `sw.js` and the `icons` folder make it installable and let it work offline. To run it elsewhere, put these files on any web server, or open `index.html` directly (it works, but can't be installed that way).
