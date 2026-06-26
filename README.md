# Casper Odra Testnet Deploy Skill

A skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and other AI coding assistants to deploy Odra smart contracts to Casper Testnet using the `casper-client` CLI.

## Installation

```bash
npx skills add t9fiction/casper-odra-testnet-deploy-skill --skill odra-casper-testnet-deploy
```

## What It Covers

- Building Odra contracts with `cargo odra build`
- Deploying via `casper-client put-transaction session --install-upgrade` with all required Odra args (`odra_cfg_package_hash_key_name`, `odra_cfg_allow_key_override`, `odra_cfg_is_upgradable`, `odra_cfg_is_upgrade`)
- Calling entry points via `put-transaction package`
- Contract hash retrieval and state queries
- Troubleshooting error codes: 64658 (MissingArg), out-of-gas, 64641 (CannotOverrideKeys)

## Usage

Once installed, the skill automatically triggers when you ask your AI assistant to deploy an Odra contract to Casper Testnet, call entry points on a deployed contract, or debug Casper deploy failures.
