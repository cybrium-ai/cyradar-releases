# cyradar-releases

Public binary distribution mirror for [`cybrium-ai/cyradar`](https://github.com/cybrium-ai/cyradar).

The source for `cyradar` lives in a private repo (Cybrium Inc product code).
This repo holds **only signed release binaries** so that `brew install`
and direct downloads work for everyone, source visibility independent.

## Install

```sh
brew install cybrium-ai/cli/cyradar
```

## Verify a download

Every artefact is published with a Cosign `.sig` + `.pem`. Verify with:

```sh
cosign verify-blob \
  --signature cyradar_<version>_<target>.tar.gz.sig \
  --certificate cyradar_<version>_<target>.tar.gz.pem \
  --certificate-identity-regexp 'https://github.com/cybrium-ai/cyradar/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  cyradar_<version>_<target>.tar.gz
```

macOS `.tar.gz` archives also ship code-signed with the
`Developer ID Application: Cybrium Inc (6N4MX22DK2)` certificate.

## Issues

Bug reports + feature requests: [cybrium-ai/cyradar/issues](https://github.com/cybrium-ai/cyradar/issues)
(the source repo). This mirror is binaries-only and doesn't accept issues
directly.

## Cybrium platform

The standalone CLI is free and runs locally. For fleet-wide aggregation,
history, scheduled scans, compliance attestation, and integrations, see
[cybrium.ai](https://cybrium.ai).
