# install
If you didn't know, you have to run `git clone <repo>` to clone a repo, although I would be worried if you run gentoo and don't know this already.
This guide assumes you already have your themes working, if you don't want a whole new theme, you can just copy watermark.png to `/usr/share/plymouth/themes/spinner/watermark.png`
I recommend you just delete .git with `rm -rf .git` to not make anything go wrong. then run `cd ..` and `cp gentoo-spinner-plymouth /usr/share/plymouth/themes/gentoo-spinner` and run `plymouth-set-default-theme gentoo-spinner`.
