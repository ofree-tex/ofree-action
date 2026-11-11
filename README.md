# ofree-action

The compile engine of ofree, a LaTeX editor in the browser that builds your PDFs on your own GitHub Actions.

ofree adds a small workflow to your projects repository. That workflow runs this action, pinned to an exact commit, to turn your LaTeX sources into a PDF and a build report. Everything happens inside your own repository's Actions run; nothing is sent to ofree.

This repository contains only the published bundle: `action.yml`, the compiled `dist/index.js` (not minified, so you can read what runs in your repository), `engine.json`, the licence and third-party notices. Releases are tagged; workflows created by ofree pin a commit SHA, never a branch.

You do not need to use this action directly. ofree installs and updates the workflow for you.

_The first release is not published yet._
