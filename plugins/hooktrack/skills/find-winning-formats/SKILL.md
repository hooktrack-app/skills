---
name: find-winning-formats
description: Find short-video formats worth testing for a consumer app from what works for similar apps right now. Use when the user asks what to post next or for content ideas in their niche.
---

# Find winning formats

Find three formats the user does not run yet, each backed by real posts that work now.

## Before you start

- Call `status`: the user's apps, and their credits. Live search is paid in credits; the library and the App Store reads are free.
- Ask for the app's App Store name or link if you do not have it, and a few words viewers would search in its niche.

## Steps

1. `research` with find app and the app's name (free): its rating, its newest reviews, its place in its chart. The lowest-star reviews say in users' own words what they hate and want: good hooks.
2. `library_trends` with days 30 and myApp set to the app: which formats, hooks and looks rise for apps like it.
3. `library_search` with brief, sorted trending, filtered by the formats and hooks that rise. Look at the numbered cover sheets.
4. `research` with the niche's phrases (paid: say the price and credits left first; if it answers a quote, ask the user and run it with confirm only on their yes). Read the posts furthest over their own account's usual views first; small accounts' numbers say less.
5. For the two or three best posts, `library_post` with id (library) or link (live, paid) and frames, to see the first seconds.

## Answer

Three formats, each with: a short name, why it works now (the numbers you read), its hook pattern in one line, how the app comes in, and three example posts with their links. Do not add anything to HookTrack yet.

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
