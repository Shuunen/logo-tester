# Changelog

## [Unreleased]

- Updated the dependencies, pnpm to 12.28.0 and Node to 26.15.0
- Turned off the oxlint `vitest/padding-around-all` and `vitest/padding-around-expect-groups` rules and put a hyphen before the `@param` descriptions
- Added a VS Code colour scheme to tell this project window apart
- Dropped the redundant `run_install` option from the CI
- Tested the upload, the rating buttons and the button component
- Required 100% test coverage
- Added a description and a theme color to the page
- Colored the VS Code window from the theme color: title bar, activity bar, status bar, badges and active tab

## 1.0.1

- Updated all dependencies to their latest versions (shuutils 11, happy-dom 21, oxlint 1.88, oxfmt 0.73)
- Handled the `Result` returned by shuutils 11 `copyToClipboard`, so a denied clipboard no longer reads as success
- Moved to pnpm 12.14

## 1.0.0

- Migrated out of the monorepo into a standalone app
- Replaced the `@monorepo/components` AutoForm with native file inputs
- Inlined the needed `@monorepo/components` pieces into `src/components/ui/`
- Replaced `@monorepo/utils` with the published `shuutils` package
- Replaced the `@monorepo/vite-plugins` unique-mark plugin with a local one
- Switched tooling to oxlint / oxfmt / turbo / tsc, matching the recipes stack
- Showed an error message when the browser denies clipboard access
- Released the previous object URL when a logo or icon is uploaded again
- Fixed the heading outline, the intro text is a paragraph instead of an `h3`
- Lazy-loaded the below-the-fold mock-up images
- Updated all dependencies to their latest versions (vitest 5, TypeScript 7, jest-dom 7)
- Dropped `@typescript/native-preview`, TypeScript 7 ships the native compiler as `tsc`
- Moved to pnpm 12, which enforces a minimum release age on dependencies
- Held vitest at 5.0.0 and `@types/node` at 26.5.1, the newer ones are too fresh for that policy
- Renamed the `onlyBuiltDependencies` workspace setting to pnpm 12's `allowBuilds`
- Bumped the CI actions, checkout 7, setup-node 7 and cache 6
