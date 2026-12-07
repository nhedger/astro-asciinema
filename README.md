# Astro Asciinema

[![npm version](https://npmx.dev/api/registry/badge/version/astro-asciinema?color=bfdbfe&labelColor=404040)](https://npmx.dev/package/astro-asciinema)
[![monthly downloads](https://npmx.dev/api/registry/badge/downloads/astro-asciinema?color=fed7aa&labelColor=404040)](https://npmx.dev/package/astro-asciinema)
[![license](https://npmx.dev/api/registry/badge/license/astro-asciinema?color=bbf7d0&labelColor=404040)](https://npmx.dev/package/astro-asciinema)

Astro integration and component for embedding terminal recordings with
[asciinema player](https://docs.asciinema.org/manual/player/).

- Works in Astro and MDX files
- Imports local `.cast` files as typed Vite assets
- Keeps the player in sync with your site's light and dark themes, without
  losing the playback position

## Install

Requires Astro 7.

```sh
npm i astro-asciinema
```

Add the integration to `astro.config.ts`. It registers `.cast` files as Vite
assets and declares their TypeScript module.

```ts
import { defineConfig } from "astro/config";
import asciinema from "astro-asciinema";

export default defineConfig({
	integrations: [asciinema()],
});
```

## Usage

Import a recording and pass it to the `Asciinema` component:

```astro
---
import { Asciinema } from "astro-asciinema";
import Demo from "./demo.cast";
---

<Asciinema src={Demo} options={{ autoPlay: true, speed: 2 }} />
```

### Props

| Prop | Type | Description |
| --- | --- | --- |
| `src` | `string` | **Required.** URL of the recording. Import local files that don't end in `.cast` with `?url`. |
| `options` | `Omit<Options, "logger">` | [Player options](https://docs.asciinema.org/manual/player/options/). Must be serializable. |
| `theme-source` | see [Theme watching](#theme-watching) | What to watch for theme changes. Defaults to `"media"`. |
| `class` | `string` | Class name applied to the `<astro-asciinema>` element. |

## Theme watching

Asciinema player reads a custom theme's colors only when it mounts, so it doesn't
follow your site when the color scheme changes. The component watches for that
change and remounts the player, preserving the playback time and resuming the
recording if it was playing.

Set `theme-source` to match how your site switches themes:

| `theme-source` | Watches |
| --- | --- |
| `"media"` (default) | `(prefers-color-scheme: dark)` |
| `"class"` | The `dark` class on `<html>` |
| `{ class: "night" }` | A custom class on `<html>` |
| `"data-theme"` | The `data-theme` attribute on `<html>` |
| `{ attribute: "data-color-scheme" }` | A custom attribute on `<html>` |
| `false` | Nothing, for players that use a single theme |

Then define both palettes under the same theme name, and select it with
`options.theme`. For example, with a `dark` class:

```css
.asciinema-player-theme-site {
	--term-color-foreground: #171717;
	--term-color-background: #f5f5f5;
}

html.dark .asciinema-player-theme-site {
	--term-color-foreground: #f5f5f5;
	--term-color-background: #262626;
}
```

```astro
<Asciinema src={Demo} options={{ theme: "site" }} theme-source="class" />
```

A real theme should also define the ANSI colors. See
[custom themes](https://docs.asciinema.org/manual/player/themes/#custom-themes)
in the asciinema documentation.

## License

This project is licensed under the [MIT License](./LICENSE).

Copyright (c) 2026 Nicolas Hedger.
