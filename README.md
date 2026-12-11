# Self-hosted Forgejo on Podman

Infrastructure as code for a dedicated Debian 12 Forgejo host running rootful Podman system Quadlets, PostgreSQL, Cloudflare Tunnel, and exactly two trusted DinD-capable Forgejo Actions runners.

> The runners are privileged and receive a Docker-compatible Podman socket. A workflow can therefore control the dedicated CI host. Do not run untrusted repositories or workflows on it, and do not co-locate unrelated self-hosted services there.

## Provisioning layers

1. The Cloudflare Tunnel, its route and DNS record are managed in the `lab/platform` repository, in `terraform/forgejo/production/`. They need no host access.
2. `ansible/` provisions the Debian host and services.

Cloudflared runs on the host's network and forwards the public hostname to Forgejo's loopback listener, `http://127.0.0.1:3000`.

## Cloudflare Tunnel

The tunnel is managed in the `lab/platform` repository, in `terraform/forgejo/production/`, whose README covers its API token and state. There, `make -s token | pbcopy` copies the token cloudflared runs with, for the vault below.

## Deploy on the dedicated Debian 12 host

Install Ansible on the host, clone this repository, then configure the encrypted vault:

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
# Set the admin password, PostgreSQL password, and the tunnel's token (make token in lab/platform).
ansible-vault encrypt group_vars/all/vault.yml
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
sudo ../scripts/verify-dind.sh
```

The default inventory intentionally targets `localhost`. After validating the dedicated VM, replace it with your Tailscale lab host, for example:

```ini
[forgejo_host]
forgejo-lab ansible_host=100.x.y.z ansible_user=<your-admin-user>
```

Then invoke `ansible-playbook -i inventory.ini site.yml --ask-vault-pass`; the role logic does not contain host addresses or Tailscale policy. Configure Tailscale, SSH credentials, and ACLs outside this repository.

## Verify

```bash
sudo podman ps
# Expected: forgejo-db, forgejo, cloudflared, forgejo-runner-1, forgejo-runner-2
```

Open `https://<forgejo_hostname>/api/healthz`, then use **Site Administration → Actions → Runners** to confirm exactly two online `docker` runners. Run `examples/demo-dind.yml` as a Forgejo workflow; its `docker info` and image build must succeed.

## Container registry

Forgejo's built-in OCI registry is enabled by `forgejo_packages_enabled: true`. It uses the existing HTTPS hostname and persists with Forgejo data. Authenticate and publish an image with:

```bash
docker login <forgejo-hostname>
docker tag alpine:latest <forgejo-hostname>/<owner>/registry-smoke:latest
docker push <forgejo-hostname>/<owner>/registry-smoke:latest
```

Cloudflare's proxied upload limit can reject large image layers. If representative images exceed that limit, keep the main Forgejo hostname proxied and add a separate DNS-only registry hostname with direct TLS reverse-proxy ingress to Forgejo, or restrict registry clients to Tailscale. This requires a separate ingress design; it is not enabled by this repository.

## Validation

```bash
cd ansible
ansible-lint .
ansible-playbook --syntax-check -i inventory.ini site.yml
```
