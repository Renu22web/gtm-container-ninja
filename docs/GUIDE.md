# GTM Container Ninja – Complete Guide

GTM Container Ninja gives every tag, trigger and variable in our Google Tag Manager containers a clear, standard name, the same across every brand, without changing what the tracking does.

## Links

| What | Link |
| --- | --- |
| Web page (GTM Container Ninja) | [Open the web page](https://claude.ai/code/artifact/T4cv7tG4prMip4eTLo42ds) (or [`web/index.html`](../web/index.html) in this repo) |
| Skill file (SKILL.md) | [Download the skill](../SKILL.md) |

**To add the skill in Claude:** download the file, attach it in a Claude chat and ask Claude to "save this as a skill". Then confirm on the card that appears.

## 1. Why we created this skill

Our GTM containers grew over many years. Many people and agencies added tags, each naming them their own way. When we audited the brand containers, we found the same problems again and again:

| Problem | What it looked like |
| --- | --- |
| Names don't say what an item does | "Copy of Trigger test", "OT Marketing - Event", "Custom JS 3" |
| The same thing has different names | One brand: "Facebook Pixel - ATC". Another: "FB Add To Cart" |
| Old items never removed | Triggers and variables that nothing uses any more |
| Hidden copies | The same tag set up twice, so it fires twice and doubles the numbers |
| Consent gaps hard to see | A trigger called "OT Marketing" that doesn't actually check cookie consent |
| Agency names in tag names | "Floodlight - Counter - iCrossing - Blog" |

Fixing this by hand means opening hundreds of items one by one, for every brand. It is slow, easy to get wrong, and the next brand ends up named differently anyway.

We built GTM Container Ninja to do this in minutes, the same way every time, for every brand.

## 2. What it is and how it works

GTM Container Ninja is a Claude skill (and a matching web page). You give it a GTM container export; it gives back the same container with clear names, plus a report.

**It only changes names** (and folders, if you ask). It never changes what a tag sends, when it fires, or any code.

How it works, in 5 steps:

1. **Export** the container from GTM (Admin → Export Container → JSON file).
2. **Give the file** to Claude with the skill, or open it in the web page.
3. **The tool reads every item** and works out what it does from its settings: vendor, event, page, consent.
4. **It renames everything** to the standard format and updates every place a name is used.
5. **You get back** a renamed file to import into a test workspace, and an Excel report of every change.

## 3. The naming format

Every name is built from parts joined by " - ". Each part answers one question: who is it for, what kind is it, what does it do.

### Tags: Vendor - Tag type - Action

| Part | Meaning | Example |
| --- | --- | --- |
| Vendor | Who the tag sends data to | Meta, GA4, TikTok, Awin |
| Tag type | What kind of tag it is | cHTML (custom code), Event, Template, Image Pixel |
| Action | What it tracks | AddToCart, Purchase, Base |

Examples: `Meta - cHTML - Add To Cart` · `GA4 - Event - Add To Cart` · `Google Ads - Template - Conversion - 1072666629 - Add To Cart` · `Google - Conversion Linker` · `Awin - Master (journey)` · `Twitter - cHTML - Base` · `CHEQ - Image Pixel - All Pages`

Every word starts with a capital (`Add To Cart`, `Sign Up For Alert`); codes, keys and text in brackets stay as written (`ecom_event`, `(app)`).

Tags never carry a consent ending; consent lives on the trigger.

### Triggers: Vendor - Trigger type - Action - Consent

| Part | Meaning | Example |
| --- | --- | --- |
| Vendor | Added only for the vendor's own trigger (its event, ID, cookie or variable) – generic page/event triggers have none so they can be reused | CHEQ |
| Trigger type | When it fires | PV (page view), CE (custom event), WL (page loaded), DOM, CAE - Click, LINK, EV, CI, YT, TG |
| Action | What it is about, read from the settings: event, sub-event, page condition (value as in the setting), country | ecom_event (add_to_cart), Page Category - Product (US only) |
| Consent | Added only if it really checks consent | MKT (marketing), ANL (analytics), FUNC (functional) |

Examples: `CE - ecom_event (add_to_cart)` · `WL - Page Category - Product` · `Listrak - CAE - Click - Page Path - /account/login - MKT` · `CHEQ - CE - Response (bots)` · `Exclude - CE - TikTok ID Undefined` (a trigger used only to block tags)

Names already set by hand in Myprotein and Lookfantastic are built in: the same set-up in any container gets the same name.

### Variables: Type - What it holds

Examples: `DLV - ecommerce.value` (data layer value) · `COOKIE - _dyid` · `URL - Path` · `CJS - Marketing Cookies Allowed` (custom JavaScript)

## 4. Core features

Each feature below says what it does, how it works, and shows an example.

### 4.1 Smart naming from settings

**What:** names come from what the item actually does, not just its old label.

**How:** the tool reads the tag's code and settings. It finds the vendor (e.g. `fbq(` in the code = Meta), the event it sends, and the trigger it uses. The old name is only used when the settings say nothing.

**Example:** a GA4 tag sending `add_to_cart` → `GA4 - Event - Add To Cart`.

### 4.2 Trigger names read from the settings, hand-set names kept

**What:** a trigger's name says what fires it and what it tests, read from its settings; names the team already set by hand are kept.

**How:** the event name first, then the sub-event (`ecom_event (add_to_cart)`, `custom_event - Sign Up`), one page/click condition with its value exactly as in the setting (`Page Path - /account/login`), the country last (`(US only)`). The old name is only used when the settings say nothing readable. Myprotein and Lookfantastic names are built in, and a re-run keeps names already in the format.

**Example:** `OT Performance - Add to cart` with `{{_event}} = ecom_event` and `{{event_name}} = add_to_cart` → `CE - ecom_event (add_to_cart) - ANL`.

### 4.3 Vendor only on the vendor's own trigger

**What:** a generic trigger (page, event) names no vendor, so every tag can reuse it.

**How:** the vendor goes first only when one vendor's tags use the trigger **and** the trigger itself points to that vendor (its event, ID, cookie or variable). Shared triggers never name a vendor.

**Example:** `CHEQ - CE - Response (bots)` (CHEQ's own event) · `WL - Page Category - Product` (generic, even if only Criteo uses it).

### 4.4 No repeated words

**What:** nothing is said twice in a name.

**Example:** `WL - DY - All pages except PDP - Dynamic Yield` → `Dynamic Yield - WL - All pages except PDP`.

### 4.5 Consent check

**What:** finds triggers that look consent-gated but aren't.

**How:** the consent ending (MKT, ANL, FUNC) is added only if a trigger condition really checks a consent variable. If the old name said "OT Marketing" but no consent check exists, the trigger is highlighted **amber** in the report.

**Example:** `OT - Awin Site Only` with no consent condition → `Awin - WL - Site only`, flagged amber: "add consent condition".

### 4.6 Duplicate finder

**What:** finds items set up exactly the same way.

**How:** if two items would get the same name, the copy is numbered (2), (3) and highlighted **red**, with a note naming the one to keep.

**Example:** `Meta - cHTML - AddToCart (2)` → "Duplicate of Meta - cHTML - AddToCart – re-point, then delete".

**Exactly the same set-up – merged:** when two tags, triggers or variables have exactly the same settings and values (for example two `DLV - basketTotal` variables reading the same dataLayer key), only one is kept. Everything that used the copy now uses the one kept, and the copy is deleted. The one kept is the one live tags use; paused tags are never merged. Switch off with `--no-merge` or the page option.

**Same name, different set-up:** two items that would get the same name but are set up differently are never called duplicates. A word only one of them uses is added – a variable its code reads, or a property it reads. Example: `CJS - Product Page Product Id` (reads the dataLayer) and `CJS - Product Page Product ID - ProdId from URL` (falls back to the URL). For data layer variables the setting that changes the result is added: `DLV - search_term` and `DLV - search_term - Default Empty`. If nothing tells them apart, the copy is numbered and marked "check the name, keep both".

**Paused copies:** paused tags are never deleted or marked as duplicates – they are renamed to the format like everything else. When a paused tag has the same set-up as a live one, the **live** tag keeps the clean name and the paused one gets the same name with " - Paused" (GTM needs unique names). Triggers and variables used only by paused tags are treated the same way, with "Paused" before the consent ending. The trigger's name is never added to a tag name.

**Example:** live `Criteo - cHTML - addToCart` and paused `Criteo - cHTML - addToCart - Paused`; triggers `Criteo - CE - Add To Cart - MKT` and `Criteo - CE - Add to cart - Paused - MKT`.

### 4.7 Clean-up of unused items (optional)

**What:** removes triggers and variables that nothing uses.

**How:** a trigger is kept if any tag uses it (paused tags count) or if a trigger group that is in use contains it. A variable is kept if anything in use refers to it, even through other variables. Tags are never deleted. Every removed item is listed in a **grey** sheet.

**Example:** a trigger that only sits inside the unused group "Copy of Trigger test" → the group and the trigger are both removed. A trigger in that group **and** in a used group stays.

### 4.8 One folder per vendor (optional)

**What:** sorts every item into a folder.

| Folder | What goes in |
| --- | --- |
| Vendor name (Meta, GA4…) | That vendor's tags, and triggers/variables only they use |
| 00 Consent & CMP | Consent tags and consent variables |
| 01 Shared - Multiple Vendors | Triggers/variables used by two or more vendors |
| 02 No Vendor - Helpers | Items with no vendor |

### 4.9 Links never break

**What:** when a variable is renamed, every tag, trigger and variable that uses it is updated too.

**Example:** `{{Custom JS - Marketing Cookies Allowed}}` inside 40 tags becomes `{{CJS - Marketing Cookies Allowed}}` in all 40.

### 4.10 Import check

**What:** makes sure GTM will accept the file.

**How:** it fixes known import errors (such as hidden fields in old Gallery templates) and lists anything a person must check, like a tag pointing to a missing trigger.

### 4.11 Safe to run again

**What:** running it on an already-renamed container changes nothing that's already correct. Only new or non-standard items are renamed, so you can re-run whenever new tags are added.

## 5. Standardising across brands

Our brands run similar set-ups, but not every brand has every tag, and new tags keep arriving. These features keep every brand named the same way.

### 5.1 Brand library

**What:** a shared list of agreed names. The same set-up gets the same name in every brand.

**How:**

1. Rename the brand with the fullest set-up first and approve its names. This becomes the library (`brand_library.json`).
2. Run the next brand with the library. Any item set up the same way gets exactly the library's name. "Same way" is judged from settings (event, code, conditions), so it works even when old names differ.
3. Items the library hasn't seen are named by the normal rules.
4. Each run adds the brand's new items to the library, so the next brand benefits.

**Example:** Dermstore has `Meta - cHTML - AddToCart`. Brand B calls the same tag "FB ATC new". With the library, Brand B's tag becomes `Meta - cHTML - AddToCart` too. In our test, 574 of 607 Brand B names matched Dermstore automatically.

### 5.2 New vendors

**What:** vendors the tool doesn't know still follow the format.

**How:** add them once to a vendor list (`vendors.csv`): the vendor name plus words that identify it in tag names or code. Without the list, the first part of the old name is used as the vendor.

**Example:** list entry `Power Reviews` = "powerreviews, ui.powerreviews.com". A tag called "Reviews widget - PDP" whose code loads ui.powerreviews.com → `Power Reviews - cHTML - Reviews widget - PDP`.

### 5.3 Team rules

**What:** the team can adjust a few settings once for everyone (`naming_rules.json`).

| Setting | Default | Example change |
| --- | --- | --- |
| Tag type labels | cHTML, Image Pixel, Template | Use "HTML" instead of "cHTML" |
| Words never kept | iCrossing | Add another agency name |
| Folder names | 00 Consent & CMP, 01 Shared…, 02 No Vendor… | Rename a folder |

### 5.4 Fix list (names you choose)

**What:** if you don't like a name, set your own. It is kept on every future run.

**How:** add the item to the Fix list (search, the + button, or drag a row), type the new name, then export the list. The skill reads it as an overrides file: `Item, Old name, New name`. Names you set always win over the library and the rules.

**Example:** `Tag, Listrak - cHTML - Signup, Listrak - cHTML - Email Signup` → this tag is always named "Listrak - cHTML - Email Signup", and the library learns it for other brands.

## 6. The web page

The same rules also run in a web page, for people who prefer clicking to chatting. The file stays in your browser; nothing is uploaded. Settings, vendors, team rules and the brand library can be shared with the team on the page.

| Feature | What it does | Example |
| --- | --- | --- |
| Table with Folder column | Old name, new name, vendor, folder for every item | Filter to see only Meta items |
| Details | Click a name to see what it does: conditions, variables, which tags use it | Click a trigger → see the 3 tags that fire on it |
| Select & export | Tick items like in GTM and export only those, with everything they need | Export just the 12 Meta tags and their triggers |
| Find & replace | Change a word in many names at once | Replace "Checkout" with "Basket" everywhere |
| History | Undo / redo every name change | Undo a find & replace |
| Name score | Share of names in the format, before and after | 38% → 97% |
| Compare brands | Load other brands' exports and see what differs | Brand B has no TikTok tags |
| Test after import | A test plan for each journey step | "Add to cart: expect Meta AddToCart, GA4 add_to_cart" |
| Brand library | Save this brand's names; reuse them for the next | "Save this brand's names to the library" |

**Importing a partial export:** when you export only selected items, import them in GTM with **Merge → Overwrite conflicting**. Never use Overwrite for a partial file; it would delete everything not in the file.

## 7. What you get back

| File | What it is for |
| --- | --- |
| Excel summary (.xlsx) | Every old and new name, folder, vendor and action, colour-coded |
| Renamed container (.json) | Import into a GTM test workspace |
| Rename map (.csv) | The same changes as a plain list |
| Brand library (.json) | Agreed names to use for the next brand |

The Excel colour key:

| Colour | Meaning | What to do |
| --- | --- | --- |
| Red | Duplicate of another item | Point anything using it to the original, then delete |
| Amber | Named as consent-gated but has no consent check | Add the consent condition |
| Blue | Named from the old name only | Quick check that the name is right |
| Grey | Removed as unused (clean-up only) | Check the list before importing |

The Excel file also has an **Import check** sheet listing anything GTM might refuse and what was fixed.

## 8. How to use it

### Rename a container

1. In GTM: **Admin → Export Container**, choose the workspace, download the JSON file.
2. In Claude: attach the file and ask, for example, "Rename this container with GTM Container Ninja, use folders and clean up unused items."
3. Also attach any shared files you have: `brand_library.json`, `vendors.csv`, `naming_rules.json`, and the brand's overrides file.
4. Review the Excel report: red, amber and blue rows first.
5. Not happy with a name? Add it to the overrides / Fix list and run again.
6. Keep the new `brand_library.json` for the next brand.

### Test safely

GTM's **Import Container** matches items by **name**. So when you import the renamed file, renamed items show as **Deleted + Added**, even though nothing else changed. To see them as **Modified**, rename them in place with the script below.

**Option A – rename in place (shows "Modified"):**

1. Build the script: `python3 scripts/gen_apps_script.py <original export>.json <renamed file>.json rename.gs --folders`
2. In GTM, create a **new workspace**; note the number after `/workspaces/` in the address bar.
3. script.google.com → New project → paste `rename.gs` → set `WORKSPACE_ID` → Services → add **Tag Manager API**.
4. Run `run` with `DRY_RUN = true` and read the log. Then set `DRY_RUN = false` and run again; repeat if it says "Time limit reached" until "ALL DONE".
5. Renamed items show as **Modified**, removed ones as **Deleted**. Nothing is published.

**Option B – import the renamed file:**

1. In GTM: **Admin → Import Container** → choose the renamed file.
2. Choose **New workspace** and **Overwrite**. The live container is not touched.
3. Renamed items show as **Deleted + Added** (Import matches by name); removed ones as **Deleted**. The end result is the same container with new names.

**Then, for both:**

1. Use **Preview** to walk the journey: home, category, product, add to cart, basket, checkout, purchase. The same tags must fire as before.
2. Publish only after sign-off. GTM keeps the previous version for rollback.

## 9. Benefits, safety and FAQ

### Benefits

- **Faster work:** find the right tag in seconds
- **Fewer mistakes:** clear names make it hard to edit or pause the wrong tag
- **Cleaner data:** duplicate tags that double-count are found
- **Privacy:** consent gaps are made visible
- **One standard:** anyone can work on any brand container
- **Easy audits and handovers:** the Excel report is a ready record

### Safety guarantees

- Only names (and folders, if asked) change. IDs, triggers, settings and code stay the same.
- Nothing is deleted unless clean-up is switched on, and every removed item is listed.
- Duplicates and consent gaps are only reported, never changed automatically.
- Everything is tested in a separate workspace first; rollback is instant.

### FAQ

- **Will our reports or data change?** No. Tags send the same data; only labels change.
- **Does it work on server-side containers?** Yes, browser and server containers.
- **What if we add new tags later?** Run it again. Only new or non-standard items change.
- **Can we use a different name?** Yes, through the Fix list / overrides. It sticks on every run.
- **What about a vendor it doesn't know?** Add it to the vendor list, or it uses the first part of the old name.

## 10. Glossary of short codes

| Code | Means |
| --- | --- |
| cHTML | Custom HTML tag (custom code) |
| Template | Tag or variable built from a GTM template |
| PV | Page view trigger |
| DOM | DOM ready trigger |
| WL | Window loaded (page fully loaded) trigger |
| CE | Custom event trigger |
| CAE - Click / LINK | Click trigger (all elements) / link click trigger |
| EV | Element visibility trigger |
| CI | Consent initialization trigger |
| YT / Scroll / Timer / History Change | YouTube, scroll depth, timer and history change triggers |
| TG | Trigger group |
| Exclude | Trigger used only to block tags |
| MKT / ANL / FUNC | Waits for marketing / analytics / functional cookie consent |
| DLV | Data layer variable |
| CJS | Custom JavaScript variable |
| TPL | Template variable |
| CONST | Constant variable |
| COOKIE | First-party cookie variable |
| URL | URL variable |
| LT / RT | Lookup table / RegEx table variable |
| JSV | JavaScript variable |
| DOM (variable) | DOM element variable |
