# Lifelong Apprentice — Known Issues

**Created:** December 6, 2026\
**Version:** 1.4\
**Last updated:** December 13, 2026

## 1. Purpose

Maintain a record of known technical issues, limitations, outstanding validation and deployment dependencies.

Issues should be investigated, documented and resolved systematically rather than addressed through unverified workarounds.

## 2. Issue register

| ID | Description | Priority | Status |
|---|---|---|---|
| LA-001 | Hugo and Blowfish compatibility warning | Medium | Resolved |
| LA-002 | ICC profile preservation in generated images | Low | Investigation pending |
| LA-003 | Navigation depends on unpublished content | Medium | Resolved |
| LA-004 | Photograph privacy and publication review | High | Resolved |
| LA-005 | Production build validation | High | Partially validated |
| LA-006 | GitHub Pages deployment | Medium | Planned |
| LA-007 | Custom domain DNS configuration | Medium | Planned |
| LA-008 | HTTPS configuration | High | Planned |
| LA-009 | Physical mobile device testing | Low | Pending |
| LA-010 | Mobile scroll-to-top button overlaps footer attribution | Low | Open |

Priorities reflect the current development stage and may change as deployment approaches.

## 3. Open issues

### LA-002 — ICC profile preservation in generated images

**Identified:** December 6, 2026

**Description:**

The photography preparation workflow successfully preserves the Display P3 ICC color profile in the source JPEG.

However, Hugo and Blowfish may generate resized or transformed image variants.

Color profile preservation in those generated images has not yet been independently verified.

**December 10, 2026 update:**

A production build using a fresh temporary destination identified two generated image variants for the first Behind the Mix article:

- featured_hu_32bfa7d5372e3dd2.jpg
- featured_hu_a161d3e3dc7910ab.jpg

The existing public directory contained two additional image variants that were not present in the fresh build.

Future color profile validation should use the image variants produced by a fresh production build rather than relying on an existing output directory.

**December 12, 2026 update:**

The fresh production build generated two variants for My First Day in the Workshop:

- featured_hu_d8c582a4d088e7b8.jpg (140K)
- featured_hu_f0951fa0192dc011.jpg (46K)

The temporary source illustration (341K) contains an sRGB ICC profile. Generated variant profiles have not been verified. Repeat validation when the original photograph replaces the illustration.

**Investigation plan:**

- Identify Hugo-generated image variants.
- Inspect generated files using ExifTool.
- Compare source and generated image color profiles.
- Review visual consistency across browsers and devices.
- Determine whether additional color management is necessary.

**Reference:** [Photography workflow](photography-workflow.md)

**Priority:** Low.

**Status:** Investigation pending.

### LA-005 — Production build validation

**Description:**

An initial Hugo production build was completed successfully on December 5, 2026.

Subsequent content, navigation and visual configuration changes require additional production testing.

**Validation command:**

```bash
hugo --environment production
```

**Fresh production build:**

```bash
BUILD_DIR=$(mktemp -d)
hugo --environment production --destination "$BUILD_DIR"
```

Using a temporary destination allows production output to be inspected independently of artifacts remaining from previous builds.

**December 10, 2026 validation results:**

| Metric | Result |
|---|---|
| Pages | 17 |
| Paginator pages | 0 |
| Non-page files | 1 |
| Static files | 7 |
| Processed images | 2 |
| Aliases | 2 |
| Fresh build time | 73 ms |
| Production build | Successful |
| Git working tree | Clean |
| Compatibility warning | Present |

**Completed validation:**

- Standard production build completed successfully.
- Fresh production build completed successfully.
- Behind the Mix section generated successfully.
- First article generated successfully.
- Homepage navigation and article links matched generated content paths.
- Original featured photograph and two generated image variants were present in the fresh build.
- Git working tree remained clean following production builds.

**December 11, 2026 validation results:**

| Metric | Result |
|---|---|
| Pages | 18 |
| Paginator pages | 0 |
| Non-page files | 1 |
| Static files | 7 |
| Processed images | 2 |
| Aliases | 2 |
| Fresh build time | 69 ms |
| Production build | Successful |
| Compatibility warning | Present |

**Completed validation:**

