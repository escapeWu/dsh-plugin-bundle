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

The DSH web profile links `dsh-llm-antigravity-acp` from this checkout
(`link:` install via `plugin_manager install_bundle <absolute dir>`):

    ~/workspace/dsh-plugin-dev/forks/dsh-plugin-bundle/dsh-llm-antigravity-acp

DSH loads `lib/` directly, so after changing `src/` rebuild (`pnpm build`) or
patch `lib/` to match, then reload with `set_plugin include:llm-antigravity-acp
enabled: true`. Rebase on upstream with `git fetch upstream && git rebase upstream/main`.
