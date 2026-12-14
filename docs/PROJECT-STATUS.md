# Lifelong Apprentice — Project Status

**Created:** December 10, 2026\
**Last updated:** December 13, 2026\
**Version:** 1.3

## 1. Current checkpoint

- Website: https://lifelongapprentice.com
- Repository: https://github.com/Epaphras1/lifelongapprentice
- Current phase: Content development and pre-deployment validation.
- Website deployment: Pending.
- Latest milestone: Under the Hood and its first article completed and validated locally.
- Next milestone: Complete documentation and repository closeout, then prepare deployment.

## 2. Project metrics

| Metric | December 10 | December 11 | December 12 |
|---|---|---|---|
| Expenditure | $6.68 | $6.68 | $6.68 |
| Git commits | 12 | 13 | 14 |
| Foundational documents | 8 | 8 | 8 |
| Completed articles | 1 | 1 | 2 |
| Completed standalone pages | 0 | 1 | 1 |
| Production pages | 17 | 18 | 21 |
| Resolved registered issues | 2 | 2 | 2 |
| Outstanding registered issues | 7 | 7 | 7 |
| Development time | Not tracked | Not tracked | Approximately 60 minutes |

These figures describe pre-commit session checkpoints. December 12
session duration is estimated, not precisely tracked. LA-010 was
registered on December 13, increasing the current outstanding
registered issue count to eight.

See [expenses](expenses.md) for the authoritative expense record
and [known issues](known-issues.md) for the authoritative issue
register.

## 3. Repository checkpoint

- Branch: `main`
- Last verified commit: `65873b5`
- Working tree: Clean at December 12 startup; December 12 website changes remain local as verified December 13.
- Local and remote branches: Synchronized at December 11 close; HEAD and origin/main aligned locally on December 13. Fresh remote verification remains pending.
- Current session changes: Pending final review, commit and push.
- Production build: Successful.
- Fresh production build: Successful.
- Full release validation: Outstanding.
- Website deployment: Pending.

### Recent documentation commits

| Commit | Description |
|---|---|
| `dc13d8b` | Add project status and session continuity documentation |
| `6a190d9` | Expand README with project documentation index |
| `18f7348` | Integrate project status into development workflow |
| `e7e7f06` | Reconcile known issues following production validation |
| `08a67c1` | Update project status following documentation maintenance |
| `65873b5` | Add About page and update project documentation |

## 4. Completed milestones

### Project foundation

- Registered the domain and established the GitHub repository.
- Configured Hugo and Blowfish using a Git submodule.
- Established development, editorial and photography workflows.
- Established architecture, technical decision, expense and issue documentation.

### Content development

- Completed the first Behind the Mix article.
- Completed technical and editorial reviews.
- Confirmed photograph publication permission and metadata sanitization.
- Established editorial and privacy principles.
- Reviewed desktop and responsive mobile layouts.
- Built the production website and pushed the first article to GitHub.

### Project continuity and documentation

- Created PROJECT-STATUS.md as the central project checkpoint.
- Expanded README.md with the project architecture,
  documentation index and development philosophy.
- Updated the development workflow to incorporate project
  status reviews at the beginning and end of each session.
- Established staged whitespace validation before committing.
- Established final repository synchronization checks.
- Reconciled the known-issues register with completed work.

### Production validation

- Completed a standard production build.
- Completed a fresh production build using a temporary destination.
- Verified that the Behind the Mix section and first article
  were included in the production output.
- Verified homepage navigation links against generated content paths.
- Identified obsolete image variants remaining in the existing
  production output directory.
- Established clean output destinations as a requirement
  for future production deployment.
- Resolved LA-003 and LA-004.
- Recorded partial validation of LA-005.
- Confirmed that the Git working tree remained clean
  following the December 10 production builds.

### About page development

- Defined the purpose and structure of the About page.
- Developed and approved original content describing the
  Lifelong Apprentice philosophy.
- Documented the motivation for learning through apprenticeship.
- Documented the importance of curiosity, mentorship,
  practical experience and tracking personal growth.
- Created the About page as a Hugo leaf bundle.
- Used native Blowfish front matter parameters to control
  standalone page presentation.
- Preserved global article presentation settings.
- Added About to the main website navigation.
- Explicitly configured homepage learning sections using
  the Blowfish mainSections parameter.
- Verified that About is excluded from the homepage
  recent articles list during local testing.
- Verified that the existing Behind the Mix article remains
  visible on the homepage.
- Reviewed desktop and responsive layouts.
- Reviewed light and dark appearance modes.
- Approved the content and disabled the draft flag.
- Completed a successful fresh production build.
- Verified generated About page HTML and homepage navigation links.

No custom HTML, CSS, JavaScript or upstream theme modifications
were required.

