---
name: video-hook-teardown
description: Take one short video apart: first seconds frame by frame, what is said, when the app comes in, then a brief a creator can film from. Use when the user shares a post link.
---

# Video hook teardown

From one post link to a brief a creator can film the same day.

## Before you start

- Call `status` for the user's apps and credits. Reading a live post is paid; each extra part (frames, comments, breakdown) is paid on its own. Say the price first.
- A post already in HookTrack's library (from `library_search`) is read by its id, mostly free.

## Steps

1. `library_post` with link and transcript: its numbers, its author's usual views, how far over the usual it went, and for TikTok its own captions line by line (free).
2. `library_post` with link and frames from 0 to 3: the hook's first seconds as one picture, each frame marked with its second.
3. Optional, paid: `library_post` with link and breakdown: hook, format, beats and words on screen by second, and how the app comes in.
4. `library_search` with the same format and hook, brief: two or three more posts that work the same way.

## Answer

A brief: the hook (first line and first frame), the beats by second, the moment and the way the app comes in, what to keep and what to change for the user's app, and the reference links. Offer `library_save` with share to put the references on one page for the creator.

## Keep what you found

After the research, offer to keep the results in HookTrack instead of leaving them in the chat. One step at a time, each only on the user's yes:

1. Keep the finds. Live finds already stay in HookTrack (Library › Found by you). `library_save` keeps library posts in Saved; `library_save` with share makes one page of the best finds (library posts and live finds) to send a creator or a teammate.
2. Turn finds into formats. `write_format` with action add for each idea, then `edit_refs` with the posts it copies and the hook of each.
3. Invite creators. The user invites them on HookTrack's Settings › Members with the creator role; a creator sees only the accounts given to them.
4. Give formats to accounts. `write_account` with action add for each account the team posts from, then action update with the formats that account posts.
5. Track views by format. `compare` with by formats ranks the formats, `format` opens one, `list_accounts` with pulse shows which accounts need a look.
6. Link the app. RevenueCat, Superwall, Adapty or App Store Connect on HookTrack's Settings › Integrations; then `spikes` and `app_by_day` show installs next to the views.
7. Test formats. `write_test` with action add puts two versions of a format against each other, `plan_post` gives each new post its version, `list_tests` says which one wins.

If the workspace has no plan (credits only), steps 2 to 7 need one: say so once and point to Plans on HookTrack. Never change anything without the user's yes.
