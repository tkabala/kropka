# kropka

[![ci](https://github.com/tkabala/kropka/actions/workflows/ci.yml/badge.svg)](https://github.com/tkabala/kropka/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/tkabala/kropka/graph/badge.svg)](https://codecov.io/gh/tkabala/kropka)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/tkabala/kropka/badge)](https://scorecard.dev/viewer/?uri=github.com/tkabala/kropka)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16535/badge)](https://www.bestpractices.dev/projects/16535)
[![Release](https://img.shields.io/github/v/release/tkabala/kropka)](https://github.com/tkabala/kropka/releases/latest)
[![Go Reference](https://pkg.go.dev/badge/github.com/tkabala/kropka.svg)](https://pkg.go.dev/github.com/tkabala/kropka)
[![License: MIT](https://img.shields.io/github/license/tkabala/kropka)](LICENSE)

**Serve `.` to your phone in one command.**

*kropka* is Polish for "dot", and that is what it serves: the current directory, as a
fast, mobile-first gallery. Generate images, videos or reports on a server, run
`kropka`, and browse them from your laptop or phone without copying anything.

<img width="828" height="690" alt="kropka --lan in a terminal, and a phone that scans its QR code and browses the folder" src="https://github.com/user-attachments/assets/1eef2545-0537-4480-88b6-00d55d5712ac" />

```console
$ kropka

  ● kropka v0.1.0
  serving /home/me/renders

  → http://localhost:8080/?t=Xk3…

  Remote server? Forward the port from your machine:
    ssh -L 8080:localhost:8080 <server>
```

## Features

- **One binary, zero config.** The UI is embedded; no runtime, no config files.
- **Mobile first.** Photo grid, full-screen viewer, swipe between items, swipe down to close,
  pinch or double-tap to zoom. On a computer, the keyboard does the same: press `?` for
  the list.
- **Slideshow.** The play button in the viewer (or Space) steps through the folder's photos
  every 5 seconds and loops, playing videos to the end, so a TV can show a folder that is
  still filling up. The screen stays on while it plays on `localhost` or over HTTPS.
- **Fast grids.** Large photos get small thumbnails, generated on first view and cached on
  disk, so a folder of 20 MB renders loads like a folder of 40 KB ones. With `ffmpeg`
  installed, videos get one too, a frame from one second in.
- **Live.** New and changed files show up on their own while you watch, so you can leave
  the page open while a job writes its output.
- **Video that seeks.** Files are streamed with HTTP Range support.
- **Safe by default.** Localhost only, random access token, read only, no path traversal
  (enforced by Go's `os.Root`), untrusted files served in a CSP sandbox.
- **Readable text.** Markdown is rendered (tables, task lists, images, links between
  files), code is syntax highlighted, logs open inline; PDFs open in the browser's viewer;
  everything else downloads.
- **Whole folders.** Download the folder you're in as a `.zip`, streamed as it is built
  (up to 4 GB or 50,000 files).

## Install

**Homebrew** (macOS and Linux)

```sh
brew install tkabala/tap/kropka
```

**Scoop** (Windows)

```powershell
scoop bucket add tkabala https://github.com/tkabala/scoop-bucket
scoop install kropka
```

**Binary** — grab one for Linux, macOS or Windows from
[Releases](../../releases), unpack, put `kropka` on your `PATH`.

**Go**

```sh
go install github.com/tkabala/kropka/cmd/kropka@latest
```

**Docker** (for a permanent setup)

```sh
docker run -d --name kropka -p 8080:8080 \
  -v /path/to/folder:/data:ro \
  -e KROPKA_TOKEN=choose-a-long-secret \
  ghcr.io/tkabala/kropka
```

Without `KROPKA_TOKEN`, a random token is generated on each start; find the link with
`docker logs kropka`.

## Usage

```
kropka [flags] [dir]

  -p, --port   port to listen on, next free one if busy   (8080, env KROPKA_PORT)
  --lan        listen on all interfaces and print a QR code for your phone
  --bind       address to bind                             (env KROPKA_BIND)
  --token      fixed access token instead of a random one  (env KROPKA_TOKEN)
  --no-auth    disable the token (not recommended with --lan)
  --hidden     show dotfiles
  --qr         print a QR code even without --lan
  --quiet      do not log requests
  --cache-dir  where to keep thumbnails                     (user cache dir, env KROPKA_CACHE_DIR)
  --no-thumbs  show original images in the grid
  --ffmpeg     ffmpeg for video thumbnails, or "off"       (ffmpeg on PATH, env KROPKA_FFMPEG)
  --tls-cert   serve HTTPS with this PEM certificate       (env KROPKA_TLS_CERT)
  --tls-key    the PEM private key for --tls-cert          (env KROPKA_TLS_KEY)
  --version    print version
```

### Reaching it from your phone

| Where the files are | What to run |
|---|---|
| Your laptop, phone on the same Wi‑Fi | `kropka --lan`, scan the QR code |
| A remote server, viewing on your laptop | `kropka` on the server, `ssh -L 8080:localhost:8080 server` locally |
| A remote server, viewing on your phone | `kropka --lan` on a server you can reach (VPN, [Tailscale](https://tailscale.com)), scan the QR code |
| Shared or public Wi‑Fi | `kropka --lan` with `--tls-cert` and `--tls-key`, see below |

### HTTPS

With `--tls-cert` and `--tls-key` kropka serves HTTPS, so others on the network can't read
the files or the token. The phone has to trust the certificate; a self-signed one gets a
full-page warning. [mkcert](https://github.com/FiloSottile/mkcert) makes one that works:

```sh
mkcert -install                                   # create a local CA
mkcert localhost 192.168.1.5                      # your machine's LAN address(es)
kropka --lan --tls-cert localhost+1.pem --tls-key localhost+1-key.pem
```

Then install the CA on the phone once: `mkcert -CAROOT` shows where `rootCA.pem` is. On
iOS, open it, install the profile, then turn it on under Settings → General → About →
Certificate Trust Settings. On Android, install it under Settings → Security → Encryption &
credentials → Install a certificate → CA certificate. The QR code uses an address the
certificate covers, and the banner warns when it covers none of your LAN addresses.

## Security model

kropka is meant for short-lived, personal sharing.

- It binds to `127.0.0.1` unless you pass `--lan` or `--bind`.
- Every request needs the token. It is exchanged for an `HttpOnly`, `SameSite=Lax`
  cookie on first visit and removed from the URL; `Referrer-Policy: no-referrer` keeps it
  from leaking to other sites. Lax rather than Strict, so links opened from a QR scanner
  or another app work; kropka has no state-changing requests for Strict to protect.
- All file access goes through [`os.Root`](https://pkg.go.dev/os#Root): `..` and symlinks
  pointing outside the served directory cannot be followed.
- Files are served with `Content-Security-Policy: sandbox`, so an HTML or SVG file in the
  folder cannot run scripts as kropka. Markdown is rendered without its raw HTML and
  without `javascript:` links.
- There is no upload, rename or delete. The only thing kropka writes is its thumbnail cache,
  outside the served folder.
- Traffic is plain HTTP unless you pass `--tls-cert` and `--tls-key` ([HTTPS](#https)).
  The token cookie gets `Secure` over HTTPS. Over untrusted networks, use HTTPS, an SSH
  tunnel or a VPN.

### Verifying a release

From v0.1.3, releases are signed keylessly with [Sigstore](https://www.sigstore.dev/)
and come with SLSA build provenance and an SPDX SBOM per archive. Either check proves a
file was built by this repo's release workflow from the tagged commit and not changed
since; it says nothing about whether the code itself is safe.

With the [GitHub CLI](https://cli.github.com/):

```sh
gh attestation verify kropka_0.1.3_linux_amd64.tar.gz --repo tkabala/kropka
gh attestation verify oci://ghcr.io/tkabala/kropka:0.1.3 --repo tkabala/kropka
```

Releases after v0.2.1 also attach the archives' provenance bundle as
`kropka_<version>.intoto.jsonl`, for checking offline with
`gh attestation verify <archive> --repo tkabala/kropka --bundle kropka_<version>.intoto.jsonl`.

With [cosign](https://docs.sigstore.dev/cosign/system_config/installation/), check the
signed `checksums.txt`, then the archives against it:

```sh
cosign verify-blob checksums.txt \
  --bundle checksums.txt.sigstore.json \
  --certificate-identity https://github.com/tkabala/kropka/.github/workflows/release.yml@refs/tags/v0.1.3 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
sha256sum --check --ignore-missing checksums.txt
```

The image is signed too:

```sh
cosign verify ghcr.io/tkabala/kropka:0.1.3 \
  --certificate-identity https://github.com/tkabala/kropka/.github/workflows/release.yml@refs/tags/v0.1.3 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Development

```sh
make run        # build and serve the current directory
make test       # go test -race ./...
make cover      # tests with coverage, prints the total (coverage.out)
make fuzz       # fuzz the path, EXIF and Markdown/HTML code, FUZZTIME=1m each
make lint       # golangci-lint, and Biome for the UI
make e2e        # Playwright tests of the UI in Chromium (needs Node)
make docker     # local image
make snapshot   # all release artifacts via GoReleaser, without publishing
```

Releases are cut by pushing an annotated `v*` tag (`git tag -a`); GitHub Actions runs
GoReleaser, which publishes binaries, a multi-arch image to GHCR, the Homebrew cask in
[tkabala/homebrew-tap](https://github.com/tkabala/homebrew-tap) and the Scoop manifest in
[tkabala/scoop-bucket](https://github.com/tkabala/scoop-bucket). There is no
`CHANGELOG.md`: each release's notes open with a summary of the major changes and any
vulnerabilities fixed, taken from the tag's message (a title, a blank line, then the
summary; the release fails without one). Below it GoReleaser lists the Conventional Commits
since the previous tag (leaving out `docs`, `test`, `chore` and `ci` commits, scoped or
not, unless marked breaking with `!`). The notes live on the
[Releases page](https://github.com/tkabala/kropka/releases). See
[ARCHITECTURE.md](ARCHITECTURE.md) for how the pieces fit together.

## Roadmap

Nothing is queued right now; ideas and discussion live in the issues.

All open ideas: [issues labelled `roadmap`](../../issues?q=is%3Aopen+label%3Aroadmap).
Issues marked [`good first issue`](../../issues?q=is%3Aopen+label%3A%22good+first+issue%22)
are small and self-contained.

## License

MIT
