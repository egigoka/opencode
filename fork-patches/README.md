# Fork patches for OpenCode dev

The fork tracks upstream `dev`. This port targets upstream `v2.6.0`
(commit `9399e28ed575268f8fedd04d790b7c32c0352b54`, cli `2.6.0`). The fork's
branch remains `dev`.

| Patch                            | Decision | Reason                                                                                                                                            |
| -------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 001: TUI launch update check     | Ported   | v2.6.0 still runs the updater immediately. Delay its first automatic check by ten minutes. Keep periodic checks and manual updates.                   |
| 002: Desktop launch update check | Removed  | v2.6.0 removed the desktop updater that this patch modified.                                                                                          |
| 003: TUI padding                 | Ported   | v2.6.0 still uses the wider spacing. Reduce horizontal padding and prompt chrome, and update width calculations and snapshots.                        |
| 004: MCP format warnings         | Ported   | The v2.6.0 MCP SDK still bundles Ajv. Its default validator still prints warnings for `uint32`. Keep the tolerant validator with the new SDK imports. |

The padding patch retains vertical padding on user messages. Removing that padding
breaks one-line scrolling and the jump-to-latest indicator in v2.6.0's history tests.
Inline tool rendering moved into `packages/tui/src/routes/session/message-parts.tsx`;
the patch includes that file.

The MCP validator keeps the SDK's schema-dialect dispatch. It strips protobuf
formats that Ajv does not know (`uint32`, `uint64`, `int32`, `int64`, `float`,
`double`) before delegating; validation is otherwise unchanged. Tests cover
draft-07, 2019-09, and 2020-12, including required fields, integer types, email
formats, and preservation of the server's original schema.

## Apply and verify

Use the Bun version in the upstream root `packageManager` field, currently `1.4.4`.

Apply the patches in filename order to a clean upstream checkout:

```sh
for patch in /path/to/fork-patches/*.patch; do
  git apply --check "$patch"
  git apply "$patch"
done
bun install --frozen-lockfile
```

Run `bun typecheck` from each changed package: `packages/cli`, `packages/core`, and
`packages/tui`. Run tests from those package directories, never the repository root.

The daily-release workflow checks out upstream `dev`, applies these patches, and
builds `packages/cli`. It packages the resulting `cli-*` directories as
`opencode-*.zip` or `opencode-*.tar.gz`, preserving compatibility with `install.sh`.

Dialogs moved to the shared `DialogLayout` component, which defaults to a
3-cell side inset with an optional `inset` prop. The padding patch passes
`inset={1}` to the fork-touched dialogs and replaces the list-inset constants
with `1` in the same spots; rows keep the experiment-gated new-designs values.
`DialogBleed` gained an optional `inset` prop so the band still spans the
narrowed padding. The select content-width budget is now a flat `- 7`.
The dialog and prompt top padding and the prompt's extra bottom border are
removed, and the prompt placeholder width uses `Math.min(75, width - 2) - 3`.

Upstream v2.6.0 removed the dialog-select ellipsis block and the 44-column
`app-lifecycle.test.tsx` variant, so the padding patch omits those hunks.
The inline tool-wrap snapshot and dialog-select width expectations were
updated for the narrower layout. The dialog-integration OAuth notice checks
flatten whitespace and normalize hyphen line wraps; `session-user-link.test.tsx`
finds the `Then reply` row instead of assuming the tail row.

Known failures with these patches applied: `diff-viewer.test.tsx` tests the
selectable base at 50 and 160 columns; they fail because the fork's
non-new-designs rows put titles of the current row one cell right of unmarked
rows.
