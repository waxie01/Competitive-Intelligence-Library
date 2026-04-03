# Competitive Intelligence Library

**Idea 15** from `ace-design-tools-ideas.md` — a searchable, tagged repository of competitive screenshots and UX inspiration, built on SharePoint with a frictionless Teams submission flow.

## Status: Ready to build
All configuration and flow artifacts are documented here. No developer required — this can be built by a designer or team lead with SharePoint and Power Automate access.

---

## How it works

```
Designer posts screenshot to #comp-library in Teams
              ↓
Bot replies with a tagging card (pattern type + source + notes)
              ↓
Designer fills in 2–3 fields and clicks Save
              ↓
Image + metadata saved to SharePoint Comp Library automatically
              ↓
Searchable by the whole team instantly
```

The key design decision: **the channel IS the tool.** No new app to learn, no right-click action to remember. Designers already drop screenshots in Teams — now they just do it in a dedicated channel.

---

## Files in this folder

| File | What it is |
|---|---|
| `setup-guide.md` | End-to-end setup walkthrough — start here |
| `sharepoint-config.md` | Exact column, view, and filter panel configuration for the SharePoint library |
| `power-automate-flow.md` | Step-by-step instructions for building the Power Automate flow |
| `adaptive-card.json` | The adaptive card JSON — paste directly into the Power Automate flow |

---

## Taxonomy

### Pattern Types
PDP Layout · PLP / Category Layout · Search & Filtering · Cart & Checkout · Navigation & IA · Onboarding & Auth · Account & Profile · Empty States · Error States · Promotions & Offers · Mobile Patterns · Accessibility · Other

### Sources
Home Depot · Lowe's · Menards · Amazon · Walmart · Target · Wayfair · IKEA · Instacart · Baymard Institute · Nielsen Norman Group · Other

*To add a new option: update the SharePoint Choice column AND the `adaptive-card.json` choices array, then update the Power Automate flow with the new card.*

---

## Build order

1. **SharePoint first** — create the library and configure columns (`sharepoint-config.md`)
2. **Teams channel** — create `#comp-library` and pin the welcome message (`setup-guide.md` Step 2)
3. **Power Automate flow** — build the bot using the flow doc and adaptive card JSON
4. **Test** — post a screenshot, confirm the card appears, confirm it saves to SharePoint
5. **Announce** — post in your main design channel explaining the new channel

---

## Estimated effort

| Task | Time |
|---|---|
| SharePoint library setup | ~1 hour |
| Teams channel + pinned message | ~15 minutes |
| Power Automate flow | ~1–2 hours |
| Testing | ~30 minutes |
| **Total** | **~3–4 hours** |

---

## Picking this up in VS Code

All the artifacts you need are in this folder. When you're ready to build on your work laptop:

1. **Open this project in VS Code** — open the `Project Brainstorming` folder so Claude Code has full context
2. **Tell Claude Code what you want to do** — something like: *"I want to build the Competitive Intelligence Library. Start with the SharePoint setup — read the README and sharepoint-config.md first."*
3. **Claude Code can drive Chrome for you** — if you open Chrome and navigate to your SharePoint site, Claude Code can navigate the UI, create the library, add columns, and configure views while you watch. Same for make.powerautomate.com when you get to the Power Automate flow.
4. **The adaptive card is ready to paste** — `adaptive-card.json` gets copied directly into the Power Automate flow's "Post adaptive card" step. No editing needed.

### Suggested prompts to use in VS Code

- *"Read the README and sharepoint-config.md, then help me build the SharePoint library. I'm logged into SharePoint in Chrome."*
- *"The SharePoint library is done. Now help me build the Power Automate flow — read power-automate-flow.md and navigate to make.powerautomate.com."*
- *"The flow is built. Help me write the pinned welcome message for the #comp-library Teams channel."*

### What Claude Code won't be able to do
- Create the Teams channel itself (do this manually in Teams — takes 2 minutes)
- Approve any SharePoint admin permissions if your site requires IT sign-off
- Access your Microsoft 365 tenant without you being logged in first