The About page was committed and pushed on December 11 (`65873b5`).

### Under the Hood development

- Established the automotive learning section and approved its first article.
- Used native Hugo leaf bundles and Blowfish configuration.
- Added navigation and homepage integration without custom code.
- Approved a temporary AI-generated illustration with explicit disclosure.
- Disabled both draft flags and completed initial responsive testing.
- Completed a fresh production build with 21 pages and verified selected links.

The changes remain local, pending documentation, review, commit and push.

## 5. Content register

### Articles

| Article | Section | Status | Commit |
|---|---|---|---|
| [Learning to Listen from the Musician’s Perspective](../content/behind-the-mix/learning-to-listen/index.md) | Behind the Mix | Publication-ready; website not deployed | `ef67477` |
| [My First Day in the Workshop](../content/under-the-hood/my-first-day-in-the-workshop/index.md) | Under the Hood | Approved locally; temporary illustration; website not deployed | Pending |

### Standalone pages

| Page | Purpose | Status | Commit |
|---|---|---|---|
| [About](../content/about/index.md) | Introduce the website, apprenticeship philosophy and motivation for documenting the learning journey | Publication-ready; website not deployed | `65873b5` |

### Content sections

| Section | Status |
|---|---|
| Behind the Mix | Established; first article completed |
| Under the Hood | Established locally; first article completed |

Additional content sections will be introduced incrementally
as meaningful learning experiences are prepared for publication.

## 6. Outstanding work

See [known issues](known-issues.md) for the authoritative issue
register, investigation details and resolution criteria.

### Current issue summary

| ID | Description | Status |
|---|---|---|
| LA-001 | Hugo and Blowfish compatibility warning | Open |
| LA-002 | ICC profile preservation in generated images | Investigation pending |
| LA-003 | Navigation depends on unpublished content | Resolved |
| LA-004 | Photograph privacy and publication review | Resolved |
| LA-005 | Production build validation | Partially validated |
| LA-006 | GitHub Pages deployment | Planned |
| LA-007 | Custom domain DNS configuration | Planned |
| LA-008 | HTTPS configuration | Planned |
| LA-009 | Physical mobile device testing | Pending |
| LA-010 | Scroll-to-top control overlaps footer attribution | Open |

LA-004 is resolved for the first article and its featured
photograph. Future photographs remain subject to the established
editorial, privacy and photography review procedures.

LA-005 remains partially validated until all release criteria
have been satisfied.

The December 12 production build completed successfully,
but the Hugo and Blowfish compatibility warning remains present.

Responsive browser testing has been expanded to include
tablet viewport dimensions. Physical mobile device testing
remains outstanding under LA-009.

No new registered issues were identified during the
December 11 development session.

### Content development

- Replace the temporary Under the Hood illustration with an original Jetta photograph after privacy and metadata review. Remove the illustration disclosure when replaced.
- Continue developing Under the Hood articles.
- Continue developing Behind the Mix articles.
- Continue documenting meaningful learning experiences.
- Prepare future articles using the established editorial
  and photography workflows.
- Introduce additional learning sections when sufficient
  publication-ready content is available.

### Technical validation

- Resolve the Hugo and Blowfish compatibility warning.
- Verify ICC profile preservation in generated images.
- Complete production release validation.
- Explicitly verify draft content exclusion.
- Verify all production navigation links.
- Verify production image and asset rendering.
- Generated public output exclusion verified December 12; recheck during release validation.
- Validate production URLs against the intended domain.
- Complete physical mobile device testing.

### Deployment

- Configure GitHub Actions and GitHub Pages.
- Ensure deployment uses a clean production output destination.
- Configure the custom domain.
- Configure and verify HTTPS.
- Validate the deployed website before public launch.

## 7. Next steps

1. Complete PROJECT-STATUS.md version 1.3 — Completed December 13.
2. Update architecture.md — Completed December 13.
3. Update known-issues.md and register LA-010 — Completed December 13.
4. Review, commit and push the approved changes.
5. Verify repository synchronization and working tree status.
6. Replace the temporary featured image with an original photograph.
7. Begin deployment preparation, including LA-001, LA-002 and remaining release checks.
8. Configure DNS and HTTPS, complete release validation and launch.

## 8. Session log

### December 10, 2026 — Article completion

Completed the first Behind the Mix article, established
editorial and privacy principles, reviewed the photograph
and layouts, ran a successful production build, and committed
and pushed the approved changes.

The article completion checkpoint was `ef67477`, with a clean
working tree synchronized with GitHub.

### December 10, 2026 — Documentation and project continuity

Established a repository-based project continuity process
to reduce dependence on external conversation history.

Completed:

- Central project status document.
- README documentation index.
- Updated development session startup and closeout procedures.
- Staged whitespace validation.
- Fresh production build validation.
- Known-issues reconciliation.

