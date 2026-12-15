# Downloadable Document Library

PCMDK369™ 2027 workflows and assignment records are maintained in their original source files and exported into convenient download formats.

## Supported formats

| Format | Best use | Status |
|---|---|---|
| `.md` | Editable, version-controlled source and research notes | Recommended source format |
| `.html` | Browser viewing and interactive workflow pages | Recommended for viewing |
| `.pdf` | Fixed-layout reading, printing and sharing | Generated export |
| `.docx` | Editable Microsoft Word / Google Docs document | Recommended Word format |
| `.doc` | Legacy Word 97–2003 format | Not generated; use `.docx` instead |

## Download folders

Generated exports preserve the source folder structure under `downloads/`. For example:

- `downloads/ecosystems/aureon/2027-workflow.md`
- `downloads/ecosystems/aureon/2027-workflow.html`
- `downloads/ecosystems/aureon/2027-workflow.pdf`
- `downloads/ecosystems/aureon/2027-workflow.docx`

The same export pattern applies to the five ecosystem workflows, assignment records, the January register, the assignment template and repository guide.

## How exports stay current

The GitHub Actions workflow at `.github/workflows/build-downloads.yml` regenerates the downloadable files whenever source documents change on `main`, and can also be run manually. Generated exports are committed back into this repository under `downloads/`.

**Source-of-truth rule:** edit the original files under `ecosystems/`, `assignments/`, or the repository root. Do not edit generated copies under `downloads/`; they will be overwritten on the next export run.

## Direct repository links

- [All downloadable files](./)
- [Five ecosystem workflows](../ecosystems/)
- [January 2027 assignments](../assignments/2027-01/)
- [Assignment template](../ASSIGNMENT_TEMPLATE.md)
