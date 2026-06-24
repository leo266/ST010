# Read the Docs Project

This repository is a standalone `Read the Docs` compatible documentation project for the `Raspberry Pi Pico 2 WH Starter Kit`.

## Project Structure

- `docs/`: Markdown source files and image assets
- `mkdocs.yml`: MkDocs site configuration
- `.readthedocs.yaml`: Read the Docs build configuration
- `requirements.txt`: Python dependencies used by Read the Docs

## Source

- Original repository: `https://github.com/geeekpi/docs`
- Original branch: `v0.1`
- Original source path: the starter kit subdirectory in the upstream repository

## Local Preview

Install dependencies and start a local preview server:

```bash
python -m pip install -r requirements.txt
mkdocs serve
```

Then open `http://127.0.0.1:8000/`.

## Build Locally

```bash
python -m pip install -r requirements.txt
mkdocs build
```

The generated static site will be written to `site/`.

## Publish To GitHub

After creating an empty repository on your GitHub account, run:

```bash
git remote add origin <your-github-repo-url>
git add .
git commit -m "Initialize Read the Docs project"
git push -u origin main
```

## Connect To Read the Docs

1. Push this repository to GitHub
2. Import the repository at `https://readthedocs.org/`
3. Read the Docs will detect `.readthedocs.yaml` automatically
4. Trigger the first build
