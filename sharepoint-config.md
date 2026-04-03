# SharePoint Comp Library — Configuration Guide

This document covers the exact SharePoint configuration needed to support the Comp Library — column setup, views, and the filter panel that lets designers search by pattern type and source simultaneously.

---

## Document Library setup

1. Navigate to your team's SharePoint site
2. **New → Document Library**
3. Name it: `Comp Library`
4. Description: *Searchable archive of competitive screenshots and UX inspiration, tagged by pattern type and source.*

---

## Column configuration

Add the following columns in this order. All are added via **+ Add column** in the library view.

### 1. Pattern Type
- Type: **Choice**
- Name: `Pattern Type`
- Choices (one per line):
  ```
  PDP Layout
  PLP / Category Layout
  Search & Filtering
  Cart & Checkout
  Navigation & IA
  Onboarding & Auth
  Account & Profile
  Empty States
  Error States
  Promotions & Offers
  Mobile Patterns
  Accessibility
  Other
  ```
- Default value: none
- Required: Yes

### 2. Source
- Type: **Choice**
- Name: `Source`
- Choices:
  ```
  Home Depot
  Lowe's
  Menards
  Amazon
  Walmart
  Target
  Wayfair
  IKEA
  Instacart
  Baymard Institute
  Nielsen Norman Group
  Other
  ```
- Default value: none
- Required: Yes

### 3. What's Notable
- Type: **Single line of text**
- Name: `Whats Notable` (no apostrophe — SharePoint internal name limitation)
- Display name: `What's Notable`
- Max characters: 255
- Required: No

### 4. Contributor
- Type: **Person or Group**
- Name: `Contributor`
- Allow multiple selections: No
- Required: No (Power Automate populates this automatically)

### 5. Related Design Area
- Type: **Hyperlink or Picture**
- Name: `Related Design Area`
- Format: Hyperlink
- Required: No

---

## Gallery view configuration

1. Go to **View options → Create new view**
2. View name: `Gallery` — set as **default view**
3. View format: **Gallery**
4. Show these columns in the card:
   - Pattern Type
   - Source
   - What's Notable
   - Contributor
   - Modified (date captured)
5. Sort by: Modified (descending — newest first)

---

## Filter panel configuration

In the Gallery view:
1. Click the **Filter** icon (funnel) in the top right
2. Click **+ Add** to add filter options
3. Add: **Pattern Type** (multi-select checkbox)
4. Add: **Source** (multi-select checkbox)
5. Save the view

Designers can now check multiple pattern types and sources simultaneously to narrow results, combined with the SharePoint search bar for keyword search.

---

## SharePoint search configuration

SharePoint indexes the metadata columns automatically, but you can improve search relevance:

1. In Site Settings → Search → Search Result Sources, ensure the Comp Library is included
2. In the library, go to **Library Settings → Advanced Settings** → confirm "Allow items from this list to appear in search results" is **Yes**

Within a few hours of setup, `What's Notable` text and all metadata will be indexed and searchable.

---

## Optional: Teams tab

Add the Comp Library as a tab in the `#comp-library` Teams channel so designers can browse without leaving Teams:

1. In the `#comp-library` channel → **+** (Add a tab)
2. Select **SharePoint**
3. Navigate to the Comp Library
4. Name the tab: `Browse Library`

---

## Optional: Freshness view

Create a second view to identify stale entries for periodic cleanup:

1. **View options → Create new view**
2. Name: `Stale Entries`
3. Filter: `Modified` is less than `[Today]-548` (18 months ago)
4. Sort: Modified ascending (oldest first)

Review this view quarterly. Entries where competitive patterns are no longer relevant can be deleted or archived.
