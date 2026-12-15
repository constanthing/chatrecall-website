A bigger update: a new safety net for removed conversations, and a round of fixes.

## Highlights

- :sparkles: **Removed conversations wait 30 days in a Trash** Whatever
  removes a conversation, it goes to a Trash in Settings and can be restored
  exactly as it was for 30 days.
- :search: **Search results show much sooner** The list appears before the
  slower checks finish, up to 20 times faster, and repeated automated runs of
  one prompt fold into one card.
- :sync: **"Signed out" only when it is true** A source is called signed out
  only when the browser that holds its sign-in says so, and a site that hits
  its rate limit is shown as paused, not failed.

> Troubleshoot, Sync page, sidebar, Gemini, Mac

## Added

- A Trash in Settings > Sources in detail: each removed conversation with
  why it is there and when it goes for good, Restore, and Empty Trash.

## Improved

- The Sync page shows its history at once, and the window no longer stalls
  during a sync.
- After start-up, the first sync waits for your browsers to reconnect, and a
  browser that connects during a sync joins it.
- The Troubleshoot window closes with its X, Escape or a click outside, and
  its buttons stay on screen. Email to ChatsRecall opens a new email in your
  email program with the report and a picture attached.
- A prompt sent in Gemini or Google AI Mode moves that conversation to the top
  of the list.

## Fixed

- Gemini could save a prompt under the wrong conversation.
- The sidebar rows now add up to All Sources: Manual Import, Copilot and
  hidden sources sit under Other, and the Usage chart counts every source.
- A rename waiting to reach a source could stay pending forever after an
  unrelated error, or be undone by a browser signed in to a different account.
- On a Mac, the support report no longer mentions Windows folders or proxy
  settings.
