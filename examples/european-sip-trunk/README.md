# European SIP trunk configuration

Connect a SIP trunk from a European carrier, contact center, or PBX to Heppu.dev while keeping your own phone numbers.

## Before you start

- SIP trunks require €10 in paid top-ups and `"sip_trunks"` enabled in `heppu-dev phone status`.
- Heppu listens at `studio.heppu.dev` on port `5061` (TLS with SRTP) or port `5060` (UDP/TCP with RTP), IPv4 only, using G.711 A-law or µ-law.
- Replace all placeholder values in [`trunk.json`](trunk.json) (`198.51.100.15`, `sip.carrier.example`, `CARRIER_USERNAME`, `CARRIER_PASSWORD`) in a local copy kept outside Git. Heppu rejects RFC 5737 documentation IPs with `example_value` so placeholders are never saved by mistake.
- Leave out `outbound` if your agent only answers incoming calls.
- Change `country` (`"FI"`, `"SE"`, `"DE"`, `"NL"`, etc.) to match national numbers your carrier sends without a country code.
- If your carrier does not support TLS and SRTP, set `"transport": "udp"` and `"media": "rtp"`. Calls between your carrier and Heppu are then unencrypted.

## Connect the trunk

```sh
cp examples/european-sip-trunk/trunk.json trunk.local.json
# Edit trunk.local.json with your carrier's real IPv4 addresses and credentials
heppu-dev phone sip-connect trunk.local.json --output trunk-login.txt
heppu-dev phone sip-number CARRIER +35800000000 AGENT
heppu-dev phone sip-show CARRIER
```

`sip-connect` returns the `connect` settings (server, port, realm, username, and one-time password) to enter at your carrier.

## What works immediately vs after confirmation

- **Immediate:** Inbound calls when your carrier authenticates with the digest username and password returned by `sip-connect`.
- **After manual number confirmation:** Outbound calls, carrier registration (`register`), and inbound calls without digest authentication (`"inbound_login": false`). To confirm a number, the account owner emails `hello@heppu.dev` with a carrier document showing the number, company, and server, naming the trunk ID (`car_...`).

## Testing status

Only a Twilio SIP trunk without encryption has been tested with real calls so far. Local European carriers, contact centers (such as Genesys Cloud), and PBXs (such as Asterisk and 3CX) are documented in [heppu.dev/docs.md](https://heppu.dev/docs.md) but have not yet been verified with real calls. If a call fails, run `heppu-dev phone sip-show CARRIER` to inspect `last_problem` or contact `hello@heppu.dev`.
