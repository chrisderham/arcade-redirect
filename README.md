# arcade-redirect

An easy address for [Arcade Shed](https://github.com/chrisderham/arcade-shed): `arcade.derham.me.uk` opens
`https://chrisderham.github.io/arcade-shed/`.

The app itself stays at its own address, because an installed copy and its best scores are tied to it. To send this
address somewhere else, change the web address in `index.html` (`404.html` is a copy of it, so any path works too).

The domain needs one DNS record: a CNAME for `arcade` pointing to `chrisderham.github.io`.
