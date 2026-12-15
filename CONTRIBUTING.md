# Contributing to CubeBrowser

Thanks for your interest. This fork of CubeBrowser is maintained for Indigo by
one maintainer, so the process is deliberately light — but a few things are
fixed.

## How changes land

Development happens in this repository. Pull requests target `main`; once
CI passes, an accepted pull request is squash-merged, so it lands as one
commit credited to you. A release is a `vX.Y.Z` tag on `main`, and
[CHANGELOG.md](CHANGELOG.md) says what changed.

- Keep a pull request to one change, and rebase it onto `main` only.

## Before you start

- **Bugs** — open a [bug report](https://github.com/spencernorton/cubebrowser/issues/new/choose).
  A report with the page, the adapter and what the screen showed is usually
  fixed faster than a pull request that arrives without one.
- **Features** — open a feature request first. CubeBrowser keeps to what a
  GameCube can do with a standard controller and a wired adapter; an idea
  that needs more than that needs a conversation before code.
- **Security** — never in a public issue. Use
  [private vulnerability reporting](https://github.com/spencernorton/cubebrowser/security/advisories/new);
  see [SECURITY.md](SECURITY.md).

## Working on the code

```bash
sh get-mbedtls.sh                       # pinned, checksum-verified dependencies
sh tools/tests/run.sh                   # what CI runs
sh tools/fuzz/run.sh --regressions      # parser regression corpus
```

- The build itself runs in the pinned libogc2 container; the README's
  "Building from source" section has the exact command.
- Keep a change to one concern. A pull request that fixes a bug and
  reformats a file is two pull requests.
- Tests: a parser fix carries a regression case; a feature carries the
  smallest test that fails without it.
- Commits carry a `Signed-off-by:` line (`git commit -s`, the Developer
  Certificate of Origin). There is no CLA.
- No secrets, hostnames or personal data in the diff — the pull request will
  be sent back.

## Out of scope

So nobody wastes an evening on it, CubeBrowser will not accept:

- JavaScript execution
- vendored copies of mbed TLS or stb_image (the build fetches pinned versions)
- telemetry or analytics of any kind

## Pull request checklist

The template asks for what changed, why, and how it was tested, plus a
confirmation that the diff carries no secrets, machine names or personal
paths. Fill it in — it is what the reviewer reads first.

## Licence

CubeBrowser is MIT-licensed by its original author (see [LICENSE](LICENSE)
and [NOTICE.md](NOTICE.md)). By contributing you agree that your contribution
is licensed under the same terms.
