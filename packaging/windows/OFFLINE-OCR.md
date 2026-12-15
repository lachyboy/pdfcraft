# Offline OCR for Windows x64

The preview includes a private Tesseract executable and 38 local language models in the
MSI and portable ZIP. It does not install a system service, change PATH or download models
on first use. Page images are processed locally. The separate helper uses a grayscale PGM
copy of each page, with transparent pixels composited over white.

On a fresh profile the interface follows the Windows display language. In Scan & OCR,
Automatic in the document language list follows the current interface at the start of
each run. For example, Slovak uses slk, Slovenian uses slv, and an English invoice in a
Slovak interface can be read by choosing English. Unsupported languages fall back to
English. This setting does not guess the document language from the pixels.
Changing the document language overrides the default until Automatic is selected again.
Existing engine preferences and PDFCRAFT_TESSERACT overrides are respected.

Choose Editable text to review words before saving a new document. Word locations and
box sizes guide layout. The output uses available fonts and cannot guarantee the original
typeface. Searchable Image keeps the original appearance.

## Packaging

Build the helper in a clean x64 w64devkit toolchain shell with PowerShell 7, CMake,
Ninja, tar and network access. The script verifies both source archives and the pinned
model files before use. Build in an empty directory outside the source tree.

```powershell
./packaging/windows/build-offline-ocr.ps1 -BuildDir C:\build\pdfcraft-ocr
```

In the normal PdfCraft MSVC release environment with the font and translation checkouts
available, use the staged payload from the first step.

```powershell
./packaging/windows/package.ps1 -Arch x64 -OfflineOcrDirectory C:\build\pdfcraft-ocr\payload
```

The release build embeds the helper's SHA-256 digest. Sign the helper before packaging
if signing is required. Replacing it afterwards invalidates the digest. The language
files and licence notices travel alongside it. Standard and nightly builds are unchanged.

Before distribution, test the MSI and portable ZIP on a clean Windows machine without
Tesseract on PATH. Check the installed helper signature and licences, language selection,
editing of Slovak diacritics and reopening the saved PDF. The sample recognition test
alone does not exercise the editor or the installer.
