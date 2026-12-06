# DS-Bot NAS image

This repository now builds [DS-Bot v0.4.7](https://github.com/Fei-Craft/DS-Bot/releases/tag/v0.4.7) for Linux amd64 from upstream commit `75ad7f7bd45573c1ed2c9b58dcd41f790c9eb104`. The GitHub Actions workflow runs the upstream container test before publishing.

The image uses the existing GHCR package under a distinct tag, `ghcr.io/caismis/nanobot:ds-bot-v0.4.7`. This tag contains DS-Bot, not Nanobot. Previously published Nanobot tags are unchanged.

Paste [compose.yaml](compose.yaml) into the NAS Docker project UI. Replace the placeholder key and use the actual NAS IP and reverse proxy hostname in `DSH_TRUSTED_HOST`. Use the startup token shown in container logs for the first login on each hostname. Do not share it. The Docker profile runs agent commands without per-command approval; keep its workspace separate from other NAS shares, and protect any external access. No secret is stored in this repository.
