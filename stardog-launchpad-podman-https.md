# Run Stardog and Launchpad with HTTPS on Podman

This setup uses Stardog’s native TLS listener and Launchpad’s built-in TLS support. Run the commands on the Linux host as the same user who runs Podman. The example uses the existing `stardog-net` network and data volumes from the standalone Podman setup.

| Service | Example URL | Certificate format |
| --- | --- | --- |
| Stardog | `https://stardog.example.com:5820` | PKCS#12 keystore |
| Launchpad | `https://launchpad.example.com:8443` | PEM certificate chain and private key |

Replace the two example DNS names and `10.122.17.50` with the actual names and private IP. Both DNS names should resolve to the Linux host from your browser. Allow TCP `5820` and `8443` from the intended client network.

## 1. Get the certificates

Obtain certificates from your corporate CA or Certbot. Each certificate must include the DNS name clients will use in the Subject Alternative Name field. Put the certificate files in a private `tls/` directory under your project:

| File | Contents |
| --- | --- |
| `tls/stardog-fullchain.pem` | Stardog leaf certificate followed by its intermediates |
| `tls/stardog-key.pem` | Stardog private key |
| `tls/launchpad-fullchain.pem` | Launchpad leaf certificate followed by its intermediates |
| `tls/launchpad-key.pem` | Launchpad’s unencrypted PEM private key for unattended startup |

For corporate CA certificates, make sure client browsers trust the corporate CA. Launchpad and Voicebox must also trust the CA in their respective container trust stores when they call the Stardog HTTPS endpoint. Preserve the existing trusted roots when adding the corporate CA.

## 2. Prepare the keystore and Podman secrets

Run this from the existing project directory. The example copies your existing Stardog settings into a Podman secret together with a generated keystore password. If your existing properties already contain the TLS keys or `cors.allowed.origins`, consolidate those entries in the source file first so the HTTPS configuration has one value for each key. Add other required CORS origins to the final comma-separated value.

```bash
(
  set -e
  umask 077
  tls_work=$(mktemp -d)
  trap 'rm -rf "$tls_work"' EXIT
  export STARDOG_KEYSTORE_PASSWORD="$(openssl rand -hex 24)"

  openssl pkcs12 -export -name stardog \
    -in tls/stardog-fullchain.pem \
    -inkey tls/stardog-key.pem \
    -out "$tls_work/stardog.p12" \
    -passout env:STARDOG_KEYSTORE_PASSWORD

  cp stardog/stardog.properties "$tls_work/stardog.properties"
  cat >> "$tls_work/stardog.properties" <<EOF

javax.net.ssl.keyStore=/run/secrets/stardog-tls-p12
javax.net.ssl.keyStoreType=PKCS12
javax.net.ssl.keyStorePassword=${STARDOG_KEYSTORE_PASSWORD}
cors.allowed.origins=https://launchpad.example.com:8443
EOF

  podman secret create --replace stardog-tls-p12 "$tls_work/stardog.p12"
  podman secret create --replace stardog-tls-properties "$tls_work/stardog.properties"
  podman secret create --replace launchpad-tls-chain tls/launchpad-fullchain.pem
  podman secret create --replace launchpad-tls-key tls/launchpad-key.pem
)
```

## 3. Recreate Stardog and Launchpad with TLS

The commands below use the original example image tags, data volumes, and resource limits. Keep any overrides from your actual deployment. Run `podman ps -a`, `podman volume ls`, and `podman network ls` before proceeding. If you used Compose, use the actual volume names from that deployment.

Get the running container users’ numeric IDs, then stop and rename the old containers so they are available for rollback. This step interrupts access.

```bash
stardog_uid=$(podman exec stardog id -u)
launchpad_uid=$(podman exec launchpad id -u)
```

If either container is stopped, get the UID from its image using `podman run --rm --entrypoint id IMAGE -u` with the image printed by `podman ps -a`. Proceed once both UID variables contain numeric values.

```bash
podman stop launchpad stardog &&
  podman rename launchpad launchpad-before-tls &&
  podman rename stardog stardog-before-tls
```

Start Stardog. The `--require-ssl` flag makes port `5820` HTTPS-only. Keep the existing license mount and data volume.

```bash
podman run -d --name stardog \
  --restart unless-stopped \
  --network stardog-net --network-alias stardog.example.com \
  --cpus 4 --memory 8g \
  -p 10.122.17.50:5820:5820 \
  -e 'STARDOG_SERVER_JAVA_ARGS=-Xms2g -Xmx3g -XX:MaxDirectMemorySize=3g' \
  -v stardog-data:/var/opt/stardog \
  -v "$PWD/stardog-license-key.bin:/var/opt/stardog/stardog-license-key.bin:ro,Z" \
  --secret "stardog-tls-properties,target=/var/opt/stardog/stardog.properties,uid=$stardog_uid,mode=0400" \
  --secret "stardog-tls-p12,uid=$stardog_uid,mode=0400" \
  docker.io/stardog/stardog:12.2.1 --require-ssl --port 5820
```

On hosts without SELinux, `:ro` is sufficient for the license bind mount. The Stardog network alias lets Launchpad and Voicebox use the certificate’s DNS name inside Podman. If the containers inherit a corporate proxy, include the Stardog DNS name and Podman service names in their proxy bypass list.

Start Launchpad. The `launchpad.env` file should contain your existing login and cookie settings. Keep any additional settings from the previous container. The Voicebox endpoint below assumes the container is named `voicebox` and listens on port `8000`.

```bash
podman run -d --name launchpad \
  --restart unless-stopped \
  --network stardog-net \
  --cpus 1 --memory 2g \
  --env-file launchpad.env \
  -e BASE_URL=https://launchpad.example.com:8443 \
  -e SSL_ENABLED=true \
  -e SSL_CERTIFICATE_FILE=/run/secrets/launchpad-tls-chain \
  -e SSL_PRIVATE_KEY_FILE=/run/secrets/launchpad-tls-key \
  -e VOICEBOX_SERVICE_ENDPOINT=http://voicebox:8000 \
  -p 10.122.17.50:8443:8443 \
  -v launchpad-data:/data \
  --secret "launchpad-tls-chain,uid=$launchpad_uid,mode=0400" \
  --secret "launchpad-tls-key,uid=$launchpad_uid,mode=0400" \
  docker.io/stardog/launchpad:v4.2.0
```

## 4. Verify HTTPS

Run these from a client on the intended network using ordinary TLS verification. For a corporate CA that is not yet installed on the curl client, add `--cacert /path/to/corporate-ca.pem`.

```bash
curl -i https://launchpad.example.com:8443/
curl -i https://stardog.example.com:5820/admin/users
```

A login page or redirect confirms Launchpad responds. A `401` from Stardog confirms the protected endpoint is reachable. Open Launchpad and create or update its Stardog connection to `https://stardog.example.com:5820`. Verify you can sign in and open a database.

If startup fails, check `podman logs --tail 100 stardog` or `podman logs --tail 100 launchpad`. For certificate rotation, replace the Podman secrets and recreate the affected containers. Existing containers continue using the secrets they received at creation.

## References

- [Stardog TLS in containers](https://docs.stardog.com/docker/ssl)
- [Launchpad TLS configuration](https://docs.stardog.com/launchpad/configuration)
- [Stardog server configuration](https://docs.stardog.com/operating-stardog/server-administration/server-configuration)
- [Podman secrets](https://docs.podman.io/en/latest/markdown/podman-secret-create.1.html)
