# Atlas

A collection of interactive, self-contained study guides, each one a single HTML file. A landing page links to all of them.

**Live site:** https://jorgeroma.github.io/atlas/

> **Note:** the guides are written in Spanish.

## Guides

| Guide | What it covers |
|-------|----------------|
| [Patrones de LeetCode](https://jorgeroma.github.io/atlas/atlas/leetcode.html) | 24 algorithm patterns for coding interviews, ordered by frequency vs. effort. Each pattern has its core idea, recognition signals, complexity, a step-by-step visualization, Python and TypeScript code, common mistakes and 9 practice problems. Every problem has a solution behind a spoiler: the reasoning that leads to it, an animation and Python and TypeScript code. Includes a mixed quiz, a timed mock interview and a "which pattern?" decision tree. |
| [Bitcoin con DQN](https://jorgeroma.github.io/atlas/atlas/bitcoin-dqn.html) | A step-by-step guide to a deep reinforcement learning assignment: a DQN agent that buys, sells or holds Bitcoin in a simulated market built from daily 2018–2025 data. Covers loading and validating the dataset, leak-free features, the chronological train/validation/test split, scaling fitted on train only, a Gymnasium trading environment with transaction costs, the DQN with main network, target network and replay buffer, ε-greedy decay, hyperparameter selection on validation, and a test backtest against random and buy-and-hold. Includes real BTC charts, a playable mini-market, a leakage viewer, an animated DQN data flow, a Bellman target calculator, solutions behind spoilers and a submission checklist. |
| [LazyVim como IDE](https://jorgeroma.github.io/atlas/atlas/lazyvim-como-ide.html) | A visual cheat sheet for using LazyVim with its default config as a main editor, for people coming from VS Code: modes, motions, finding files (including hidden ones), the file explorer (create, rename, move, copy, delete), buffers as tabs and splits, editing (move and comment lines), multi-line editing without multicursor, search and replace in a file or across the project, LSP navigation, git and the terminal. Every shortcut shows its VS Code equivalent, and a filter box finds shortcuts by action or key. |
| [Mountain Car con Q-Learning](https://jorgeroma.github.io/atlas/atlas/mountain-car-q-learning.html) | A step-by-step guide to a reinforcement learning assignment: solving Mountain Car with tabular Q-Learning in Google Colab. Covers the environment and random baseline, the MDP formulation and the Markov property, state discretization, the Q-Learning update and ε-greedy, experiment design, evaluation (learning curves, policy map) and analysis, including the limits of the tabular approach and DQN. Includes a playable simulator with a phase-space plot, a Q-Learning trainer that runs in the browser, update and ε-greedy calculators, Colab-ready code, solutions behind spoilers and a submission checklist. |
| [Proyecto DevOps de punta a punta](https://jorgeroma.github.io/atlas/atlas/proyecto-devops.html) | A guided portfolio project for backend/DevOps roles: a small uptime-monitoring service taken through Docker, GitHub Actions, Kubernetes with Helm, Terraform on AWS, GitOps with Argo CD, security, observability and reliability. Each phase has tasks, a "done when" criterion, scope traps, optional spoilers, interview questions and an hours log against a ~80 h budget. |
| [Terraform desde cero](https://jorgeroma.github.io/atlas/atlas/terraform-desde-cero.html) | Terraform from zero to working level and to the Terraform Associate (004) certification: infrastructure as code, HCL, the init/plan/apply lifecycle, providers and resources, variables, state, loops and functions, modules, remote backends, testing, secrets (ephemeral values, write-only arguments, Vault), CI/CD, HCP Terraform and a final project deploying a website on AWS. Ends with an exam block (objective map, common traps and a timed 57-question mock exam drawn from an 83-question bank), a command cheat sheet and a glossary. Every exercise has a free path (Docker, local providers, Vault dev server, HCP Terraform Free). |

Progress (solved problems, quiz results, completed sections) is saved in your browser's `localStorage`. Nothing is sent to any server.

## How it works

```
atlas/                      one HTML file per guide
build.py                    generates index.html from atlas/*.html
atlas.js                    shared by every page: light/dark toggle and progress summary
.github/workflows/pages.yml builds and deploys to GitHub Pages on every push to main
```

`build.py` reads each guide's `<title>` and optional `<meta name="description">` and renders one card per file. It uses only the Python standard library. `index.html` is generated, so it is not committed.

## Adding a guide

1. Put the file in `atlas/`, e.g. `atlas/kubernetes.html`. The file name becomes its URL.
2. Give it a `<title>`, and optionally a `<meta name="description" content="...">` for the card subtitle.
3. If it stores data in `localStorage`, use a key unique to that guide. All guides share the same origin.
4. For the shared light/dark toggle, add `<script src="../atlas.js"></script>` inside `<head>` and style the dark theme under `:root[data-theme="dark"]` (plus `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) { … } }` for the OS default). Place the toggle button with an element marked `data-atlas-theme` (e.g. `<span data-atlas-theme></span>` in the header); without it the saved theme still applies but no button is shown. The choice is saved in the `atlas-theme` cookie, shared by every page.
5. To show progress on the landing page, call `window.atlasProgress?.(done, total, 'unit')` on load and whenever progress changes (e.g. `'bloques'`, `'problemas'`).
6. If the guide picks its view in JavaScript (tabs, one section per view, restoring the last position), add `data-atlas-routing` to `<html>` and call `window.atlasRouted?.()` once the view is set, so the page is not painted before it jumps there.
7. Push to `main`. The landing page updates on its own.

## Run locally

```bash
git clone https://github.com/jorgeroma/atlas.git
cd atlas
python3 build.py
python3 -m http.server
```

Then open http://localhost:8000.

## Deploying a fork

In the repository go to **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**. With "Deploy from a branch", Pages skips `build.py` and shows this README instead of the landing page.
