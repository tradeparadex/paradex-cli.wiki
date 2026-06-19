This tutorial will guide you through using the Paradex CLI to enhance the security of your account by adding a guardian, recovering through the escape flow, and (where required) preparing, signing, and submitting a multi-signature transaction.

The Paradex Account contract is based on the Argent account implementation.

The primary key, called the `owner`, is typically stored on the user's device. A second key, called the `guardian`, acts both as a co-validator for typical operations of the wallet, and as the trusted actor that can recover the wallet in case the `owner` key is lost or compromised. In a typical setting the `guardian` key is managed by an off-chain service to enable fraud monitoring (e.g. trusted contacts, daily limits) and recovery.

## Which account version do I have?

Paradex accounts come in three Argent families, and a few commands behave differently across them. Check yours with:

```sh
export PARADEX_ACCOUNT_ADDRESS=0xPARADEX_ACCOUNT_ADDRESS
export PARADEX_ACCOUNT_KEY=<paradex account private key>
paradex-cli print-account-info 0xPARADEX_ACCOUNT_ADDRESS --env testnet
```

The first line of the output reports the account type:

| Reported type        | Argent family                  | Guardian / owner API                                                        |
| -------------------- | ------------------------------ | --------------------------------------------------------------------------- |
| `cairo0`             | v0.2.x / v0.3.x (proxy)        | `changeGuardian`, `changeGuardianBackup` (single guardian + backup)         |
| `cairo1`             | v0.4.0 single-owner            | `change_guardian`, `change_guardian_backup` (single guardian + backup)      |
| `cairo1_multiowner`  | v0.5.0 multiowner              | `change_guardians` (a set of guardians; **no** separate "backup" concept)   |

The owner *signer type* (StarkNet key, EVM/EIP-191 Ethereum key, …) is independent of the account version. An account whose owner is an Ethereum key is an **EVM account**; for those, pass `--l1-key <eth private key>` on any on-chain command and the CLI signs via EIP-191 instead of a StarkNet key. Everything below applies to EVM accounts too — just add `--l1-key`.

The commands in this tutorial are version-aware: the CLI detects the family from the on-chain account and builds the correct call, so you generally use the same command regardless of version. The differences that *do* matter are called out inline.

## Roles and permissions

| Action                  | Owner | Guardian | Comments                                            |
| ----------------------- | ----- | -------- | --------------------------------------------------- |
| Multicall               | ✅     | ✅        |                                                     |
| Change Owner            | ✅     | ✅        |                                                     |
| Change Guardian(s)      | ✅     | ✅        | Requires both signatures once a guardian is set     |
| Change Guardian Backup  | ✅     | ✅        | Cairo 0 / v0.4.0 only — not on v0.5.0 multiowner    |
| Trigger Escape Guardian | ✅     |          | Owner-only. Can override an escape owner in progress |
| Trigger Escape Owner    |       | ✅        | Guardian-only. Fails if escape guardian in progress |
| Escape Guardian         | ✅     |          | After the security period                           |
| Escape Owner            |       | ✅        | After the security period                           |
| Cancel Escape           | ✅     | ✅        |                                                     |
| Upgrade                 | ✅     | ✅        |                                                     |

> **Key rule:** once a guardian is set, *changing or removing* it requires **both** an owner and a guardian signature. If you no longer have the guardian's cooperation, use the owner-only **escape flow** described below.

