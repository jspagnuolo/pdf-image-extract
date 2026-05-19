# PDF Image Extraction

Notes and commands for pulling images out of PDFs delivered for the journal. The right tool depends on how the PDF was produced — the same command does not work for every file. Inspect first, then choose.

## Setup (one time)

Requires [Homebrew](https://brew.sh).

```bash
brew install poppler mupdf-tools imagemagick
```

| Tool | Provides | Used for |
|---|---|---|
| poppler | `pdfimages`, `pdftocairo` | Listing/extracting images, rendering pages |
| mupdf-tools | `mutool` | Alternative extractor, better for press-ready PDFs |
| imagemagick | `magick` | Fixing CMYK colorspace issues |

`sips` is already on macOS — no install needed.

## Step 1: identify what's inside

Before extracting, always run:

```bash
pdfimages -list path/to/file.pdf
```

Look at the `color`, `enc`, and `type` columns. Three patterns to recognize:

| Pattern in listing | PDF source | Go to |
|---|---|---|
| `rgb` JPEGs of varied dimensions, one per figure | Born-digital layout (InDesign → PDF) | [Section A](#a-born-digital-layout-pdfs) |
| Every page repeats: `jpeg` + `index` + `jbig2 smask`, all the same uniform page size | Scanned hardcopy + MRC-compressed | [Section B](#b-scanned-mrc-compressed-pdfs) |
| Lots of `cmyk` images, `devn` spot colors, many `smask` entries, large file | Press-ready PDF/X (for offset printing) | [Section C](#c-press-ready-pdfx-cmyk) |

## Step 2: extract

### A. Born-digital layout PDFs

Each placed photo is its own image. Straightforward.

```bash
mkdir -p output
pdfimages -all path/to/file.pdf output/img
```

You will get clean `.jpg` and `.png` files at their original embedded resolutions.

### B. Scanned, MRC-compressed PDFs

The "images" inside this kind of PDF are not photos — they are compression layers (a JPEG color background, an indexed palette layer, and a JBIG2 transparency mask) that the viewer composites at display time. Extracting them produces unviewable `.jb2e` and `.jb2g` files, which is correct behavior but useless to you.

Render the pages instead:

```bash
mkdir -p output
pdftocairo -png -r 300 path/to/file.pdf output/page
```

This flattens all layers into one PNG per page. There is no way to recover the original photos as discrete assets — that information was lost when the page was scanned.

### C. Press-ready PDF/X (CMYK)

Use `mutool extract`. It writes into the current directory, so always `cd` into a fresh folder first.

```bash
mkdir -p output && cd output
mutool extract ../path/to/file.pdf
```

`mutool` also dumps embedded fonts and small layout elements — see [Cleanup](#cleanup) below.

#### Fix CMYK negatives

After extracting, you will notice many JPEGs look like photographic negatives. This is the **Adobe inverted-CMYK** convention: Photoshop/InDesign write CMYK JPEGs with inverted sample values, and a `/Decode [1 0 1 0 1 0 1 0]` array in the PDF tells the renderer to flip them back. Standalone extractors (`pdfimages`, `mutool extract`, `sips`) do not honor that array. The fix is to invert the CMYK channels *before* converting to sRGB:

```bash
for f in image-*.jpg; do
  space=$(sips --getProperty space "$f" 2>/dev/null | awk '/space:/ {print $2}')
  if [ "$space" = "CMYK" ]; then
    magick "$f" -channel CMYK -negate +channel -colorspace sRGB "$f.tmp.jpg" && mv "$f.tmp.jpg" "$f"
  fi
done
```

Run that from inside the extraction folder. It only touches CMYK files; RGB and grayscale images are left alone.

Important: do **not** try to "fix" with `sips --matchTo ... sRGB Profile.icc` first. That converts CMYK → RGB without inverting the samples, and the result is still negative. If you have already done this by mistake, re-extract the originals and start over.

## Cleanup

`mutool extract` produces files you probably do not want:

- **Fonts**: `font-*.ttf`, `font-*.cff`, `font-*.cid` — embedded typefaces, safe to delete
- **Soft masks**: grayscale silhouettes saved as separate files alongside their parent image — used for transparency in the layout, not standalone art
- **Design elements**: extremely narrow images (e.g. 11 or 16 pixels wide) used as tinted column-edge strips
- **PAM files**: `.pam` is a raw image format; ImageMagick can convert them with `magick file.pam file.png` if you actually need them

A quick filter to keep only "real" photos by minimum dimension:

```bash
mkdir -p junk
for f in image-*.jpg image-*.png; do
  [ -f "$f" ] || continue
  w=$(sips --getProperty pixelWidth "$f" 2>/dev/null | awk '/pixelWidth:/ {print $2}')
  h=$(sips --getProperty pixelHeight "$f" 2>/dev/null | awk '/pixelHeight:/ {print $2}')
  if [ "${w:-0}" -lt 100 ] || [ "${h:-0}" -lt 100 ]; then
    mv "$f" junk/
  fi
done
```

## Reference: what the listing columns mean

When reading `pdfimages -list` output:

- **color** — `rgb` and `gray` extract cleanly. `cmyk` will appear inverted unless fixed. `index` is a palette image (PNG). `devn` is a spot color channel (Pantone, etc.) and rarely useful standalone.
- **enc** — `jpeg` writes `.jpg`. `image` writes `.png` or `.pam`. `jbig2` writes `.jb2e` + `.jb2g` (unviewable on its own — JBIG2 is a bilevel codec for scanned text).
- **type** — `image` is a real image. `smask` is a soft mask (transparency channel for the image immediately above it in the listing).
