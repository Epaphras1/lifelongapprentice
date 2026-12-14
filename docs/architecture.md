# Lifelong Apprentice — Technical Architecture

**Created:** December 6, 2026\
**Last updated:** December 13, 2026\
**Version:** 1.3\
**Status:** Under development

## 1. Project overview

Lifelong Apprentice is a personal website documenting a lifelong journey of learning, curiosity, craftsmanship and personal growth.

**Always curious. Always learning.**

The project also provides an opportunity to develop practical skills in website development, source control, photography, writing and technical documentation.

## 2. Technical stack

| Component | Technology | Status |
|---|---|---|
| Domain | lifelongapprentice.com | Registered |
| Domain registrar | Namecheap | Configured |
| Source control | Git | Operational |
| Source repository | GitHub | Operational |
| Static site generator | Hugo | Operational |
| Website theme | Blowfish | Operational |
| Design inspiration | Hugo Gallery | Reference |
| Hosting | GitHub Pages | Planned |
| Deployment | GitHub Actions | Planned |
| HTTPS | GitHub Pages | Pending |
| Operating system | macOS | Operational |
| Code editor | VS Code | Operational |
| Package manager | Homebrew | Operational |
| Image conversion | sips | Operational |
| Metadata management | ExifTool | Operational |

## 3. Source repository

- Repository: https://github.com/Epaphras1/lifelongapprentice
- Visibility: Public
- Primary branch: main
- Theme management: Git submodule

The repository contains website source files, configuration, content, approved photographs and project documentation.

Generated website files are excluded from source control.

## 4. Architecture

### Local development

```text
Markdown content + Photographs
             |
      Hugo configuration
             |
       Blowfish theme
             |
            Hugo
             |
     Local development server
             |
       localhost:<port>
```

The local server URL is reported by Hugo at startup; the port may vary. The December 13 session used http://localhost:50620/.

### Planned production architecture

```text
Local development
        |
       Git
        |
  GitHub repository
        |
  GitHub Actions
        |
    Hugo build
        |
   GitHub Pages
        |
  Custom domain + HTTPS
        |
 lifelongapprentice.com
```

Namecheap will provide domain registration and DNS management. GitHub Pages will host the generated static website.

## 5. Repository structure

```text
lifelongapprentice/
├── archetypes/
├── assets/
├── config/
│   └── _default/
│       ├── hugo.toml
│       ├── languages.en.toml
│       ├── markup.toml
│       ├── menus.en.toml
│       ├── module.toml
│       └── params.toml
├── content/
├── data/
├── docs/
├── i18n/
├── layouts/
├── static/
├── themes/
│   └── blowfish/
├── .gitignore
├── .gitmodules
└── README.md
```

Some empty directories exist only in the local development environment because Git does not track empty directories.

## 6. Theme management

Blowfish is installed as a Git submodule.

Project-specific configuration is maintained under `config/_default/`, separately from upstream theme files.

Native theme capabilities should be used before introducing custom HTML, CSS or JavaScript.

Hugo Gallery serves as visual inspiration rather than an additional installed theme.

### Dependency baseline — December 13, 2026

| Attribute | Current local value |
|---|---|
| Hugo | 0.171.1+withdeploy |
| Platform | macOS ARM64 |
| Blowfish Git description | v3.12.0-3-g8c1b9f84 |
| Blowfish revision | `8c1b9f84606b97f9fa3ca474daf9f6fe98c0b49f` |
| Declared Hugo compatibility | 0.169.0–0.172.0 |
| Declared extended requirement | true |

The selected revision is the untagged upstream merge of PR #3194. The previous revision was `2ae3b7921a5ec51b3d5234788825373db50575b5`. The parent repository update remains pending commit and push at this checkpoint.

No upstream theme files were modified locally. The extended-build requirement has not been independently verified.

See [decision log](decision-log.md) (LA-TD-015) for the selection rationale and [known issues](known-issues.md) (LA-001) for validation and rollback details.

## 7. Content architecture

