---
name: publish-post
description: Draft, schedule or publish a post, carousel, reel or story on Instagram or a Facebook Page with dmswift. Use when the user asks to post, schedule or draft something for Instagram or Facebook, to turn text into an Instagram image or carousel, or to change or cancel a scheduled post.
---

# Publish a post

Work in two steps: a draft first, and public only after the user approved what they saw. This skill uses the tools of the dmswift connector. If they are missing, ask the user to connect dmswift from the plugin's Connectors tab (in Claude Code: `/mcp`).

## 1. Prepare

1. Call `list_pages` and pick the channel. Its `platform` says Instagram or Facebook. If there are several and the user did not say which, ask.
2. To match the account's style, read the last posts with `list_live_posts`.
3. Get the media. An Instagram post always needs some:
   - **A public image or video URL:** put it in `media_urls` of `create_post`.
   - **Only words** (a quote, tips, a hook): `render_text_card` draws the image. Pass `slides` for a carousel. It returns the `media_ids`.
   - **A file on the user's phone or computer:** `request_upload_link`, give the user the `url`, and when they say they are done call `get_uploaded_media` with the `token`.
   Never ask the user to host a file in public.
4. On Instagram set `ig_type`: `feed` is one photo, `carousel` is 2 to 20 items, `reel` is one video, `story` is one photo or video. A caption holds up to 2,200 characters and 30 hashtags. A link in a caption cannot be tapped, so suggest a comment-to-DM campaign when the user wants people to get a link.

## 2. Draft and show

1. Call `create_post` without `schedule_at`. That makes a draft, and nothing is public.
2. Show the user the channel, the format, the full caption, the media, the first comment if there is one, and any `warnings` in the answer.
3. Change it with `update_post` until they are happy.

## 3. Go public, only after a yes

- **Now:** `publish_post` with `dry_run` true, then without it.
- **Later:** `update_post` with `schedule_at` in Unix seconds, at least 10 minutes ahead. Say the date, the time and the time zone back to the user before you set it.
- The user's yes covers the version they saw. Show it again if anything changed.

Afterwards read the post with `get_post` and give the user its link, or the time it is scheduled for.

## Answers to know

- **`pending_approval`:** the post waits for the owner in the dmswift dashboard. That is a success. Do not send it again. Such a connection cannot schedule: leave the draft, and use `publish_post` to ask for the approval, or let the user schedule it in the dashboard.
- **`err.publish_interrupted`:** the post may be live already. Do not retry. Look with `get_post` or `list_live_posts`.
- **`err.ig_publish_limit`:** Instagram's own limit for 24 hours is used up. Offer a later time.
- **`daily_cap`, `plan_limit` or `trial_ended`:** stop, and tell the user what the answer's `next_step` says.

## Changing and deleting

Published posts cannot be edited here. `delete_post` removes an Instagram post from dmswift only, and it stays on Instagram until the user deletes it in the Instagram app. On Facebook, `also_remote` true deletes the live post for good, so ask first.
