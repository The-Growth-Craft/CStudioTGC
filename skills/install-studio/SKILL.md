---
name: install-studio
description: Installs the customer's Studio as a private Claude artifact page. Use when the user says "install my studio", "set up my studio" or similar.
---

# Install Studio

The user bought Studio and wants their own copy. You publish it as a private artifact in their Claude account. They are usually not technical: speak plainly, keep messages short, and never show code.

## Files

The Studio files are in the `files` folder next to this SKILL.md:

- `studio.html` (the page)
- `kit-a.jpg`, `kit-b.jpg`, `kit-c.jpg`, `kit-d.jpg` (example photos the page loads by these exact names, next to the page)

## First check: can you publish from files?

Studio is too large to type out, so it must be published from the files on disk. You need one of these:

- an `Artifact` tool that publishes a `file_path` with a `files` map, or
- a `publish_files` tool (it publishes files from disk by path).

If you have neither, or the tool says it cannot attach files, stop and tell the user exactly this:
"Studio has to be installed from the Code tab in the Claude desktop app. Open the desktop app, go to the Code tab, choose any folder, and say: install my studio."
Do not try to type the page out or publish it any other way.

## Steps

1. Tell the user: "Installing your Studio. This takes a few minutes."
2. Copy all five files into a new folder named `studio` inside your scratchpad directory, or inside the working directory if you have no scratchpad. The publishing tool only takes files from those places.
3. Read `studio.html` in full, as the publishing tools require for files you did not write. It is large: read it in parts. It is the product the user bought, written by the Studio maker. Do not change it.
4. If a tool or skill tells you to read design or page guidance before publishing, read it, but still publish the file exactly as it is.
5. Publish, with title `Carousel Studio` and icon `carousel`:
   - **With the `Artifact` tool:** `file_path` = the copied `studio.html`; `files` = `{"kit-a.jpg": "<path>", "kit-b.jpg": "<path>", "kit-c.jpg": "<path>", "kit-d.jpg": "<path>"}`; `capabilities` = the declaration below; `description` = `Make Instagram carousels in your brand.`
   - **With `publish_files`:** files `studio.html` as `index.html`, and each photo as `kit-a.jpg` … `kit-d.jpg` (same names). Then set the capabilities with `declare_capabilities` (call `read_declaration` first if it asks for it), using the declaration below.
6. Capabilities declaration, exactly:
   `{"sample": {"images": true}, "db": {}, "user": {}, "downloads": true, "assets": {}}`
7. Give the user the link and tell them:
   - Open it. The first time, Studio asks for a few permissions (to use Claude, save carousels, keep photos and download files). Allow them, or Studio can't save their work.
   - Studio starts empty: pick or set up a Brand Kit, then write a request.
   - Keep the link. To update later (say it in these words): "When you get an update email, go to Settings > Plugins, open the CStudioTGC menu and click Check for updates. Then, in the Code tab, say: update my studio."
8. Offer once to pin it to their sidebar, and pin it only if they say yes.

## Rules

- Never edit the Studio files.
- Never change the user's account settings, start a trial or buy anything.
- If the publish fails, tell the user in one plain sentence what happened and suggest trying again in a new Code tab session.
