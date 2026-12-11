# _

Hotlinkable GIFs, images and videos, served by GitHub Pages at `https://mjball.github.io/_/<file>`.

Files are uploaded with [`cdn`](cdn), which commits them here, copies the URL and waits for Pages to deploy.

```bash
ln -s ~/.local/share/cdn/_/cdn ~/.local/bin/cdn   # after the first run clones this repo
cdn party-parrot.gif          # copies https://mjball.github.io/_/clean-slinky-bat.gif
cdn -m demo.gif               # copies ![](https://mjball.github.io/_/super-ruby-anchovy.gif)
cdn --install-alfred          # adds the cdn keyword and an "Upload to GitHub Pages" file action to Alfred
```

In Alfred, `cdn` uploads whatever is selected in Finder, and `cdn <path>` uploads a typed path. Shift+Return copies markdown.

Names are two adjectives and an animal picked from the file's SHA-256, like `clean-slinky-bat.gif`, so uploading the same file twice gives the same URL. If a different file already has that name, the next part of the hash picks another one. GitHub rejects files over 100 MB.
