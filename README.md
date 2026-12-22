# Txcv.media

This repository contains a static social-site preview in `turnegg_static_preview/`.
It has no backend application entry point or build script.

## Run locally

Install Python 3, then start a static server from the preview directory:

```sh
cd turnegg_static_preview
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser. Stop the server with `Ctrl+C`.
