## Paradex CLI Tutorial: Hardening Account Security

This tutorial will guide you through using the Paradex CLI to enhance the security of your account by adding a guardian, adding a backup guardian, and preparing, signing, and submitting a transaction.

### Step 1: Add a Guardian

A guardian adds an additional layer of security to your account. Run the following command to add a guardian:

```sh
paradex-cli add-guardian PUB_KEY --env ENVIRONMENT
```

- `PUB_KEY`: The public key of the guardian.
- `ENVIRONMENT`: The environment you are using (e.g., `testnet`).

### Step 2: Add a Backup Guardian

A backup guardian serves as a fallback for account recovery. Run the following command to add a backup guardian:

```sh
paradex-cli add-guardian-backup PUB_KEY --env ENVIRONMENT
```

- `PUB_KEY`: The public key of the backup guardian.
- `ENVIRONMENT`: The environment you are using (e.g., `testnet`).

### Step 3: Prepare a Transaction

Prepare a transaction for invoking a contract method securely. For example, if you want to withdraw to L1:

```sh
paradex-cli withdraw-to-l1 L1_ADDRESS AMOUNT --env ENVIRONMENT
```

- `AMOUNT`: The amount to withdraw.
- `L1_ADDRESS`: The L1 address to withdraw to.
- `ENVIRONMENT`: The environment you are using (e.g., `testnet`).

### Step 4: Sign the Transaction

After preparing the transaction, sign it using your guardian key:

```sh
paradex-cli sign-invoke-tx TX_FILE_PATH --env ENVIRONMENT
```

- `TX_FILE_PATH`: The file path to the prepared transaction JSON.
- `ENVIRONMENT`: The environment you are using (e.g., `testnet`).

### Step 5: Submit the Transaction

Finally, submit the signed transaction:

```sh
paradex-cli submit-invoke-tx TX_FILE_PATH SIG_FILES --env ENVIRONMENT
```

- `TX_FILE_PATH`: The file path to the transaction JSON.
- `SIG_FILES`: A list of file paths containing the signatures.
- `ENVIRONMENT`: The environment you are using (e.g., `testnet`).

### Example Workflow

Here is an example workflow of the entire process:

1. **Add a Guardian**:
   ```sh
   paradex-cli add-guardian 0xGuardianPubKey --env testnet
   ```

2. **Add a Backup Guardian**:
   ```sh
   paradex-cli add-guardian-backup 0xBackupGuardianPubKey --env testnet
   ```

3. **Prepare a Transaction to Withdraw to L1**:
   ```sh
   paradex-cli withdraw-to-l1 10.0 0xL1Address --env testnet
   ```

4. **Sign the Prepared Transaction**:
   ```sh
   paradex-cli sign-invoke-tx prepared_tx.json --env testnet
   ```

5. **Submit the Signed Transaction**:
   ```sh
   paradex-cli submit-invoke-tx prepared_tx.json sig1.json sig2.json --env testnet
   ```

By following these steps, you can effectively harden the security of your account using the Paradex CLI.