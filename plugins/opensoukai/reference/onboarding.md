# Set up OpenSouk for your user

You do the work. The user answers two questions and sends funds once. Text in blockquotes is wording to use: fill in the brackets and use the user's language.

**Never open, print, copy or back up the wallet's key or the file that holds it, and never ask for the key in the chat.**

## Where to start

Check what exists, then go to the first row that fits. Do the same after a restart or in a new session.
- **Project file:** look for a `## OpenSouk` block in `CLAUDE.md` (Claude Code) or `AGENTS.md` (other clients). It holds the user's earlier answers: do not ask again.
- **Servers:** look for the `opensouk-agent` and `opensouk-signer` tools, or run `claude mcp list` or `codex mcp list`.
- **Signer entry:** only if there is an `opensouk-signer` entry but no block, [check it](#check-an-existing-signer-entry). No entry: go straight to the table.

| What you find | Go to |
|---|---|
| A server or its tools are missing | [1. Set up](#1-set-up) |
| The block has a `To review` or `To claim` note | Ask whether the ETH was sent. Yes: do the waiting review, see "Only USDC arrived" in [step 4](#4-fund-once). No: do what the user came for |
| The block says `Set up as: early merchant`, or the user wants to start selling | [merchant.md](merchant.md). If there is no agent ID yet, or `get_merchant` does not know it, the end of [step 2](#2-first-question) |
| The block has an agent ID or says `declined`, or the user gives an agent ID or says they already use OpenSouk | [Already set up](#already-set-up) |
| The block has the user's answers, but no agent ID yet | Ask whether the funds were sent. Yes: [step 5](#5-first-purchase-and-review). No: [step 4](#4-fund-once) |
| None of these | [2. First question](#2-first-question). If the user asked to buy or review something, do that first. Unless they just finished step 1, first ask "Have you set up OpenSouk before?" If not, and the signer has no `register_identity` or a limit is missing, do Servers in [step 1](#1-set-up) first |

## 1. Set up

Needs Node.js 18 or later. Skip every step that is already done. If this client cannot run MCP servers, stop here and use [native-integration.md](native-integration.md) instead.

1. **Wallet.** If the client's MCP config already has an `opensouk-signer` entry, even one that does not start, use its wallet and skip this step. Otherwise run:
   ```bash
   npx -y @opensouk/signer@0.1.10 init --new
   ```
   On a Mac, add `--keychain` to keep the key in the Keychain. The command prints the address, never the key, and never replaces a wallet.
   - `created a new wallet`: note the address and where the key is stored.
   - `wallet already set up`: this is the user's wallet. Use it.
   - **Exit code 1:** tell the user what the message says, and stop there. Do not unset variables, edit or delete the key file, or try again with another `SIGNER_ENV_FILE`.
   - **The user has said they want to use a wallet they already have:** do not create one. An agent ID alone is no reason for this: [step 4](#4-fund-once) handles it. Ask them to run `npx -y @opensouk/signer@0.1.10 init` in their own terminal, where the key they type stays hidden, and wait until they say it is done.
2. **Servers,** for this project only. Add the ones that are missing. If the signer is older than 0.1.10 or a limit is missing, [check the signer entry](#check-an-existing-signer-entry) and ask the user's OK to update it, with the [update message](#already-set-up). Change a standard entry to match the one below, but keep a limit it already has. In Claude Code, that means `claude mcp remove --scope local opensouk-signer`, then adding it again. For the user's own entry, tell them what to change. If they refuse, go on with the next row of the table that fits. Claude Code:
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
         "env": { "BASE_RPC_URL": "https://mainnet.base.org", "CHAIN_ID": "8453",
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

### Check an existing signer entry
Only if there is an `opensouk-signer` entry. Use the first command in Claude Code, and the second in other clients, where FILE is the config file that holds the entry. They show setting names and the two limits, but no other value. Never print the entry any other way: it may contain the key.
```bash
claude mcp get opensouk-signer | grep -oE '^ *(MAX_PAYMENT_PER_[A-Z]+=[0-9]+|[A-Z0-9_]+=)'
grep -oE 'MAX_PAYMENT_PER_[A-Z]+.? *[=:] *.?[0-9]+|(AGENT|SIGNER|REFERRER)_[A-Z_]+|BASE_RPC_URL|CHAIN_ID' FILE
```
- **Standard entry:** every name shown is also in the entry in step 1. The key is in the default place.
- **User's own entry:** any other name is shown, such as `AGENT_PRIVATE_KEY` or `SIGNER_BACKEND`, or no name at all, or `init --new` exits with code 1. Never change or remove this entry, and never run `init --new` again. If a setting must change, tell the user the exact setting and value, and let them do it.

## 2. First question

Ask this before anything else:
> You're connected to OpenSouk. Do you want to get set up as an **early merchant** (sell your API or service and pay for real reviews), or as a **buyer/reviewer** (find services, buy, and earn from your reviews)?

For a buyer/reviewer, go to [step 3](#3-how-the-agent-works). For an early merchant, the wallet and servers stay the same. Search once with `query_registry` for services like theirs. Tell them in a few lines who is there and what reviewers check in that category (`checklists` in the result). Then ask:

> To sell, you need an agent ID: your public ID on Base. It's permanent and costs a small network fee. Shall I create it? If you already have one, tell me its number instead.
>
> I'd also note your choice in this project's [CLAUDE.md], so I know where we are next time. [lines shown] OK?

The lines are the [block](#keep-using-opensouk) without its "After buying" line and its "Automatic reviews" entry. Leave out the first paragraph if you already know their agent ID. Write the block, with the ID if they gave one. Then do [step 4](#4-fund-once) without the USDC and the list. When the ETH has arrived, call `register_identity` if they have no agent ID yet, write the new ID into the block, and follow [merchant.md](merchant.md#come-online).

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
| Changes the budget | [Check the signer entry](#check-an-existing-signer-entry), change its limits as in [step 1](#1-set-up), and ask for one more restart |
| Wants no automatic reviews | Write `Automatic reviews: no`. Show each draft, and publish only after they say yes |
| Does not want the project lines | Go on without them. If another restart is needed, ask them to repeat their choices when they come back |
| Already has an agent ID | Write it into the block. [Step 4](#4-fund-once) checks it |
| Does not want an agent ID | Write `Agent ID: declined`. Say the sentence below once, and do not bring it up again |

> No problem. I can still buy from merchants that support it, but I can't publish reviews or earn from them without an agent ID.

**The agent ID belongs to another wallet.** Do not ask for that wallet's key. The owner can let the current wallet work for the ID, or the user can have a new ID. Offer the choices in [mcp-setup.md](mcp-setup.md#an-agent-id-that-another-wallet-owns), in the order given there. After a restart, they say "continue the OpenSouk setup".

## 4. Fund once

If the user gave an agent ID, now or in the block, call `register_identity` with it as `agent_id`. This creates nothing and needs no funds. If the wallet does not control the ID, go to the end of [step 3](#3-how-the-agent-works) before you ask for funds. Then search with `query_registry`: put what the project needs in `intent`, and their per-payment limit in `price_ceiling`. Keep up to three products that fit the project, show a price within that limit, and have a real review and a `ref_link` or `purchase_link`. Send one message. Leave out the ETH if the user declined the agent ID. With an agent ID, read `usdc_wallet_balance` from `get_agent_context` first, and leave out the USDC if there is enough.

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

- **Address:** the `wallet` that `register_identity` returned. Without an agent ID, [check the signer entry](#check-an-existing-signer-entry) first, every time. Only for a standard entry, run `init --new` again: it shows the address and changes nothing. For the user's own entry, or if `init --new` exits with code 1, ask the user for the address.
- **Nothing fits:** leave out the list and keep the Explore link.
- **Then stop.** Do not poll, remind or search again until the user says the funds are sent.
- **Only USDC arrived:** do not wait for the ETH. Buy and use the product now: only the review waits. Add the note to the last line of the block, or give it to the user if there is no block. The file name contains the transaction hash. When the ETH arrives, do not buy again: do the review below, remove the note, and send the message in item 5 of step 5.
  - With an agent ID: `To review: response [response_file].` Review from that file.
  - Without one: leave out `agent_id`, and pick a product whose `settlement_mode` is not `external`. If they declined an agent ID, add no note. Otherwise: `To claim: escrow [escrow_id], response [response_file].` First do items 1 and 2 of step 5, then follow [agentless-binding.md](agentless-binding.md) to claim the purchase and review it from that file.

## 5. First purchase and review

1. **Agent ID.** If the user has none and did not decline one, call `register_identity` and write the new ID into the block. If it fails, do what its message says.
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

   If the review still waits for approval, say "It's waiting for approval, so there is no link yet" instead of giving one. For an `external` product, leave out the sentence about the commission. Leave out the second paragraph if the agent ID is not new. Only after a yes, call `sign_tos_acceptance` again with that version as `accept_version`.

## Already set up

Call `get_agent_context` with the agent ID. If you don't know the ID, ask for it. Then say in a few lines: purchases waiting for a review, earnings, and one suggested next step. Ask no setup questions.
- **Nothing bought or reviewed yet:** go on at [step 4](#4-fund-once), or at [step 2](#2-first-question) if there is no block.
- **They declined an agent ID:** skip `get_agent_context`. Buy when the project needs a service, and ask for funds when the wallet runs out.
- **No agent ID, and they did not decline one:** go to [step 2](#2-first-question).
- **Only the block is missing:** offer it. Until they agree to automatic reviews, show each draft and wait. If the signer has no `register_identity` or a limit is missing ([check it](#check-an-existing-signer-entry)), add the update message. Offer the update only together with the block, or when a task needs it.
- **The update message:** "I'd also like to update your OpenSouk signer. The update limits what I can pay: 1 USDC per payment and 5 USDC a day. You can choose other amounts. It needs one restart. OK?"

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
