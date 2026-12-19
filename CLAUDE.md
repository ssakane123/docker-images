# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repo builds and publishes arm64 Docker images (no application code, no tests, no README). Each top-level directory containing a `Dockerfile` is one image, published to `ghcr.io/<owner>/<directory-name>`:

- `rocky9/` — base image (Rocky Linux 9, toolchain, ja/en locales, Asia/Tokyo TZ, `tini` as ENTRYPOINT)
- `python/` — `FROM rocky9`; Python (`PYTHON_VERSION`) + `uv` + git/ssh
- `go/` — `FROM rocky9`; Go (`GO_VERSION`) + `golangci-lint`

Comments in the Dockerfiles and workflows are written in Japanese; keep that style when editing them.

## Building locally

The images are arm64-only (Dockerfiles download `linux-arm64` / `tini-arm64` binaries). `python` and `go` take the base via `BASE_IMAGE` (default `rocky9:latest`), so build `rocky9` first:

```bash
docker build -t rocky9:latest rocky9
docker build -t python:local python        # or: go
```

There is no lint/test tooling; CI is the only check.

## CI architecture (`.github/workflows/`)

- `docker-images.yml` — triggers on PRs and pushes to `main` touching `rocky9/**`, `python/**`, `go/**`, or `.github/workflows/*.yml`, plus a weekly `schedule` (Mon 04:00 JST) and `workflow_dispatch`. A `changes` job (dorny/paths-filter) decides what to build; for `schedule`/`workflow_dispatch` it selects all images (so OS package updates via `dnf upgrade` and the `rockylinux:9` base get picked up even without file changes). PRs build only (`push: false`); `main` builds and pushes (`workflow_dispatch` on a non-`main` ref builds only). Don't add build cache for the `dnf` layers without a cache-bust, or scheduled rebuilds will stop picking up updates. Build order is `rocky9` → (`python`, `go`); a change in `rocky9/**` or in the workflows rebuilds all of them, and `python`/`go` still run when `rocky9` is skipped but not when it fails.
- `_build-image.yml` — reusable workflow that builds one image (input `image` = directory name). Runs on `ubuntu-24.04-arm`. With `rocky9-base: true` it passes `BASE_IMAGE=ghcr.io/<owner>/rocky9:latest`, so downstream images are built on the just-pushed base.
- `scan-images.yml` — 毎日 (05:00 JST)・手動実行・`docker-images` が main で成功した後 (`workflow_run`) に、GHCR 公開済みの `rocky9` / `python` / `go` の `:latest` を Trivy (HIGH/CRITICAL、修正版ありのみ) でスキャンする。結果は実行ページの Summary と Security > Code scanning (`category: trivy-<image>`) で見る。可視化のみで `exit-code: 0` (失敗させない)。イメージは public 前提で GHCR にはログインしない (private にするなら認証を足す)。build / publish の workflow には組み込まない。action は `actions.lock` で固定。
- `update-pins.yml` — 毎日 (22:00 JST) と手動実行で、Dockerfile の pin (uv / Go / golangci-lint / Python 系列) を最新版に追従させる PR を作る。更新は [pin-updater](https://github.com/ssakane123/pin-updater) (`PIN_UPDATER_REV` で commit SHA 固定) が行い、pin ごとにジョブ (matrix) とブランチ `auto/<pin>-<id>` を分ける。Python 系列は `.github/scripts/rocky-python-series.py` が Rocky 9 AppStream (aarch64) の repodata から取得する。commit / push / PR 作成は peter-evans/create-pull-request (`actions.lock` で固定) が行う。PR は `GITHUB_TOKEN` で作るため `docker-images.yml` は承認待ちになる (PR 画面の "Approve workflows to run" で検証が走る)。Settings > Actions で "Allow GitHub Actions to create and approve pull requests" が必要。

### Action の固定 (`actions.lock`)

- `.github/workflows/actions.lock` が、すべての workflow の action (間接依存を含む) を commit に固定する。`uses:` はタグ (`@v7.0.1` など) で書き、commit SHA は書かない。
- `uses:` を追加・変更したら、手元で `gh actions-lock` を実行して lockfile を更新し、同じ PR に含める (手で編集しない)。更新が必要なのに忘れると `verify-lockfile.yml` が PR で失敗する。
- Dependabot (`.github/dependabot.yml`、週次、公開から 7 日待つ) の PR では、lockfile も同じ PR で更新される。
- 対象外: Dockerfile でダウンロードするバイナリ (tini / Go / golangci-lint / uv) は、従来どおり `*_SHA256` で検証する。

### Tagging

Every image gets `latest`, `sha-<commit>` and a `YYYYMMDD` (JST) date tag (for rollback after scheduled rebuilds). If `version-arg` is set (`PYTHON_VERSION` / `GO_VERSION`), the workflow greps `^ARG <name>=` from the Dockerfile and adds a `major.minor` tag (e.g. `go:1.27`, `python:3.14`). So the version `ARG` must stay as a plain `ARG NAME=value` line near the top-level of that Dockerfile, or the version step fails.

## Conventions when editing Dockerfiles

- Downloaded binaries/installers (tini, Go, golangci-lint, uv) are pinned by version **and** verified with a `*_SHA256` ARG via `sha256sum -c`. When bumping a version, update the matching SHA256 too (use the arm64 artifact's checksum; for `uv` it is the checksum of the installer script).
- Add a new image by creating `<name>/Dockerfile` and wiring it into both `docker-images.yml` (paths, `changes` filter + output, a job calling `_build-image.yml`) — workflow path filters are explicit per directory.

## Dev container

`.devcontainer/` contains `python` and `python-egress` configurations.
