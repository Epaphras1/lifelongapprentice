# Lifelong Apprentice — Development Workflow

**Created:** December 6, 2026\
**Last updated:** December 13, 2026\
**Version:** 1.4\
**Environment:** macOS

## 1. Purpose

Establish a consistent, repeatable workflow for developing, testing and maintaining the Lifelong Apprentice website.

## 2. Development environment

| Tool | Version at initial setup |
|---|---|
| Git | 2.54.0 |
| Homebrew | 7.0.15 |
| Hugo | 0.171.1 |
| VS Code | 1.105.1 |
| Blowfish | v3.12.0-1-g2ae3b792 |
| ExifTool | 13.66 |

The table records initial setup versions, not the current dependency baseline. See [architecture.md](architecture.md) for the current verified Hugo and Blowfish revisions.

Verify installed versions:

```bash
git --version
brew --version
hugo version
code --version
exiftool -ver
```

## 3. Starting a development session

Navigate to the repository:

```bash
cd ~/src/github/lifelongapprentice
```

Confirm the working directory and repository status:

```bash
pwd
git status
git log --oneline -5
```

Review existing local changes before pulling updates or starting new work.

Review [PROJECT-STATUS.md](PROJECT-STATUS.md) to understand
the current project checkpoint, outstanding work and the
next development milestone.

Define the session objectives, time allocation and acceptance criteria before making changes. Review relevant architecture, decision and known-issue records. If the session exceeds its time allocation, agree whether to continue or defer remaining work.

When appropriate, synchronize with GitHub:

```bash
git pull --ff-only origin main
```

## 4. Local development server

Use two terminal sessions.

### Terminal 1 — Hugo server

```bash
hugo server --buildDrafts
```

