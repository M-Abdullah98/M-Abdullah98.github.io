# m-abdullah98.github.io

Personal developer portfolio for **Muhammad Abdullah** (`M-Abdullah98`) — BS Computer Science student (3rd Semester) at **NUST Balochistan Campus**, focusing on Systems Programming in C++, Data Structures & Algorithms, and Cybersecurity.

Live URL (once pushed to `M-Abdullah98/M-Abdullah98.github.io`): https://m-abdullah98.github.io

## Highlights

- **Neovim Code-Wall Intro (`/`)**: Animated C++17 source code wall pulled directly from [`Digital-Twin-Lab-Qt6-simulator`](https://github.com/M-Abdullah98/Digital-Twin-Lab-Qt6-simulator) with live `:theme` switching and keyboard-first navigation.
- **Interactive Editor & Fish Shell (`/site/`)**:
  - `whoami`: Generative **MA** wireframe blueprint, bio, and verified contact links.
  - `digital-twin-lab-qt6-simulator`: Featured C++17 / Qt 6 / CMake 7-module OOP showcase.
  - `certs/` (`:certs`, `:certificates`, `:certs security|python|algorithms`): All **14 verified certificates** (Google Cybersecurity, University of Michigan Python for Everybody Specialization, Codio C++ Algorithms, ADBI Cybersecurity & DPI, Coursera Project Network Pandas/NumPy, and Kaggle Learn) with category filters and official issuer verification links.
  - `stack/`: Verified languages, tooling, and GitHub contribution calendar.
  - `work/`: NUST Balochistan Campus academic & engineering timeline.
  - `themes/`: 8 built-in live colorschemes (`blackmoney`, `paper`, `sora`, `circuit`, `amber`, `indigo`, `crimson`, `slate`).

## Local Preview

Zero build step required — pure HTML, CSS, and ES modules:

```sh
python3 serve.py
```

Open `http://localhost:8767/` (intro) and `http://localhost:8767/site/` (interactive editor).

## Updating Data

Edit `portfolio.config.json` and run:

```sh
node scripts/build-data.mjs --fetch-github
```

## Attribution & License

Built on top of [`dev-portfolio-template`](https://github.com/pavanjoshi914/dev-portfolio-template) under the [MIT License](./LICENSE).
