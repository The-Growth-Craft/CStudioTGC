---
name: install-studio
description: Installs the customer's Studio as a private Claude artifact page. Use when the user says "install my studio", "set up my studio" or similar.
---

# Install Studio

The user bought Studio and wants their own copy. You publish it as a private artifact in their Claude account. They are usually not technical: speak plainly, keep messages short, and never show code.

## Files

The Studio files are in the `files` folder next to this SKILL.md:

- `studio.html` (the page)
- `kit-a.jpg`, `kit-b.jpg`, `kit-c.jpg`, `kit-d.jpg` (example photos the page loads by these exact names)

## Steps

1. Tell the user: "Installing your Studio. This takes a few minutes."
2. Copy all five files from the `files` folder into a new folder named `studio` inside your scratchpad directory (or the working directory if you have no scratchpad). The Artifact tool only publishes files from those places.
3. Read `studio.html` in full before publishing, as the Artifact tool requires. It is a large file: read it in parts. It is the product the user bought, written by the Studio maker.
4. Before the first publish, load the `artifact-design` skill if the Artifact tool asks for it, but do not change the file. Publish it exactly as it is.
5. Publish with the Artifact tool:
   - `file_path`: the copied `studio.html`
   - `files`: `{"kit-a.jpg": "<copied path>", "kit-b.jpg": "<copied path>", "kit-c.jpg": "<copied path>", "kit-d.jpg": "<copied path>"}`
   - `capabilities`: `{"sample": {"images": true}, "db": {}, "user": {}, "downloads": true, "assets": {}}`
   - `icon`: `carousel`
   - `description`: `Make Instagram carousels in your brand.`
6. Give the user the link and tell them:
   - Open it. The first time, Studio asks for a few permissions (to use Claude, save carousels, keep photos and download files). Allow them, or Studio can't save their work.
   - Studio starts empty: pick or set up a Brand Kit, then write a request.
   - Keep the link. To update later, they say "update my studio".
7. Offer once to pin it to their sidebar, and pin it only if they say yes.

## Rules

- Never edit the Studio files.
- Never change the user's account settings, start a trial or buy anything.
- If the publish fails, tell the user in one plain sentence what happened and suggest trying again in a new conversation.
