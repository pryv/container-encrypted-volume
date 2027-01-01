# Changelog

## 0.1.4

- Rebuild of the distribution image on Alpine 3.24.4 with packages upgraded at
  build, so it no longer carries busybox 1.37.0-r32 (CVE-2026-38754 and
  CVE-2026-124747, also reported against its `busybox-binsh` and `ssl_client`
  subpackages). The `/cev` payload is unchanged.

## 0.1.3

- The distribution image is built on Alpine 3.24 (3.20 is out of support) and
  upgrades its packages at build time, so it no longer carries musl 1.2.5-r3
  (CVE-2026-107891). The `/cev` payload is unchanged.
- The open-pryv.io smoke example turns mail off with the boolean
  `services.email.enabled` (open-pryv.io 2.0.0-rc.91 refuses the former object
  form at boot).
- GitHub Actions pinned to commits and updated.

## 0.1.2

- Publish the distribution image for `linux/amd64` and `linux/arm64` (one
  multi-arch tag), so arm64 application images can `COPY --from` the payload.
- CI runs the backend conformance suite natively on both architectures. The
  gocryptfs suite no longer passes silently when it fails: it is skipped only
  when the runner has no `/dev/fuse`, with a warning.

## 0.1.1

- Publish the distribution image to Docker Hub (`pryvio/container-encrypted-volume`)
  instead of ghcr, to match the project registry convention and let consuming
  images pull the payload with the Docker Hub auth their CI already has.

## 0.1.0

Initial release — modular encryption-at-rest for containerised applications,
layered onto an application image at build time.

- **Backend seam** (`CEV_BACKEND`): `manifest.json` + 8-verb `backend.sh`
  contract. Ships **LUKS** (reference, block-level dm-crypt) and **gocryptfs**
  (FUSE-stacked) backends. A backend-conformance harness asserts idempotency,
  ciphertext-at-rest after close, data persistence across a close/open cycle, and
  honest capability reporting.
- **Key-provider seam** (`CEV_KEY_PROVIDER`): `manifest.json` + `provider.sh
  resolve` contract delivering 32 key bytes. Ships `env`, `file`, `exec` (wrap
  any cloud secret CLI), `clevis` (TPM2 / Tang / PKCS#11 / Shamir), and `aws-kms`
  (envelope — unwrap a KMS-wrapped data key via the container identity).
- Optional HKDF-SHA256 key derivation (`CEV_KEY_PURPOSE`) so one operator key can
  feed multiple independent uses.
- `entrypoint-wrapper.sh` brings the volume up, relocates the app's data roots
  into it, and exec's the original application entrypoint. Transparent
  pass-through when `CEV_ENABLED` is not `true`.
- Operations CLI: `up`, `down`, `status`, `rotate` (no bulk re-encrypt on LUKS),
  `header-backup`, `grow`.
- Templates (`backends/_template/`, `key-providers/_template/`) + authoring and
  operating guides so other backends/providers plug in without core changes.
- Distribution image published to `pryvio/container-encrypted-volume`;
  CI runs static checks + LUKS and gocryptfs conformance.
- Verified end-to-end on a real open-pryv.io overlay: a registered user's event
  is stored on the encrypted volume, persists across restart, and is ciphertext
  at rest.
