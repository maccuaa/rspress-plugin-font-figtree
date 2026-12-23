# rspress-plugin-font-figtree

Use Figtree as the default font in your Rspress website.

[![npm version](https://img.shields.io/npm/v/rspress-plugin-font-figtree?style=flat-square)](https://www.npmjs.com/package/rspress-plugin-font-figtree)
[![license](https://img.shields.io/github/license/maccuaa/rspress-plugin-font-figtree?style=flat-square)](https://github.com/maccuaa/rspress-plugin-font-figtree/blob/main/LICENSE)

## Features

- 🚀 Automatic font loading via [@fontsource-variable/figtree](https://fontsource.org/fonts/figtree)
- ⚡ Smart preloading to prevent FOUT (Flash of Unstyled Text)
- 🎨 Variable font support for flexible typography, including true italics
- 📦 Zero configuration required

## About

Figtree is a clean yet friendly geometric sans serif font designed for usage in web and mobile apps. Its versatile nature makes it suitable for both body text and headings, with a variable font that offers flexible weight adjustments.

See [Google Fonts - Figtree](https://fonts.google.com/specimen/Figtree/about) for more details.

## Installation

Install the plugin as a dev dependency:

```bash
# npm
npm add rspress-plugin-font-figtree -D

# bun
bun add rspress-plugin-font-figtree -D

# pnpm
pnpm add rspress-plugin-font-figtree -D

# yarn
yarn add rspress-plugin-font-figtree -D
```

## Usage

Add the plugin to your `rspress.config.ts`:

```ts
import { defineConfig } from "@rspress/core";
import { pluginFontFigtree } from "rspress-plugin-font-figtree";

export default defineConfig({
  plugins: [pluginFontFigtree()],
});
```

This plugin requires Rspress 2. On Rspress 1.x, use `rspress-plugin-font-figtree@1`.

That's it! Figtree will now be used as the default font throughout your Rspress site.

## How It Works

This plugin automatically:

1. **Loads the Figtree variable font** (upright and italic) from `@fontsource-variable/figtree`
2. **Applies custom CSS styling** to set Figtree as the default font family
3. **Preloads the main font file** (Latin, upright) so body text renders in Figtree right away. The other subsets (Latin Extended, italics) are loaded by the browser only when a page uses them

## Requirements

- **Rspress**: 2.x. On Rspress 1.x, use `rspress-plugin-font-figtree@1`.
- **Node.js**: whatever Rspress 2 requires (`^20.19.0 || >=22.12.0`).

## Troubleshooting

### Fonts not loading

If fonts aren't appearing, ensure that:

- The plugin is properly imported and added to the `plugins` array
- Your build completed successfully without errors
- Check browser DevTools Network tab to verify font files are loading

### Font flickering (FOUT)

If you see a flash of unstyled text, the preloading configuration may not be working. This is rare but can happen if:

- You're using a custom build configuration that overrides the plugin's settings
- There's a version mismatch with Rspress

### Accented characters flash in a fallback font

Only the Latin upright font is preloaded. Pages that use Latin Extended characters (for example Polish, Czech, Romanian or Vietnamese) fetch that subset on demand, so those characters can briefly render in a fallback font. To preload it as well, add this to your `rspress.config.ts`:

```ts
export default defineConfig({
  plugins: [pluginFontFigtree()],
  builderConfig: {
    performance: {
      preload: { include: [/figtree-latin-ext-wght-normal/] },
    },
  },
});
```

## Development

To contribute or test locally:

```bash
# Clone the repository
git clone https://github.com/maccuaa/rspress-plugin-font-figtree.git
cd rspress-plugin-font-figtree

# Install dependencies
bun install

# Build the plugin
bun run build

# Run in watch mode
bun run dev

# Lint
bun run lint

# Format the code (add --check to only check)
bun run format

# Apply lint fixes, then format
bun run fix

# Lint, check formatting and run the integration test, as CI does
bun run ci

# Run the integration test (builds the plugin, then a fixture Rspress site)
bun run test
```

## Related

Looking for other font plugins? Check out:

- [rspress-plugin-font-open-sans](https://github.com/rstackjs/rspress-plugin-font-open-sans)

## License

MIT © [Andrew MacCuaig](https://github.com/maccuaa)
