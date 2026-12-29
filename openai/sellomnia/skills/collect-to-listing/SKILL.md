---
name: collect-to-listing
description: Take products from the Sellomnia collect box to Mercado Libre listings - claim them into stores, complete the drafts, publish them. Use when the user wants to list, upload, claim, prepare or publish collected products, or asks which drafts cannot be published yet and why. Typical requests - "把昨天采集的上架到巴西店", "认领到店铺", "哪些草稿还发不了", "publica esses produtos", "anunciar os produtos coletados", "importar os produtos coletados para a loja", "sube estos productos a mi tienda". Not for changing the price or stock of listings that are already published, and not for collecting products from a web page.
---

# From the collect box to a published listing

Works with the tools of the Sellomnia connection. Answer in the user's language. What the user asks for goes before these steps.

Do only the part that was asked for. "Claim" ends after step 3, "prepare" or "get them ready" after step 4. Publish only when the user asked to publish the products, sell them or put them online: a published listing is live at once and cannot be taken back with these tools. "List my collected products" can also mean "show them": then only show them.

## 1. Find the stores and the products

1. Call `list_stores`. Note for each store: site, language, currency, `can_claim`, `can_publish`, the default pricing template, `one_price_per_listing`, `stock_per_warehouse`, and what is left of today's limits.
2. The store: use the one the user named. If only one store can take the products, use it. If several fit, ask which.
3. Call `search_collected_products`. Titles are in the language of the source page, so set `keyword` to one word of that language: English for Amazon US, otherwise Portuguese or Spanish. For "today" or "yesterday" set `collected_from` and `collected_to` in the time zone that `list_stores` returned. When the user means all of them, read every page.

If the job is larger than what is left today, say so and do the part that fits.

## 2. Settle the price before claiming

- The store has a default pricing template, or the user named one: use it.
- No template: ask the user before you claim, because a template can only be chosen when claiming. Without one the draft only gets the converted source price, without fees or margin, and cannot be published until a price is set. Offer the templates from `list_stores` in the store's currency, a fixed price, or a percentage on top of the converted price. If the user only wants to claim, claim and mention it.

Source prices, stock, sizes and specification names are copied by the claim. Correct them with `edit_collected_products` first if the user asked for it. Leave the translation of titles for step 4.

## 3. Claim

- Call `claim_collected_products`. One call takes stores of one site only, at most 50 products, and at most 100 combinations of product and store.
- Several stores of one site: name them all in one claim if the user only wants to claim, or if the stores differ in their default pricing template or in `one_price_per_listing`. Otherwise claim to one store, finish that draft, then use `copy_drafts`: prices are copied too.
- Skipped because a draft exists: look at `existing_draft_ids` with `get_draft_status`. If the draft is published, the product is already listed in this store: tell the user and give the link. Otherwise continue with that draft. If there is only `hidden_draft_count`, the draft belongs to someone else in the company: tell the user. Set `allow_duplicate` only if the user asked for a second copy.
- Preparation runs in the background. Also when the user only wants to claim, wait for `poll_after_seconds` and then call `get_draft_status` with up to 20 drafts, at most 3 times. If some are still being prepared, go on with the others and tell the user.

## 4. Complete each draft

`get_draft_status` lists in `blocking` what is missing. `fix_with` names the `edit_draft` field, often with the allowed values. Put all corrections of one draft into one `edit_draft` call, with the latest `version`.

For drafts that already exist, search the states `todo`, `ready` and `failed` with `search_drafts` (the default is only `todo`), then call `get_draft_status`. If `blocking` is empty but `ready_to_publish` is false, look at `price_set` in `pricing` (false: no price has been set yet, see step 2) and at `store_blocks`.

- **Category**: compare its path with the product. If it fits, set `confirm_category`. If not, find another with `search_categories` and set `category_id`: this clears the attributes and fills them in again, so look at `blocking` again afterwards.
- **Title and description**: in the language of the site, by the rules of the `localize-listing-text` skill.
- **Attributes**: take values from the source title, description and attributes (`get_draft` with the sections `source` and `attributes`).
- **Facts you do not find there**: brand, GTIN, material, warranty, package size, the reason for a missing GTIN. Never guess them. Collect the open questions of all drafts and ask the user once, in one list.
- **Clothes and shoes**: set the attributes first, then choose from `list_size_charts`.
- **Missing pictures** with `fix_with` `picture_ids`: choose from `get_draft` with the section `pictures`.
- **Store block `MODE_CHANGED`**: call `edit_draft` with only `draft_id` and `version`, then look at `blocking` again.
- **`in_erp_only`, the store blocks `REAUTHORIZE` and `RESTRICTED`**, and anything the tools refuse to fix: the user has to do this in the ERP. Say what and for which product.

A draft is finished when `ready_to_publish` is true and its title and description are in the language of the site. `ready_to_publish` does not check the language: look for the warning `DESCRIPTION_NOT_IN_SITE_LANGUAGE`, and compare `title` with `source_title`.

## 5. Publish, if it was asked for

1. Call `publish_drafts` with the finished drafts, at most 20 per call, each with its latest `version`. Do not hold these back because others still miss something. At most 40 go through in 10 minutes; when the rest is refused with `QUOTA_EXCEEDED`, go on after `resets_at`.
2. After `poll_after_seconds` call `get_draft_status`, at most 3 times.
3. Failed: correct the same draft and publish it again. Do not claim or copy it again, that would make a second listing.
4. Result unknown: it may be online. Do not publish it again. Ask `get_draft_status` later; if it stays unknown, the user settles it in the ERP.

## 6. Report

One line per product: title, store, price with currency, and the listing link, or what is still missing. Then, only if it applies:

- pictures that were left out, and warnings about a duplicate or a merge with an existing listing;
- that the stock came from the source page, if the user gave no quantity;
- what the user has to do in the ERP.
