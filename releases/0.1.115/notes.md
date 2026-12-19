An important fix release: please update, because 0.1.114 could lose what
it saved.

## Highlights

- :sync: **Everything you save is kept again** In 0.1.114, one background save
  that met a busy archive could stay open, and everything saved after it
  looked fine but was lost at the next restart. A failed save is now undone at
  once, and the saves after it are kept.
- :search: **Search answers during a sync** A search typed while a sync, an
  index pass or a backup was running could sit for 20 to 30 seconds. It now
  answers in well under a second.

> Claude sign-in, sync pacing, Troubleshoot, colours

## Improved

- Your archive is now saved in a mode where reading it (by a search, or by a
  backup program copying it) never holds up saving. The switch happens once,
  on the first start.
- When an AI account pulls its history for the first time, ChatsRecall reads
  at most 6 conversations a minute from Google, 10 from ChatGPT and 20 from
  other AIs, so first syncs stay gentle on your accounts.
- The app's colours come from one shared set, so light and dark themes match
  everywhere, including built-in controls.

## Fixed

- Claude, Claude Code and Cowork no longer show "not signed in" after one
  missed check: ChatsRecall asks a second time first, and Troubleshoot
  explains a failure that came from a signed-out browser.
- The window no longer freezes for half a minute while a sync saves the order
  of a long conversation list, or for a few minutes right after a sync.
- Troubleshoot no longer reports "Security software blocked ChatsRecall"
  because of an email that mentions security software, and its note to IT
  now covers browsers that are not allowed to start helpers.
