# Daily Instagram run: @afb.uae (Artful Box)

Each run publishes exactly ONE item from `queue.json`: the `posts` list for the morning run,
the `reels` list for the afternoon run. The run's prompt says which list to use.

- Repo: `zohaibintikhaab-pixel/artfulbox-instagram` (public, GitHub Pages)
- Public file base URL: `https://zohaibintikhaab-pixel.github.io/artfulbox-instagram/` + the path in `files`
- Windsor.ai connector: `instagram`, account id `17841448784426945` (@afb.uae)
- Time zone: Asia/Dubai (UTC+4)

## Steps
1. Attach the repo with push access (`add_repo` owner `zohaibintikhaab-pixel`, repo `artfulbox-instagram`,
   access `push`), clone it with `--depth 1`, and read `GUIDE.md` and `queue.json`.
2. Get today's date in Asia/Dubai. In the chosen list, pick the item whose `date` is today and whose `status` is
   `pending`. If there is none, pick the earliest `pending` item with `date` before today, if any.
   If nothing qualifies (e.g. today's item is already `posted`), stop without publishing.
3. Caption: use the item's `caption` if present. Otherwise write one following `GUIDE.md` exactly, from the item's
   `notes`, `kind` and `format`. Check: exactly 5 hashtags, no developer or brand names from the boxes,
   contact line present, under 2,200 characters.
4. **Get the user's approval before publishing (required since 3 Dec 2026).** Do NOT publish in the scheduled run.
   Instead: send the image(s) with `SendUserFile`, then `SendUserMessage` with the item id, kind, and the exact caption,
   asking the user to reply "approve" (or with changes). Also send a `PushNotification` (<routine_summary> tags) saying
   today's post/reel is ready for approval. Set the item's `status` to `awaiting_approval`, commit and push, then stop.
   Only when the user replies in that session approving it, publish with Windsor.ai `execute_action`
   (connector `instagram`, account `17841448784426945`):
   - `kind: image` → `create_image_post` with `image_url` and `caption` (add a short factual `alt_text`)
   - `kind: carousel` → `create_carousel_post` with `image_urls` (all files, in order) and `caption`
   - reels → `create_video_post` with `video_url`, `caption`, `share_to_feed: true`
   Items left in `awaiting_approval` from earlier days are not published automatically; list them in the next approval message.
5. On success: set the item's `status` to `posted` and add `media_id`, `posted_at` (ISO, +04:00) and the final
   `caption`. Commit with a short message and push to `main` (use `-c push.negotiate=true`).
6. On failure: retry once. If it still fails, set `status: "error"` with `error` text, commit and push, and
   notify the user with the reason.
7. If 5 or fewer `pending` items remain in this list, tell the user it's time to add new designs.
8. End with one line: what was published (id, kind) and the media id.
