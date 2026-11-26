# docker-curl

Minimal Docker image containing curl.

The image starts from a small base and adds only `curl`, making it useful as a one-shot client in CI jobs or for debugging HTTP endpoints from inside a cluster.

## Usage

```bash
docker build -t docker-curl .
docker run --rm docker-curl -sS https://example.com
```

## License

MIT
