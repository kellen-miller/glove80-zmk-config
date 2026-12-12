# Glove80: Enthium v14 for macOS

Full [Glorious Engrammer v52](https://github.com/sunaku/glove80-keymaps/releases/tag/v52)
with [Enthium v14](https://github.com/sunaku/enthium/releases/tag/v14), configured
for macOS. Replaces the previous four-layer custom layout.

Imported from `sunaku/glove80-keymaps` commit
`d857d0a5fec0883e721230bac27db2fc9f81c93e` (v52 plus two fixes).

- Base layout: Enthium v14, including right-thumb R and left-thumb Space.
- macOS shortcuts and CAGS home-row modifiers: Control, Option, Command, Shift
  from pinky to index, mirrored on the right hand.
- Upstream timing defaults; bilateral home-row modifiers enabled.
- All 32 upstream layers, including Dvorak, Colemak, QWERTY, and Factory.
- Mouse keys enabled; standard RGB support. Per-key layer RGB is optional and
  requires the compatible firmware and configuration described upstream.
- Shift, space, and thumb forgiveness and natural scrolling remain disabled.

The [upstream guide](https://github.com/sunaku/glove80-keymaps/tree/d857d0a5fec0883e721230bac27db2fc9f81c93e#guide)
explains the layers, thumb combinations, and timing options. The
[layer diagrams](https://github.com/sunaku/glove80-keymaps/blob/d857d0a5fec0883e721230bac27db2fc9f81c93e/README/all-layer-diagrams.pdf)
show every key. Hold Magic and tap the left thumb T3 key to toggle Factory.

`config/glove80.keymap` is the firmware build input. `config/glove80.conf` enables
pointing support. `config/keymap.json` is the matching MoErgo Layout Editor
export; keep its bindings and custom behaviors synchronized with the keymap.
`config/info.json` describes physical key positions, not the active layout.

Open a pull request to run the **Build** workflow.
It builds both halves against `moergo-sc/zmk` at the commit pinned in the
workflow (Renovate moves it along `main`), combines their firmware,
and uploads the `glove80.uf2` artifact. A passing build does not flash the keyboard.

For a local build, clone `moergo-sc/zmk` into `src`, check out the pinned
commit from `.github/workflows/build.yml`, and run
`nix-build config -o combined`; the output is `combined/glove80.uf2`.

Download the build artifact, then follow
[MoErgo's flashing instructions](https://docs.moergo.com/glove80-user-guide/customizing-key-layout/#loading-new-zmk-firmware-onto-your-glove80).
When changing firmware versions, flash both halves and follow MoErgo's
configuration reset and re-pairing instructions. Choose a short filename such
as `glove80.uf2` when copying firmware from macOS.

Unicode/Emoji macros on macOS need the Unicode Hex Input source described in
the upstream guide; ordinary typing and shortcuts use your normal US input source.

The imported keymap is covered by [Sunaku's ISC license](config/LICENSE.sunaku);
the original repository files retain their existing license.

## Automatic upstream updates

`mise.toml` pins both upstreams in its `[env]` section: the Engrammer and
Enthium version tags and their exact commits. A custom regex manager in
`renovate.json` lets Renovate track them. Only `v<number>` tags count as releases, so release
candidates are skipped. Both upstreams share one grouped PR. Digest-only
updates are disabled, because the Engrammer pin deliberately sits on a fix
commit past its v52 tag. It moves only when a newer Engrammer version is
released.

When a Renovate PR changes `mise.toml`, the **Keymap regeneration** workflow
runs the updater against it. The updater imports the full Engrammer JSON, projects
Enthium's released XKB letter, punctuation and thumb mapping onto its base
layer, then runs upstream's Ruby ERB generation (`rake -B keymap.dtsi`). That
regenerates layout-dependent home-row and combo definitions before rendering
all firmware layer bindings. The macOS override, pointing configuration, and
local creator and privacy metadata survive. Unsupported upstream schemas,
keysyms, export structures, or configuration changes fail visibly.

The workflow then commits the regenerated `config/keymap.json` and
`config/glove80.keymap` to the Renovate branch. Renovate ignores that commit's
author (`gitIgnoredAuthors`), so it keeps managing the PR. When Renovate
rebases, it rebuilds the branch with only its `mise.toml` change, and the
workflow regenerates again. Generated files therefore never conflict.

Generation runs without credentials. Only the commit job uses the repository
Actions secret **`UPSTREAM_UPDATE_TOKEN`**: a fine-grained PAT scoped to this
repository with **Contents: read/write**. Pushes made with the default
`GITHUB_TOKEN` do not trigger PR validation, so this token is what lets the
firmware Build run on the regenerated commit. No token is committed here.
Merging and flashing remain manual.

Tools: mise installs Ruby (Rake ships with it) from `mise.toml`, and Rust
from `rust-toolchain.toml`. Ruby runs upstream's ERB generator. The updater
reads the pins from the environment, so run it through mise (or with mise
activated) from the repository root:

```sh
mise install
mise exec -- cargo test --locked --manifest-path updater/Cargo.toml
mise exec -- cargo run --locked --manifest-path updater/Cargo.toml -- check
mise exec -- cargo run --locked --manifest-path updater/Cargo.toml -- regenerate
```

`check` fetches the locked source commits, verifies the committed JSON and
firmware (comment and whitespace differences in generated snippets are
ignored), then tests an independent Enthium letter change through the actual
upstream generator. It writes only temporary files. `regenerate` rewrites the
two config files from the current pins after generation succeeds; review the
diff and Build results.
The introductory version links above describe the original import; `mise.toml`
is the authoritative version record after automated updates.
