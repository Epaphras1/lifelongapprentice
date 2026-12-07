# Lifelong Apprentice — Technical Architecture

**Created:** December 6, 2026\
**Version:** 1.0\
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
       localhost:1313
```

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

## 7. Content architecture

Content is organized into thematic sections.

The first section under development is Behind the Mix, documenting experiences in live sound and audio engineering.

```text
content/
└── behind-the-mix/
    ├── _index.md
    └── learning-to-listen/
        ├── index.md
        └── featured.jpg
```

Individual articles use Hugo leaf bundles, allowing photographs and article content to be maintained together.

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

Desktop and initial mobile layouts have been successfully reviewed. Featured images, article hero images and local navigation have been tested.

GitHub Pages deployment, production DNS configuration and HTTPS remain outstanding.

A Hugo and Blowfish version compatibility warning remains under investigation.

## 11. Related documentation

- development-workflow.md
- photography-workflow.md
- decision-log.md
- known-issues.md
- expenses.md
