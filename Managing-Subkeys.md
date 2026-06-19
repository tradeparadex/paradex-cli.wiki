This tutorial covers managing **subkeys** with the Paradex CLI — trade-only keys that can place and cancel orders on behalf of a main account, without the ability to move funds or change account security.

## What subkeys are

A subkey is a delegated trading key registered under a main account. It can:

- **Place and cancel orders** via the Paradex API.

It **cannot**:

- Deposit, withdraw, or transfer funds.
- Add/remove guardians, change the owner, or perform any account-management action.

This makes subkeys well suited to **vault / VTF operators** and automated trading: you keep the main account's owner key (and any guardian) cold, and hand a narrowly-scoped subkey to the trading system. If a subkey is compromised, the attacker can trade but cannot withdraw, and you can revoke it instantly.

`PARADEX_ACCOUNT_ADDRESS` / `PARADEX_ACCOUNT_KEY` must be set to the **main account** for these commands.

## Authorizing subkey operations

Subkey operations are authorized by the main account, with two paths depending on the account's owner type:

- **StarkNet main account** — pass `--sign` to attach a stark-curve authorization signature with the main key (`PARADEX_ACCOUNT_KEY`).
- **EVM (EIP-191) main account** — pass `--l1-key <eth private key>` (or set `PARADEX_L1_PRIVATE_KEY`) to authorize via a SIWE `personal_sign`.

The SIWE domain and EIP-155 chain id default per environment; override them with `--siwe-domain` / `--chain-id` if needed.

## Lifecycle commands

All examples use `--env testnet`; substitute your environment (`local`, `nightly`, `staging`, `testnet`, `prod`).

### Register a subkey

```sh
export PARADEX_ACCOUNT_ADDRESS=0xMAIN_ACCOUNT_ADDRESS
export PARADEX_ACCOUNT_KEY=<main account private key>

# StarkNet main account:
paradex-cli register-subkey SUBKEY_L2_PUBKEY --name "trading-bot" --sign --env testnet

# EVM (EIP-191) main account:
paradex-cli register-subkey SUBKEY_L2_PUBKEY --name "trading-bot" --l1-key 0xETH_PRIVATE_KEY --env testnet
```

- `SUBKEY_L2_PUBKEY`: The StarkNet public key of the subkey to register.
- `--name`: A user-friendly label for the subkey (required).
- `--sign`: StarkNet accounts — attach the main-key authorization signature.
- `--l1-key`: EVM accounts — Ethereum private key of the main account, for SIWE authorization.

### List subkeys

```sh
paradex-cli list-subkeys --env testnet
paradex-cli list-subkeys --with-revoked --env testnet   # include revoked subkeys
```

- `--with-revoked`: Include revoked subkeys in the listing.

Add `--l1-key` for an EVM main account (it authenticates via SIWE).

### Get a single subkey

```sh
paradex-cli get-subkey SUBKEY_L2_PUBKEY --env testnet
```

### Restrict a subkey to specific networks (allowed CIDRs)

Limit where a subkey may connect from. `--cidr` is repeatable; pass no `--cidr` to clear the list.

```sh
# Allow one or more CIDRs:
paradex-cli update-subkey-allowed-cidrs SUBKEY_L2_PUBKEY --cidr 203.0.113.0/24 --cidr 198.51.100.7/32 --env testnet

# Clear all restrictions:
paradex-cli update-subkey-allowed-cidrs SUBKEY_L2_PUBKEY --env testnet
```

### Revoke a subkey

```sh
paradex-cli revoke-subkey SUBKEY_L2_PUBKEY --env testnet
```

A revoked subkey can no longer place or cancel orders. It still appears in `list-subkeys --with-revoked` with `state: revoked`.

> Each read/modify command (`list`, `get`, `update-allowed-cidrs`, `revoke`) accepts `--l1-key` (and `--siwe-domain` / `--chain-id`) when the main account is an EVM account, exactly as `register-subkey` does.

## End-to-end example (vault operator)

```sh
export PARADEX_ACCOUNT_ADDRESS=0xMAIN_ACCOUNT_ADDRESS
export PARADEX_ACCOUNT_KEY=<main account private key>

# 1. Generate a fresh StarkNet keypair for the trading system (keep the private key with the trader).
#    Register its public key under the main account (EVM main account shown):
paradex-cli register-subkey 0xSUBKEY_L2_PUBKEY --name "vault-trader" --l1-key 0xETH_PRIVATE_KEY --env testnet

# 2. Confirm it is active:
paradex-cli list-subkeys --l1-key 0xETH_PRIVATE_KEY --env testnet

# 3. (Optional) Restrict it to the trading host's network:
paradex-cli update-subkey-allowed-cidrs 0xSUBKEY_L2_PUBKEY --cidr 203.0.113.0/24 --l1-key 0xETH_PRIVATE_KEY --env testnet

# 4. The trading system now signs orders with the subkey private key. The main
#    owner key — and any guardian — stays offline.

# 5. Rotate or retire: revoke when done or if the subkey is exposed.
paradex-cli revoke-subkey 0xSUBKEY_L2_PUBKEY --l1-key 0xETH_PRIVATE_KEY --env testnet
```

## See also

- **[Tutorial: Hardening Account Security](Tutorial:-Hardening-Account-Security)** — adding guardians, recovery via the escape flow, and multi-signature transactions. Subkeys pair naturally with a hardened account: the owner/guardian secure funds while a subkey handles day-to-day trading.
