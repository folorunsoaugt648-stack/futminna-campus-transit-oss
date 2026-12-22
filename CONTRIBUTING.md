# Contributing to FUTMinna Campus Transit OSS


Thanks for wanting to help build a better campus shuttle tracker for FUTMinna. Guidelines on how  this repo work’s so things stay organized.


## Tech Stack
- **Backend API:** Node.js and Express
- **Mobile Client:** React / React Native


## Getting Started
1. Fork this repository to your GitHub account.
2. Clone your fork to your laptop:
  ‘git clone https://github.com/<your-username>/futminna-campus-transit-oss.git’
3. Create a new branch from `main` before making any changes. Do not push straight to ‘main’.


## Branch Naming
Start your branch name with what you are working on, followed by a short dash-separated description:
- “feat/” — new features (e.g., `feat/shuttle-eta`)
- “fix/”— bug fixes (e.g., `fix/map-loading`)
- “docs/”— documentation updates (e.g., `docs/setup-guide`)


## Commit Messages (Conventional Commits)
We use the short `<type>: <summary>` format so our Git history is easy to read:
- `feat: add ETA endpoint for GK to Bosso route`
- `fix: handle empty GPS payload without crashing`
- `docs: update local install steps`


## Pull Request Rules
Before you open a Pull Request (PR) to merge into `main`, make sure:
1. Your code runs locally without crashing.
2. Your PR links to the issue it solves (e.g., `Closes #5`).
3. Keep each PR focused on one change so it is easy to review by maintainer's.
4. At least one maintainer must review and approve your PR before it is merged.


