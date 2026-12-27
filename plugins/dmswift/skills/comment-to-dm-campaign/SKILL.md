---
name: comment-to-dm-campaign
description: Set up a comment-to-DM campaign on Instagram or a Facebook Page with dmswift. Use when the user wants people who comment a word on a post or reel to get a link, a file or an answer by private message, wants to auto reply to comments, or asks why such a campaign did not answer someone.
---

# Comment-to-DM campaign

Someone comments a keyword on a post or reel. dmswift replies in public and sends that person one private message. This skill uses the tools of the dmswift connector. If they are missing, ask the user to connect dmswift from the plugin's Connectors tab (in Claude Code: `/mcp`).

## Set one up

1. Call `list_pages` and pick the channel. If there are several and the user did not say which, ask.
2. Find the post with `list_live_posts` (newest first). Its `id` is the `post_id` of the campaign. Tell the user which post you mean, by its first words and date. For a post that is not live yet, see "A post that is not published yet".
3. Call `list_campaigns` and look for an active campaign with the same keyword on the same post, or on every post. If there is one, offer to change it with `update_campaign` instead of adding a second.
4. Write the plan and show it to the user:
   - **Keyword:** one short word that is easy to spell. Add the likely variants, separated by commas.
   - **Public reply:** one short line, such as "Sent it to your messages." You can write two or three versions, one per line: each comment gets one of them.
   - **Private message:** what they get, up to a few lines. `{name}` puts in the person's name. For a link, use `button_url` with a `button_title` of up to 20 characters.
   - **Once per person:** `once_per_user` true, unless the user wants otherwise.
   - **End:** `ends_at` or `send_limit`, only if the user wants the campaign to stop by itself.
   Use only links, prices and facts that the user gave you or that `search_knowledge` returned. Ask for a missing link; never invent one.
5. Wait for a clear yes. A campaign that is switched on messages real people.
6. Call `create_campaign` with `page`, `name`, `post_id`, `trigger` "comment", `keywords`, `public_reply`, `dm_text` and the options above.
7. Call `test_campaign_match` with the same `post_id` and two sample comments: one that holds the keyword in a sentence, and one that should not match. The test sends nothing. If the result is not what you expect, fix the campaign with `update_campaign` and test again.
8. Report in a few lines: the post, the keyword, both texts, what the test showed, and how to pause it (`set_campaign_active` with `active` false).

## A post that is not published yet

Pass the campaign inside `create_post` or `update_post`, in the `campaign` field. It starts when the post goes live. Follow the publish-post skill for the post itself.

## When the connection asks the owner first

`create_campaign` then answers `approval_required_for_campaign`. Save the campaign with `active` false and ask the user to switch it on in the dmswift dashboard. `test_campaign_match` checks only campaigns that are switched on, so test after that.

## Later

- **How is it doing:** `get_stats` for the totals, `get_activity_log` for what was sent, and `get_post_insights` for the post.
- **"This person got nothing":** `explain_delivery` with the name or words from the comment. Pass on the reason it gives. When it finds nothing, say that there is no record and list the possible causes.
- **People who commented before the campaign existed:** `preview_rewind`, show the user `will_send`, and call `run_rewind` with that number as `expect` only after they agree.

## Meta's rules, to tell the user when they matter

- One private reply for each comment, within 7 days of the comment.
- Only people who commented or wrote first can be messaged. There are no cold messages and no bulk messages to followers.
- A follow-up reaches only a person who tapped a button or replied, within 24 hours of that.
