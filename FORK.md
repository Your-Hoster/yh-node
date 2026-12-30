# yh-node: what differs from Wings

yh-node is a fork of [pelican-dev/wings](https://github.com/pelican-dev/wings) (MIT) for
[Your Hoster](https://yourhoster.at). The Your Hoster backend speaks the same remote API
as the Pelican Panel, so the fork stays small. Keep it that way: every change here has
to be carried through each upstream merge.

| Where | Change |
| --- | --- |
| `config/config.go`, `cmd/root.go` | default config `/etc/yh-node/config.yml`, falls back to `/etc/pelican/config.yml` (the file of a switched-over Wings) |
| `cmd/root.go` | command name, banner, links |
| `remote/http.go`, `router/middleware/middleware.go` | User-Agent `yh-node/v… (Wings fork)` |
| `internal/diagnostics/logs.go`, `router/downloader/downloader.go` | names in texts |
| `cmd/selfupdate.go` | updates from the releases of this repo, binary `yh-node_linux_*` |
| `Makefile`, `.github/workflows/*` | binary names; monthly upstream sync (`sync-upstream.yaml`) |
| `contrib/yh-node.service` | systemd unit (conflicts with `wings.service`) |

The Go module path stays `github.com/pelican/wings`, so upstream merges don't touch every import.

Releases: tag `vX.Y.Z-yh.N` (X.Y.Z = the Wings version it is based on). The release
workflow builds `yh-node_linux_amd64` and `yh-node_linux_arm64` with `checksums.txt`,
which is what `yh-node update` downloads.
