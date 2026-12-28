# bloomy_assets

Downloadable assets for the Bloomy app (`lumi_cam`), kept out of the app bundle.

- `template_samples/<pool>/*.jpg`: model photos the "Mẫu" cards, the editor's "Mẫu" and "Hiệu ứng" strips show looks on (576×1024, 9:16). `filters/<filter id>/` holds each filter's own photo.
- `template_samples/manifest.json`: every photo with its size and a content hash. The app reads it, downloads the photos it shows and re-downloads one whose hash changed.
- `banners/home_banner.mp4` and `home_banner_2.mp4` … `_7.mp4`: the home page's looping banner videos (1080×852, 8–14 s, muted), one for each day of the week (Monday the first), named with their hashes in `banners/manifest.json`; the app downloads the day's once and plays it from its cache. Made by `tool/banner/home_banner.py` in the app repo from the stills in the folders next to them (FLUX.2 [klein] 4B on Cloudflare Workers AI; nobody in them is a real person).
- `wallpapers/`: the wallpapers of "Hình nền", for phones (1290×2796) and computers (2560×1440). `thumb/` is what the list shows, `full/` the finished pictures, `parts/` the backgrounds and cut-outs one is edited from; `manifest.json` as above. Made by `tool/wallpapers` in the app repo.

Photos are AI-generated (FLUX.2 [klein] 4B on Cloudflare Workers AI) by `tool/model_photos/cloudflare.py` in the app repo; prompts live in its `shots.json`. They show no real people.
