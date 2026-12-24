# Showcase

Every image is real program output, generated offline with no network and no keys. Test data is invented and keeps the real upstream layout.

```sh
docs/showcase/make-screenshots.sh           # both stages
docs/showcase/make-screenshots.sh --text    # run the commands (needs cargo)
docs/showcase/make-screenshots.sh --render  # SVG and PNG (needs rsvg-convert, from librsvg)
```

## Rent and income figures decoded from invented responses

```sh
cargo run -q --example showcase
```

![Rent and income figures decoded from invented responses](showcase/showcase.png)
