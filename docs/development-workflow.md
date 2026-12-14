# Lifelong Apprentice — Development Workflow

**Created:** December 6, 2026\
**Last updated:** December 13, 2026\
**Version:** 1.3\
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

Access the website at:

http://localhost:1313/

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

## 7. Testing changes

Review changes in the local browser before committing.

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

Confirm that local and remote branches are synchronized.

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

**Always curious. Always learning.**
