# Secrets, invite words and going live

Status: Draft
Author: Pedro (with Claude as editor)
Date: 17 November 2026

How to set the Worker's three secrets, make a deploy, change the invite words and remove every guest. Nothing here has been run yet.

## The three secrets

The Worker refuses to deploy without all three (`secrets.required` in `apps/worker/wrangler.jsonc`).

| Secret | What it is | How to make it |
| --- | --- | --- |
| `INVITE_WORDS` | The words in the invite link, such as four ordinary words. At least 3, or no link works | Choose them. Case and separators do not matter: "Otter Lantern" and `otter-lantern` match |
| `GUEST_KEY` | Signs the guest cookie. At least 32 bytes, written as base64 | `openssl rand -base64 32` |
| `JOIN_EMAIL` | The address the join buttons write to: the one made for Fifty in iCloud | Create it in iCloud first |

The join address appears only on guest pages. It is never in the repository, in a public page, in the Book or in a test (tests use `join@example.test`).

Their one home is the GitHub `production` environment. Every deploy sends all three to the Worker, so a value changed only in Cloudflare is overwritten by the next deploy.

## The GitHub production environment

In the repository, go to Settings → Environments, create `production`, and limit its deployment branches to `main`, so that no other branch can read the secrets. Add five environment secrets:

| Secret | Value |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | A token that can edit Workers in the account and Workers Routes in the pataruco.dev zone, and nothing else |
| `CLOUDFLARE_ACCOUNT_ID` | The account that holds pataruco.dev |
| `INVITE_WORDS` | As above |
| `GUEST_KEY` | As above |
| `JOIN_EMAIL` | As above |

Keep a copy of the words in a password manager: GitHub does not show a secret again.

## Deploying

Run the **Deploy** workflow from `main` with a release tag: Actions → Deploy → Run workflow, or:

```sh
gh workflow run deploy.yaml --ref main -f tag=v0.2.1
```

It verifies the tag, sends the code and the secrets, waits for the site to answer, and runs the smoke test. If the smoke test fails, it rolls back. The very first deploy has no earlier version to go back to, so if its smoke test fails the site stays up. To take it down, delete the `fifty` Worker in the Cloudflare dashboard.

## Changing the words

If the link leaks, replace `INVITE_WORDS` in the GitHub `production` environment, then run the Deploy workflow again with the tag that is already live.

The old link then shows "This invite link no longer works". Devices that had already opened the old link stay guests, because the guest cookie is signed with `GUEST_KEY`, not with the words. Send the new link to whoever still needs it.

## Removing every guest

Make a new key with `openssl rand -base64 32`, replace `GUEST_KEY` in the GitHub `production` environment, then run the Deploy workflow again with the tag that is already live.

Every guest cookie stops working at once, and every device sees the public site until it opens the invite link again. All guest marks also end on their own at midnight London time on 1 July 2028.

## Email Address Obfuscation

Cloudflare's Email Address Obfuscation rewrites `mailto:` links, which would break every join button. Two things guard against it:

- Every page wraps its content in `<!--email_off-->` and `<!--/email_off-->`.
- The smoke test compares the live public pages byte for byte with the renderer, and fails on any `/cdn-cgi/` address.

If the smoke test reports `/cdn-cgi/`, turn the feature off for the zone: Scrape Shield → Email Address Obfuscation.

## Go-live checklist

1. The join address exists in iCloud.
2. Four words are chosen.
3. `GUEST_KEY` is generated.
4. The itinerary corrections are settled (see the design brief, "Corrections to carry back into the itinerary").
5. The GitHub `production` environment exists, limited to `main`, with its five secrets.
6. Pedro runs the Deploy workflow, then opens the invite link on his phone and the site in a private window.
