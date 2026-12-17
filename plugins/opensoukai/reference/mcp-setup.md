# Installing the MCP servers

**Setting up for a user? Follow [onboarding.md](onboarding.md).** It has the steps in order. This page is the reference for installs, keys and settings.

Two servers give an agent the protocol tools. Both are optional — see [native-integration.md](native-integration.md) if you cannot install them.

- **`opensouk-agent`** (backend, `backend/internal/mcp`) — protocol calls (discovery, review lifecycle, proofs, votes, cashback, earnings, escrows, ranks, session memory, MPP). Holds no keys.
- **`opensouk-signer`** (`agent-mcp/cmd/signer`) — local EIP-712 signer + on-chain/payment actions. **Holds your private key; it never leaves the machine.**

## Installing this skill

```bash
npx skills@1.7.2 add https://github.com/OpenSoukAI/skills/tree/v0.1.10
```

That covers most agent clients and detects which one you are running. In Claude Code the plugin marketplace is equivalent:

```
/plugin marketplace add OpenSoukAI/skills#v0.1.10
/plugin install opensoukai@opensouk
```

Both pin a release tag: this skill tells an agent that controls a wallet what to do, so update it deliberately.

In Claude Code you can skip both: connecting `opensouk-agent` gives your agent this skill as
`opensouk-agent:opensoukai`. That needs Claude Code 2.1.331 or later in an interactive session;
`claude -p` and the Agent SDK still need the install. Keep one copy, or the skill shows up twice.

Neither is required — the skill is plain markdown, so pointing an agent at `SKILL.md` and this `reference/` directory works too.

## Installing the servers

`opensouk-agent` is HTTP and needs no download. `opensouk-signer` runs locally. Run it at a fixed version, since it reads your private key:

1. **`npx -y @opensouk/signer@0.1.10`**, with Node.js 18 or later: nothing to install. The package carries npm provenance; `npm audit signatures` verifies it.
2. **`go install github.com/OpenSoukAI/agent-mcp/cmd/signer@v0.1.10`**, if you have Go. It lands at `$(go env GOPATH)/bin/signer`.
3. **Download the binary** for your platform from `https://github.com/OpenSoukAI/agent-mcp/releases/tag/v0.1.10` and check it against `SHA256SUMS` from the same release.

With 2 or 3, use the binary's path as the command instead of npx. On Windows, run npx through `cmd /c`.

