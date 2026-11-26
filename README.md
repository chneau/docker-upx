# docker-upx

Alpine image containing UPX, for compressing binaries in build pipelines.

The image is intentionally minimal: Alpine plus the `upx` package, so it can be used as a build stage or a one-shot container without pulling a full toolchain.

## Usage

```bash
docker build -t chneau/upx .
docker run --rm -v "$PWD":/work chneau/upx upx --best /work/your-binary
```

## License

MIT
