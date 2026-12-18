# _

Hotlinkable images and animations, served by GitHub Pages from [`docs/`](docs) at `https://mjball.github.io/_/<file>`.

Files are uploaded with [`cdn`](cdn), which commits them to `docs/`, copies the URL and waits for Pages to deploy. GIFs and videos become animated WebP at quality 90. A GIF is also encoded as lossless WebP, which keeps every pixel, and that copy is used when it's smaller. It usually is, since a GIF has at most 256 colors a frame and is often dithered, and lossy WebP spends a lot of bytes on dither noise. When that's over the ~5 MB cap of GitHub's image proxy (camo), which applies to every external image in issues, PRs and comments, a second copy named `<name>-github.webp` is made to fit: quality 80, then 70, then a smaller picture. That copy is the one copied to the clipboard. Frame rate and frame timing are kept; audio is dropped.

```bash
ln -s ~/.local/share/cdn/_/cdn ~/.local/bin/cdn   # after the first run clones this repo
cdn clip.mp4             # copies https://mjball.github.io/_/lanky-magic-cub-github.webp
cdn -m demo.gif          # copies ![](https://mjball.github.io/_/caring-gallant-snake-github.webp)
cdn --install-alfred     # imports the Alfred workflow in alfred/
```

In Alfred, `cdn` uploads whatever is selected in Finder, and `cdn <path>` uploads a typed path. Shift+Return copies markdown. While an upload runs, `cdn` shows its progress; afterwards it lists every link for copying.

Names are two adjectives and an animal picked from the source file's SHA-256, like `lanky-magic-cub`. [`index.tsv`](index.tsv) records each source's hash and the files made from it, so uploading the same source again returns the same links without converting. If a different file already has a name, the next part of the hash picks another one. GitHub rejects files over 100 MB, so a full-quality copy bigger than that is skipped.

Needs `gh` logged in as `mjball`, plus `ffmpeg`, `img2webp` (from `webp`) and `jq`.
