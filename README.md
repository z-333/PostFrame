PostFrame
Photo resizer for social media.

PostFrame is a standalone macOS app for preparing photos for social media. It includes Instagram presets for posts, carousels, Stories, Reels covers, and profile pictures, plus custom pixel dimensions for other layouts. You can preview the framing, apply the same settings to a batch, and export as JPG, PNG, or WebP. Photos are processed on your Mac, and the app writes new image files without modifying your source photos.

Install on macOS
1. Drag PostFrame.app into your Applications folder for quick access from Finder or Spotlight. If you downloaded PostFrame-macOS.zip, double-click the ZIP in Finder to extract the app first.
2. Open Applications in Finder and double-click PostFrame.
3. macOS may require first-launch approval for the locally signed build. If it blocks the first launch, verify where you obtained the app. For a copy you trust, check System Settings → Privacy & Security for an Open Anyway option for PostFrame.
PostFrame 1.4 requires an Apple Silicon Mac and macOS 14 Sonoma or later. The Windows binary is For Microsoft Windows 11.  It runs without an internet connection and does not require a separate runtime or account.

Install on Windows

The executable file can be directly run in any folder.

How to use PostFrame

1. Add your photos
- Drag one or more image files from Finder onto the PostFrame window. You can also click Add Photos… or press ⌘O, then select the files in the macOS file picker.
- Select a photo in the Photos list to preview it in the centre of the window. The list shows each source file’s pixel dimensions and size.
- Right-click a photo and choose Remove from List to take it out of the batch. Remove All clears the list. Both actions simply remove items from PostFrame.
Common inputs include JPG, PNG, WebP, SVG, BMP, GIF, TIFF (.tif and .tiff), HEIC, and DNG. PostFrame also reads many camera-vendor RAW files, such as Nikon NEF, Canon CR2 and CR3, and Sony ARW, when your version of macOS supports the camera and RAW variant. PostFrame uses the first frame or page of animated and multipage images and rasterizes SVGs for export.

2. Pick a preset or enter a custom size
In Instagram size, choose a preset from the menu. You can also edit Width and Height directly. Editing either field switches the preset to Custom dimensions. Each side accepts whole numbers from 1 to 10,000 pixels.
Preset	Width × height	Label in exported filename
Square post	1080 × 1080 px	square
Portrait post	1080 × 1350 px	portrait
Landscape post	1080 × 566 px	landscape
Carousel	1080 × 1080 px	carousel
Story	1080 × 1920 px	story
Reels	1080 × 1920 px	reels
Reels cover	1080 × 1920 px	reelscover
Profile picture	110 × 110 px	profilepicture
Custom dimensions	Your width and height	custom


The Reels and Story presets create still images at the listed dimensions.

3. Choose how the photo fits
Control	What it does
Fit	Keeps the whole photo at its original proportions and fills empty space with the selected background. Use this when you want an exact output size and every part of the photo visible.
Crop	Scales the photo to fill the frame and crops from the centre. Check the preview for subjects near the edges.
Stretch	Changes the photo’s proportions to fill the selected dimensions.
Maintain original aspect ratio	Fits the photo within the selected width and height and exports it without padding. The actual export may be smaller than the preset on one side, and photos in a batch may have different output sizes.
Do not enlarge smaller photos	Prevents upscaling. With a fixed-size frame, PostFrame fills any remaining space with the selected background.


Use Framed to see the proposed output, then switch to Original to compare. Select different photos in the list to check how the same settings apply across the batch. The preview shows the current pixel dimensions.

4. Set the file export format
Under File Export Format, choose the format and any background, compression, or metadata options you need.
Format	When to use it	Background and compression
JPG	Photos and general social media uploads	Lossy compression with an adjustable Image quality slider. With Transparent selected, transparent areas become white.
PNG	Graphics, screenshots, and images that need transparency	Lossless pixel compression. The PNG compression slider controls how heavily the file is compressed.
WebP	Web use where WebP is supported	Lossy compression with an adjustable Image quality slider. Supports transparency.

- Background offers Transparent, White, and Black. This affects padding and any transparent areas in the source. For a transparent export, choose PNG or WebP and select Transparent.
- Image quality starts at 100% for JPG and WebP. Lowering it can reduce file size and increase visible compression artifacts. The PNG compression setting also starts at 100%, where it controls compression effort.
- Strip metadata (EXIF, GPS, etc.) is on by default. Leave it on to remove source metadata such as camera details and location coordinates. Turn it off to retain supported metadata in the exported format.
- Optimize images for web is on by default. It uses format-specific encoding options, such as progressive JPG encoding.

5. Preview the export filenames
PostFrame names exported files using the source name, the preset label, and the actual exported dimensions.
original-IG-preset-WIDTHxHEIGHT.ext
For example, street.nef exported as a portrait JPG becomes street-IG-portrait-1080x1350.jpg. With Maintain original aspect ratio enabled, a 3:2 landscape photo fitted inside that portrait target would instead produce a filename ending in -portrait-1080x720.jpg.
- To add a prefix, enter it in Base name (optional). A prefix of trip yields trip-street-IG-portrait-1080x1350.jpg.
- Turn off Include original filename to use sequential names such as image-1-IG-portrait-1080x1350.jpg.
- Check the filename preview before exporting. If an export with the same name already exists in the folder, PostFrame adds a number such as -2 before the extension.

6. Export and find your files
What to export	Steps
All added photos to a folder	Click Export Photo… or Export [number] Photos… at the bottom of the window. Choose the destination folder, then click Export Here. ⌘E also opens the folder picker.
One photo from the batch	Right-click that photo in the Photos list and select Export This Photo…. Choose a destination folder.
All added photos in one ZIP	Open the … menu beside the export button and choose Export as ZIP…. Set the archive name and destination, then click Export ZIP.


The status line shows progress. After exporting, select a completed photo to see the exported filename, pixel dimensions, and file size. Click Show in Finder to open the location of the image or ZIP. If any files fail, View Errors lists the affected photos and the error for each.

The red close button quits PostFrame when you close its last window. Wait for the export to finish before closing the window.
Example workflow
To turn a group of full-resolution photos into portrait JPGs with no cropping:
1. Drag the photos into PostFrame.
2. Select Portrait post and choose Fit. Leave Maintain original aspect ratio off to keep every output at 1080 × 1350 px.
3. Choose JPG under File Export Format and select White or Black for any padding.
4. Click through the Framed previews and check the filename shown under File naming.
5. Export the batch to a folder or ZIP. A photo named street.tiff will export as street-IG-portrait-1080x1350.jpg.

Troubleshooting

- A photo won’t import. Check that the source opens in Preview or your camera software. For a RAW format your Mac cannot open, export it from your photo editor as TIFF, PNG, or JPG and import that copy into PostFrame.
- The export button is disabled. Add at least one readable photo, enter a width and height within the supported range, and wait for any current import or export to finish.
- The export dimensions differ from the preset. Turn off Maintain original aspect ratio and use Fit to keep the full photo inside a fixed-size frame.
- The background is white even though I picked Transparent. JPG uses white for transparent areas. Choose PNG or WebP to retain transparency.

Disclaimer

PostFrame is provided as is, without warranties of any kind. Using this software is at your own risk. Keep backups of important originals and verify exported files before relying on them for publication, delivery, or archival use. The author is not responsible for any loss or damage arising from use of the software.
