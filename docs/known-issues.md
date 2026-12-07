# Lifelong Apprentice — Known Issues

**Created:** December 6, 2026\
**Version:** 1.0\
**Last updated:** December 6, 2026

## 1. Purpose

Maintain a record of known technical issues, limitations, outstanding validation and deployment dependencies.

Issues should be investigated, documented and resolved systematically rather than addressed through unverified workarounds.

## 2. Issue register

| ID | Description | Priority | Status |
|---|---|---|---|
| LA-001 | Hugo and Blowfish compatibility warning | Medium | Open |
| LA-002 | ICC profile preservation in generated images | Low | Investigation pending |
| LA-003 | Navigation depends on unpublished content | Medium | Open |
| LA-004 | Photograph privacy and publication review | High | Pending |
| LA-005 | Production build validation | High | Pending |
| LA-006 | GitHub Pages deployment | Medium | Planned |
| LA-007 | Custom domain DNS configuration | Medium | Planned |
| LA-008 | HTTPS configuration | High | Planned |
| LA-009 | Physical mobile device testing | Low | Pending |

Priorities reflect the current development stage and may change as deployment approaches.

## 3. Open issues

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

**Observations:**

- Hugo 0.171.1 exceeds the declared maximum version of 0.171.0.
- The installed Hugo version reports the withdeploy build identifier.
- Whether the installed build satisfies the extended requirement has not been confirmed.
- Local development server starts successfully.
- Initial production build completed successfully.
- Desktop and mobile layouts render correctly.
- Featured photographs and hero images render correctly.

**Impact:**

No functional failure has been observed during initial testing. However, compatibility with all theme features has not been established.

**Investigation plan:**

1. Confirm the installed Hugo build capabilities.
2. Review official Hugo and Blowfish compatibility requirements.
3. Identify a supported Hugo and Blowfish version combination.
4. Evaluate whether to change Hugo or update Blowfish.
5. Repeat local and production build tests.
6. Confirm that the warning has been resolved.

Do not modify upstream theme compatibility declarations merely to suppress the warning.

**Priority:** Medium; resolve before production deployment.

**Status:** Open.

### LA-002 — ICC profile preservation in generated images

**Identified:** December 6, 2026

**Description:**

The photography preparation workflow successfully preserves the Display P3 ICC color profile in the source JPEG.

However, Hugo and Blowfish may generate resized or transformed image variants.

Color profile preservation in those generated images has not yet been independently verified.

**Investigation plan:**

- Identify Hugo-generated image variants.
- Inspect generated files using ExifTool.
- Compare source and generated image color profiles.
- Review visual consistency across browsers and devices.
- Determine whether additional color management is necessary.

**Reference:** photography-workflow.md

**Priority:** Low.

**Status:** Investigation pending.

### LA-003 — Navigation depends on unpublished content

**Identified:** December 6, 2026

**Description:**

The Behind the Mix navigation item links to a content section that remains in draft.

The navigation works in the local development environment when draft content is enabled.

**Risk:**

A production build may exclude the draft section, resulting in missing or incorrect navigation.

**Current mitigation:**

Keep the navigation configuration and unpublished content local until they are ready for publication.

**Resolution criteria:**

- Content section approved for publication.
- Navigation and associated content committed together.
- Production navigation verified.

**Priority:** Medium.

**Status:** Open.

### LA-004 — Photograph privacy and publication review

**Identified:** December 6, 2026

**Description:**

The first featured photograph has successfully passed metadata sanitization and local rendering tests.

Final publication approval remains outstanding.

**Required actions:**

- Review visible equipment labels and screens.
- Check for network addresses and other sensitive information.
- Review recognizable individuals where applicable.
- Confirm permission to publish where necessary.
- Approve the photograph before pushing it to GitHub.

Metadata removal does not remove sensitive information visible within an image.

**Priority:** High.

**Status:** Pending.

### LA-005 — Production build validation

**Description:**

An initial Hugo production build was completed successfully on December 5, 2026.

Subsequent content, navigation and visual configuration changes require additional production testing.

**Validation command:**

```bash
hugo --environment production
```

**Required checks:**

- Build completes successfully.
- Compatibility warnings are addressed.
- Draft content is excluded.
- Navigation links resolve correctly.
- Images and other assets render correctly.
- Generated files remain excluded from source control.
- Production URLs use the intended domain.

**Priority:** High.

**Status:** Pending.

## 4. Deployment dependencies

### LA-006 — GitHub Pages deployment

**Description:**

The website currently runs locally. Automated production deployment has not been configured.

**Required actions:**

- Create a GitHub Actions deployment workflow.
- Configure GitHub Pages.
- Ensure the Blowfish submodule is available during builds.
- Configure a compatible Hugo version.
- Validate deployment results.
- Document the publishing workflow.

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

**Outstanding validation:**

- Physical smartphone testing.
- Touch navigation.
- Mobile browser compatibility.
- Image loading performance.
- Portrait and landscape orientation.

**Priority:** Low during local development.

**Status:** Pending.

## 5. Resolved issues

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