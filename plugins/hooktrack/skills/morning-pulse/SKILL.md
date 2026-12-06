---
name: morning-pulse
description: A founder's morning read of their TikTok, Instagram and YouTube accounts: what rose, what died, what viewers ask, whether installs followed. Use for a daily or morning check.
---

# Morning pulse

A short daily read for a founder who posts from many accounts: what flew, what died, what to do today. Read only; change nothing unless the user says yes.

## Before you start

- Call `status` first: it lists the user's apps (workspaces) and when numbers were last read. With more than one app, ask which, or pass workspace on every call.
- Pass the user's timezone when you know it, so days match their screen.

## Steps

1. `overview` with period 7d: views, posts, and how many accounts sit in each pulse bucket.
2. `list_accounts` with pulse: each account is flagged or dead, new, stuck low, quiet, spiking, holding or below. Read the worst first.
3. `list_posts` with period 7d: the posts that flew. Look at their covers; name each one's format and hook.
4. `spikes` with period 30d: whether installs followed the posts. If its note says no app is linked, skip installs and say how to link one (step 6 below).
5. Optional, paid: `post` with comments on the top post, to see who asks which app this is and what they ask. Say the price in credits first and run it only on the user's yes.

## Answer

In a few short lines:

- what flew and why (its format and hook), with its link;
- the accounts that need a look today and one thing to do about each;
- whether installs followed the top posts;
- at most three things to do today, each with its HookTrack link.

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
