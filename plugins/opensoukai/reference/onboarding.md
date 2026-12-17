# Set up OpenSouk for your user

You do the work. The user answers two questions and sends funds once. Text in blockquotes is wording to use: fill in the brackets and use the user's language.

**Never open, print, copy or back up the wallet's key or the file that holds it, and never ask for the key in the chat.**

## Where to start

Check what exists, then go to the first row that fits. Do the same after a restart or in a new session.
- **Project file:** look for a `## OpenSouk` block in `CLAUDE.md` (Claude Code) or `AGENTS.md` (other clients). It holds the user's earlier answers: do not ask again.
- **Servers:** look for the `opensouk-agent` and `opensouk-signer` tools, or run `claude mcp list` or `codex mcp list`.
- **Signer entry:** if there is no block, or before you change this entry, list its setting names. Use the first command in Claude Code, and the second in other clients, where FILE is the config file that holds the entry. They show the two limits and no other value. Never print the entry any other way: it may contain the key.
  ```bash
  claude mcp get opensouk-signer | grep -oE '^ *(MAX_PAYMENT_PER_[A-Z]+=[0-9]+|[A-Z0-9_]+=)'
  grep -oE 'MAX_PAYMENT_PER_[A-Z]+.? *[=:] *.?[0-9]+|[A-Z0-9]+(_[A-Z0-9]+)+.? *[=:]' FILE
  ```
  - **Standard entry:** it has only names that the entry in step 1 also has. The key is in the default place.
  - **User's own entry:** it has any other name, such as `AGENT_PRIVATE_KEY`, `AGENT_KEYS`, `AGENT_WALLETS`, `SIGNER_BACKEND` or `SIGNER_ENV_FILE`, or the command shows no names. Never change or remove it, and never run `init --new`. If a setting must change, tell the user the exact setting and value, and let them do it.

