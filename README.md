# stackagen-media

Public media for @thestackagen Threads posts. Threads can only attach media from a public URL,
so each post's video and images go here and are served by GitHub Pages:

    https://stackagen.github.io/stackagen-media/posts/<date>-<slot>-<draft id>/<file>

- `video.mp4`: the compressed post video (under ~10 MB, H.264, faststart).
- `cover.jpg`: video cover.
- `NN-name.png`: the sheet stills / image cards.

Threads copies the media when a post is published, so folders older than 30 days can be deleted
to keep the site small (GitHub Pages sites max out at 1 GB).
