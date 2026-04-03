# Power Automate Flow — Comp Library Bot

This document describes the Power Automate flow that watches the `#comp-library` Teams channel, prompts for tags when a screenshot is posted, and saves the image + metadata to SharePoint.

Build this in **Power Automate (make.powerautomate.com)** using the standard connectors for Microsoft Teams and SharePoint. No premium connectors required.

---

## Flow overview

```
TRIGGER
New message posted in #comp-library with an image attachment
        ↓
CONDITION
Is the attachment an image? (filter non-images like links or files)
        ↓ Yes
POST ADAPTIVE CARD
Reply to the message with the tagging card (adaptive-card.json)
        ↓
WAIT FOR RESPONSE
Wait for the designer to submit or skip the card
        ↓
CONDITION
Did they click "Save to Library" or "Skip"?
        ↓ Save                          ↓ Skip
SAVE TO SHAREPOINT             POST CONFIRMATION
Upload image + metadata        Reply: "No problem — screenshot
to Comp Library                stays here in the channel."
        ↓
POST CONFIRMATION
Reply: "✅ Saved to Comp Library
— [Pattern Type] · [Source]"
```

---

## Step-by-step build instructions

### Step 1 — Trigger

**Connector:** Microsoft Teams
**Action:** When a new message is added to a channel

- Team: [your design team]
- Channel: `comp-library`

---

### Step 2 — Check for image attachment

**Connector:** Control
**Action:** Condition

Check that the message contains an attachment and that the attachment content type starts with `image/`.

Expression:
```
startsWith(triggerBody()?['attachments']?[0]?['contentType'], 'image/')
```

If false → end the flow (do nothing for non-image posts like links or text-only messages).

---

### Step 3 — Post the adaptive card

**Connector:** Microsoft Teams
**Action:** Post an Adaptive Card and wait for a response

- Post as: Flow bot
- Post in: Channel
- Team: [your design team]
- Channel: `comp-library`
- Message: Reply to the triggering message (use the message ID from Step 1)
- Adaptive Card: Paste the contents of `adaptive-card.json`

Set a **timeout** of 7 days — if nobody responds in 7 days, the card expires silently.

---

### Step 4 — Branch on response

**Connector:** Control
**Action:** Switch on the `action` field from the card response

- **Case: `saveToCompLibrary`** → proceed to Step 5
- **Case: `skipCompLibrary`** → proceed to Step 7 (skip confirmation)

---

### Step 5 — Download the image

**Connector:** Microsoft Teams
**Action:** Get file content

Use the attachment URL from the triggering message to download the image binary.

Dynamic value: `triggerBody()?['attachments']?[0]?['contentUrl']`

---

### Step 6 — Save to SharePoint

**Connector:** SharePoint
**Action:** Create file

- Site: [your SharePoint site URL]
- Folder path: `/Comp Library`
- File name: Use a dynamic name combining source + date:
  `[Source]-[PatternType]-[timestamp].jpg`
  e.g. `HomeDepot-CartCheckout-20260402.jpg`
- File content: output from Step 5 (image binary)

Then immediately after, update the file's metadata:

**Action:** Update file properties

- Pattern Type: `outputs('Post_adaptive_card')?['body/data/patternType']`
- Source: `outputs('Post_adaptive_card')?['body/data/source']`
- What's Notable: `outputs('Post_adaptive_card')?['body/data/whatsNotable']`
- Contributor: triggering message sender
- Related Design Area: `outputs('Post_adaptive_card')?['body/data/relatedDesignArea']`

---

### Step 7 — Post confirmation reply

**Connector:** Microsoft Teams
**Action:** Reply to a message

**If saved:**
> ✅ Saved to Comp Library — **[Pattern Type]** · **[Source]**
> [Open Comp Library →](link-to-sharepoint-library)

**If skipped:**
> No problem — this stays here in the channel.

---

## Tips and gotchas

- **Image size limit:** SharePoint has a 250MB file limit per file, which is well above any screenshot. No special handling needed.
- **Mobile screenshots:** Screenshots taken on mobile phones are often saved as HEIC format. Power Automate handles these, but SharePoint previews may not render them — consider adding a conversion step to JPG if this is common.
- **Multiple images in one post:** The flow as described only processes the first attachment. If designers often post multiple screenshots in one message, add a loop (`Apply to each`) around Steps 5–6 to handle each attachment.
- **Bot identity:** The adaptive card posts as "Flow bot" by default. For a more polished feel, create a named Teams bot via Azure Bot Service and use that identity instead.
- **Rate limiting:** Power Automate has a 30-day run history and flow limits based on your Microsoft 365 license. At typical comp capture frequency (a few screenshots per week), this is well within limits.
