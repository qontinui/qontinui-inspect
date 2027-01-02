# Contributing

Thanks for your interest in contributing to qontinui. This document explains how to submit changes and what you're agreeing to when you do.

**Outside pull requests are not accepted at present.** Every change to this repository comes from a branch of this repository, pushed by the maintainer or the maintainer's automation, and a pull request from a fork will not be merged. The terms and steps below are the ones that apply if outside contributions open.

## License: AGPL-3.0-or-later

This project is licensed under the **GNU Affero General Public License v3 or later** (`AGPL-3.0-or-later`). The full text is in [`LICENSE`](LICENSE).

What this means for you as a contributor:

- Anyone can use, modify, and redistribute the code under the same AGPL terms.
- If you (or anyone else) runs a modified version of qontinui as a network service, the AGPL requires you to publish your modifications under AGPL too — this is the "network copyleft" provision and the reason this project chose AGPL.
- For typical self-hosting, internal use, forking, or contributing back, AGPL is no different from GPL in practice.

If your employer has policies about contributing to AGPL projects, please confirm with them before you submit a PR.

## Contributor License Agreement (CLA)

All non-trivial contributions require signing the qontinui CLA before they can be merged. The CLA grants Joshua Spinak (the project author) the right to relicense your contribution under any future license — this is the standard open-core pattern (Apache, Google, MongoDB, GitLab all use a similar CLA) and exists so the project can adapt its license posture in the future without re-litigating contributor consent.

The CLA does **not** transfer copyright. You retain copyright in your contributions; you grant a relicensing right.

**How to sign:** follow [`CLA.md`](CLA.md) §7 — a pull request that adds your name and the date to a `CONTRIBUTORS` file. There is no CLA bot. A signature applies across all qontinui repositories.

Trivial changes (typo fixes, single-line documentation tweaks) do not require a CLA, at the maintainer's discretion.

## Code style

This repository follows these conventions:

- Edit existing files in preference to creating new ones; keep changes scoped to the task.
- No comments unless the _why_ is non-obvious. Don't narrate what well-named code already says.
- No backwards-compatibility shims unless explicitly requested.
- Format with `cargo fmt -p qontinui-inspect`, lint with `cargo clippy -p qontinui-inspect --all-targets -- -D warnings`, type-check with `cargo check -p qontinui-inspect --all-targets`, and test with `cargo test -p qontinui-inspect` (the unit tests are `#[cfg(test)]` modules under `src/`). Keep the `-p qontinui-inspect`: the path dependency on `../qontinui-runner/src-tauri` brings qontinui-runner and qontinui-schemas into the build, and `cargo fmt --all` would reformat their sources too. The repository carries no `rustfmt.toml` or `clippy.toml`, so it sets no overrides. All four need the sibling checkouts described in the README's Layout requirement section.
- The `qontinui CI` workflow (`.github/workflows/qontinui-ci.yml`) runs on every pull request and on pushes to `main` and the `merge-candidate*` branches. Its one job, `build`, first checks `design/` (next bullet), then runs `cargo fmt -p qontinui-inspect -- --check` and the clippy, check and test commands above, on Rust 1.95.0. `pre-commit run --all-files` (`.pre-commit-config.yaml`) runs the YAML, JSON, TOML, large-file and merge-conflict checks plus `cargo clippy -- -D warnings` (without `--all-targets`), but not `cargo fmt` or the tests, so run those yourself before opening a pull request.
- Style values (colours, typefaces, sizes, spacing), pictures, videos and fonts: see "Style values and pictures" below.

### Style values and pictures

`design/language.dtcg.json` holds the style values. `src-frontend/styles.css` and `src-frontend/overlay.html` read them as `var(--dk-…)`. `design/assets.json` says what each picture, video and font is. design-kit writes `src-frontend/tokens/` and `design/compiled.json`; never edit those by hand.

Run every command from the repository root. Install design-kit once (Node 20 or later; CI uses 22):

```bash
npm ci --prefix design/kit
```

To change a style value, edit `design/language.dtcg.json`, then compile:

```bash
design/kit/node_modules/.bin/design-kit compile --out src-frontend/tokens
```

To add a picture, a video or a font:

1. Put the file in `src-frontend/media/<category>/`. The category is `brand`, `icons`, `images`, `video` or `fonts`. Everything in `src-frontend/` ships inside the app.
2. Add its entry to `files` in `design/assets.json`. Leave out `sha256` and `bytes`; step 3 fills them. CI refuses a new file unless the entry says where it comes from (`origin`), by what right it is used (`licence`) and whether AI made it (`ai_generated`). A font needs `family` and takes no `alt`. An example for a picture:

   ```json
   {
     "path": "src-frontend/media/images/no-target.png",
     "category": "images",
     "title": "No target",
     "used_for": "Shown while no application is being inspected.",
     "alt": "An empty window",
     "origin": "created",
     "licence": "own",
     "ai_generated": false
   }
   ```

3. Run these in this order, and commit what they write:

   ```bash
   git add src-frontend/media
   design/kit/node_modules/.bin/design-kit assets sync
   design/kit/node_modules/.bin/design-kit compile --out src-frontend/tokens
   design/kit/node_modules/.bin/design-kit assets check
   ```

After replacing a picture, correct its entry too. The app's icon files stay in `icons/`, where `tauri.conf.json` names them; their entries are under `framework_placed`.

## Submitting a change

1. Fork the repository and create a feature branch.
2. Make your change. Add tests where appropriate.
3. Run the local checks (format, lint, type-check, tests) — the Code style section above names the commands.
4. Open a pull request against `main`. Describe the _why_ in the PR body, not the _what_ — the diff already shows the _what_.
5. Sign the CLA as [`CLA.md`](CLA.md) §7 describes, if you have not signed it already.
6. A maintainer will review. Expect feedback; we keep the bar high because every change becomes part of the shipped product.

## Reporting bugs / requesting features

Open a GitHub issue. For security vulnerabilities, please email the maintainers directly rather than filing a public issue.

## Code of conduct

Be kind. Be specific. No harassment. Discussions stay on the technical merits.
