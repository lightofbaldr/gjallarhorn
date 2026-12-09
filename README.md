# Gjallarhorn

A terminal-style live view of what a home lab's firewall sees and blocks. It shows where
attacks come from, but never an address.

In Norse myth, Gjallarhorn is the horn Heimdall sounds when attackers approach.

## Status

Early. This repository holds the interface on its own: the page shell, the animated background
and a sample terminal. No feed is connected yet, and the text in the terminal is placeholder
text, not data.

## Stack

- SvelteKit and Svelte 5, built as a static site
- Tailwind CSS 4
- Geist and Geist Mono

## Run it

```sh
pnpm install
pnpm dev        # development server
pnpm check      # type and Svelte checks
pnpm build      # static site in build/
pnpm preview    # serve the built site
```

## Credits

The glyph matrix and terminal components are adapted from
[SikandarJODD/animations](https://github.com/SikandarJODD/animations) (MIT). See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licence

Apache-2.0. See [LICENSE](LICENSE).