The fresh production build generated 17 pages, seven static
files, two processed images and two aliases in 73 milliseconds.

The Behind the Mix section, first article and associated
homepage links were verified in the fresh production output.

Two obsolete image variants were identified in the existing
production output directory. Clean production output destinations
will be used for future deployment validation.

LA-003 and LA-004 were resolved. LA-005 remains partially
validated. The Hugo compatibility warning and generated image
color profile investigation remain outstanding.

The last verified repository checkpoint before the final
project status update was `e7e7f06`, with a clean working
tree synchronized with GitHub.

No additional expenditure was recorded.

The next development milestone was the About page.

### December 11, 2026 — About page development

**Objective:**

Create a standalone About page introducing Lifelong Apprentice,
its learning philosophy and the motivation for documenting
a lifelong journey of learning.

**Starting repository checkpoint:** `08a67c1`

The working tree was clean and synchronized with GitHub
at the beginning of the session.

**Content development:**

Developed the About page through a collaborative writing
and editorial review process.

The approved content describes:

- The satisfaction of learning how things work.
- The progression from curiosity to practical competence.
- Learning through observation, mentorship and experience.
- Turning curiosity into opportunities to learn.
- Being useful to the people who provide learning opportunities.
- Documenting incremental progress, mistakes and lessons learned.
- Encouraging others through shared learning experiences.

The original writing voice and personal learning philosophy
were preserved.

**Technical implementation:**

Created the standalone page at:

```text
content/about/index.md
```

Used native Blowfish front matter overrides to disable
article-specific presentation features:

```toml
showDate = false
showAuthor = false
showReadingTime = false
showWordCount = false
showPagination = false
showHero = false
```

Added the About page to the main navigation:

```toml
[[main]]
  name = "About"
  pageRef = "about"
  weight = 20
```

Explicitly configured the homepage learning sections:

```toml
mainSections = ["behind-the-mix"]
```

This configuration excludes standalone pages from the
homepage recent articles list while retaining learning
articles from the selected sections.

Future learning sections should be added to mainSections
when they are intended to appear on the homepage.

**Visual validation:**

- Desktop layout reviewed.
- About page navigation verified.
- Article-specific metadata hidden.
- Hero image and article pagination disabled.
- Homepage recent article presentation preserved.
- Responsive browser testing completed.
- Light and dark appearance modes reviewed.

Responsive viewport dimensions:

| Device representation | Dimensions | Result |
|---|---|---|
| Small mobile | 320 × 480 | Passed |
| Smartphone | 390 × 844 | Passed |
| Tablet | 768 × 1024 | Passed |

Physical mobile device testing remains outstanding.

**Production validation:**

The About page was approved and its draft flag disabled.

A fresh production build was completed using:

```bash
BUILD_DIR=$(mktemp -d)
hugo --environment production --destination "$BUILD_DIR"
```

Build results:

| Metric | Result |
|---|---|
| Pages | 18 |
| Paginator pages | 0 |
| Non-page files | 1 |
| Static files | 7 |
| Processed images | 2 |
| Aliases | 2 |
| Build time | 69 ms |
| Production build | Successful |
| Compatibility warning | Present |

Verified generated content:

```text
about/index.html
behind-the-mix/index.html
behind-the-mix/learning-to-listen/index.html
```

Verified homepage links:

```text
/about/
/behind-the-mix/
/behind-the-mix/learning-to-listen/
```

Full production release validation remains outstanding.

**Technical decisions:**

- LA-TD-013 — Explicit homepage content selection.
- LA-TD-014 — Clean production build destinations.
- LA-DD-004 — Standalone page presentation.

Existing decisions were also reconciled to reflect
completed implementation and established development practices.

**Documentation maintenance:**

Documentation updates prepared during the session:

- architecture.md
- development-workflow.md
- decision-log.md
- known-issues.md
- PROJECT-STATUS.md

The architecture now distinguishes standalone pages
from thematic learning sections.

The development workflow includes standalone page creation,
homepage content selection, tablet viewport testing,
appearance testing and fresh production build validation.

The known-issues register records the latest production
and responsive testing results without prematurely
closing outstanding issues.

Final documentation and Git review remain pending
at the time of this status update.

**Lessons learned:**

- Standalone pages and learning articles serve different purposes.
- Native front matter overrides allow page-specific presentation
  without changing global article settings.
- Explicit homepage content selection provides predictable
  behavior as the website grows.
- Navigation changes should be coordinated with content approval.
- Responsive browser testing should include multiple viewport
  dimensions and appearance modes.
- Successful local and production builds do not replace
  complete release validation.

**Expenditure:**

No additional expenditure was recorded.

