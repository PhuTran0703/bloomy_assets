# bloomy_assets

Downloadable assets for the Bloomy app (`lumi_cam`), kept out of the app bundle.

- `template_samples/<pool>/*.jpg`: model photos the "Mẫu" cards, the editor's "Mẫu" and "Hiệu ứng" strips show looks on (576×1024, 9:16). `filters/<filter id>/` holds each filter's own photo.
- `template_samples/manifest.json`: every photo with its size and a content hash. The app reads it, downloads the photos it shows and re-downloads one whose hash changed.
- `banners/home_banner.mp4`: the home page's looping banner video (1080×880, 12 s, muted), named with its hash in `banners/manifest.json`; the app downloads it once and plays it from its cache. Made by `tool/banner/home_banner.py` in the app repo from the stills in `banners/plates/` (FLUX.2 [klein] 9B on Cloudflare Workers AI).

Photos are AI-generated (FLUX.2 [klein] 4B on Cloudflare Workers AI) by `tool/model_photos/cloudflare.py` in the app repo; prompts live in its `shots.json`. They show no real people.
