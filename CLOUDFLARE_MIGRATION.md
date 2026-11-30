# Cloudflare Pages migration

Status: engineering preparation only. No Cloudflare deployment or cutover has
been verified. GitHub Pages remains the working production host.

## One-time setup

1. Sign in to the existing Cloudflare account. Recheck Workers & Pages for an
   existing `daily-bible-reading` project before creating one.
2. If absent, create a **Pages Direct Upload** project named
   `daily-bible-reading`, production branch `main`. Do not connect a Git build:
   GitHub Actions already generates the daily page using its existing ESV key.
   Project creation can also use Cloudflare's `cf` CLI:
   `cf pages create --name daily-bible-reading --production-branch main`.
   Inspect `cf schema pages create` and use `--dry-run` before creating it.
3. Create a deployment API token restricted to the selected account with
   **Account / Cloudflare Pages / Edit**. Put it directly in this repository's
   Actions secret `CLOUDFLARE_API_TOKEN`. Never paste the token into chat or commit
   it. Set Actions secret `CLOUDFLARE_ACCOUNT_ID` to the account's ID.
   Token creation is a credential/access change and needs the owner's completion
   or approval. The existing ESV key stays in GitHub; it is not moved or exposed.
4. Set Actions variable `CLOUDFLARE_PAGES_URL` to the exact production URL reported
   by Cloudflare, including `https://` and a trailing slash. Do not guess this URL.
5. Merge the migration PR after CI passes. Set Actions variable
   `CLOUDFLARE_PAGES_ENABLED=true` and run **Update Daily Bible Reading on
   Cloudflare** from the Actions tab. Cloudflare's official Wrangler action uploads
   `_site` directly; no Wrangler configuration is added to this Python project.

## Verification and cutover

- The workflow verifies both the deployment-specific and permanent URL against
  the generated HTML: today's Boise date, all four references, attribution, and
  byte-for-byte content. A failed generation does not deploy a partial page.
- Confirm the next scheduled Cloudflare run succeeds after midnight Boise time.
  During this short trial, both hosts generate their own page, so ESV requests
  temporarily double. The Cloudflare workflow is isolated: trial failure does not
  interrupt the existing GitHub Pages workflow.
- Update the Grok stale-page check to read the verified Cloudflare production URL
  and dispatch `cloudflare_reading.yml`, then verify a stale-page recovery run.
  Updating that external automation is part of cutover, not completed by this PR.
- Set `HOSTING_PROVIDER=cloudflare` only after those checks pass. This skips the
  old GitHub Pages publishing job and keeps Cloudflare's daily publishing active.
- Update the README permanent link and any saved Reader links to the verified URL.
  Retire GitHub Pages hosting after verifying the new reading import. Preserve
  the repository and its scheduled Actions.

## Recovery

Clear `HOSTING_PROVIDER` (or set it to `github`) and manually run **Update Daily
Bible Reading** to resume GitHub Pages publishing. Before retiring GitHub Pages,
this is a workflow switch only. After retiring it, first restore its hosting
configuration. Disable the trial by clearing `CLOUDFLARE_PAGES_ENABLED` too.

## Storage

Generated Scripture is not committed, cached, or uploaded as an Actions artifact
by the Cloudflare workflow. `_site` is removed even on failure. Cloudflare stores
Pages deployments, including prior deployment versions; this migration does not
claim that old content is deleted. Existing ESV usage notes in README still apply.

Official reference:
https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/
