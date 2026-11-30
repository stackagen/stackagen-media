# stackagen-media

Public media for @thestackagen Threads posts. Threads can only attach media from a public URL,
so each post's video and images go here and are served by jsDelivr:

    https://cdn.jsdelivr.net/gh/stackagen/stackagen-media@<commit sha>/posts/<date>-<slot>-<draft id>/<file>

- `video.mp4`: the compressed post video (~8 MB, H.264, faststart; jsDelivr's limit is 20 MB).
- `cover.jpg`: video cover.
- `NN-name.png`: the sheet stills / image cards.

Threads copies the media when a post is published, so folders older than 30 days can be deleted
to keep the repo small.
