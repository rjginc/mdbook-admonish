# RJG mirror of mdbook-admonish

This repository is an RJG-controlled **mirror**, not an actively maintained fork.
It exists so RJG documentation toolchains can pin a known mdBook-0.5-compatible revision of `mdbook-admonish` from a source we control, while upstream has no compatible release.
Issues and pull requests are disabled here on purpose; development conversation belongs upstream.

## Provenance

- Upstream: <https://github.com/tommilligan/mdbook-admonish> (MIT, © Tom Milligan).
- The mdBook 0.5 compatibility work comes from [upstream PR #235](https://github.com/tommilligan/mdbook-admonish/pull/235) by padamson, fetched from the [`feat/mdbook-0.5-compat`](https://github.com/padamson/mdbook-admonish/tree/feat/mdbook-0.5-compat) branch of their fork on 2026-12-20.
- Upstream tracking issue for the incompatibility: [#233](https://github.com/tommilligan/mdbook-admonish/issues/233) (mdBook 0.5 changed the preprocessor interface; `mdbook-admonish` 1.20.0, the last upstream release as of December 2026, predates it and fails with "Unable to parse the input").

## Pinned revision

| Ref | Meaning |
| --- | --- |
| `f67dc47c24bc48dada3ae4decf055fdd6ba4a4ed` | The PR #235 commit under evaluation; consumers pin this full SHA. |
| `rjg/eval-f67dc47` | Protected annotated tag marking that commit as the evaluation candidate. |
| `rjg-main` | Default branch: the pinned commit plus RJG-local files such as this one. |

Tags under `rjg/*` are protected and immutable.
When the acceptance checks pass (defined in the `architecture` repository's ADR 0001, *Mirror mdbook-admonish under RJGINC*), the validated commit receives a second tag, `rjg/validated-<shortsha>` — existing tags are never moved or renamed.
Any subsequent candidate follows the same pattern: fetch, tag as `rjg/eval-<shortsha>`, validate, then tag as `rjg/validated-<shortsha>`.

## Supported versions

- mdBook **0.5.4** with the pinned commit above. No other pairing has been evaluated.
- Upstream commits on this repository's other branches (mirrored from upstream) carry no RJG support statement at all.

## Local patches

None.
RJG-local changes, if ever needed, land only on `rjg-main` (or branches under `rjg/`), never on mirrored upstream branches, so the diff against upstream stays a `git log f67dc47..rjg-main` away.

## License and notices

Upstream's [MIT license](LICENSE) and copyright notices are retained unchanged, as are the bundled third-party notices in [licenses/](licenses/) (material-design-icons, mdbook-mermaid, mkdocs-material).
Review the CSS and icon terms before redistributing rendered output outside RJG.

## Retirement criteria

This mirror retires when an official upstream release:

1. is compatible with the mdBook 0.5 line we ship, and
2. passes the same acceptance checks as the pinned commit, and
3. is available through our required installation paths (nixpkgs, crates.io, and the Docker builder stage).

Recheck upstream quarterly (tracked in the `architecture` repository).
On retirement, consumers repoint to the official release and this repository is archived — not deleted, so historical builds keep resolving.