Access the website using the URL reported by Hugo at startup. The local port may vary (for example, http://localhost:1313/).

Hugo automatically rebuilds the website when source files change.

Stop the server using Ctrl+C.

### Terminal 2 — Development

Use the second terminal for:

- Git operations.
- Creating content.
- Editing configuration.
- Preparing photographs.
- Running verification commands.

Open the repository in VS Code:

```bash
code .
```

## 5. Creating content

### Create a new content section

```bash
hugo new content behind-the-mix/_index.md
```

The `_index.md` file defines a section landing page.

### Create a new article

```bash
hugo new content behind-the-mix/learning-to-listen/index.md
```

The article uses a Hugo leaf bundle.

Example structure:

```text
content/
└── behind-the-mix/
    ├── _index.md
    └── learning-to-listen/
        ├── index.md
        └── featured.jpg
```

New content should remain in draft until reviewed and approved.

The commands above are examples of the existing section and article. Use new paths when creating additional content.

### Create a standalone page

```bash
hugo new content about/index.md
```

Standalone pages provide general website information rather than documenting individual learning experiences.

Review the available native Blowfish front matter parameters to determine which article-specific presentation features should be disabled.

Avoid changing global article settings to accommodate an individual standalone page.

Keep new pages in draft until their content and presentation have been reviewed and approved.

### Homepage recent articles

The learning sections displayed in the homepage recent articles list are explicitly configured in `config/_default/params.toml`.

```toml
mainSections = ["behind-the-mix", "under-the-hood"]
```

When creating a new learning section:

- Determine whether the section should appear in the homepage recent articles list.
- Update `mainSections` when appropriate.
- Verify that standalone pages remain excluded.
- Confirm that existing articles continue to appear correctly.

Coordinate navigation changes with the publication status of the associated content.

## 6. Configuration management

Project configuration is maintained in:

```text
config/_default/
```

| File | Purpose |
|---|---|
| hugo.toml | Core Hugo configuration |
| languages.en.toml | Language and author information |
| params.toml | Blowfish appearance and behavior |
| menus.en.toml | Website navigation |
| markup.toml | Markdown rendering configuration |
| module.toml | Hugo module configuration |

Do not modify upstream Blowfish files directly.

Make project-specific changes in the project's configuration or override directories.

### Change planning and risk assessment

Before making a meaningful technical change:

- Understand the existing behavior and the intended outcome.
- Identify affected components and dependencies (the blast radius).
- Establish a relevant baseline and define acceptance criteria.
- Consider alternatives and prefer the smallest maintainable change.
- Record the previous configuration or revision and a practical rollback procedure.
- Obtain approval for significant changes before implementation.

Scale the depth of planning to the risk of the change. Avoid unnecessary process for routine low-risk edits.

## 7. Testing changes

Review changes in the local browser before committing.

### Baseline, corrective and regression testing

- Before a change, capture relevant existing behavior, warnings, build output counts and affected functionality.
- Corrective testing verifies that the intended fix or new functionality works.
- Regression testing verifies that previously working functionality still works after the change.
- Compare results against the baseline and acceptance criteria. Investigate unexpected differences rather than assuming success.
- Record actual results, failures, untested areas and residual risks. Distinguish manual checks from automated tests and local checks from deployed-site validation.
- If acceptance criteria are not met, investigate, correct or roll back before accepting the change.

For a theme upgrade, representative regression checks include the homepage, existing sections and articles, standalone pages, navigation, featured images, light and dark appearance and responsive layouts. Select additional checks according to the affected components.

A successful build and matching output counts are useful evidence, but do not alone establish functional equivalence.

### Desktop testing

- Homepage.
- Navigation menu.
- Section pages.
- Article pages.
- Featured photographs.
- Hero images.
- Text readability.

### Mobile and responsive testing

In Firefox, open Responsive Design Mode using:

Cmd + Option + M

Test representative viewport sizes:

- 320 × 480 pixels — small mobile.
- 390 × 844 pixels — smartphone.
- 768 × 1024 pixels — tablet.

Check navigation, image rendering, text wrapping and horizontal overflow.

Verify standalone pages, section pages and article layouts where applicable.

### Appearance testing

Review both light and dark modes when introducing new pages or making visual configuration changes.

Check text readability, navigation, headings, article cards and image rendering.

Responsive browser testing does not replace physical mobile device testing before public launch.

### Production build

```bash
hugo --environment production
```

Inspect the generated website:

```bash
ls -lh public/
```

Production builds normally exclude draft content.

Review build warnings and verify that navigation does not link to unpublished pages.

The generated `public/` directory must not be committed to Git.

### Fresh production build validation

Use a clean temporary destination when validating production artifacts.

```bash
BUILD_DIR=$(mktemp -d)
hugo --environment production --destination "$BUILD_DIR"
```

Inspect the generated HTML files and verify that navigation links correspond to published content.

A successful production build does not guarantee that an existing output directory contains only current build artifacts.

Use a clean output destination when preparing deployment artifacts.

## 8. Git workflow

### Inspect changes

```bash
git status
git diff
```

### Stage approved files

```bash
git add config/_default/params.toml
```

Prefer explicitly staging files rather than indiscriminately using `git add .`.

### Review staged changes

```bash
git diff --cached
```

### Commit

```bash
git commit -m "Enable large hero images for articles"
```

Use descriptive commit messages that explain the purpose of the change.

### Push

```bash
git push origin main
```

### Verify

```bash
git status
git log --oneline -5
```

Refresh the remote-tracking reference and compare exact revisions:

```bash
git fetch origin
git rev-parse HEAD origin/main
git status
```

Confirm both revisions match and the working tree is clean, or explicitly document any intentionally retained local work. A successful push alone does not replace this verification.

## 9. Theme management

Blowfish is maintained as a Git submodule.

Inspect its current state:

```bash
git submodule status
```

When cloning the repository into a new environment:

```bash
git clone --recurse-submodules https://github.com/Epaphras1/lifelongapprentice.git
```

If the repository was cloned without its submodules:

```bash
git submodule update --init --recursive
```

Theme upgrades should be deliberate, reviewed and tested before committing a new submodule version.

### Controlled dependency upgrades

1. Verify the current Hugo version, submodule revision, upstream remote and working tree state.
2. Review upstream compatibility requirements and available tagged or merged revisions.
3. Fetch upstream changes without changing the checked-out revision.
4. Inspect candidate commits and diffs; assess unrelated changes, compatibility, blast radius and residual risk.
5. Select the smallest suitable upstream change, record the exact previous and candidate revisions and obtain approval.
6. Check out the approved revision, preserving upstream files without local edits.
7. Verify the new revision and repeat corrective and regression tests, including a fresh production build.
8. If validation fails, restore the previous revision as appropriate and repeat relevant checks. After a parent commit, coordinate rollback with the recorded submodule revision.
9. Record evidence and limitations in the relevant documentation, review the parent repository's submodule change and commit and synchronize only approved changes.

Prefer stable tagged releases when suitable. Document the rationale and residual risk when selecting an untagged revision. See [decision-log.md](decision-log.md) (LA-TD-015) and [known-issues.md](known-issues.md) (LA-001) for the December 13 example.

## 10. Privacy and publication

The GitHub repository is public.

Setting `draft = true` prevents normal Hugo publication but does not make source files private on GitHub.

Before pushing:

- Review article content.
- Sanitize photograph metadata.
- Inspect photographs for visible sensitive information.
- Confirm publication permission where necessary.
- Exclude credentials, private information and unfinished sensitive content.

## 11. Ending a development session

- Review the local website when website changes have been made.
- Inspect Git changes.
- Identify unfinished local work.
- Update the decision log when necessary.
- Record new issues and expenses.
- Record validation evidence, outstanding checks, residual risks and lessons learned.
- Investigate failures without blame, focusing on contributing conditions and practical improvements.
- Record actual session duration where known and distinguish estimates from confirmed measurements.
- Identify the next development milestone.
- Update [PROJECT-STATUS.md](PROJECT-STATUS.md) with the
  session accomplishments, outstanding work and next steps.
- Stage and review approved changes.
- Run `git diff --cached --check` before committing.
- Commit and push approved changes.
- Verify the final repository status and synchronization
  with GitHub.

## 12. Development philosophy

Understand before implementing.

Learn by doing.

Build incrementally, test changes and prefer simple, maintainable solutions.

The objective is not simply to build a website, but to understand how it works.

### Command explanation and learning

Before introducing a new command, explain:

- The command name and its meaning, where applicable.
- What the command does.
- The purpose of its options and arguments.
- Why the command is being used in the current context.
- Whether it is read-only or modifies local or remote state.
- The expected output or behavior.

Provide the command after explaining these details.

Review actual command output against expectations before proceeding.

Previously explained commands may be reused without repeating the full explanation unless clarification is needed.

The objective is to develop independent technical understanding rather than simply follow instructions.

### Site Reliability Engineering Philosophy

Use Lifelong Apprentice as a practical learning environment for developing an SRE mindset, guided by the principles and practices documented at https://sre.google/.

The objective is not merely to build and maintain a website, but to internalize reliability engineering as a way of thinking.

- Design for reliability, simplicity and maintainability.
- Understand systems before modifying them.
- Make decisions based on evidence and measurement.
- Evaluate risk and blast radius before implementing changes.
- Prefer incremental, reversible and repeatable changes.
- Validate new functionality and protect existing functionality through regression testing.
- Establish meaningful reliability objectives and observability.
- Automate repetitive operational work where appropriate.
- Learn from failures through blameless investigation and reflection.
- Balance reliability, complexity, cost and user experience.
- Apply engineering practices proportionate to the scale of the system.

During development sessions, explain relevant SRE principles in the context of the work being performed, connecting theory with practical experience.

Encourage independent engineering judgment rather than dependence on AI-generated solutions.

Introduce formal service-level objectives, monitoring, alerting and automated regression testing when justified by the website's development and operational milestones. Do not introduce unnecessary infrastructure merely to adopt SRE terminology.

**Always curious. Always learning.**
