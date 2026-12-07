# Lifelong Apprentice — Technical Decision Log

**Created:** December 6, 2026\
**Version:** 1.0

## 1. Purpose

Maintain a historical record of significant technical, architectural and design decisions made throughout the development of Lifelong Apprentice.

Each decision records its context, rationale, alternatives where applicable, and implementation status.

Decisions may be revisited as requirements change or new knowledge is acquired.

## 2. Decision register

| ID | Decision | Date | Status |
|---|---|---|---|
| LA-TD-001 | Register a custom domain | 2026-12-05 | Implemented |
| LA-TD-002 | Use GitHub for source control | 2026-12-05 | Implemented |
| LA-TD-003 | Use Hugo as the static site generator | 2026-12-05 | Implemented |
| LA-TD-004 | Select Blowfish as the primary theme | 2026-12-05 | Implemented |
| LA-TD-005 | Manage Blowfish as a Git submodule | 2026-12-05 | Implemented |
| LA-TD-006 | Separate project and theme configuration | 2026-12-05 | Implemented |
| LA-TD-007 | Use GitHub Pages for hosting | 2026-12-05 | Planned |
| LA-TD-008 | Organize articles using Hugo leaf bundles | 2026-12-06 | Implemented locally |
| LA-TD-009 | Establish a photography preparation workflow | 2026-12-06 | Validated |
| LA-TD-010 | Preserve ICC profiles during metadata removal | 2026-12-06 | Validated |
| LA-TD-011 | Review drafts before pushing to GitHub | 2026-12-06 | Implemented |
| LA-DD-001 | Select the big article hero style | 2026-12-06 | Implemented |
| LA-DD-002 | Use the profile homepage layout | 2026-12-06 | Implemented |
| LA-DD-003 | Introduce navigation incrementally | 2026-12-06 | Implemented locally |
| LA-TD-012 | Maintain documentation alongside source code | 2026-12-06 | In progress |

## 3. Technical decisions

### LA-TD-001 — Custom domain

**Decision:** Register lifelongapprentice.com through Namecheap.

**Rationale:**

- Establish an independent website identity.
- Maintain control over the website address.
- Allow future hosting migrations without changing the domain.
- Avoid dependence on a hosting provider's subdomain.

**Implementation:**

- Domain registered.
- Domain privacy enabled.
- Automatic renewal enabled.
- Two-factor authentication enabled.

**Status:** Implemented.

### LA-TD-002 — GitHub source control

**Decision:** Maintain the website source code in a public GitHub repository.

**Rationale:**

- Maintain a history of changes.
- Support incremental development.
- Develop practical Git skills.
- Enable future automated deployment.
- Maintain portability of website source files.

**Trade-off:** Files pushed to the repository are publicly accessible, including unpublished drafts.

**Status:** Implemented.

### LA-TD-003 — Hugo static site generator

**Decision:** Use Hugo to generate the website.

**Rationale:**

- Fast static website generation.
- Markdown-based content management.
- No application database required.
- Simple hosting requirements.
- Opportunity to understand static website architecture.

**Trade-off:** Requires familiarity with configuration, templates and command-line development.

**Status:** Implemented.

### LA-TD-004 — Blowfish theme

**Decision:** Use Blowfish as the primary website theme, with Hugo Gallery as visual inspiration.

**Rationale:**

- Native support for articles and content sections.
- Photography and featured image capabilities.
- Responsive layouts.
- Configurable navigation and appearance.
- Reduced need for custom development.

**Alternative considered:** Hugo Gallery as the primary theme.

**Design principle:** Use Blowfish as the foundation rather than attempting to combine two independent themes.

**Status:** Implemented.

### LA-TD-005 — Git submodule

**Decision:** Install Blowfish as a Git submodule.

**Rationale:**

- Maintain separation between upstream theme files and project files.
- Track a specific theme revision.
- Allow deliberate and controlled theme upgrades.
- Avoid copying the entire theme into the project repository.

**Trade-off:** Repository cloning and theme updates require awareness of Git submodule behavior.

**Initial theme revision:** 2ae3b7921a5ec51b3d5234788825373db50575b5

**Status:** Implemented.

### LA-TD-006 — Configuration separation

**Decision:** Maintain project configuration under config/_default/.

**Rationale:**

- Avoid modifying upstream theme files.
- Make project-specific settings easier to identify.
- Reduce complications during theme upgrades.
- Maintain a clear separation of responsibilities.

**Status:** Implemented.

### LA-TD-007 — GitHub Pages hosting

**Decision:** Plan to host the generated static website using GitHub Pages and GitHub Actions.

**Rationale:**

- Integration with the existing source repository.
- No separate application server required.
- Support for custom domains and HTTPS.
- Low initial operating cost.
- Opportunity to learn automated deployment.

**Outstanding work:**

- Configure the deployment workflow.
- Enable GitHub Pages.
- Configure domain DNS records.
- Verify HTTPS.
- Validate the production website.

**Status:** Planned.

### LA-TD-008 — Hugo leaf bundles

**Decision:** Organize individual articles using Hugo leaf bundles.

