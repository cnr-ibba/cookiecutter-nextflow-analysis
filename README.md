# cookiecutter-nextflow-analysis

A cookiecutter template for creating reproducible data analysis with nextflow.

## Features

- Pre-configured Nextflow project structure
- Docker/Singularity container support
- Modular workflow organization
- Configuration management
- Documentation templates

## Quick Start

```bash
pipx install cruft
cruft create https://github.com/cnr-ibba/cookiecutter-nextflow-analysis.git
cd <project_slug>
git init
git add -A
git commit -m "initial revision"
```

`cruft create` does not run `git init`, but `cruft update` needs a git repository with a clean working tree. Keep committing your changes: the commits let you see and revert what an update did (`git diff`, `git restore .`).

`cruft` is the recommended way: it records the template version in `.cruft.json`, so the project can later be [updated](#updating-existing-projects) when the template changes. Plain `cookiecutter <url>` also works, but the project cannot be updated without `cruft link`.

## Requirements

- Python 3.7+
- Cookiecutter
- [cruft](https://cruft.github.io/cruft/) (recommended, to keep projects updatable)

## Project Structure

```
{{cookiecutter.project_slug}}/
├── .claude/skills   # Claude Code skills (e.g. /split-samplesheet, /slurm-job)
├── CLAUDE.md        # Claude Code rules: where heavy commands run (CINECA/CNR/local), du
├── README.md
├── conf
├── data
└── scripts
```

## Usage

From a clone of this repo, `cookiecutter .` prompts for the values in `cookiecutter.json`; use `--no-input key=value ...` to skip the prompts (e.g. `cookiecutter . --no-input project_type=wf-basecalling`).

## Updating existing projects

Use `cruft` to pull template changes into a generated project. It stores the template commit and your answers in `.cruft.json` and applies the diff between the old and new template versions as a patch, keeping your local edits.

New projects: generate with `cruft create` and initialize the git repository as in the [Quick Start](#quick-start).

Projects generated with plain `cookiecutter`: inside the project, run `cruft link <path-or-url> --checkout <commit>` (the template commit it was generated from, or the closest one by date), then `git add .cruft.json && git commit`. `link` prompts for the cookiecutter answers: give the same ones used originally. Do not use `-y` alone: it silently takes the defaults of `cookiecutter.json` (e.g. `project_type=unknown`), and `cruft update` would then propose the wrong files. To skip the prompts, pass the answers, e.g. `-y --extra-context '{"project_type": "wf-basecalling"}'`, and check `.cruft.json` afterwards.

Then, from a clean git working tree:

```bash
cruft check    # is the template ahead?
cruft diff     # preview the changes
cruft update   # apply them
```

If `cruft update` crashes with an `AssertionError` at the `Apply diff and update?` prompt (incompatible `typer` version), check the changes with `cruft diff` and run `cruft update -y`.

Changes are left uncommitted (`.cruft.json` is modified but not staged). Where a file was edited both locally and in the template, `cruft update` usually writes git conflict markers (`<<<<<<<`) in it (`UU` in `git status`); if the 3-way merge is not possible, it falls back to `*.rej` files instead. Find both (`git status`, `find . -name '*.rej'`), resolve, delete the `.rej` files, then `git add -A` and commit.

### Use a template branch

To try a template change before it is merged, point `cruft` to the branch with `--checkout` (a local path works too):

```bash
cruft create <path-or-url> --checkout <branch>
cruft update --checkout <branch>    # in an existing project
```

`cruft` reads the *committed* state of the branch (it clones the repo): commit the template changes first, a push is needed only when using the URL. The branch is stored in `.cruft.json` (`checkout`). To test uncommitted changes use `cookiecutter .` from the template root instead.

## Claude Code skills

Generated projects ship with [Claude Code](https://claude.com/claude-code) skills in `.claude/skills/`:

- `/split-samplesheet`: computes `seqkit stats`, builds the samplesheet, splits it into size-balanced batches, creates a test samplesheet/params, documents the steps in the README and commits.
- `/aws-costs` (only with `use_aws_batch`): reads the cost of a run on AWS Batch with `scripts/aws_costs.py` (Cost Explorer, CloudTrail, Batch), writes CSV files in `docs/aws-costs/` and forecasts the cost of the full dataset.
- `/clean-csv`: removes the UTF-8 BOM and the completely empty rows and columns from a CSV (e.g. an Excel export) with `scripts/clean_csv.py`.
- `/slurm-job`: writes a SLURM job script in `scripts/` (or fills the placeholders of `scripts/launch-<pipeline>.sh`) for the detected cluster (CINECA/CNR), or runs the command locally; always asks before launching.
- `/estimate-cpu-hours` (only `nf-core/methylseq` and `nf-core/rnaseq`): predicts the requested CPU-hours from the number of read pairs with `scripts/estimate_cpu_hours.py` and the pre-fitted `conf/cpu_model.json` (one key per pipeline).
- `/transfer-data`: writes the `rsync` and md5 commands to copy data to/from CINECA (does not run them).

## Contributing

Contributions welcome! Please submit issues and pull requests.

## License

MIT License
