# EDITORA AI

Browser-based video editing starter studio.

## Cloudflare Pages
Framework preset: None. Build command: blank. Build output directory: /.

## Features
- Import local video, audio and image files
- Video/image, audio and text timeline tracks
- Clip selection, drag repositioning, split, duplicate and delete
- Preview playback and aspect-ratio settings
- Browser WebM export
- Optional text-to-video and image-to-video provider endpoint hooks

## AI endpoint contract
Text requests send JSON { "prompt": "..." }. Image requests send { "prompt": "...", "image": "data:image/...;base64,..." }. The endpoint should return JSON with video_url, url, output_url, or output[0] pointing to a downloadable video. Provider APIs vary. Keep API credentials server-side in production. AI generation may require paid credits; unlimited free generation is not promised.

## Limitations
Export is WebM. MP4 conversion, audio-track mixing, advanced transitions, compositing and persistent asset relinking are future enhancements.
