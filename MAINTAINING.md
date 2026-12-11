# Maintaining the sample library

This repository contains original sample files for the MarkdownStudio website's two browser tools. The full syntax guides and product page copy remain on the website; this repository links to them instead of maintaining a second copy.

## When the tools change

If Markdown Viewer or the CSV converter changes:

1. Read the current live page and the corresponding product snapshot before editing examples.
2. Open every affected `.md` or `.csv` sample in the actual tool and check its output.
3. Keep CommonMark-style examples separate from GitHub-specific extensions. Do not describe a GitHub-only feature as portable Markdown.
4. Keep CSV examples within the current row, column, file-size, and delimiter behavior.
5. Update this repository only with original samples and explanations. Do not copy product code, third-party docs, or site page bodies here.

The website's tool and page implementation remains in the separate `markdownstudio` product repository and the hosted site. This repository has no build step and does not contain the production tool code.

## License and references

Original explanations and sample files are licensed under CC BY 4.0. External Markdown specifications and platform documentation are linked, not republished. Review the upstream license before adapting any third-party text or examples.
