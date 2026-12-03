# rdp-tailscale-runner

Ephemeral Windows Server runner exposed over Tailscale for RDP. Triggered manually, lives up to 6 hours, destroyed with the runner.

## Prerequisites

- A Tailscale auth key: **Reusable** and **Ephemeral**, ideally tagged (`tag:ci-rdp`).
- A Tailscale ACL that only lets your own devices reach the runner on port 3389.
- Tailscale installed on the client machine, connected to the same tailnet.

## Credentials

Stored as repository secrets, never as workflow inputs:

```powershell
gh secret set TAILSCALE_AUTH_KEY
gh secret set RDP_PASSWORD
```

Secrets are not exposed by public repositories and are masked in logs. `workflow_dispatch` inputs *would* be readable in a public repo's run metadata, so the workflow deliberately takes none.

## Trigger

```powershell
gh workflow run rdp.yml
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
- Password: the `RDP_PASSWORD` secret

## Runner specs

| Repo visibility | CPU | RAM |
|---|---|---|
| Public | 4 vCPU | 16 GB |
| Private | 2 vCPU | 8 GB |

`gh workflow run specs.yml` prints the live hardware of `windows-latest`.

## Notes

- The job has a hard 6-hour cap imposed by GitHub-hosted runners. The keep-alive loop exits at 350 minutes.
- An ephemeral auth key removes the node from the tailnet when the runner is destroyed. A reusable key is required so each run can authenticate.
- `--accept-dns=false` keeps the runner's DNS untouched; the Tailscale IPv4 still routes normally.
- RDP uses NLA by default. `rdpuser` is placed in the local Administrators group, which carries the "Allow log on through Remote Desktop Services" right.
- Public repositories get 4 vCPU / 16 GB and unlimited standard-runner minutes. Private repositories get 2 vCPU / 8 GB and consume included minutes (Windows multiplier applies).
