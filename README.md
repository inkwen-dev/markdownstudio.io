# MarkdownStudio — Markdown and CSV Sample Files

MarkdownStudio is an online Markdown reference with two small browser tools: a Markdown viewer and a CSV-to-Markdown-table converter. Open the [live site](https://markdownstudio.io/) to browse syntax guides or try the tools.

This repository is a companion sample library. Download the original `.md` and `.csv` examples, open them in the matching tool, and see how source text becomes a preview or a Markdown table. This repository does **not** contain the website's production code or duplicate its full reference articles.

## Try an example

1. Browse the [sample index](examples/README.md) and choose a file for the task you want to try.
2. For a Markdown file, open the [Markdown Viewer](https://markdownstudio.io/md-viewer), choose **Open .md file**, and select the sample. Edit the source to see the preview change. The viewer does not save edits back to the original file.
3. For a CSV file, open the [CSV-to-Markdown converter](https://markdownstudio.io/csv-to-markdown-table), choose **Open CSV**, select the sample, then select **Convert to Markdown**. Copy the output when it looks right.
4. If a CSV example uses semicolons, choose that delimiter if automatic detection does not select it. For a file without a header, turn off **First row is the header**. A tab-separated example is provided as text to paste; the file picker accepts CSV files.

## What's included

- CommonMark-style notes and README examples.
- GitHub Flavored Markdown examples, clearly marked where they are platform-specific.
- Small fictional CSV files for quoted fields, separators, missing cells, and header handling.
- An example index, source notes, maintenance instructions, and contribution guidance.

The website's existing syntax and platform guides remain on [markdownstudio.io](https://markdownstudio.io/). The **CSV to Chart** link on that site leads to CSVGraph, a separate product; it is not a tool in this repository.

## Privacy

The browser tools process the selected text or file in your browser and do not upload its contents, as described in the [Privacy Policy](https://markdownstudio.io/privacy). The website can still make analytics and third-party requests; see that policy for details. All sample content here is fictional. Do not commit private documents or real personal data.

## License

Original explanations and sample files are licensed under [CC BY 4.0](LICENSE.md). The license does not cover the Markdown specification, GitHub documentation, product source code, site branding, or other third-party material.

## Feedback

If an example behaves differently from its note, [open an issue](https://github.com/inkwen-dev/markdownstudio.io/issues/new) with the sample filename, tool, and steps. Do not attach private documents.
