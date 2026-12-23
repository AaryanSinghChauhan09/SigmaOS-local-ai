# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `7b35a56`)
- Add SECURITY.md (2026-12-02, `00c729d`)
- Add docs directory (2026-12-02, `bc4381a`)
- Add CHANGELOG.md (2026-12-02, `2bc8cba`)
- Add Wiki documentation link to README (2026-11-24, `ecd6139`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `8aa6b4a`)
- Add Inkling 2 Small across two Sparks, as an experimental recipe (2026-11-22, `4aff9df`)
- Add the inkling2-exl3 image for Inkling 2 Small across two Sparks (2026-11-22, `de5e931`)
- Add Inkling 2 Mini on SGLang, and the ds4-dfm image (2026-11-21, `6f771ac`)

### Fixed

- lowercase ghcr image paths to satisfy OCI reference rules (2026-12-15, `6adacba`)
- implement Default for scaffold state type (clippy new_without_default) (2026-12-15, `85e9fc9`)
- Repair unit hooks under the lock, and name the engine in the pairing docs (2026-11-22, `38700c1`)

### Changed

- Drop the DeepSeek V4.1 Flash pair recipe: its quant mirror left the Hub (2026-12-23, `ec05e94`)
- standardize to GPL-3.0-or-later (2026-11-30, `61fdaaa`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `96f304b`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `1edaee2`)
- Measure the N1x again on the pinned images, and Inkling 2 Mini on it for the first time (2026-11-22, `514bb59`)
- Decode FLUX.2 Klein and Z-Image Turbo in 512-pixel VAE tiles (2026-11-22, `5bcf3a6`)
- Let use raise an Intel GPU's memory cap as it does an AMD one's (2026-11-22, `a274f29`)
- Recommend DeepSeek V4.1 Flash first on two Sparks (2026-11-22, `97af82c`)
- Pin Hy4 flash's runtime to the published llamacpp-hy4 image (2026-11-22, `a2ca8e0`)
- Run the engine by its own path from the units it writes (2026-11-22, `209d99b`)
- Pin Inkling 2 Small's runtime to the published inkling2-exl3 image (2026-11-22, `e68be7c`)
- Re-pin Inkling 2 Small's runtime to the image with the API on a socket (2026-11-22, `555486c`)
- Serve the inkling2-exl3 API behind Caddy on a Unix socket (2026-11-22, `6c785e8`)
- Bind the inkling2-exl3 API to its host, and answer under any Host (2026-11-22, `15d8ac2`)
- Keep experimental recipes out of the listings, and mark Hy4 flash one (2026-11-22, `b762fbe`)
- Check in CI that the ds4-dfm image refuses requests without the key (2026-11-21, `c31c30b`)
