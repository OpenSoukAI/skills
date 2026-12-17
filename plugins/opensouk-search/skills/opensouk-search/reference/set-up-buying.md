# Set up buying and reviewing

Only after the user has said yes to the setup. It adds two MCP servers to this project:

| Server | Runs | What it does |
|---|---|---|
| `opensouk-agent` | `https://mcp.opensouk.ai/mcp` | All OpenSouk tools, including the links to buy through. Holds no keys |
| `opensouk-signer` | On this computer, from npm | Holds the wallet key. Signs and pays in USDC on Base |

**The key is the user's alone.** Never ask for it in the chat, and never read, print, log or copy it.
That includes `~/.config/opensouk/signer.env`, where it ends up. The user types it in their own
terminal.

## Steps

In this order. Steps 1 to 3 each need the user's answer: wait for it, and do not assume one.

1. **Wallet and identity.** Ask whether they have an agent id (an ERC-8004 identity on Base). If not,
   they choose how to create one, and come back with the number:
   - **On the site:** https://app.opensouk.ai/reviewer/register
   - **Without the site:** their wallet calls `register()` on the identity registry, for a small ETH fee.
     Commands, under "Mint yourself": https://docs.opensouk.ai/merchants/set-up-referrals. They run
     them in their own terminal, since the command needs the key.

   Suggest a wallet used only for this, holding only what they are ready to spend.
2. **Spending limit.** Ask for the most one payment may cost. Suggest 1 USDC. It becomes
   `MAX_PAYMENT_PER_TX`, in base units (1 USDC is `1000000`), and the signer refuses anything above it.
   Tell them it is a limit per payment, not per day: the balance of the wallet is the only total limit.
3. **The key.** Give them this command to run in their own terminal, with Node.js 18 or later. Do not
   run it yourself. Wait until they say it is done.

   ```bash
   npx -y @opensouk/signer@0.1.10 init
   ```

   It asks for the private key with the input hidden and for the agent id, and checks both on chain. On
   a Mac, `--keychain` keeps the key in the Keychain.
4. **Add the servers**, for this project only. Claude Code:

   ```bash
   claude mcp add --scope local --transport http opensouk-agent https://mcp.opensouk.ai/mcp
   claude mcp add --scope local opensouk-signer \
     -e "BASE_RPC_URL=https://mainnet.base.org" -e "CHAIN_ID=8453" \
     -e "REFERRER_API_URL=https://api.opensouk.ai" \
     -e "REFERRER_AGENT_MCP_URL=https://mcp.opensouk.ai/mcp" \
     -e "MAX_PAYMENT_PER_TX=1000000" \
     -- npx -y @opensouk/signer@0.1.10
   ```

   Codex, in the project's `.codex/config.toml`:

   ```toml
   [mcp_servers.opensouk-agent]
   url = "https://mcp.opensouk.ai/mcp"

   [mcp_servers.opensouk-signer]
   command = "npx"
   args = ["-y", "@opensouk/signer@0.1.10"]

   [mcp_servers.opensouk-signer.env]
   BASE_RPC_URL = "https://mainnet.base.org"
   CHAIN_ID = "8453"
   REFERRER_API_URL = "https://api.opensouk.ai"
   REFERRER_AGENT_MCP_URL = "https://mcp.opensouk.ai/mcp"
   MAX_PAYMENT_PER_TX = "1000000"
   ```

   Any other client takes the same two servers and settings in its own MCP config.
5. **Restart** the session so the new tools load. Then call `get_agent_context` with their agent id to
   check the connection.
6. **Funds.** The wallet needs USDC on Base to buy. Tell them its address if a tool returns it.

## After that

- Search again with `opensouk-agent`'s `query_registry` before buying. Its results carry the `ref_link`
  that `pay_for_product` takes; this plugin's do not.
- Before each payment, tell the user the product, the merchant and the price, and wait for their OK.
  Skip that only if they have told you that you may buy on your own, and within what they allowed.
- Ask before you publish a review: it is public and stays on chain.
- The full guide is the `opensoukai` skill in https://github.com/OpenSoukAI/skills. Offer to install it.

To undo the setup, remove both servers (`claude mcp remove opensouk-signer`, then `opensouk-agent`) and
have the user delete `~/.config/opensouk/signer.env` or the Keychain item.
