# STATUS SAFI

Prepare videos and photos for WhatsApp Status, entirely on the device. Nothing is uploaded.

## Install

Upload these four files to the root of the GitHub Pages repository, replacing the existing ones:

- `index.html`
- `style.css`
- `app.js`
- `README.md`

Commit, then open the site in Safari (iPhone) or Chrome (Android). The page links to `style.css?v=8` and `app.js?v=8`, so an old cached copy is not mixed with the new page. Change the number whenever `style.css` or `app.js` changes. If something still looks wrong, reload or use a private tab.

## The editor

Choosing a video or a photo opens a full-screen dark editor in the style of WhatsApp's "Edit Video": **Cancel**, the title, **Done**, a rounded preview with a play button and a position bar, and a tool row at the bottom.

- **Trim** (video): two handles on one bar choose where the video starts and ends. For a photo this tool is **Length** (3 to 30 seconds).
- **Music**: pick an MP3, M4A or WAV saved on the phone. A waveform shows the song. Tap or drag on it to choose **where the song starts**; a 3-second preview plays when you let go, and the play button plays the video together with the song. Mix it with the original sound or replace it, and set its volume. If the song is shorter than the video it repeats, and it continues across split parts.
- **Crop**: Original, 9:16 Status, 4:5 or 1:1. For a shape that does not match the picture choose *Fill* (crop the edges, with a slider to move the crop) or *Fit* (keep the whole picture over a blurred copy).
- **Sticker**: emoji stickers, dragged on the picture, with a size slider.
- **Text**: any number of texts (emoji and Swahili work). Pick colour, size and an optional dark box, then drag the text on the picture. The preview shows exactly what is drawn into the video.
- **More**: quality (HD 720p, Fast 540p, Max 1080p) and a caption.

### Photos become short videos

A photo goes through the same editor. It is drawn once at its final size (crop or blurred sides, text, stickers) and turned into a still video with your music. A photo video is encoded from a single picture, so it is fast. **Share original photo** is still available on the photo page for an untouched copy (no music, no watermark).

### Watermark

Every video and photo video gets a small **STATUS SAFI** mark at the bottom right, slightly above the very edge so WhatsApp's own reply bar does not cover it. It is placed as a tiny separate picture, so it adds almost nothing to the processing time.

### While your video is being made

The page is locked on the progress screen, so nothing can change the edits while the video is processed. To stop, tap **Cancel** and tap again within a few seconds to confirm. The download or the conversion stops at once and you return to the editor with all your edits still in place. Closing or reloading the page during processing asks for confirmation first (browsers that support it).

### If something goes wrong

The error screen shows the last lines of the video engine's log, and **Copy error details** copies a report to paste into a message: app version, browser, file type and size, the options chosen, the exact FFmpeg command and the engine log. It holds no file name and nothing from the picture, and it is copied only when you tap the button.

The video engine in the browser is an older, smaller build of FFmpeg than the one on a computer. If it does not know one of the options that only tune the result (`-avoid_negative_ts`, `-maxrate`, `-bufsize`, `-movflags`, `-pix_fmt`, `-tune` and the colour tags), that option is left out and the command is run again. The "Done" message then names what was left out. An option that is needed for the video itself (for example `-crf`) is never skipped: the error is shown instead.

## Speed

Processing runs in a single-thread WebAssembly build of FFmpeg (GitHub Pages cannot send the headers needed for the multi-thread build). To keep it as quick as possible:

- the fastest x264 preset is used everywhere (WhatsApp compresses a Status again anyway);
- text and stickers are drawn once as one picture; the watermark is a separate small picture;
- the video is never scaled up, and frame rates above 30 are reduced to 30;
- a remaining-time estimate is shown while it works.

Decoding the original takes a large share of the time and cannot be avoided, so long 1080p or 4K clips still need patience. Choose **Fast 540p** under **More** for the quickest result.

## Sending to WhatsApp Status

A website cannot post a Status, and it cannot send a file to a chat by itself. Both would need an account-level server API and the file would have to be uploaded, which this app deliberately never does. What the page does instead:

1. Tap **Send to my WhatsApp**. The phone's share menu opens with the finished video (and the caption, if WhatsApp accepts it).
2. Choose **WhatsApp**, then your own chat (**You**). If WhatsApp offers an **HD** option, turn it on.
3. In WhatsApp, press and hold the video, tap **Forward** (or **Share**) and choose **My Status**.

Because the video is already prepared (720p, controlled bitrate), Status usually keeps more of its quality than when a large original is posted directly. This is a method reported by users, not a guarantee: WhatsApp decides how it compresses.

### Your number

The result page has a **Your WhatsApp number** box and an **Open my WhatsApp chat** button (a `wa.me` link), so your own chat opens in one tap. The number is saved on that phone only (`localStorage`). To fill it automatically, open the site once with your number in the link, for example `https://queantanamellahhqteam.github.io/status-safi/?me=255XXXXXXXXX`. The number is read, stored, and removed from the address bar. It is not written in the site's files.

## How the video engine works

The page downloads only the FFmpeg core (`@ffmpeg/core@0.12.10`, single-thread build, about 30 MB) from jsDelivr, with unpkg as a fallback. The download happens once: the files are then kept in the browser's Cache Storage (`status-safi-engine-0.12.10`), so later visits start the engine without downloading and without data. A copy that will not start is removed and downloaded again once, and storage left by an older engine version is deleted. If the engine fails or you cancel, it restarts from the copy already in memory. iPhone Safari may clear a website's saved data after about a week without a visit, in which case the engine is simply downloaded again. It runs in a Web Worker created from a Blob on the site's own origin, because browsers (Safari especially) refuse to start a worker whose script is on another origin. Progress, a startup timeout, a download stall detector and readable error messages are built in.

Output is H.264 + AAC, 30 fps at most, split into 60-second parts in order. Videos over 700 MB are refused because phone browsers run out of memory.

## Known limits

- A video or photo is accepted when the phone reports it as one, or, when the phone reports no type or a generic one (some Android file pickers do this for `.mov`, `.mkv` or `.heic`), when the file name ends in a known video or image extension. The browser still has to be able to play or show the file: HEIC photos open in Safari but not in most other browsers, and the page then says so.
- The name of each result is made from the name of the original, with unusual characters replaced. A leading `-` is removed, because FFmpeg would read the name as an option and stop with "Unrecognized option". This matters on iPhone, which can give videos names like `-7453369265669454924.mp4`.
- Music from streaming apps (Spotify, Apple Music) is protected and cannot be picked; use files saved on the phone. Only use music you have the right to use.
- The waveform is skipped for audio files over 40 MB or when the browser cannot decode them; the start slider still works.
- Tested: every FFmpeg command (video, crop, blurred sides, text, watermark, music start, photo to video) was run with desktop FFmpeg and checked with ffprobe, and the whole page was driven in a scripted mobile browser with a stand-in engine. It has not yet been run with the real WebAssembly core on a phone, so report any error shown under "Details". The lock and Cancel, the saved engine (including a damaged copy and old versions) and the file-type checks were driven in headless desktop Chromium with a stand-in engine, not with the real core.
