# Grafana for legacy Windows (Server 2012 R2)

This fork keeps Grafana usable on customer environments that cannot upgrade
their Windows hosts. Upstream Grafana 12.4.0 requires Go 1.25; Go 1.21+ no
longer supports Windows 7 / Server 2008 R2 / Server 2012 / Server 2012 R2.

Changes in this fork:

- `pkg/build/cmd.go`: honor `GRAFANA_ALLOW_NO_CGO=1` so the Windows build can
  use CGO-disabled Go. Grafana then uses the pure-Go `modernc.org/sqlite`
  driver. No other source changes.
- `.github/workflows/win2012-build.yml`: builds `grafana-server.exe` with
  [go-legacy-win7](https://github.com/thongtech/go-legacy-win7), then packages
  it with the official Grafana 12.4.0 Windows assets and uploads the zip as a
  workflow artifact.

The workflow branch is `art/win2012`. Local builds:

```bash
export GOROOT=/path/to/go-legacy-win7
export PATH="$GOROOT/bin:$PATH"
export GRAFANA_ALLOW_NO_CGO=1 GOTOOLCHAIN=local
go run build.go -goos windows -goarch amd64 -cgo-enabled=false build-server
```

Result: `bin/windows-amd64/grafana-server.exe`.
