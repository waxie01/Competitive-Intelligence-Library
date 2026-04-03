# Comp Library — Setup Guide

This document walks through the one-time setup needed to get the Competitive Intelligence Library running. Once complete, the workflow is: designer posts a screenshot to `#comp-library` in Teams → bot prompts for tags → image + metadata saved to SharePoint automatically.

Estimated setup time: **2–4 hours** (no developer required)

---

## Step 1 — Create the SharePoint Document Library

In your team's SharePoint site:

1. **Create a new Document Library** named `Comp Library`
2. **Add the following columns:**

| Column name | Type | Options |
|---|---|---|
| Pattern Type | Choice | PDP Layout, PLP / Category Layout, Search & Filtering, Cart & Checkout, Navigation & IA, Onboarding & Auth, Account & Profile, Empty States, Error States, Promotions & Offers, Mobile Patterns, Accessibility, Other |
| Source | Choice | Home Depot, Lowe's, Menards, Amazon, Walmart, Target, Wayfair, IKEA, Instacart, Baymard Institute, Nielsen Norman Group, Other |
| What's Notable | Single line of text | — |
| Contributor | Person | — |
| Related Design Area | Hyperlink | — (optional field) |

3. **Set the default view to Gallery:**
   - View → Create new view → Gallery
   - Show: Pattern Type, Source, What's Notable, Contributor, Date Modified
   - Set as default view

4. **Enable filter panel:**
   - In the Gallery view → Filter icon → check Pattern Type and Source as filter options

5. **Set column ordering** so Pattern Type and Source appear first in the metadata pane

---

## Step 2 — Create the Teams Channel

1. In your design team's Teams workspace, create a new channel: **`comp-library`**
2. Set the channel description: *"Drop competitive screenshots and UX inspiration here. A bot will prompt you to tag it for the searchable library."*
3. Pin a message to the channel explaining the workflow (see template below)
4. Optional: Pin a tab linking to the SharePoint Comp Library so designers can browse without leaving Teams

**Pinned message template:**
> 👋 **Welcome to #comp-library**
> Spot something worth saving? Drop a screenshot here and a bot will ask you to tag it with a pattern type and source. Tagged entries get saved to the searchable [Comp Library](link-to-sharepoint) automatically.
> **Tips:**
> - One screenshot per message works best
> - Add a quick note in your message for context — it'll carry over
> - Hit Skip if you don't want something saved to the library

---

## Step 3 — Build the Power Automate Flow

See `power-automate-flow.md` for the full step-by-step flow configuration.

**Summary of what the flow does:**
1. Triggers when a new message with an image attachment is posted to `#comp-library`
2. Posts an adaptive card reply to that message asking for Pattern Type, Source, and What's Notable
3. When the designer submits the card, saves the image to the SharePoint Comp Library with all metadata populated

---

## Step 4 — Test the workflow

1. Post a test screenshot to `#comp-library`
2. Confirm the adaptive card reply appears within a few seconds
3. Fill in the tagging card and click Save
4. Open the SharePoint Comp Library and confirm the image appears with correct metadata
5. Test the Gallery view filters — filter by Pattern Type and Source together

---

## Ongoing maintenance

- **Taxonomy updates:** If a new pattern type or source needs to be added, update the SharePoint Choice column options. The adaptive card dropdown will need to be updated in the Power Automate flow to match.
- **Freshness:** Consider reviewing entries older than 18 months quarterly — competitive UX patterns go stale. A simple SharePoint view filtered by `Date Modified < 18 months ago` makes this easy to identify.
- **Ownership:** Designate one team member as the library curator. Their main job is periodic taxonomy review — not content moderation.
