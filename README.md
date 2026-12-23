# SigmaOS Local AI

The local-model engine, recipe catalog and internals reference for SigmaOS. The Arch package `sigmaos-local-ai` installs this tree to `/usr/share/sigmaos-local-ai` and symlinks `/usr/bin/sigmaos-local-ai` to its executable entry script. SigmaOS's thin `sigmaos-models` wrapper exposes it as `sigmaos models <command>`.

The engine resolves recipes, downloads pinned weights, and manages rootless Podman model servers with an internal network, read-only root, dropped capabilities, allowlisted devices and authenticated loopback endpoints. The catalog ships with the engine; it is never fetched at runtime. See [engine contract](docs/engine.md) for the security boundary, lifecycle and state formats.

## Run from a checkout

Python 3.11 or newer is required. On SigmaOS, run:

```bash
./sigmaos-local-ai list
./sigmaos-local-ai use best text
./sigmaos-local-ai validate .
./tests/engine-test.sh
```

Running models also requires Podman, crun and the SigmaOS hardware helpers. Tests use a temporary home and do not start containers. If installed, the real Podman Quadlet generator checks generated units in dry-run mode.

The engine reads the catalog beside `agent_local.py`, following the installed entry script's symlink. Set `SIGMAOS_LOCAL_AI_CATALOG` to another catalog directory for development. State and model data live in `~/.local/state/sigmaos/agent-local` and `~/.local/share/sigmaos/agent-local`.

## Catalog layout

- `catalog.toml` — the catalog schema.
- `best.toml` — ordered recommendations per hardware class: text recipes for the agents, and image models beside them.
- `recipes/<id>.toml` — kind (text or image), runtime, pinned Hugging Face artifacts, measured context variants, memory peaks and sampling defaults.
- `runtimes/<id>.toml` — image pinned by digest, the GPUs it works on (`gpus`), input mappings, health probe, post-start check (`api`) and allowlisted run options.
- `reviews/` — license and behavior reviews for third-party image digests.
- `measurements/` — speed and memory on a machine class, which `best.toml` recommends by.
- `images/<runtime>/Containerfile` — how Omacom builds a runtime's image, for runtimes whose image is built here. Checkout-only, like `tools/`.
- `tools/bench` and `bench/context.txt` — checkout-only benchmark script and long prompt.

## Add a recipe

1. Add a recipe and any runtime/review it requires, or add a measured hardware class to an existing recipe. Every machine whose GPU the runtime lists in `gpus` and that has the memory for a variant is offered the recipe; `best.toml` decides which machines it is recommended to, and needs a measurement for each class it recommends it for.
2. Run `./sigmaos-local-ai validate .`, then `./sigmaos-local-ai use <id>` on the target hardware.
3. Run `./tools/bench <id> --output measurements/<id>-<gpu>-<ram>.toml` and reference the measurement in the recipe.
4. Submit the recipe, review and measurement together. CI validates the catalog online and runs engine tests. Merging catalog changes grants software publication authority within the engine's security boundary.

## Build a runtime image

A runtime whose image is built here has its Containerfile in `images/<image>/`: `llamacpp`, `sdcpp`, `sdcpp-cuda`, `acestep`, `acestep-cuda`, `tensorfold`, `tensorfold-dsv41`, `tensorfold-glm53`, `tensorfold-nemotron-bolt`, `llamacpp-hy4` and `inkling2-exl3`. The base image and upstream commits are pinned in the Containerfile, but packages come from the distribution at build time, so a rebuild gives a new digest even with nothing changed. To update one, for example to a newer llama.cpp:

1. Change the pinned `COMMIT` and its `BUILD` tag, or the base digest, in `images/llamacpp/Containerfile`, in a pull request. CI builds every image a pull request changes, to check it.
2. Merging it publishes the image: `.github/workflows/images.yml` pushes `ghcr.io/aaryansinghchauhan09/sigmaos-local-ai/llamacpp:<version>-<run>` and puts the digest to pin in the run's summary. Run the workflow by hand, naming the image, to rebuild without a change, for the distribution's newer packages.
3. Pin `ghcr.io/aaryansinghchauhan09/sigmaos-local-ai/llamacpp@<digest>` as `image` in `runtimes/llamacpp.toml`.
4. Review the new digest in `reviews/llamacpp-<first 12 hex of the digest>.toml`, rerunning the checks the last review lists (license, read-only root, no network, key, stop on SIGTERM), and point the runtime's `review` at it. Keep the old review: it records what was reviewed then.
5. Set the image up with `./sigmaos-local-ai use <recipe>` and rebench every recipe on that runtime with `./tools/bench`, since a measurement records the image it was measured on.
6. Run `./sigmaos-local-ai validate .` and `./tests/engine-test.sh`, and submit the runtime, review and measurements together.

The `llamacpp`, `sdcpp` and `acestep` builds also fail if the image lacks Mesa's AMD or Intel driver, and the `sdcpp` and `acestep` ones if the server uses AVX-512, which Intel laptops and older AMD machines don't have.

To build one locally instead: `podman build --format docker -t llamacpp images/llamacpp`. The GB10 and N1x images build on arm64 runners and the others on x86, as in the workflow's table; a new folder needs a line there.

## Releases and packaging

Validate and test, then tag the release `vX.Y.Z`; nothing in the repo is bumped. The `sigmaos-pkgs` recipe builds the Arch package from that tag, installing the engine, catalog and docs together. Packaging is maintained in `sigmaos-pkgs`; this repository is its source tree.

`bench/` and `tools/` do not need to ship in the Arch package. Measurement records still ship: recipe validation and the panel use them.

After package updates, `sigmaos-models refresh --quiet` rewrites the panel's list and status caches. It does not download a catalog or change running models.
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-local-ai) - Full Wiki documentation for all SigmaOS components

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — Aether - visual theming app: wallpaper color extraction (median-cut palette) applied as desktop-wide themes (Wails)
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — Neovim aether plugin for SigmaOS
- [SigmaOS-amiga-screensaver](https://github.com/AaryanSinghChauhan09/SigmaOS-amiga-screensaver) — Amiga demo screensaver component — plays packaged FS-UAE demo disks under /usr/share when selected in Appearance > Branding > Screensaver
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — Application runtime environment manager — sandboxed app profiles (env vars, filesystem mounts, network access, resource hints) that generate launch commands
- [SigmaOS-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-arch) — arch(1)-compatible machine hardware name printer
