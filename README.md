# rdp-tailscale-runner

Ephemeral Windows Server runner exposed over Tailscale for RDP. Triggered manually, lives up to 6 hours, destroyed with the runner.

## Prerequisites

- A Tailscale auth key: **Reusable** and **Ephemeral**, ideally tagged (`tag:ci-rdp`).
- A Tailscale ACL that only lets your own devices reach the runner on port 3389.
- Tailscale installed on the client machine, connected to the same tailnet.

## Trigger

```powershell
gh workflow run rdp.yml `
  -f tailscale_auth_key="tskey-auth-..." `
  -f rdp_password="<strong-password>"
```

Watch it:

```powershell
gh run list --workflow rdp.yml -L 1
gh run watch <run-id>
gh run view <run-id> --log | Select-String "Tailscale IP|Username|RDP endpoint"
```

## Connect

- Open `mstsc.exe`
- Computer: `<tailscale-ip>:3389`
- User: `rdpuser`
- Password: the value passed to `rdp_password`

## Notes

- `rdp_password` and `tailscale_auth_key` are `workflow_dispatch` inputs. In a **public** repo those values are readable in the run's event payload via the API. Keep this repository private.
- The job has a hard 6-hour cap imposed by GitHub-hosted runners. The keep-alive loop exits at 350 minutes.
- An ephemeral auth key removes the node from the tailnet when the runner is destroyed. A reusable key is required so the run can authenticate; ephemeral ensures cleanup.
- `--accept-dns=false` keeps the runner's DNS untouched; the Tailscale IPv4 still routes normally.
- RDP uses NLA by default. `rdpuser` is placed in the local Administrators group, which carries the "Allow log on through Remote Desktop Services" right.
