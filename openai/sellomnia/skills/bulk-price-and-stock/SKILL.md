---
name: bulk-price-and-stock
description: Change the price or stock of published Mercado Libre listings in Sellomnia, one or hundreds at a time, and pause or reactivate them. Use when the user wants to raise or lower prices, set new prices, restock, set quantities, find listings that are running out, or take listings offline and back online. Typical requests - "全店涨价 5%", "库存低于 5 的补到 50", "把这几个下架", "aumentar os preços em 10%", "repor o estoque", "baja el precio de las fundas". Not for drafts that are not published yet, and not for titles or descriptions.
---

# Change prices and stock in bulk

Works with the tools of the Sellomnia connection. Answer in the user's language. What the user asks for goes before these steps.

Changes go live on Mercado Libre at once. A clear request is enough to go ahead. Ask first only when one of these is open:

- which listings are meant, or which store, when several fit;
- the number: a new price or a difference, a new total or an addition;
- one stock number without a limit, for listings with variants: for each variant, or for all together.

## 1. Read everything first

1. Call `list_stores` for the stores, the decimals of each currency and what is left of today's limits. A second limit is not shown there: 200 changes in 10 minutes, where each variant counts as one. If the job is larger than either, say so before you start; when the rest is refused with `QUOTA_EXCEEDED`, go on after `resets_at`.
2. Call `search_listings` with the user's filter and read all pages before the first change: a changed listing can drop out of the search, and the next page would then skip others. Use `page_size` 100. When a result has `next`, make exactly that call and keep its `page_size` for the pages after it. Compare the number of rows you have with `total` before the first change.
3. Without `keyword` the search finds active listings only. With `keyword` it finds every status, so set `status` to `active`, or to `active_or_sold_out` for restocking. For "running out", set `stock_max`: without a keyword this also finds listings that Mercado Libre paused because they are sold out.
4. When the user means the whole store, search `status` `paused` too. Include those listings, or say in the report how many kept their price or stock.
5. Keep `store_id`, `item_id`, `price`, `quantity`, `user_product_id` and `flags` of each row.

Leave these out and name them in the report:

- for a price change: `price_automation` (Mercado Libre sets the price itself; `new_price` is refused too);
- for a stock change: `full` (the stock is in Mercado Libre's warehouse) and `kit` (its stock follows its parts).

`pending_change` is no reason to leave a listing out. Only a change to the same field can be refused (`CHANGE_PENDING`): try that one again later.

## 2. Prices

- `change_listing_prices` takes one store and at most 100 listings per call. Work store by store.
- Send `price` as `current_price`, not `sale_price`. `price` is the standard price, `sale_price` a running promotion.
- For a percentage set `adjust_percent` once, next to `items`, and let the ERP calculate. For rounding ("ending in ,90"), a target price or different amounts, calculate `new_price` for each listing with the currency's decimals.
- Never apply a percentage twice to the same listing, unless the user asks for another one on top. Before you repeat a call, look at what the first one did. Within 7 days the ERP refuses a second percentage: if the first one belongs to the same job, the listing is done; if the user wants another change, calculate it and send `new_price`.
- Set `allow_large_change` only when the user's own numbers mean a change of more than 50 %. If a result surprises you, ask.

## 3. Stock

- `change_listing_stock` takes new totals, not differences. "Add 20" is the quantity you read plus 20.
- A limit such as "fewer than 5, up to 50" applies to each variant: change only the variants below it. Never lower a stock when the user asked to restock.
- Listings with variants need `variant_id`: call `get_listing`. If the store keeps stock per warehouse, call it with `include` set to `stock` and choose the warehouse; ask if there are several and the user named none.
- Listings with the same `user_product_id` share one stock. Change it once.
- If a listing sold out and was paused by Mercado Libre, new stock usually activates it again. Do not activate it separately.

## 4. Pause and reactivate

Use `change_listing_status`. This is what users mean by taking a listing offline; the ERP calls it 下架 and 重新上架 in Chinese, "pausar" and "reativar" in Portuguese. A listing with stock 0 cannot be activated, and one that Mercado Libre paused as a penalty is not activated here. Closing or deleting listings is only possible in the ERP.

## 5. Follow up

- `waiting`: after `poll_after_seconds` call `get_listing_change_status` with the `change_id`. Not in a loop. Large batches can take several minutes: after 3 times, report what is done and what is still waiting.
- Refused with `VERSION_CONFLICT` (the value has changed) or `OUTCOME_UNKNOWN` (it may have worked): call `refresh_listings`, at most 20 listings per call and 3 calls per store and minute. If the listing already has the wanted value, stop. Otherwise calculate from the value it has now.
- Stock refused with the reason `STOCK_MOVED`: it may have been changed and then sold. Tell the user to check the orders, and ask before you repeat it.
- Refused by Mercado Libre: pass on the reason. Do not try another way around it.

## 6. Report

Start with the counts: changed, already right, still waiting, refused. Up to 20 listings, list each with old and new value. With more, give the range and name only the exceptions. Always mention:

- ended promotions, which do not come back, and other effects from `notes`;
- the listings in `also_affected`, with the reason from `notes`. They changed too, except with `STILL_SELLING`: that one was not paused and keeps selling, so say so and offer to pause it;
- what was left out or refused, and why.

To undo, write the old values from the result or from `list_change_history` back as `new_price` or `new_quantity`. Never undo with the opposite percentage.
