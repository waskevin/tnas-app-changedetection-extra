# changedetection.io for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/dgtlmoon/changedetection.io
- Image: `ghcr.io/dgtlmoon/changedetection.io@sha256:e7e886dfa8917962206aa5a80deeb47b5a29b6736a3c862e499a5252d1ebbafc`
- Container port: 5000
- Upstream license: Apache-2.0 (see `LICENSE-NOTICE.md`); this bundle redistributes only the referenced upstream image.
- Persistent data: map the TOS application data directory to `/datastore` and retain ownership/permissions required by the non-root container user.
- Real NAS evidence: `publish/extra100-changedetection-runtime-x86-20261206.json`
- Submission status: offline_only_not_submitted