- About page approved and draft flag disabled.
- Fresh production build completed successfully.
- About, Behind the Mix and Learning to Listen HTML files generated.
- Homepage links to these pages matched generated content paths.
- Local homepage recent articles list retained the existing article and excluded About.
- Website source changes remained uncommitted at the time of validation.

**December 12, 2026 validation results:**

| Metric | Result |
|---|---|
| Pages | 21 |
| Paginator pages | 0 |
| Non-page files | 2 |
| Static files | 7 |
| Processed images | 4 |
| Aliases | 3 |
| Fresh build time | 70 ms |
| Production build | Successful |
| Compatibility warning | Present |

**Completed validation:**

- Under the Hood section and first article approved; both draft flags verified false.
- Fresh build generated homepage, About, both learning sections and both articles.
- Homepage links to both sections, both articles and About matched generated paths.
- Under the Hood section linked to its article.
- Source illustration and two generated image variants were present.
- `git ls-files public/` returned no output, confirming no tracked files under public/ at this checkpoint.
- Website changes remained local and uncommitted.

**December 13, 2026 validation results:**

| Metric | Result |
|---|---|
| Pages | 21 |
| Paginator pages | 0 |
| Non-page files | 2 |
| Static files | 7 |
| Processed images | 4 |
| Aliases | 3 |
| Cleaned | 0 |
| Fresh build time | 69 ms |
| Production build | Successful |
| Compatibility warning | Absent |

The fresh production build after the Blowfish upgrade matched the previous output counts. All nine local manual regression checks passed. This does not replace final production artifact and deployed-site validation.

**Build artifact observation:**

The existing public directory contained four generated image variants for the first article, while the fresh production build contained only two.

The two additional variants were artifacts remaining from previous builds.

This demonstrates the importance of using a clean output directory when validating production builds and preparing deployment artifacts.

**Required checks:**

- [x] Build completes successfully.
- [x] Compatibility warning addressed under LA-001 on December 13; repeat at release.
- [ ] Draft content is excluded.
- [ ] All navigation links resolve correctly.
- [ ] Images and other assets render correctly in the production website.
- [x] Generated files under public/ are not tracked at the December 12 checkpoint; repeat at release.
- [ ] Production URLs use the intended domain.

Navigation validation for Behind the Mix has been completed under LA-003. The December 11 fresh build also verified homepage links to About and the existing learning content. Full website navigation validation remains outstanding.

The clean Git working tree following the December 10 production builds provides initial evidence that production builds do not introduce tracked changes. The December 12 check explicitly verified that no files under public/ were tracked. Repeat this check during final release validation.

**Outstanding validation:**

- Complete generated image color profile validation under LA-002.
- Verify all production navigation links.
- Confirm draft content exclusion.
- Verify production image and asset rendering.
- Reconfirm generated output is excluded from source control at release.
- Validate production URLs against the intended domain.
- Repeat production validation after subsequent website changes.

**Lesson learned:**

A successful build does not guarantee that every file in an existing output directory belongs to the current build.

Use a clean output destination when validating production artifacts.

**Priority:** High.

**Status:** Partially validated.

### LA-010 — Mobile scroll-to-top button overlaps footer attribution

**Identified:** December 12, 2026

**Environment:** Firefox Responsive Design Mode, 390 × 844 pixels, light appearance.

**Observed behavior:** At the bottom of My First Day in the Workshop, the scroll-to-top control visually overlaps the footer attribution.

**Expected behavior:** Footer attribution and scroll-to-top control remain visually distinct and usable.

**Impact:** Minor visual overlap; functional impact has not been established.

**Investigation plan:**

- Reproduce on the affected article and check other pages.
- Compare viewport sizes, light and dark modes, and physical devices.
- Inspect native Blowfish footer and scroll-to-top behavior.
- Evaluate native configuration options before considering custom CSS.
- Verify footer readability and control usability after any change.

**Root cause:** Not established.

**Priority:** Low.

**Status:** Open.

## 4. Deployment dependencies

### LA-006 — GitHub Pages deployment

**Description:**

The website currently runs locally. Automated production deployment has not been configured.

**Required actions:**