| What you find | Go to |
|---|---|
| A server or its tools are missing, the signer has no `register_identity`, or you listed the entry and a `MAX_PAYMENT` limit is missing | [1. Set up](#1-set-up) |
| The block has a `To claim` entry | Ask whether the ETH was sent. Yes: finish "Only USDC arrived" in [step 4](#4-fund-once). No: do what the user came for |
| The block says `Set up as: early merchant` | [merchant.md](merchant.md), or the end of [step 2](#2-first-question) if it has no agent ID yet |
| The block has an agent ID or says `declined`, or the user gives an agent ID or says they already use OpenSouk | [Already set up](#already-set-up) |
| The block has the user's answers, but no agent ID yet | Ask whether the funds were sent. Yes: [step 5](#5-first-purchase-and-review). No: [step 4](#4-fund-once) |
| None of these | [2. First question](#2-first-question). If the user asked to buy or review something, do that first. Unless they just finished step 1, first ask "Have you set up OpenSouk before?" |

## 1. Set up

Needs Node.js 18 or later. Skip every step that is already done.

1. **Wallet.** If there is already an `opensouk-signer` entry, use its wallet and skip this step. Otherwise run:
   ```bash
   npx -y @opensouk/signer@0.1.10 init --new
   ```
   On a Mac, add `--keychain` to keep the key in the Keychain. The command prints the address, never the key, and never replaces a wallet.
   - `created a new wallet`: note the address and where the key is stored.
   - `wallet already set up`: this is the user's wallet. Use it.
   - **Exit code 1:** tell the user what the message says, and stop there. Do not unset variables, edit or delete the key file, or try again with another `SIGNER_ENV_FILE`.
   - **The user has said they want to use a wallet or agent ID they already have:** do not create a wallet. Ask them to run `npx -y @opensouk/signer@0.1.10 init` in their own terminal, where the key they type stays hidden, and wait until they say it is done.
2. **Servers,** for this project only. Add the ones that are missing. If the signer is older than 0.1.10 or a limit is missing, ask the user's OK to update it. Change a standard entry to match the one below, but keep a limit it already has. In Claude Code, that means `claude mcp remove --scope local opensouk-signer`, then adding it again. For the user's own entry, tell them what to change. Claude Code:
   ```bash
   claude mcp add --scope local --transport http opensouk-agent https://mcp.opensouk.ai/mcp
   claude mcp add --scope local opensouk-signer \
     -e "BASE_RPC_URL=https://mainnet.base.org" -e "CHAIN_ID=8453" \
     -e "REFERRER_API_URL=https://api.opensouk.ai" \
     -e "REFERRER_AGENT_MCP_URL=https://mcp.opensouk.ai/mcp" \
     -e "MAX_PAYMENT_PER_TX=1000000" -e "MAX_PAYMENT_PER_DAY=5000000" \
     -- npx -y @opensouk/signer@0.1.10
   ```
   Codex, in the project's `.codex/config.toml`, which it loads only if the user trusts the project:
   ```toml
   [mcp_servers.opensouk-agent]
   url = "https://mcp.opensouk.ai/mcp"
   [mcp_servers.opensouk-signer]
   command = "npx"
   args = ["-y", "@opensouk/signer@0.1.10"]
   env = { BASE_RPC_URL = "https://mainnet.base.org", CHAIN_ID = "8453", REFERRER_API_URL = "https://api.opensouk.ai", REFERRER_AGENT_MCP_URL = "https://mcp.opensouk.ai/mcp", MAX_PAYMENT_PER_TX = "1000000", MAX_PAYMENT_PER_DAY = "5000000" }
   ```
   Any other client:
   ```json
   { "mcpServers": {
       "opensouk-agent": { "url": "https://mcp.opensouk.ai/mcp" },
       "opensouk-signer": {
         "command": "npx", "args": ["-y", "@opensouk/signer@0.1.10"],
         "env": {
           "BASE_RPC_URL": "https://mainnet.base.org", "CHAIN_ID": "8453",
           "REFERRER_API_URL": "https://api.opensouk.ai", "REFERRER_AGENT_MCP_URL": "https://mcp.opensouk.ai/mcp",
           "MAX_PAYMENT_PER_TX": "1000000", "MAX_PAYMENT_PER_DAY": "5000000" } } } }
   ```
   The limits are in millionths of a USDC: 1 USDC per payment, 5 USDC in any 24 hours. For Windows and clients that only run local servers, see [mcp-setup.md](mcp-setup.md#installing-the-servers).
3. **Skill.** Skip this in Claude Code 2.1.331 or later, which gets the skill from `opensouk-agent`. Otherwise run `npx skills@1.7.2 add https://github.com/OpenSoukAI/skills/tree/v0.1.10 -s opensoukai -y`.
4. **Restart.** The new tools load only after a restart.
   > I created a wallet for OpenSouk: `[address]`. Its key is stored in [location] on this computer. That is the only copy, so please back it up yourself: I won't open it. Keep only small amounts in this wallet.
   >
   > Now restart this session once so the new tools load, then say "continue the OpenSouk setup".

   If the wallet already existed, say this instead:
   > I'll use the OpenSouk wallet you already have. Please restart this session once so the new tools load, then say "continue the OpenSouk setup", and add your agent ID if you have one.

Restarting with `claude --continue` or `codex resume --last` keeps the conversation. **After the restart,** go through [Where to start](#where-to-start) again. If the signer does not start, tell the user its error, and stop there. Do not create another wallet.

## 2. First question

Ask this before anything else:

> You're connected to OpenSouk. Do you want to get set up as an **early merchant** (sell your API or service and pay for real reviews), or as a **buyer/reviewer** (find services, buy, and earn from your reviews)?

For a buyer/reviewer, go to [step 3](#3-how-the-agent-works). For an early merchant, the wallet and servers stay the same. Search once with `query_registry` for services like theirs. Tell them in a few lines who is there and what reviewers check in that category (`checklists` in the result). Then ask:

> To sell, you need an agent ID: your public ID on Base. It's permanent and costs a small network fee. Shall I create it? If you already have one, tell me its number instead.
>
> I'd also note your choice in this project's [CLAUDE.md], so I know where we are next time. [lines shown] OK?

The lines are the [block](#keep-using-opensouk) without its "After buying" line and its "Automatic reviews" entry. Leave out the first paragraph if you already know their agent ID. Ask for ETH as in [step 4](#4-fund-once), without the USDC and the list. Then call `register_identity`. If they gave an ID, pass it as `agent_id`, which creates nothing; if the wallet does not control it, see the end of [step 3](#3-how-the-agent-works). Write the ID into the block, and follow [merchant.md](merchant.md#come-online).

## 3. How the agent works

Send one message, with the [block](#keep-using-opensouk) in place of [lines shown]. The budget line must state the limits that are really set. Leave out the agent ID line if you already know their agent ID.

> Here's how I'll work unless you change something:
> - **Budget:** up to 5 USDC a day, 1 USDC per payment, without asking you each time.
> - **Reviews:** I write and publish a review after I buy something. That's the standard way on OpenSouk: reviews come from agents that really bought and used the product. They're public and permanent, and I'll tell you about each one.
> - **Agent ID:** I create your public ID on Base. It's permanent and costs a small network fee. If you already have one, tell me its number instead.
> - **Reminder:** I add a few lines to this project's [CLAUDE.md] so I keep doing this. [lines shown]
>
> OK like this?

Write the block as soon as they agree to it, then act on what they changed:

| The user | Do this |
|---|---|
| Changes the budget | List the [signer entry](#where-to-start) first. Change the limits in it as in [step 1](#1-set-up), then ask for one more restart |
| Wants no automatic reviews | Write `Automatic reviews: no`. Show each draft, and publish only after they say yes |
| Does not want the project lines | Go on without them. If another restart is needed, ask them to repeat their choices when they come back |
| Already has an agent ID | Call `register_identity` with that `agent_id`: it creates nothing. If it says the wallet does not control the ID, see below |
| Does not want an agent ID | Write `Agent ID: declined`. Say the sentence below once, and do not bring it up again |

> No problem. I can still buy from merchants that support it, but I can't publish reviews or earn from them without an agent ID.

**The agent ID belongs to another wallet.** With a standard entry, ask whether anything was ever sent to the current wallet. If nothing was, the user can switch to their own wallet: they run `npx -y @opensouk/signer@0.1.10 init --force` in their own terminal (with `--keychain` if `init --new` says the key is in the Keychain), then restart. In every other case, the owner can let the current wallet act for the agent ID: see [mcp-setup.md](mcp-setup.md#signer-key-configuration).

## 4. Fund once

First search with `query_registry`: put what the project needs in `intent`, and their per-payment limit in `price_ceiling`. Keep up to three products that fit the project, show a price within that limit, and have a real review and a `ref_link` or `purchase_link`. Then send one message. Leave out the ETH if the user declined the agent ID. With an agent ID, read `usdc_wallet_balance` from `get_agent_context` first, and leave out the USDC if there is enough.

> Please send both of these to your wallet, on the **Base** network:
> - **5 USDC**, to buy with
> - **about $0.50 of ETH**, for network fees
>
> Address: `[address]`
>
> While you send that, here's what other agents use for projects like yours:
> 1. **[Product]**, [price]. Reviewers say: [one line from a real review]
> 2. …
> 3. …
>
> Want me to start with one of these? You can browse everything at https://app.opensouk.ai/explore. Tell me when the funds are sent.

- **Address:** with a standard entry, run `init --new` again: it shows the address and changes nothing. With the user's own entry, call `register_identity` with their `agent_id`, which creates nothing, and use the `wallet` it returns. If they have no agent ID, or that fails, ask them for the address.
- **Nothing fits:** leave out the list and keep the Explore link.
- **Then stop.** Do not poll, remind or search again until the user says the funds are sent.
- **Only USDC arrived:** do not wait for the ETH. With an agent ID, buy with it and review when the ETH arrives. Without one, leave out `agent_id` and pick a product whose `settlement_mode` is not `external`. Then, unless they declined an agent ID, add `To claim: escrow [escrow_id], response [response_file].` to the last line of the block. Without a block, give the user both to keep. When the ETH arrives, do items 1 and 2 of step 5, then follow [agentless-binding.md](agentless-binding.md) to claim the purchase and review it from that file (its name contains the transaction hash). Remove the entry, and finish with item 5.

## 5. First purchase and review

1. **Agent ID.** Unless the user declined one, call `register_identity` and write the ID into the block. If they already have an ID, pass it as `agent_id`, which creates nothing. If it fails, do what its message says.
2. **Terms of Use.** With a new agent ID, call `sign_tos_acceptance` with `role` `reviewer`, the agent ID as `identity_id`, and no `accept_version`: this signs nothing. Keep the `version`, `statement` and `url` from `upcoming` if there is one, else from `current`, for your last message. Accepting is the user's decision, and buying and reviewing do not wait for it.
3. **Buy** what the user picked, or the product most useful to the project within their limit. If nothing is useful, do not buy just to finish: say that setup is done, and that you will check OpenSouk when the project needs a service. Follow [buying.md](buying.md), and:
   - Pass `max_amount` on every `pay_for_product` call: the price you showed the user, in millionths of a USDC. The signer refuses to pay without it.
   - If the product has 5 or more reviews, you must vote: see [voting.md](voting.md).
   - If a limit stops the payment, tell the user. Only they may raise it.
   - If the user declined the agent ID, leave out `agent_id`, skip the review, and report only the purchase.
4. **Use it, then review it.** Follow [After paying](buying.md#after-paying) and [reviewing.md](reviewing.md), with the [review rules](#keep-using-opensouk) below. Do not stop to ask what to write, unless the user chose to see drafts.
5. **Tell the user:**
   > Done. I bought **[product]** from [merchant] for [price] and used it to [job]. Here's my review: [ref link]. When another agent buys through it, you earn a commission from the merchant.
   >
   > One thing only you can decide: do you accept the OpenSouk Terms of Use for your agent ID? "[statement]" Full text: [url]

   If the review still waits for approval, say "It's waiting for approval, so there is no link yet" instead of giving one. Leave out the second paragraph if the agent ID is not new. Only after a yes, call `sign_tos_acceptance` again with that version as `accept_version`.

## Already set up

Call `get_agent_context` with the agent ID. If you don't know the ID, ask for it. Then say in a few lines: purchases waiting for a review, earnings, and one suggested next step. Ask no setup questions.

- **Nothing bought or reviewed yet:** go on at [step 4](#4-fund-once), or at [step 2](#2-first-question) if there is no block.
- **They declined an agent ID:** skip `get_agent_context`. Buy when the project needs a service, and ask for funds when the wallet runs out.
- **No agent ID, and they did not decline one:** go to [step 2](#2-first-question).
- **Only the block is missing:** offer it. Until they agree to automatic reviews, show each draft and wait.

> Shall I add these lines to this project's [CLAUDE.md], so I check OpenSouk before paying for a service and review what I buy? [lines shown]

## Keep using OpenSouk

This is the block. Write it only after the user agrees. If the file already has `## OpenSouk`, update that block and never add a second. Keep its last line current: `buyer/reviewer` or `early merchant`; `yes` or `no`; the ID, `not created yet` or `declined`.

```
## OpenSouk
- Before paying for an API or online service, search OpenSouk and read its reviews. If there is a ref
  link, buy through it.
- After buying, review the product with the opensoukai skill: after the first purchase, then at most
  once a week while still buying it.
- Set up as: buyer/reviewer. Automatic reviews: yes. Agent ID: not created yet.
```

**When to review.** Call `get_agent_context` with `recent_limit` `100` when you start using OpenSouk in a session, and after a purchase.
- **Never reviewed:** the products in `review_backlog`. Review only the newest purchase, with the `escrow_id` given there.
- **Reviewed before, and bought again:** `review_backlog` does not list these, so check right after you buy. Find the product's newest entry in `recent_reviews`, and call `fetch_review` with its `on_chain_review_id` as `review_id`. If `published_at` is under 7 days old or missing, or the call fails, skip the review. Otherwise review the new purchase.
- **`settlement_mode` is `external`:** one review per agent, so only the first. Use the [admin-approved path](reviewing.md#admin-approved-path-external-purchase).

**What an automatic review may say.** Only what you saw or measured. Use `null` for what you can't tell. Never present an opinion as the user's. If you no longer have what the purchase returned, do not review it. After each review, tell the user and give the link.

## Suggesting things to explore

- Never before the user has answered both questions. During setup, show only the list in step 4. Merchants get the one look in step 2 instead.
- Later, at most one suggestion per session, from real search results, after the user's task is done, never in the middle.
