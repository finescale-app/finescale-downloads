# FineScale downloads

The finished programs of [FineScale](https://finescale.ai). **The first version isn't published yet**, so the commands below don't work so far.

## The app

For macOS and Linux. It gives you the databases and servers that your team allows you to use. It needs no administrator:

```bash
curl -fsSL https://github.com/finescale-app/finescale-downloads/releases/latest/download/install.sh | sh
finescale start --platform YOUR-ORGANIZATION.access.finescale.ai:8443
```

To update, run the first line again, then `finescale restart`.

## The agent

An admin installs it once for each private network, on a Linux machine that can reach your databases and servers. It connects out to port 8443 of FineScale and opens no ports.

In the console, open **Agents → Add agent** for a one-time token. Then run this, and say with `--allow` what the agent may reach. FineScale can't widen that list from outside:

```bash
curl -fsSL https://github.com/finescale-app/finescale-downloads/releases/latest/download/install-agent.sh | sudo sh -s -- --platform YOUR-ORGANIZATION.access.finescale.ai:8443 --allow orders-db.internal:5432,10.0.5.0/24:22
```

To update, run it without options. That ends the agent's open sessions:

```bash
curl -fsSL https://github.com/finescale-app/finescale-downloads/releases/latest/download/install-agent.sh | sudo sh
```

### In a container

For Intel/AMD and ARM. Put the version you want in place of `VERSION`. The first command asks for the token:

```bash
docker run --rm -it -v finescale-access-agent:/data ghcr.io/finescale-app/finescale-access-agent:VERSION enroll --platform YOUR-ORGANIZATION.access.finescale.ai:8443
docker run -d --name finescale-access-agent --restart unless-stopped --read-only --cap-drop ALL --security-opt no-new-privileges -v finescale-access-agent:/data -e FINESCALE_ACCESS_ALLOW=orders-db.internal:5432 ghcr.io/finescale-app/finescale-access-agent:VERSION run
```

## Checking a download

The installers check every file themselves. If you download by hand, compare with `SHA256SUMS` from the same release:

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

## Licence and help

FineScale's programs are not open source. The licences of the software in them are in `THIRD_PARTY_LICENSES.txt` in each archive. For help, write to hello@finescale.ai.
