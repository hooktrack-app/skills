---
name: kill-or-scale-review
description: Weekly review of an app's content formats: what to post more, what needs a new call to action, what to stop, which A/B tests to end. Use for a weekly review or what is working.
---

# Kill or scale review

Once a week: decide what happens to each format and each running test. Read first; change only on the user's yes.

## Before you start

- Call `status`. This review needs a plan with tracked accounts; installs need an app linked on Settings › Integrations.

## Steps

1. `compare` with by formats and period 7d: each format's views and its verdict - scale (views and installs: post it on more accounts), fix_cta (views but few installs: change how the app comes in), kill (no views and no installs after a fair try), keep, testing (too new) or stopped_early.
2. `spikes` with by formats and period 30d: the installs each format brings. Its note says when no app is linked.
3. `app_by_day` with rates (where RevenueCat is linked): trials, paid and revenue over the period, to see if the week moved money.
4. `list_tests`, then `list_tests` with test for each running test that has a leader.
5. `list_accounts` with health: the accounts to fix.

## Answer

The formats to scale, fix, keep testing and kill, each with its verdict, its numbers and where its installs come from; the tests ready to end with the winner and what was learned; the accounts to fix. Then ask before changing anything. On the user's yes: `write_format` with action update (its status), `write_test` with action update (the result and what was learned).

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
