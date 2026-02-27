# setup-mockd

GitHub Action to install and optionally start the [mockd](https://github.com/getmockd/mockd) mock server for integration testing.

## Usage

### Install only

```yaml
- uses: getmockd/setup-mockd@v1
- run: mockd version
```

### Install + start server

```yaml
- uses: getmockd/setup-mockd@v1
  id: mockd
  with:
    start: true
    config: tests/mocks.yaml

- run: npm test
  env:
    API_URL: ${{ steps.mockd.outputs.mockd-url }}
```

### Pin version

```yaml
- uses: getmockd/setup-mockd@v1
  with:
    version: '0.4.4'
    start: true
```

### Custom ports

```yaml
- uses: getmockd/setup-mockd@v1
  with:
    start: true
    port: '8080'
    admin-port: '8090'
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `version` | mockd version to install | `latest` |
| `github-token` | GitHub token for API requests | `${{ github.token }}` |
| `start` | Start server in background | `false` |
| `config` | Path to mockd.yaml config file | |
| `port` | Mock server port | `4280` |
| `admin-port` | Admin API port | `4290` |
| `log-level` | Log level: debug, info, warn, error | `warn` |

## Outputs

| Output | Description |
|--------|-------------|
| `version` | Installed mockd version |
| `mockd-url` | Mock server URL (e.g., `http://localhost:4280`) |
| `admin-url` | Admin API URL (e.g., `http://localhost:4290`) |
| `cache-hit` | Whether the binary was found in cache |

## Features

- **Version resolution** — `latest` resolves to the newest GitHub release automatically
- **Binary caching** — Downloaded binary is cached across workflow runs via `actions/cache`
- **SHA256 verification** — Every download is checksum-verified against the release `.sha256` file
- **Platform detection** — Supports linux/amd64, linux/arm64, darwin/amd64, darwin/arm64
- **Background server** — Optional `start: true` launches mockd in the background with health check polling

## License

Apache 2.0
