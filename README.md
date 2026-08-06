# CS Academy Projects

A compilation of all of CS Academy's running projects, kept together in one place
so they stay well organized and reusable for future seminars.

Each project lives in its own repository and is included here as a **git
submodule**. Every project follows the same structure (defined by the default
project template), so once you know one, you know them all.

## Projects

| Project | Directory | What you'll build |
| ------- | --------- | ----------------- |
| **Default Template** | [`cs_academy_default_project/`](cs_academy_default_project) | The starter template every project is built from. |
| **Introduction to Skinning** | [`cs_academy_skinning/`](cs_academy_skinning) | A linear blend skinning tool for posing 3D characters. |
| **Heat Diffusion** | [`cs_academy_heat_diffusion/`](cs_academy_heat_diffusion) | A heat diffusion simulator that spreads heat across a grid. |
| **The Mathematics of Ranking** | [`cs_academy_ranking/`](cs_academy_ranking) | Build the ranking engine behind PageRank, then attack it and defend it. |

## Getting started

### Clone the repo (with submodules)

Because the projects are submodules, clone with `--recurse-submodules` so their
contents come down too:

```bash
git clone --recurse-submodules https://github.com/otmanon/cs_academy_projects
cd cs_academy_projects
```

Already cloned without `--recurse-submodules`? Pull the submodule contents in:

```bash
git submodule update --init --recursive
```

### Run a project

Each project is self-contained and uses [uv](https://docs.astral.sh/uv/) for
dependencies. Move into the project folder and follow its own `README.md`. The
common flow is:

```bash
cd cs_academy_heat_diffusion   # or any project directory
pip install uv
uv sync                        # creates a venv and installs dependencies
uv run jupyter notebook        # launch the notebook (if the project has one)
```

See the project's `README.md` for the exact verification and launch commands.

### Project structure

Every project shares the same layout:

| Directory     | What's inside                                                       |
| ------------- | ------------------------------------------------------------------ |
| `lessons/`    | Written explanations of the concepts, in order. Start with `lessons/README.md`. |
| `src/`        | Core reusable utility functions — the project's library.           |
| `notebooks/`  | Jupyter notebooks students fill out and run.                       |
| `data/`       | Datasets and assets (meshes, images, etc.).                        |
| `deps/`       | Optional local / vendored dependencies.                            |
| `pyproject.toml` | Project dependencies (installed by `uv sync`).                  |

## Adding a project

1. **Build your project** from the default template. Fork or branch
   [`cs_academy_default_project`](cs_academy_default_project), keep the directory
   structure above, and fill each folder with your own lessons, code, notebooks,
   and data. Push it to its own GitHub repository.

2. **Add it here as a submodule.** Pick a directory name that isn't already used
   by an existing project (see the [Projects](#projects) table):

   ```bash
   git submodule add https://github.com/<you>/<your-project> cs_academy_<your_project>
   ```

3. **Commit** the new `.gitmodules` entry and submodule reference:

   ```bash
   git add .gitmodules cs_academy_<your_project>
   git commit -m "added CS Academy <your project>"
   git push
   ```

4. **Update this README's [Projects](#projects) table** with a row for your project.

## Updating submodules

To pull the latest commits for every project into this repo:

```bash
git submodule update --remote --merge
git add .
git commit -m "update submodules"
```
