# Lifelong Apprentice — Photography Workflow

**Created:** December 6, 2026\
**Version:** 1.0\
**Environment:** macOS\
**Status:** Initial workflow validated

## 1. Purpose

Establish a consistent and repeatable process for preparing original photographs for the Lifelong Apprentice website.

The objectives are to:

- Preserve visual quality.
- Protect personal privacy.
- Reduce website image sizes.
- Retain original photographs privately.
- Maintain consistent image preparation practices.

## 2. Required tools

| Tool | Purpose |
|---|---|
| sips | Image conversion and resizing |
| ExifTool | Metadata inspection and removal |
| Hugo | Website image processing |
| Blowfish | Website image presentation |

The sips utility is included with macOS.

Install ExifTool using Homebrew:

```bash
brew install exiftool
```

Verify installation:

```bash
exiftool -ver
```

## 3. Image standards

| Property | Standard |
|---|---|
| Original format | HEIC or original camera format |
| Website format | JPEG |
| Maximum dimension | 1920 pixels |
| Aspect ratio | Preserve original |
| Target file size | Approximately 500 KB where practical |
| Color profile | Preserve ICC profile |
| Identifying metadata | Remove |
| Featured image filename | featured.jpg |
| Article hero style | big |

These are initial project standards and may be revised as the website develops.

## 4. Photography workflow

```text
Original photograph
        |
Convert and resize
        |
Inspect metadata
        |
Remove identifying metadata
        |
Verify metadata and color profile
        |
Review visual quality and privacy
        |
Preview in Hugo
        |
Approve for publication
        |
Commit and push
```

## 5. Step-by-step procedure

### Step 1 — Preserve the original photograph

Keep the original HEIC photograph outside the public GitHub repository.

Never overwrite or modify the original during website image preparation.

### Step 2 — Navigate to the article directory

Example:

```bash
cd ~/src/github/lifelongapprentice/content/behind-the-mix/learning-to-listen/
```

Confirm the working directory:

```bash
pwd
ls -lh
```

### Step 3 — Convert and resize

```bash
sips -s format jpeg -Z 1920 ~/Downloads/IMG_7813.HEIC --out featured.jpg
```

Replace the source filename with the photograph being processed.

Command explanation:

| Argument | Purpose |
|---|---|
| -s format jpeg | Convert to JPEG |
| -Z 1920 | Limit the longest dimension to 1920 pixels |
| Source path | Original photograph |
| --out featured.jpg | Destination filename |

This operation preserves the original photograph and maintains its aspect ratio.

An existing destination file may be overwritten.

### Step 4 — Inspect metadata before cleaning

Display all recognized metadata:

```bash
exiftool -G1 -a -s featured.jpg
```

Command explanation:

| Argument | Purpose |
|---|---|
| -G1 | Display metadata group names |
| -a | Display duplicate tags |
| -s | Display short tag names |

Check for GPS metadata:

```bash
exiftool -GPS:all featured.jpg
```

Check for additional location-related metadata:

```bash
exiftool -G1 -a -s featured.jpg | grep -Ei 'gps|location|latitude|longitude'
```

Check the ICC color profile:

```bash
exiftool -ICC_Profile:all featured.jpg
```

Establish whether an ICC profile exists before removing metadata.

### Step 5 — Remove identifying metadata

```bash
exiftool -all= --ICC_Profile:all -overwrite_original featured.jpg
```

Command explanation:

| Argument | Purpose |
|---|---|
| -all= | Remove writable metadata |
| --ICC_Profile:all | Exclude the ICC profile group from removal |
| -overwrite_original | Update the JPEG without creating a backup file |

Expected output:

```text
1 image files updated
```

Only perform this operation on the converted website photograph, never the original camera file.

### Step 6 — Verify the cleaned photograph

```bash
exiftool -G1 -a -s featured.jpg
```

Confirm the absence of identifying metadata, including:

- GPS coordinates.
- Camera model.
- Original capture date and time.
- Camera settings.
- Unique photograph identifiers.
- Apple MakerNotes.
- Other identifying EXIF, IPTC or XMP information.

Confirm that the ICC profile remains:

```bash
exiftool -ICC_Profile:all featured.jpg
```

Verify image dimensions:

```bash
sips -g pixelWidth -g pixelHeight featured.jpg
```

Verify file size:

```bash
ls -lh featured.jpg
```

Filesystem timestamps and basic JPEG properties are expected to remain visible in ExifTool output.

### Step 7 — Review visual quality

Open the photograph:

```bash
open featured.jpg
```

Inspect:

- Image orientation.
- Color accuracy.
- Sharpness.
- Exposure.
- Composition.
- Visible sensitive information.

Removing metadata does not remove sensitive information visible within the photograph itself.

Review equipment labels, IP addresses, computer screens, identification badges, recognizable individuals and other private information.

Obtain permission to publish where necessary.

### Step 8 — Preview in Hugo

From the repository root:

```bash
hugo server --buildDrafts
```

Review the photograph on:

- Homepage article card.
- Section article card.
- Individual article page.
- Desktop viewport.
- Mobile viewport.

Blowfish automatically recognizes the featured.jpg filename within an article leaf bundle.

### Step 9 — Approve and commit

Only stage photographs that have passed the publication checklist.

Example:

```bash
git add content/behind-the-mix/learning-to-listen/featured.jpg
git diff --cached --stat
```

Review the staged files before committing and pushing.

The repository is public. Hugo's draft setting does not protect photographs committed to GitHub.

## 6. Initial validation results

**Validation date:** December 6, 2026

| Property | Before cleaning | After cleaning |
|---|---|---|
| Format | JPEG | JPEG |
| Dimensions | 1920 × 1440 | 1920 × 1440 |
| File size | 524 KB | 521 KB |
| GPS metadata | Absent | Absent |
| Camera model | Present | Removed |
| Capture timestamps | Present | Removed |
| Unique photograph identifier | Present | Removed |
| Apple MakerNotes | Present | Removed |
| ICC color profile | Display P3 | Display P3 |

Additional results:

- Featured image detection: Passed.
- Homepage card rendering: Passed.
- Section card rendering: Passed.
- Desktop article hero rendering: Passed.
- Mobile article hero rendering: Passed.

Final publication permission and visible sensitive information review remain separate requirements.

The ICC profile was verified in the source JPEG. Color profile preservation in Hugo-generated image variants has not yet been independently verified.

## 7. Lessons learned

### Image conversion does not sanitize metadata

Converting HEIC to JPEG using sips preserved camera information, capture timestamps, unique identifiers and the ICC profile.

A separate metadata cleaning step is necessary.

### Preserve the color profile

Removing all metadata without an exception also removed the ICC profile.

The validated ExifTool command preserves the ICC profile while removing other writable metadata.

### Establish a baseline before modifying files

Inspecting metadata before and after cleaning provides evidence that the intended changes were successful.

### Metadata removal is not a privacy guarantee

Sensitive information may still be visible in the photograph itself.

### Hero images may be cropped

The Blowfish big hero style crops photographs differently depending on viewport size.

Consider this when composing photographs for future articles.

## 8. Publication checklist

- [ ] Original photograph retained privately.
- [ ] JPEG conversion successful.
- [ ] Image dimensions verified.
- [ ] GPS and location metadata absent.
- [ ] Identifying camera metadata removed.
- [ ] Original capture timestamps removed.
- [ ] Unique photograph identifiers removed.
- [ ] ICC profile preserved where present.
- [ ] Image orientation and