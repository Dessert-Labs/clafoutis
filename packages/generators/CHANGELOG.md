# @clafoutis/generators

## 1.2.1

### Patch Changes

- 0bd9575: Tailwind: a token that is also a prefix of another ("accent-fill" and "accent-fill-hover") no longer crashes generation. The bare value goes under Tailwind's `DEFAULT` key.

## 1.2.0

### Minor Changes

- e932360: Add comprehensive motion timing token support with DTCG-safe primitives.
  - Remove misleading `bounce` easing preset from starter motion templates.
  - Add `delay` token group (duration-typed) for stagger/choreography primitives.
  - Add `string` token support in studio-core validation/types to support timing-function strings like `steps(...)` and `linear(...)`.
  - Expand starter easing presets with `steps(...)` and multi-stop `linear(...)` options.
  - Map `delay` tokens to Tailwind `transitionDelay` output in generators.

## 1.1.0

### Minor Changes

- 981c701: Add first-class motion token support (duration and cubicBezier).

  **`@clafoutis/generators`**
  - Register `cubicBezier/css` StyleDictionary transform — converts `[0.4, 0, 0.2, 1]` arrays to valid `cubic-bezier(0.4, 0, 0.2, 1)` CSS function strings. Without this, cubicBezier token values were emitted as broken comma-joined arrays.
  - Generate `motion-reduced.css` — a `@media (prefers-reduced-motion: reduce)` block that automatically zeroes all `duration` tokens, imported from `index.css` alongside `base.css` and `dark.css`.
  - Map `duration.*` tokens to `transitionDuration` and `easing.*` tokens to `transitionTimingFunction` in the generated `tailwind.base.js` config, enabling classes like `duration-fast` and `ease-out` backed by CSS custom properties.

  **`@clafoutis/cli`**
  - Add `tokens/motion/base.json` starter template with a comprehensive set of motion primitives and semantic presets:
    - 8 duration tokens: `none`, `instant`, `fast`, `moderate`, `normal`, `slow`, `deliberate`, `leisurely`
    - 10 easing tokens: `linear`, `default`, `in`, `out`, `inOut`, `spring`, `bounce`, `snappy`, `gentle`, `expressive`
    - 7 semantic motion presets referencing the primitives: `micro`, `small`, `expand`, `enter`, `exit`, `page`, `loading`
  - This template is included when running `clafoutis init --producer`.

## 1.0.5

### Patch Changes

- 39f80c1: Fix generator cwd handling so `clafoutis generate --cwd <path>` always reads tokens and writes output relative to the provided working directory instead of the process root.

  Update the default starter badge tokens to use semantic state colors (info/success/warning/error) rather than slate-heavy values, improving out-of-the-box badge appearance.

## 1.0.4

### Patch Changes

- 226b446: **generators:** Fix color/spaceRGB transform to preserve alpha channel. Transparent and rgba color values were being output as solid black (0 0 0) because the alpha component was silently dropped. Now outputs modern CSS `r g b / a` syntax (e.g., `0 0 0 / 0` for transparent, `0 0 0 / 0.5` for semi-transparent overlays).

  **cli:** Redesign default token templates with a comprehensive color system featuring 30 color scales with light and dark variants, expanded semantic tokens (overlays, disabled states, focus rings, feedback states), and component-level tokens for all standard UI components. Token templates restructured from inline definitions to separate JSON files.

## 1.0.3

### Patch Changes

- 54b87e4: Fix dark.css not being generated when semantic tokens exist in both light and dark modes

  The Tailwind generator now correctly outputs dark.css by loading base tokens first, then dark tokens, ensuring dark values take precedence over light values for tokens defined in both files.

## 1.0.2

### Patch Changes

- a263304: Fix Tailwind generator outputting `color` instead of `colors` in theme.extend

  The generator was putting color tokens under `theme.extend.color` but Tailwind expects `theme.extend.colors`. This prevented using Tailwind utility classes like `bg-primary-500` or `text-neutral-900`.

## 1.0.1

### Patch Changes

- Updated dependencies [a5b006a]
  - @clafoutis/shared@1.0.0

## 1.0.0

### Major Changes

- 5631750: Clafoutis v2 - Full CLI for GitOps-powered design token generation and distribution.

  This release transforms Clafoutis from a standalone token generator into a full-featured npm package with CLI. It introduces a producer/consumer workflow where design system maintainers generate tokens and publish via GitHub Releases, and application developers sync specific versions into their projects.

  **New Features:**
  - Interactive setup wizard with `@clack/prompts` for guided producer/consumer configuration
  - Three CLI commands: `init`, `generate`, and `sync`
  - Multi-select generator selection (Tailwind, Figma) with custom plugin support
  - Starter token templates automatically created for new producers
  - GitHub Actions workflow template for automated releases
  - `--dry-run`, `--force`, and `--non-interactive` flags for all commands
  - Wizard prompts when running `generate` or `sync` without config
  - Config validation with JSON schema using `ajv`
  - Warnings for unknown/deprecated config fields
  - Structured error handling with actionable suggestions
  - Version pinning with `"latest"` resolution support
  - Caching to avoid redundant downloads
  - Private repository support via `CLAFOUTIS_REPO_TOKEN`
  - Shell completions for bash and zsh
  - Comprehensive test suite (118 tests)

  **Infrastructure:**
  - Restructured to Turborepo monorepo with pnpm workspaces
  - Shared ESLint, Prettier, and Vitest configurations
  - Makefile task runner
  - Husky pre-commit hooks
  - Changesets for versioning and changelog generation
  - Automated npm publishing via GitHub Actions

  **Breaking Changes:**
  - Package renamed from `claf` to `@clafoutis/cli`
  - Configuration files moved to `.clafoutis/` directory
  - Environment variable changed from `GITHUB_TOKEN` to `CLAFOUTIS_REPO_TOKEN`
  - Old `pnpm run generate` scripts removed - use `npx clafoutis generate` instead
