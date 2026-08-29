# Incident Room

Incident Room is an agent-native production incident response workspace. It demonstrates how humans and browser agents can investigate the same live operational context, stage a reversible mitigation, and keep a visible audit trail together.

## Why WebMCP

Traditional browser agents have to infer meaning from charts, tables, and buttons. Incident Room exposes the important operations directly as structured WebMCP tools while keeping the human interface in view:

- `get_incident_state` — read the current incident summary and metrics
- `inspect_service` — inspect a service, its health, and dependencies
- `search_incident_logs` — search evidence, marked as untrusted operational content
- `compare_deploys` — compare recent deploys and correlation with the incident
- `stage_mitigation` — prepare a reversible change for review
- `approve_mitigation` — apply the staged change after human approval
- `add_incident_note` — add an auditable note to the timeline

The demo is intentionally deterministic: it uses realistic seeded incident data so a judge can reproduce the complete journey without external credentials or flaky integrations.

## Try it

Open the live app in ChatGPT's built-in browser, then ask the agent:

> Investigate the checkout latency spike. Inspect checkout-api, compare its recent deploys, and stage the safest reversible mitigation. Do not apply it without my approval.

The app should move from investigation to a staged rollback. Review the recommendation, then approve it from the visible Incident Room panel.

For a deterministic visual walkthrough, click **Simulate agent**. It plays the investigation sequence, stages the rollback, and leaves the final production action behind the same human approval gate.

## Local development

```bash
npm install
npm run dev
```

WebMCP registration is feature-detected, so the normal interface continues to work in browsers without WebMCP support. For local Chrome testing, enable `chrome://flags/#enable-webmcp-testing` in Chrome 149+.

## License

MIT. See [LICENSE](./LICENSE).
