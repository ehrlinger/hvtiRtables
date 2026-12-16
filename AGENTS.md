# hvtiRtables

Manuscript table builders for the HVTI CORR group. Twelve exports across
two renderer families: the house tables
([`hv_man_table()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_man_table.md),
[`hv_man_table_save()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_man_table_save.md),
[`hv_man_table_display()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_man_table_display.md),
[`hv_table_style()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_table_style.md))
and the JTCVS journal variants
([`hv_man_table_jtcvs()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_man_table_jtcvs.md),
[`hv_man_table_save_jtcvs()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_man_table_save_jtcvs.md),
[`hv_test_footnotes_jtcvs()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_test_footnotes_jtcvs.md),
deprecated in 1.0.8), plus
[`hv_tbl_summary()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_tbl_summary.md),
[`hv_tbl_compare()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_tbl_compare.md),
[`hv_correlation_table()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_correlation_table.md),
[`hv_man_footnotes()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_man_footnotes.md)
and
[`hv_check_docx()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_check_docx.md).

**The two renderer families are the defining fact of this package.**
They must not drift, and there is a test suite whose only job is to
enforce that.

This file is the operational contract and applies in full. It is tool
neutral, so Codex and any other agent read the same rules. Claude Code
affordances live in `CLAUDE.md`, which imports this file.

`CONTRIBUTING.md` carries the quick-start commands and the
SAS-table-porting workflow. It is not restated here.

## Definition of done

- `devtools::test()` passes. The runner is `tests/testthat.R`.
- `devtools::check()` is **0 errors, 0 warnings, 0 notes**. Verified
  2026-08-20 at 1.0.0 (1m 16s with `--no-manual` and vignettes skipped;
  the manual has its own gate).
- `devtools::document()` has been run and `man/` and `NAMESPACE` are
  committed with the source change.
- A change to one renderer has been made to the other, or
  `test-contract-parity.R` will say so.

## The standard of care

**This package is not headed to CRAN, and it is held to the CRAN
standard anyway.** The hvtiR packages are distributed internally to get
feedback faster than a public release allows, not to lower the bar.

- Before a release, audit against every chapter of the [CRAN
  Cookbook](https://contributor.r-project.org/cran-cookbook/), run
  `R CMD check --as-cran` with the manual and vignettes built, check
  reverse dependencies within the hvtiR family and check URLs.
- Every Cookbook or `--as-cran` finding is real work to do. Order
  findings by effort and risk, never by “would CRAN care”, and never
  offer “skip it, it’s internal” as an option.

## The automated gates

| workflow             | fails on                       |
|----------------------|--------------------------------|
| `R-CMD-check.yaml`   | `R CMD check` across platforms |
| `check-manual.yaml`  | the PDF manual build           |
| `lint.yaml`          | `lintr::lint_package()`        |
| `pkgdown.yaml`       | the site build                 |
| `house-style.yaml`   | the composed house style       |
| `test-coverage.yaml` | coverage upload                |

## Rules for this repo

- **The two renderers share one contract, and `test-contract-parity.R`
  enforces it.** For the same invalid input,
  [`hv_man_table()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_man_table.md)
  and
  [`hv_man_table_jtcvs()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_man_table_jtcvs.md)
  must fail with the **same sentence**. The suite uses
  `expect_identical()` rather than `expect_match()` deliberately — the
  requirement is word-for-word, so the test fails when the two drift by
  a single word. **Adding a validation to one renderer means adding it
  to the other**, and the parity test is how a reviewer finds out you
  did not. It exists to make sibling divergence a *test failure* rather
  than a review finding.
- **Partial matching on `$` is a warning during tests, on purpose.**
  `tests/testthat/setup-partial-match.R` sets
  `options(warnPartialMatchDollar = TRUE)` after a real bug:
  `entry$note` on a `.sas_param_map` entry that had only `note_other` /
  `note_corr` / `note_jtcvs` silently resolved to one of those instead
  of `NULL`, **leaking one family’s footnote text into the other**.
  Write `entry[["note"]]`, and treat a partial-match warning in a test
  run as a defect rather than noise.
- **`.lintr` is bare `linters_with_defaults()`**, so lintr’s default
  **80-character** limit applies with every default linter on. ⚠️ The
  family disagrees on this: `hvtiRdatabuild` is 100, `hvtiPlotR` 120,
  `hvtiRtemplates`
  135. Read `.lintr` rather than assuming.
- **Roxygen markdown is ENABLED** (`Roxygen: list(markdown = TRUE)`). ⚠️
  `hvtiRutilities` and `hvtiRtemplates` have no such field and need Rd
  markup instead.
- **`VignetteBuilder` is `quarto`**, as in the rest of the family.
  Vignettes are `.qmd` and render in the `quarto::html` engine’s minimal
  format, which ignores layout options; the pkgdown site’s article
  layout comes from `pkgdown/extra.css`. They were `.Rmd` under `knitr`
  until the move to Quarto, and the plans under `dev/specs/` still
  describe them that way.
- **[`hv_check_docx()`](https://ehrlinger.github.io/hvtiRtables/reference/hv_check_docx.md)
  validates rendered Word output.** A table that builds is not a table
  that renders correctly; the docx check is the closer to the loop, not
  an optional extra.
- **`testthat` edition 3.** Test files are `test-*.R` with a hyphen. ⚠️
  `hvtiPlotR` uses `test_*.R`.
- Every exported object must be added to `_pkgdown.yml` — the reference
  index is explicit (6 titled sections). ⚠️ `hvtiRtemplates`
  deliberately has none and auto-indexes.
- **A file this package copies into a study for the analyst to edit
  carries a stamp:** a comment, in the file’s own syntax, naming this
  package, its version and the sha256 of the text copied, as
  hvtiRtemplates’ jobs carry
  `<!-- hvtiRtemplates: <template> <version> sha256:<hash> -->` (in an R
  file, `# hvtiRtables: <file> <version> sha256:<hash>`). Keep every
  text the package has shipped, as hvtiRtemplates’
  `inst/extdata/template-history.rds` does (rebuilt by
  `dev/template-history/build.R` at every bump), so an upgrade can find
  the base the analyst started from. Output the package generates,
  rather than text it copies, needs none. Code called at render time
  needs no stamp: `renv.lock` keeps the installed commit (or the CRAN
  version), and the run record keeps the package versions and the
  lockfile’s hash.

## Gotchas

- **`DESCRIPTION` has no `Date:` field here**, so there is nothing to
  refresh on a version bump — unlike most of the family, where a stale
  `Date` is a live risk.
- The JTCVS variants encode **one journal’s** house requirements. A
  change that is right for the journal is not automatically right for
  the CORR tables, and the parity suite covers error contracts, not
  layout — layout divergence is legitimate and must be deliberate.
- `hv-sas-glossary.R` maps SAS parameter names onto R arguments. It is
  the file the partial-match bug lived in; changes there deserve the
  `[[ ]]` discipline above.

## Git and versioning

- **Never push to `main`.** Branch, then open a PR and let the
  maintainer merge.
- **`main` is protected by a GitHub ruleset, and nothing in this repo
  records that.** A clone shows no trace of it, so it is stated here.
  The ruleset is named `protect main`, is identical across all twelve
  repositories in the HVTI R package family, and enforces four rules on
  the default branch: no deletion, no force-push, pull-request-only, and
  an **automatic Copilot code review** on every PR. A rejected push
  comes from the server, not a local hook. ⚠️ It currently requires
  **zero approvals**. `require_code_owner_review` is set but inert
  because no repository in the family has a `CODEOWNERS` file, so a PR
  can merge unreviewed.
- Versions are **straight three digits** (`1.0.0`). Never a `.9000`
  suffix or a fourth digit.
- **Patch-digit bumps only**, as fixes land. Minor and major are the
  maintainer’s decision.
- **Bump when you name a version, not when you merge.** A pull request
  lands without touching `Version:` and without editing `NEWS.md`. Its
  entry goes in a file of its own, `news/<branch>.md` with `/` in the
  branch name replaced by `-`: the bullet or bullets exactly as they
  will read in `NEWS.md`, and no heading. Two pull requests open at once
  never touch the same file, so they no longer conflict at the top of
  `NEWS.md`. A separate commit then moves `Version:` in `DESCRIPTION`,
  at most once a day, and runs
  `python3 .github/scripts/news.py collect`, which files the fragments
  under `# hvtiRtables X.Y.Z` in merge order and deletes them. The
  `news-fragment` job in `lint.yaml` fails a pull request that ships
  something and adds no fragment. `.claude/house-style.md` carries the
  rule and the reasoning.
- **A change that ships nothing gets no `news/` fragment and no bump.**
  That is a pull request whose every changed file is left out of the
  tarball `R CMD build` produces, meaning the base branch’s
  `.Rbuildignore` excludes it: here `.github/`, `AGENTS.md` and
  `CLAUDE.md` among others. One shipped file means the change ships, and
  the usual rules apply. No user can observe a change that ships
  nothing, so the pull request and its commit message are the record.
  Read `.Rbuildignore` rather than judging by feel.

## Looking up a dependency’s API

Read the installed documentation before calling a function from a
dependency you have not used in this session. Arguments get renamed,
defaults change and functions are deprecated between releases, so recall
is not a reliable source. The version that matters is the one installed
in the library the gates run against; the minimum in `DESCRIPTION` is
the oldest version the code must still work with.

- Version: `Rscript -e 'packageVersion("pkg")'`.
- Help page as text:
  `Rscript -e 'tools::Rd2txt(utils:::.getHelpFile(help("fn", package = "pkg")))'`.
- Signature and exports: `args(pkg::fn)`, `getNamespaceExports("pkg")`.
- What changed between versions: `news(package = "pkg")` or the
  package’s `NEWS.md`.
- The source, when the help page is thin: `pkg:::fn` prints it.

pkgdown sites and CRAN pages describe the latest release, which may not
be the installed one; confirm the version before relying on them. If the
installed docs contradict what you expected, the docs win. If an
argument you need does not exist, say so instead of substituting a
guess.

## Change discipline

1.  **Think before coding.** Do not assume, ask. If the request is
    ambiguous or a name, path or signature is uncertain, surface the
    confusion rather than running with a guess.
2.  **Simplicity first.** Write the minimum that solves the stated
    problem.
3.  **Surgical changes.** Touch only what the task requires. Raise
    nearby problems separately.
4.  **Goal-driven execution.** State what done looks like before
    starting, and use tests as the criterion. For a renderer change,
    “done” includes the other renderer.

## Prose

Documentation prose follows the house voice. Table documentation has a
specific reader: a statistician assembling a manuscript under a
journal’s constraints, who needs to know which renderer to reach for and
why the two differ.

## Release ordering

This package is **tier 1** in the hvtiR release order. It depends on no
other hvtiR package. `hvtiRtemplates` suggests it.

- **Order follows hard dependencies (`Imports`) only.** `Suggests` never
  forces an order; it matters only when a version floor moves.
- **A floor on another hvtiR package moves only in this package’s own
  bump**, to the version it was tested against, and only when it relies
  on something new there.
- **Before a bump merges, run each dependent’s tests against this
  package’s branch**: install it into a scratch library and run
  `R_LIBS=<lib> Rscript -e 'devtools::test()'` in the dependent.
- **Tag every bump** `vX.Y.Z`. `Remotes` are unpinned, so a floor is
  checked against the dependency’s `main`, not a tag.

The full policy and dependency graph are in the maintainer’s Obsidian
vault at `Projects/hvtiR release ordering.md`.
