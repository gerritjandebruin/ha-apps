# Project: hassio-addons

## Fava add-on
- Requires beancount 3.x minimum (beancount 3.x requires compilation via build-base/python3-dev)
- Use `uv` for package installation
- Multi-arch support via build.yaml with `ARG BUILD_FROM`
- Bump version when commiting changes to the add-on
- Update CHANGELOG.md with new version and changes
- Update README.md with new version and changes

## Vrijbaan add-on
- Not built here: `config.yaml` points to `image: ghcr.io/gerritjandebruin/{arch}-vrijbaan`, built by the
  workflow `server-image.yml` in the private repository gerritjandebruin/vrijbaan when a tag `vX.Y.Z` is pushed
- Releasing: tag the vrijbaan repo `vX.Y.Z`, wait for the image, then set the same `version` here and add a
  CHANGELOG entry; the add-on version must match an existing image tag
- The image is private; Home Assistant needs a `ghcr.io` registry login (see `vrijbaan/DOCS.md`)