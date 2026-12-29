# Tailscale Subnet Router

The `vpn` container (`192.168.10.4`) runs native Tailscale and advertises the
internal network `192.168.10.0/24` to the tailnet.

## Authentication model

The node authenticates with a Tailscale OAuth client secret instead of a static
auth key:

- Auth keys expire after at most 90 days.
- OAuth client secrets remain valid until revoked, and `tailscale up` uses them
  to generate a fresh auth key when reauthentication is needed.
- The node is tagged with `tag:vpn`. Tagged devices have node key expiry disabled
  by default, so the subnet router does not lose connectivity after 180 days.
- The role passes `?ephemeral=false&preauthorized=true` so the device is not
  removed when offline and does not require manual device approval.

## Tailscale admin setup

1. Tags are defined in the ACL policy, not in Trust credentials. Open
   **Access controls** -> **Policies** and add the tag to the root-level
   `tagOwners` object without replacing the existing policy:

   ```json
   {
     "tagOwners": {
       "tag:vpn": ["anderson.braz@gmail.com"]
     }
   }
   ```

   Use the tailnet owner login or `autogroup:owner` as the owner. Save the
   policy before continuing.

2. Open **Trust credentials** in the Tailscale admin console, select
   **Credential** -> **OAuth**, and enable the `auth_keys` scope. The tag
   selector is shown for this scope; select `tag:vpn`. If no tags appear,
   confirm that the ACL policy from step 1 was saved and reload the page.

3. Store the generated client secret (shown only once) in the Ansible Vault:

   ```bash
   ansible-vault edit inventories/lab/host_vars/vpn/vault.yml
   ```

   ```yaml
   vault_tailscale_oauth_secret: "tskey-client-..."
   ```

## Apply and verify

```bash
ansible-playbook playbooks/vpn.yml --limit vpn --tags tailscale
```

Then verify:

```bash
ansible vpn -a 'tailscale status'
ansible vpn -a 'tailscale debug prefs'
```

In the Tailscale admin console, confirm that the `vpn` device has the `tag:vpn`
tag, key expiry disabled, and the `192.168.10.0/24` route approved. Clients that
need to reach the internal network must accept subnet routes (`--accept-routes`).

## Troubleshooting

- `tailscale status` returning `Logged out` or `NeedsLogin` with exit code 1
  triggers the authentication task when the playbook runs.
- Authentication failures are hidden from Ansible output because the task uses
  `no_log`; inspect `journalctl -u tailscaled` on the `vpn` host.
- If an existing user-owned device must be converted to a tagged device and
  rejects the tag change, force a new registration from the host:

  ```bash
  tailscale up --force-reauth \
    --hostname=vpn \
    --auth-key='<oauth-secret>?ephemeral=false&preauthorized=true' \
    --advertise-routes=192.168.10.0/24 \
    --advertise-tags=tag:vpn
  ```
