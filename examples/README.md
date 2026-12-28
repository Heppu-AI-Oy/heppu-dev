# European starter templates

Three copy-ready examples for Heppu.dev. All business names, addresses, domains, and phone details in these files are fictional.

## Included templates

| Folder | What it demonstrates | Needs a webhook server? |
| --- | --- | --- |
| [`nordic-multilingual-receptionist/`](nordic-multilingual-receptionist/) | Automatic language switching across Finnish, Swedish, and English with `Europe/Helsinki` opening hours, EU AI Act Article 50 disclosure, and simulated caller tests | No |
| [`order-lookup-eur-refund/`](order-lookup-eur-refund/) | HTTP tools with platform-enforced `limits`: confirmation before refunding, `after` verification bound to `order_id`, and a hard EUR 100 maximum per order | Yes |
| [`european-sip-trunk/`](european-sip-trunk/) | SIP trunk configuration (`trunk.json`) using TLS and SRTP on `studio.heppu.dev:5061` for a European carrier, contact center, or PBX | No |

## Try an agent template

```sh
heppu-dev login you@example.com
python3 skills/customer-agent-prompting/scripts/check_agent.py \
  examples/nordic-multilingual-receptionist/agent.json \
  examples/nordic-multilingual-receptionist/tests.json
heppu-dev create --file examples/nordic-multilingual-receptionist/agent.json
heppu-dev publish AGENT
heppu-dev test AGENT
```

Replace `AGENT` with the ID returned by `heppu-dev create`, and replace all fictional business facts before publishing for real callers.
