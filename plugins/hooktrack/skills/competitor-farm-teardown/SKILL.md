---
name: competitor-farm-teardown
description: Take apart how a rival app markets on short video: the TikTok accounts pushing it, their posts, its paid ads and App Store reviews. Use when the user names a competitor.
---

# Competitor farm teardown

See a rival app's whole short-video setup: its accounts, its formats, its ads, what its users say.

## Before you start

- Call `status` for the user's apps and credits. Several steps are paid: say each price in credits, and the credits left, before running it.
- Get the rival app's App Store name or link.

## Steps

1. `research` with find app and the rival's name (free): rating, newest reviews, chart place.
2. `research` with find farm and the rival's name (paid): the TikTok accounts pushing it, each with why it is listed, and their avatars in one sheet.
3. `research` with account for the two or three strongest of them (paid each): their usual views, newest posts, how often they post, whether they still post.
4. `research` with find ads and the rival's name (paid): the ads it runs on TikTok, and for the first ones how long viewers stay.
5. `library_search` with app set to the rival and brief: its posts already in the library, labeled by format and hook.
6. For its best two posts, `library_post` with link and frames (paid) to see how the app comes in.

## Answer

Short lines: how many accounts push it and what they have in common, its two or three formats that work best (with links), what its ads show, what its users love and hate in their own words, and three formats the user could make from this.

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
