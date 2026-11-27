# To do: move Vault from AWS KMS auto-unseal to Shamir keys

Why: the cluster will mostly be off and only started for showcases, so there's
no need for auto-unseal or an AWS dependency. With Shamir, Vault stays sealed
after every restart until someone unseals it with the keys. The current
**recovery keys** become the unseal keys (`vault operator unseal -migrate`),
so nothing new needs storing.

Status: **not done yet.** A fresh snapshot was taken on 2026-11-27
(`vault-2026-11-27.snap` on the NFS share). That snapshot is still
KMS-encrypted, so keep the KMS key until the migration is confirmed.

## Steps (on the Vault LXC, in `vault/compose`)

1. Put the KMS seal in "migrate away" mode. In `vault.hcl`:

   ```hcl
   seal "awskms" {
     disabled = "true"
   }
   ```

   Keep the AWS variables in `.env` for this restart: Vault needs KMS one last
   time to decrypt.

   ```sh
   docker compose restart vault
   docker compose exec vault vault status   # Sealed: true, Seal Migration in Progress: true
   ```

2. Migrate. Repeat until Vault reports it's unsealed (threshold, usually 3):

   ```sh
   docker compose exec vault vault operator unseal -migrate
   ```

3. Remove KMS completely:
   - `vault.hcl`: delete the whole `seal "awskms"` block.
   - `docker-compose.yml`, under `vault: environment:`: delete
     `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `VAULT_AWSKMS_SEAL_KEY_ID`
     and `AWS_REGION`.
   - `.env`: delete those values.

   ```sh
   docker compose up -d vault                      # recreated without AWS
   docker compose exec vault vault operator unseal # repeat until unsealed, no -migrate
   docker compose exec vault vault status          # Seal Type: shamir, Sealed: false
   ```

4. Check that External Secrets still syncs, and run the backup CronJob once:
   `kubectl -n vault-backup create job --from=cronjob/vault-backup vault-backup-test`.

5. Update the repo to match: `vault.hcl` and the compose comments (auto-unseal,
   "restoring needs the same KMS key" becomes "needs the unseal keys"),
   `.env.example`, `vault/README.md`, the docs, and the `VaultSealed` alert
   text (now: unseal by hand).

6. Optional: delete the KMS key and the IAM user `tripsync-vault-unseal`
   (`terraform/vault`; the key has `prevent_destroy`, and AWS keeps a deleted
   key in a 7 to 30 day waiting period first). Old snapshots made before the
   migration can't be restored without that key.

## After the migration

Every reboot: `docker compose exec vault vault operator unseal` with the keys.
While Vault is sealed, the cluster keeps its existing Secrets; only new syncs
and backups wait.

Reference: [Vault seal migration](https://developer.hashicorp.com/vault/docs/concepts/seal)
