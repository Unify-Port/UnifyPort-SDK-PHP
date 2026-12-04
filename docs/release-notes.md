# Release notes

[English](release-notes.md) | [简体中文](zh-CN/release-notes.md)

## 0.3.0 (2026-12-03)

Published on [Packagist](https://packagist.org/packages/unifyport/sdk#v0.3.0).

This version adds `updateAccountProfile` for online WhatsApp Protocol accounts and `deleteConversation` for WhatsApp. On HTTP 207 inspect both profile field outcomes. An acknowledged deletion is confirmed separately by the device event. Verify an uncertain write before repeating it.

Hosted authorization accepts an optional HTTPS `redirect_url`; calls without a body remain valid. TikTok session imports support cookies, and private history uses the conversation's `history_cursor` in `before.cursor`, followed by `next_cursor`. WhatsApp history continues to use native message anchors. WhatsApp group invite cards and voice playback receipts are included.

Webhook types now cover quoted messages, group-wide mentions, PIX payment cards, TikTok shared posts and sparse contact changes. Treat missing fields as unchanged and empty strings as explicit clears where documented. Existing Facebook receiver types remain available.

## 0.2.0 — prepared, unreleased

Prepared on 2026-11-03; this is not a publication date. This pre-1.0 minor version includes breaking response/type changes from `0.1.0`. Read the [migration guide](migration.md) before upgrading.

### Changes

- Synchronizes 78 HTTP operations, 225 component schemas, 24 standard event names plus `*`, and 40 specialized Webhook receiver declarations. The 57 synthetic examples cover 29 receiver declarations, not all 40.
- Adds account-operation queries, hosted authorization/Passkey, contacts/membership, on-demand history, posts/comments and gated calls. Account pagination, creation/update inputs, asynchronous deletion, wallet/QR metadata and message/Webhook unions are updated.
- Adds the `facebook` provider and four receiver declarations with eight examples; Facebook itself adds no HTTP operations or standard event names. Session-only authorization and E2EE direct-message limits are documented in [Facebook](facebook.md).
- Keeps authentication, credential filtering and the 19-operation retry allowlist. Adds optional validated five-digit `numericCode` error metadata without exposing server bodies. No new automatic write retries or MCP exposure are enabled.


### Version and provenance

The planned Git tag is `v0.2.0`. Composer/Packagist derives the package version from the tag; keep `composer.json` without a hard-coded `version`. For a local archive check, use `COMPOSER_ROOT_VERSION=0.2.0`; this does not create a release.

The approved public contract comes from [Node source ce60499](https://github.com/Unify-Port/UnifyPort-SDK-Nodejs/commit/ce60499d7169c860ed3f64a686e04bff44316f35). Its package metadata was `0.4.0` with baseline kind `approved-source`; that immutable provenance remains unchanged and does not claim npm `0.5.0` has been published. Contract SHA-256: `8190a34dc8ed60476f79e00b37d9dea418082886724ee6d64efa389f440adffc`.

Supported runtime: 64-bit PHP >=8.2; application-provided PSR-18/PSR-17 stack.

### Verification and remaining gates

Run from the source checkout:

```bash
composer validate --strict
composer check
composer parity:check -- ../UnifyPort-SDK-Nodejs
composer public:check
composer audit --locked
git diff --check
```

Review the exact candidate diff and package/archive contents; install the local artifact into a clean consumer and confirm its version and public imports. These are preparation gates, not a statement that the listed commands or release CI have already passed.

No tag, registry publication, GitHub Release, deployment or real-account E2E is performed by this preparation. CI must pass on the final reviewed release commit. Controlled staging/provider E2E and post-publication registry/module resolution remain separate gates. Re-run time-sensitive vulnerability checks before release. Rollback constraints are documented in the [migration guide](migration.md).
