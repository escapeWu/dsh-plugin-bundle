# Fork notes

- Upstream: https://github.com/lili-luo/dsh-plugin-bundle (`upstream` remote)
- Fork: https://github.com/escapeWu/dsh-plugin-bundle (`origin` remote)
- Upstream base commit: `e809291bd4fe28500a02361a8f484a17bec04b00`
- Local checkout: `~/workspace/dsh-plugin-dev/forks/dsh-plugin-bundle`

## Fork changes

- `3c1449f` fix(antigravity-acp): pass `maxImageBytes` / `imageTargetBytes` to
  `attachments.readImageRequest` (DSH 0.2.3-alpha.3 `ImageRequestTarget`).
  Without it, every prompt carrying an image fails with
  `Image request maxImageBytes must be a positive integer.`

## Mounting

The `dsh-llm-antigravity-acp` package is installed into the DSH web profile
from this fork at a pinned commit:

    github:escapeWu/dsh-plugin-bundle#<commit>&path:/dsh-llm-antigravity-acp

To ship a new change: commit + push here, then `install_bundle` with the new
commit hash. Rebase on upstream with `git fetch upstream && git rebase upstream/main`.