- Create a GitHub Actions deployment workflow.
- Configure GitHub Pages.
- Ensure the Blowfish submodule is available during builds.
- Configure a compatible Hugo version.
- Ensure production builds use a clean output destination.
- Validate deployment results.
- Document the publishing workflow.

**Implementation considerations:**

Production deployment should use a clean build environment and avoid publishing artifacts remaining from previous builds.

The December 10 production validation under LA-005 demonstrated that repeated local builds can leave obsolete image variants in an existing output directory.

**Priority:** Medium.

**Status:** Planned.

### LA-007 — Custom domain DNS configuration

**Description:**

The lifelongapprentice.com domain has been registered through Namecheap but has not been connected to GitHub Pages.

**Required actions:**

- Configure the custom domain in GitHub Pages.
- Verify domain ownership where supported.
- Configure the required DNS records in Namecheap.
- Verify DNS resolution.
- Confirm that the intended domain serves the website.

**Dependency:** GitHub Pages configuration.

**Priority:** Medium.

**Status:** Planned.

### LA-008 — HTTPS configuration

**Description:**

Production HTTPS has not yet been configured or verified.

**Required actions:**

- Confirm successful custom domain configuration.
- Verify TLS certificate provisioning.
- Enable HTTPS enforcement.
- Test HTTPS access.
- Check for mixed-content issues.

**Dependency:** GitHub Pages and DNS configuration.

**Priority:** High before public launch.

**Status:** Planned.

### LA-009 — Physical mobile device testing

**Description:**

Initial responsive design testing was completed using Firefox Responsive Design Mode.

**Validated viewport sizes:**

- 320 × 480 pixels.
- 390 × 844 pixels.

Homepage, section and article layouts rendered successfully during initial visual testing.

**December 11, 2026 update:**

- About page responsive layouts reviewed at 320 × 480, 390 × 844 and 768 × 1024 pixels.
- Light and dark appearance modes reviewed successfully.
- Physical device testing remains outstanding.

**December 12, 2026 update:**

- Homepage reviewed at 390 × 884 and 768 × 1024 pixels; cards stacked on mobile and appeared side by side on tablet.
- Homepage top reviewed at 320 × 480 pixels; below-fold review remains outstanding.
- Mobile menu reviewed at 390 × 844 pixels; all three navigation items were visible.
- Automotive article top reviewed in dark mode at 390 × 844 pixels.
- Article bottom reviewed in light mode at 390 × 844 pixels; footer overlap recorded under LA-010.
- These were visual browser checks, not complete navigation or physical device validation.
- Full responsive section and article coverage remains outstanding.

**December 13, 2026 update:**

- User reported the 390 × 844 mobile layout regression check passed after the Blowfish upgrade.
- Physical device testing and the separately registered footer overlap issue LA-010 remain outstanding.

**Outstanding validation:**

- Physical smartphone testing.
- Touch navigation.
- Mobile browser compatibility.
- Image loading performance.
- Portrait and landscape orientation.

**Priority:** Low during local development.

**Status:** Pending.

## 5. Resolved issues

### LA-001 — Hugo and Blowfish compatibility warning

**Identified:** December 5, 2026

**Environment:**

- Hugo: 0.171.1+withdeploy
- Blowfish: v3.12.0-1-g2ae3b792
- Operating system: macOS ARM64

**Observed warning:**

```text
WARN Module "blowfish" is not compatible with this Hugo version:
0.168.0/0.171.0 extended; run "hugo mod graph" for more information.
```

**Theme compatibility declaration:**

```toml
[module.hugoVersion]
  extended = true
  min = "0.168.0"
  max = "0.171.0"
```

**Observations before resolution:**

- Hugo 0.171.1 exceeds the declared maximum version of 0.171.0.
- The installed Hugo version reports the withdeploy build identifier.
- Whether the installed build satisfies the extended requirement has not been confirmed.
- Local development server starts successfully.
- Initial production build completed successfully.
- Desktop and mobile layouts render correctly.
- Featured photographs and hero images render correctly.
- Additional production builds completed successfully on December 10, 2026.
- A production build using a fresh temporary destination also completed successfully.
- The December 11 fresh production build completed successfully after adding the About page.
- The December 12 fresh production build generated 21 pages successfully after adding Under the Hood.
- The compatibility warning remains present.

