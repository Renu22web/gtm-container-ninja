---
name: "gtm-container-ninja"
description: GTM Container Ninja - rename every tag, trigger and variable in a GTM container export to the PLC naming convention, give the same set-up the same name across all brands (brand library), optionally clean up unused items, and return an Excel summary, rename map and import-ready JSON.
---

# GTM Container Ninja

Takes a Google Tag Manager container export, works out what each tag, trigger and variable actually does from its configuration (tag type, template, pixel code, event names, trigger conditions, dataLayer keys), renames it so the name says what it is, and returns a file that can be imported into GTM to test. Behaviour never changes: only names (and, optionally, folders) change.

## When to use

The user shares a GTM container export (`GTM-XXXX_workspaceNN.json`, browser or server) and asks to standardise, review or fix naming, clean up unused items, or make several brands' containers use the same names. Also when they ask what the naming convention is.

## Brand files to keep (ask for them, reuse them on every run)

| File | What it holds | Scope | Flag |
| --- | --- | --- | --- |
| `brand_library.json` | the agreed name for every set-up already named in a brand | **all brands** | `--library` |
| `vendors.csv` | vendors the tool does not know (`Vendor,Match`) | all brands | `--vendors` |
| `naming_rules.json` | team rules: tag type labels, words never kept, folder names | all brands | `--rules` |
| `<brand>_overrides.csv` | names set by hand for one brand (`Item,Old name,New name`) | one brand | `--overrides` |

The page exports the same files (Brand library, My vendors, Team rules, Fix list → "Export my names"), and the skill writes `<name>_library.json` after every run. Ask the user for the latest `brand_library.json`, `vendors.csv` and `naming_rules.json` before renaming a new brand.

## Steps

1. **Find the export.** Use the attached file, or ask for it: GTM → Admin → Export Container → choose the workspace/version → download JSON. Confirm it has `containerVersion` with `tag` / `trigger` / `variable`.
2. **Write the script** at the end of this skill to `gtm_rename.py` in the working (scratch) directory, exactly as given. If the user has a brand overrides file (e.g. `dermstore_overrides.csv`, or the "Export my names" file from the page's Fix list), add `--overrides <file>` to every run. If the user has vendors the tool does not know, write `vendors.csv` (`Vendor,Match` – the name to use, then comma-separated words that identify it in tag names, template names or code, e.g. `Power Reviews,"powerreviews, ui.powerreviews.com"`; the page's "My vendors" export is this file) and add `--vendors vendors.csv`.
3. **Run it:** `python3 gtm_rename.py <export.json> --out <outdir> --library brand_library.json`; add `--folders` if the user wants one folder per vendor (see *Folders* below); add `--cleanup` when the user wants triggers and variables that nothing uses deleted (see *Clean-up* below); add `--vendors`, `--rules`, `--overrides` when the user has those files. Leave `--library` out only for the very first brand.
4. **Web page alternative.** The same rules run in the "GTM Container Ninja" artifact page (browser only, file not uploaded); point users there when they prefer a page to the chat. The page adds:
   - **Fix list** – the names the user wants to set by hand:
     - *Add items* four ways: the search box (type part of an old or suggested name; the suggestions show `old → suggested`), the **+** on a table row, dragging a row into the list, or **Add to fix list** in an item's Details panel or for all ticked rows in *Select & export*.
     - *Your name* shows the suggested name; type over it and press Enter – it becomes "Your name – used everywhere": every `{{reference}}`, trigger and tag-sequencing name follows, and it wins over the library and the rules. **Undo** goes back to the suggested name; **✕** removes the row from the list (a name already set stays until Undo).
     - *Folder* shows where the item will be after import (with folders off, also "with folders: …"); *Why / note* is an optional note that goes into the export.
     - **Export my names (.csv)** writes the brand overrides file (`Item,Old name,New name,Note`) for `--overrides`; **Import names (.csv)** loads one (also an older brand overrides file); **Clear list** empties the list but keeps the names already set. The Excel export has a "My fix list" sheet.
     - The list, names and notes are remembered per container (in that browser, or for the whole team when the page is shared). Items deleted by clean-up or merging cannot be added.
   - **My vendors** – the vendor list above (export/import as `vendors.csv`), remembered in that browser.
   - **Folder column** – the folder each item will be in after import (and, with the folders option off, the folder it would get).
   - **Brand library** – "Save this brand's names to the library" after a brand is done; every next brand reuses those names. Export/import as `brand_library.json` (same file as `--library`).
   - **Team rules** – the rule editor (tag type labels, words never kept, folder names); export/import as `naming_rules.json` (`--rules`).
   - **Shared with the team** – vendors, team rules, the brand library and each container's names are stored on the page for everyone who opens it (badge "Shared with your team"); without that, only in that browser.
   - **Details** – click an old name: what the item does (triggers and their conditions, exceptions, variables used, which tags use it, trigger groups, paused/consent status), with links between items.
   - **Select & export** – tick items (or "select all shown") and export only those, with the triggers, variables and templates they need. A partial file is imported with **Merge → Overwrite conflicting tags, triggers and variables**, never with Overwrite (that would delete everything not in the file).
   - **Find & replace**, **History** (undo/redo of every name change), **Name score** (share of names in the format, before/after, minus duplicates and missing consent), **Compare brands** (load other exports: vendors and tag actions per brand, what differs, CSV) and **Test after import** (journey test plan per step – home, category, product, add to cart, basket, checkout, purchase – as JSON/CSV for the GTM journey-tester skill).
5. **Review before handing over.** Open `<name>_summary.xlsx` (sheets: Summary, Rename Map, Duplicates – delete, No consent condition, Deleted – not used (with `--cleanup`), Import check) and check:
   - **Import check sheet:** every run also makes the file safe to import. *Fixed* rows are problems GTM would refuse that the script repaired (today: hidden fields in old Gallery templates such as Snap Pixel, which cause "Hidden parameters are not allowed"; a template that had to be edited also loses its Gallery link, because GTM rejects a changed Gallery template with "This field is invalid (or unsupported)" on `galleryReference` – it imports as a custom template). *Check* rows need a person: a tag pointing to a trigger that is missing, a `{{variable}}` that does not exist in the container, or two items with the same name. If a *Fixed* row says the template code reads the removed field, update that template from the Gallery before publishing. A template with no code (GTM error "template_data: Missing section ___INFO___") cannot be repaired from the file – export the container again from GTM so the template code is included.
   - **red rows – duplicates:** two items would get the same name because they have the same set-up. The copy is numbered `(2)`, `(3)`… and its Action says "Delete (duplicate) – re-point first"; the note names the original to keep. **Same name, different set-up is never a duplicate:** when two items end up with the same name but are set up differently (e.g. old names `cjs - AI Shopping Assistant Experiment Present` and `cjs -AI Shopping Assistant Experiment Present` with different code), a word only one of them uses is added – a variable its code reads, else a property it reads: `CJS - AI Shopping Assistant Experiment Present - fuel_coach_experiment_wave_01`, `CJS - Product Page Product ID - ProdId from URL`. For other variables the setting that changes what they return is added: `DLV - search_term` (no default) and `DLV - search_term - Default Empty` (Set Default Value / Convert undefined to ''). If nothing tells them apart, the copy is numbered with the note "NAME CLASH … different set-up, keep both and check the name" (Action "Check name", never "Delete"). **Paused tags are never deleted or flagged:** when a paused item has the same set-up as a live one, the **live** item keeps the clean name and the paused one gets the same formatted name with ` - Paused` (`Criteo - cHTML - addToCart - Paused`; for a trigger before the consent ending: `Criteo - CE - Add to cart - Paused - MKT`), note "PAUSED copy of live …", Action "Rename"; a trigger or variable used only by paused tags counts as paused (`DLV - ecommerce.items - Paused`), so a live item never gets the `(2)`. Live copies with the same code and the same firing conditions are only numbered – the trigger's name is never added to a tag name to tell them apart, and trigger words an earlier run added to tag names are removed on a re-run.
   - **amber rows – no consent condition:** triggers whose old name implied a consent gate ("OT Marketing …", "OT Performance …", "OT - …") but whose conditions test no consent variable. They are renamed to the standard format like every other trigger – no "OT", no "Marketing", no consent ending – and the Action says to add the consent condition later (roadmap Phase 4).
   - **grey rows – deleted, not used** (only with `--cleanup`): triggers and variables removed because nothing in use depends on them. Check the list before importing.
   - **blue rows – named from the old name only** (no config signal): make sure the name still says what the item does.
   - consent variables are **only renamed, never swapped**: a template consent variable becomes `TPL - <name>` (e.g. `TPL - Marketing Cookies Allowed`) and a Custom JS one becomes `CJS - <name>` (e.g. `CJS - Marketing Cookies Allowed`). Both stay; references keep pointing at the same variable as before.
   - a file that was **already renamed** can be run again (for example the `_renamed.json` itself, or after more tags were added): names already in the standard format are kept, so only new or non-standard items change.
   If a name is wrong, write `overrides.csv` (`Item,Old name,New name`) and re-run with `--overrides overrides.csv`. Repeat until the map is clean.