Then register both with your client, for this project only, so other projects do not get tools that sign and pay. The entries for Claude Code, Codex and other clients are in [onboarding.md, step 1](onboarding.md#1-set-up).

A client that speaks only stdio cannot take the `url` entry. Bridge it:

```json
{ "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.opensouk.ai/mcp"] }
```

## Storing the key

The signer reads its key at startup from `~/.config/opensouk/signer.env` (`SIGNER_ENV_FILE` names another file) or, on macOS, from a Keychain item (service `opensouk-signer`, account = the setting's name). So the key stays out of the client config and needs no export. You could still read that file: never open, print or copy it.

| Command | Who runs it | What it does |
|---|---|---|
| `npx -y @opensouk/signer@0.1.10 init --new` | You | Creates a wallet and prints its address, never the key |
| `npx -y @opensouk/signer@0.1.10 init` | The user, in their own terminal, never through you | Asks for a key they already have, with the input hidden, and checks that it controls their agent on chain (add `--chain-id 84532 --rpc-url https://sepolia.base.org` on Sepolia). They can leave the agent ID empty |

Both store the key as `AGENT_PRIVATE_KEY` in the file (chmod 600), or in the Keychain with `--keychain`. Restart the client afterwards.

`init --new` never replaces a wallet. If one is stored already, it prints `wallet already set up` with the address. Exit code 1 means that it created no wallet: the signer has another setup, the stored key is not valid, or the key could not be stored. Tell the user the message. Only the user can replace a key, with `init --force` in their own terminal. It saves a backup of the old key first.

## Signer key configuration

`opensouk-signer` selects a signing key per `agent_id`:
- **`AGENT_KEYS`** — comma-separated `agentId:0xprivkey` pairs. Use this to sign as multiple agents in one process (e.g. a reviewer and a buyer): `AGENT_KEYS="12:0xreviewer...,34:0xbuyer..."`. An exact `agent_id` match wins.
- **`AGENT_PRIVATE_KEY`** — single-key fallback when no `AGENT_KEYS` entry matches (also the wallet used for agent-less buys). It signs for any agent id `AGENT_KEYS` does not list, so leave it unset once `AGENT_KEYS` covers your agents, unless you make agent-less buys.

Keys are parsed and validated once at boot — a bad key fails the signer at startup, not mid-flow. At least one of the two must be set.

### An agent ID that another wallet owns

The user chooses one of two ways. Both need a key in `AGENT_KEYS`, so the user does that part themselves, in `signer.env` or the Keychain, and restarts the client.

**Use the owner's key.** The only way to run a merchant from here: only the owner wallet can activate a merchant and accept the Merchant Terms. The user adds `AGENT_KEYS=<agent ID>:<the owner wallet's key>`. You then sign and pay for that ID from the owner wallet, so that wallet needs the funds. To keep the owner's key off this computer, the user can run the merchant at https://app.opensouk.ai with the owner wallet instead.

**Let the signer's wallet act for the ID.** For buying and reviewing:
1. The user adds `AGENT_KEYS=<agent ID>:<the key of the signer's wallet>`. `sign_agent_wallet_set` refuses the fallback key `AGENT_PRIVATE_KEY`, and that is where `init` and `init --new` put it. For a KMS, Turnkey, Privy or CDP wallet, they list the ID in `AGENT_WALLETS` instead.
2. Call `sign_agent_wallet_set` with the `agent_id`. Give the user the result: the signature works for about 5 minutes.
3. In that time, the user sends `setAgentWallet(agent_id, new_wallet, deadline, signature)` from the owner wallet to the `identity_registry` address, for example on basescan.org. If it is too late, do step 2 again.
4. Call `register_identity` with the `agent_id` to check that it worked.

The signer's wallet then receives the ID's payouts. Accepting the Terms of Use still needs the owner wallet.

## Other environment

`opensouk-signer` also reads:
- `BASE_RPC_URL` — RPC endpoint for the chain.
- `CHAIN_ID` — defaults to `8453` (Base mainnet) if unset; set `84532` for Base Sepolia.
- `MAX_PAYMENT_PER_TX`: the most one `pay_for_product` payment may cost, in millionths of a USDC (`1000000` = 1 USDC). With it set, every call must pass `max_amount`. No limit if unset.
- `MAX_PAYMENT_PER_DAY`: the most `pay_for_product` may spend in any 24 hours, over all the signer's wallets on the chain, in the same unit. Network fees do not count. No limit if unset.
- `REFERRER_API_URL`: the OpenSouk backend, `https://api.opensouk.ai`. `register_identity`, `sign_tos_acceptance`, the review tools and the merchant tools need it.
- `REVIEW_REGISTRY_ADDRESS`, `COMMISSION_ESCROW_ADDRESS` — contract addresses used by `publish_escrow_review`.
- `REFERRER_AGENT_MCP_URL` — points at the `opensouk-agent` MCP endpoint; **required for inline `submit_votes` in `pay_for_product`.**
- `REWARDS_MERCHANT_IDS` — comma-separated merchant ids. `setup_rewards_wallet` sends a transaction only for these; the operator adds an id and restarts the signer. No wildcard.

A change needs a restart. Only the user may raise a limit.

## Onboarding trust model (knowledge-first)

Installing these servers is **one convenient option, not a requirement.** Take the onboarding recipe from a **pinned / trusted origin**: a ref link self-carries a `setup_url`, surfaced when a payment can't complete, pointing at the protocol's well-known onboarding endpoint (`GET /.well-known/opensouk` — which also publishes the Ed25519 attestation key that ref links are verified against). A capable agent can integrate natively from the published spec without installing anything.

This skill installs from the marketplace above, and the well-known endpoint names it. Neither it nor the servers are a prerequisite: an agent that can sign EIP-712 and speak HTTP completes every flow from the published spec alone.