**Example:**

```text
learning-to-listen/
├── index.md
└── featured.jpg
```

**Rationale:**

- Keep article content and associated photographs together.
- Simplify content organization.
- Support Hugo page resources.
- Enable native Blowfish featured image detection.

**Status:** Implemented and validated locally.

### LA-TD-009 — Photography preparation workflow

**Decision:** Establish a manual, repeatable image preparation workflow using sips and ExifTool.

**Initial standards:**

- JPEG website images.
- Maximum dimension of 1920 pixels.
- Approximately 500 KB per image where practical.
- Original photographs retained privately.
- Identifying metadata removed.
- ICC color profiles preserved.

**Rationale:**

- Balance image quality and website performance.
- Protect personal privacy.
- Understand each image processing operation before introducing automation.

**Reference:** photography-workflow.md

**Status:** Validated.

### LA-TD-010 — ICC color profile preservation

**Context:** Initial metadata removal also removed the photograph's ICC color profile.

**Decision:** Preserve the ICC profile while removing other writable metadata.

**Validated command:**

```bash
exiftool -all= --ICC_Profile:all -overwrite_original featured.jpg
```

**Rationale:**

- Preserve color interpretation.
- Avoid unnecessary changes to photographic appearance.
- Remove identifying camera and capture information.

**Validation:** The Display P3 profile remained after metadata cleaning.

**Limitation:** Color profile preservation in Hugo-generated image variants has not yet been independently verified.

**Status:** Validated.

### LA-TD-011 — Draft content privacy

**Decision:** Keep unfinished or sensitive content local until it has been reviewed.

**Rationale:**

The GitHub repository is public. Hugo's draft setting prevents normal website publication but does not restrict access to source files on GitHub.

**Implementation:**

- Explicitly stage approved files.
- Review staged changes before committing.
- Review photographs for metadata and visible sensitive information.
- Obtain publication permission where necessary.
- Commit dependent navigation and content together when ready.

**Status:** Implemented.

### LA-TD-012 — Project documentation

**Decision:** Maintain technical documentation alongside website source files in the docs/ directory.

**Rationale:**

- Preserve institutional knowledge.
- Record decisions and lessons learned.
- Support repeatable development workflows.
- Make future maintenance easier.
- Develop technical documentation skills.

**Status:** In progress.

## 4. Visual design decisions

### LA-DD-001 — Article hero style

**Decision:** Use the big hero style as the global article default.

**Alternatives evaluated:**

| Style | Observation |
|---|---|
| basic | Clean and compact, but more aggressive image cropping |
| big | Prominent photography with a clean reading layout |
| background | Atmospheric, but competes with article text |
| thumbAndBackground | Repeated imagery creates visual clutter |

**Selected configuration:**

```toml
[article]
  showHero = true
  heroStyle = "big"
```

**Rationale:**

- Supports photography-driven storytelling.
- Maintains a clean reading experience.
- Provides visual prominence without overlapping text.
- Uses native theme functionality.

**Validation:**

- Desktop article layout reviewed.
- Mobile article layout reviewed.
- Featured image rendering verified.

**Git commit:** 6154b47

**Status:** Implemented and pushed.

### LA-DD-002 — Homepage layout

**Decision:** Use the Blowfish profile homepage layout with recent article cards.

**Rationale:**

- Establish a personal website identity.
- Communicate the project's philosophy.
- Provide direct access to recent learning experiences.
- Maintain a simple and uncluttered homepage.

**Author name:** Epaphras

**Tagline:** Always curious. Always learning.

**Validation:** Desktop and initial mobile layouts reviewed.

**Status:** Implemented.

### LA-DD-003 — Incremental navigation

**Decision:** Introduce navigation items as their associated content sections are developed.

**Initial navigation item:** Behind the Mix.

**Rationale:**

- Avoid empty or incomplete content sections.
- Maintain meaningful navigation.
- Allow the website structure to evolve naturally.

**Implementation:**

```toml
[[main]]
  name = "Behind the Mix"
  pageRef = "behind-the-mix"
  weight = 10
```

Menu weights use increments of 10 as an initial convention.

**Status:** Implemented locally. Commit and publication pending content approval.

## 5. Development milestones

| Date | Commit | Milestone |
|---|---|---|
| 2026-12-05 | fddb98d | Initial repository commit |
| 2026-12-05 | 269c576 | Initialize Hugo website structure |
| 2026-12-05 | 34bb18c | Install and configure Blowfish theme |
| 2026-12-06 | a45c3c7 | Update website author name |
| 2026-12-06 | 6154b47 | Enable large hero images for articles |

## 6. Decision record template

Use the following template for future decisions.

### LA-TD-XXX — Decision title

**Date:**

**Context:**

**Decision:**

**Alternatives considered:**

**Rationale:**

**Trade-offs:**

**Validation:**

**Git commit:**

**Status:**

## 7. Guiding principle

Understand why a decision is being made before implementing it.

Prefer simplicity, maintainability and native capabilities. Revisit decisions when evidence or requirements justify a change.

**Always curious. Always learning.**
