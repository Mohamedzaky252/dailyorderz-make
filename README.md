# dailyorderz-make

**Make.com Custom App** definition for **DailyOrderz Merchant MCP** (`https://console.dailyorderz.com/api/mcp/v1`) covering all **117 strictly tenant-isolated operational tools**.

## Setup in Make.com Custom Apps
1. Go to **Make → Custom Apps → Create a new app**.
2. Paste [base.json](base.json) into **Base**.
3. Create a **Connection** (Token auth) and paste [connection.json](connection.json).
4. Create an **Action Module** (`callMcpTool`) and paste [modules/callMcpTool.json](modules/callMcpTool.json).
5. Save and connect using your scoped `do_mcp_...` token from `console.dailyorderz.com/merchant/marketplace`.

## Safety Defaults
- `confirmWrite` defaults to `false` (dry-run preview before applying writes).
- `Authorization` header is sanitized from Make logs.
- Financial gateways, wallets, bank transfers, payouts, online refunds, KYC, staff permissions, and platform billing are permanently blocked.

## License
MIT — https://dailyorderz.com • info@dailyorderz.com
