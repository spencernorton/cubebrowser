# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub:
**[Report a vulnerability](https://github.com/spencernorton/cubebrowser/security/advisories/new)**.
Do not open a public issue, and do not include addresses of private sites,
cookies or personal data in the report — a description and a minimal page
that reproduces it are enough.

There is no e-mail address for security reports; the advisory form is the
only channel, and it is the one that is monitored. You will get an
acknowledgement within a week. Fixes ship as a tagged release; the advisory
is published once the release is out, and credits you unless you ask
otherwise.

## Supported versions

Only the latest tagged release is supported.

## Scope

In scope: this repository's code and the files it ships — the browser
executable, its parsers and its certificate bundle.
Out of scope: Indigo itself (report to
[its own advisory form](https://github.com/spencernorton/indigo/security/advisories/new)),
the upstream CubeBrowser project, the sites you visit, and the third-party
libraries the build fetches (mbed TLS, stb_image) except where this
repository's use of them is the cause.

## What CubeBrowser trusts

Understanding the trust model helps you judge what is and is not a finding:

- **Pages are untrusted input.** HTML, CSS and images from the network are
  parsed on a console with no memory protection, so a crash or overread from
  a crafted page is a finding; the parsers carry a fuzz suite for that reason.
- **HTTPS is checked against the shipped bundle.** With Verify certificates
  on (the default), mbed TLS checks every certificate against the CA file,
  `sd:/gcbrowser/cacert.pem` unless you choose another: Mozilla's trust store
  as distributed by curl. A certificate accepted outside that file while the
  setting is on is a finding; turning it off is the user's choice.
- **The console is not a sandbox.** Anything the browser can reach, a page can
  try to reach through it; do not point it at a network you do not trust.
- **Local state** — settings, bookmarks and the certificate file — lives on
  the SD card. Nothing is sent anywhere except the requests for the pages you
  open.
