# AGENTS.md

`n8n-nodes-arcnm` is the ARCNM community node for n8n, written in TypeScript.
It calls the ARCNM REST API with an API key to quote parts from CAD files and
read calculations, cost sheets, parts and the remaining quota. Published on
npm and verified by n8n.

## Layout

- `nodes/Arcnm/Arcnm.node.ts`, `properties.ts`: the node and its operations.
- `nodes/Arcnm/api.ts`: pure request helpers, no I/O, unit-tested.
- `nodes/Arcnm/GenericFunctions.ts`: the HTTP calls.
- `credentials/ArcnmApi.credentials.ts`: the API key, sent as `X-API-Key`.
- `test/`: unit tests with `node --test`; no network.
- `arcnm-contract.json`: every operation the node calls, with the fields it
  sends and reads. Add an entry when the node calls something new.

## Checks

```bash
npm ci
npm run lint    # n8n-node lint
npm test        # node --test test/**/*.mjs
npm run build   # n8n-node build, then copies the node's codex file
```

CI runs `npm ci`, `npm run lint` and `npm run build` on every pull request.
`npm run lint:fix` fixes what the linter can.

## What a call costs

- Upload and Quote, and Quote, each use one calculation. A calculation is
  billed only when it succeeds: one part in one costing environment is one
  calculation. Failed runs, `4xx`/`5xx` responses and `Idempotency-Key`
  replays cost nothing. Reading a result costs nothing.
- Reads need the `parts:read` scope; Upload and Quote, Quote, and Cancel need
  `parts:write`.

Never commit a key.

## Where ARCNM is described

- API description (OpenAPI 3.1): https://api.arcnm.io/api/v1/openapi-public.json
- Documentation: https://arcnm.io/docs · index for agents: https://arcnm.io/llms.txt
- MCP server, with an account: `https://api.arcnm.io/mcp-server/mcp`
- Pay-per-call MCP server, no account: `https://api.arcnm.io/mcp-server/pay/mcp`

Check every path and field against the API description before you use it.
