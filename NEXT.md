# Next

Updated: 2026-11-30

## Where it stands

A portable MQTT broker on Eclipse Mosquitto in Docker, for prototyping, small workshops and deployments that can be reset. The README walks an organizer from a new server to TLS and a running broker, and a participant to connecting. CI with smoke tests passes; the last work, in May 2026, made those smoke tests reliable and set least-privilege CI permissions.

No broker runs today (checked 30 Nov 2026). mqtt.aroughidea.com was the one built from this recipe, for workshops (mqtt-demo connects to `wss://mqtt.aroughidea.com:9001`), meant by TJ as a free-tier alternative to the public broker. Its address, 64.23.251.180, is in DigitalOcean's range (ARIN), the server this runbook describes, and it answers on no port, SSH included. DigitalOcean has no lasting free tier, only trial credit for new accounts, so the server most likely went when that credit ran out (inferred; the DigitalOcean account was not read). LingoLink stays on the public test.mosquitto.org, as a demo (TJ, 30 Nov).

## Next step

Look at closed pull request #12 ("docs: align guides with current project state", one commit ahead of `main`, touching `README.md`, `PRODUCTION_RUNBOOK.md` and `certs/README.md`). If its changes are still wanted, open them again as a new pull request; then delete the leftover `copilot/*` branches.

## After that

- Before the next workshop, run README Step 10 ("Verify Everything Works") against the broker that will be used.

## Blocked or waiting

- None.

## Open questions

- Answered 30 Nov: none runs. Still open: remove the DNS record for mqtt.aroughidea.com (it points at an address DigitalOcean can give to another customer, who could then answer as mqtt.aroughidea.com), or bring a broker back on a host that stays free. If it comes back, change the workshop login, which mqtt-demo's README publishes.
- This plan was drafted by Claude on 2026-11-22 from the code and its history. Is the next step right?
- A direction to consider (noted from the Project Register, 2026-11-26): an MCP server, so Claude and other agents can publish to and listen on the broker's topics, so an agent can talk to devices (with LingoLink and the IoT Agents project's platformio-mcp). The register's own server is a template: the owner's sign-in through WorkOS, read-only first, every answer saying when it was read. Not decided.
