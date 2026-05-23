# Upstream: OpenWA

This repository is a fork of [rmyndharis/OpenWA](https://github.com/rmyndharis/OpenWA), maintained by [Deckasoft](https://github.com/deckasoft) for use with the [waify](https://github.com/deckasoft/waify) npm package.

## What this fork adds

- GitHub Actions workflow to build and publish a multi-platform Docker image to `ghcr.io/deckasoft/openwa` on every push to `main` and version tags

## Keeping in sync with upstream

To pull in upstream changes:

```bash
git remote add upstream https://github.com/rmyndharis/OpenWA.git
git fetch upstream
git merge upstream/main
git push origin main
```

## License

This fork inherits the [MIT License](LICENSE) from the upstream project. All credit for the original OpenWA implementation goes to [@rmyndharis](https://github.com/rmyndharis) and contributors.
