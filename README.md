# OpenClaw setup

I looked at a few guides for how to deploy OpenClaw to a virtual private server (VPS):
- [https://moabukar.medium.com/running-clawdbot-24-7-on-a-hetzner-vps-terraform-security-hardening-and-the-bits-the-docs-miss-096d3bcf7a37](https://moabukar.medium.com/running-clawdbot-24-7-on-a-hetzner-vps-terraform-security-hardening-and-the-bits-the-docs-miss-096d3bcf7a37)
- [https://www.digitalocean.com/blog/technical-dive-openclaw-hardened-1-click-app](https://www.digitalocean.com/blog/technical-dive-openclaw-hardened-1-click-app)
- [https://tim-kleyersburg.de/articles/painless-clawdbot-setup](https://tim-kleyersburg.de/articles/painless-clawdbot-setup)
- [https://docs.openclaw.ai/install/hetzner](https://docs.openclaw.ai/install/hetzner)

The DigitalOcean one-click would have been the fastest approach. But I want to understand how OpenClaw works, all the way down.

So I (with the help of an LLM) went through Mo Abukar's guide. It was already good for the following reasons:
- I preferred the idea of installing OpenClaw **directly on the server** instead of inside a Docker container. I wasn't sure how much OpenClaw would be able to change its own config when trapped inside Docker.
- His is an '**infrastructure as code**' approach, using Terraform. This makes it easier both for LLMs to help out and for me to burn down the old setup and re-run when things go wrong (which I did at least four times).
- Most importantly he seems to have the requisite security measures: fail2ban, SSH hardening (key-only, no root, max retries), kernel sysctl hardening, unattended security upgrades, two layers of firewalls and Tailscale.


I tweaked it in the following ways:
- Updated name from `clawdbot` to `openclaw`.
- Incorporated Homebrew, Node and OpenClaw CLI installation in Terraform, so that the moment the setup scripts are finished, you can go straight into OpenClaw onboarding.
- Removed no password for `sudo`. Consequently the openclaw user's password is now a variable set in Terraform.
- ICMP inbound rule removed so the server won't respond to pings from the public internet.
- Changed the server type and location, due to Hetzner's availability. (NOTE: You may need to change this again.)
- `nvm`, Homebrew and npm-global sourced via both `.profile` and `.bashrc`, so they work in normal SSH and Tailscale SSH sessions.
- Fixed npm `EACCES` errors with a `~/.npm-global` prefix.

Not incorporated:
- Backups
- Pre-configuring environment variables such as the Slack bot token and LLM API key.

<!--TODO: getting started-->
