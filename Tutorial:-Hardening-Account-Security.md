This tutorial will guide you through using the Paradex CLI to enhance the security of your account by adding a guardian, adding a backup guardian, and preparing, signing, and submitting a transaction.

Paradex Account contract is based on ArgentX account implementation. 

The primary key called the `owner` is typically stored on the user's device. A second key called the `guardian` acts both as a co-validator for typical operations of the wallet, and as the trusted actor that can recover the wallet in case the `owner` key is lost or compromised. In a typical setting the `guardian` key is managed by an off-chain service to enable fraud monitoring (e.g. trusted contacts, daily limits, etc) and recovery.

| Action                  | Owner | Guardian | Comments                                 |
| ----------------------- | ----- | -------- | ---------------------------------------- |
| Multicall               | X     | X        |                                          |
| Change Owner            | X     | X        |                                          |
| Change Guardian         | X     | X        |                                          |
| Change Guardian Backup  | X     | X        |                                          |
| Trigger Escape Guardian | X     |          | Can override an escape owner in progress |
| Trigger Escape Owner    |       | X        | Fail if escape guardian in progress      |
| Escape Guardian         | X     |          | After security period                    |
| Escape Owner            |       | X        | After security period                    |
| Cancel Escape           | X     | X        |                                          |
| Upgrade                 | X     | X        |                                          |

Detailed description of ArgentX account can be found [here](https://github.com/argentlabs/argent-contracts-starknet/tree/main/src/account).


### Step 1: Add a Guardian

A guardian adds an additional layer of security to your account. Run the following command to add a guardian:

```sh
export PARADEX_ACCOUNT_ADDRESS=0xPARADEX_ACCOUNT_ADDRESS
export PARADEX_ACCOUNT_KEY=<paradex account private key>
paradex-cli add-guardian GUARDIAN_PARADEX_L2_PUBKEY --env ENVIRONMENT
```

- `GUARDIAN_PARADEX_L2_PUBKEY`: The public key of the guardian wallet on Paradex chain (L2).
- `ENVIRONMENT`: The environment you are using (e.g., `testnet, prod`). Default is `testnet`.

### Step 2: Add a Guardian Backup (Optional)

A guardian backup serves as a fallback for account recovery. 
Adding guardian backup after guardian will require multiple signatures. 
Run the following command to add a backup guardian:

```sh
paradex-cli add-guardian-backup GUARDIAN_BACKUP_PARADEX_L2_PUBKEY --env ENVIRONMENT
```

- `GUARDIAN_BACKUP_PARADEX_L2_PUBKEY`: The public key of the backup guardian wallet on Paradex chain (L2).
- `ENVIRONMENT`: The environment you are using (e.g., `testnet, prod`). Default is `testnet`.

### Step 3: Prepare a Transaction

Prepare a transaction for invoking a contract method securely. For example, if you want to withdraw to Ethereum:

```sh
paradex-cli withdraw-to-l1 ETH_ADDRESS AMOUNT --env ENVIRONMENT
```

- `ETH_ADDRESS`: The Ethereum account to withdraw to.
- `AMOUNT`: The amount to withdraw.
- `ENVIRONMENT`: The environment you are using (e.g., `testnet, prod`). Default is `testnet`.

This transaction would require signatures from main account signer and one of the guardians. 
A file will be created containing transaction details used in the following steps.

### Step 4: Sign the Transaction

After preparing the transaction, sign it using your signer key:

```sh
export PARADEX_ACCOUNT_ADDRESS=0xPARADEX_ACCOUNT_OWNER_ADDRESS
export PARADEX_ACCOUNT_KEY=<paradex account private key>
paradex-cli sign-invoke-tx TX_FILE_PATH --env ENVIRONMENT
```

- `TX_FILE_PATH`: The file path to the prepared transaction JSON.
- `ENVIRONMENT`: The environment you are using (e.g., `testnet, prod`). Default is `testnet`.

Separately, need to sign with guardian key:

```sh
export PARADEX_ACCOUNT_ADDRESS=0xPARADEX_ACCOUNT_GUARDIAN_ADDRESS
export PARADEX_ACCOUNT_KEY=<paradex guardian private key>
paradex-cli sign-invoke-tx TX_FILE_PATH --env ENVIRONMENT
```
This step will create a file with `.sig` extension which needs to be available for transaction submission.


### Step 5: Submit the Transaction

Finally, submit the signed transaction:

```sh
paradex-cli submit-invoke-tx TX_FILE_PATH SIG_FILES --env ENVIRONMENT
```

- `TX_FILE_PATH`: The file path to the transaction JSON.
- `SIG_FILES`: A list of file paths containing the signatures.
- `ENVIRONMENT`: The environment you are using (e.g., `testnet, prod`).

### Example Workflow

Here is an example workflow of the entire process:

1. **Add a Guardian**:
   ```sh
   paradex-cli add-guardian 0xGuardianParadexL2PubKey --env testnet
   ```

2. **Prepare a Transaction to Withdraw to L1**:
   ```sh
   paradex-cli withdraw-to-l1 0xL1Address 10.0 --env testnet
   ```

3. **Sign the Prepared Transaction**:
 
Owner:

   ```sh
   paradex-cli sign-invoke-tx withdrawToL1.json --env testnet
   ```
Guardian:
   ```sh
   paradex-cli sign-invoke-tx withdrawToL1.json --env testnet
   ```

4. **Submit the Signed Transaction**:
   ```sh
   paradex-cli submit-invoke-tx withdrawToL1.json withdrawToL1-0xsigner.sig withdrawToL1-0xguardian.sig --env testnet
   ```

By following these steps, you can effectively harden the security of your account using the Paradex CLI.

## Limitations and impact on normal operations

Once guardian is added each operation from the account requires 2 signatures. 

Orders sent to Paradex API still need to be signed by Signer key. Guardian keys are not recognised for order submission or JWT token generation.

Deposits from Ethereum would not require multiple signatures as long as you use depositWithMessage on Ethereum. This will deposit funds directly to paraclear without need for additional steps on Paradex appchain.

Withdrawals, transfers and deposits on appchain would require multiple signature to be provided. Relevant commands are available in CLI. 

Paradex webapp currently doesn't support hardened accounts transparently. Deposits, withdrawals, transfer actions (or some transfers) will not work. 