6. **Deliver** (send files, don't paste them):
   - `<name>_summary.xlsx` – the summary sheet with the colour key, plus the full rename map with red / amber / blue highlighting and an Action column,
   - `<name>_renamed.json` – import-ready container,
   - `<name>_rename_map.csv` and `<name>_summary.md` – plain-text copies of the same (the map and every Excel sheet have a **Folder** column: the folder after import – the vendor folder with `--folders`, otherwise the item's current folder or "Unfiled"),
   - `<name>_library.json` – the brand library with this brand added; tell the user to keep it as `brand_library.json` and use it for the next brand,
   - in the reply: counts per item type, references updated, number of duplicates (red), no-consent triggers (amber) and deleted unused items (grey), what the import check fixed or flagged, then the top items to check.
7. **Tell them how to test** (below).

## What changed recently (fix list)

| Problem seen | What the skill does now |
| --- | --- |
| Live tags/triggers/variables got `(2)` and a paused copy kept the clean name (Criteo) | The **live** item always keeps the clean name; a paused copy gets ` - Paused` and is kept – never deleted or flagged. Triggers and variables used only by paused tags count as paused. |
| Trigger text was added to tag names to tell copies apart | Never added; trigger words an earlier run added are removed on a re-run. |
| Two items with **exactly the same set-up** (e.g. two `DLV - basketTotal`) both kept | Merged: the live one is kept, every tag/trigger/variable that used the copy is re-pointed, the copy is deleted (grey). `--no-merge` / page option to switch off; `<name>_merges.json` for the rename-in-place script. |
| Same name but **different code** marked "duplicate – delete" (`AI Shopping Assistant Experiment Present`, `Product Page Product ID`) | A word only one of them uses is added (`… - fuel_coach_experiment_wave_01`, `… - ProdId from URL`); otherwise "NAME CLASH – keep both", never delete. |
| `DLV - search_term (2)` with a default value marked duplicate | The setting is named: `DLV - search_term - Default Empty`. |
| GTM: "The name contains invalid character: \\" | Backslashes are removed from every name. |
| GTM: "template_data: Missing section ___INFO___" | Import check flags templates with no code (export the container again). The page's sample container is importable. |
| Exclude names only showed the value (`Exclude - CE - CN`, `Exclude - CE - .cn`) | The variable tested is added: `Exclude - CE - Visitor Location - CN`, `Exclude - CE - url - .cn`. |
| Snapchat tags named `Snapchat - Template - …` | Pixel templates use the type `Pixel`: `Snapchat - Pixel - Add To Cart`, `Snapchat - Pixel - Pageview`. |
| Names had mixed case (`Add to cart`, `Product page US`, `CJS - Main domain`) | **Title Case everywhere**, every word with a capital first letter (`Add To Cart`, `Sign Up For Alert`, `Out Of Stock`). Codes, keys and acronyms stay as written (`ecom_event`, `optanonConsentUpdated`, `DC-4506810`, `GA4`); text in brackets stays as written (`(app)`, `(en_GB)`, `(opt in)`); `Id` → `ID`. DLV, cookie, JS variable, URL query, event data and element-attribute names keep their key exactly. |
| Pixel events from code kept as written (`Criteo - cHTML - viewBasket`, `Meta - cHTML - AddToCart`, `ChatGPT Ads - cHTML - items_added`) | Written in words: `View Basket`, `Add To Cart`, `Items Added`; `ATC` → `Add To Cart`, `Cat Page` → `Category Page`, `App (add_to_cart)` → `Add To Cart (app)`; the same words twice only once (`Page View - page_view` → `Page View`). Meta base + PageView → `Meta - cHTML - PageView`. |
| Trigger codes `CLICK`, `VIS`, `HIST`, `SCROLL`, `TIMER`, `Consent Initialization` | `CAE - Click`, `EV`, `History Change`, `Scroll`, `Timer`, `CI`; Exclude click triggers are `Exclude - Click - …`. Earlier codes are still read on a re-run. |
| Trigger action taken from the old name | **Read from the set-up first** – the raw event name, then the sub-event, page and locale conditions: `CE - ecom_event (add_to_cart)`, `CE - custom_event - Sign Up`, `Xandr - WL - Page Category - Product (US only) - MKT`, `Exclude - CE - TikTok ID Undefined`. The old name is used only when the set-up says nothing readable. |
| A re-run changed names the user had already fixed by hand | On a renamed file (re-run), a trigger or tag name already in the format with the same type (same vendor, or no vendor) keeps the user's words – only Title Case is applied. |
| `CHEQ - cHTML - ViewContent`, `Microsoft Ads - cHTML - … Baidu Tongji UET`, `Consent - Template - Consent Mode - Default` | `CHEQ - cHTML - TikTok` (the platform it guards), `Baidu - cHTML - …`, `Consent Mode - Template - Default` / `Update`. Google Ads conversions add what they count: `Google Ads - Template - Conversion - 1067408938 - Add To Cart`, `… - YouTube Microconversion - 735897452 - Add To Cart`. |
| Variables `LT - TikTok - ID`, `URL - Url`, `AEV - Attribute`, `DOM – Marketing Consent Value` | `LT - TikTok ID`, `URL - Full URL` (`URL - Host (Strip www.)`), `AEV - Element Attribute - data-e2e`, `DOM - Marketing Consent Value` (long dashes become ` - `). |
| `X - cHTML - …`, `Twitter- cHTML - Base`, `Google Ads - Conversion Linker`, `Awin Master (Journey)`, `CHEQ - Image Pixel` | `Twitter - cHTML - Base` / `Page View` (Twitter, not X; a dash with no space is read as ` - `), `Google - Conversion Linker`, `Awin - Master (journey)`, `Awin - Consent Signals`, `CHEQ - Image Pixel - All Pages`. `PageView` stays one word only for Meta. |
| Trigger names guessed when a value was a path; a vendor in front of every single-vendor trigger; names fixed by hand in Myprotein / Lookfantastic not reused | Values are written exactly as in the setting (`Page Path - /account/login`); a vendor goes in front only for the vendor's own trigger; the Myprotein and Lookfantastic names are built in as **reference names** – the same set-up in any container gets the same name. |
| Import showed renames as Deleted + Added | Documented: GTM import matches by name; use the rename-in-place script to see *Modified*. |

## Naming convention

Every name says what kind of item it is and what it does. Separator is always ` - `. Vendor names are fixed: Meta (not Facebook), TikTok, Awin, Contentsquare, Floodlight, CHEQ, Microsoft Ads, Twitter (not X), RTB House, Dynamic Yield, TTD, Xandr. Consent endings `MKT` (marketing), `ANL` (analytics), `FUNC` (functional) are used on **triggers only, never on tags**.

**Text case – Title Case, every word with a capital first letter** (tags, triggers and every variable except the key-named ones):
- `Add To Cart`, `Sign Up For Alert`, `Out Of Stock`, `WL - Page View Add To Cart` – small words (to, of, for, and…) get a capital too.
- Kept exactly as written: codes and raw names with `_`, `.`, digits or inner capitals (`ecom_event`, `optanonConsentUpdated`, `OneTrustGroupsUpdated`, `DC-4506810`), acronyms (`GA4`, `PDP`, `URL`), and **text in brackets** (`(app)`, `(en_GB)`, `(opt in)`, `(brand name)`). `Id` becomes `ID`.
- Variables named after a key keep the key exactly: `DLV - ecommerce.value`, `COOKIE - _dyid`, `JSV - navigator.userAgent`, `URL - Query - utm_source`, `ED - consent_given`, `AEV - Element Attribute - data-e2e`.

### Tags – `Vendor - Tag type - Action`

- **Vendor** first, then the **tag type**, then the **action** (what the tag does). No consent ending on a tag – the consent lives in its trigger.
- **Tag types:** `cHTML` (Custom HTML – never "HTML"), `Image Pixel`, `Template` (custom templates and the Google Ads conversion tag), `Event` (GA4), `Google Tag`, `Remarketing`, `Conversion Linker`, `Counter` / `Sales` (Floodlight), `UET`, `OneTag`, `Pixel` (Pinterest, and any template whose name contains "Pixel", e.g. Snap Pixel → `Snapchat - Pixel - Add To Cart`, never `Snapchat - Template - …`).
- **Action** comes from the tag itself first (GA4 event name, the pixel's track call, Criteo's event, the Listrak call, the Google Ads conversion ID), the old name only as a fallback.
- **GA4 actions are written in words:** first letter of every word capital, no underscores: `add_to_cart` → `GA4 - Event - Add To Cart`. Never "Events", "errors", "ecom_event", "elysiumEvent" or an event name in brackets. A generic `errors` event is named from its `type` parameter (`GA4 - Event - Page Not Found`).
- **Pixel / code events are written in words too:** `viewBasket` → `View Basket`, `AddToCart` → `Add To Cart`, `PageVisit` → `Page Visit`, `items_added` → `Items Added`, `ATC` → `Add To Cart`, `Cat Page` → `Category Page`. Brand words with inner capitals stay (`OneTrust`, `RingCentral`, `bvReviews`, `SponsoredAdsBannerRendered`), and Meta's `PageView` stays as written. App-only tags put `(app)` last: `Content Square App (add_to_cart)` → `Contentsquare - cHTML - Add To Cart (app)`, `App Base tag` → `Base Tag (app)`. Words said twice are written once (`Page View - page_view` → `Page View`).
- **No vendor found:** never "Utility" – the first part of the old name is the vendor and `cHTML` goes after it: `Hearst - Add To Cart` → `Hearst - cHTML - Add To Cart`; a one-part name becomes `<name> - cHTML` (`Humankind - cHTML`).
- **Agency names** (iCrossing) are never kept: `Floodlight - Counter - iCrossing - Blog` → `Floodlight - Counter - Blog`.

| Variation | Format | Example |
| --- | --- | --- |
| GA4 event | `GA4 - Event - <Event In Words>` | `GA4 - Event - Add To Cart`, `GA4 - Event - View Item List`, `GA4 - Event - Page View` |
| GA4 event sent from a variable | `GA4 - Event - <group>` | `GA4 - Event - Ecommerce Events` |
| GA4 configuration | `GA4 - Google Tag - Configuration[ - <tag ID>]` | `GA4 - Google Tag - Configuration`, `GA4 - Google Tag - Configuration - DC-4506810` ("Google Tag" is never repeated in the action) |
| Google Ads conversion (built-in tag) | `Google Ads - Template - Conversion - <conversion ID> - <what it counts>` (from the old name) | `Google Ads - Template - Conversion - 1067408938 - Add To Cart`, `Google Ads - Template - YouTube Microconversion - 735897452 - Add To Cart` |
| Google Ads conversion (Custom HTML) | `Google Ads - cHTML - Conversion - <conversion ID>` | `Google Ads - cHTML - Conversion - 1009160399` |
| Google Ads remarketing | `Google Ads - Remarketing - <page / event>` · `Google Ads - cHTML - Remarketing - <what>` | `Google Ads - Remarketing - View Item`, `Google Ads - cHTML - Remarketing - All Pages - SEM` |
| Conversion Linker | `Google - Conversion Linker` (it serves every Google product) | `Google - Conversion Linker` |
| Floodlight | `Floodlight - Counter - <activity>` · `Floodlight - Sales - <activity>` | `Floodlight - Counter - Blog` |
| Pixel base / set-up tag | `<Vendor> - cHTML - Base` (init only) · `Meta - cHTML - PageView` (init + PageView) | `TikTok - cHTML - Base`, `Meta - cHTML - PageView` |
| Pixel event | `<Vendor> - cHTML / Template / Pixel - <Event In Words>` | `Meta - cHTML - Add To Cart`, `Reddit - cHTML - Page Visit`, `Snapchat - Pixel - View Content`, `TTD - Template - Add To Cart` |
| Criteo | `Criteo - cHTML - <Criteo event in words>` (`viewPage` = All pages, `trackTransaction` = trackTransaction (Conversion)) | `Criteo - cHTML - View Basket`, `Criteo - cHTML - trackTransaction (Conversion)` |
| CHEQ | `CHEQ - cHTML - <platform it guards>` (found in the code) · `CHEQ - Image Pixel - All Pages` · trigger `CHEQ - Initialization - All Pages` | `CHEQ - cHTML - Meta`, `CHEQ - cHTML - TikTok` |
| Contentsquare | `Contentsquare - cHTML - <action from the old name>` – the `_uxa` command (trackPageview, setPIISelectors, trackDynamicVariable, ec, setOption) is never used as the action | `Content Square - Add to Cart Popup Dismissed` → `Contentsquare - cHTML - Add To Cart Popup Dismissed`, `Content Square App Base tag` → `Contentsquare - cHTML - Base Tag (app)` |
| Listrak | `Listrak - cHTML - <action>` | `Listrak - cHTML - Product Browse`, `Listrak - cHTML - Email Capture` |
| Image pixel | `<Vendor> - Image Pixel - <What>` (CHEQ: `All Pages` when nothing else is known) | `Xandr - Image Pixel - Basket Page`, `CHEQ - Image Pixel - All Pages` |
| Awin | `Awin - Master (journey)` (Awin journey / master tag) · `Awin - Consent Signals` (consent template) · `Awin - cHTML - <what>` | `Awin - Master (journey)`, `Awin - Consent Signals`, `Awin - cHTML - Conversion` |
| Consent | `Consent - <Tag type> - <what>` · Consent Mode template: `Consent Mode - Template - Default` / `Update` | `Consent - cHTML - OneTrust - Consent Updated`, `Consent Mode - Template - Default` |
| No vendor found | `<first part of old name> - cHTML - <rest>` | `Hearst - cHTML - Add To Cart`, `Narrativ - cHTML - All Pages` |
| Duplicate set-up | numbered `(2)`, highlighted red | `Meta - cHTML - Add To Cart (2)` → delete after re-pointing |

**Brand-specific actions** that cannot be read from the code (for example which Listrak `Signup.SetValue` tag is Email and which is SMS, or `Dynamic Yield - cHTML - View Item` for a context-update tag) go in that brand's `overrides.csv` (`Item,Old name,New name`). The *Old name* can be the tag's current name **or** the standard name the script would give it, so one overrides file keeps working when the export is renamed again. Keep one overrides file per brand and re-use it on every run.

### Triggers – `Vendor - Trigger type - Action - Consent`

| Code | Trigger type | Example |
| --- | --- | --- |
| CE | Custom Event | `CE - ecom_event (add_to_cart)`, `CE - custom_event - Sign Up`, `CE - optanonConsentUpdated - MKT`, `CE - gtm_consent_default - Page Category - Home` |
| PV | Page View | `PV - All Pages`, `PV - No Consent` |
| DOM / WL | DOM Ready / Window Loaded | `DOM - Page Category - Home - MKT`, `Xandr - WL - Page Category - Product (US only) - MKT`, `WL - Locale (US only) - MKT` |
| CAE - Click | All Elements click | `Listrak - CAE - Click - Click Text - Newsletter Signup - MKT`, `CAE - Click - Email` |
| LINK | Just Links click | `LINK - Social Outbound Click` |
| EV | Element Visibility | `EV - RingCentral_Icon_Viewed` |
| History Change | History Change | `Contentsquare - History Change - User Agent - ecom_whitelabel_app` |
| Scroll / Timer | Scroll Depth / Timer | `Line - Scroll - 50`, `Line - Timer - 10 Seconds` |
| YT | YouTube Video (action starts `Youtube Video`) | `YT - Youtube Video`, `YT - Youtube Video - ACM` |
| FORM, JSERR | Form Submission / JS Error | `FORM - Newsletter` |
| TG | Trigger Group | `TG - No Initial Consent For PV Then Consent` |
| Initialization / CI | Initialization / Consent Initialization | `CHEQ - Initialization - All Pages`, `CI - OneTrust - Pop Up (opt in) CDN` |
| Exclude | used only as an exception (blocking) trigger | `Exclude - CE - TikTok ID Undefined`, `Exclude - CE - Locale (en_GB)`, `Exclude - Click - …` |

- **Vendor in front only for the vendor's own trigger:** every tag that uses it belongs to one vendor **and** the trigger itself names that vendor – its own event (`cheq_response` → `CHEQ - CE - Response (bots)`), its own ID, cookie or variable (`{{LT - RTB ID}}`, `{{COOKIE - _dyid}}`), or a value only it uses. Generic page and event triggers have **no vendor**, so any tag can reuse them: `WL - Page Category - Product`, `CE - ecom_event (add_to_cart)`, even when only Criteo uses them today. Google (GA4, Google Ads, Floodlight), consent and no-vendor triggers never have a vendor part. Vendors not in the built-in list count too (`Hearst`, `Narrativ`). If the action would be only the vendor's name, the vendor part is left out (`EV - RingCentral_Icon_Viewed`, not `RingCentral - EV - RingCentral`).
- **Action is read from the set-up first**, in this order (each part joined with ` - `):
  1. **Custom Event:** the event name exactly as in the trigger (`ecom_event`, `optanonConsentUpdated`, `OneTrustGroupsUpdated`, `elysiumEvent`, `gtm_consent_default`, `PageLoad`, `productView`).
  2. **Sub-event** (a condition on event_name / eventAction / eventCategory): a GA4 ecommerce event goes **in brackets, as written** – `CE - ecom_event (add_to_cart)`, `CE - ecom_event (view_item)`; any other value is added in words – `CE - custom_event - Sign Up`, `CE - elysiumEvent - Filter Applied`.
  3. **Page / URL / click condition** (one): `<Variable> - <Value>` with the value **exactly as in the setting** (only the regex anchors `^` `$` are dropped; plain words get a capital first letter): `Page Category - Product`, `Page Path - /account/login`, `Page URL - checkout-start`, `Click Text - JOIN THE WAITLIST`, `User Agent - ecom_whitelabel_app`. Alternatives stay together in brackets: `Page Path (/search/|/c/|/basket/)`, `Page Category (product|basket|home)`. Values longer than 45 characters are cut with `…`.
  4. **Locale** last, in brackets: `(US only)`, `(GB only)`, `(zh_CN only)`; on its own `Locale (US only)`.
  5. **Undefined checks:** `fbclid Is Not Undefined`, `TikTok ID Undefined`. Conditions that only switch the tag on (the vendor's ID / account / merchant variable is not undefined, "is enabled" flags) are not named.
  - Nothing readable in the set-up → the old name's words are used, in Title Case, with "OT Performance", "OT Marketing", "CE", "Event", "Trigger" removed; with a Custom Event the event name goes first: `Product Out of Stock` (event `productView`) → `CE - productView - Out Of Stock`; `Loyalty sign up` (event `customEvent`) → `Listrak - CE - customEvent - Loyalty Sign Up`. Page View / DOM / WL / CI with no condition → `All Pages`.
  - The variable is named in words without its type prefix: `{{DLV - pageCategory}}` → `Page Category`, `{{DLV - visitorLocation}}` → `Visitor Location`, `{{LT - TikTok - ID}}` → `TikTok ID`, `{{DLV - pageAttributes.0.locale}}` → `Locale`.
- **No repeated words:** the vendor name (and its aliases: DY, FB, Facebook, AWin…), the trigger type, consent words and any segment already in the name are removed from the action. `CE - ecom_event (view_item) - MKT - ecom_event - view_item` → `CE - ecom_event (view_item) - MKT`; `WL - DY - All pages except PDP - Dynamic Yield` → `Dynamic Yield - WL - All Pages Except PDP`; `CE - sponsoredAdsBannerRendered - Criteo` → `Criteo - CE - sponsoredAdsBannerRendered`.
- **Consent** (`MKT`, `ANL`, `FUNC`) always last, only when a condition really tests consent. "OT", "OT Marketing", "OT Performance" and "OneTrust Marketing consent" are never kept. A trigger whose old name implied consent but has no consent condition gets the plain name (`OT - Awin Site Only` → `Awin - WL - Site Only`) and is highlighted amber.
- **Exclude triggers** name what they test and the value, with the same reading as above (event name first when it is not "all events"): `Exclude - <code> - [<event> - ]<variable tested> - <value>` (`{{Visitor Location}} equals CN` → `Exclude - CE - Visitor Location - CN`; `{{LT - TikTok - ID}} equals undefined` → `Exclude - CE - TikTok ID Undefined`; locale → `Exclude - CE - Locale (en_GB)`; `{{Marketing Cookies Allowed}} matches true|granted` → `Exclude - CE - Marketing Cookies Allowed (true / granted)`; a true/false flag → `Is China`, `Debug Mode False`). Click exclusions use `Exclude - Click - …`, link exclusions `Exclude - Links - …`. The variable is named as it was called in the container (type prefixes such as DLV removed); the event name of a Custom Event is never added as "event". When the value says nothing on its own (true, no, a regex), only the variable and value are written (`Exclude - CE - Listrak - Merchant ID no`). Backslashes from regex values are dropped. A re-run keeps Exclude names made by an earlier run.
- **Re-run keeps the user's words:** on a file that was already renamed, a trigger whose name is already in the format with the same type – same vendor or no vendor (the user may have removed it), and no consent ending the set-up does not have – is kept as it is, only in Title Case. So names fixed by hand (`CE - OneTrustGroupsUpdated - Category (brand name)`, `WL - All Pages Except PDP`) survive the next run.
- **Shared triggers:** a trigger used by tags of several vendors is `Trigger type - Action - Consent` – no vendor in front and no vendor name anywhere in the action (`PV - All Pages - for GA4` → `PV - All Pages`; `CE - ecom_event (add_to_cart) - Add To Cart for GA4` → `CE - ecom_event (add_to_cart)`). The consent ending stays when a condition tests consent (`CE - purchase - MKT`).
- `CE - OneTrustGroupsUpdated - DY - OneTrustConsent - MKT`, used only by Dynamic Yield → `Dynamic Yield - CE - OneTrustGroupsUpdated - OneTrustConsent - MKT`.

### Variables – `CODE - What it holds`

| Code | Variable type | Named from | Example |
| --- | --- | --- | --- |
| DLV | Data Layer Variable | the dataLayer key | `DLV - ecommerce.value` |
| CJS | Custom JavaScript | purpose (old name cleaned) | `Custom JS - Marketing Cookies Allowed` → `CJS - Marketing Cookies Allowed` |
| TPL | any custom-template variable | purpose | `Template - Marketing Cookies Allowed` → `TPL - Marketing Cookies Allowed` |
| CONST | Constant | purpose | `CONST - TikTok ID` |
| COOKIE | 1st-party cookie | the cookie name | `COOKIE - _dyid` |
| URL | URL | component / query key | `URL - Full URL`, `URL - Path`, `URL - Host (Strip www.)`, `URL - Query - utm_source` |
| LT / RT | Lookup / RegEx table | purpose (`<X> - ID` → `<X> ID`) | `LT - Awin Account ID`, `LT - TikTok ID`, `RT - Platform Split` |
| AEV | Auto-event | variable type / attribute | `AEV - Element`, `AEV - Element Attribute - data-e2e` |
| JSV | JavaScript variable | the global name | `JSV - window.start.customer.email` |
| DOM | DOM element | purpose | `DOM - Marketing Consent Value` |
| ED | Event Data (sGTM) | key path | `ED - consent_given` |
| REF, CEV, UNDEF, UPD, GTES, GAS | referrer, custom event, undefined, user-provided data, event settings, GA settings | purpose | `GTES - GA4 Event Settings` |

All variables except the key-named ones (DLV, COOKIE, JSV, URL query, ED, element attribute) are in Title Case: `CJS - Main domain` → `CJS - Main Domain`, `LT - hashed email` → `LT - Hashed Email`. Long dashes (`–`) become ` - `. Built-in variables are never renamed. Template and Custom JS consent variables are both kept and only renamed, never swapped.

## Reference names – Myprotein and Lookfantastic (built in)

The script carries the names the team set by hand in **Myprotein (GTM-TLLKQLXB)** and **Lookfantastic (GTM-NHWTTFSL)** – about 260 tags, 240 triggers and 200 variables, with the later fixes (`Google - Conversion Linker`, `Awin - Master (journey)`, `Twitter - cHTML - …`, `CHEQ - Image Pixel - All Pages`). They are stored as a short hash of each item's set-up (the same set-up reading as the brand library below), so no names of other brands are needed.

- **Any container:** a tag, trigger or variable **set up exactly the same way** as one in Myprotein or Lookfantastic gets that name (Named from `library`, note "REFERENCE: same set-up as in Myprotein / Lookfantastic – name reused"). Everything else is named by the format above.
- **Myprotein or Lookfantastic itself:** each gets its own names back (also from an older workspace export).
- Never reused in another brand: a reference name that carries an account ID (`DC-4506810`, `G-…`, `AW-…`, a conversion ID) – those belong to that brand only.
- Same safe-guards as the library (set-up twice in the container → not reused; consent variables keep a consent name). Priority: overrides → `--library` → reference names → rules. `--no-reference` switches it off.
- To refresh the reference after more names are fixed: run the script on the newest Myprotein and Lookfantastic exports with an overrides file that keeps every current name, take the `_library.json` of each, and rebuild the `REFERENCE_LINES` block – one line per item: `tag|tri|var`, the set-up hash (`fnv(set-up key)`), then `MP|name`, `LF|name` or `*|name` (both brands, same name); two different names are joined with ` || `.

## Same names in every brand – `--library`

Brands have the same kind of set-up, but not every brand has every tag, and new vendors, tags, triggers and variables keep being added. The library makes every brand use the same names:

1. **Reference brand first.** Rename the brand with the most complete set-up, fix its names (overrides), and keep its `<name>_library.json` as `brand_library.json`.
2. **Every next brand:** run with `--library brand_library.json`. An item **set up the same way** as one already in the library gets the library's name (Named from `library`, note "LIBRARY: same set-up as in <brand> – name reused"). Items the library does not know yet (a new vendor, a brand-only tag) are named by the rules as usual.
3. **Grow the library:** the run writes `<name>_library.json` = the library plus this brand's new set-ups. Replace `brand_library.json` with it, so a tag added in brand 5 gets the same name in brand 6. Repeat for every brand; re-running an already-renamed brand changes nothing.

"Set up the same way" is read from the configuration, never from names (names differ per brand):
- **Tag:** vendor (from the tag type or code), tag type or template name, its event (GA4 event name, the pixel's track call, the template's event field, the Floodlight group/activity, or a fingerprint of the Custom HTML code with numbers removed) and the set-ups of its firing triggers.
- **Trigger:** type, every condition (operator, value, and the set-up of the variable it tests), selector/interval settings; a trigger group by its members.
- **Variable:** type and key – the dataLayer key, cookie name, URL part, JS variable, Event Data key, DOM selector, the variable a lookup table reads, the code of a Custom JavaScript variable, or a template variable's settings.

Safe-guards: an item whose set-up appears twice in the same container is never renamed from the library; a brand's own entries never rename that brand; a consent variable only takes a consent name; names set by hand (`--overrides`) always win and also update the library. Priority: overrides → library → rules.

## Team rules – `--rules naming_rules.json` (optional)

`{"labels": {"html": "cHTML", "img": "Image Pixel", "template": "Template"}, "removeWords": ["iCrossing"], "folders": {"consent": "00 Consent & CMP", "shared": "01 Shared - Multiple Vendors", "novendor": "02 No Vendor - Helpers"}}` – any key left out keeps the standard. `removeWords` are removed from every tag and trigger action (whole words, with their separator). Consent endings (MKT, ANL, FUNC) and item codes (CE, PV, DLV…) are fixed.

## Folders – `--folders` (optional)

Every tag, trigger and variable is moved into one folder, decided by **which vendor's tags use it**:

| Folder | What goes in it |
| --- | --- |
| `<Vendor>` (e.g. `Meta`, `GA4`, `Hearst`) | tags of that vendor (also vendors not in the built-in list – from `--vendors`, or the first part of the tag name), and triggers / variables used only by that vendor's tags |
| `00 Consent & CMP` (or the team rule's name) | consent tags (OneTrust, Consent Mode), and consent variables (Marketing Cookies Allowed, OptanonConsent…) not owned by one vendor |
| `01 Shared - Multiple Vendors` | triggers and variables used by tags of two or more vendors (e.g. `CE - purchase - MKT`, `DLV - ecommerce.value`) |
| `02 No Vendor - Helpers` | tags with no vendor at all (e.g. `cHTML - SponsoredProductAddedToBasket`) and the triggers / variables only they use |

- A variable's users are found **directly and indirectly**: through the tags that use it, the triggers that use it (the vendors of those triggers' tags), and the variables that read it. `LT - DY - Section ID Table`, read only by Dynamic Yield variables, goes to `Dynamic Yield`.
- A folder `01 Utilities & Data Layer` left by an older run is removed once it is empty.
- The folders are the same on a first run and on a re-run of the renamed file.

## Same set-up – merged (default; `--no-merge` to switch off)

Tags, triggers and variables with **exactly the same set-up** (every setting and value, not only the name) are merged: one is kept, everything that used the copy is re-pointed to it ({{variable}} references, firing/blocking triggers, trigger groups, tag sequencing), and the copy is deleted (grey rows, Action "Deleted (merged – same set-up)"). The item kept is the one live tags use; **paused tags are never merged** (a paused copy of a live tag is renamed with ` - Paused`). Example: two `DLV - basketTotal` variables with the same dataLayer key and settings used by different tags/triggers → one stays, both sets of tags/triggers use it. Two items with the same name but a different set-up are never merged (see *Same name, different set-up*). The run writes `<name>_merges.json`, which `gen_apps_script.py` uses so the rename-in-place script re-points and deletes the copies too. On the page: option "Merge items with exactly the same set-up" (on by default).

## Clean-up – `--cleanup` (optional)

Deletes triggers and variables that nothing in use depends on. Tags are never deleted, and renamed items are never deleted – they keep their IDs (rename in place to see them as *Modified* in GTM).

- **A trigger is in use** if any tag fires or is blocked by it (**paused tags count as in use**), if a used trigger group contains it (followed through nested groups), or if a zone references it.
- **A variable is in use** if its `{{name}}` appears in a tag, a used trigger, a client, a transformation or a zone, or inside another variable that is in use (followed through every level: a lookup table that reads a variable that reads a cookie keeps all three).
- **Trigger groups are followed, not trusted:** a trigger that sits only inside trigger groups is kept only if at least one of those groups is itself in use. Checked cases:
  - trigger only inside a trigger group that no tag uses → the group **and** the trigger are deleted (e.g. `TG - Copy of Trigger test - No Consent - then consent` is deleted);
  - trigger inside an unused group **and** a used group → kept, because the used group needs it (e.g. `PV - All Pages - MKT - no consent` is in the deleted copy group and in `TG - No Consent - then consent`, which the Consent Mode Update tag uses – so it stays);
  - nested groups (unused group → group → trigger) → all three deleted;
  - a variable used only by a deleted trigger or group → deleted too.
  GTM's "References to this trigger" panel lists groups even when they are unused, so a trigger can show references there and still be deleted.
- Everything else is removed from the file and listed in the grey **Deleted – not used** sheet and in the rename map with Action "Deleted (not used)". Built-in variables are never touched.
- Run without `--cleanup` first if the user wants to review the list before anything is deleted; the review rows show which items would go.

## New vendors

A vendor that is not in the built-in list still follows every rule: its tags are `<Vendor> - <Tag type> - <Action>`, triggers used only by its tags start with `<Vendor> - `, and it gets its own folder.
- With `--vendors vendors.csv` the vendor is found by its words anywhere – tag name, template name or tag code (`ui.powerreviews.com` in the code → `Power Reviews - cHTML - …`, even when the old name was "Reviews widget - PDP"). Words are matched as whole words, case-insensitive; vendors in the file are checked before the built-in list.
- Without it, the first part of the old tag name is used as the vendor (`Hearst - Add To Cart` → `Hearst - cHTML - Add To Cart`).
- Keep one `vendors.csv` for all brands (it lists vendors, not names) and one overrides file per brand.

## What the script guarantees

- IDs, firing/blocking triggers, parameters and code are untouched; only `name` (and `parentFolderId` with `--folders`) change.
- Every `{{Old variable name}}` in tags, triggers, variables, clients and transformations is rewritten to the new name.
- Tag Sequencing references (`setupTag` / `teardownTag` tag names) are updated.
- Names are unique per item type; clashes are numbered and highlighted red as duplicates to delete.
- Nothing is replaced or merged. Duplicates and missing consent conditions are only reported. Without `--cleanup` nothing is deleted, so the import changes names alone; with `--cleanup` only the triggers and variables listed in *Deleted – not used* are removed.
- The file is import-safe: hidden template fields GTM rejects are removed (with the matching tag values, and the template's Gallery link, whose signature no longer matches), names never contain `{` `}`, a backslash `\` (GTM: "The name contains invalid character") or line breaks, a variable never takes the name of a built-in variable, and anything else GTM may refuse is listed in the Import check.
- Running the script again on its own output changes nothing that is already standard.

## Testing the renamed file

GTM's **Import Container** matches items by **name**, not by ID. So when a renamed file is imported, every renamed item shows as **Deleted + Added**, even though its ID is unchanged. To see renamed items as **Modified**, rename them in place instead.

**Option A – rename in place (recommended, shows "Modified")**

1. Build the script: `python3 gen_apps_script.py <original_export.json> <name>_renamed.json <name>_rename_in_place.gs [--folders]` (in `scripts/` of the GitHub repo).
2. In GTM create a **new workspace** and note its number (the digits after `/workspaces/` in the address bar).
3. script.google.com → New project → paste the `.gs` file → set `WORKSPACE_ID` → Services → add **Tag Manager API**.
4. Run `run` with `DRY_RUN = true`, read the log, then set `DRY_RUN = false` and run again (re-run if it says "Time limit reached" until "ALL DONE").
5. Renamed items show as **Modified**, unused ones (with `--cleanup`) as **Deleted**. Only names, `{{variable}}` references, tag-sequencing names and (optionally) folders change; nothing is published. An item whose current name is not the expected old name is skipped and logged.

**Option B – import the renamed file**

1. GTM → Admin → **Import Container** → choose `<name>_renamed.json` (it carries the import fixes).
2. Workspace: **New**; option **Overwrite** – the new workspace becomes exactly this file; the live container is untouched. Do not use **Merge** for a full file: it adds the renamed items next to the old ones.
3. Renamed items appear as **Deleted + Added** (name-based matching) – expected; the result is the same container with new names.

**Then, for both options**

1. Preview the standard journey (home, PLP, PDP, add to cart, basket, checkout, purchase on staging): the same tags fire on the same events as in the live version.
2. Spot-check a few renamed variables inside Custom HTML tags – the new `{{names}}` resolve in Preview (no "undefined").
3. Publish only after sign-off; the previous version stays in Versions for rollback.

## Script – write to `gtm_rename.py`

```python

#!/usr/bin/env python3
"""GTM naming-convention renamer.

Reads a GTM container export (JSON), works out what every tag, trigger and
variable does from its configuration, renames it to the standard convention,
updates every reference ({{variable}} strings, Tag Sequencing tag names), and
writes: an import-ready container JSON, a rename map (CSV) and a summary (MD).

Usage:
  python3 gtm_rename.py <export.json> [--out DIR] [--folders] [--cleanup] [--no-merge] [--library brand_library.json] [--overrides overrides.csv] [--vendors vendors.csv] [--rules naming_rules.json]
"""
import argparse, collections, copy, csv, json, os, re, sys

# ---------------------------------------------------------------- vendors
# (vendor, regex) – checked against: current name, then template name, then code/parameters
VENDORS = [
    ('Consent', r'consent mode|onetrust|optanon|didomi|\bcmp\b|cookie ?consent|cookiebot'),
    ('GA4', r'\bga4\b|google analytics 4|gtag\(.?config.?,\s*.?G-'),
    ('Google Ads', r'google ads|adwords|\baw-\d|conversion linker|remarketing|youtube micro'),
    ('Floodlight', r'floodlight|\bdc-\d|\bsa360\b|fls\.doubleclick|ad\.doubleclick'),
    ('CHEQ', r'\bcheq\b|clickcease'),
    ('Awin', r'\bawin\b|dwin1\.com|awin1\.com'),
    ('Meta', r'facebook|\bfbq\(|connect\.facebook|\bmeta\b|\bfb\b'),
    ('TikTok', r'tik ?tok|\bttq\.|analytics\.tiktok'),
    ('Pinterest', r'pinterest|pintrk'),
    ('Snapchat', r'snapchat|snaptr|sc-static\.net|\bsnap pixel'),
    ('Criteo', r'criteo|sponsoredads'),
    ('RTB House', r'rtb ?house|creativecdn'),
    ('Twitter', r'twitter|\btwq\(|ads-twitter|static\.ads-twitter'),
    ('Baidu', r'baidu'),   # before Microsoft Ads: Baidu Tongji code says 'UET' too
    ('Microsoft Ads', r'microsoft (ads|advertising)|\bbing\b|\buetq\b|bat\.bing|\buet\b'),
    ('Reddit', r'reddit|\brdt\('),
    ('Listrak', r'listrak|_ltk\b'),
    ('Dynamic Yield', r'dynamic ?yield|\bDY\b|DY\.API|dy - '),
    ('Contentsquare', r'content ?square|_uxa'),
    ('Hotjar', r'hotjar'),
    ('Bazaarvoice', r'bazaar ?voice|\bbv[A-Z]\w+|\bBV\b'),
    ('RingCentral', r'ring ?central'),
    ('Partnerize', r'partnerize|prf\.hn'),
    ('Rakuten', r'rakuten|linksynergy'),
    ('CJ', r'commission junction|emjcd|\bcj\b'),
    ('TTD', r'trade ?desk|adsrvr|\bttd\b'),
    ('Xandr', r'xandr|appnexus|adnxs|\bmiq\b'),
    ('Line', r'\bline\b|line-scdn'),
    ('LinkedIn', r'linkedin|snap\.licdn'),
    ('Taboola', r'taboola'), ('Outbrain', r'outbrain'), ('Quantcast', r'quantcast'), ('Yahoo', r'yahoo'),
    ('AppsFlyer', r'appsflyer'), ('Kelkoo', r'kelkoo'), ('A8', r'\ba8\b'), ('Lunio', r'lunio'), ('UniDays', r'unidays'),
    ('Rokt', r'rokt'), ('Attentive', r'attentive'), ('Provenance', r'provenance'), ('Flixmedia', r'flixmedia|flix'),
    ('Qubit', r'qubit'), ('Yandex', r'yandex'), ('LiveRamp', r'liveramp'), ('AB Tasty', r'ab ?tasty'),
    ('Intent.ly', r'intent\.?ly'), ('Kakao', r'kakao|arttrk'), ('Adobe', r'adobe'),
]
VENDOR_RX = [(v, re.compile(rx, re.I)) for v, rx in VENDORS]
BASE_VENDOR_RX = list(VENDOR_RX)
# words to strip from the start of an old name when re-using it (vendor aliases)
ALIASES = {
    'Meta': ['Facebook Pixel', 'Facebook', 'FB Pixel', 'FB', 'Meta Pixel', 'Meta'], 'TikTok': ['Tik Tok', 'TikTok', 'Tiktok'],
    'Contentsquare': ['Content Square', 'ContentSquare', 'Contentsquare', 'CS'], 'Dynamic Yield': ['Dynamic Yield', 'DY'],
    'Floodlight': ['Floodlight', 'FloodLight', 'SA360'], 'Awin': ['AWIN', 'AWin', 'Awin'], 'CHEQ': ['CHEQ', 'Cheq'],
    'GA4': ['GA4 Event', 'GA4', 'Google Analytics 4', 'GA'], 'Google Ads': ['Google Ads', 'AdWords', 'Adwords', 'GAds'],
    'Microsoft Ads': ['Microsoft Advertising', 'Microsoft Ads', 'Bing Ads', 'Bing', 'UET'], 'TTD': ['The Trade Desk', 'Trade Desk Pixel', 'Trade Desk', 'TTD'],
    'Xandr': ['MiQ/Xandr', 'Xandr', 'AppNexus', 'MiQ'], 'Twitter': ['Twitter', 'X'], 'Bazaarvoice': ['Bazaar Voice', 'Bazaarvoice', 'BV'],
    'RTB House': ['RTB House', 'RTBHouse', 'RTB'], 'Line': ['LINE', 'Line'], 'RingCentral': ['Ring Central', 'RingCentral'],
    'Snapchat': ['Snapchat', 'Snap'], 'Consent': ['Consent', 'OneTrust', 'Onetrust', 'OT'], 'CJ': ['Commission Junction', 'CJ'],
}
BASE_ALIASES = copy.deepcopy(ALIASES)
NORM = [(r'\bTik ?Tok\b', 'TikTok'), (r'\bTiktok\b', 'TikTok'), (r'\bContent ?Square\b', 'Contentsquare'), (r'\bAW[Ii][Nn]\b', 'Awin'),
        (r'\bFloodLight\b', 'Floodlight'), (r'\bOnetrust\b', 'OneTrust'), (r'\bFacebook\b', 'Meta'), (r'\bBazaar Voice\b', 'Bazaarvoice'),
        (r'\bRing Central\b', 'RingCentral'), (r'\bCheq\b', 'CHEQ')]
GOOGLE = {'GA4', 'Google Ads', 'Floodlight', 'Google'}

# ---------------------------------------------------------------- type codes
TAG_TYPES = {'html': 'Custom HTML', 'img': 'Custom Image', 'gaawe': 'GA4 Event', 'googtag': 'Google Tag', 'gaawc': 'GA4 Config',
             'awct': 'Google Ads Conversion', 'sp': 'Google Ads Remarketing', 'gclidw': 'Conversion Linker', 'awud': 'Google Ads User Data',
             'flc': 'Floodlight Counter', 'fls': 'Floodlight Sales', 'baut': 'Microsoft UET', 'crto': 'Criteo OneTag', 'pntr': 'Pinterest',
             'twitter_website_tag': 'X Base', 'hjtc': 'Hotjar', 'bzi': 'LinkedIn Insight'}
TRIG_CODE = {'PAGEVIEW': 'PV', 'DOM_READY': 'DOM', 'WINDOW_LOADED': 'WL', 'CUSTOM_EVENT': 'CE', 'CLICK': 'CAE - Click', 'LINK_CLICK': 'LINK',
             'ELEMENT_VISIBILITY': 'EV', 'FORM_SUBMISSION': 'FORM', 'HISTORY_CHANGE': 'History Change', 'JS_ERROR': 'JSERR', 'TIMER': 'Timer',
             'SCROLL_DEPTH': 'Scroll', 'YOU_TUBE_VIDEO': 'YT', 'TRIGGER_GROUP': 'TG', 'INIT': 'INIT', 'CONSENT_INIT': 'CI',
             'SERVER_PAGEVIEW': 'SPV', 'ALWAYS': 'ALL'}
VAR_CODE = {'v': 'DLV', 'jsm': 'CJS', 'c': 'CONST', 'k': 'COOKIE', 'u': 'URL', 'smm': 'LT', 'remm': 'RT', 'd': 'DOM', 'j': 'JSV', 'aev': 'AEV',
            'f': 'REF', 'e': 'CEV', 'r': 'RAND', 'vis': 'VIS', 'gas': 'GAS', 'gtes': 'GTES', 'gtcs': 'GTCS', 'uv': 'UNDEF', 'awec': 'UPD',
            'ed': 'ED', 'ctv': 'CTV', 'dbg': 'DBG', 'cid': 'CID', 'rh': 'RH', 'gtm': 'GTM'}
TRIG_LABEL = {'PAGEVIEW': 'Page View', 'DOM_READY': 'DOM Ready', 'WINDOW_LOADED': 'Window Loaded', 'CUSTOM_EVENT': 'Custom Event', 'CLICK': 'Click',
              'LINK_CLICK': 'Link Click', 'ELEMENT_VISIBILITY': 'Element Visibility', 'FORM_SUBMISSION': 'Form Submit', 'HISTORY_CHANGE': 'History Change',
              'JS_ERROR': 'JS Error', 'TIMER': 'Timer', 'SCROLL_DEPTH': 'Scroll Depth', 'YOU_TUBE_VIDEO': 'YouTube Video', 'TRIGGER_GROUP': 'Trigger Group',
              'INIT': 'Initialization', 'CONSENT_INIT': 'Consent Initialization', 'SERVER_PAGEVIEW': 'Server Page View', 'ALWAYS': 'All Events'}
EXC_CODE = {'CLICK': 'Click', 'LINK_CLICK': 'Links'}   # Exclude names use the plain word: 'Exclude - Click - ...'
OLD_TRIG_CODES = ['CLICK', 'VIS', 'HIST', 'TIMER', 'SCROLL', 'CINIT', 'Click', 'Links', 'Link']   # codes of earlier runs, still read on a re-run
CONSENT_WORD = {'MKT': 'MKT', 'ANL': 'ANL', 'FUNC': 'FUNC'}
TAG_TYPE_SHORT = {'html': 'cHTML', 'img': 'Image Pixel', 'gaawe': 'Event', 'googtag': 'Google Tag', 'gaawc': 'Config', 'awct': 'Conversion', 'sp': 'Remarketing',
                  'gclidw': 'Conversion Linker', 'awud': 'User Data', 'flc': 'Counter', 'fls': 'Sales', 'baut': 'UET', 'crto': 'OneTag', 'pntr': 'Pixel',
                  'twitter_website_tag': 'Base Pixel', 'hjtc': 'Tracking Code', 'bzi': 'Insight Tag'}
VAR_LABEL = {'v': 'DLV', 'jsm': 'CJS', 'c': 'Constant', 'k': 'Cookie', 'u': 'URL', 'smm': 'Lookup', 'remm': 'RegEx Lookup', 'd': 'DOM Element', 'j': 'JS Variable',
             'aev': 'Auto Event', 'f': 'Referrer', 'e': 'Custom Event', 'r': 'Random', 'vis': 'Visibility', 'gas': 'GA Settings', 'gtes': 'Event Settings',
             'gtcs': 'Config Settings', 'uv': 'Undefined', 'awec': 'User Data', 'ed': 'Event Data', 'ctv': 'Container Version', 'dbg': 'Debug Mode',
             'cid': 'Container ID', 'rh': 'Request Header', 'gtm': 'GTM'}
OP_WORD = {'EQUALS': ('is', 'is not'), 'CONTAINS': ('contains', 'does not contain'), 'MATCH_REGEX': ('matches', 'does not match'),
           'STARTS_WITH': ('starts with', 'does not start with'), 'ENDS_WITH': ('ends with', 'does not end with'), 'CSS_SELECTOR': ('matches CSS', 'does not match CSS'),
           'GREATER': ('>', 'not >'), 'LESS': ('<', 'not <'), 'GREATER_OR_EQUALS': ('>=', 'not >='), 'LESS_OR_EQUALS': ('<=', 'not <=')}
VAR_PREFIX = ['DLV', 'DL', 'dataLayer', 'Data Layer', 'CJS', 'cjs', 'Custom JS', 'Custom JavaScript', 'JS', 'Cookie', '1st Party Cookie', 'COOKIE',
              'LT', 'Lookup', 'Lookup Table', 'GA4 LT', 'Regex', 'RegEx', 'RT', 'Template', 'TPL', 'const', 'Constant', 'CONST', 'AEV', 'URL',
              'DOM', 'JSV', 'ED', 'Event Data']
OLD_PREFIX = ['CE', 'OT Marketing Consent', 'OT Marketing', 'OT Performance consent', 'OT Performance',
              'OT CE', 'OT', 'Marketing OT', 'OneTrust Marketing Consent', 'Onetrust Marketing consent', 'OneTrust Performance Consent', 'Custom', 'custom', 'Pageview', 'Page View', 'PV', 'Trigger Group', 'TG',
              'Trigger', 'Event', 'Window Loaded', 'Window Load', 'windows load', 'Load', 'DOM Ready', 'Click', 'Initialization',
              'Consent Initialization', 'Timer', 'EXC', 'Exception', 'WL', 'Tag']
EVENT_LIKE = re.compile(r'event|name|action|page ?type|category|template', re.I)
JUNK = {'', 'undefined', 'true', 'false', 'null', '0', '1', '.*', 'none', 'no', 'yes'}
VAR_PREFIX += sorted(set(VAR_CODE.values()) - set(VAR_PREFIX))

# ---------------------------------------------------------------- re-runs: names already in the standard format
VENDOR_NAMES = sorted({v for v, _ in VENDORS} | {'Utility', 'Consent', 'Snapchat', 'Google'}, key=len, reverse=True)
TYPE_WORDS = sorted(set(TAG_TYPE_SHORT.values()) | {'Template', 'Tag', 'HTML', 'Image'}, key=len, reverse=True)
STD_TAG = re.compile(r'^(' + '|'.join(map(re.escape, VENDOR_NAMES)) + r') - (' + '|'.join(map(re.escape, TYPE_WORDS)) + r')(?: - |$)')
STD_TRIG = re.compile(r'^(?:Exclude - )?(?:[^-]{2,40}? - )?(?:Consent Initialization|Initialization|' + '|'.join(sorted(set(TRIG_CODE.values()) | set(OLD_TRIG_CODES), key=len, reverse=True)) + r') - ')  # [Vendor - ]Type - 
NUM_SUFFIX = re.compile(r'\s*\(\d+\)$')
STD_ANY = re.compile(r'^([^-]{2,40}?) - (cHTML|Image Pixel)(?: - |$)')   # '<any vendor> - cHTML - ...' (vendors not in the list)
STD_UTIL = re.compile(r'^(cHTML|Image Pixel) - ')                     # 'cHTML - <name>' (no vendor)
AGENCIES = ['iCrossing']                                              # agency names never kept in a tag name
SMALL_WORDS = set()   # every word starts with a capital ('Add To Cart', 'Sign Up For Alert')
EVENT_WRAPPERS = r'\b(?:ecom_event|elysiumEvent|custom_event|customEvent|PageLoad)\b'

# ---------------------------------------------------------------- reference names (Myprotein GTM-TLLKQLXB, Lookfantastic GTM-NHWTTFSL)
# the names the team set by hand in these two containers, keyed by a short hash of the set-up (same hash as the brand library):
# a tag, trigger or variable with exactly the same set-up in any container gets the same name. 'MP|' / 'LF|' / '*|' (both) = where it comes from.
REFERENCE_LINES = r'''
tag 032a0fe1 *|Criteo - cHTML - View Item
tag 047b5540 *|Twitter - cHTML - Page View
tag 04a5e873 *|Dynamic Yield - cHTML - Newsletter Subscription
tag 075fd13a *|GA4 - Event - Filter
tag 07bcc71c *|RTB House - cHTML - Basket Page
tag 094e89c1 *|Listrak - cHTML - Cart Update - Remove From Cart
tag 09863022 *|Dynamic Yield - cHTML - Login
tag 0a4a0894 LF|Xandr - Image Pixel - Basket Page
tag 0aaf11fd *|Dynamic Yield - cHTML - Remove From Cart
tag 0b9342b2 LF|Meta - cHTML - Organic Search Visit
tag 0c42eddf LF|Bazaarvoice - cHTML - bvLoader
tag 0cf04883 LF|Bazaarvoice - cHTML - bvQuestions
tag 0d761b77 LF|Dynamic Yield - cHTML - Add To Wishlist
tag 0e53171d LF|OneLink - cHTML - Update App Banner
tag 0fd6a285 LF|Floodlight - Counter - 2.Engage - KPI - Engage - Social Share
tag 10e90648 MP|AppsFlyer - cHTML - Smart Banners
tag 117458d1 LF|Floodlight - Counter - 5.Checkout Flow - Checkout - View Basket
tag 117ba235 *|Dynamic Yield - cHTML - Context Update - PDP
tag 150041d3 *|Pinterest - Pixel - Search
tag 18c75152 *|Criteo - cHTML - View Home
tag 1a881c47 LF|GA4 - Google Tag - Configuration - DC-4506810 || MP|GA4 - Google Tag - Configuration - DC-4507112
tag 1b566b13 *|TikTok - cHTML - Create Account
tag 1c2cdbec LF|Yahoo - cHTML - Retargeting (Display)
tag 1c7b1190 LF|TTD - Template - Ecom Events
tag 1cd79ae1 MP|Baidu - cHTML - Tongji UET
tag 1d752327 *|Dynamic Yield - cHTML - Sync Cart
tag 1dec959c MP|Listrak - cHTML - Manual Subscription - Email
tag 1e35b925 *|RTB House - cHTML - Category Page
tag 1ead422d *|Meta - cHTML - Base
tag 202cd3ab LF|TikTok - cHTML - View Content (en_GB)
tag 20d3b47a *|GA4 - Google Tag - Configuration
tag 21269bbb LF|Meta - cHTML - Loyalty
tag 21660cc7 *|Snapchat - Pixel - View Content
tag 245b5e6a LF|Yahoo - cHTML - General Site Tag
tag 24d0a945 *|Criteo - cHTML - All Pages
tag 25a088a6 MP|GA4 - Event - Add To Wishlist
tag 277aeb3f LF|Xandr - Image Pixel - Homepage
tag 279ae4ba LF|Rokt - cHTML
tag 27d45918 *|GA4 - Event - Login
tag 28d41386 MP|SA360 - Floodlight - Counter - Account Log In
tag 297d0f40 MP|Xandr - cHTML - Pageview
tag 297d2a67 *|ChatGPT Ads - cHTML - Items Added
tag 2a00308c LF|Listrak - cHTML - Sign Up For Alert
tag 2af0dc62 MP|Xandr - cHTML - MiQ/iPinYou - Cart Page
tag 2b6c3436 LF|Floodlight - Counter - 3.Micro - KPI - Micro - Newsletter
tag 2c7b42fd MP|! Persist Campaign Data - Template
tag 2ca3c4e3 *|Pinterest - Pixel - Signup
tag 2d0b3238 *|Snapchat - Pixel - Add To Cart
tag 2d5efdad MP|Listrak - cHTML - Supersize
tag 2d782007 *|GA4 - Event - View Item
tag 2e304ee6 MP|Line - cHTML - Pageview 10 Seconds
tag 2f14db16 LF|L'Oreal US - Image Pixel - Redken Clean Maniac Programmatic Basket View
tag 2f392904 MP|Pinterest - Pixel - Base
tag 32f742ad LF|Regenerate Tag - cHTML
tag 3305a63d *|Meta - cHTML - PageView
tag 34c1be6d LF|Twitter - cHTML - Base
tag 34cf93b2 *|RTB House - cHTML - Listing
tag 3648deea *|Dynamic Yield - cHTML - Keyword Search
tag 3741c5d6 LF|Narrativ - cHTML - All Pages
tag 386494f5 MP|Xandr - cHTML - Product Page GB
tag 393bb814 MP|SA360 - Floodlight - Counter - Pageview - Category
tag 3a2a73b1 *|CHEQ - cHTML
tag 3a7a69ce LF|Floodlight - Counter - 4.Pages - KPI - Pages - Product Detail Page Consent Mode || MP|SA360 - Floodlight - Counter - Pageview - Product
tag 3aa1537f LF|Reddit - cHTML - Add To Cart
tag 3ae3641e MP|Xandr - cHTML - Cart JP
tag 3be8c603 MP|Line - cHTML - (Vector)
tag 3e4e1207 MP|GA4 - Event - Ring Icon Viewed
tag 3e82bf70 LF|RingCentral - cHTML - Hide RingCentral
tag 3f300a78 LF|Floodlight - Counter - 2.Engage - KPI - Engage - Video Plays
tag 3fff40f5 MP|Xandr - cHTML - MiQ/iPinYou - Pageview - Landing Pages
tag 40609781 LF|Xandr - Image Pixel - Tracking
tag 42ddbd5d LF|Floodlight - Counter - 3.Micro - KPI - Micro - User Login
tag 439025b8 MP|Xandr - cHTML - Product Page US
tag 441a9a30 MP|SA360 - Floodlight - Counter - Pageview - Homepage
tag 444b2f4f MP|Listrak - cHTML - Loyalty Subscribe
tag 44914da3 MP|Line - cHTML - Add To Cart
tag 475e9cc5 LF|GA4 - Event - Widget Card
tag 47617ba8 MP|Consent - cHTML - OneTrust - Cookie Popup Opt In OT CDN
tag 4830ee49 LF|RingCentral - cHTML - Show RingCentral
tag 48e8eaff LF|Xandr - Image Pixel - LF DM Home Page Tracking
tag 496f9dcd LF|Pinterest - Pixel - Base
tag 4a318139 LF|Bazaarvoice - cHTML - bvReviews
tag 4c325934 MP|Xandr - cHTML - Product Page JP
tag 4d10db2b *|Snapchat - Pixel - Pageview
tag 4fc1ab33 *|Listrak - cHTML - Manual Subscription - SMS
tag 505815cf MP|Xandr - cHTML - All Pages JP
tag 513942d8 *|Dynamic Yield - cHTML - Base
tag 51d669de *|GA4 - Event - Coupon Code
tag 51f82c4e *|Criteo - cHTML - View Basket
tag 52edb019 MP|Google Ads - Remarketing - All Pages (PL)
tag 54646c43 LF|GA4 - Event - Organic Search Visit
tag 5498436e MP|Xandr - cHTML - Homepage US
tag 54d6fb8f *|RTB House - cHTML - Product Page
tag 5644d890 MP|RingCentral - cHTML
tag 57494cf0 *|GA4 - Event - Sign Up
tag 58131246 *|Listrak - cHTML - Cart Update - Add To Cart
tag 594ecec2 LF|HashPhoneNumber - Template
tag 5ad72789 MP|Contentsquare - cHTML - All Pages
tag 5b299467 LF|Yahoo - cHTML - Retargeting
tag 5c71ba12 LF|SDK With Integrity - cHTML
tag 5c8b288a MP|Dynamic Yield - cHTML - Add To Wishlist
tag 5cdbc40b *|Awin - Master (journey)
tag 5d8dbb98 LF|Google Ads - Remarketing - Smart Pixel - DRM Test
tag 5e2d78a5 *|Meta - cHTML - View Content
tag 5ee1a29d MP|Google Ads - cHTML - Cuponation Basket Remarketing
tag 6028c553 *|TikTok - cHTML - Base
tag 61e44ed4 *|TikTok - cHTML - Search
tag 629d29ec MP|AppsFlyer - cHTML - Advanced SDK
tag 63ce642a MP|SA360 - Floodlight - Counter - Pageview - Cart - ACM
tag 640afc29 *|GA4 - Event - Generate Lead
tag 64514482 LF|Provenance - cHTML - SDK With Integrity (PDPs)
tag 64d01901 LF|SponsoredProductAddedToWishlist - cHTML
tag 653d478d LF|Google Ads - Template - Conversion - 1067408938 - All Pages
tag 6550a32a MP|A8 - cHTML - Affiliate Page Tag - JP Only
tag 65cd5512 LF|Criteo - cHTML - SponsoredAdsPDPRendered
tag 6758d457 MP|SA360 - Floodlight - Counter - Pageview ACM
tag 6816b9ba *|Pinterest - Pixel - Page Visit
tag 69386f15 MP|Google Ads - Remarketing - All Pages (PT)
tag 69c4712e MP|Xandr - cHTML - All Pages US
tag 69cdc01d MP|Listrak - cHTML - Email Capture
tag 6a643cba *|Dynamic Yield - cHTML - Consent Update
tag 6bb0094f MP|Xandr - cHTML - MiQ/iPinYou - Homepage
tag 6d7af660 MP|Contentsquare - cHTML - Add To Cart Popup Dismissed
tag 6d898eb5 LF|Listrak - cHTML - Manual Subscription - Email
tag 6eb6d8ed MP|RTB House - cHTML - Wishlist
tag 6eff8aa6 *|GA4 - Event - Page View - No Initial Consent For PV Then Consent
tag 6f19217b MP|SA360 - Floodlight - Counter - Play Video
tag 6f86f3e0 *|GA4 - Event - View Cart
tag 6fd01a50 LF|Listrak - cHTML - Email Capture
tag 708a5a2a *|CHEQ - cHTML - Meta
tag 70961388 MP|Microsoft Ads - cHTML - Base w/ Consent Signal
tag 713c3bb5 MP|Listrak - cHTML - Store SKU To Remove
tag 715a3f43 LF|Google Ads - Remarketing - Smart Pixel - Master || MP|Google Ads - Remarketing
tag 71c96fa2 LF|Meta - cHTML - Add To Wishlist
tag 73700ae8 *|GA4 - Event - Empty List
tag 739e4bff LF|Contentsquare - cHTML - All Pages
tag 73c50995 *|GA4 - Event - Add To Cart
tag 74307077 *|Dynamic Yield - cHTML - Signup
tag 75cbdf0a LF|Consent - cHTML - OneTrust - Cookie Popup Opt In OT CDN
tag 77041f51 MP|Google Ads - Remarketing - All Pages (HR)
tag 7749683e *|Dynamic Yield - cHTML - Page Context, Consent
tag 7763ed2b LF|Floodlight - Counter - 4.Pages - KPI - Pages - Collection
tag 7826251c LF|Contentsquare - cHTML - Add To Wishlist
tag 79163f30 *|Contentsquare - cHTML - Set Up
tag 7c569d13 *|Listrak - cHTML - Base
tag 7f48197a MP|GA4 - Event - Organic Search Visit
tag 817ca91e *|Pinterest - Pixel - View Content
tag 81f56d16 LF|Xandr - Image Pixel - LF DM Imedeen Brand Page Tracking
tag 8234ab08 LF|Criteo - cHTML - SponsoredAdsBannerRendered
tag 8255b93a *|CHEQ - Image Pixel - All Pages
tag 82f95713 LF|Bazaarvoice - cHTML - bvRatingSummary
tag 8377b632 MP|Google Ads - Template - Youtube Microconversion - 735897452 - Pageview
tag 83d3f5f0 *|Contentsquare - cHTML - Base Tag (app)
tag 84668880 LF|L'Oreal US - Image Pixel - Redken Clean Maniac Programmatic Add To Cart Button
tag 84e0d79a LF|Microsoft Ads - cHTML - Base w/ Consent Signal
tag 86d219bc LF|Floodlight - Counter - 4.Pages - KPI - Pages - Homepage
tag 8acaeb88 MP|Google Ads - Template - YouTube Microconversion - 735897452 - Product Page
tag 8b5edbd8 *|Contentsquare - cHTML - Add To Cart
tag 8bb9acca *|Consent - cHTML - OneTrust - Consent Updated
tag 8c21dbb0 *|GA4 - Event - Promotion Events
tag 8d64cd01 *|Contentsquare - cHTML - Dynamic Variables
tag 8f20ae91 *|GA4 - Event - Remove From Cart
tag 8f583437 *|Criteo - cHTML - View Search Result
tag 8fbba041 MP|Listrak - cHTML - Email Unsubscribe
tag 90bb21d3 LF|Line - cHTML - UTM Pass v2
tag 937e25d7 MP|Window Resize Tag - cHTML
tag 94ea7a7a *|Consent Mode - Template - Update
tag 965b2062 *|GA4 - Event - Page Not Found
tag 968ae7a3 MP|Twitter - cHTML - Base
tag 981269fa *|GA4 - Event - No Search Results
tag 9a91eccf *|Contentsquare - cHTML - PII Masking
tag 9af0b48d MP|Xandr - cHTML - Homepage GB
tag 9bc5aefe LF|L'Oreal US - Image Pixel - Redken Clean Maniac Programmatic Page View
tag 9ca2ef82 *|Meta - cHTML - Lead
tag 9d19e531 *|Dynamic Yield - cHTML - Add To Cart
tag 9f19fa06 *|Dynamic Yield - cHTML - Promo Code Entered
tag 9f97a0df MP|Meta - cHTML - Add To Wishlist
tag 9fad7a51 *|Google - Conversion Linker
tag a36ccef8 LF|Google Ads - Template - Conversion - 719012514 - Product Page
tag a3fdd344 *|Awin - Consent Signals
tag a430f34b MP|Google Ads - Remarketing - All Pages (RU)
tag a4c01f47 LF|Contentsquare - cHTML - Add To Cart Popup Dismissed
tag a4c565b8 LF|Floodlight - Counter - 4.Pages - KPI - Pages - Category
tag a62dc279 MP|Xandr - cHTML - MiQ/iPinYou - Pageview
tag a972e8ca *|Consent - cHTML - Set Cookie - Actual Cookie Consent
tag aa77781b LF|Floodlight - Counter - 1.Global - Global Collector - All Pages
tag aa81c023 LF|GA4 - Event - Add To Wishlist
tag aaa3ac82 LF|Listrak - cHTML - Loyalty Subscribe
tag b18ce648 *|RTB House - cHTML - Add To Cart
tag b1d85f54 LF|Floodlight - Counter - 3.Micro - KPI - Micro - Sign Up
tag b2809539 *|ChatGPT Ads - cHTML - Base
tag b2c79282 MP|Line - cHTML - Pageview - Product
tag b2e46f0a MP|Xandr - cHTML - Homepage JP
tag b2ebcec6 *|GA4 - Event - Ecommerce Events
tag b3b4be12 MP|SA360 - Floodlight - Counter - Pageview - Product List Page
tag b78cd66d MP|ChatGPT Ads - cHTML - Content Viewed
tag b8188207 MP|Sightmill - cHTML - Blogs Page Only
tag bbe08cc7 LF|Xandr - Image Pixel - All Pages
tag bde4316f *|Contentsquare - cHTML - Begin Checkout (app)
tag bedc329f *|GA4 - Event - Out Of Stock
tag bfcc136e LF|ChatGPT Ads - cHTML - Content Viewed
tag c01a950a *|Consent Mode - Template - Default
tag c1642862 LF|SponsoredProductAddedToBasket - cHTML
tag c216da4b LF|Provenance - cHTML - Brand Pages
tag c23e1279 *|ChatGPT Ads - cHTML - Page Viewed
tag c31b9257 MP|Google Ads - Remarketing - All Pages (RO)
tag c4e48479 *|GA4 - Event - Page View
tag c6ffee48 LF|RTB House - cHTML - Wishlist
tag c7208dbc LF|TTD - Template - Add To Cart
tag c7e23352 LF|TTD - Template - View Item
tag c7fb0981 MP|Listrak - cHTML - Sign Up For Alert
tag c86e0494 LF|TikTok - cHTML - Add To Cart (en_GB)
tag c94f53a5 MP|Xandr - cHTML - All Pages GB
tag c9575699 LF|Listrak - cHTML - Clear Items After Purchase
tag cb41a419 LF|Xandr - Image Pixel - Product Page
tag cbb220df MP|Line - cHTML - Complete Registration
tag cd44573d LF|Floodlight - Counter - 5.Checkout Flow - Checkout - Add To Basket || MP|SA360 - Floodlight - Counter - Add To Cart
tag cd671981 *|Criteo - cHTML - View List
tag cde3614f LF|Bazaarvoice - cHTML - bvInlineRatings
tag ce365a60 *|Pinterest - Pixel - Add To Cart
tag cf7df8d7 MP|Xandr - cHTML - Cart GB
tag cfa415bb LF|Criteo - cHTML - SponsoredAdsPLPRendered
tag cfdd2c50 *|AppsFlyer - cHTML - Smart Script
tag d08379a6 LF|Reddit - cHTML - View Content
tag d111af6a *|Clear View Item DL - cHTML
tag d2439dfc LF|A8 - cHTML - Affiliate Page Tag
tag d3114d9b LF|RingCentral - cHTML
tag d4e225bb *|RTB House - cHTML - Custom Brand Tag
tag d57632f6 MP|SA360 - Floodlight - Counter - Create Account
tag d6ea4baa *|GA4 - Event - View Home
tag d7a776e7 LF|SDK - cHTML
tag d971e032 *|Criteo - cHTML - Add To Cart
tag d9b8072c *|TikTok - cHTML - View Content
tag da692c64 MP|SA360 - Floodlight - Counter - Lead
tag da847b28 *|GA4 - Event - View Item List
tag da9e7e53 MP|Line - cHTML - Scroll Depth - 50
tag dafeb237 *|RTB House - cHTML - Home Page
tag dcc24b91 MP|Contentsquare - cHTML - Add To Wishlist
tag df890394 LF|Criteo - cHTML - SponsoredAdsBasketRendered
tag dfb2d781 LF|L'Oreal US - Image Pixel - Redken Clean Maniac Programmatic Shop Now Button
tag dfd8eb42 LF|Reddit - cHTML - Page Visit
tag e0deca67 MP|Google Ads - Remarketing - All Pages (NL)
tag e28dbff5 *|CHEQ - cHTML - TikTok
tag e2abcc82 LF|Intent.ly - Template - Intently
tag e63f10c4 *|TikTok - cHTML - Pageview
tag e8ac4438 MP|Listrak - cHTML - Clear Items After Purchase
tag eb88b5fa LF|GA4 - Event - Ring Icon Viewed
tag ebf9dcf1 *|Contentsquare - cHTML - Add To Cart (app)
tag ec9e4d2f LF|TTD - Template - Page View
tag edae4a38 MP|Apple Business Chat - cHTML
tag ee175bdf *|Listrak - cHTML - Product Browse
tag f35601d8 *|Meta - cHTML - Add To Cart
tag f4437a05 *|RTB House - cHTML - Other Pages
tag f6670ad9 *|TikTok - cHTML - Add To Cart
tag f6f322a0 LF|Reddit - cHTML - Base
tag fc3a5bba LF|Provenance - cHTML - Product Pages
tag fc9be152 *|Dynamic Yield - cHTML - Context Update - Basket
tag fdb1f1a1 LF|Flixmedia - cHTML - In-Page
tag fe0927bd MP|Line - cHTML - Base
tri 0009f64f *|CHEQ - CE - Response (bots)
tri 0049440d *|CE - OneTrustGroupsUpdated - Page Category
tri 0106f011 MP|Listrak - CE - customEvent - Loyalty Sign Up
tri 02190268 *|CE - OneTrustGroupsUpdated - All Pages (except basket)
tri 04c6761f *|CE - PageLoad - Page Path - Basket
tri 052b91be MP|WL - All Pages - URL (RU)
tri 062eef3b *|Listrak - CAE - Click - Page Path - Email Contact Preferences (opt in) - MKT
tri 074cabf9 MP|Line - Scroll - 50
tri 0b90948c LF|Xandr - CE - optanonConsentUpdated - Basket Page (UK, AU, US only) - MKT
tri 0bb07a6a MP|RingCentral - Page Path - Account
tri 0bd61656 MP|RingCentral - Page View - User Details - Excl. WL App & AI Exp
tri 0c719bca MP|Listrak - CAE - Click - Page Path - Contact Preferences - Loyalty - MKT
tri 0d93937b *|WL - All Pages Except PDP
tri 0d95c729 *|Listrak - CAE - Click - Page Path - Login - MKT
tri 0e2360b4 LF|Line - WL - Fbclid Is Not Undefined
tri 0e310868 *|Exclude - CE - Visitor Location - CN
tri 0f7a1247 LF|Xandr - WL - Page Category - Homepage (UK, AU, US Only) - MKT
tri 12adba17 *|Exclude - CE - ecommerce.items.0.item_id s* - Basket
tri 12c3f10c LF|CE - SponsoredAdsPLPRendered
tri 132f20a3 *|CE - OneTrustGroupsUpdated - Page Category - Product
tri 153e3473 MP|CE - OneTrustGroupsUpdated - URL (RO)
tri 15bd5e16 LF|Xandr - CE - optanonConsentUpdated - Product Page (UK, AU, US only)
tri 15d8f46e LF|CE - SponsoredProductAddedToWishlist
tri 16d57769 MP|Xandr - WL - Page Path - Basket (CN only) - MKT
tri 18170f76 LF|Contentsquare - CE - elysiumEvent - ATC Modal Closed
tri 199787ea MP|CE - optanonConsentUpdated (zh_CN)
tri 19b45ef3 MP|Line - Timer - 10 Seconds
tri 1a1a6612 *|Exclude - CE - Bot
tri 1aba134a LF|DOM - Page Category - Home - MKT
tri 1c07c3c1 *|CE - Apply Coupon Success
tri 1ca78bad *|CE - Page Not Found
tri 1dfb1468 LF|RingCentral - Exclude - CE - userDetails - Channel ID Undefined - User Agent - ecom_whitelabel_app
tri 1ee87a9c *|Exclude - CE - Microsoft Advertising ID Undefined
tri 1f1d61ec LF|Exclude - CE - Locale (en_GB)
tri 20552714 LF|CE - SponsoredAdsBannerRendered
tri 20a55e6a *|Listrak - CAE - Click - Create Account - MKT
tri 22e1ada4 MP|Xandr - WL (zh_CN) - MKT
tri 24436f37 *|Exclude - CE - URL (.cn)
tri 2468da48 LF|L'Oreal US - WL - Redken Clean Maniac List Page View - MKT
tri 25026fb5 LF|Xandr - CE - optanonConsentUpdated - Homepage (UK, AU, US only) - MKT
tri 254ef01d MP|WL - All Pages - URL (PL)
tri 27108c73 *|CE - OneTrustGroupsUpdated
tri 28a000a9 LF|Exclude - CE - Looks Like Social Circle Town Bot Traffic Undefined
tri 296f5d8a *|Exclude - CE - optanonConsentUpdated - Is China
tri 2a0a9ed8 MP|WL - All Pages - URL (NL)
tri 2e4541ec *|Exclude - CE - Performance & Analytics Cookies Allowed (true)
tri 2f29cfe5 LF|WL - Organic Search Visit
tri 2fe9b591 LF|L'Oreal US - CE - Redken Clean Maniac Basket View - MKT
tri 300b9276 LF|LINK - Social Outbound Click
tri 305c6f2f *|CE - PageLoad - Category (brand name)
tri 3069505c *|CE - gtm_consent_default - Listing (non-search)
tri 30e5c3c1 *|CE - ecom_event (remove_from_cart)
tri 32a5a149 LF|CE - SponsoredProductAddedToBasket
tri 32e9e8e2 MP|Exclude - WL - URL - myprotein.jp
tri 362b41fd MP|Xandr - WL - Page Category - Homepage (US only) - MKT
tri 36d3fb0c MP|CE - form_submit - Page URL - Log In - ACM
tri 37d6e379 LF|Yahoo - WL - All Pages (JP) - MKT
tri 38bffa7c LF|Exclude - WL - Us.lookfantastic.com
tri 39d934a3 MP|Xandr - WL - Page Category - Home (zh_CN only) - MKT
tri 3c43d370 *|WL - Page Category - Home
tri 3d70d651 MP|Line - CE - OneTrustGroupsUpdated - All Pages (JP only) - MKT
tri 3f80aefa *|CE - elysiumEvent - Filter Applied
tri 40b1045c LF|CE - SponsoredAdsBasketRendered
tri 40c47cd0 LF|Exclude - CE - Experiment AI Chatbot True - Page Path - c/help-centre
tri 417a4c91 MP|Exclude - CE - Content Square Tag ID Undefined
tri 4319fc7f *|WL - All Pages
tri 439950aa *|PV - No Consent
tri 45f8ae3b LF|Exclude - WL - User Agent
tri 4737dd52 MP|Xandr - WL - All Pages (GB only) - MKT
tri 4766d886 LF|YT - Youtube Video
tri 4a137db4 MP|Xandr - WL - Page Category - Product (GB only) - MKT
tri 4a41fba0 *|Exclude - CE - Listrak Merchant ID Undefined
tri 4aafc34f LF|DOM - All Pages - No Basket
tri 4b00daf7 LF|OneLink - PV - /c/lookfantastic-app/
tri 4cec78d3 MP|Listrak - CAE - Click - Page Path - Account (opt-out)
tri 4f073715 LF|PV - All Pages (GB)
tri 4ff557da LF|Exclude - CE - Www.lookfantastic.com - M.lookfantastic.com
tri 51a07fa4 LF|CAE - Click - Email
tri 51ce0fe6 *|Listrak - CAE - Click - Page Path - Contact Preferences - MKT
tri 53021dbd *|CE - view_item_list (empty list)
tri 53522c22 LF|CE - ecom_event - add_to_cart (en_GB)
tri 54308a65 *|CE - custom_event - Login
tri 543b1153 MP|A8 - CE (JP only) - MKT
tri 5573f8f1 LF|Listrak - CAE - Click - Join The Waitlist Btn - MKT
tri 558e1515 MP|Xandr - CE - optanonConsentUpdated - Page Category - Home (zh_CN Only ) - MKT
tri 56566238 MP|Listrak - WL - Clear Cookie Flag
tri 56f61af5 LF|Xandr - CE - optanonConsentUpdated (UK, AU, US only) - MKT
tri 58b39538 MP|CE - OneTrustGroupsUpdated - URL (HR)
tri 59867bf0 *|RTB House - CE - PageLoad - Category
tri 5adcd699 MP|Xandr - WL - Page Category - Homepage (JP only) - MKT
tri 5c4e9a4e LF|Exclude - Click - Marketing Cookies Allowed (true / granted)
tri 5e0dc374 LF|A8 - CE (JP only) - MKT
tri 5eeac83e *|CE - optanonConsentUpdated
tri 5ff20204 LF|CE - SponsoredAdsPDPRendered
tri 6033aa80 *|CE - ecom_event (view_item)
tri 605dcdce LF|Contentsquare - CE - Initiate Checkout (app) || MP|Contentsquare - CE - Initiate Checkout (App)
tri 60e0c4ae LF|CE - Brand Pages
tri 634e48a1 LF|Xandr - CE - PageLoad - Basket Page (UK, AU, US Only) - MKT
tri 65f33b2f *|CE - OneTrust - Cookie Notification Closed
tri 665061a8 *|CHEQ - CE - Response (suspicious)
tri 6799ca3f *|Listrak - CAE - Click - Page Path - Checkout (continue as guest btn) - MKT
tri 690906a1 *|CE - custom_event - Sign Up
tri 69e218ff LF|WL - Log In - MKT
tri 6dd202a8 *|CE - ecom_event (add_to_cart) - Basket
tri 6ff84499 LF|Listrak - WL - Clear Cookie Flag
tri 705bed6b MP|RingCentral - PV - AI Shopping Assistant Experiment Present
tri 70969499 LF|Exclude - Links - Marketing Cookies Allowed (true / granted)
tri 70d8bbad MP|Listrak - CE - ecom_event (add_to_cart) - Supersize Button - MKT
tri 738e902a MP|CE - OneTrustGroupsUpdated - Local (pt_PT)
tri 74bc99f6 *|Exclude - CE - ecom_event (view_item$|add_to_cart$|remove_from_cart$|add_to_wishlist)
tri 74bdd500 LF|RingCentral - CE - Ingenuity Chatbot Opened
tri 74dff8f4 MP|WL - Page Path - Basket
tri 7678a041 LF|Exclude - CE - .* - Page Path
tri 7750a3e2 LF|Xandr - CE - optanonConsentUpdated - Page URL - Home Only - MKT
tri 77b1daef LF|Xandr - WL - Page Category - Home Only - MKT
tri 78a6dfbb *|CE - User Agent - ecom_whitelabel_app
tri 7a7ada9a LF|CE - OneTrustGroupsUpdated - Category Page - MKT
tri 7ab0f92a LF|Contentsquare - History Change - UserAgent (app) || MP|Contentsquare - History Change - UserAgent (App)
tri 7c1df39f MP|CE - OneTrustGroupsUpdated - URL (NL)
tri 7c49677b MP|WL - Functional - All Pages - Dom Ready - FUNC
tri 7da72127 MP|Listrak - CAE - Click - Page Path - Email Contact Preferences (opt out)
tri 7dd093cb *|CE - Zero Search Results
tri 7e542678 LF|CE - ecom_event - select_item|view_search_results
tri 7ec8811e LF|WL - Category Page - MKT
tri 7f6cdb46 MP|Xandr - CE - Page Category - Basket (zh_CN only ) - MKT
tri 7fa4a6ff MP|Exclude - DOM - Query String - disabledTag - Ga
tri 807ee007 *|OneTrustGroupsUpdated - Home
tri 80cacbcb *|WL - Page Path - Search
tri 83f5c9a8 LF|CE - ecom_event (add_to_wishlist)
tri 850cf964 *|CE - gtm_consent_default - Page Category - Other
tri 873e51b3 LF|WL - SignUp - MKT
tri 87a1d396 LF|Xandr - WL - Banner - Landing Pages
tri 897f724d MP|CE - elysiumEvent (add_to_wishlist)
tri 8b724ce1 LF|CE - PageLoad
tri 8c33d955 MP|Sightmill - PV - Blog Page - ANL
tri 8d26d5d0 LF|Rokt - WL - Page Path (all-products-new/v2/)
tri 908c8c8a MP|Xandr - WL - Page Category - Homepage (GB only) - MKT
tri 90ca4af2 LF|L'Oreal US - CE - Redken Clean Maniac Page View - MKT
tri 917664e7 MP|Xandr - WL - Page Path - Basket (JP only) - MKT
tri 919a85e4 *|CE - productView - Out Of Stock
tri 92063986 *|CE - gtm_consent_default - Basket
tri 95391d41 LF|Exclude - CE - OptanonConsentUpdated - Marketing Cookies Allowed True - Is Not UK
tri 9569e3b7 *|Listrak - CAE - Click - Page Path - Account - MKT
tri 95a8d591 MP|A8 - WL (JP only) - MKT
tri 963205d7 LF|CE - optanonConsentUpdated (US only) - MKT
tri 96a96318 LF|Flixmedia - CE - Content
tri 98123956 *|CE - OneTrustGroupsUpdated - MKT
tri 99e0b49b *|CE - gtm_consent_default - Page Category - Home
tri 9b47dcdb LF|CAE - Click - registation_submit_form
tri 9e3eafd1 MP|Xandr - WL - Page Category - Product (JP only) - MKT
tri 9ef6f912 LF|WL - URL Query - Utm Source Is Not Undefined
tri 9fdc5ade *|CE - elysiumEvent (apply_coupon_fail/success)
tri a01e5885 LF|Xandr - WL - Page URL - Imedeen Only - MKT
tri a05a4119 LF|CE - OneTrustGroupsUpdated - Page Category - Home - MKT
tri a1ac8f2f *|CI - Page Category - Login
tri a3c14841 MP|Sightmill - CE - Blog - ANL
tri a405c171 MP|Xandr - WL - All Pages (JP GB US) - MKT
tri a4901ab3 LF|WL - Page View - Checkout Start
tri a4aa5dfb MP|WL - All Pages - URL (HR)
tri a51f85c2 MP|WL - All Pages (JP only) - MKT
tri a5387611 *|CE - ecom_event
tri a6571229 LF|Xandr - WL - URL - Has Affil URL - MKT
tri a69964cf LF|CE - ecom_event (view_item) (en_GB)
tri a76d75d1 LF|Xandr - CE - optanonConsentUpdated - Page URL - Imedeen Only - MKT
tri a7c79b84 MP|WL - All Pages (zh_CN)
tri ac1fc7c5 MP|Xandr - WL - Page Category - Product (US only) - MKT
tri ac7b4721 LF|Exclude - CE - Content Square Tag ID Undefined
tri acb1fbb5 LF|WL - Gclid Is Not Undefined
tri ad23cb04 MP|WL - All Pages - URL (RO)
tri ad2848da MP|Xandr - CE - optanonConsentUpdated (zh_CN ) - MKT
tri ade0b3aa MP|CE - gtm_consent_default - Page Category - Category
tri aedc8cd4 *|CHEQ - TG - No Initial Consent For PV Then Consent + Cheq (sus)
tri b0355ae5 LF|Listrak - CAE - Click - Click Text - Newsletter Signup - MKT
tri b2b1ea10 MP|EV - Ring Central Icon Viewed
tri b3740a11 LF|DOM - Category Page - MKT
tri b41d3456 MP|Listrak - CAE - Click - Page Path - Contact Preferences (old opt out) - MKT
tri b491393e *|WL - Page Category - Product
tri b5117a2a LF|Exclude - CE - Lookfantastic - Debug Mode False
tri b7ba77dc *|CE - gtm_consent_default - Page Category - Search
tri b9755288 MP|CE - gtm_consent_default - Page Path - Home
tri ba00fc42 LF|Regenerate Tag - WL - Regenerate Product Purchase
tri bd352ac9 MP|Listrak - CAE - Click - Click ID - Newsletter Signup - MKT
tri bd741dad *|Exclude - DYEnabled - False
tri be581bef LF|L'Oreal US - WL - Basket Page Contains Redken Clean Maniac - MKT
tri c0b62904 LF|Xandr - WL - Product Page (UK, AU, US Only)
tri c0ffcf85 LF|EV - Ring Central Icon Viewed
tri c16b70c1 LF|WL - Newsletter Sign Up - MKT
tri c1aa113b LF|Exclude - CE - C/offers/all-products-new/v2
tri c1d560af *|CE - customEvent - Email Sign Up
tri c30fcd35 *|WL - Locale (US only) - MKT
tri c3745d98 LF|Bazaarvoice - CE - Product Item Ratings
tri c4b50aa8 LF|Meta - CE - Loyalty/Lead Sign Up
tri c71b9586 LF|A8 - WL (JP only) - MKT
tri c7aa08fb LF|Exclude - WL - URL - Lookfantastic.jp
tri c83cbec6 *|RTB House - CE - OneTrustGroupsUpdated - Category
tri c8e657e1 LF|WL - Create Account - MKT
tri c986bb67 *|CE - Promotion
tri cd8e8114 *|CE - OneTrustGroupsUpdated - Basket
tri cd90bb58 LF|Xandr - CE - optanonConsentUpdated - AppNexus
tri ce3195b1 MP|WL - All Pages - Locale (PT)
tri d010eb8b *|CE - ecom_event (add_to_cart)
tri d1d4f2c5 MP|Exclude - CE - Host - Myprotein
tri d43dd756 *|Exclude - CE - Marketing Cookies Allowed (true / granted)
tri d4e0621d *|CE - gtm_consent_default - Product Page
tri d65bb94d *|CE - OneTrustLoaded
tri d7617b4b LF|Xandr - WL - All Pages (UK, AU, US Only) - MKT
tri da42ed17 MP|Contentsquare - CAE - Click - ATC Modal Closed
tri da7b5c2d *|CHEQ - CE - Response (malicious)
tri dc348e0f MP|CE - gtm_consent_default
tri df5d9e00 *|CHEQ - Initialization - All Pages
tri dfd278ba *|CE - view_item_list
tri dff2f9ca LF|RingCentral - Page Path - Account
tri e04d4ba9 MP|CE - OneTrustGroupsUpdated - URL (RU)
tri e17209ae MP|CE - OneTrustGroupsUpdated - URL (PL)
tri e19e9473 LF|CAE - L'Oreal US - CLICK - L'Oreal Redken Clean Maniac - Add To Cart Button - MKT
tri e3264cfb *|WL - Page Path - /
tri e4fb7a11 *|TG - No Initial Consent For PV Then Consent
tri e5f6107a LF|CAE - L'Oreal US - CLICK - L'Oreal Redken Clean Maniac - Shop Now Button - MKT
tri e7f96be0 LF|Provenance - CE - Product Pages
tri ea6c43fa MP|Xandr - WL - Page Path - Basket (GB only) - MKT
tri ea9b1fae LF|Contentsquare - CE - add_to_cart (app) || MP|Contentsquare - CE - add_to_cart (App)
tri ec11aa63 LF|Bazaarvoice - CE - Product Item Ratings Update
tri ed8b0d91 *|CE - OneTrustGroupsUpdated - Category (brand name)
tri ededdc70 *|CI - OneTrust - Pop Up (opt in) CDN
tri ee42cd4e LF|CE - elysiumEvent - Widget Card Click - ANL
tri ef64ac6e MP|Listrak - CAE - Click - Join The Waitlist Btn - MKT
tri ef8258da LF|CE - OnetrustGroupsUpdated (GB)
tri efb4e769 LF|Link - Referral Outbound Click
tri f1f3dc7d LF|Exclude - CE - .* - Server Side Google Ads
tri f4419bbb LF|Bazaarvoice - CE - PDP Reviews
tri f4bb9202 LF|Exclude Product - 12636601
tri fb4d22c3 *|CE - OneTrustGroupsUpdated - Product Page
tri fe8285ef MP|Listrak - CAE - Click - Loyalty (opt out)
tri feb94d0c MP|WL - Organic Search Visit
tri fef3321d *|CE - optanonConsentUpdated - MKT
tri fefb513d LF|Xandr - CE - optanonConsentUpdated - Has Affil URL - MKT
tri ff5da93b LF|RingCentral - CE - Ingenuity Chatbot Closed
tri ff6c52d3 *|DOM - Listrak
tri ffd38041 MP|YT - Youtube Video - ACM
var 00914d46 *|COOKIE - LtkClear
var 01593ad9 LF|DLV - shippingDestination
var 01bec2e0 *|DLV - pageTitle
var 0220366d *|JSV - window.location.href
var 026b4cde LF|DLV - subsite
var 05240cdc LF|DLV - enableSubscribeAndGain
var 05d8380e *|DLV - pageAttributes.0.listPage
var 05e95315 LF|CJS - Is Mobile Viewport
var 062903b4 MP|CJS - Page Currency
var 0a22a990 *|CJS - Event - Event Category
var 0b702aab *|RT - Page Category
var 10183283 *|DLV - transactionTotal
var 12240a43 *|COOKIE - thgUserId
var 126c5eb4 *|CJS - Child Product SKUs - RTB
var 12b6bf05 *|CONST - Site Name_Site Locale
var 12f7bb55 *|CJS - Page Category
var 130ebcf9 MP|CONST - Google Ads - Label - ATC
var 13874d78 LF|DLV - adsLimit
var 141f59d8 *|CJS - Email Preference Toggle
var 141fd390 *|CONST - FB Agent
var 1428491a *|DLV - visitorLocation
var 1478afb1 LF|CJS - Child Product SKUs
var 17abd070 LF|CONST - OneLink - App Banner Selector
var 181177f4 LF|URL - Host (Strip www.)
var 18927461 *|CJS - Meta - Content IDs CSV
var 191146e9 LF|CONST - sdkHash
var 192265bc *|JSV - navigator.userAgent
var 1935c541 MP|URL - Query - ranSiteID
var 1a312420 LF|COOKIE - OptanonAlertBoxClosed
var 1a53a3d6 LF|LT - first_party_collection
var 1ca1f90c LF|LT - Looks Like Social Circle Town Bot Traffic
var 21c72047 *|CJS - Meta - Content IDs
var 21f3095b *|COOKIE - _dyid
var 2362c8a4 MP|DOM - Loyalty Consent Value
var 24df221c *|CJS - Meta - Contents Array
var 258b1eb7 *|DLV - filter
var 25a20d7a LF|CJS - Phone Number
var 25d374d2 *|CJS - Google Ecomm Total Value
var 2658fac7 *|CJS - DY - BasketItems
var 270583bf *|CJS - Product Page Product Type
var 271b1435 MP|CONST - GA4 - Measurement ID
var 27693510 LF|URL - Query - fbclid
var 27b9c66e *|DLV - pageCategory
var 288e869d *|CJS - Product Page Product ID - ProdId From URL
var 28dae443 *|CJS - Google Ecomm Pagetype
var 2a25a06a *|DLV - pageAttributes.0.currency
var 2a86c6a8 MP|CONST - Contentsquare Tag ID
var 2b96a874 LF|CJS - Screenres
var 2e403e67 *|DLV - gtm.start
var 308bb59a MP|CJS - Non-Consent Radio Checked.
var 31611145 *|DLV - ecommerce.items.0.item_category
var 31a39cea *|DLV - productDetails
var 31f7e290 MP|DLV - search_term - DY - Search Term
var 3252a7b3 *|CJS - Event - Event Label
var 3267c3f7 LF|CONST - bvInstance
var 353328a3 LF|CJS - Criteo - Basket Array
var 36cbcf93 LF|RT - ProdId From URL
var 36e83214 MP|CJS - Event - Event Label Array
var 36f5c18a LF|DLV - flixDistributorId
var 3747de23 MP|DLV - pageAttributes
var 3881fdee *|CJS - URL Snippet Start
var 3961f152 *|DLV - optanonAction
var 3a1b7946 *|CJS - Getting Brand Name
var 3a65943a LF|DLV - brandContentTarget
var 3c1c3db8 *|CJS - Event - Event Action
var 3d459213 LF|COOKIE - chumewe_sess
var 3fdeab3d *|CJS - Currency
var 40a76f40 LF|DLV - productTrustBadgeTarget
var 415cd5d8 *|CJS - ChatGPT Ads - Contents Array
var 4220e6ae *|CJS - URL Snippet End
var 4238ace4 LF|CONST - Contentsquare Tag ID
var 43d53ad1 LF|CONST - GA4 - Measurement ID
var 455e8d31 MP|DLV - pageAttributes.0.experiments.0
var 4752db92 *|CE - Event
var 477e94a1 MP|DLV - ecommerce.currencyCode
var 4aefadd6 MP|CJS - Meta - Content IDs CSV (Only For Wishlist)
var 4b199b26 LF|CJS - Add To Basket Sku
var 4c3fc6c9 LF|CJS - Experiment AI Chatbot
var 4d0716ab *|DLV - visitorLoginState
var 4d091502 *|COOKIE - _derived_epik
var 4f5143c4 *|COOKIE - en_currency_V6
var 4fe46a33 LF|COOKIE - ab
var 50143994 *|DLV - validation_errors
var 5101e5b9 *|DLV - coupon_code
var 5278042d *|RT - Listrak - Merchant ID
var 56c3f25c *|CJS - items.length
var 5703529b *|COOKIE - affil_V6
var 581cade7 LF|DLV - reviewsTarget
var 58b6696f LF|URL - Query - bvEnvironment
var 59459310 LF|AEV - Url
var 5dc3bb61 LF|LT - AppNexus - Banner Pixel ID
var 5fd33f89 *|DLV - visitorType
var 5fe862ad LF|CJS - AB Test Cookie
var 62996151 LF|URL - Query - utm_campaign
var 637c1178 LF|DLV - ATBOEnabled
var 647033de *|LT - Meta - Lead Type
var 65aed72a *|URL - Query - utm_source
var 67346fa0 *|DLV - visitorExistingCustomer
var 679707fd *|COOKIE - actualOptanonConsent
var 68795ac5 *|DLV - OnetrustActiveGroups
var 6a5f09f7 LF|DLV - pageAttributes.0.experiments
var 6d68b122 *|DLV - ecommerce.items.0.item_name
var 6e37c494 *|DLV - ecommerce.items.0.price
var 726b28be LF|CJS - Marketing Cookies Allowed
var 72dfbe13 *|LT - Coupon Code Event
var 72e3af1a *|DLV - ecommerce.items.0.quantity
var 73a1b358 MP|LT - Blog Subsite
var 74dda251 *|COOKIE - nl_currency_V6
var 765adc06 LF|CJS - Reddit Products
var 76f88082 *|DOM - Marketing Consent Value
var 78cebdf6 *|CJS - Event ID + Product ID
var 7a87c48b *|DLV - ecommerce
var 7fbc3acc *|COOKIE - de_currency_V6
var 809cfdad *|CJS - Product Page Product Status
var 811c0574 *|DLV - ecommerce.value
var 81797ed0 *|DLV - pageAttributes[0].server
var 8189317b LF|DLV - variantId
var 83f50d6e LF|COOKIE - ab_GTM
var 8597e4c1 *|DLV - visitorEmailAddress
var 86eac013 *|DLV - basketTotal
var 87b48ac8 *|LT - DY - Section ID Table
var 8b937981 *|URL - Full URL
var 8c8da82a *|DLV - pageAttributes.0.site
var 8cd0391d MP|CJS - Experiment Values
var 8d098170 LF|DLV - productProofPointsTarget
var 8d113a18 *|DLV - search_results
var 8dcd8233 *|DLV - pageAttributes.0.locale
var 8e5e81ec *|CJS - DY - SDKUrl1
var 8e6388fb *|DLV - basketProducts
var 915e86a5 *|CJS - DY - SDKUrl2
var 9330cc36 LF|CJS - DY - Context Data
var 98ce1cec LF|DLV - siteSearchTerm
var 9b889c8d MP|CJS - Site Subsite
var 9e636516 LF|DLV - summaryTarget
var a2f8e482 *|COOKIE - chumewe_user
var a3cf9767 *|DLV - eventData
var a45b480f LF|DLV - quickBuyButtonText
var a54501df *|DLV - productDetails.1.productBrand
var a5e75fd7 *|DLV - visitorId
var a9c4f4cd LF|DLV - brandContentBarcode
var af17fd5a LF|DLV - sku
var af7b490e *|DLV - transactionId
var b1144bac MP|CJS - Blog Short URL
var b3c85554 *|CJS - Is JS Enabled
var b3f0bdbb *|CJS - Visit ID
var b519adcb MP|CJS - AI Shopping Assistant Experiment Present - fuel_coach_experiment_wave_01
var b722a8dc MP|UNDEF - Undefined
var b7c813b7 LF|CJS - User ID Top Domain v2 || MP|Custom JS - User ID Top Domain v2
var b9944285 *|URL - Query - gclid
var ba82570a MP|CJS - Search Page Rel - Max 5
var bacec832 MP|URL - Query - disabledTag
var bb029a39 LF|DLV - brandContentLanguage
var c363060d *|DLV - threat_group
var c3d51fcc *|CJS - Performance And Analytics Tracking Allowed
var c582cb4c *|DLV - ecommerce.items.0.item_id
var c8ac34ab LF|DLV - transactionProducts
var cb869151 *|DLV - ecommerce.items
var cd1e2b0d MP|RT - ProdId From URL
var ce55c9a8 LF|DLV - loadReviewsFromGTM
var d0090cc8 LF|CJS - Checkout Product Titles No Spaces
var d1dc95e4 LF|CONST - accessToken
var d2012474 MP|CJS - DY - Context Data
var d2be5920 LF|DLV - quickBuyButtonClass
var d4b3124b *|DLV - pageCrumbs
var d532750b MP|URL - Query - rctxt
var d697d91d *|DLV - reEngagementUserId
var d72cc64c LF|DLV - productImageRatio
var d83e1c0f LF|DLV - flexPayTagEnabled
var d87ae193 LF|DLV - siteID
var d909057d MP|CJS - Loyalty Preference Toggle
var da680b0d *|CJS - User Agent Parser
var dc1b2aaa MP|CJS - Criteo - Basket Array
var dc71cbb4 *|CJS - Google Ecomm Prodid
var dd7fe3c1 MP|RT - UserID Type
var de31a5be *|DOM - Email Marketing Consent Value
var de348482 *|DLV - ecommerce.items.0.item_brand
var dfc4bdcb *|CJS - Event ID
var dfe67bdf *|CJS - Product Page Product ID
var e13ac8da MP|CJS - AI Shopping Assistant Experiment Present
var e1e8de90 LF|CJS - Checkout Product Quantities
var e210a8d7 LF|DLV - locale
var e2f7a288 *|DLV - search_term
var e6de8199 *|CJS - Main Domain
var e8e23d9d LF|CONST - TTD - Tracker ID
var ebd49e76 LF|DLV - path
var ebe0a1f3 *|URL - Path
var eddf5d1d MP|CJS - YouTube Is Present
var ef5114c4 *|GA4 - Event Setting Variable
var f071cfa3 LF|CJS - Checkout Product SKUs
var f08fb354 LF|CJS - Is Regenerate Product
var f15ce1c1 LF|DLV - ecommerce.currencyCode
var f2562ebf MP|COOKIE - platformTypeGTM
var f32005c0 *|DLV - pageCrumbs.0
var f3423303 LF|DLV - questionsTarget
var f4200753 *|DLV - pageCrumbs.1
var f456b903 *|DLV - event_name
var f56e9adc *|CJS - visitorEmailAddress - SHA256
var f5e69208 *|CJS - TikTok Product Details
var f8982cd7 LF|DLV - inlineRatingsTarget
var fa0b6d10 *|DLV - pageAttributes.0.pageTemplatePrefix
var fa996830 MP|DLV - transactionCurrency
var fbe6423a *|CJS - ecommerce.items.0.price
var fd8c6cdf *|CJS - Basket Items QTY
var fed13bc3 LF|DLV - vipPricingEnabled
var ffca573b *|DLV - eventData.eventAction
'''   # <tag|tri|var> <set-up hash> <MP|LF|*>|<name>  (two brands with different names: ' || ' between them)
REFERENCE = {}
for _l in REFERENCE_LINES.strip().splitlines():
    _k, _h, _v = _l.split(' ', 2)
    REFERENCE.setdefault({'tag': 'tag', 'tri': 'trigger', 'var': 'variable'}[_k], {})[_h] = _v
REFERENCE_BRAND = {'MP': 'Myprotein', 'LF': 'Lookfantastic', '*': 'Myprotein and Lookfantastic'}

def split_camel(w):
    """'viewBasket' -> 'view Basket', 'AddToCart' -> 'Add To Cart'; 4+ humps stay as written (SponsoredAdsBannerRendered)"""
    w = str(w)
    if not re.fullmatch(r'[A-Za-z]+', w) or w.isupper() or not re.search(r'[a-z][A-Z]', w): return w
    parts = re.findall(r'[A-Z]+(?![a-z])|[A-Z]?[a-z]+', w)
    return w if len(parts) >= 4 or ''.join(parts) != w else ' '.join(parts)

def tc_word(x):
    """one word in Title Case: plain words get a capital first letter; codes, keys and acronyms stay as written"""
    if not x or re.search(r'[_.\d/@#:=$*\\|\[\]{}]', x) or (len(x) > 1 and x.isupper()) or re.search(r'[a-z][A-Z]', x): return x
    if x.lower() == 'id': return 'ID'
    m = re.search(r'[A-Za-z]', x)
    return x[:m.start()] + x[m.start()].upper() + x[m.start() + 1:] if m else x

def title_case(s):
    """'Sign up for alert - add to cart (opt in)' -> 'Sign Up For Alert - Add To Cart (opt in)': text inside brackets is kept as written"""
    s = str(s).replace('–', '-').replace('—', '-')
    out = []
    for part in re.split(r'(\([^()]*\))', s):
        if part.startswith('(') and part.endswith(')'): out.append(part)
        else: out.append(re.sub(r'[^\s]+', lambda m: tc_word(m.group(0)), part))
    return ''.join(out)

def nice(s):
    """event-style text -> 'Add To Cart': no underscores, camelCase split, every word with a capital first letter"""
    w = [y for x in str(s).replace('_', ' ').split() for y in (split_camel(x) if split_camel(x).split()[0].lower() in EVENT_VERBS else x).split()]
    return title_case(' '.join(w))

TAG_WORDS = [(r'(?i)^ATC$', 'Add To Cart'), (r'(?i)\bATC\b(?=\s*\(|$)', 'Add To Cart'), (r'(?i)\bCat Page\b', 'Category Page'),
             (r'(?i)^Base - PageView$', 'PageView')]
EVENT_VERBS = {'view', 'add', 'page', 'remove', 'begin', 'complete', 'initiate', 'search', 'sign', 'start', 'select', 'apply', 'submit', 'click',
               'purchase', 'subscribe', 'contact', 'find', 'schedule', 'customize', 'donate', 'place', 'organic', 'items', 'contents', 'checkout', 'lead'}
KEEP_TOKENS = {'PageView', 'cHTML'}   # Meta's standard event name stays as written

def tidy_tag_action(act):
    """tag action: event names from code in plain words ('viewBasket' -> 'View Basket', 'items_added' -> 'Items Added'),
    'ATC' -> 'Add To Cart', 'App (add_to_cart)' -> 'Add To Cart (app)', the same words said twice only once"""
    a = str(act)
    for rx, to in TAG_WORDS: a = re.sub(rx, to, a)
    a = re.sub(r'(?i)^App\s*\(([^()]+)\)$', lambda m: nice(m.group(1)) + ' (app)', a)
    a = re.sub(r'(?i)^App (.+)$', lambda m: m.group(1) + ' (app)', a) if re.match(r'(?i)^App Base', a) else a
    segs, keys = [], []
    for seg in re.split(r'\s+-\s+', a):
        words = []
        for w in re.split(r'(\([^()]*\)|\s+)', seg):
            if not w or w.isspace() or w.startswith('('): words.append(w); continue
            if w in KEEP_TOKENS: words.append(w)
            elif re.fullmatch(r'[a-z]+(?:_[a-zA-Z]+)+', w): words.append(nice(w))
            elif re.fullmatch(r'[A-Za-z]+', w) and split_camel(w).split()[0].lower() in EVENT_VERBS: words.append(title_case(split_camel(w)))
            else: words.append(w)
        seg = re.sub(r'\s{2,}', ' ', ''.join(words)).strip()
        k = re.sub(r'[\W_]+', '', seg.lower())
        if seg and k not in keys: segs.append(seg); keys.append(k)
    return ' - '.join(segs)

GA4_ECOM = {'add_to_cart', 'remove_from_cart', 'view_item', 'view_item_list', 'select_item', 'view_cart', 'begin_checkout', 'add_shipping_info',
            'add_payment_info', 'purchase', 'refund', 'add_to_wishlist', 'view_promotion', 'select_promotion', 'view_search_results', 'search', 'login', 'sign_up'}
SUB_EVENT_VAR = re.compile(r'(?i)event.?name|event.?action|event.?category|ecommerce.?event|optanonAction|\baction\b')
PAGE_VAR = re.compile(r'(?i)page|path|url|host|categor|template|crumb|listpage|search|user.?agent|location|query|referrer|click|utm|gclid|fbclid')
GATE_VAR = re.compile(r'(?i)\bID\b|\bId\b|account|merchant|pixel|enabled|_used|\bOT\b')

def var_words(l):
    """'{{DLV - pageCategory}}' -> 'Page Category', '{{LT - TikTok - ID}}' -> 'TikTok ID', '{{DLV - pageAttributes.0.locale}}' -> 'Locale'"""
    s = norm(strip_prefix(str(l).replace('{', '').replace('}', ''), VAR_PREFIX))
    if re.search(r'(?i)locale', s): return 'Locale'
    if re.search(r'(?i)user\s*agent', s): return 'User Agent'
    if re.fullmatch(r'(?i)url|url - url|full url', s): return 'URL'
    s = re.sub(r'(?i)^Query - ', 'URL Query - ', s) if re.match(r'(?i)^Query - ', s) else s
    s = re.sub(r'(?i)\s+-\s+(ID)\b', r' \1', s)
    if '.' in s and ' ' not in s: s = s.rsplit('.', 1)[-1]
    return title_case(' '.join(split_camel(w) for w in s.replace('_', ' ').split()))

def value_words(r, keep_raw=False):
    """a condition value in words, or '' when it is a pattern too complex to read ('^/basket$' -> 'Basket')"""
    v = re.sub(r'^\^|\$$', '', str(r).strip()).strip().replace('\\', '')
    if not v: return ''
    v = short(v, 45)
    if keep_raw: return v
    if '|' in v and not (v.startswith('(') and v.endswith(')')): v = f'({v})'   # alternatives stay together: '(/search/|/c/)'
    return v

def vendor_own(conds, vendor):
    """the trigger is the vendor's own: its event, its ID / cookie / variable, or a value only it uses names the vendor"""
    if not vendor: return False
    text = ' '.join(str(x) for c in conds for x in cond_parts(c)[1:3])
    rx = next((r for v, r in VENDOR_RX if v == vendor), None)
    if rx and rx.search(text): return True
    words = [w for w in [vendor] + ALIASES.get(vendor, []) if len(w) > 1]
    return any(re.search(r'(?i)(?<![A-Za-z])' + re.escape(w) + r'(?![a-z])', text) for w in words)

def compose_trigger(conds, t, exc):
    """(event, [parts]) read from the conditions: 'ecom_event (add_to_cart)', ['Page Category - Home', 'Locale (en_GB)']"""
    ev, sub, parts, loc, npage = '', '', [], '', 0
    for c in conds:
        op, l, r, neg = cond_parts(c)
        if '_event' in l:
            if r not in ('.*', '.+') and not neg: ev = re.sub(r'^\^|\$$', '', str(r))
            continue
    for c in conds:
        op, l, r, neg = cond_parts(c)
        if '_event' in l: continue
        rv = str(r).strip(); lw = var_words(l)
        cc = consent_cat(l, r)
        if cc and not exc: continue                              # consent is the ending, not the action
        if not sub and not neg and op in ('EQUALS', 'CONTAINS', 'MATCH_REGEX', 'STARTS_WITH') and SUB_EVENT_VAR.search(l) and rv:
            sub = re.sub(r'^\^|\$$', '', rv); continue
        if rv.lower() == 'undefined':
            if not exc and GATE_VAR.search(lw): continue        # 'TikTok ID is not undefined' only switches the tag on
            parts.append(f'{lw} Is Not Undefined' if (neg != (op not in ('EQUALS', 'CONTAINS', 'MATCH_REGEX'))) else f'{lw} Undefined'); continue
        if rv.lower() in ('true', 'false') or (cc and exc):
            if not exc and (GATE_VAR.search(lw) or not PAGE_VAR.search(lw)): continue
            if '|' in rv: parts.append(f"{lw} ({' / '.join(x.strip(' ()^$') for x in rv.split('|'))})"); continue
            pos = (rv.lower() == 'true') != neg
            parts.append(lw if pos else f'{lw} False'); continue
        if neg: continue
        if lw == 'Locale':
            val = value_words(rv, keep_raw=True)
            if val and not loc: loc = val
            continue
        if not exc and (GATE_VAR.search(lw) or not PAGE_VAR.search(lw)): continue
        val = value_words(rv)
        if val and (exc or npage == 0): parts.append(f'{lw} {val}' if val.startswith('(') else f'{lw} - {val}'); npage += 1
    if loc:
        if exc: parts.append(f'Locale ({loc})')
        else:
            cc_ = loc.split('_')[-1] if re.fullmatch(r'[a-z]{2}_[A-Z]{2}', loc) and not loc.startswith('zh_') else loc   # 'en_GB' -> 'GB'
            if parts: parts[-1] += f' ({cc_} only)'
            else: parts.append(f'Locale ({cc_} only)')
    if sub:
        ev = f'{ev} ({sub})' if (sub in GA4_ECOM and sub != 'sign_up' and sub != 'login') or not ev else f'{ev} - {nice(sub)}'
    return ev, parts

def clean_event_text(s):
    """'errors - ecom_event (view_item) - ecom_event - view_item' -> 'View Item' (no wrappers, no brackets, no repeats)"""
    s = re.sub(EVENT_WRAPPERS, '', re.sub(r'^\s*(?:errors|Events)\s*(?:-\s*|$)', '', str(s)))
    segs = []
    for seg in re.split(r'\s+-\s+', s):
        seg = re.sub(r'[()]', ' ', seg).strip(' -')
        seg = nice(seg) if seg else ''
        if seg and seg.lower() not in [x.lower() for x in segs]: segs.append(seg)
    return ' - '.join(segs)
CONSENT_TAIL = re.compile(r'(?:(?:^|\s*-\s*)(?:MKT|ANL|FUNC))+$')

def std_core(old, kind):
    """strip the parts this script adds, so a renamed file renamed again gives the same names"""
    s = NUM_SUFFIX.sub('', str(old)).strip()
    if kind == 'tag': s = re.sub(r'^([^-]{1,39}[^-\s])- (?=\S)', r'\1 - ', s)
    if kind == 'tag':
        m = STD_TAG.match(s)
        if m: s = s[m.end():]
        else:
            m = STD_ANY.match(s) or STD_UTIL.match(s)
            if m: s = s[m.end():]
    elif kind == 'trigger':
        m = STD_TRIG.match(s)
        if m: s = s[m.end():]
    if kind == 'variable': return s
    return re.sub(r'\s*-\s*(?:MKT|ANL|FUNC)(?=\s*-)', '', CONSENT_TAIL.sub('', s)).strip()

def split_std_trig(s):
    """'Xandr - WL - Page Path - Basket - MKT' -> (False, 'Xandr', 'WL'); None when not in the standard format"""
    m = STD_TRIG.match(s)
    if not m: return None
    g = m.group(0)[:-3]; exc = g.lower().startswith('exclude - '); g = g[10:] if exc else g
    for c in sorted(set(TRIG_CODE.values()) | set(OLD_TRIG_CODES) | {'Consent Initialization', 'Initialization'}, key=len, reverse=True):
        if g.lower() == c.lower() or g.lower().endswith(' - ' + c.lower()):
            return exc, g[:len(g) - len(c)].strip(' -'), c
    return None

def std_trig_kept(old, new):
    """re-run: the old trigger name is already in the standard format with the same type (and same vendor, or no vendor) - the user's own
    words are kept (Title Case only); not when it claims a consent ending the set-up does not have"""
    o = NUM_SUFFIX.sub('', str(old)).strip()
    po, pn = split_std_trig(o), split_std_trig(str(new))
    if not po or not pn or po[0] != pn[0] or po[2].lower() != pn[2].lower(): return ''
    if po[1] and pn[1] and po[1].lower() != pn[1].lower(): return ''
    tail = lambda s: set(re.findall(r'\b(MKT|ANL|FUNC)\b', s))
    if tail(o) - tail(str(new)): return ''
    return title_case(o)

def std_tag_kept(old, new, vendor):
    """re-run: an old tag name already in the standard format with the same 'Vendor - Type - ' start keeps the user's words
    (event words tidied: 'viewItem' -> 'View Item'); 'SA360 - Floodlight - ...' (a vendor alias in front) is kept too"""
    o = std_tag_name(NUM_SUFFIX.sub('', str(old)).strip())
    for al in ALIASES.get(vendor, []):
        if al.lower() != str(vendor).lower() and o.lower() == f'{al} - {new}'.lower(): return title_case(o)
    mo, mn = STD_TAG.match(o), STD_TAG.match(str(new))
    if not mo or not mn or mo.group(0).rstrip(' -').lower() != mn.group(0).rstrip(' -').lower() or len(o) <= len(mo.group(0)): return ''
    return mo.group(0) + tidy_tag_action(title_case(o[len(mo.group(0)):]))

def std_tag_name(name):
    """an older standard tag name brought up to date: HTML -> cHTML, no consent ending"""
    name = re.sub(r'^([^-]{1,39}[^-\s])- (?=\S)', r'\1 - ', str(name))
    s = re.sub(r'^([^-]{2,40}?) - (?:HTML|cHTML)(?= - |$)', lambda m: m.group(1) + ' - ' + TAG_TYPE_SHORT['html'], str(name))
    return re.sub(r'\s*-\s*(?:MKT|ANL|FUNC)(?=\s*-|\s*\(\d+\)$|$)', '', s).strip()

def keep_existing(old, new):
    """old name already starts with the standard name (plus the user's own detail): keep it"""
    o = NUM_SUFFIX.sub('', str(old)).strip()
    if o.lower() == new.lower(): return new
    if sorted(o.lower().split(' - ')) == sorted(new.lower().split(' - ')): return o
    if not o.lower().startswith(new.lower() + ' - '): return new
    have = set(re.findall(r'\b(MKT|ANL|FUNC)\b', new))
    return new if set(re.findall(r'\b(MKT|ANL|FUNC)\b', o[len(new):])) - have else o

def tidy_action(core, vend, label, long_label, others=()):
    """trigger action: no consent words, no vendor words (the vendor goes first; a shared trigger names no vendor), no trigger-type words, nothing said twice"""
    aliases = sorted({a for v in ([vend] if vend else []) + list(others) for a in [v, *ALIASES.get(v, [])]} - {''}, key=len, reverse=True)
    skip = {re.sub(r'[\W_]+', '', label.lower()), re.sub(r'[\W_]+', '', long_label.lower())}
    segs, keys = [], []
    for seg in re.split(r'\s+-\s*|\s*-\s+', str(core)):
        x = seg.strip()
        if re.fullmatch(r'(?i)MKT|ANL|FUNC', x): continue
        for al in aliases: x = re.sub(r'(?i)(?:\b(?:for|by|via)\s+)?(?<![\w])' + re.escape(al) + r'(?![\w])', '', x)  # 'for GA4' goes with GA4
        x = re.sub(r'\(\s*\)', '', x); x = re.sub(r'\s{2,}', ' ', x).strip(' -')
        k = re.sub(r'[\W_]+', '', x.lower())
        if not k or k in skip or any(k in q for q in keys): continue
        for i, q in enumerate(keys):  # a later, more specific part replaces an earlier one it contains
            if q in k: segs[i] = None; keys[i] = ''
        segs.append(x); keys.append(k)
    out = ' - '.join(x for x in segs if x)
    return out or norm(core)

def find_unused(cv):
    """triggers and variables nothing in use depends on (all tags count as in use, paused ones too)"""
    tags, trigs, vars_ = cv.get('tag', []) or [], cv.get('trigger', []) or [], cv.get('variable', []) or []
    def trig_refs(o):
        out = []
        if isinstance(o, dict):
            for k, v in o.items():
                if k.endswith('TriggerId') or k == 'triggerIds': out += [str(x.get('value', x)) if isinstance(x, dict) else str(x) for x in (v if isinstance(v, list) else [v])]
                else: out += trig_refs(v)
        elif isinstance(o, list):
            for v in o: out += trig_refs(v)
        return out
    used_t = set(trig_refs(tags)) | set(trig_refs(cv.get('zone', []) or []))
    by_id = {str(t['triggerId']): t for t in trigs}
    todo = list(used_t)
    def members(t):
        return [str(x.get('value')) for p in t.get('parameter', []) or [] if p.get('key') == 'triggerIds' for x in p.get('list', []) or []]
    while todo:  # members of trigger groups that are in use
        t = by_id.get(todo.pop())
        if t and t.get('type') == 'TRIGGER_GROUP':
            for m in members(t):
                if m not in used_t: used_t.add(m); todo.append(m)
    refs = lambda o: set(re.findall(r'\{\{([^{}]+)\}\}', json.dumps(o, ensure_ascii=False)))
    used_v = refs(tags) | refs([t for t in trigs if str(t['triggerId']) in used_t])
    for k in ('client', 'transformation', 'zone'): used_v |= refs(cv.get(k, []) or [])
    by_name = {v['name']: v for v in vars_}
    todo = list(used_v)
    while todo:  # variables used by variables that are in use
        v = by_name.get(todo.pop())
        if v:
            for r in refs(v) - used_v: used_v.add(r); todo.append(r)
    return ([t for t in trigs if str(t['triggerId']) not in used_t], [v for v in vars_ if v['name'] not in used_v])

MERGE_IGNORE = {'accountId', 'containerId', 'fingerprint', 'parentFolderId', 'notes', 'name', 'path', 'tagManagerUrl', 'workspaceId',
                'tagId', 'triggerId', 'variableId', 'monitoringMetadata', 'monitoringMetadataTagNameKey'}

def merge_identical(cv):
    """Items with exactly the same set-up are merged: the first one is kept, every reference to a copy now points to it, the copy is deleted.
    Paused tags are never merged. Returns [(kind, id, name, type, kept name)]."""
    tags, trigs, vars_ = cv.get('tag', []) or [], cv.get('trigger', []) or [], cv.get('variable', []) or []
    vmap, tmap, gmap = {}, {}, {}  # variable name -> kept name, trigger id -> kept id, tag name -> kept name
    def canon(o):
        if isinstance(o, dict): return {k: canon(v) for k, v in o.items()}
        if isinstance(o, list): return [canon(v) for v in o]
        if isinstance(o, str): return re.sub(r'\{\{([^{}]+)\}\}', lambda m: '{{' + vmap.get(m.group(1), m.group(1)) + '}}', o)
        return o
    def key(x, kind):
        d = {k: v for k, v in x.items() if k not in MERGE_IGNORE}
        if kind == 'trigger' and x.get('type') == 'TRIGGER_GROUP':
            d['parameter'] = [dict(p, list=sorted([dict(i, value=tmap.get(str(i.get('value')), str(i.get('value')))) for i in p.get('list', []) or []], key=lambda i: i['value']))
                              if p.get('key') == 'triggerIds' else p for p in d.get('parameter', []) or []]
        if kind == 'tag':
            for f in ('firingTriggerId', 'blockingTriggerId'):
                d[f] = sorted({tmap.get(str(i), str(i)) for i in x.get(f, []) or []})
        return json.dumps(canon(d), sort_keys=True, ensure_ascii=False)
    # the item kept is the one live tags use: live first, then items used only by paused tags
    live_t = {str(i) for g in tags if not g.get('paused') for f in ('firingTriggerId', 'blockingTriggerId') for i in g.get(f, []) or []}
    tby = {str(t['triggerId']): t for t in trigs}; todo = list(live_t)
    while todo:
        t = tby.get(todo.pop())
        for p in (t or {}).get('parameter', []) or []:
            if p.get('key') == 'triggerIds':
                for i in p.get('list', []) or []:
                    if str(i.get('value')) not in live_t: live_t.add(str(i.get('value'))); todo.append(str(i.get('value')))
    rx = lambda o: {m for s_ in all_strings(o) for m in re.findall(r'\{\{([^{}]+)\}\}', s_)}
    vby = {v['name']: v for v in vars_}
    live_v = set().union(*[rx(g) for g in tags if not g.get('paused')], *[rx(t) for t in trigs if str(t['triggerId']) in live_t],
                         *[rx(cv.get(k, []) or []) for k in ('client', 'transformation', 'zone')]); todo = list(live_v)
    while todo:
        for m in rx(vby.get(todo.pop(), {})):
            if m not in live_v: live_v.add(m); todo.append(m)
    order = {'variable': sorted(vars_, key=lambda v: v['name'] not in live_v), 'trigger': sorted(trigs, key=lambda t: str(t['triggerId']) not in live_t), 'tag': tags}
    def pass_(items, kind, idk, mp, by):
        first, changed = {}, False
        for x in order[kind]:
            if kind == 'tag' and x.get('paused'): continue
            ident = str(x[by])
            if ident in mp: continue
            k = key(x, kind)
            if k in first: mp[ident] = first[k]; changed = True
            else: first[k] = ident
        return changed
    for _ in range(10):
        a = pass_(vars_, 'variable', 'variableId', vmap, 'name')
        b = pass_(trigs, 'trigger', 'triggerId', tmap, 'triggerId')
        if not (a or b): break
    for _ in range(10):  # a variable may point to a variable that was merged
        changed = False
        for n in list(vmap):
            if vmap[n] in vmap: vmap[n] = vmap[vmap[n]]; changed = True
        for n in list(tmap):
            if tmap[n] in tmap: tmap[n] = tmap[tmap[n]]; changed = True
        if not changed: break
    pass_(tags, 'tag', 'tagId', gmap, 'name')
    trig_name = {str(t['triggerId']): t['name'] for t in trigs}
    out = [('Variable', v['variableId'], v['name'], v.get('type', ''), vmap[v['name']]) for v in vars_ if v['name'] in vmap] + \
          [('Trigger', t['triggerId'], t['name'], t.get('type', ''), trig_name.get(tmap[str(t['triggerId'])], '')) for t in trigs if str(t['triggerId']) in tmap] + \
          [('Tag', g['tagId'], g['name'], g.get('type', ''), gmap[g['name']]) for g in tags if g['name'] in gmap]
    if not out: return out
    cv['variable'] = [v for v in vars_ if v['name'] not in vmap]
    cv['trigger'] = [t for t in trigs if str(t['triggerId']) not in tmap]
    cv['tag'] = [g for g in tags if g['name'] not in gmap]
    for k in ('tag', 'trigger', 'variable', 'client', 'transformation', 'zone'):
        if k in cv: cv[k] = replace_refs(cv[k], vmap, [0])
    for g in cv['tag']:
        for f in ('firingTriggerId', 'blockingTriggerId'):
            if g.get(f): g[f] = list(dict.fromkeys(tmap.get(str(i), str(i)) for i in g[f]))
        for f in ('setupTag', 'teardownTag'):
            for s_ in g.get(f, []) or []:
                if s_.get('tagName') in gmap: s_['tagName'] = gmap[s_['tagName']]
    for t in cv['trigger']:
        for p in t.get('parameter', []) or []:
            if p.get('key') == 'triggerIds':
                seen, lst = set(), []
                for i in p.get('list', []) or []:
                    v = tmap.get(str(i.get('value')), str(i.get('value')))
                    if v not in seen: seen.add(v); lst.append(dict(i, value=v))
                p['list'] = lst
    return out

# ---------------------------------------------------------------- helpers
def norm(s):
    s = str(s).replace('–', '-').replace('—', '-')   # long dashes count as '-'
    s = re.sub(r'\s*\|\s*(?![^()]*\))', ' - ', str(s)).replace(' > ', ' - ')  # '|' inside (...) is kept
    for a, b in NORM:
        s = re.sub(a, b, s)
    s = re.sub(r'\s*-\s*(-\s*)+', ' - ', s)
    s = re.sub(r'\s{2,}', ' ', s).strip(' -:_')
    return s

def strip_prefix(name, prefixes):
    s = str(name).strip(); changed = True
    while changed:
        changed = False
        for p in sorted(prefixes, key=len, reverse=True):
            m = re.match(r'^' + re.escape(p) + r'(\s*[-|:>_]\s*|\s+)', s, re.I)
            if m and len(s) > m.end():
                s = s[m.end():]; changed = True; break
    return s

def all_strings(obj):
    if isinstance(obj, dict):
        for v in obj.values():
            yield from all_strings(v)
    elif isinstance(obj, list):
        for v in obj:
            yield from all_strings(v)
    elif isinstance(obj, str):
        yield obj

def params(obj):
    """flatten GTM 'parameter' arrays to {key: value-or-structure}"""
    out = {}
    for p in obj.get('parameter', []) or []:
        k = p.get('key')
        if 'value' in p: out[k] = p['value']
        elif 'list' in p: out[k] = p['list']
        elif 'map' in p: out[k] = p['map']
    return out

def replace_refs(obj, mapping, counter):
    if not mapping: return obj
    if isinstance(obj, dict):
        return {k: replace_refs(v, mapping, counter) for k, v in obj.items()}
    if isinstance(obj, list):
        return [replace_refs(v, mapping, counter) for v in obj]
    if isinstance(obj, str) and '{{' in obj:
        def sub(m):
            old = m.group(1)
            if old in mapping:
                counter[0] += 1
                return '{{' + mapping[old] + '}}'
            return m.group(0)
        return re.sub(r'\{\{([^{}]+)\}\}', sub, obj)
    return obj

def detect_vendor(*texts):
    for t in texts:
        if not t: continue
        for v, rx in VENDOR_RX:
            if rx.search(t):
                return v
    return None

def short(s, n=40):
    s = re.sub(r'\s+', ' ', str(s)).strip()
    return s if len(s) <= n else s[:n - 1].rstrip() + '…'

def cond_parts(cond):
    """GTM condition → (op, left, right, negate)"""
    p = {x.get('key'): x.get('value') for x in cond.get('parameter', [])}
    neg = str(p.get('negate', 'false')).lower() == 'true'
    return cond.get('type', ''), p.get('arg0', ''), p.get('arg1', ''), neg

CONSENT_VAR = re.compile(r'marketing cookies allowed|marketing allowed|consent mode|consent_given|ad_storage|optanon|actual cookie consent|'
                         r'tracking allowed|functional cookies allowed|cookies allowed|didomi', re.I)

def consent_cat(left, right):
    l, r = left.lower(), str(right).lower()
    if not CONSENT_VAR.search(l): return None
    if 'marketing' in l or 'advertis' in l or 'ad_storage' in l or 'c0004' in r or 'consent_given' in l: return 'MKT'
    if 'analytic' in l or 'performance' in l or 'c0002' in r: return 'ANL'
    if 'functional' in l or 'c0003' in r: return 'FUNC'
    return 'MKT'

def var_setting_of(vr):  # a setting that changes what the variable returns: default value / format value
    p = params(vr); fv = vr.get('formatValue') or {}
    if str(p.get('setDefaultValue', '')).lower() == 'true':
        d = str(p.get('defaultValue', '') or '')
        return 'Default ' + (d if d and len(d) <= 20 and '{{' not in d else 'Empty' if not d else 'Value')
    cu = (fv.get('convertUndefinedToValue') or {}).get('value') if isinstance(fv.get('convertUndefinedToValue'), dict) else None
    if cu is not None: return 'Undefined to ' + (str(cu) if cu and len(str(cu)) <= 20 else 'Empty')
    if fv: return 'Formatted'
    return ''

# ---------------------------------------------------------------- tag naming
TRACK_RX = [
    r"fbq\(\s*['\"](?:track|trackCustom)['\"]\s*,\s*['\"]([\w ]+)", r"ttq\.track\(\s*['\"](\w+)", r"snaptr\(\s*['\"]track['\"]\s*,\s*['\"](\w+)",
    r"pintrk\(\s*['\"]track['\"]\s*,\s*['\"](\w+)", r"rdt\(\s*['\"]track['\"]\s*,\s*['\"](\w+)", r"twq\(\s*['\"](?:event|track)['\"]\s*,\s*['\"]([\w-]+)",
    r"uetq\.push\(\s*['\"]event['\"]\s*,\s*['\"](\w+)", r"criteo_q\.push\([^)]*?event\s*:\s*['\"](\w+)", r"DY\.API\(\s*['\"]event['\"]\s*,\s*\{\s*name\s*:\s*['\"]([^'\"]+)",
    r"_uxa\.push\(\s*\[\s*['\"](\w+)", r"_ltk\.(\w+\.\w+)", r"window\._lt\(\s*['\"]send['\"]\s*,\s*['\"](\w+)",
]
TRACK_RX = [re.compile(x) for x in TRACK_RX]
LISTRAK_ACTION = {'Activity.AddProductBrowse': 'Product Browse', 'Alerts.AddAlertWithIdentifiers': 'Sign Up For Alert', 'SCA.Update': 'Email Capture'}
TEMPLATE_EVENT_KEYS = ['eventName', 'event_name', 'eventType', 'event', 'standardEventName', 'eventId', 'tagType', 'type']

def tag_action(tag, vendor, ttype, tname, old_rest):
    p = params(tag); t = tag.get('type', '')
    if t == 'gaawe':
        ev = str(p.get('eventName', ''))
        if ev and '{{' not in ev:
            if ev.lower() in ('errors', 'error', 'exception'):  # generic event: name it from its 'type' parameter
                rows = [{m.get('key'): m.get('value') for m in r.get('map', [])} for r in p.get('eventSettingsTable') or [] if isinstance(r, dict)]
                ty = next((r.get('parameterValue') for r in rows if r.get('parameter') == 'type' and '{{' not in str(r.get('parameterValue'))), '')
                return nice(ty) if ty else (clean_event_text(old_rest) or nice(ev)), 'config'
            return nice(ev), 'config'
        return (clean_event_text(old_rest) or 'Events'), 'name'
    if t in ('googtag', 'gaawc'):
        return 'Configuration', 'config'
    if t == 'gclidw': return '', 'config'
    if t == 'sp':
        a = old_rest if old_rest and not re.search('remarketing', old_rest, re.I) else ''
        return (clean_event_text(a) if re.search(r'_|' + EVENT_WRAPPERS, a) else a), 'config'
    if t == 'awct':
        cid = str(p.get('conversionId', '') or '')
        yt = re.search(r'(?i)youtube\s*micro\s*conversion', old_rest)
        what = re.sub(r'(?i)\(?\s*youtube\s*micro\s*conversion\s*\)?|\(\s*ID\s*\d+\s*\)|\b(?:Template|Conversion|Google Ads)\b|\b\d{6,}\b|\bPage ?view\s*>?', ' ', old_rest)
        what = norm(re.sub(r'\s*-\s*(?:-\s*)+', ' - ', what)).strip(' ->')
        what = re.sub(r'(?i)^Product$', 'Product Page', what)
        kind = 'YouTube Microconversion' if yt else 'Conversion'
        return kind + (f' - {cid}' if cid.isdigit() else '') + (f' - {nice(what) if "_" in what else what}' if what else ''), 'config'
    if t in ('flc', 'fls'):
        a = strip_prefix(old_rest, ['Counter', 'Sales', 'Sales Tag'] + AGENCIES)
        for ag in AGENCIES: a = re.sub(r'\s*-?\s*\b' + re.escape(ag) + r'\b\s*-?\s*', ' - ', a).strip(' -')
        return (norm(a) or str(p.get('activityTag') or '')), 'config'
    code = ' '.join(all_strings(tag.get('parameter', [])))
    if vendor == 'Google Ads':  # Custom HTML Google Ads tags: conversion vs remarketing, from the code
        cid = re.search(r'google_conversion_id\s*=\s*[\'"]?(\d+)', code)
        if re.search(r'google_remarketing_only\s*=\s*true', code):
            rest = re.sub(r'^(Google\s+)?(Remarketing\s*-?\s*)?', '', old_rest, flags=re.I).strip(' -')
            return 'Remarketing' + (f' - {rest}' if rest else ''), 'code'
        if cid: return f'Conversion - {cid.group(1)}', 'code'
    if vendor == 'Criteo':  # the event after the set* calls says what the tag does
        cev = [e for e in re.findall(r"event\s*:\s*['\"](\w+)", code) if not e.startswith('set') and e != 'Product']
        if cev:
            e = cev[0]
            if old_rest.lower() == e.lower(): return old_rest, 'code'
            return {'viewPage': 'All pages', 'trackTransaction': 'trackTransaction (Conversion)'}.get(e, e), 'code'
    if vendor == 'CHEQ':
        other = next((v for v, rx in VENDOR_RX if v not in ('CHEQ', 'Utility') and rx.search(code)), '')
        if other: return other, 'code'
    evs = []
    for rx in TRACK_RX:
        evs += rx.findall(code)
    evs = [e for e in dict.fromkeys(evs) if e]
    if vendor == 'Consent':
        return (old_rest or 'Consent'), 'name'
    if vendor == 'Awin':
        if t.startswith('cvt_') and re.search(r'consent', ttype, re.I) or re.search(r'consent', old_rest, re.I): return 'Consent Signals', 'config' if t.startswith('cvt_') else 'name'
        if t.startswith('cvt_') and re.search(r'master|journey', ttype, re.I) or re.search(r'js file|\bbase\b|master', old_rest, re.I): return 'MasterTag', 'config' if t.startswith('cvt_') else 'name'
        if re.search(r'sread|conversion|sale', code + old_rest, re.I): return 'Conversion', 'code'
    if t.startswith('cvt_'):
        for k in TEMPLATE_EVENT_KEYS:
            v = p.get(k)
            if isinstance(v, str) and v and '{{' not in v and len(v) < 40:
                return norm(v) + (' - ' + old_rest if old_rest and old_rest.lower() not in v.lower() else ''), 'config'
    if vendor == 'Contentsquare' and old_rest and evs:  # _uxa commands (trackPageview, setPIISelectors…) say how, the old name says what
        return old_rest, 'name'
    if vendor == 'Listrak' and evs:
        ev = LISTRAK_ACTION.get(evs[0])
        if ev: return ev, 'code'
        if old_rest: return old_rest, 'name'
    if evs:
        ev = evs[0] if len(evs) == 1 or evs[0].lower() != 'pageview' else evs[1] if len(evs) > 1 else evs[0]
        if re.search(r"fbq\(\s*['\"]init|ttq\.load|pintrk\(\s*['\"]load|snaptr\(\s*['\"]init|rdt\(\s*['\"]init", code) and ev.lower() in ('pageview', 'page'):
            ev = 'Base - PageView'
        return ev, 'code'
    if re.search(r"fbq\(\s*['\"]init|ttq\.load|pintrk\(\s*['\"]load|snaptr\(\s*['\"]init|rdt\(\s*['\"]init", code):
        return 'Base', 'code'
    rest = old_rest or ''
    if t == 'img':
        rest = norm(re.sub(r'\s*[-|]?\s*\b(image pixel|image|pixel)\b', '', rest, flags=re.I))
    return rest, 'name'


# ---------------------------------------------------------------- import safety
GTM_BUILTINS = {'Page URL', 'Page Hostname', 'Page Path', 'Referrer', 'Event', 'Click Element', 'Click Classes', 'Click ID', 'Click Target', 'Click URL',
                'Click Text', 'Form Element', 'Form Classes', 'Form ID', 'Form Target', 'Form URL', 'Form Text', 'Error Message', 'Error URL', 'Error Line',
                'Debug Mode', 'Random Number', 'Container ID', 'Container Version', 'Environment Name', 'HTML ID', 'New History Fragment', 'Old History Fragment',
                'New History State', 'Old History State', 'History Source', 'Video Provider', 'Video URL', 'Video Title', 'Video Duration', 'Video Percent',
                'Video Visible', 'Video Status', 'Video Current Time', 'Scroll Depth Threshold', 'Scroll Depth Units', 'Scroll Direction', 'Percent Visible',
                'On-Screen Duration', 'Client Name', 'Event Name', 'Query String', 'Request Method', 'Request Path', 'Server Container ID', 'Server Container URL'}
BUILTIN_TRIGGER_IDS = {'2147479553', '2147479572', '2147479573'}  # All Pages, Consent Initialization, Initialization
TD_SECTION = re.compile(r'(___TEMPLATE_PARAMETERS___\n\n)(.*?)(?=\n\n___\w+___|\Z)', re.S)

def safe_name(s):
    """GTM-safe name: no {{ }} (would read as a variable reference), no backslash (GTM: "invalid character"), no line breaks, single spaces"""
    s = re.sub(r'[{}\\]', '', str(s)).replace('\r', ' ').replace('\n', ' ')
    return re.sub(r'\s{2,}', ' ', s).strip() or 'Unnamed'

def import_check(cv):
    """Fix what GTM refuses on import and report what needs a look. Returns [(status, item, name, issue, action)]."""
    out = []
    used_by = collections.defaultdict(list)
    for x in (cv.get('tag', []) or []) + (cv.get('variable', []) or []):
        m = re.match(r'cvt_(?:\w+_)?(\d+)$', x.get('type', '') or '')
        if m: used_by[m.group(1)].append(x)
    for ct in cv.get('customTemplate', []) or []:
        td = ct.get('templateData', '') or ''
        if '___INFO___' not in td:
            out.append(('Check', 'Template', ct.get('name', ''), 'Template has no code (template_data missing ___INFO___) – GTM refuses the whole file: "Missing section ___INFO___"',
                        'Export the container again from GTM (Admin → Export Container) so the template code is included, then re-run')); continue
        m = TD_SECTION.search(td)
        if not m: continue
        try:
            plist = json.loads(m.group(2))
        except ValueError:
            out.append(('Check', 'Template', ct.get('name', ''), 'Template fields could not be read', 'Update the template from the Gallery, then export again')); continue
        removed = []
        def strip(ps):
            keep = []
            for q in ps:
                if q.get('type') == 'HIDDEN': removed.append(q.get('name', '')); continue
                if q.get('subParams'): q['subParams'] = strip(q['subParams'])
                keep.append(q)
            return keep
        plist = strip(plist)
        if not removed: continue
        ct['templateData'] = td[:m.start(2)] + json.dumps(plist, indent=2, ensure_ascii=False) + td[m.end(2):]
        had_gallery = ct.pop('galleryReference', None) is not None  # its signature no longer matches the edited template
        js = td.split('___SANDBOXED_JS_FOR_WEB_TEMPLATE___')[-1].split('\n\n___')[0] if '___SANDBOXED_JS_FOR_WEB_TEMPLATE___' in td else ''
        for x in used_by.get(str(ct.get('templateId')), []):
            x['parameter'] = [q for q in x.get('parameter', []) or [] if q.get('key') not in removed]
        for nm in removed:
            used = re.search(r'data\s*(\.\s*' + re.escape(nm) + r'\b|\[\s*[\'"]' + re.escape(nm) + r'[\'"]\s*\])', js)
            out.append(('Fixed', 'Template', ct.get('name', ''), f'Hidden field "{nm}" – GTM refuses hidden fields on import',
                        'Removed the field' + (' – the template code reads it: update the template from the Gallery before publishing' if used
                                               else ' (the template code never uses it, so nothing changes)')
                        + ('; the Gallery link was removed because GTM rejects a changed Gallery template – it imports as a custom template, re-link it later with "Update" from the Gallery if wanted' if had_gallery else '')))
    trig_ids = {str(t.get('triggerId')) for t in cv.get('trigger', []) or []}
    for tg in cv.get('tag', []) or []:
        for k in ('firingTriggerId', 'blockingTriggerId'):
            for i in tg.get(k, []) or []:
                if str(i) not in trig_ids and str(i) not in BUILTIN_TRIGGER_IDS:
                    out.append(('Check', 'Tag', tg['name'], f'Points to trigger ID {i}, which is not in the container', 'Re-select the trigger in GTM after import'))
    known = {v['name'] for v in cv.get('variable', []) or []} | {b.get('name', '') for b in cv.get('builtInVariable', []) or []} | GTM_BUILTINS
    seen = set()
    for key, item in (('tag', 'Tag'), ('trigger', 'Trigger'), ('variable', 'Variable')):
        for x in cv.get(key, []) or []:
            for ref in re.findall(r'\{\{([^{}]+)\}\}', json.dumps(x, ensure_ascii=False)):
                if ref not in known and not ref.startswith('_') and (item, x['name'], ref) not in seen:
                    seen.add((item, x['name'], ref))
                    out.append(('Check', item, x['name'], f'Uses {{{{{ref}}}}}, which is not a variable in the container (already missing before the rename)', 'Create or enable the variable, or fix the reference'))
    for key, item in (('tag', 'Tag'), ('trigger', 'Trigger'), ('variable', 'Variable')):
        names = collections.Counter(x['name'].lower() for x in cv.get(key, []) or [])
        for n, c in names.items():
            if c > 1: out.append(('Check', item, n, f'{c} items share this name', 'Rename one of them before import'))
    return out

def set_vendors(custom):
    """the user's own vendors [(name, 'word, word')] - checked before the built-in list"""
    global VENDOR_NAMES, STD_TAG
    word_rx = lambda w: r'(?<![A-Za-z0-9])' + re.escape(w.strip()) + r'(?![A-Za-z0-9])'
    VENDOR_RX[:] = []
    ALIASES.clear(); ALIASES.update(copy.deepcopy(BASE_ALIASES))
    for name, match in custom:
        name = str(name).strip()
        if not name: continue
        words = [w.strip() for w in [name] + str(match or '').split(',') if w.strip()]
        VENDOR_RX.append((name, re.compile('|'.join(map(word_rx, words)), re.I)))
        ALIASES[name] = list(dict.fromkeys(ALIASES.get(name, []) + words))
    VENDOR_RX.extend(BASE_VENDOR_RX)
    VENDOR_NAMES = sorted({v for v, _ in VENDOR_RX} | {'Utility', 'Consent', 'Snapchat', 'Google'}, key=len, reverse=True)
    STD_TAG = re.compile(r'^(' + '|'.join(map(re.escape, VENDOR_NAMES)) + r') - (' + '|'.join(map(re.escape, TYPE_WORDS)) + r')(?: - |$)')

RULES = {}
DEFAULT_RULES = {'labels': {'html': 'cHTML', 'img': 'Image Pixel', 'template': 'Template'}, 'removeWords': ['iCrossing'],
                 'folders': {'consent': '00 Consent & CMP', 'shared': '01 Shared - Multiple Vendors', 'novendor': '02 No Vendor - Helpers'}}
def set_rules(r):
    """the team's own naming rules: tag type labels, words never kept in a name, folder names"""
    global TYPE_WORDS, STD_ANY, STD_UTIL, AGENCIES
    r = r or {}
    lab = {k: (str((r.get('labels') or {}).get(k) or '').strip() or v) for k, v in DEFAULT_RULES['labels'].items()}
    fol = {k: (str((r.get('folders') or {}).get(k) or '').strip() or v) for k, v in DEFAULT_RULES['folders'].items()}
    words = list(dict.fromkeys([w.strip() for w in DEFAULT_RULES['removeWords'] + list(r.get('removeWords') or []) if str(w).strip()]))
    RULES.clear(); RULES.update({'labels': lab, 'folders': fol, 'removeWords': words})
    TAG_TYPE_SHORT['html'] = lab['html']; TAG_TYPE_SHORT['img'] = lab['img']
    TYPE_WORDS = sorted(set(TAG_TYPE_SHORT.values()) | {lab['template'], 'Template', 'Tag', 'HTML', 'cHTML', 'Image Pixel', 'Image'}, key=len, reverse=True)
    pix = '|'.join(map(re.escape, sorted(set(TYPE_WORDS) - {'Tag'}, key=len, reverse=True)))
    STD_ANY = re.compile(r'^([^-]{2,40}?) - (' + pix + r')(?: - |$)')
    STD_UTIL = re.compile(r'^(' + pix + r') - ')
    AGENCIES = words

def strip_words(text):
    """words the team never keeps in a name (agency names, old labels) are removed with their separator"""
    for w in RULES.get('removeWords', []):
        text = re.sub(r'(?i)\s*-?\s*(?<![A-Za-z0-9])' + re.escape(w) + r'(?![A-Za-z0-9])\s*-?\s*', ' - ', text)
    return norm(text).strip(' -') if RULES.get('removeWords') else text

# ---------------------------------------------------------------- main
def main():
    ap = argparse.ArgumentParser()
    ap.add_argument('export'); ap.add_argument('--out', default='.'); ap.add_argument('--folders', action='store_true'); ap.add_argument('--overrides', help='CSV with columns Item,Old name,New name to force specific names')
    ap.add_argument('--cleanup', action='store_true', help='delete triggers and variables that nothing in use depends on')
    ap.add_argument('--no-merge', action='store_true', help='keep items that have exactly the same set-up (by default they are merged into one)')
    ap.add_argument('--rules', help='JSON with the team rules: {"labels": {"html": "cHTML", "img": "Image Pixel", "template": "Template"}, "removeWords": ["iCrossing"], "folders": {"consent": "...", "shared": "...", "novendor": "..."}}')
    ap.add_argument('--no-reference', action='store_true', help='do not reuse the Myprotein / Lookfantastic reference names')
    ap.add_argument('--library', help='brand library JSON from an earlier run (<name>_library.json): the same set-up gets the same name as in the other brands')
    ap.add_argument('--vendors', help='CSV with columns Vendor,Match (comma-separated words that identify the vendor in names, template names or code)')
    a = ap.parse_args()
    set_rules(json.load(open(a.rules, encoding='utf-8')) if a.rules else {})
    set_vendors([(r.get('Vendor', ''), r.get('Match', '')) for r in csv.DictReader(open(a.vendors, encoding='utf-8'))] if a.vendors else [])
    OV = {(r['Item'].strip().lower(), r['Old name'].strip()): r['New name'].strip() for r in csv.DictReader(open(a.overrides, encoding='utf-8')) if r.get('New name')} if a.overrides else {}
    raw = json.load(open(a.export, encoding='utf-8'))
    data = copy.deepcopy(raw)
    cv = data.get('containerVersion', data)
    removed = []  # (kind, id, name, type) deleted by --cleanup
    if a.cleanup:
        un_t, un_v = find_unused(cv)
        drop_t = {id(x) for x in un_t}; drop_v = {id(x) for x in un_v}
        removed = [('Trigger', x['triggerId'], x['name'], x.get('type', '')) for x in un_t] + [('Variable', x['variableId'], x['name'], x.get('type', '')) for x in un_v]
        cv['trigger'] = [x for x in cv.get('trigger', []) or [] if id(x) not in drop_t]
        cv['variable'] = [x for x in cv.get('variable', []) or [] if id(x) not in drop_v]
    merged = [] if a.no_merge else merge_identical(cv)  # same set-up: one is kept, references re-pointed, the copy deleted
    tags, trigs, vars_ = cv.get('tag', []) or [], cv.get('trigger', []) or [], cv.get('variable', []) or []
    tmpl = {}
    for ct in cv.get('customTemplate', []) or []:
        tmpl[str(ct.get('templateId'))] = ct.get('name', '')
    def tmpl_name(t):
        m = re.match(r'cvt_(?:\w+_)?(\d+)$', t or '')
        return tmpl.get(m.group(1), '') if m else ''

    # ---- vendor per tag
    tag_vendor, tag_type_name = {}, {}
    for tg in tags:
        t = tg.get('type', ''); tn = tmpl_name(t)
        tag_type_name[tg['tagId']] = TAG_TYPES.get(t) or (f'Template: {tn}' if tn else t)
        fixed = {'gaawe': 'GA4', 'googtag': 'GA4', 'gaawc': 'GA4', 'awct': 'Google Ads', 'sp': 'Google Ads', 'gclidw': 'Google', 'awud': 'Google Ads',
                 'flc': 'Floodlight', 'fls': 'Floodlight', 'baut': 'Microsoft Ads', 'crto': 'Criteo', 'twitter_website_tag': 'Twitter', 'hjtc': 'Hotjar', 'bzi': 'LinkedIn'}.get(t)
        code = ' '.join(all_strings(tg.get('parameter', [])))[:20000]
        mstd = STD_TAG.match(tg['name'])
        many = STD_ANY.match(tg['name']) if not mstd else None
        tag_vendor[tg['tagId']] = fixed or (mstd.group(1) if mstd else None) or detect_vendor(tg['name'], tn, code) or \
            (many.group(1) if many and not STD_UTIL.match(tg['name']) else None) or 'Utility'

    # ---- trigger usage
    fire_by = collections.defaultdict(list); block_by = collections.defaultdict(list)
    for tg in tags:
        for i in tg.get('firingTriggerId', []) or []: fire_by[str(i)].append(tg['tagId'])
        for i in tg.get('blockingTriggerId', []) or []: block_by[str(i)].append(tg['tagId'])
    in_group = set()
    for tr in trigs:
        if tr.get('type') == 'TRIGGER_GROUP':
            for p in tr.get('parameter', []):
                if p.get('key') == 'triggerIds':
                    for x in p.get('list', []): in_group.add(str(x.get('value')))
                    for tid in [str(x.get('value')) for x in p.get('list', [])]:
                        fire_by[tid] += fire_by.get(str(tr['triggerId']), [])

    rows = []  # (kind, id, old, new, basis, note)

    # ---- variables (needed for trigger consent detection on new names, but conditions use old names)
    new_var = {}
    for vr in vars_:
        t = vr.get('type', ''); p = params(vr); old = std_core(vr['name'], 'variable')
        code = 'TPL' if t.startswith('cvt_') else VAR_CODE.get(t, 'VAR')
        rest = norm(old[len(code) + 3:]) if old.startswith(code + ' - ') and len(old) > len(code) + 3 else norm(strip_prefix(re.sub(r'^Lookup\s*\(([^)]*)\)\s*-\s*', r'\1 - ', old), VAR_PREFIX))
        basis = 'name'
        if t == 'v' and p.get('name'): rest, basis = str(p['name']), 'config'
        elif t == 'k' and p.get('name'): rest, basis = str(p['name']), 'config'
        elif t == 'u':
            comp = str(p.get('component', 'URL')).title().replace('_', ' ')
            comp = {'Url': 'Full URL'}.get(comp, comp) + (' (Strip www.)' if comp == 'Host' and str(p.get('stripWww', '')).lower() == 'true' else '')
            q = p.get('queryKey'); rest, basis = (f'Query - {q}' if q else comp), 'config'
        elif t == 'aev' and p.get('varType') == 'ATTRIBUTE' and p.get('attribute'): rest, basis = f"Element Attribute - {p['attribute']}", 'config'
        elif t == 'aev' and p.get('varType'): rest, basis = str(p['varType']).title().replace('_', ' '), 'config'
        elif t == 'j' and p.get('name'): rest, basis = str(p['name']), 'config'
        elif t == 'ed' and p.get('keyPath'): rest, basis = str(p['keyPath']), 'config'
        if t == 'jsm' and re.search(r'marketing cookies allowed', old, re.I): rest = 'Marketing Cookies Allowed'
        if t not in ('v', 'k', 'j', 'ed'): rest = re.sub(r'(?i)\s+-\s+(ID)\b', r' \1', rest)   # 'TikTok - ID' -> 'TikTok ID'
        new_var[vr['variableId']] = [f'{code} - {rest}', basis, norm(strip_prefix(old, VAR_PREFIX))]

    # ---- tags (before triggers: a trigger's vendor is the vendor of the tags that use it)
    new_tag = {}
    for tg in tags:
        v = tag_vendor[tg['tagId']]; old = std_core(tg['name'], 'tag'); t = tg.get('type', '')
        old_rest = norm(strip_prefix(old, ALIASES.get(v, [v]) + ['Tag'])) if v != 'Consent' else norm(old)
        if old_rest.lower() == v.lower(): old_rest = ''
        act, basis = tag_action(tg, v, tag_type_name[tg['tagId']], tmpl_name(t), old_rest)
        act = norm(act)
        if t in ('flc', 'fls') and not old and STD_TAG.match(tg['name']): act = ''
        act = strip_words(re.sub(r'\s*-\s*(?:MKT|ANL|FUNC)(?=\s*-|$)', '', act).strip(' -'))   # consent endings live on triggers only
        if t in ('googtag', 'gaawc'): act = re.sub(r'(?i)\bGoogle Tag\s*', '', act).strip(' -')
        act = tidy_tag_action(act)
        if v != 'Meta': act = re.sub(r'\bPageView\b', 'Page View', act)
        typ = 'Pixel' if t.startswith('cvt_') and re.search(r'\bpixel\b', tmpl_name(t), re.I) else \
            RULES['labels']['template'] if t.startswith('cvt_') or t == 'awct' else TAG_TYPE_SHORT.get(t, 'Tag')  # a pixel template (Snap Pixel) is a Pixel
        if t.startswith('cvt_') and re.search(r'consent mode', tmpl_name(t) + ' ' + tg['name'], re.I) and v in ('Consent', 'GA4', 'Utility'):
            mode = 'Update' if re.search(r'update', tg['name'] + ' ' + ' '.join(all_strings(tg.get('parameter', []))), re.I) and not re.search(r'default', tg['name'], re.I) else 'Default'
            new_tag[tg['tagId']] = [f"Consent Mode - {RULES['labels']['template']} - {mode}", 'config', old_rest]; continue
        if v == 'Awin' and (t == 'awj' or (t.startswith('cvt_') and re.search(r'master|journey', tmpl_name(t), re.I))):
            new_tag[tg['tagId']] = ['Awin - Master (journey)', 'config', old_rest]; continue
        if v == 'Awin' and t.startswith('cvt_') and act == 'Consent Signals':
            new_tag[tg['tagId']] = ['Awin - Consent Signals', 'config', old_rest]; continue
        if v == 'CHEQ' and t == 'img':
            new_tag[tg['tagId']] = [f"CHEQ - Image Pixel - {act or 'All Pages'}", 'config', old_rest]; continue
        if v == 'Utility':  # no vendor found: the old name's first part is the vendor ('Hearst - cHTML - Add To Cart')
            first, _, more = act.partition(' - ')
            name = (f'{first} - {typ} - {more}' if more else f'{act} - {typ}') if act else typ
        else:
            parts = []
            for x in (v, typ, act):
                if x and not any(p_.lower() == x.lower() for p_ in parts): parts.append(x)
            name = ' - '.join(parts)
        new_tag[tg['tagId']] = [name, basis, old_rest]

    owner = {}  # the vendor a tag belongs to: a vendor not in the list is the first part of its new name ('Hearst - cHTML - ...')
    for tg in tags:
        v = tag_vendor[tg['tagId']]; n = new_tag[tg['tagId']][0]
        n = OV.get(('tag', tg['name'])) or OV.get(('tag', n)) or n  # a brand override decides the final name, so also the vendor
        m = STD_ANY.match(n) if v == 'Utility' and not STD_UTIL.match(n) and not STD_UTIL.match(tg['name']) else None  # 'cHTML - X' stays vendor-less
        owner[tg['tagId']] = m.group(1) if m else v

    owner_label = lambda k: 'No vendor' if owner[k] == 'Utility' else owner[k]

    # ---- triggers
    def var_label(l): return norm(strip_prefix(str(l).replace('{', '').replace('}', ''), VAR_PREFIX))
    def cond_words(op, l, r, neg):
        w = OP_WORD.get(op, (op.lower(), 'not ' + op.lower()))
        return f'{var_label(l)} {w[1] if neg else w[0]} {short(r, 30)}'
    def clean_old(old):
        c = norm(strip_prefix(old, OLD_PREFIX))
        c = re.sub(r'\s*[-|]?\s*\b(OT |OneTrust )?(Marketing|Performance)( consent)?\b', '', c, flags=re.I).strip(' -') or c
        c = re.sub(r'\s*[-|]?\s*\bOT\b\s*[-|]?\s*', ' ', c).strip(' -') or c
        c = re.sub(r'\s*[-|]?\s*\btrigger\b', '', c, flags=re.I).strip(' -') or c
        return norm(c)
    is_any_event = lambda cp: '_event' in cp[1] and cp[2] in ('.*', '.+')
    GENERIC_OLD = {'', 'trigger', 'event', 'events', 'customevent', 'allevents', 'pageview', 'pv', 'ce', 'wl', 'dom', 'click', 'new', 'test', 'initialisation', 'consentinitialisation'}
    def good_old(oc, label, t):
        k = re.sub(r'[\W_]+', '', str(oc).lower())
        if str(oc).startswith('(') or k in GENERIC_OLD or k in (re.sub(r'[\W_]+', '', label.lower()), re.sub(r'[\W_]+', '', TRIG_LABEL.get(t, '').lower())): return False
        return not re.fullmatch(r'(?i)(?:copy of\s+)?(?:untitled|new)\s*trigger.*', str(oc))
    new_trig, trig_cats, trig_parts = {}, {}, {}
    for tr in trigs:
        tid = str(tr['triggerId']); t = tr.get('type', ''); old = std_core(tr['name'], 'trigger')
        exc = bool((not fire_by.get(tid)) and block_by.get(tid) and tid not in in_group)
        label = TRIG_LABEL[t] if t == 'INIT' else TRIG_CODE.get(t, t[:5] or 'TRG')
        conds = (tr.get('customEventFilter', []) or []) + (tr.get('filter', []) or []) + (tr.get('autoEventFilter', []) or [])
        cats, ev, detail, basis = set(), '', '', 'name'
        for c in tr.get('customEventFilter', []) or []:
            op, l, r, neg = cond_parts(c)
            if '_event' in l and r: ev = 'All Events' if r in ('.*', '.+') else short(r, 32); basis = 'config'
        for c in conds:
            op, l, r, neg = cond_parts(c)
            cc = consent_cat(l, r)
            if cc and not neg: cats.add(cc)
            elif cc and neg and op in ('EQUALS', 'CONTAINS') and str(r).lower() == 'true': pass
            elif not detail and not neg and op in ('EQUALS', 'CONTAINS', 'MATCH_REGEX', 'STARTS_WITH', 'ENDS_WITH') and '_event' not in l \
                    and str(r).strip().lower() not in JUNK and len(str(r)) <= 32 and (EVENT_LIKE.search(l) or re.search(r'page|path|url', l, re.I)):
                detail = str(r).strip('/').replace('|', '/'); basis = 'config'
        oc = clean_old(old)
        has_plain = any(not consent_cat(cond_parts(c)[1], cond_parts(c)[2]) and not is_any_event(cond_parts(c)) for c in conds)
        xev, xparts = compose_trigger(conds, t, True) if exc else ('', [])
        if exc and (xev or xparts):
            core = ' - '.join(([xev] if xev else []) + xparts); basis = 'config'
        elif exc:
            what = []
            for c in [c for c in conds if not is_any_event(cond_parts(c))][:2]:
                op, l, r, neg = cond_parts(c)
                v = str(r).strip().strip('/^$').replace('|', ' / ')
                good = v and v.lower() not in JUNK and len(v) <= 30 and not re.search(r'[\\\[\]()*+?]', v)
                lab_ = '' if '_event' in l else var_label(l)  # what is tested, then the value: 'Exclude - CE - Visitor Location - CN'
                what.append(((lab_ + ' - ') if lab_ else '') + v[0].upper() + v[1:] if good else lab_ + (' ' + v if v and len(v) <= 30 else ''))
            core = ' - '.join(what) if what else oc
            if what: basis = 'config'
        elif t == 'TRIGGER_GROUP':
            core = norm(strip_prefix(old, OLD_PREFIX))
        else:  # the set-up says what the trigger is for; the old name only fills in what the set-up cannot say
            cev, cparts = compose_trigger(conds, t, False)
            okey = lambda x: re.sub(r'[\W_]+', '', str(x).lower())
            rest_old = oc
            if cev:
                base_ev = re.split(r' [-(]', cev)[0]
                rest_old = norm(re.sub(r'(?i)(?<![\w])' + re.escape(base_ev) + r'(?![\w])', '', oc)) if base_ev else oc
            if cparts: core = ' - '.join(([cev] if cev else []) + cparts); basis = 'config'
            elif cev:
                extra = rest_old if (good_old(rest_old, label, t) and okey(rest_old) not in okey(cev) and ' (' not in cev and ' - ' not in cev) else ''
                core = cev + (f' - {title_case(extra)}' if extra else ''); basis = 'config'
            elif good_old(oc, label, t): core = oc
            elif t in ('PAGEVIEW', 'DOM_READY', 'WINDOW_LOADED', 'INIT', 'CONSENT_INIT'): core = 'All Pages'
            else: core = oc
        users = {owner[x] for x in fire_by.get(tid, []) + block_by.get(tid, [])}
        vend = next(iter(users)) if len(users) == 1 else ''
        cond_text = ' '.join(all_strings(conds))
        # a trigger used only by one vendor's tags belongs to that vendor (Vendor - Type - Action)
        vpart = vend if not exc and vend and vend not in GOOGLE | {'Utility', 'Consent'} and vendor_own(conds, vend) else ''   # generic triggers have no vendor: they can be reused
        others = tuple(sorted(users - {'Utility', 'Consent'})) if len(users) > 1 and not exc else ()  # shared by several vendors: Type - Action, no vendor words
        core = strip_words(core) or core
        if t != 'TRIGGER_GROUP' and basis != 'config':
            act = tidy_action(core, vpart, label, TRIG_LABEL.get(t, ''), others)
            if vpart and act == norm(core) and not tidy_action(core, '', label, TRIG_LABEL.get(t, '')).replace(vpart, '').strip(' -'):
                vpart = ''  # the action is only the vendor's name: keep it as the action, no vendor in front
            core = act if act != norm(core) or not vpart else core
            core = tidy_action(core, vpart, label, TRIG_LABEL.get(t, ''), others)
        suf = '' if exc else ''.join(f' - {CONSENT_WORD[c]}' for c in sorted(cats))
        trig_cats[tid] = cats
        note = ''
        if re.search(r'marketing|performance|\bOT\b', old, re.I) and not cats and t != 'TRIGGER_GROUP' and not exc:
            note = 'NO CONSENT: old name implied a consent gate but no consent condition was found – renamed without a consent ending'
        if tid in in_group and not fire_by.get(tid): note = (note + '; ' if note else '') + 'Member of a trigger group'
        if t == 'YOU_TUBE_VIDEO' and not exc and 'youtube video' not in norm(core).lower():
            core = 'Youtube Video' + (f' - {norm(core)}' if norm(core) and norm(core).lower() not in ('yt', 'youtube') else '')
        nm = f'Exclude - {EXC_CODE.get(t, label)} - {norm(core)}' if exc else (f'{vpart} - ' if vpart else '') + f'{label} - {norm(core)}{suf}'  # Vendor - Type - Action - Consent
        new_trig[tid] = [nm, basis, oc, note]
        trig_parts[tid] = (vpart, label, core, suf, exc, TRIG_LABEL.get(t, ''), others)

    # ---- uniqueness per entity type
    rerun = bool(tags) and sum(1 for x in tags if STD_TAG.match(x['name'])) >= 0.6 * len(tags)  # file was already renamed once
    def dedupe(items, extra_fn, orig=None, combine=None, same=None, rank=None, detail=None):
        """same: set-up key (true duplicates are only numbered); rank: 0 active, 1 paused (active keeps the clean name)"""
        rk = rank or (lambda k: 0)
        groups = collections.defaultdict(list)
        for k, v in items.items(): groups[v[0].lower()].append(k)
        for key, ks in groups.items():
            if len(ks) == 1: continue
            sk = collections.Counter(same(k) for k in ks) if same else None
            cand = [k for k in ks if not sk or sk[same(k)] == 1]  # identical set-ups are duplicates, not different items
            if rank:
                act = [k for k in ks if rk(k) == 0]
                cand = [k for k in cand if rk(k) == 0] if len(act) > 1 else []  # paused leftovers never get extra words
            if orig and rerun:  # re-run: names that were already made unique by an earlier run are kept
                o = {k: NUM_SUFFIX.sub('', orig[k]).strip() for k in ks}
                ol = [x.lower() for x in o.values()]
                for k in list(cand):
                    if o[k].lower().split(' - ')[0] == key.split(' - ')[0] and o[k].lower() != key and ol.count(o[k].lower()) == 1 \
                            and o[k].lower() not in {items[j][0].lower() for j in items if j not in ks} and items[k][1] != 'override':
                        items[k][0] = o[k]; cand.remove(k)
                if len(cand) < 2: cand = []
            extras = {k: (extra_fn(k) or '') for k in cand}
            vals = [e.lower() for e in extras.values()]
            for k in cand:
                e = extras[k]
                if e and vals.count(e.lower()) == 1 and e.lower() not in items[k][0].lower():
                    items[k][0] = combine(k, e) if combine else f'{items[k][0]} - {e}'
            if detail and same:  # still the same name but set up differently: a word from the set-up tells them apart
                sub = collections.defaultdict(list)
                for k in ks: sub[items[k][0].lower()].append(k)
                for kk in sub.values():
                    if len(kk) < 2 or len({same(k) for k in kk}) < 2: continue
                    det = {k: detail(k, kk) for k in kk}
                    dl = [x.lower() for x in det.values()]
                    for k in kk:
                        e = det[k]
                        if e and dl.count(e.lower()) == 1 and e.lower() not in items[k][0].lower():
                            items[k][0] = combine(k, e) if combine else f'{items[k][0]} - {e}'
        final = collections.Counter(); first = {}; first_k = {}
        used = {v[0].lower() for v in items.values()}
        order = sorted(items, key=lambda k: rk(k))  # stable: active items first, then paused copies
        for k in order:
            v = items[k]
            base = v[0]; final[base.lower()] += 1
            if final[base.lower()] == 1: first[base.lower()] = base; first_k[base.lower()] = k
            elif rk(k):  # paused copy of a live item: kept, renamed to the format with ' - Paused'
                pn = combine(k, 'Paused') if combine else f'{base} - Paused'
                n2, i = pn, 1
                while n2.lower() in used: i += 1; n2 = f'{pn} ({i})'
                v[0] = n2; used.add(n2.lower())
                v.append(f'PAUSED copy of live "{first[base.lower()]}" – renamed to the format and kept')
            else:
                v[0] = f'{base} ({final[base.lower()]})'
                if same and same(k) != same(first_k[base.lower()]):  # different set-up: not a duplicate
                    v.append(f'NAME CLASH with "{first[base.lower()]}" – different set-up, keep both and check the name')
                else: v.append(f'DUPLICATE of "{first[base.lower()]}" – re-point anything using it, then delete')
        return items
    if a.overrides:
        ov = {(r['Item'].strip().lower(), r['Old name'].strip()): r['New name'].strip() for r in csv.DictReader(open(a.overrides, encoding='utf-8')) if r.get('New name')}
        for kind, items, src, idk in (('tag', new_tag, tags, 'tagId'), ('trigger', new_trig, trigs, 'triggerId'), ('variable', new_var, vars_, 'variableId')):
            for x in src:
                it = items[str(x[idk]) if kind == 'trigger' else x[idk]]
                o = ov.get((kind, x['name'])) or ov.get((kind, it[0]))  # matches the current name or the standard name
                if o: it[0] = o; it[1] = 'override'
    def trig_combine(k, e):  # extra words go inside the action, the consent stays last
        vp, lab, core, suf, exc, long, oth = trig_parts[k]
        if exc or lab == 'TG': return f'{new_trig[k][0]} - {e}'
        return (f'{vp} - ' if vp else '') + f'{lab} - ' + norm(tidy_action(f'{core} - {e}', vp, lab, long, oth)) + suf
    def keep_trigger(k, old, new):
        """an earlier run's extra detail is kept, but put back in the right place (consent last, no repeats)"""
        o = NUM_SUFFIX.sub('', str(old)).strip()
        if o.lower() == new.lower() or not o.lower().startswith(new.lower() + ' - '): return new
        extra = o[len(new) + 3:]
        if set(re.findall(r'\b(MKT|ANL|FUNC)\b', extra)) - set(re.findall(r'\b(MKT|ANL|FUNC)\b', new)): return new
        return trig_combine(k, extra)
    trig_by_id = {str(t['triggerId']): t for t in trigs}
    def trig_key(name):  # 'Criteo - CE - Add To Cart - MKT (2)' -> 'ce - add to cart'
        t = NUM_SUFFIX.sub('', re.sub(r'^[^-]+ - ', '', str(name))).strip()
        return re.sub(r'\s+', ' ', re.sub(r'\s*-\s*(?:MKT|ANL|FUNC)(?=\s*-|$)', '', t)).strip().lower()
    def trig_text_added(tg, new):
        o = NUM_SUFFIX.sub('', std_tag_name(tg['name'])).strip()
        if not o.lower().startswith(new.lower() + ' - '): return False
        extra = re.sub(r'\s+', ' ', o[len(new) + 3:]).strip().lower()
        keys = set()
        for f in tg.get('firingTriggerId') or []:
            f = str(f)
            if f in new_trig: keys.add(trig_key(new_trig[f][0]))
            if f in trig_by_id: keys.add(trig_key(trig_by_id[f]['name']))
        return extra in keys
    for items, src, idk in ((new_tag, tags, 'tagId'), (new_trig, trigs, 'triggerId'), (new_var, vars_, 'variableId')):
        for x in src:
            v = items[str(x[idk]) if idk == 'triggerId' else x[idk]]
            if v[1] == 'override': continue
            if idk == 'triggerId' and rerun and trig_parts[str(x[idk])][1] != 'TG' and std_trig_kept(x['name'], v[0]):
                v[0] = std_trig_kept(x['name'], v[0])
            elif idk == 'triggerId' and not trig_parts[str(x[idk])][4] and trig_parts[str(x[idk])][1] != 'TG':
                v[0] = keep_trigger(str(x[idk]), x['name'], v[0])  # Vendor - Type - Action - Consent, nothing repeated
            elif idk == 'triggerId' and trig_parts[str(x[idk])][4]:
                o_, n_ = NUM_SUFFIX.sub('', x['name']).strip().split(' - '), v[0].split(' - ')  # re-run: an Exclude name made by an earlier run is kept
                v[0] = ' - '.join(o_) if rerun and len(o_) == len(n_) >= 4 and o_[:2] == n_[:2] and o_[-1].lower() == n_[-1].lower() else keep_existing(x['name'], v[0])
            elif idk == 'tagId' and rerun and std_tag_kept(x['name'], v[0], tag_vendor[x['tagId']]):
                v[0] = std_tag_kept(x['name'], v[0], tag_vendor[x['tagId']])
            elif idk == 'tagId' and trig_text_added(x, v[0]):
                pass  # an earlier run added the trigger's name to tell copies apart: dropped, duplicates are numbered instead
            else:
                v[0] = keep_existing(std_tag_name(x['name']) if idk == 'tagId' else x['name'], v[0])
    # ---- brand library: the same set-up gets the same name in every brand
    FP_PARAMS = {'elementSelector', 'elementId', 'selectorType', 'eventName', 'interval', 'limit', 'verticalThresholdsPercent', 'horizontalThresholdsPercent', 'triggerStartOption'}
    def fnv(text):  # short stable hash (same in the page)
        h = 0x811c9dc5
        for ch in str(text): h = ((h ^ ord(ch)) * 0x01000193) & 0xffffffff
        return format(h, '08x')
    code_key = lambda c: fnv(re.sub(r'\d+', '', re.sub(r'\s+', '', re.sub(r'\{\{[^{}]+\}\}', '{{}}', re.sub(r'/\*.*?\*/|//[^\n]*', '', str(c), flags=re.S)))).lower())  # variable names inside differ per brand
    def var_key(vr):
        t = vr.get('type', ''); p = params(vr)
        if t == 'v': return str(p.get('name', '')) + ('|' + var_setting_of(vr) if var_setting_of(vr) else '')  # default / format value change what it returns
        if t in ('k', 'j'): return str(p.get('name', ''))
        if t == 'jsm':
            js = re.sub(r'\{\{[^{}]+\}\}', '{{}}', re.sub(r'\s+', '', re.sub(r'/\*.*?\*/|//[^\n]*', '', str(p.get('javascript', '')), flags=re.S)))
            return 'js:' + code_key(js) + ('' if len(js) >= 60 else '|n:' + new_var[vr['variableId']][0].lower())  # short code alone says too little
        if t == 'd': return f"{p.get('selectorType', '')}|{p.get('elementId', '')}{p.get('elementSelector', '')}|{p.get('attributeName', '')}"
        if t in ('smm', 'remm'): return 'in:' + str(p.get('input', ''))
        if t == 'u': return f"{p.get('component', 'URL')}|{p.get('queryKey', '')}"
        if t == 'aev': return str(p.get('varType', ''))
        if t == 'ed': return str(p.get('keyPath', ''))
        return 'p:' + code_key(';'.join(f'{k}={v}' for k, v in sorted(p.items()) if isinstance(v, str)))  # templates, constants, other types: their settings
    var_fp = {vr['name']: f"V|{tmpl_name(vr.get('type', '')) or vr.get('type', '')}|{var_key(vr)}" for vr in vars_}
    raw_in = {vr['name']: str(params(vr).get('input', '')) for vr in vars_ if vr.get('type') in ('smm', 'remm')}
    for n, i in raw_in.items():  # a lookup table is known by the variable it reads
        var_fp[n] = var_fp[n].split('|in:')[0] + '|in:' + re.sub(r'\{\{([^{}]+)\}\}', lambda m: '{{' + var_fp.get(m.group(1), 'B:' + m.group(1)) + '}}', i)
    ref_fp = lambda v: re.sub(r'\{\{([^{}]+)\}\}', lambda m: '{{' + var_fp.get(m.group(1), 'B:' + m.group(1)) + '}}', str(v))
    trig_by = {str(t['triggerId']): t for t in trigs}; tfp_memo = {}
    def trig_fp(tid, depth=0):
        tid = str(tid)
        if tid in tfp_memo: return tfp_memo[tid]
        t = trig_by.get(tid)
        if not t or depth > 8: return 'B|' + tid
        if t.get('type') == 'TRIGGER_GROUP':
            ms = [str(x.get('value')) for p in t.get('parameter', []) or [] if p.get('key') == 'triggerIds' for x in p.get('list', []) or []]
            f = 'T|TRIGGER_GROUP|' + ','.join(sorted(trig_fp(m, depth + 1) for m in ms))
        else:
            conds = []
            for lst in ('customEventFilter', 'filter', 'autoEventFilter'):
                for c in t.get(lst, []) or []:
                    op, l, r, neg = cond_parts(c)
                    conds.append(f'{lst}:{op}|{ref_fp(l)}|{ref_fp(r)}|{int(neg)}')
            ps = [f"{p.get('key')}={ref_fp(p.get('value', ''))}" for p in t.get('parameter', []) or [] if p.get('key') in FP_PARAMS and 'value' in p]
            f = f"T|{t.get('type', '')}|" + ';'.join(sorted(conds)) + '|' + ';'.join(sorted(ps))
        tfp_memo[tid] = f
        return f
    def tag_fp(tg):
        t = tg.get('type', ''); p = params(tg)
        if t == 'gaawe': sig = str(p.get('eventName', ''))
        elif t in ('flc', 'fls'): sig = f"{p.get('groupTag', '')}|{p.get('activityTag', '')}"
        elif t.startswith('cvt_'): sig = '|'.join(str(p.get(k)) for k in TEMPLATE_EVENT_KEYS if isinstance(p.get(k), str) and '{{' not in p.get(k))
        else:
            code = ' '.join(all_strings(tg.get('parameter', [])))
            sig = ','.join(dict.fromkeys(e for rx in TRACK_RX for e in rx.findall(code) if e)) or ('code:' + code_key(code) if t in ('html', 'img', 'pntr') else '')
        return f"G|{tag_vendor[tg['tagId']] if tag_vendor[tg['tagId']] in VENDOR_NAMES else 'Utility'}|{tmpl_name(t) or t}|{sig}|" + ','.join(sorted(trig_fp(i) for i in tg.get('firingTriggerId', []) or []))
    fps = {'tag': {tg['tagId']: tag_fp(tg) for tg in tags}, 'trigger': {str(t['triggerId']): trig_fp(t['triggerId']) for t in trigs},
           'variable': {vr['variableId']: var_fp[vr['name']] for vr in vars_}}
    LIB = json.load(open(a.library, encoding='utf-8')) if a.library else {}
    REF = {} if a.no_reference else REFERENCE
    brand_id = cv.get('container', {}).get('publicId', '') or os.path.splitext(os.path.basename(a.export))[0]
    for kind, items in (('tag', new_tag), ('trigger', new_trig), ('variable', new_var)):
        n_fp = collections.Counter(fps[kind].values())
        for k, it in items.items():
            f = fps[kind][k]; e = (LIB.get(kind) or {}).get(f)
            if it[1] == 'override' or not e or n_fp[f] > 1 or not e.get('name') or e['name'] == it[0] or e.get('id') == brand_id: continue  # a brand's own names come from its own run
            if kind == 'variable' and bool(CONSENT_VAR.search(it[0])) != bool(CONSENT_VAR.search(e['name'])): continue  # a consent variable keeps a consent name
            it[0] = e['name']; it[1] = 'library'
            msg = f"LIBRARY: same set-up as in {e.get('brand') or 'another brand'} – name reused"
            if kind == 'trigger': it[3] = (it[3] + '; ' if it[3] else '') + msg
            else: it.append(msg)
        for k, it in items.items():  # reference names (Myprotein / Lookfantastic) for set-ups the brand library did not name
            f = fps[kind][k]; r_ = (REF.get(kind) or {}).get(fnv(f))
            if it[1] in ('override', 'library') or not r_ or n_fp[f] > 1: continue
            cands = dict(x.split('|', 1) for x in r_.split(' || '))
            own = {'GTM-TLLKQLXB': 'MP', 'GTM-NHWTTFSL': 'LF'}.get(brand_id)
            if own: src_, rname = (own, cands[own]) if own in cands else ('*', cands.get('*', ''))   # Myprotein / Lookfantastic: their own names
            else:
                src_, rname = next(iter(cands.items()))
                if re.search(r'\b(?:DC|G|AW|GTM|UA)-[A-Z0-9-]+|\b\d{6,}\b', rname): continue  # a name with an account ID belongs to that brand only
            if not rname or rname == it[0]: continue
            if kind == 'variable' and bool(CONSENT_VAR.search(it[0])) != bool(CONSENT_VAR.search(rname)): continue
            it[0] = rname; it[1] = 'library'
            msg = f"REFERENCE: same set-up as in {REFERENCE_BRAND.get(src_, src_)} – name reused"
            if kind == 'trigger': it[3] = (it[3] + '; ' if it[3] else '') + msg
            else: it.append(msg)
    paused_tag = {x['tagId']: bool(x.get('paused')) for x in tags}
    def trig_rank(k):  # 1 = used only by paused tags (a leftover copy); unused or used by an active tag = 0
        us = fire_by.get(k, []) + block_by.get(k, [])
        return 1 if us and all(paused_tag.get(t) for t in us) else 0
    dedupe(new_trig, lambda k: new_trig[k][2], {str(x['triggerId']): x['name'] for x in trigs}, trig_combine, lambda k: fps['trigger'][k], trig_rank)
    def tag_extra(k):
        tg = next(x for x in tags if x['tagId'] == k)
        f = (tg.get('firingTriggerId') or [None])[0]
        if f and str(f) in new_trig:
            return re.sub(r'\s*-\s*(?:MKT|ANL|FUNC)(?=\s*-|$)', '', NUM_SUFFIX.sub('', re.sub(r'^[^-]+ - ', '', new_trig[str(f)][0])).strip())
        return new_tag[k][2]
    dedupe(new_tag, tag_extra, {x['tagId']: std_tag_name(x['name']) for x in tags}, None, lambda k: fps['tag'][k], lambda k: 1 if paused_tag.get(k) else 0)
    ref_names = lambda o: {m for s_ in all_strings(o) for m in re.findall(r'\{\{([^{}]+)\}\}', s_)}
    vref = {vr['name']: ref_names(vr) for vr in vars_}
    def reach(seed):  # variables reached from these items, also through other variables
        got = set(seed); todo = list(got)
        while todo:
            for m in vref.get(todo.pop(), ()):
                if m not in got: got.add(m); todo.append(m)
        return got
    live_v = reach(set().union(*[ref_names(x) for x in tags if not paused_tag.get(x['tagId'])],
                               *[ref_names(x) for x in trigs if not trig_rank(str(x['triggerId']))],
                               *[ref_names(cv.get(k_, []) or []) for k_ in ('client', 'transformation', 'zone')]))
    paused_v = reach(set().union(*[ref_names(x) for x in tags if paused_tag.get(x['tagId'])],
                                 *[ref_names(x) for x in trigs if trig_rank(str(x['triggerId']))]))
    old_var = {x['variableId']: x['name'] for x in vars_}
    var_rank = lambda k: 1 if old_var[k] in paused_v and old_var[k] not in live_v else 0  # used only by paused tags
    var_by_id = {x['variableId']: x for x in vars_}
    JS_WORDS = {'function', 'return', 'var', 'let', 'const', 'true', 'false', 'null', 'undefined', 'typeof', 'catch', 'try', 'else', 'window',
                'document', 'this', 'new', 'length', 'indexOf', 'split', 'join', 'push', 'toString', 'toLowerCase', 'toUpperCase', 'replace', 'match'}
    STR_RX = re.compile(r"'(?:\\.|[^'\\])*'" + '|' + r'"(?:\\.|[^"\\])*"')
    def js_code(k):  # Custom JavaScript without comments, string contents and {{variable}} references
        c = re.sub(r'/\*.*?\*/|//[^\n]*', '', str(params(var_by_id[k]).get('javascript', '')), flags=re.S)
        return re.sub(r'\{\{[^{}]+\}\}', ' ', STR_RX.sub("''", c))
    def js_refs(k):  # variables the code reads, without their type prefix ('RT - ProdId from URL' -> 'ProdId from URL')
        return [norm(strip_prefix(r, VAR_PREFIX)) for r in dict.fromkeys(re.findall(r'\{\{([^{}]+)\}\}', str(params(var_by_id[k]).get('javascript', ''))))]
    def js_tokens(k):
        c = js_code(k)
        local = set(re.findall(r'\b(?:var|let|const|function)\s+([A-Za-z_$][\w$]*)', c)) | set(re.findall(r'\bcatch\s*\(\s*([A-Za-z_$][\w$]*)', c))
        return [t for t in dict.fromkeys(re.findall(r'[A-Za-z_$][\w$]{3,}', c)) if t not in JS_WORDS and t not in local]
    var_setting = lambda k: var_setting_of(var_by_id[k])
    def var_detail(k, group):  # what only this variable's code uses: a variable it reads, else a property it reads, else a name in its code
        if var_by_id[k].get('type') != 'jsm': return var_setting(k)
        oth = [j for j in group if j != k and var_by_id[j].get('type') == 'jsm']
        o_refs = {r.lower() for j in oth for r in js_refs(j)}
        refs = [r for r in js_refs(k) if r.lower() not in o_refs]
        if refs: return refs[0]
        o_tok = {t for j in oth for t in js_tokens(j)}
        uniq = [t for t in js_tokens(k) if t not in o_tok]
        c = js_code(k)
        props = [t for t in uniq if re.search(r'(?<!window)\.' + re.escape(t) + r'\b', c)]
        return (props or uniq or [''])[0]
    dedupe(new_var, lambda k: new_var[k][2], {x['variableId']: x['name'] for x in vars_}, None, lambda k: fps['variable'][k], var_rank, var_detail)
    builtin = {b.get('name', '').lower() for b in cv.get('builtInVariable', []) or []}
    RAW_VAR = {'v', 'k', 'j', 'ed'}   # the key is the name: dataLayer key, cookie, JS variable, event data path
    var_type = {x['variableId']: x.get('type', '') for x in vars_}
    for k, v in new_tag.items(): v[0] = re.sub(r'( - Configuration - )Google Tag\s+', r'\1', title_case(v[0]))
    for k, v in new_trig.items(): v[0] = title_case(v[0])
    for k, v in new_var.items():
        t = var_type.get(k, '')
        if t in RAW_VAR or (t == 'u' and params(var_by_id[k]).get('queryKey')) or (t == 'aev' and params(var_by_id[k]).get('attribute')): v[0] = v[0].replace('–', '-')
        else: v[0] = title_case(v[0])
    for items in (new_tag, new_trig, new_var):
        for v in items.values(): v[0] = safe_name(v[0])
    for v in new_var.values():
        if v[0].lower() in builtin: v[0] += ' - Custom'
    brand = cv.get('container', {}).get('name', '') or os.path.splitext(os.path.basename(a.export))[0]
    library = copy.deepcopy(LIB)
    for kind, items in (('tag', new_tag), ('trigger', new_trig), ('variable', new_var)):
        n_fp = collections.Counter(fps[kind].values()); lk = library.setdefault(kind, {})
        for k, it in items.items():
            f = fps[kind][k]
            if n_fp[f] > 1 or any('DUPLICATE' in str(x) for x in it[2:]): continue
            if f not in lk or it[1] == 'override' or lk[f].get('id') == brand_id: lk[f] = {'name': it[0], 'brand': brand, 'id': brand_id}

    # ---- apply
    var_map = {}
    for vr in vars_:
        nn = new_var[vr['variableId']][0]
        if nn != vr['name']: var_map[vr['name']] = nn
    tag_map = {}
    for tg in tags:
        nn = new_tag[tg['tagId']][0]
        if nn != tg['name']: tag_map[tg['name']] = nn
    counter = [0]
    for key in ('tag', 'trigger', 'variable', 'client', 'transformation', 'zone'):
        if key in cv:
            cv[key] = replace_refs(cv[key], var_map, counter)
    tags, trigs, vars_ = cv.get('tag', []) or [], cv.get('trigger', []) or [], cv.get('variable', []) or []
    seq = 0
    for tg in tags:
        for k in ('setupTag', 'teardownTag'):
            for s in tg.get(k, []) or []:
                if s.get('tagName') in tag_map: s['tagName'] = tag_map[s['tagName']]; seq += 1

    for tg in tags:
        n, basis, *rest = new_tag[tg['tagId']]
        rows.append(('Tag', tg['tagId'], tg['name'], n, owner_label(tg['tagId']), tag_type_name[tg['tagId']], basis, '; '.join(x for x in rest[1:] if x)))
        tg['name'] = n
    for tr in trigs:
        n, basis, _, note, *more = new_trig[str(tr['triggerId'])]
        rows.append(('Trigger', tr['triggerId'], tr['name'], n, '', tr.get('type', ''), basis, '; '.join(x for x in [note] + more if x)))
        tr['name'] = n
    for vr in vars_:
        n, basis, *rest = new_var[vr['variableId']]
        rows.append(('Variable', vr['variableId'], vr['name'], n, '', vr.get('type', ''), basis, '; '.join(x for x in rest[1:] if x)))
        vr['name'] = n

    for kind, rid, nm, typ in removed:
        rows.append((kind, rid, nm, '(deleted)', '', typ, 'cleanup', 'UNUSED: no tag, trigger group or used variable depends on it – deleted'))
    new_of = {(r[0], r[2]): r[3] for r in rows}
    for kind, rid, nm, typ, keep in merged:
        keep = new_of.get((kind, keep), keep)
        rows.append((kind, rid, nm, '(deleted)', '', typ, 'cleanup', f'MERGED into "{keep}" – exactly the same set-up; everything that used it now uses "{keep}" (UNUSED copy deleted)'))

    # ---- optional vendor folders
    made_folders = []
    # folder per item: always worked out (Folder column); only applied to the file with --folders
    SHARED, NOVENDOR, CONSENTF = RULES['folders']['shared'], RULES['folders']['novendor'], RULES['folders']['consent']
    def fname(v): return CONSENTF if v == 'Consent' else (NOVENDOR if v == 'Utility' else v)
    def pick(us, consent=False):  # one vendor -> its folder; several -> Shared; none -> No Vendor
        if len(us) == 1: return fname(next(iter(us)))
        if consent: return fname('Consent')
        return SHARED if len(us) > 1 else NOVENDOR
    fvend = owner; want = {}
    for tg in tags: want[('Tag', str(tg['tagId']))] = fname(fvend[tg['tagId']])
    var_users = collections.defaultdict(set)  # vendors whose tags use the variable - directly, through a trigger, or through another variable
    refs_in = lambda o: set(re.findall(r'\{\{([^{}]+)\}\}', json.dumps(o, ensure_ascii=False)))
    for tr in trigs:
        us = {fvend[x] for x in fire_by.get(str(tr['triggerId']), []) + block_by.get(str(tr['triggerId']), [])}
        want[('Trigger', str(tr['triggerId']))] = pick(us)
        for m in refs_in(tr): var_users[m] |= us
    for tg in tags:
        for m in refs_in(tg): var_users[m].add(fvend[tg['tagId']])
    var_refs = {vr['name']: refs_in(vr) for vr in vars_}
    changed = True
    while changed:
        changed = False
        for n, rs in var_refs.items():
            for m in rs:
                if not var_users[n] <= var_users[m]: var_users[m] |= var_users[n]; changed = True
    for vr in vars_: want[('Variable', str(vr['variableId']))] = pick(var_users.get(vr['name'], set()), bool(CONSENT_VAR.search(vr['name'])))
    items = (('Tag', tags, 'tagId'), ('Trigger', trigs, 'triggerId'), ('Variable', vars_, 'variableId'))
    if a.folders:
        folders = cv.setdefault('folder', [])
        by_name = {f['name']: f['folderId'] for f in folders}
        nxt = max([int(f['folderId']) for f in folders] + [int(x.get('tagId', 0)) for x in tags] + [int(x.get('triggerId', 0)) for x in trigs] +
                  [int(x.get('variableId', 0)) for x in vars_] + [0]) + 1
        acc, con = cv.get('accountId', ''), cv.get('containerId', '')
        def ensure(n):
            nonlocal nxt
            if n not in by_name:
                folders.append({'accountId': acc, 'containerId': con, 'folderId': str(nxt), 'name': n}); by_name[n] = str(nxt); made_folders.append(n); nxt += 1
            return by_name[n]
        for k, src, idk in items:
            for x in src: x['parentFolderId'] = ensure(want[(k, str(x[idk]))])
        used_f = {x.get('parentFolderId') for x in tags + trigs + vars_}  # the old catch-all folder from an earlier run goes once it is empty
        cv['folder'] = [f for f in folders if not (f['name'] == '01 Utilities & Data Layer' and f['folderId'] not in used_f)]
    fname_by_id = {str(f['folderId']): f['name'] for f in cv.get('folder', []) or []}
    folder_of = {}
    for k, src, idk in items:
        for x in src: folder_of[(k, str(x[idk]))] = (fname_by_id.get(str(x['parentFolderId']), '') if x.get('parentFolderId') else 'Unfiled')
    rows = [r + (('' if r[6] == 'cleanup' else folder_of.get((r[0], str(r[1])), '')),) for r in rows]

    fixes = import_check(cv)

    # ---- write
    os.makedirs(a.out, exist_ok=True)
    base = os.path.splitext(os.path.basename(a.export))[0]
    jout = os.path.join(a.out, f'{base}_renamed.json'); cout = os.path.join(a.out, f'{base}_rename_map.csv'); mout = os.path.join(a.out, f'{base}_summary.md')
    json.dump(data, open(jout, 'w', encoding='utf-8'), indent=2, ensure_ascii=False)
    lout = os.path.join(a.out, f'{base}_library.json')
    mmap = {'variable': {}, 'trigger': {}, 'tag': {}}  # for the rename-in-place script: what each merged copy was replaced by
    old_trig_id = {t['name']: str(t['triggerId']) for t in trigs}
    for kind, rid, nm, typ, keep in merged:
        if kind == 'Variable': mmap['variable'][nm] = new_of.get(('Variable', keep), keep)
        elif kind == 'Trigger': mmap['trigger'][str(rid)] = next((str(r[1]) for r in rows if r[0] == 'Trigger' and r[2] == keep and r[6] != 'cleanup'), '')
        else: mmap['tag'][nm] = new_of.get(('Tag', keep), keep)
    if merged: json.dump(mmap, open(os.path.join(a.out, f'{base}_merges.json'), 'w', encoding='utf-8'), indent=1, ensure_ascii=False)
    json.dump(library, open(lout, 'w', encoding='utf-8'), indent=1, ensure_ascii=False, sort_keys=True)
    with open(cout, 'w', newline='', encoding='utf-8') as f:
        w = csv.writer(f); w.writerow(['Item', 'ID', 'Old name', 'New name', 'Vendor', 'Type', 'Changed', 'Named from', 'Note', 'Folder'])
        for r in rows: w.writerow([r[0], r[1], r[2], r[3], r[4], r[5], 'Yes' if r[2] != r[3] else 'No', r[6], r[7], r[8]])

    esc = lambda x: str(x).replace('|', '\\|')
    def cnt(kind, cond=lambda r: True): return sum(1 for r in rows if r[0] == kind and cond(r))
    ch = lambda r: r[2] != r[3] and 'UNUSED' not in r[7]
    lines = [f'# GTM naming review – {cv.get("container", {}).get("name", base)}', '',
             f'Container {cv.get("container", {}).get("publicId", "")} · export {os.path.basename(a.export)}', '',
             '## What was done', '',
             '| Item | Total | Renamed | Already standard | Named from config/code | Named from old name (review) |', '| --- | --- | --- | --- | --- | --- |']
    for k in ('Tag', 'Trigger', 'Variable'):
        lines.append(f'| {k}s | {cnt(k)} | {cnt(k, ch)} | {cnt(k, lambda r: not ch(r))} | {cnt(k, lambda r: r[6] in ("config", "code"))} | {cnt(k, lambda r: r[6] == "name")} |')
    lines += ['', f'- {counter[0]} variable references ({{{{…}}}}) updated inside tags, triggers and variables.',
              f'- {seq} Tag Sequencing references (set-up / clean-up tag names) updated.',
              f'- {sum(1 for r in rows if "DUPLICATE" in r[7])} duplicates numbered (2), (3)… – delete after re-pointing (red in the Excel summary).',
              f'- {sum(1 for r in rows if "NO CONSENT" in r[7])} triggers were named as consent-gated but have no consent condition (amber in the Excel summary).']
    if merged: lines.append(f'- {len(merged)} items merged into an item with exactly the same set-up (references re-pointed, copy deleted; grey in the Excel summary).')
    if removed: lines.append(f'- {sum(1 for r in removed if r[0] == "Trigger")} triggers and {sum(1 for r in removed if r[0] == "Variable")} variables deleted because nothing in use depends on them (grey in the Excel summary).')
    if made_folders: lines.append(f'- {len(made_folders)} vendor folders created: ' + ', '.join(made_folders) + '.')
    lines.append(f'- Import check: {sum(1 for f in fixes if f[0] == "Fixed")} problem(s) GTM would refuse were fixed, {sum(1 for f in fixes if f[0] == "Check")} item(s) to check.')
    if fixes:
        lines += ['', '## Import check', '', '| Status | Item | Name | Issue | What was done |', '| --- | --- | --- | --- | --- |'] + \
                 [f'| {f[0]} | {f[1]} | {esc(f[2])} | {esc(f[3])} | {esc(f[4])} |' for f in fixes[:200]]
    vc = collections.Counter(owner_label(x['tagId']) for x in tags)
    lines += ['', '## Tags by vendor', '', '| Vendor | Tags |', '| --- | --- |'] + [f'| {v} | {n} |' for v, n in vc.most_common()]
    flagged = [r for r in rows if r[7]]
    if flagged:
        lines += ['', '## Check these', '', '| Item | Old name | New name | Why |', '| --- | --- | --- | --- |'] + \
                 [f'| {r[0]} | {esc(r[2])} | {esc(r[3])} | {esc(r[7])} |' for r in flagged[:200]]
    review = [r for r in rows if r[6] == 'name' and ch(r)]
    if review:
        lines += ['', '## Named from the old name (no config signal) – quick review', '', '| Item | Old name | New name |', '| --- | --- | --- |'] + \
                 [f'| {r[0]} | {esc(r[2])} | {esc(r[3])} |' for r in review[:200]]
    lines += ['', '## Sample of changes', '', '| Item | Old name | New name |', '| --- | --- | --- |'] + \
             [f'| {r[0]} | {esc(r[2])} | {esc(r[3])} |' for r in [r for r in rows if ch(r)][:40]]
    lines += ['', '## Import to test', '', '1. GTM → Admin → Import Container → choose the _renamed.json file.',
              '2. Workspace: **New** (e.g. "Naming review – test"). Option: **Overwrite** (the new workspace becomes exactly this file).',
              '3. Preview the standard journey; the same tags must fire as before – only names change.',
              '4. Publish only after review; the old version stays in Versions for rollback.']
    open(mout, 'w', encoding='utf-8').write('\n'.join(lines) + '\n')
    xout = os.path.join(a.out, f'{base}_summary.xlsx')
    try:
        write_xlsx(xout, cv, base, rows, counter[0], seq, made_folders, collections.Counter(owner_label(x['tagId']) for x in tags), fixes)
    except ImportError:
        xout = None
    print(json.dumps({'xlsx': xout, 'json': jout, 'library': lout, 'from_library': sum(1 for r in rows if r[6] == 'library'), 'map': cout, 'summary': mout, 'renamed': sum(1 for r in rows if ch(r)), 'total': len(rows), 'refs': counter[0], 'seq': seq, 'fixed': sum(1 for f in fixes if f[0] == 'Fixed'), 'check': sum(1 for f in fixes if f[0] == 'Check')}))

def write_xlsx(path, cv, base, rows, refs, seq, made_folders, vendors, fixes=()):
    from openpyxl import Workbook
    from openpyxl.styles import Font, PatternFill, Alignment
    from openpyxl.utils import get_column_letter
    GREY = PatternFill('solid', fgColor='D9D9D9'); RED = PatternFill('solid', fgColor='F8CBAD'); AMBER = PatternFill('solid', fgColor='FFE699'); BLUE = PatternFill('solid', fgColor='DDEBF7')
    HEAD = PatternFill('solid', fgColor='1F3A5F'); HF = Font(bold=True, color='FFFFFF'); B = Font(bold=True)
    def action(r):
        if 'DUPLICATE' in r[7]: return 'Delete (duplicate) – re-point first'
        if 'NAME CLASH' in r[7]: return 'Check name – different set-up, keep both'
        if 'NO CONSENT' in r[7]: return 'Rename + add consent condition (Phase 4)'
        if 'MERGED' in r[7]: return 'Deleted (merged – same set-up)'
        if 'UNUSED' in r[7]: return 'Deleted (not used)'
        return 'Rename' if r[2] != r[3] else 'No change'
    def fill_for(r):
        return RED if 'DUPLICATE' in r[7] else AMBER if 'NO CONSENT' in r[7] else GREY if 'UNUSED' in r[7] else None
    def table(ws, r0, header, data, fills=None, widths=None):
        for j, h in enumerate(header, 1):
            c = ws.cell(r0, j, h); c.fill = HEAD; c.font = HF; c.alignment = Alignment(wrap_text=True, vertical='top')
        for i, row in enumerate(data, r0 + 1):
            for j, v in enumerate(row, 1):
                c = ws.cell(i, j, v); c.alignment = Alignment(wrap_text=True, vertical='top')
                if fills and fills[i - r0 - 1]: c.fill = fills[i - r0 - 1]
        return r0 + len(data)
    wb = Workbook(); ws = wb.active; ws.title = 'Summary'
    ws['A1'] = f'GTM naming review – {cv.get("container", {}).get("name", base)}'; ws['A1'].font = Font(bold=True, size=14)
    ws['A2'] = f'Container {cv.get("container", {}).get("publicId", "")}'
    ch = lambda r: r[2] != r[3] and 'UNUSED' not in r[7]
    data = []
    for k in ('Tag', 'Trigger', 'Variable'):
        rr = [r for r in rows if r[0] == k]
        data.append([k + 's', len(rr), sum(map(ch, rr)), sum(1 for r in rr if not ch(r)), sum(1 for r in rr if 'DUPLICATE' in r[7]),
                     sum(1 for r in rr if 'NO CONSENT' in r[7]), sum(1 for r in rr if r[6] == 'name' and ch(r))])
    end = table(ws, 4, ['Item', 'Total', 'Renamed', 'Already standard', 'Duplicates (delete)', 'No consent condition', 'Named from old name (review)'], data)
    notes = [f'{refs} variable references ({{{{…}}}}) updated inside tags, triggers and variables.', f'{seq} Tag Sequencing references updated.']
    if made_folders: notes.append(f'{len(made_folders)} vendor folders created: ' + ', '.join(made_folders))
    un = [r for r in rows if 'UNUSED' in r[7]]
    if un: notes.append(f'{sum(1 for r in un if r[0] == "Trigger")} triggers and {sum(1 for r in un if r[0] == "Variable")} variables deleted – nothing in use depends on them (sheet "Deleted – not used").')
    notes.append(f'Import check: {sum(1 for f in fixes if f[0] == "Fixed")} problem(s) GTM would refuse were fixed, {sum(1 for f in fixes if f[0] == "Check")} item(s) to check (sheet "Import check").')
    r = end + 2
    for n in notes: ws.cell(r, 1, '• ' + n); r += 1
    r += 1; ws.cell(r, 1, 'Colour key').font = B; r += 1
    for f, t in ((RED, 'Red – duplicate of another item: re-point anything that uses it to the original, then delete'),
                 (AMBER, 'Amber – trigger was named as consent-gated (Marketing / Performance) but has no consent condition: renamed to the format, add the consent condition'),
                 (BLUE, 'Blue – named from the old name only (no config signal): quick review'),
                 (GREY, 'Grey – deleted: no tag, trigger group or used variable depends on it')):
        ws.cell(r, 1).fill = f; ws.cell(r, 2, t); r += 1
    r += 1; ws.cell(r, 1, 'Tags by vendor').font = B
    table(ws, r + 1, ['Vendor', 'Tags'], [[v, n] for v, n in vendors.most_common()])
    for col, w in zip('ABCDEFG', (16, 10, 10, 16, 18, 20, 26)): ws.column_dimensions[col].width = w
    ws.column_dimensions['B'].width = 12
    hdr = ['Item', 'ID', 'Old name', 'New name', 'Folder', 'Vendor', 'Type', 'Changed', 'Named from', 'Action', 'Note']
    def sheet(title, sel):
        w = wb.create_sheet(title)
        data = [[r[0], r[1], r[2], r[3], r[8], r[4], r[5], 'Yes' if ch(r) else 'No', r[6], action(r), r[7]] for r in sel]
        fills = [fill_for(r) or (BLUE if r[6] == 'name' and ch(r) else None) for r in sel]
        last = table(w, 1, hdr, data, fills)
        w.freeze_panes = 'A2'; w.auto_filter.ref = f'A1:K{max(last, 1)}'
        for j, wd in enumerate((10, 8, 45, 45, 26, 16, 22, 9, 11, 32, 60), 1): w.column_dimensions[get_column_letter(j)].width = wd
    order = lambda r: (0 if 'DUPLICATE' in r[7] else 1 if 'NO CONSENT' in r[7] else 2 if 'UNUSED' in r[7] else 3, r[0], r[3].lower())
    sheet('Rename Map', sorted(rows, key=order))
    sheet('Duplicates – delete', [r for r in rows if 'DUPLICATE' in r[7]])
    sheet('No consent condition', [r for r in rows if 'NO CONSENT' in r[7]])
    sheet('Deleted – not used', [r for r in rows if 'UNUSED' in r[7]])
    GREEN = PatternFill('solid', fgColor='E2EFDA')
    w = wb.create_sheet('Import check')
    last = table(w, 1, ['Status', 'Item', 'Name', 'Issue', 'What was done'], [list(f) for f in fixes] or [['OK', '', '', 'Nothing GTM would refuse', '']],
                 [GREEN if f[0] == 'Fixed' else AMBER for f in fixes] or [GREEN])
    w.freeze_panes = 'A2'
    for j, wd in enumerate((9, 10, 45, 60, 60), 1): w.column_dimensions[get_column_letter(j)].width = wd
    wb.save(path)

if __name__ == '__main__':
    main()

```