**Impact:**

No functional failure has been observed during testing. However, compatibility with all theme features has not been established.

**Investigation plan:**

1. Confirm the installed Hugo build capabilities.
2. Review official Hugo and Blowfish compatibility requirements.
3. Identify a supported Hugo and Blowfish version combination.
4. Evaluate whether to change Hugo or update Blowfish.
5. Repeat local and production build tests.
6. Confirm that the warning has been resolved.

Do not modify upstream theme compatibility declarations merely to suppress the warning.

**Priority:** Medium; resolve before production deployment.

**December 13, 2026 investigation and resolution:**

- Confirmed Hugo 0.171.1+withdeploy on macOS ARM64 and the official Blowfish upstream repository.
- Fetched upstream revisions and reviewed the compatibility change in ad05f1d6 and merged PR #3194.
- Selected the minimal merged revision 8c1b9f84 rather than the newer upstream main revision containing unrelated dependency changes.
- User approved the upgrade; the submodule was checked out at the selected revision in detached HEAD state.
- No upstream files were edited locally and Hugo was not downgraded.

**Root cause:** Hugo 0.171.1 exceeded the theme's declared maximum of 0.171.0. The separate extended-build requirement was not independently verified; the updated declaration retains extended = true.

**Resolution:** Adopt upstream PR #3194, which declares Hugo 0.169.0 through 0.172.0 as supported.

| Attribute | Previous | Updated |
|---|---|---|
| Blowfish revision | `2ae3b7921a5ec51b3d5234788825373db50575b5` | `8c1b9f84606b97f9fa3ca474daf9f6fe98c0b49f` |
| Git description | v3.12.0-1-g2ae3b792 | v3.12.0-3-g8c1b9f84 |
| Hugo version | 0.171.1+withdeploy | 0.171.1+withdeploy |

**Validation:**

- Fresh production build completed in 69 ms without compatibility warnings or build errors: 21 pages, 0 paginator pages, 2 non-page files, 7 static files, 4 processed images, 3 aliases and 0 cleaned files. Output counts matched the December 12 baseline.
- Existing development server automatically rebuilt in 125 ms without an observed compatibility warning. Fresh server startup was not independently tested.
- User reported all nine manual regression checks passed: homepage and featured images, Behind the Mix section, Learning to Listen article, Under the Hood section, My First Day in the Workshop article, About page, navigation links, light and dark appearance, and mobile layout at 390 × 844 pixels.
- Full production release validation and physical mobile testing remain outstanding under LA-005 and LA-009.

**Rollback:** Before committing, restore the previous submodule revision if necessary:

```bash
git -C themes/blowfish checkout --detach 2ae3b7921a5ec51b3d5234788825373db50575b5
```

After committing, coordinate any rollback with the parent repository's recorded submodule revision and repeat build and regression tests.

**Residual risk:** The selected upstream revision is untagged. Review future tagged releases before upgrading again.

**Lesson learned:** Prefer minimal, reviewed, reversible upstream changes. Validate the intended fix and previously working functionality before accepting a dependency upgrade.

**Resolved:** December 13, 2026 (local validation).

**Git commit:** Parent repository commit and synchronization pending at this checkpoint.

**Status:** Resolved.

### LA-R001 — ICC profile removed during metadata cleaning

**Identified:** December 6, 2026

**Resolved:** December 6, 2026

**Problem:**

The initial metadata cleaning command removed the ICC color profile along with identifying metadata.

**Original command:**

```bash
exiftool -all= -overwrite_original featured.jpg
```

**Resolution:**

Regenerate the JPEG from the original HEIC and use:

```bash
exiftool -all= --ICC_Profile:all -overwrite_original featured.jpg
```

**Validation:**

- Identifying metadata removed.
- Display P3 ICC profile preserved.
- Image dimensions unchanged.
- Website image rendering successful.

**Lesson learned:**

Always establish a metadata baseline before modifying a photograph.

**Status:** Resolved.

### LA-R002 — Featured photograph absent from article page

**Identified:** December 6, 2026

**Resolved:** December 6, 2026

**Problem:**

