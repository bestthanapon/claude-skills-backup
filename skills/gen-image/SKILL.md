---
name: gen-image
description: Generate images via ChatGPT in the browser. Use when the user wants an image, illustration, icon, or graphic created. Invoked as /gen-image <description> [--count N] [--out <folder>]. Drives chatgpt.com through the Claude in Chrome extension and saves results locally.
---

# Generate Image via ChatGPT

Generate images by driving chatgpt.com through the Claude in Chrome extension, then save them locally.

## Arguments

`/gen-image <image description> [--count N] [--out <folder>]`

- `<image description>`: what to generate (any language; will be expanded into a detailed English prompt)
- `--count N`: number of images (default 1)
- `--out <folder>`: destination folder (default `./images/` in the current working directory)

## Execution

Delegate the whole job to the `chatgpt-image-gen` agent via the Agent tool. Pass it:

1. The user's description verbatim
2. The count and destination folder (create the folder if missing)
3. Instruction to follow its full workflow: prerequisites check → prompt crafting → browser generation → download → verify

## Hard rules (enforce, and repeat to the agent)

- If the Chrome extension is not connected: stop and tell the user to connect it. No fallback to computer-use on the browser.
- If ChatGPT shows a login page: stop and ask the user to log in manually. Never enter credentials.
- If rate-limited or refused by content policy: report ChatGPT's message verbatim and stop.

## Report to user

- Final prompt(s) used
- Saved file path(s)
- Any limits or failures encountered
