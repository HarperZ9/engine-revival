<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HarperZ9/engine-revival/main/docs/art/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/HarperZ9/engine-revival/main/docs/art/hero-light.svg" alt="engine-revival: Triage lost game engines into evidence-backed revival records. A chain of small linked squares, each holding a few ruled lines, winds inward to a bright core." width="100%">
</picture>

# engine-revival

The evidence-backed catalogue and restoration harness hub for lost rendering and game engines: who built each engine, what survives in public under verified licences, and how authorized sources are rebuilt rung by rung.

**Read it as a site: [harperz9.github.io/engine-revival](https://harperz9.github.io/engine-revival/)**

[![version: 0.12.0](https://img.shields.io/badge/version-0.12.0-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/engine-revival/releases/latest)
[![CI](https://github.com/HarperZ9/engine-revival/actions/workflows/ci.yml/badge.svg)](https://github.com/HarperZ9/engine-revival/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/engine-revival/blob/main/LICENSE)
![python 3.11+](https://img.shields.io/badge/python-3.11%2B-e6e1d6?style=flat-square&labelColor=1a1712)

## Tools Are Philosophy

Decades of real-time graphics engineering sit scattered across dead FTP mirrors, abandoned SDK notes, and ambiguous license lore. Attempting to revive historic engines without explicit provenance risks either losing open computing heritage forever or contaminating clean-room work with restricted code. `engine-revival` serves reproducible archival stewardship and rights-clean engineering honesty: active upstream maintainers are linked rather than forked, unresolved rights stay metadata-only dossiers enforced by an automated public-clean audit, and every restoration rung earns its status through deterministic out-of-tree CMake/CTest harnesses where checking is cheaper than lying.

`engine-revival` serves as the graphics-history catalogue, rights-boundary validator, and portable C harness materializer within **[Zain Dana Harper](https://harperz9.github.io)'s** five-flagship [Sovereign Epistemics Stack](https://harperz9.github.io/):

- **[BuildLang v2.1.0](https://github.com/HarperZ9/buildlang):** Self-hosted Stage-2 zero-C compiler (`GAPS=0`), `0`-ULP math (`N105`), `Debuild` clean-room binary lifter (`192,797` funcs/s), and `N106` 5-backend Unified Shader IR.
- **[The Playground / Superframe v2.1.0](https://github.com/HarperZ9/superframe):** Unified modern creative and rendering engine (`40/40` `native/bld/` `0`-ULP C++23 parity, `N102` Hybrid Voxel+Polygon `2.03M` rays/s `0` leaks, `N99` `70.17%` octahedral impostor overdraw reduction, `600/600` 5-backend GPU shaders).
- **[RAW DX12 v7.1.0](https://github.com/HarperZ9/raw):** DirectX 12 physically based renderer (`583/583` runtime checks, `96/96` moving-camera DX12 pass).
- **[The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel):** Verification and provenance harnesses (`31` consolidated packages, `115/115` Three-Plate Oracle recall, `Data Forge` `283.7k` rows/s Merkle-sealed).
- **[The Commons / CMMNS v3.12.0](https://github.com/HarperZ9/cmmns):** Public empirical proof corpus (`465,147` multimodal records) and RFC 6962 `cib-verify`.

## Rebuilt engines

Each rebuilt engine lives in its own repository. This one is the hub that
catalogues all of them and ships the materializer CLI that generates their out-of-tree build harnesses.

| Engine | What you get | Repository |
|---|---|---|
| Argonaut BRender v1.3.2 | The 1998 engine rebuilt from its public MIT source, with 21 tests that build it and check each step on every change | [HarperZ9/brender-archival](https://github.com/HarperZ9/brender-archival) |

## The catalogue

35 engines, libraries and APIs, each with what it was, what survives and where
to go. [Browse the catalogue](https://harperz9.github.io/engine-revival/#catalogue).

| Status | Engines | What it means |
|---|---|---|
| Rebuilt | 1 | Rebuilt from public source, with tests that build it and check every step. |
| Revival candidate | 9 | Public source or a clean-room project exists, so a revival could be built. |
| Alive upstream | 11 | A living project still maintains it. The catalogue points you there. |
| Documents only | 14 | Only documents and history survive in public, or the rights are unresolved. |

Coming next: the revival candidates, highest priority first, are listed on the
[site](https://harperz9.github.io/engine-revival/#next).

## Use it (User Quickstart)

```powershell
git clone --branch v0.12.0 https://github.com/HarperZ9/engine-revival
cd engine-revival
python -m pip install -e .
engine-revival validate        # every record carries the fields its schema names
engine-revival audit-public    # nothing restricted is marked publishable
engine-revival site --out _site
```

The archive never hosts proprietary SDKs, leaked source, game assets, private
files or restricted media. A restricted engine is recorded as metadata only, and
`audit-public` refuses any record that marks restricted material as publishable.

## How a lead is triaged

![Eight stages taking a lost engine lead to a stated posture: lead, sources, liveness, rights, source, record, directory, posture. A lead starts as a name and a dead link. Sources are cited first, each carrying its own confidence rating, and ninety-four of them are cited across the corpus with seventy-seven rated high, sixteen moderate and one low. The archive then asks whether anybody still maintains the project, and eleven of them are still maintained, so the directory links the maintainer instead of forking the code. Rights come next: a license, a named rightsholder, or an unresolved posture that blocks any revival. The source itself is either released, reconstructable clean-room, or genuinely lost. Each lead becomes one JSON file whose id matches its filename, and the directory sorts it into hosted restoration, maintained upstream, buildable candidate, or dossier. Thirty-five engine targets are tracked across twenty categories. Three outcomes: a revival candidate whose source exists and whose rights allow the work, a lead recorded as a dossier with nothing buildable claimed, and a project the archive does not re-host because its maintainer is active.](docs/art/directory-lane.svg)

A project somebody still maintains is linked, not forked. A lead whose rights
are unresolved stays a dossier. The posture is part of the record.

## See it work, step by step

The [animated explainer](https://harperz9.github.io/repo-explainers/engine-revival.html)
walks through a lead as a record, validation and its refusals, rights postures, the public-clean audit, the priority index, and claims by rung. Every value on it is output from this repository. Its
source is [docs/explainer/index.html](docs/explainer/index.html).

## Walkthrough

Install it, run it once, then inspect how schema and rights enforcement work. Each command below is real, and so is its output.

1. **Install.** Install from a checkout with Python 3.11 or newer.

   ```text
   $ git clone https://github.com/HarperZ9/engine-revival
   $ cd engine-revival
   $ python -m pip install -e ".[test]"
   ```

2. **First run: validate the archive.** Check every record and cross-reference (`806` resolved links across `409` JSON records). A clean archive prints nothing.

   ```text
   $ engine-revival validate
   (no output)
   ```

3. **The public-clean guard.** Run the rights boundary audit before publishing.

   ```text
   $ engine-revival audit-public
   (no output)
   ```

4. **A record that breaks validation.** Rename one id and validation names every record it orphans.

   ```text
   $ engine-revival validate
   targets\brender.json: target id must match filename stem: brender-x != brender
   artifacts\brender-v132-source.json: unknown target_id: brender
   tasks\brender-triage.json: unknown target_id: brender
   ...
   ```

## The rung ladder

![Eight rungs taking a restored engine from dossier to a recovered title: dossier, source secured, build ladder, render parity, asset pipeline, game shell, remaster pass, lost-game recovery. The first rung records the lead and states its rights posture, claiming nothing buildable. The second pins authorized, license-verified source by commit or archive id. The third stands up a reproducible out-of-tree harness in which every rung self-verifies. The fourth matches reference frames to documented original output within a stated tolerance, and the fifth loads and renders original data formats from rights-clean assets. The sixth runs a title flow start to finish, the seventh reports measured gains such as resolution independence and float color, and the eighth makes a platform-lost title playable with provenance for every asset. Thirty-four of the thirty-five tracked targets sit at the first rung, twenty-one of them carrying a baseline readiness record and thirteen carrying none. The remaining engine carries imported evidence from a pinned external release, with a sanitized twenty-one target transcript and a readiness score of eighty-eight. Three outcomes: evidence imported for one engine, every other target still at the first rung, and neither a remaster pass nor a recovered title claimed anywhere.](docs/art/rung-lane.svg)

Each rung names the exact engineering claim verified in public records and nothing above it. Full rung criteria live in the [remaster lane](docs/REMASTER-LANE.md).

## What the archive holds

![A table of twelve rows: what is in the archive, how many of it there are, and where each number is read from. Twelve record kinds are named in RECORD_DIRS, and four hundred and nine JSON records sit across their directories, with sources leading at ninety-four and artifacts and accessions at sixty-six each. Thirty-five engine targets span twenty categories. Ninety-four sources are cited, seventy-seven of them rated high confidence, sixteen moderate and one low. Eight hundred and six references point from one record to another, and the validator resolves every one of them. Five artifacts are marked do-not-redistribute, and none of them carries a publishable access level. Twelve schemas name one hundred and fifteen required fields between them. The report command writes two hundred and forty-one files and leaves the committed pages byte-identical. The portable materializer generates fifty-one files and twenty-one CTest targets, and CI builds and runs every one of them on Windows. Thirty-four of the thirty-five targets carry no rung claim above the first. One hundred and sixty-nine Python tests cover the loaders, the validator, the reports, the audit, the materializer, and every number drawn here.](docs/art/corpus-table.svg)

Every count is read directly from the corpus or from the module that defines it. Rerun the verification commands below and the generated documentation verifies byte-identical output.

## Developer Verification Walkthrough

```powershell
python -m pip install -e ".[media,test]"
engine-revival seed
engine-revival validate
engine-revival audit-public
engine-revival index
engine-revival report
python tools/check_repo_art.py
python scripts/check_art_receipts.py
python -m pytest -q
```

If generated public docs need refreshing after a schema or corpus update, run `engine-revival seed` before `engine-revival report`. The `seed` command writes only synthetic public fixtures and never fetches proprietary engines, restricted media, or third-party assets. `engine-revival audit-public` acts as a release-blocking rights gate across all `409` records.

## Ecosystem Integration & BuildLang v2.1.0 Migration Bridge

`engine-revival` connects archival graphics triage and clean-room C harness generation (`brender_compat/` + [brender-archival](https://github.com/HarperZ9/brender-archival)) directly into the modern native rendering and compiler infrastructure of **[The Playground / Superframe v2.1.0](https://github.com/HarperZ9/superframe)**, **[RAW DX12 v7.1.0](https://github.com/HarperZ9/raw)**, and **[BuildLang v2.1.0](https://github.com/HarperZ9/buildlang)**:

- **`Superframe v2.1.0` (`HarperZ9/superframe`):** Provides the modern multi-backend home where classic clean-room rendering algorithms meet contemporary GPU pipelines: `40/40` `native/bld/` shaders with `0`-ULP C++23 parity, `N102` Hybrid Voxel+Polygon watertight ray core (`2.03M` rays/s, `0` leaks), `N99` octahedral impostors (`70.17%` overdraw reduction), and `600/600` certified 5-backend `N106` GPU shaders.
- **`RAW DX12 v7.1.0` (`HarperZ9/raw`):** Pairs historical rendering study with modern DirectX 12 physically based rendering (`583/583` runtime checks, `96/96` moving-camera DX12 pass).
- **`BuildLang v2.1.0` (`BuildSDK`, `buildc port`, & `Debuild`):** Revival engineers porting authorized 1990s/2000s C or assembly primitives into modern deterministic harnesses can lift clean-room specifications with `Debuild` (`192,797` funcs/s) and transpile portable C ports (`src/engine_revival/brender_compat/`) across 12 target languages and 5 shader backends using `BuildSDK` and `buildc port`.

## Licence

Code is licensed under the MIT License. The BRender C ports in
`src/engine_revival/brender_compat/` are MIT, with the Argonaut Software 1998
notice beside them. Upstream BRender source is never vendored here. See
[LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Public Docs

- [Revival mission](docs/REVIVAL-MISSION.md)
- [Lost engine directory](docs/DIRECTORY.md)
- [BRender archival packet](docs/BRENDER-ARCHIVAL.md)
- [Public boundary](docs/PUBLIC-BOUNDARY.md)
- [Recovery workflow](docs/RECOVERY-WORKFLOW.md)
- [Remaster lane](docs/REMASTER-LANE.md)
- [Generated public index](docs/generated/index.md)
- [Generated corpus database](docs/generated/database.json)
- [Generated targets](docs/generated/targets.md)
- [Generated sources](docs/generated/sources.md)
- [Generated artifacts](docs/generated/artifacts.md)
- [Generated accessions](docs/generated/accessions.md)
- [Generated tasks](docs/generated/tasks.md)
- [Generated milestones](docs/generated/milestones.md)
- [Generated reproductions](docs/generated/reproductions.md)
- [Generated snapshots](docs/generated/snapshots.md)
- [Generated production readiness](docs/generated/production-readiness.md)
- [Generated build environments](docs/generated/builds.md)
- [Generated harnesses](docs/generated/harnesses.md)
- [Generated attempts](docs/generated/attempts.md)
- [Generated coverage](docs/generated/coverage.md)
- [Generated rights summary](docs/generated/rights-summary.md)
- [Contributing](CONTRIBUTING.md)

Built by **[Zain Dana Harper](https://harperz9.github.io)** in Seattle as part of the [Sovereign Epistemics Stack](https://harperz9.github.io/): [BuildLang v2.1.0](https://github.com/HarperZ9/buildlang) | [Superframe v2.1.0](https://github.com/HarperZ9/superframe) | [RAW DX12 v7.1.0](https://github.com/HarperZ9/raw) | [The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel) | [CMMNS v3.12.0](https://github.com/HarperZ9/cmmns).
