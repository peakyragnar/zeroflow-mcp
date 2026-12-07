# Zeroflow MCP

Zeroflow provides read-only market and on-chain data for Zero L1 (chain 33002) and Open ATLAS. Query funding rates, open interest, collateral flows, frontend fees, daily market history, and on-chain activity. Token amounts, prices, and rates use exact decimal strings.

## Gemini CLI

```sh
gemini extensions install https://github.com/peakyragnar/zeroflow-mcp
```

Enter your Zeroflow API key when prompted. You can create a key in the [Zeroflow console](https://zeroflow.dev/console#connect). Restart Gemini CLI after installing, then check the connection with `gemini mcp list`.

To change your key, run `gemini extensions config zeroflow`.

## Other MCP clients

Use `https://mcp.zeroflow.dev/mcp` with the Streamable HTTP transport. Configure API-key authentication with the `X-Api-Key` header or use `Authorization: Bearer` followed by your key. Tool discovery and the `zeroflow_schema` tool are public. Market-data calls require a valid key.

## Example prompts

- Show the columns and units in the Zeroflow `zero_asset_flows` dataset.
- Show Open ATLAS funding rates and open interest, sorted by open interest.
- Compare deposits and withdrawals for Open ATLAS escrow over the past 24 hours.

Zeroflow is an independent product of [Exascale Data](https://exascaledata.net/). See [zeroflow.dev](https://zeroflow.dev/) for the dashboard and [contact Exascale Data](mailto:info@exascaledata.net) for support.
