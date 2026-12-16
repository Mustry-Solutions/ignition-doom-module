# Releasing

Releases are driven by an annotated git tag `vX.Y.Z` on `main`.

## Cutting a release

1. **Changelog.** Rename `## [Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD` in
   `CHANGELOG.md` and add a fresh empty `## [Unreleased]` above it. Commit
   and push to `main`; CI must be green.
2. **Tag and push:**
   ```bash
   git switch main && git pull
   git tag -a v0.1.0 -m "v0.1.0"
   git push origin v0.1.0
   ```
3. The **Release** workflow (`.github/workflows/release.yml`):
   - derives the module version from the tag (`v0.1.0` becomes `0.1.0`).
     Plain `x.y.z` only: Ignition's `module.xml` version parser is numeric,
     so prerelease suffixes are rejected. Bump the patch number instead.
   - builds and **signs** the `.modl` (it carries `license.html`, the
     install-time EULA) and checks the signature landed,
   - packages the demo project (`ops/package-demo.sh`) as a Designer import,
   - creates a draft GitHub Release named `v0.1.0`, attaches the signed
     `.modl` and `Mustry-Doom-Demo-Project.zip`, then flips it public with
     the changelog section as notes.

The tag should point at a commit already on `main`, so the e2e gateway run
has already passed for it; the release build signs rather than re-testing.

## Dry run

A manual Release run uploads the unsigned module without publishing.

## Signing secrets

Only a pushed release tag uses DigiCert KeyLocker. The release builds unsigned,
then signs each tested `.modl` once and verifies its contents. Ignition requires
a signature for each file inside the module. Manuals and other downloads stay
outside this step. CI and manual dry runs use no DigiCert signatures.

The signing action needs the organisation secrets `SM_HOST`, `SM_API_KEY`,
`SM_CLIENT_CERT_FILE_B64`, `SM_CLIENT_CERT_PASSWORD` and `SM_KEYPAIR_ALIAS`.
A run that already reached signing refuses another attempt for the same target.