Detailed descriptions of the Argent account contracts can be found in the [argent-contracts-starknet](https://github.com/argentlabs/argent-contracts-starknet) repository.

### Step 1: Add a Guardian

A guardian adds an additional layer of security to your account. With no guardian set yet, this is signed by the owner alone:

```sh
export PARADEX_ACCOUNT_ADDRESS=0xPARADEX_ACCOUNT_ADDRESS
export PARADEX_ACCOUNT_KEY=<paradex account private key>
paradex-cli add-guardian GUARDIAN_PARADEX_L2_PUBKEY --env ENVIRONMENT
```

- `GUARDIAN_PARADEX_L2_PUBKEY`: The StarkNet (L2) public key of the guardian.
- `ENVIRONMENT`: The environment you are using (e.g. `testnet`, `prod`). Default is `testnet`.

The same command works on all three account families. On a `cairo1_multiowner` (v0.5.0) account it adds the key to the account's set of guardians.

For an **EVM account**, authorize as the owner with the Ethereum key:

```sh
paradex-cli add-guardian GUARDIAN_PARADEX_L2_PUBKEY --l1-key 0xETH_PRIVATE_KEY --env ENVIRONMENT
```

Verify it took effect with `paradex-cli print-account-info` — the `Current guardian pubkey` line should now show your guardian.

### Step 2: Add a Guardian Backup (Cairo 0 / v0.4.0 only)

On Cairo 0 and v0.4.0 single-owner accounts, a guardian backup serves as a fallback for recovery. Because a guardian is already set, this requires multiple signatures (see Steps 4–6).

```sh
paradex-cli add-guardian-backup GUARDIAN_BACKUP_PARADEX_L2_PUBKEY --env ENVIRONMENT
```

- `GUARDIAN_BACKUP_PARADEX_L2_PUBKEY`: The StarkNet (L2) public key of the backup guardian.

> **v0.5.0 multiowner accounts have no separate "backup" concept** — manage multiple guardians through `add-guardian` (`change_guardians`) instead. Running `add-guardian-backup` on such an account returns a clear error rather than submitting a transaction.

### Changing or removing a guardian

To rotate or remove a guardian once one is set, you have two paths:

1. **With the guardian's cooperation** — submit a guardian change as a multi-signature transaction (owner + guardian), using the prepare → sign → submit flow in Steps 4–6.
2. **Without the guardian** (lost or compromised key) — use the owner-only escape flow below.

### Recovery: the escape flow

The escape flow lets the owner replace or remove a guardian without the guardian's signature, after a mandatory on-chain security period.

```sh
# Owner-only: start the escape, committing the replacement guardian (or 0x0 to remove).
paradex-cli trigger-escape-guardian NEW_GUARDIAN_PARADEX_L2_PUBKEY --env ENVIRONMENT
```

- `NEW_GUARDIAN_PARADEX_L2_PUBKEY`: The replacement guardian (Cairo 1 / v0.4.0+). Pass `0x0` to remove the guardian. Ignored on Cairo 0.

After triggering, the account enters an escape state with a `ready_at` timestamp. Once the **security period** has elapsed (you can check it on-chain; on testnet it is 7 days), complete the escape:

```sh
paradex-cli escape-guardian NEW_GUARDIAN_PARADEX_L2_PUBKEY --env ENVIRONMENT
```

- On Cairo 1 (v0.4.0 / v0.5.0) the replacement guardian was already committed at trigger time; on Cairo 0 the new guardian is passed here.

An in-progress escape can be observed via `print-account-info` and the account's escape getters. (The opposite direction — a guardian replacing a lost *owner* — uses `trigger-escape-owner` / `escape-owner` and is signed by the guardian.)

## Multi-signature transactions (owner + guardian)

Once a guardian is set, normal account operations (withdraw, transfer, on-chain deposit, guardian changes) require **two** signatures. Use the prepare → sign → submit flow.

### Step 3: Prepare a Transaction

For example, to withdraw to Ethereum:

```sh
paradex-cli withdraw-to-l1 ETH_ADDRESS AMOUNT --env ENVIRONMENT
```

- `ETH_ADDRESS`: The Ethereum account to withdraw to.
- `AMOUNT`: The amount to withdraw.

This requires signatures from the owner and one of the guardians. A file containing the transaction details is created for the following steps.

### Step 4: Sign the Transaction

Sign with the owner key:

```sh
export PARADEX_ACCOUNT_ADDRESS=0xPARADEX_ACCOUNT_OWNER_ADDRESS
export PARADEX_ACCOUNT_KEY=<paradex account private key>
paradex-cli sign-invoke-tx TX_FILE_PATH --env ENVIRONMENT
```

Separately, sign with the guardian key:

```sh
export PARADEX_ACCOUNT_ADDRESS=0xPARADEX_ACCOUNT_GUARDIAN_ADDRESS
export PARADEX_ACCOUNT_KEY=<paradex guardian private key>
paradex-cli sign-invoke-tx TX_FILE_PATH --env ENVIRONMENT
```

- `TX_FILE_PATH`: The path to the prepared transaction JSON.

Each signing step creates a `.sig` file that must be available for submission.

### Step 5: Submit the Transaction

```sh
paradex-cli submit-invoke-tx TX_FILE_PATH SIG_FILES --env ENVIRONMENT
```

- `TX_FILE_PATH`: The path to the transaction JSON.
- `SIG_FILES`: One or more signature file paths.

### Example Workflow

```sh
# 1. Add a guardian (owner-only, no guardian set yet)
paradex-cli add-guardian 0xGuardianParadexL2PubKey --env testnet

# 2. Prepare a withdrawal to L1 (now needs owner + guardian)
paradex-cli withdraw-to-l1 0xL1Address 10.0 --env testnet

# 3. Sign — owner:
paradex-cli sign-invoke-tx withdrawToL1.json --env testnet
#    Sign — guardian:
paradex-cli sign-invoke-tx withdrawToL1.json --env testnet

# 4. Submit with both signatures
paradex-cli submit-invoke-tx withdrawToL1.json withdrawToL1-0xsigner.sig withdrawToL1-0xguardian.sig --env testnet
```

By following these steps, you can harden the security of your account using the Paradex CLI.

## Limitations and impact on normal operations

Once a guardian is added, each operation from the account requires two signatures.

Orders sent to the Paradex API must still be signed by the owner (signer) key. Guardian keys are not recognised for order submission or JWT token generation. For trading under a hardened account, see **[Managing Subkeys](Managing-Subkeys)** — trade-only keys that place and cancel orders without exposing the owner key.

Deposits from Ethereum do not require multiple signatures as long as you use `depositWithMessage` on Ethereum. This deposits funds directly to Paraclear with no additional steps on the Paradex appchain.

Withdrawals, transfers, and on-chain deposits require multiple signatures. The relevant commands are available in the CLI.

The Paradex web app currently does not support hardened accounts transparently. Some deposit, withdrawal, and transfer actions will not work from the web app.
