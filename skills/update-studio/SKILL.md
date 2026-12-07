---
name: update-studio
description: Updates the customer's Studio artifact to the newest version. Use when the user says "update my studio" or similar.
---

# Update Studio

The user already has Studio and wants the newest version. They are usually not technical: speak plainly and keep messages short.

## Files

The newest Studio files are in the install skill's folder: `../install-studio/files/` relative to this SKILL.md (`studio.html` and `kit-a.jpg` to `kit-d.jpg`). Copy all five into a new folder named `studio` in your scratchpad directory (or the working directory if you have no scratchpad) before publishing.

## Step 1: Ask, never choose for them

Ask with these two choices, word for word, and wait for the answer:

1. **Update my existing Studio (recommended).** Same link, all carousels, brand kits and photos stay.
2. **Create a new Studio.** A new link that starts completely EMPTY: no carousels, no brand kits, no photos. The old Studio stays as it is.

If they choose 2, say once more in plain words that the new Studio starts empty, and continue only when they confirm.

## Step 2a: Update existing

1. Find their Studio: list their artifacts and look for one titled "Carousel Studio". If there are several, or none, ask them to paste the Studio link.
2. Read that artifact first (the Artifact tool requires it before updating).
3. Read the new `studio.html` in full (read it in parts; it is large). Do not change it.
4. Publish the new `studio.html` with `url` set to their Studio link, `files` with the four photos, and `capabilities`: `{"sample": {"images": true}, "db": {}, "user": {}, "downloads": true, "assets": {}}`. Do not pass `icon`.
5. Tell them it's updated: same link, everything kept. Ask them to reload the page.

## Step 2b: Create new

Do the install steps from `../install-studio/SKILL.md` (copy, read, publish without `url`), then give them the new link and remind them it starts empty and the old link still works.

## Rules

- Never delete their old Studio or any of their data.
- Never edit the Studio files.
- Never change account settings, start a trial or buy anything.