Content is organized into standalone pages and thematic learning sections.

### Standalone pages

Standalone pages provide general information about the website and its purpose.

The About page introduces Lifelong Apprentice, its learning philosophy and the motivation for documenting the journey.

Standalone pages are accessible through the website navigation but are excluded from the homepage recent articles list.

### Thematic learning sections

The first learning section is Behind the Mix, documenting experiences in live sound and audio engineering.

The second learning section is Under the Hood, documenting experiences in automotive repair and maintenance.

Individual articles use Hugo leaf bundles, allowing photographs and article content to be maintained together.

### Current content structure

```text
content/
├── about/
│   └── index.md
├── behind-the-mix/
│   ├── _index.md
│   └── learning-to-listen/
│       ├── index.md
│       └── featured.jpg
└── under-the-hood/
    ├── _index.md
    └── my-first-day-in-the-workshop/
        ├── index.md
        └── featured.jpg
```

### Homepage content selection

The Blowfish `mainSections` parameter explicitly defines which content sections are included in the homepage recent articles list.

The configuration is maintained in `config/_default/params.toml`:

```toml
mainSections = ["behind-the-mix", "under-the-hood"]
```

Additional learning sections should be added to this configuration when they are intended to appear in the homepage recent articles list.

Standalone pages should remain excluded unless the website design requirements change.

### Main navigation

Navigation is maintained in `config/_default/menus.en.toml` using native Hugo menu entries.

| Menu item | pageRef | Weight |
|---|---|---:|
| Behind the Mix | behind-the-mix | 10 |
| Under the Hood | under-the-hood | 20 |
| About | about | 30 |

Lower weights appear first. Navigation entries are introduced incrementally as their associated content is approved. Homepage content selection is configured separately from navigation.

### Page presentation

Standalone pages use native Blowfish front matter parameters to control their presentation independently of the global article settings.

The About page disables article-specific metadata, hero images and article pagination.

No custom HTML, CSS, JavaScript or upstream theme modifications are required.

## 8. Development principles

- Understand before implementing.
- Learn by doing.
- Build incrementally and review changes.
- Prefer simple, maintainable solutions.
- Use native theme capabilities before introducing custom code.
- Keep upstream theme files separate from customizations.
- Document technical decisions and lessons learned.
- Maintain ownership and understanding of the website.

## 9. Security and privacy

- Domain registration privacy is enabled.
- Two-factor authentication is enabled for the domain registrar.
- Credentials and recovery codes must never be committed.
- Original photographs are retained privately.
- Website photographs are reviewed and sanitized before publication.
- Sensitive personal, family and employer information must not be published.
- Draft content must be reviewed before being pushed to the public repository.

Hugo's draft setting controls website publication, not GitHub repository visibility.

## 10. Current implementation status

The website currently operates in a local development environment.

Desktop and initial responsive layouts have been reviewed. Featured images, article hero images and selected local navigation paths have been tested.

Under the Hood and its first article were completed locally on December 12. The article currently uses a disclosed temporary AI-generated illustration pending replacement with an original photograph.

A fresh production build on December 12 generated 21 pages successfully. Generated content and selected navigation links were verified. The new section and associated documentation were committed and pushed on December 13 (318dc63); repository synchronization was verified.

Full release validation, physical mobile device testing and investigation of a minor mobile footer overlap remain outstanding.

GitHub Pages deployment, production DNS configuration and HTTPS remain outstanding.

The Hugo and Blowfish compatibility warning (LA-001) was resolved locally on December 13 through the pinned upstream revision. A fresh production build completed in 69 ms without the warning, with all output counts matching the December 12 baseline. The existing development server rebuilt in 125 ms without an observed warning, and all nine manual regression checks passed. Fresh server startup was not independently tested. The dependency upgrade remains pending parent repository commit and push; full production release validation remains outstanding.

## 11. Related documentation

- development-workflow.md
- photography-workflow.md
- decision-log.md
- known-issues.md
- expenses.md
