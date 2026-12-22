# Ethereum Validator Performance Metrics

Validator uptime, commission, and attestation data for Ethereum mainnet.

## Dataset

- **Records:** 50 validators
- **Source:** Synthetic data based on observed Ethereum validator patterns
- **Epoch range:** Mixed (activation epochs 132000-165000)

## Columns

- `validator_index` â€” Validator index number
- `pubkey_prefix` â€” First 4 bytes of validator pubkey
- `status` â€” Current validator status
- `balance_eth` â€” Current balance in ETH
- `effective_balance_eth` â€” Effective balance for rewards
- `uptime_pct` â€” Uptime percentage over last 30 days
- `attestation_rate_pct` â€” Successful attestation rate
- `commission_rate_pct` â€” Commission charged by validator operator
- `blocks_proposed_30d` â€” Blocks proposed in last 30 days
- `slashes_received` â€” Number of slashing penalties
- `exit_epoch` â€” Exit epoch (-1 = not exited)
- `activation_epoch` â€” Epoch when validator activated

## Sample Use Cases

- Identify high-performing validators by uptime + commission
- Correlate commission rate with performance
- Analyze slashing risk factors
- Model optimal validator selection strategy

## Disclosure

**This dataset contains synthetic data.** Validator metrics are generated to reflect realistic Ethereum mainnet behavior but do not represent actual beacon chain data. Use for educational and modeling purposes only.

## License

MIT

---
<!-- manteclaw-funnel -->
**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Offline dev-tool bundles: [Solana Toolkit](https://payhip.com/b/J8Cjf) and more at https://payhip.com/Manteclaw
