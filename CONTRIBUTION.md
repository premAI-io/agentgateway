# Contributing

This repository is maintained by the Prem team for the agent marketplace.

- Branch from `main`; open a PR — the org ruleset requires review before merge.
- Keep changes minimal and marked: patches we may want to upstream should be
  self-contained commits with clear messages.
- `upstream-main` tracks agentgateway/agentgateway; sync it before cherry-picking.
- CI publishes the data-plane image from `main`; a merge here is one `proxy.image.tag`
  bump away from production.
