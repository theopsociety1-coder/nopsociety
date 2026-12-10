# Hero video

The homepage hero plays a looping background video from this folder.
Until these files exist, the hero shows the animated dot field on black (nothing breaks).

Files the page looks for:

- `hero.webm` — small VP9 version (tried first)
- `hero.mp4`  — H.264 fallback (Safari / iOS)
- `hero-poster.jpg` — still frame shown while the video loads, and for visitors with reduced motion turned on

## Make them from the Higgsfield download

Download the generated clip from Higgsfield, save it as `source.mp4` next to this file, then run:

```bash
# MP4 (H.264): 1920 wide, no audio, fast start for streaming
ffmpeg -i source.mp4 -an -vf "scale=1920:-2,fps=30" -c:v libx264 -preset slow -crf 26 -pix_fmt yuv420p -movflags +faststart hero.mp4

# WebM (VP9): usually ~40% smaller
ffmpeg -i source.mp4 -an -vf "scale=1920:-2,fps=30" -c:v libvpx-vp9 -b:v 0 -crf 38 -row-mt 1 hero.webm

# Poster frame (grab one second in)
ffmpeg -ss 1 -i source.mp4 -frames:v 1 -vf "scale=1920:-2" -q:v 3 hero-poster.jpg
```

Aim for under ~4 MB per video. Don't commit `source.mp4`.
The page turns the video grayscale and darkens it, so a colour clip still fits the look.
