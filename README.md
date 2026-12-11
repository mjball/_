# _

Hotlinkable GIFs, images and videos, served by GitHub Pages at `https://mjball.github.io/_/<file>`.

Files are uploaded with [`gifhost`](gifhost), which commits them here, copies the URL and waits for Pages to deploy.

```bash
ln -s ~/.local/share/gifhost/_/gifhost ~/.local/bin/gifhost   # after the first run clones this repo
gifhost party-parrot.gif          # copies https://mjball.github.io/_/party-parrot-1a2b3c4.gif
gifhost -m demo.gif               # copies ![](https://mjball.github.io/_/demo-5d6e7f8.gif)
gifhost --install-alfred          # adds an "Upload to GitHub Pages" Alfred file action
```

Names are `<slugified name>-<first 7 hex chars of the SHA-256>.<ext>`, so uploading the same file twice gives the same URL. GitHub rejects files over 100 MB.
