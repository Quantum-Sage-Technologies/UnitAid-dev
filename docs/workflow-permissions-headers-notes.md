# Workflow permissions and response headers, 13 Dec 2026

Branch `chore/workflow-permissions-headers`, from `main` `af34690`. One
commit, three files. Small hardening from the review of 13 Dec 2026; nothing
here fixes a hole that could be used today.

Status: merged as #169 on 13 Dec 2026. Checked on the live site afterwards:
both headers are sent, and the English, French and Portuguese pages, the
widget, the scripts and the API answer as before. Not opened in a browser.

## What changes

- **`validate.yml`: `permissions: contents: read`.** It had no `permissions`
  block, so its token had whatever the repository's default gives. The default
  is read-only today (checked through the API on 13 Dec 2026), so nothing
  changes now; the block keeps it read-only if the default is ever changed.
- **`vercel-deploy.yml`: `permissions: {}`**, for the same reason. The job
  calls one URL and needs no token.
- **`vercel-deploy.yml`: the deploy hook's address goes through `env`.** It
  was written into the script with `${{ }}`. GitHub masks secrets in logs
  either way; `env` is the form every other workflow here uses, and it keeps
  the value out of the script text.
- **`vercel.json`: two headers on every response,**
  `X-Content-Type-Options: nosniff` and
  `Referrer-Policy: strict-origin-when-cross-origin`. The site sent HSTS
  (Vercel's own) and no other security header.

## Decisions

- **No Content-Security-Policy and no `frame-ancestors` here.** Rejected for
  this change: the dashboard is meant to be framed on RBM's site, and RBM's
  production host is not recorded in this repository. A `frame-ancestors` list
  that misses it blanks the embedded dashboard. Add it once the host is known;
  `widget.html` has to stay frameable by anyone.
- **`nosniff` is safe for the files the pages load.** Checked on the live
  site: `data/products.js` and `assets/site-nav.js` are served as
  `application/javascript`, `feed.xml` as `application/xml`. A script served
  with a wrong type would be refused by the browser under `nosniff`, which is
  why this was checked first.
- **Actions stay pinned to tags (`@v4`), not commit SHAs.** All three are
  GitHub's own, and the repository allows only GitHub-owned actions. Pinning
  to SHAs needs something to move the pins (Dependabot), which is off.

## Checked

- Both workflow files and `vercel.json` parse.
- Not rendered: the headers appear only on a Vercel build. After the merge,
  `curl -sI https://launch-development-test.vercel.app/` should show both, and
  the page should load with no console errors.

## Left alone

- The unsubscribe pages already send their own strict policy
  (`api/_mail.js`).
- Comments in `scripts/build-public-site.sh` still call the repository
  private.
