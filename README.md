# ReVISit Library Assets

This repository stores versioned heavyweight assets for bundled ReVISit libraries and example studies, so they are not copied into every deployment of the main `revisit-studies/study` repository.

Study configs and stimuli should reference these files through tag-pinned raw GitHub URLs, such as `https://raw.githubusercontent.com/revisit-studies/library-assets/v2/...`, so existing studies remain reproducible. Never move or rewrite a file under an existing tag; add files and cut a new tag instead.

## Tags

- `v1`: the initial CALVI and VLAT image stimuli (`calvi/`, `vlat/`).
- `v2`: adds the `incentives-corr` example study's chart stimuli (`studies/incentives-corr/img/`).
