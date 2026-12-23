# AGENTS.md

## Project Overview

This is an Rspress plugin that integrates the Figtree font family into Rspress websites. The plugin handles font loading, preloading, and CSS configuration automatically.

**Repository**: [maccuaa/rspress-plugin-font-figtree](https://github.com/maccuaa/rspress-plugin-font-figtree)

## Tech Stack

- **Language**: TypeScript
- **Build Tool**: Bun (`bun build --dts`)
- **Package Manager**: npm/bun
- **Linter/Formatter**: Bun (`bun lint`, `bun fmt`)
- **Testing**: Bun test runner with an Rspress fixture site
- **Font Source**: @fontsource-variable/figtree
- **Target Framework**: Rspress 2 (peer dependency `@rspress/core@^2.0.0`)

## Project Structure

```
.
├── src/
│   └── index.ts           # Main plugin entry point
├── static/
│   └── figtree.css        # Custom font CSS configurations
├── dist/                  # Build output (generated)
├── test/
│   ├── build.test.ts      # Integration test: builds the fixture site with the plugin
│   ├── types.test.ts      # Checks the published type declarations
│   └── fixture/           # Minimal Rspress site that imports the built plugin
├── bunfig.toml            # Bun configuration (install, lint and format settings)
├── tsconfig.json          # TypeScript configuration
└── package.json           # Package metadata and scripts
```

## Development Workflow

### Setup

```bash
bun install
```

### Development

```bash
bun run dev          # Watch mode for development
```

### Build

```bash
bun run build        # Production build
```

### Linting

```bash
bun run lint         # Lint with bun lint
bun run format       # Format the code and sort imports (bun fmt); add --check to only check
bun run fix          # Apply lint fixes, then format
bun run ci           # Lint, check formatting and run the test, as CI does
```

### Testing

```bash
bun run test         # Build the plugin, then build the fixture site and check its output
```

The test runs `rspress build`, so it needs a Node.js version supported by Rspress 2 (`^20.19.0 || >=22.12.0`).

## Key Implementation Details

### Plugin Architecture

The plugin (`src/index.ts`) exports a `pluginFontFigtree` function that returns an `RspressPlugin` object (the type comes from the `@rspress/core` peer dependency). It configures:

1. **Font Loading**: Loads the Figtree variable font (upright and italic) from `@fontsource-variable/figtree`
2. **Custom CSS**: Applies custom styling from `static/figtree.css`
3. **Performance**: Preloads only the Latin upright `.woff2` file to reduce FOUT (Flash of Unstyled Text). The other subsets (Latin Extended, italics) load on demand through `unicode-range`; preloading them would download them on every page. Sites that want more can extend `builderConfig.performance.preload.include` (documented in the README and covered by `test/fixture/rspress.preload-latin-ext.config.ts`)

### Build Configuration

- `bun build --dts` type-checks `src/`, bundles it and writes the type definitions. `--packages external` keeps packages out of the bundle
- Outputs ESM modules to `dist/`. Bun doesn't lower syntax, so `src/` must only use syntax that Rspress 2's Node.js versions (`^20.19.0 || >=22.12.0`) support
- Includes type definitions. The build script deletes `dist/index.aot.ts`, which `--dts` also writes until [oven-sh/bun#51167](https://github.com/oven-sh/bun/issues/51167) is fixed
- Bundles both `dist/` and `static/` directories in published package

## Common Tasks for AI Agents

### Adding Features

- Modify `src/index.ts` for plugin logic changes
- Update `static/figtree.css` for font styling adjustments
- Ensure TypeScript types are preserved

### Testing Changes

- Run `bun run build` to verify builds successfully
- Run `bun run lint` to ensure code quality
- Run `bun run test` to build the fixture site with the plugin and check the output
- Test in a sample Rspress project by installing locally

### Publishing

- This project uses Release Please (`.github/workflows/release-please.yml`)
- Version bumps are automated via conventional commits

### Dependencies

- Keep `@fontsource-variable/figtree` updated for latest font versions
- `@rspress/core` is a peer dependency (`^2.0.0`, so only Rspress 2 is supported) and a pinned devDependency (used for the `RspressPlugin` type and the integration test). Change the peer range only when moving to a new Rspress major, as a breaking change
- All other dependencies are dev-only

## Coding Standards

- **Style**: Enforced by `bun lint` and `bun fmt` (see the `[lint]` and `[fmt]` sections of `bunfig.toml`)
- **TypeScript**: Strict mode enabled
- **Imports**: Use ESM syntax
- **Paths**: Use `node:` protocol for Node.js built-ins

## Testing Strategy

This plugin is covered by an integration test (`test/build.test.ts`, run with `bun test`) that:

- Builds a minimal Rspress 2.x site (`test/fixture`) whose config imports the built `dist/`
- Checks the emitted font files, preload tags, `@font-face` rules and the `--rp-font-family-base` override
- Builds the same site with the README's preload override to check it still works

A second test (`test/types.test.ts`) checks that every package imported by the published `dist/index.d.ts` is a declared dependency or peer, and that Rspress's `defineConfig` accepts the plugin (type-checked with `bun check`).

Beyond that, it relies on:

- Build-time validation (type-checking in `bun build --dts`, publint in CI)
- Runtime testing in actual Rspress projects
- Rspress 1.x is not supported (stay on `rspress-plugin-font-figtree@1`)
- No unit test framework is configured

## Gotchas

1. The Figtree CSS and font files come from `@fontsource-variable/figtree`, located with Node module resolution (`require.resolve`) so nested, pnpm and linked installs all work. Never derive its path from the plugin's own location
2. Preloading configuration is crucial for preventing font flickering
3. The plugin must be compatible with Rspress's builder configuration API
4. Every package imported by `dist/index.d.ts` must be a declared `dependency` or `peerDependency`: consumers under strict package managers (e.g. `pnpm --hoist=false`) cannot resolve anything else. `test/types.test.ts` enforces this

## References

- [Rspress Plugin API](https://rspress.dev/plugin/system/plugin-api.html)
- [Fontsource Documentation](https://fontsource.org/)
- [Figtree Font Specimen](https://fonts.google.com/specimen/Figtree)
