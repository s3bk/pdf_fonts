# pdf_fonts

Font files the pdf-rs tools need at runtime, kept out of the crates so no
repository has to carry megabytes of fonts and none of them needs a submodule.

Everything here is fetched over `https` from this repository, either raw or as
a release file.

## `dejavu/`: substitute faces for the standard 14

DejaVu TrueType faces, used when a document names a font it does not carry and
the reader has to put something in its place (for example `pdfa_convert
--fontmap` embedding a font program so 6.2.11.4.1 of PDF/A is satisfied).

| file | stands in for |
| --- | --- |
| `DejaVuSans.ttf` | Arial, Helvetica, anything sans |
| `DejaVuSans-Bold.ttf` | the same, bold |
| `DejaVuSerif.ttf` | Times, anything serif |
| `DejaVuSerif-Bold.ttf` | the same, bold |
| `DejaVuSansMono.ttf` | Courier, anything monospaced |
| `DejaVuSansMono-Bold.ttf` | the same, bold |

Bold is the only distinction the pack draws: an oblique request is served
upright, and a substitute is always a *different* font from the one the file
names.

Licence: Bitstream Vera, see `dejavu/LICENSE.txt`. DejaVu changes are in the
public domain.

A single file is fetched with its raw URL, for example

    https://raw.githubusercontent.com/s3bk/pdf_fonts/master/dejavu/DejaVuSerif.ttf

## The base-35 Type 1 set (top level)

The URW clones of the standard 14 fonts as `.pfb`, with `fonts.json` mapping a
font name to its file. A reader points `$STANDARD_FONTS` at a directory holding
both (`pdf_render` and `pdf2md` do), and glyph outlines for documents that only
name the standard fonts come from here.

    git clone https://github.com/s3bk/pdf_fonts
    export STANDARD_FONTS=$PWD/pdf_fonts
