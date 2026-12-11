# _

Hotlinkable GIFs, images and videos, served by GitHub Pages at `https://mjball.github.io/_/<file>`.

Files are uploaded with [`cdn`](cdn), which commits them here, copies the URL and waits for Pages to deploy.

```bash
ln -s ~/.local/share/cdn/_/cdn ~/.local/bin/cdn   # after the first run clones this repo
cdn party-parrot.gif          # copies https://mjball.github.io/_/party-parrot-1a2b3c4.gif
cdn -m demo.gif               # copies ![](https://mjball.github.io/_/demo-5d6e7f8.gif)
cdn --install-alfred          # adds the cdn keyword and an "Upload to GitHub Pages" file action to Alfred
```

In Alfred, `cdn` uploads whatever is selected in Finder, and `cdn <path>` uploads a typed path. Shift+Return copies markdown.

Names are `<slugified name>-<first 7 hex chars of the SHA-256>.<ext>`, so uploading the same file twice gives the same URL. GitHub rejects files over 100 MB.
