# Revnuvo

## Domain Intelligence APIs with x402 per-request USDC payments on Base

- **Website:** https://revnuvo.site
- **Developer Docs:** https://developers.revnuvo.site
- **GitHub:** https://github.com/hardeyhemy
- **x402scan:** https://x402scan.com
- **Contact:** hello@revnuvo.site

## Products

| Product | URL | Price | Description |
|---------|-----|-------|-------------|
| Domain Verification | https://resource.revnuvo.site/domain/verify | $0.001 USDC | Check domain existence + basic DNS |
| DNS Lookup | https://resource.revnuvo.site/domain/dns | $0.002 USDC | Full DNS record resolution (A, AAAA, MX, TXT, NS, CNAME) |
| Domain Assessment | https://resource.revnuvo.site/domain/assess | $0.005 USDC | Trust + risk assessment with letter grade |
| Premium Assessment | https://assess.revnuvo.site/assess/domain | $0.05 USDC | Detailed domain trust analysis |

## Technology

- Cloudflare Workers (edge deployment)
- Hono framework + @x402/hono@2.17.0
- xpay facilitator (https://facilitator.xpay.sh)
- Base mainnet (eip155:8453)
- USDC (EIP-3009 TransferWithAuthorization)

## Proof

- [Basescan tx: domain verify](https://basescan.org/tx/0x606bb887307bbafc0cd16d546378ae4bc7f8f035f810f15323fb6e3c70d76773)
- [Basescan tx: domain assess](https://basescan.org/tx/0x0c263f26e0a289d38daa9fc064c8444a5e4e21e668404a01b3e830797a32b9a3)
- [Basescan tx: DNS intelligence](https://basescan.org/tx/0x5901d53f017ea4ff7e1c9581c6f11bb6c48931803430779af3b0531417e9add5)

## MCP Integration

- [GitHub: revnuvo-mcp](https://github.com/hardeyhemy/revnuvo-mcp)
- Works with Claude Desktop, Cursor, and any MCP-compatible agent
