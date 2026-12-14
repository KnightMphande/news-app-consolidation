# Consolidation requirement mapping

This project implements the practical task in **06-031 Capstone Project -
Consolidation** using the News App as the existing Django capstone.

| Brief requirement | Location and evidence |
| --- | --- |
| Reuse a working Django capstone | `news/`, `config/`, `manage.py`; 89 behavioural tests in `news/tests.py` |
| Exclude virtual environments and private data | Root `.gitignore` and `.dockerignore`; private `.env`, databases, backups and Python caches are excluded |
| Include installation requirements | `requirements.txt`; documentation dependencies in `requirements-docs.txt` |
| Initialise Git and commit the baseline | Preserved history beginning with `b34e32c`, followed by the documentation and container work |
| Create a branch named `docs` | Preserved `docs` branch |
| Document scripts and commit them individually | Separate commits such as `f20ad82`, `1f1b620`, `ed798a8`, `c31e3dd`, `4ae2976`, `c747c12`, `0c575dc`, `bd69c70` and `64c2276`; subsequent documentation polish also uses individual script commits |
| Generate user-friendly Sphinx documentation | `docs/index.rst`, `docs/user_guide.rst` and module references; Django is initialised by `docs/conf.py` |
| Include generated documentation in Git | `docs/_build/html/index.html` and the complete generated site are tracked; build caches are excluded |
| Branch `container` from the baseline | Preserved `container` branch; commit `2e941ac` contains `Dockerfile`, Compose and ignore rules |
| Run on another computer | Successful Codespaces build and run on 25 November 2026, recorded in `evidence/remote_docker_2026-11-25.txt` and `VALIDATION.md` |
| Merge both branches into `main` | Initial branch merges and subsequent documentation merges, visible in `git log --all --graph` |
| Explain venv and Docker setup | Root `README.md`, beginning with the real `git clone` URL; the Sphinx guide repeats the account and setup journeys |
| Keep passwords and tokens private | `.env.example` contains placeholders; users supply their own values in an ignored `.env` |
| Publish a public GitHub repository | `https://github.com/KnightMphande/news-app-consolidation`; the public repository contains the three workflow branches |
| Submit a repository link | `capstone.txt` contains the repository URL; a copy is supplied at the package root for dashboard upload |

## Inspect the workflow

From the repository root:

```powershell
git log --all --graph --oneline
git branch --merged main
git ls-files docs/_build/html
```

Push all three branches when publishing an update. `VALIDATION.md` records
the automated checks and deployment results, including platform coverage.
