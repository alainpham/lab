# Deploying a lab

## Generate local TLS certificates

From the repository root, open Bash and make sure OpenSSL is installed. If you use your own domains, set `WILDCARD_DOMAIN` and `K3S_WILDCARD_DOMAIN` in `secret` before sourcing `initlab`.

```bash
source ./initlab
gentls
```

`gentls` creates a local certificate authority (CA) and issues wildcard certificates for the lab domains. Traefik loads `fullchain.pem` and `privkey.pem` from `$DATA_ROOT_FOLDER/tls/cfg/live/<domain>/`.

If you access the lab from the same Linux machine, install the CA as your regular user. The command uses `sudo` to update the system trust store and `certutil`, if installed, to update browser trust stores.

```bash
gentls --install-ca
gentls --status
```

Restart your browser after installing the CA. On other client machines, import `$DATA_ROOT_FOLDER/tls/ca/ca.crt` into the client’s trust store. Keep `ca.key` on the lab host. Make sure the service hostnames resolve to the machine running Traefik.

## Generate Let’s Encrypt certificates with Certbot and IONOS DNS

Create an API key in the IONOS Hosting developer portal. In the repository’s git-ignored `secret` file, export `IONOS_API_KEY` as `publicprefix.secret`, or export `IONOS_API_PREFIX` and `IONOS_API_SECRET` separately. [IONOS API setup](https://developer.hosting.ionos.de/docs/getstarted)

In the same file, set `EMAIL` to your Let’s Encrypt contact address. Set `WILDCARD_DOMAIN`, `K3S_WILDCARD_DOMAIN`, and `PUBLIC_WILDCARD_DOMAIN` to names in your IONOS DNS zones without the `*.` prefix. Set `PUBLIC_WILDCARD_DOMAIN` to an empty string if you only need the two Traefik certificates.

**Back up or move aside any existing `/home/$USER/apps/tls` directory first.** Both IONOS helpers delete that directory before issuing certificates, including any existing private keys and Certbot renewal state.

With Docker running, open Bash from the repository root and run the following.

```bash
source ./initlab
gencertionosall
```

If the Docker network cannot resolve DNS, run `CERTBOT_NETWORK=host gencertionosall` to use the host network for the build and certificate issuance.

`gencertionosall` requests a wildcard certificate for each configured domain. To issue certificates for a specific list of domains in a fresh TLS directory, use `gencertionosone example.com` with the domains you want. The helpers build the Certbot image when needed and use the IONOS API to create and remove the `_acme-challenge` TXT records. [Let’s Encrypt DNS-01 documentation](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge)

Check that `fullchain.pem` and `privkey.pem` exist for each requested domain under `/home/$USER/apps/tls/cfg/live/<domain>/`. With the default `DATA_ROOT_FOLDER`, Traefik reads the certificates for `WILDCARD_DOMAIN` and `K3S_WILDCARD_DOMAIN` from that directory. Follow the startup steps below for a new deployment. For an existing Traefik container, run `docker restart traefik` to load the new files, or `lab up traefik` if the domain settings changed.

## Start services

In the Bash session where you sourced `initlab`, start Traefik first.

```sh
# essentials
lab run traefik
lab run portainer

# repos
lab run reg
lab run rui
lab run reposilite
lab run static

# idp
lab run keycloak

# observability
lab run prometheus
lab run loki
lab run tempo
lab run alloy
lab run grafana

# database
lab run postgres

# wireguard client

# homelab
lab run wgserver
lab run wgclient
lab run transmission
lab run mediadl
lab run rentman
lab run pkdex
lab run jellyfin
lab run snowninja
lab run hass
```

Destroy everything

```sh
source init

# essentials
lab destroy traefik
lab destroy portainer

# repos
lab destroy reg
lab destroy rui
lab destroy reposilite
lab destroy static

# idp
lab destroy keycloak

# observability
lab destroy prometheus
lab destroy loki
lab destroy tempo
lab destroy alloy
lab destroy grafana

```

# Connecting to vpn
```sh
sudo nmcli connection import type wireguard file "/etc/wireguard/waaon.conf"
sudo nmcli connection delete waaon
```
