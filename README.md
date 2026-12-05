# interval-samples

A relay for Interval's free sample libraries. Claude's workspace can reach GitHub but not most sample sites
(Zenodo, Hugging Face, the Internet Archive...), so GitHub's own servers fetch the files and publish them here as
release assets, which the workspace can download.

- `fetch.txt`: one line per file, `<release tag> <url> [file name]`. Push a change and `.github/workflows/fetch.yml`
  publishes each new line. Files over 2 GB go up in parts (`cat name.part-* > name`).
- `manifest/<tag>.tsv`: what was published, with size, SHA-256, source and date.
- `CREDITS.md`: sources and licences. Only freely licensed material (CC0, CC BY, and the like) goes here.
gmd https://storage.googleapis.com/magentadata/datasets/groove/groove-v1.0.0-midionly.zip