Total project expenditure remains $6.68.

**Outstanding work:**

- Complete final documentation review.
- Review all website source changes.
- Stage and inspect approved changes.
- Commit and push the December 11 changes.
- Verify final repository synchronization.
- Resolve the Hugo and Blowfish compatibility warning.
- Investigate generated image ICC profile preservation.
- Complete physical mobile device testing.
- Configure production deployment.

**Next proposed development milestone:**

Develop the Mechanic's Apprenticeship content section
and prepare its first publication-ready article.

### December 11 closeout — verified retrospectively

The approved About page and documentation changes were committed and pushed as
`65873b5`. HEAD and origin/main matched after fetching, the working tree was
clean, and the repository contained 14 commits. This closes the December 11
Git tasks recorded above.

### December 12, 2026 — Under the Hood

**Objectives and checkpoint:**

Started with a clean working tree at `65873b5`. Reviewed project status,
architecture and editorial guidance. Developed the automotive learning section
and its first article, My First Day in the Workshop, based on the November 5
learning experience. Approved the article with a mentor pseudonym and without
identifying workshop or location details.

**Implementation:**

- `content/under-the-hood/_index.md`
- `content/under-the-hood/my-first-day-in-the-workshop/index.md`
- `content/under-the-hood/my-first-day-in-the-workshop/featured.jpg`
- Both content draft flags verified false.
- Main navigation weights: Behind the Mix 10, Under the Hood 20, About 30.
- `mainSections = ["behind-the-mix", "under-the-hood"]`.
- No custom HTML, CSS, JavaScript or upstream theme modifications.

**Photography:**

Approved a temporary AI-generated workshop illustration, with disclosure in
article text. JPEG: 1536 × 1024, approximately 341 KiB, sRGB ICC profile;
no personal EXIF or GPS metadata apparent in ExifTool review. Replace with
an original Jetta photograph after visual and metadata review, then remove
the temporary illustration disclosure. Photograph availability is unconfirmed.

**Responsive review:**

Desktop homepage, section and article reviewed. Homepage showed both article
cards and excluded About. Mobile homepage at 390 × 884 and tablet homepage at
768 × 1024 reviewed; 320 × 480 homepage top reviewed only. Mobile menu and
article top reviewed at 390 × 844. At the bottom of the light-mode article,
the scroll-to-top control overlapped footer attribution (proposed LA-010).
Full viewport coverage, link regression, appearance checks and physical device
testing remain outstanding.

**Production validation:**

Fresh production build using a temporary destination succeeded in 70 ms.
21 pages, 0 paginator pages, 2 non-page files, 7 static files, 4 processed
images, 3 aliases and 0 cleaned files. Hugo/Blowfish compatibility warning
remains. Verified generated HTML for homepage, About, both sections and both
articles; verified homepage links to these sections, articles and About, and
Under the Hood section link to its article. New featured image and two
processed variants present. `git ls-files public/` returned no tracked files.
Full release validation remains outstanding, including explicit draft exclusion,
all links, rendered assets, domain URLs and physical mobile testing.

**Decisions and expenditure:**

Applied existing decisions LA-TD-008, LA-TD-013, LA-TD-014 and LA-DD-003.
No new technical decision or expenditure recorded. Total expenditure $6.68.
Estimated development time: 60 minutes; exact duration unavailable.

**Closeout:**

Documentation copy was truncated; original version 1.2 restored safely.
Website changes preserved. No commit, push or deployment performed.

### December 13, 2026 — Session startup (in progress)

Session started at 6:46 PM EST. Verified HEAD and origin/main at `65873b5`,
modified menus.en.toml and params.toml, and untracked content/under-the-hood/.
Verified original status document had 518 newline characters and no Git diff.
Priorities are listed in section 7. Explain newly introduced commands before
execution as part of the learning-first workflow. Updated PROJECT-STATUS.md to v1.3, architecture.md to v1.2,
known-issues.md to v1.3 and development-workflow.md to v1.3.
Registered LA-010, bringing the outstanding issue count to eight.
Formalized the command explanation and learning requirements.

Final session duration, commit and synchronization remain pending.

## 9. Maintaining this document

Review this document at the start of each session and update
it before committing approved session changes.

Record the last verified repository checkpoint without
attempting to predict the hash of the commit containing
this document.

After committing and pushing, verify the final repository
status and synchronization with GitHub.

The repository is the source of truth for project continuity.

Keep detailed records in their respective documents:

- [Architecture](architecture.md)
- [Decision log](decision-log.md)
- [Development workflow](development-workflow.md)
- [Editorial guidelines](editorial-guidelines.md)
- [Expenses](expenses.md)
- [Known issues](known-issues.md)
- [Photography workflow](photography-workflow.md)

**Always curious. Always learning.**
