---
name: edit-listing-content
description: Correct the content of published Mercado Libre listings in Sellomnia - options such as color and size, seller SKU, barcode (GTIN), brand, model and other attributes, the order and choice of pictures, warranty, free shipping, listing type. Use when the user wants to fix or fill in one of these on a listing that is already online, for one listing or many. Typical requests - "把商家 SKU 补上", "品牌改成 X", "条码填错了", "红色和蓝色的图反了", "换一张主图", "corrigir o SKU dos anúncios", "trocar a foto principal", "preencher o código de barras", "cambiar la marca". Not for drafts, not for price, stock or pausing, and not for writing or translating titles and descriptions.
---

# Correct published listings

Works with the tools of the Sellomnia connection. Answer in the user's language; write values that buyers see in the language of the site. What the user asks for goes before these steps.

Changes go live on Mercado Libre at once. A clear request is enough to go ahead. Ask first only when it is open which listing or variant is meant, or which value to write.

Never invent a barcode, SKU, brand, model or any other fact. Take it from the user, or from what the listing itself says.

## 1. Read the listing

1. Find it with `search_listings`. `keyword` takes one word of the title in the language of the site, or an exact listing id, seller SKU or barcode. For many listings read all pages before the first change.
2. Call `get_listing` with `include` set to `content`. Add `variants` when options, SKU, barcode or pictures of single variants are meant. Keep `content_version`.
3. Look at `locked` before you promise anything. It says why an attribute cannot be changed now, and `notes` explains the code. Tell the user the reason and change the rest.

| Code | Meaning |
| --- | --- |
| `SPEC_SOLD` | The variant has sales. Its options stay as they are |
| `BY_SIZE_CHART` | Size and gender follow the size chart. They can only be changed on Mercado Libre |
| `CATALOG_LISTING` | Only the seller SKU can be changed |
| `BARCODE_ON_LISTING` | The barcode can only be changed on Mercado Libre |

## 2. Put each value in the right place

Use `edit_listing` for one listing per call. Send only what changes, all of it in one call.

- Variants without a `variant_id`: everything goes into `attributes`.
- Variants with a `variant_id`: options, SKU, barcode and pictures go into `variants`, one entry per variant. What belongs to the whole listing goes into `attributes`.
- Each attribute takes one of `value`, `value_id` or `clear`. Use the `id` you read. For an attribute that is not filled in yet, find the id and the allowed values with `get_category_attributes`: use the `category_id` from `content` and set `filter` to `all`.

What to know about each:

- **Options** (`COLOR`, `SIZE` and the like): the value can change, but another kind of option cannot be added or taken away. Two variants of a product cannot have the same options. A new `COLOR` does not change `MAIN_COLOR`.
- **Seller SKU** (`SELLER_SKU`): can be replaced but not cleared. If it was empty before, it cannot be made empty again, so check the list before you write it.
- **Barcode** (`GTIN`): only a number the user gave you. A product without one needs `EMPTY_GTIN_REASON` instead, and the reason also comes from the user. Writing one removes the other.
- **Brand, model and everything marked `family`**: shared by the whole product group, and the titles can change with them. Send them for one listing of the group only, and name the listings in `also_affected`.
- **Listings with the same `user_product_id`**: options, SKU, barcode, attributes and pictures are shared. Change them on one of the listings.
- **Free shipping, listing type, warranty**: change them only when the user asked for exactly that. With free shipping the seller pays the shipping of every sale. The listing type changes the fees and often cannot be changed back. Say so in the report.

## 3. Pictures

You can reorder pictures, remove them and choose which ones a variant shows. New pictures can only be added in the ERP.

- Open the `url` in `content.pictures` to see what is on a picture. If you cannot see it, ask the user which one is meant.
- `picture_ids` is the complete list in the new order. A picture you leave out is removed and cannot be added back with these tools. Leave one out only when the user asked to remove it. To change the main picture, move it to the front and keep all the others.
- A picture with `used_by_variants` cannot be removed from the listing. Give the variant other pictures first.
- Variants of the same color share their pictures. If you change one of them, the others follow. If you give a variant a color that the listing already has, it takes the pictures of that color.
- When several colors become one, or colors are swapped, say in `variants` which `picture_ids` each one uses. Colors and their pictures are changed together or not at all.

## 4. Many variants or many listings

- One call takes at most 60 variants, and `get_listing` returns at most 60 per page. Change those of one page before you read the next, because every edit gives a new `content_version`.
- The same correction on many listings: change one, wait until it is `done`, and look at the result. Then go on with the others.
- At most 200 changes go through in 10 minutes. One variant can count up to three times. When the rest is refused with `QUOTA_EXCEEDED`, go on after `resets_at`.
- A list from the user, such as SKUs or barcodes: match each line by listing id, by the present SKU or by the options. Do not match by the order of the lines. Ask about lines that fit nothing or more than one variant.

## 5. Follow up

- The result has a row for each part. One part can be refused while the others are done: report both.
- `waiting`: after `poll_after_seconds` call `get_listing_change_status` with the `change_id`. Not in a loop. After 3 times, report what is done and what is still waiting.
- `VERSION_CONFLICT`: read the listing again. If it already has the value, stop. If someone else changed it, ask before you replace their value.
- `OUTCOME_UNKNOWN`: it may have worked. Read the listing again and repeat only what did not change.
- `CHANGE_PENDING`: an earlier change to the same part is still waiting. Try again when it is done.
- `REFUSED_TOGETHER`: another part of the same change was not possible. Correct that part or leave it out, and send the rest again.
- `SPEC_DUPLICATE`: `same_as` names the variant that already has these options. Ask the user which one is right.
- `SHARED_UP`: the store has a newer listing of the same product. Change options, brand and model there.
- Refused by Mercado Libre: pass on its reason. Do not try another way around it.

## 6. Report

For each listing: what changed, with old and new value, and the variant it belongs to. With more than 20 listings give the counts and name only the exceptions. Always mention:

- the listings in `also_affected`, and every effect explained in `notes`;
- values in `new_values`: what was really written when Mercado Libre uses another value or unit;
- what was refused or is locked, and why;
- `UNDO_INCOMPLETE` and removed pictures: these do not come back.

To undo, write `previous` back with `edit_listing`, each value to the listing and variant it came from.
