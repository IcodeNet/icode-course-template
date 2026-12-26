# iCode Academy course template

The starting point for every iCode Academy course. A course made from this template runs in [Icode Workshop](https://github.com/IcodeNet/Icode-workshop): each step teaches a concept, checks understanding with explained questions, then proves it hands-on with a failing starter, tests and a reference solution.

The template holds:

| Path | What it is |
|---|---|
| [`course/`](course/) | The course: `course.json`, four example steps in `exercises/`, and the runner scripts in `icode/` with the engine pinned in `icode/engine.json` |
| [`docs/authoring.md`](docs/authoring.md) | How to add modules, steps and recaps, mark a paid step, and publish |
| [`docs/learner-review-rubric.md`](docs/learner-review-rubric.md) | The review a course passes before it is listed |
| [`AGENTS.md`](AGENTS.md) | Rules for AI agents working on a course |
| [`.github/workflows/`](.github/workflows/) | CI (`verify` and `course`) and link health |
| [`scripts/`](scripts/) | The link checker, its tests, allowlist and expected titles |
| [`.devcontainer/`](.devcontainer/) | A GitHub Codespaces set-up that installs and starts the workshop |

## Start a new course

Name the repository `icode-course-<slug>`, for example `icode-course-agentic-engineering`.

- On GitHub: open this repository and choose **Use this template**, then **Create a new repository**.
- Or with the GitHub CLI:

  ```sh
  gh repo create IcodeNet/icode-course-<slug> --template IcodeNet/icode-course-template --public --clone
  ```

  Use `--private` for a paid course.

Then work through the checklist below, and replace the example steps with your own (see [`docs/authoring.md`](docs/authoring.md)).

### What to change

- [ ] **README:** replace everything above **Learner quick start** with the course's own introduction: its title, what a learner builds, a module table and the Codespaces badge pointing at the new repository. The template's own sections, this checklist included, stay in the template.
- [ ] **Title:** `title` in `course/course.json` and `name` in `.devcontainer/devcontainer.json`.
- [ ] **Package name:** `name` and `description` in `course/package.json` (`icode-course-<slug>`), and `name` in `course/package-lock.json` (edit both by hand).
- [ ] **Repository URL:** after the README step above, replace every remaining match of `git grep icode-course-template` with the new repository's name. That covers `repository` in `course/course.json` (the workshop's "Report a problem" flag opens issues there), the Issues link in the README, and `KNOWN_SIGN_IN` in `scripts/check-links.mjs` with the URLs in `scripts/check-links.test.mjs`, which must change together for the tests to pass.
- [ ] **Licence:** this template is MIT. A free course keeps `LICENSE` and its copyright line. A paid course replaces `LICENSE` with its commercial licence before anything is published, and its repository stays private.
- [ ] **Mission:** the mission section of `AGENTS.md`.
- [ ] **Opening:** write step 0.1 (folder `01`) first. It states the goal, explains the main terms and shows where the course fits. Then write the course home page, `course/exercises/README.md`, as a short version of it. `npm test` fails without those three paragraphs in both, and the learner review starts with them. The test cannot tell your text from the placeholder, so read it yourself.
- [ ] **Example steps:** replace steps 0.1, 0.2, 1.1 and 1.2 (folders `01`, `02`, `10` and `11`) and their modules in `course/course.json`. Every example file says it is the example to replace.
- [ ] **Learner review:** run [`docs/learner-review-rubric.md`](docs/learner-review-rubric.md) before the course is listed.

## Learner quick start

Runs on your own machine, or in a GitHub codespace.

**Prerequisites:** Node.js 22.13 or later, with npm, and Git.

```sh
cd course
npm run help     # shows the set-up step by step; it only looks, so run it whenever you are unsure
npm run setup   # installs the pinned Icode engine and the course dependencies
npm start       # opens the workshop at http://127.0.0.1:5173
```

Pick a lesson, edit **Your code**, then **Run tests**. Your work and progress are saved in `course/.workshop/` (git-ignored); **Reset your code to the starter** restores the starter and keeps a backup.

To update, run `git pull && npm start` in `course/`. Every course command except `npm run setup` checks the engine checkout in `course/.icode/engine` against the pin in `course/icode/engine.json`, and moves it there first when they differ. Local changes in the engine checkout are never discarded. `ICODE_SKIP_ENGINE_CHECK=1` runs the engine as it is, with a warning, and `ICODE_ENGINE_DIR=/path/to/Icode-workshop` uses a local engine checkout instead.

### Run it in the cloud (GitHub Codespaces)

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/IcodeNet/icode-course-template)

The dev container comes with Node.js 22 and Git. When the codespace is created it runs `cd course && npm run setup`; each time a client attaches, the workshop starts in a terminal of its own and opens in a browser tab (port 5173, labelled **Workshop**). If it doesn't start, run `cd course && npm start`. Keep the forwarded ports private, the default. If a lesson app or diagram stays blank, open the **Workshop sandbox** port (4318) once from the **Ports** panel, then reload the workshop.

A codespace runs under your own GitHub account and uses its monthly allowance ([how Codespaces use is measured](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces)). Stop it when you take a break and delete it when you finish, after pushing your work: your progress in `course/.workshop/` lives in the codespace, not in git.

## Course commands

From `course/`:

| Command | What it does |
|---|---|
| `npm run help` | A set-up tutorial in the terminal: shows what is done, explains each step and gives the next command. It changes nothing |
| `npm run setup` | Clones the pinned engine into `.icode/engine`, installs it and the course dependencies |
| `npm run doctor` | Checks Node.js, npm and the course dependencies |
| `npm start` | Starts the workshop UI (5173) and its API (4317) |
| `npm run typecheck` | Typechecks every starter and solution |
| `npm run validate` | Checks the course structure, manifests and check questions |
| `npm run certificate -- --name "Your name"` | Issues your certificate of completion once every hands-on step passes (also on the Finish page); `npm run certificate -- --verify <file>` checks one. It is a signed record on your machine: it shows the record is unchanged since it was signed by the key it names (compare its verification code with the one on the printed certificate), not who did the work. A hands-on step counts once its tests pass on Your code in the workbench; runs on the Starter or Solution tab do not count, and recaps have no tests |
| `npm test` | Engine acceptance: every starter fails, every solution passes, and the learner journey works |
| `npm run test:browser` | Drives the real workshop UI in Chromium (`npx playwright install chromium` first) |
| `npm run test:tools` | Unit tests for the runner scripts in `icode/` |

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request:

- **verify:** the repository scripts' unit tests (`node --test scripts/*.test.mjs`) and a JSON check of `course.json` and every `lab.json`;
- **course:** setup, doctor, typecheck, the runner scripts' unit tests, validate, engine acceptance and browser acceptance, with the evidence uploaded as the `course-acceptance` artefact.

`.github/workflows/links.yml` checks external links: on pull requests, the links in changed Markdown files (blocking); nightly, every link, with a PR for moved pages and an issue for dead ones. Microsoft Learn links are checked through the public Learn MCP server. Nothing merges automatically.

## Reporting a problem

In the workshop, the flag in each step header (**Report a problem with this step**) opens a new issue in the course repository with the step, track and versions filled in. You can also open one from [Issues](https://github.com/IcodeNet/icode-course-template/issues/new/choose). Never include keys, tokens or connection strings.

## Licence

[MIT](LICENSE), copyright iCode.net Limited. Paid courses replace this licence.