The featured photograph appeared on article cards but not on the individual article page.

**Root cause:**

Article hero images were disabled in the Blowfish configuration.

**Resolution:**

Update config/_default/params.toml:

```toml
[article]
  showHero = true
  heroStyle = "big"
```

**Validation:**

- All four native hero styles evaluated.
- Desktop article rendering verified.
- Mobile article rendering verified.
- Big hero style selected.

**Git commit:** 6154b47

**Status:** Resolved.

### LA-003 — Navigation depends on unpublished content

**Identified:** December 6, 2026

**Resolved:** December 10, 2026

**Original description:**

The Behind the Mix navigation item linked to a content section that remained in draft.

The navigation worked in the local development environment when draft content was enabled.

**Risk:**

A production build could exclude the draft section, resulting in missing or incorrect navigation.

**Original mitigation:**

Keep the navigation configuration and unpublished content local until they are ready for publication.

**Resolution criteria:**

- Content section approved for publication.
- Navigation and associated content committed together.
- Production navigation verified.

**Resolution:**

The Behind the Mix section and its first article, Learning to Listen from the Musician's Perspective, were approved for publication and pushed to GitHub.

Production navigation was subsequently validated using both the existing output directory and a fresh temporary build destination.

**Validation commands:**

```bash
BUILD_DIR=$(mktemp -d)
hugo --environment production --destination "$BUILD_DIR"

ls -lh "$BUILD_DIR/behind-the-mix/"
ls -lh "$BUILD_DIR/behind-the-mix/learning-to-listen/"

grep -o 'href="[^"]*behind-the-mix[^"]*"' "$BUILD_DIR/index.html"

git status
```

**Observed navigation links:**

```text
href="/behind-the-mix/"
href="/behind-the-mix/"
href="/behind-the-mix/learning-to-listen/"
```

**Validation results:**

- Production build completed successfully.
- Fresh production build completed successfully.
- Behind the Mix section HTML generated.
- First article HTML generated.
- Homepage navigation links matched generated content paths.
- Git working tree remained clean.

**Related article commit:** ef67477

**Lesson learned:**

Navigation changes should be coordinated with the publication status of their associated content.

Production navigation should be validated without enabling draft content.

**Priority:** Medium.

**Status:** Resolved.

### LA-004 — Photograph privacy and publication review

**Identified:** December 6, 2026

**Resolved:** December 10, 2026

**Original description:**

The first featured photograph successfully passed metadata sanitization and local rendering tests.

Final publication approval remained outstanding.

**Original required actions:**

- Review visible equipment labels and screens.
- Check for network addresses and other sensitive information.
- Review recognizable individuals where applicable.
- Confirm permission to publish where necessary.
- Approve the photograph before pushing it to GitHub.

Metadata removal does not remove sensitive information visible within an image.

**Resolution:**

The December 10 article preparation session recorded completion of the photograph publication review, publication permission and metadata sanitization.

Editorial and privacy principles were established to guide the preparation of future articles and photographs.

The approved article and associated photograph were committed and pushed to GitHub.

**Validation:**

- Photograph publication approval recorded.
- Publication permission confirmed.
- Metadata sanitization verified.
- Desktop and responsive mobile layouts reviewed.
- Production build completed successfully.
- Approved article and photograph pushed to GitHub.

**Related article commit:** ef67477

**References:**

- [Editorial guidelines](editorial-guidelines.md)
- [Photography workflow](photography-workflow.md)

**Lesson learned:**

Photograph privacy requires both metadata inspection and visual review.

Permission to publish and removal of identifying information should be considered before photographs are committed to a public repository.

**Scope:**

This resolution applies to the first Behind the Mix article and its featured photograph.

All future photographs remain subject to the established editorial, privacy and photography review procedures.

**Priority:** High.

**Status:** Resolved.

## 6. Issue record template

### LA-XXX — Issue title

**Identified:**

**Environment:**

**Description:**

**Observed behavior:**

**Expected behavior:**

**Impact:**

**Troubleshooting performed:**

**Root cause:**

**Resolution:**

**Validation:**

**Git commit:**

**Priority:**

**Status:**

## 7. Issue management principles

- Understand the problem before implementing
