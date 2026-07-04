# gymlab

An umbrella workspace for gym experiments. It's a thin shell that composes two
submodules — the toolkit and the Gymnasium fork it renders into — so everything
lives in one clone while each piece keeps its own repo and history.

```
gymlab/
  packages/
    gymbench/          # submodule → aminehd/gymbench (the toolkit)
  external/
    Gymnasium/         # submodule → aminehd/Gymnasium (the fork PRs come from)
```

## Setup

```bash
git clone --recurse-submodules <this repo>
# or, if already cloned:
git submodule update --init --recursive

python -m venv .venv && . .venv/bin/activate
pip install -e packages/gymbench
```

## What's here

- **`packages/gymbench`** ([aminehd/gymbench](https://github.com/aminehd/gymbench)) —
  the toolkit. See its [README](packages/gymbench/README.md). First tool renders
  trained-policy GIFs for the Gymnasium docs
  ([issue #1610](https://github.com/Farama-Foundation/Gymnasium/issues/1610)).
- **`external/Gymnasium`** — the fork. gymbench's `"gymnasium"` sink writes GIFs
  straight into its docs tree, so preparing a PR is just training + one
  `git add` inside the submodule.

## Why an umbrella

The toolkit and the fork evolve together: a change to how GIFs are generated and
the GIFs themselves want to be reviewed side by side. Both stay as submodules —
each with its own history, pushing to its own repo (`aminehd/gymbench`,
`aminehd/Gymnasium`) independently — while `gymlab` pins exactly which commits
were used together.
