# docker-upx

Alpine image containing UPX, for compressing binaries in build pipelines.

## Usage

```bash
docker build -t chneau/upx .
docker run --rm -v "$PWD":/work chneau/upx upx --best /work/your-binary
```

The image is intentionally minimal: Alpine plus the `upx` package.

## License

MIT
