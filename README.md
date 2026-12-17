# llama-prism-image

Builds llama-server from PrismML's llama.cpp fork (CUDA 12) and publishes it as `ghcr.io/spyrospsarras/llama-prism`. Its history comes from [SpyrosPsarras/epaflix](https://github.com/SpyrosPsarras/epaflix), the homelab GitOps repo, which deploys it by pinned digest or version. Nothing here deploys anything.

The workflow in `.github/workflows/` tests every change and publishes only from `main`. Renovate keeps the dependencies current (`renovate.json`).
