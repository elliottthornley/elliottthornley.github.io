# Publishing Repository For elliott-thornley.com

This repository holds only the generated website. GitHub Pages serves it at
`https://www.elliott-thornley.com`.

Do not edit it by hand. The sources (the writing manifest, paper sources, and build
scripts) live in a separate private site folder, and every publish overwrites this
repository from there. This file is copied in from that folder's
`scripts/README-DEPLOY.md` on each publish, so edit it there.

## Publishing An Update

From the site folder:

```sh
python3 scripts/build_writing.py <changed-slug> ...
python3 scripts/build_deploy_bundle.py
sh scripts/deploy.sh
```

`deploy.sh` runs the launch checks, resets its local clone of this repository to
GitHub's latest commit, mirrors the bundle into it, rewrites `CNAME`, commits, pushes,
and waits until GitHub Pages has built the new commit. The clone lives outside Google
Drive (by default `~/academic-website-deploy`), because Drive syncing damages git
repositories. If the clone is missing, `deploy.sh` makes it.

## The CNAME File

`CNAME` contains a single line: `www.elliott-thornley.com`.

GitHub Pages reads this file to know which custom domain the site answers on. It must
survive every deploy. `deploy.sh` rewrites it after each sync, because the bundle does
not contain a `CNAME` file of its own.

If `CNAME` ever goes missing, the custom domain unbinds and the site reverts to serving
at `elliottthornley.github.io`.

## Canonical Domain

`www.elliott-thornley.com` is canonical. The apex domain `elliott-thornley.com` points
at GitHub Pages' IP addresses, and GitHub redirects it to the `www` form. The sitemap,
the robots file, and the `SITE_URL` constant in `build_deploy_bundle.py` all use the
`www` form.

## DNS And Rollback

The short version of rollback: point the `www` CNAME record back at
`ghs.googlehosted.com` and the apex A record back at `198.185.159.145`, which restores
the old Google Site. The full procedure is in the site folder's `LAUNCH_CHECKLIST.md`.
