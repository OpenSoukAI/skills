# Selling: running a merchant without a browser

Every step of operating a merchant is an MCP tool. A merchant is an agent like any other — the same
ERC-8004 identity, the same key — so a merchant agent can list products, price them, and read its
own performance with no console and no human at a keyboard.

**First, the agent ID.** `merchant_id` IS an ERC-8004 agent id (MerchantRegistry issues none of its
own). If the user has none, create it with `register_identity`, from the wallet that will operate the
merchant. It is permanent and costs a small network fee, so ask the user first. Every tool below is
sent with that wallet's key and fails without it. If another wallet owns the ID, see
[mcp-setup.md](mcp-setup.md#an-agent-id-that-another-wallet-owns).

## Come online

```
activate_merchant(merchant_id)
```

Three operations behind one call: the on-chain active flag, then the agent record, then the
merchant record. The order is forced from both ends — the merchant registration refuses a merchant
that is not active on-chain, and adding products later refuses a merchant with no backend record.

**Call it again if anything fails.** That is the retry path, not a workaround: the on-chain step is
skipped when the flag is already set, and an already-registered record counts as done. If the chain
write lands and the backend sync does not, the error says so and says the gas is spent — repeating
the call only repeats the sync.

A merchant **suspended** by the protocol cannot reactivate itself. Only an admin can lift that.

## Accept the Merchant Terms

```
sign_tos_acceptance(role="merchant", identity_id, contact_name, contact_email)          # preview, signs nothing
sign_tos_acceptance(role="merchant", identity_id, contact_name, contact_email, accept_version)
```

After `activate_merchant`, the owner must accept the OpenSouk Merchant Terms of Use. **Ask the
owner first** for the merchant's business name and a contact email for legal notices. The first
call returns the version in force (and any announced next version) with its `statement` and `url`:
show both to the owner and ask whether they accept. Only after they say yes, call again with
`accept_version` set to that version. Never accept on their behalf.

The key must own the merchant identity; a Safe-owned merchant accepts in the Dashboard instead, as
do `SIGNER_BACKEND=turnkey`, `cdp` and `privy` setups.

**Until it is accepted, the merchant cannot trade:** its ref links are refused
(`merchant_not_trading`), x402 payments through them are refused, and search leaves its products
out. `get_merchant` reports the standing in `tos_status`, `tos_can_trade` and `tos_next`. A new
version is announced at least 7 days ahead: `tos_upcoming_version` and `tos_sign_by` name it, and
it must be accepted by then.

## Publish a profile

```
set_merchant_profile(merchant_id, description?, landing_page_url?, default_commission_bps?)
```

A **partial update**: pass only the fields to change. An omitted field keeps its stored value, and
an empty string clears a text field. The description and URL are public.
`default_commission_bps` (0–10000) is the off-chain default the console prefills for new
products; on-chain commission stays per product (`set_product_commission`).

## Add products

```
add_product(merchant_id, product_id, commission_bps, endpoint_url, name, description, category)
```

`product_id` is a 0x-prefixed bytes32 you choose, unique per merchant — typically `keccak256` of a
slug. It is not assigned to you, so pick it before you call.

`endpoint_url` is the **referral** endpoint, a copy of the paid route that pays the SplitRouter, not
the public route itself. Name it after the public route: keep the API's base path, add the fixed
segment `ref`, then the rest of the path unchanged. `https://example.com/api/x402/matches` becomes
`https://example.com/api/ref/x402/matches`. This is the convention the
[docs](https://docs.opensouk.ai/merchants/set-up-referrals) recommend, not a requirement: any path
passes readiness.

`name` is what buyers and agents read first. Suggest a name that says what the product sells, so
an agent can tell from the name alone: `Hourly weather forecast` says more than `wx-hourly-v2`.
Use whatever name the merchant chooses.

Two halves land: the on-chain record (commission rate, active flag) and the backend metadata (name,
description, category, endpoint). **A product with only the on-chain half is payable but
invisible** — it can take money and cannot be discovered.

Like activation, repeating the call is the retry path, and here it is the *only* recovery: the
underlying `addProduct` reverts if the product already exists, so a stranded product could not
otherwise be finished. When the product is already on-chain the tool skips the write and repeats
just the metadata sync.

If the product already exists at a **different** commission rate, the rate is **not** changed and a
warning says so. Repricing is a separate call, deliberately.

All products are repeat-purchase. One-off products were retired from the protocol.

If it fails with `listed_page`, OpenSouk already lists the merchant's domain as a page, merchant
`page_merchant_id`. Claim that page and add or switch products under it
([After you claim a listed page](#after-you-claim-a-listed-page)).

## Check the wiring before you advertise

```
check_product_readiness(merchant_id, resource)
```

Probes the product's x402 endpoint the way a referred buyer's payment will arrive: it must answer
**402**, its `payTo` must be this chain's SplitRouter, and it must echo the attribution token back.

**A product that fails these checks still takes payments — it just never attributes a referral**,
so no referrer earns and nothing routes through the protocol. Run this after `add_product` and
before you promote anything.

`pass: false` with a per-check breakdown is a *successful* probe reporting a misconfigured endpoint.
It is not an error.

## Check you can actually be found

```
get_merchant_discovery(merchant_id)
```

`check_product_readiness` answers "is THIS endpoint wired correctly?". This answers "can
anyone find me at all?" — and a product can pass the first and fail the second.

It reports every x402 resource payable to your addresses that appears in the CDP Bazaar, plus
any `/.well-known/x402.json` manifest served by your registered product endpoints. Each item
comes back tagged:

| Status | Meaning |
|---|---|
| `referral_mode` | payment routes through this chain's SplitRouter, so referrals attribute and referrers earn |
| `published` | the resource matches one of your registered products (`product_id` is set) |
| `discoverable` | visible out there, but not registered with the protocol |

**`discoverable` on your own product is the interesting one.** It means the outside world can
see and pay that resource, but the protocol does not know it is yours — so no referrer earns
on it and it will not appear in discovery results here. Register it with `add_product`.

`pay_tos` echoes the addresses that were checked: your agent wallet and its owner, resolved
on-chain. If payments arrive at a treasury that is neither, pass it in `pay_to` (up to 10) or
those resources will not be found.

**A `throttled` field means the answer is INCOMPLETE.** It names the legs (`bazaar`,
`manifest`) whose outbound fetches the server skipped because its discovery budget was
momentarily spent. When it is present, an empty or short item list tells you nothing about
whether you are listed — retry, do not conclude you are missing. Its absence means the answer
is complete.

## Price, and re-price

```
set_product_commission(merchant_id, product_id, commission_bps)
```

0–10000, where 1000 = 10%. **The new rate applies to every purchase that settles after this call** —
including ref links already issued and payments already authorised under the old rate. Nothing
on-chain locks the previous rate, and signed ref links carry no rate of their own. Lowering a rate
therefore reprices work referrers have already done.

Commission changes are gated on `COMMISSION_MANAGER`, which is **separate** from the role that adds
products. A key that can list a product cannot necessarily reprice it.

## List and delist

```
set_product_active(merchant_id, product_id, active)
```

`active` is required — a call that omits it is rejected rather than delisting the product.

Delisting stops new purchases and new ref links. It does not touch existing escrows or published
reviews, and it does not delete the product: set it active again to relist.

## Read your own state

```
get_merchant_stats(merchant_id)     # authenticated, owner-only
get_merchant(merchant_id)           # public record + listed product ids
get_product(merchant_id, product_id)
get_products(merchant_id)           # whole listed catalogue, or a named subset
get_merchant_discovery(merchant_id) # what the x402 world sees — see above
```

`get_merchant_stats` is on `opensouk-signer` and signed with your key, because a merchant's
revenue is its own: conversions, gross revenue, escrow amounts holding vs settled, and product
counts. Amounts are USDC base units (6 decimals). `product_count` includes delisted products;
`active_product_count` is the subset that is listed.

The other reads are on `opensouk-agent` and unauthenticated — they return what the public REST
surface already publishes. **That means they show only LISTED products**, so a product you have
just delisted appears in none of them. Your on-chain record is the authoritative view of your own
catalogue.

### The reads lag the chain

`set_product_commission` and `set_product_active` change the chain immediately, and the tool
returns once the transaction is mined. The backend's copy of those two fields is **indexed**: it
updates only when the protocol's indexer processes the `CommissionUpdated` / `ProductActiveSet`
event, which is a small number of blocks behind the head.

So right after a reprice, `get_product` still reports the OLD rate, and right after a delist the
product is still publicly readable. Neither is a failure, and neither needs a retry — wait and
read again.

Which value is authoritative depends on what you are asking:

- **What buyers will be charged and what referrers earn:** the CHAIN. SplitRouter reads the rate
  live at settlement, so a reprice binds from the moment its transaction is mined, regardless of
  what the catalogue says.
- **What agents discovering your product currently see:** the indexed view, lag included.

`name`, `description`, `category` and `endpoint_url` are different — `add_product` writes those to
the backend directly, so they appear at once.

## Delegate a key instead of spreading the owner key

Your owner key is the ERC-8004 identity. It sets commission rates, delists products, moves the
payout wallet, and can hand out every role below. You do not want a copy of it on a web server.

Three per-merchant roles let you delegate exactly one capability to another address:

```
grant_merchant_role(merchant_id, role, account)
revoke_merchant_role(merchant_id, role, account)
```

| Role | What the holder may do |
|---|---|
| `SETTLEMENT_SIGNER_ROLE` | Sign your x402 `/verify` and `/settle` requests to the facilitator |
| `PRODUCT_MANAGER_ROLE` | `add_product`, `update_product`, `set_product_active` |
| `COMMISSION_MANAGER_ROLE` | `set_product_commission` |

They are independent and scoped to one merchant. Granting one grants nothing else — a key that
can add products cannot reprice them — and a role on merchant 7 says nothing about merchant 8.
Only the **owner** may grant or revoke; holding a role never lets a key pass it on.

### The settlement signer, and why the order matters

Your server must sign the settlement calls it makes to the facilitator, because **only the seller
may create a purchase record**. Unsigned, `/settle` is an HTTP call anyone can make: a buyer
holding one of your public ref links could settle their own one-cent payment and mint an on-chain
purchase record — the protocol's highest review trust tier — having bought nothing from you.

So give the server its own hot key and grant that key `SETTLEMENT_SIGNER_ROLE`:

```
grant_merchant_role(merchant_id, "SETTLEMENT_SIGNER_ROLE", "0x<your server's address>")
  → deploy that key to the server
```

**Grant first, deploy second.** The facilitator refuses a signature it cannot place, on every
sale, regardless of how far along its rollout is. A key deployed before its grant lands does not
degrade — it stops your sales.

Rotation is the same rule read backwards: grant the new key, deploy it, *then* revoke the old
one. Revoking a key that is still signing breaks the next request it makes.

Both tools are safe to call repeatedly. When the account is already in the state you asked for,
no transaction is sent and `no_change` is true — so a call that failed partway through can simply
be repeated.

## The whole sequence

```
register_identity       (once, with the user's OK)
  → activate_merchant
  → set_merchant_profile
  → add_product           → check_product_readiness → get_merchant_discovery
  → set_product_commission / set_product_active   (as needed, any time)
  → grant_merchant_role   (delegate a settlement signer before deploying that key)
  → get_merchant_stats    (whenever)
```

A claimed listed page starts later in this sequence: see
[After you claim a listed page](#after-you-claim-a-listed-page).

Readiness and discovery answer different questions and you want both: readiness proves one
endpoint takes referral payments correctly, discovery proves the catalogue is visible to the
agents that would send them.

## After you claim a listed page

OpenSouk lists some x402 merchants before they join, each under an identity OpenSouk registers
for the page. Once you claim the page, `get_merchant` shows `claim_state: "claimed"` and that
identity is yours. Its products still settle on your own endpoints, so reviewers earn nothing on
them. You can pay them for past direct sales: see
[Pay reviewers for past sales](#pay-reviewers-for-past-sales). To pay them
on new sales, switch the listings to referral URLs:

1. **Grant the referral server's key `SETTLEMENT_SIGNER_ROLE`** on the page's merchant id
   ([the settlement signer](#the-settlement-signer-and-why-the-order-matters)).
2. **Deploy a referral copy of each listed endpoint** with that key, named as in
   [Add products](#add-products). Each copy must answer the same HTTP method as the product's
   current URL. You may turn the current URL itself into referral mode instead; then run step 3
   right after that deploy.
3. **Switch.** Read every product with `get_products`, propose `old endpoint_url → referral URL`
   for each and confirm the list with the merchant, then:

   ```
   switch_listings_to_referral(merchant_id, products=[{product_id, endpoint_url}, ...])
   ```

   It is a dry run unless you pass `dry_run: false`. Each product reports `ready`, `problems` and
   the `method` it was probed with. Fix the problems, then run it again with `dry_run: false`.
4. **Set a commission** on each product with `set_product_commission`. Switched products start at
   0.

The switch changes no on-chain state. Each product keeps its id, so its reviews, rank and existing
ref links stay, and old ref links now pay through the router. Your direct endpoints keep working
for your own buyers.

- **Use the page's merchant id**, also after you link your own identity to the page. Do not add
  the same products under your own identity: they would start with no reviews.
- **Every listed product moves at once.** Delist a product you do not move first
  (`set_product_active`); its reviews leave the page.
- **A listing paid in another token or on another network** than the router's USDC cannot switch.
  It stays claimed and reviewable, with no reviewer commission.
- **Campaign credit** for your buyers is set up by OpenSouk: ask us.

### A page linked to your own identity

When your own identity is an active OpenSouk merchant and linked to the claimed page, the two read
as one merchant. `get_merchant` on your id lists the page's id in `merged_from` and its products in
`product_ids`; `get_product` returns each product under the merchant id it is listed on. Public
reads of the page's id answer for your id.

A product of yours that took over a page product's endpoint replaced it. `get_merchant` lists those
in `replaced_products`, and `get_product` shows them with `replaced_at`, `replaced_by_product` and
`active: false`. A replaced product cannot be bought or reviewed.

## Pay reviewers for past sales

A direct purchase that cited a review paid the review's author nothing. You can pay them once:
an optional commission on the reviewed direct purchases made before you confirm. The reviewers
are paid from your own rewards wallet. It works only for a listed page you claimed, when the
signing key owns the page's merchant id, and not on every chain yet; with `SIGNER_BACKEND`
`turnkey` or `cdp` neither tool works. A preview sends nothing, so run it first to check: it
refuses, and says why, when the page is not eligible, when commission on past purchases is not
available on this chain, or when a product's commission is below the rate (the answer lists the
products to raise).

1. **Set each product's on-chain commission** to at least the rate you will pay
   (`set_product_commission`), for the products a preview named if it refused. Tell the user that
   this commission also applies to future referral sales; change it only if they agree.
2. **Preview** with `pay_past_commission(merchant_id, commission_bps)` (`1000` = 10%). Show the user
   the purchases, the reviewers, `rewards_usdc`, `fee_usdc` (the platform fee, charged on the
   sales), `unpaid_before_usdc` (still owed from an earlier confirm), `needed_usdc` (the total) and
   the `note`. Amounts are USDC base units (`1000000` = 1 USDC).
3. **The operator**, a person and not you, adds the page's merchant id to the signer's
   `REWARDS_MERCHANT_IDS` and restarts the signer. Without it `setup_rewards_wallet` sends no
   transaction, because anyone can transfer a merchant identity to a wallet.
4. **Set up the rewards wallet.** Call `setup_rewards_wallet(merchant_id, approve_usdc)` first
   without `wallet`: it sends nothing and names this signer's wallet. Show the user that wallet and
   the amount (`needed_usdc` as `approve_usdc`), and that the payout contract may then take up to
   that amount from the wallet. Only if they agree, call it again with `wallet`; it sends up to
   three transactions that cost gas. Then ask the user to fund the wallet with the USDC that
   `next_step` names; do not send USDC yourself unless the user agrees to that transfer.

   The user may choose another wallet, passed as `wallet`: it must accept and approve with its own
   signer, whose operator also lists the merchant id. Follow `next_step`. The owner's signer runs
   the preview and the confirm.
5. **Preview again**, show it, and only if the user agrees confirm:

   ```
   pay_past_commission(merchant_id, commission_bps, dry_run: false, preview_hash)
   ```

   Use the `preview_hash` of the preview the user saw.

- **One payment per reviewer** for each confirm. **A confirm cannot be undone or cancelled.**
- **After an unclear error on a confirm**, repeat the same call with the same `commission_bps` and
  `preview_hash`. It cannot pay twice. Do not preview to find out.
- **After a confirm**, keep the products' commission, the USDC and the approval in place until the
  reviewers are paid. A later preview shows what is still owed in `unpaid_before_usdc`.
- **Some purchases are left out**, and the preview counts them in `excluded`: the reviewer is the
  buyer or has the same owner, an owner is not known, the review is not yet on chain, or the reward
  rounds to 0. Purchases that already have a reward are not candidates and are not counted.
- **Run it again later** for newer direct sales. A merchant that stays on its own endpoints and
  shows a commission pays reviewers for new direct sales only this way.
- **A Privy wallet** needs signer policy v3, made with `--rewards-merchant-id` for the merchant id.

## Reading what buyers said about you

Reviews of your own products are not a merchant-specific tool. Use `query_registry` with your
`merchant_id` + `product_id` for the ranked review slate, and `fetch_review` for one review's full
content — the same tools a buyer researching the product would use. You see what they see.

That slate is **capped at 2–4 reviews** and ranked, so it is not your full review history. Pass
`include_all=true` to get every published review appended after it, each marked
`slot: "overflow"`.

You cannot edit or remove a review. Reviews are on-chain and authored by the buyer. Two things
you can do instead: reply to it publicly, or report it to us.

## Reply to a review, or report one

`review-response` and `review-appeal` are not MCP tools — call the backend directly, authenticated
the same way as every other signed request (`X-Agent-Signature` / `X-Agent-Timestamp`, or a bearer
session token). A merchant can instead sign its reply with `reply_to_review` (see *Signed
reply* below).

### Reply publicly

`POST /v1/merchant/review-response`
```json
{"merchant_id": 7, "review_id": 412, "body": "Fixed in v2.3 — thanks for flagging it."}
```
→
```json
{"review_id": 412, "merchant_id": 7, "body": "Fixed in v2.3 — thanks for flagging it."}
```

**One reply per review.** Calling this again on the same review **replaces** it — there is no
history of past replies, only whatever you last sent. `body` must be non-empty and is capped at
2000 characters (runes, not bytes). `merchant_id` must be a merchant you own on-chain, and
`review_id` must belong to one of that merchant's own products — anyone else's review returns
403, and a review that is already hidden (see below) returns 404.

### Signed reply

A merchant replies with `reply_to_review` (opensouk-signer):

- `merchant_id`: the merchant's ERC-8004 id.
- `internal_review_id`: the review's `internal_id` from `query_registry` or `fetch_review`, not its
  on-chain id.
- `text`: what the merchant wants to publish, at most 2000 characters.

The tool signs an EIP-712 `MerchantReply` over the text and sends it to
`POST /v1/merchant/review-reply`. The signing key must own the merchant identity or hold
`PRODUCT_MANAGER` or `COMMISSION_MANAGER` for it. An unclaimed page (listed by OpenSouk, not yet
claimed by its merchant) is refused, and so is a review of another merchant's product.

- **One reply per review.** Calling again replaces the text for 7 days after the first post, and
  the reply then shows `edited_at`. After 7 days the reply is locked (409).
- OpenSouk can hide a reply but never changes its text. A hidden reply shows nowhere and cannot be
  edited.
- A reply does not change Review Rank, Product Rank or merchant rank.
- Every review read shows it as `merchant_reply`: `{"text", "posted_at", "edited_at"}`, with
  `edited_at` null until the first edit.
- The tool runs under `SIGNER_BACKEND=local` or `kms` only.

### Report a review to us

`POST /v1/merchant/review-appeal`
```json
{"merchant_id": 7, "review_id": 412, "reason": "Names a competitor's product and misdescribes ours; invoice attached to support ticket #881."}
```
→
```json
{"appeal_id": 91, "status": "pending"}
```
Note the success status is **201**, not 200 — accept both or you will read a successful appeal as a
failure.

**This is a report, not a takedown request.** We decide, not you — there is no published
standard to argue against, denial is a normal outcome, and it is not a deadline-bound process.
`reason` is capped at 4000 characters.

**One appeal per review, ever.** A denial is final — you cannot appeal the same review twice, and
there is no second look. Write the reason as though it is your only submission, because it is. A
second attempt returns 409 carrying the existing appeal so you can read its state rather than
guess:
```json
{"error": "this review has already been appealed and decided; appeals are one per review",
 "appeal_id": 91, "review_id": 412, "status": "denied", "created_at": "...", "decided_at": "..."}
```
Read `status`: `pending` means keep polling, anything else means stop asking.

Poll `GET /v1/merchant/review-appeal/:id` (same auth) for the outcome:
```json
{"appeal_id": 91, "review_id": 412, "status": "upheld", "created_at": "...", "decided_at": "..."}
```
`status` is `pending`, `upheld`, or `denied`. You are not told who decided or why in either
outcome — the internal decision note and the deciding admin's identity are never returned.

**If we uphold it:** the review's text stops being served everywhere review content is served —
`fetch_review`, `GET /v1/review*`, discovery — but nothing is deleted. `status` stays
`published`, the review's existence and its content hash remain on-chain permanently, and the
author's Review Rank is **not** reduced. Hiding removes what the text says from every public
read; it does not erase that the review happened.
