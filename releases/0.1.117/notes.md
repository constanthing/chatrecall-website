A big fix release, mostly about saving every chat and meeting whole.

## Highlights

- :file: **Saved chats stay whole** When an AI site sends an answer
  ChatsRecall can't read, or the computer stops in the middle of a save, the
  chat you already had is kept.
- :srcChatgpt: **ChatGPT voice chats keep their words** What you said and
  what ChatGPT answered are now saved. Voice chats already in your library
  are read again over the next syncs.
- :sparkles: **Ask starts right away** Ask opens on the question you just
  typed, and no longer waits for a search or a sync to finish.

> Gemini, Claude, Fireflies, browser names, your email

## Added

- Settings, under Help & support, has a place to add or change your email
  address. Setup asks for it on its first screen, and you can skip it. These
  screens were tested on Windows, not on a Mac.
- The Sync page calls your browsers by name, such as Chrome, Comet or Edge.
  When you are signed out of an AI everywhere, a button opens its site in the
  right browser.
- ChatsRecall asks before it saves meetings from a Fireflies or Zoom account
  it has not seen before.
- ChatsRecall now also looks for new Fireflies meetings between syncs, after
  a meeting in your calendar ends or while Fireflies is open in your browser.

## Improved

- Chats of every age now get their full text, not only those from the last 18
  months. Newer chats still come first.
- A follow-up in an open Claude chat is saved as soon as the answer is
  finished.
- Ask removes common kinds of API keys and access tokens from what it finds
  before anything goes to the AI. Your question is sent as you typed it, and
  passwords in plain words are not recognised.
- Saving a chat no longer reads through the whole search index, and opening a
  chat no longer waits for a save.
- With "People's words only" on, a search you leave open no longer starts
  over each time a sync saves a chat.
- The regular check for new Claude Code chats reads only the files that
  changed. The first check after each start still reads them all.
- A source that is signed out or whose sync failed now shows the reason and a
  Troubleshoot button.
- The notice about crash and usage reports is clearer: they may be connected
  with your purchase or the email address you gave us. Nothing is sent until
  you answer the new notice.

## Fixed

- Gemini replies are saved only once they are finished, and replies that were
  saved cut off are completed. Older messages in long Gemini chats are
  fetched too.
- Fireflies meetings from before February 2025 are no longer left out.
- Messages you type while Claude Code is working, and text after a slash
  command, are now saved.
- Pins on Claude Code sessions match claude.ai again, in both directions.
- A saved ChatGPT or Claude chat is no longer removed when you open its link
  while signed in to another account.
- Incognito chats in Claude are no longer saved.
- If you rename a chat twice in a row, the newest name is the one that is
  sent.
- If Read AI refuses the meeting list, ChatsRecall asks once more before it
  gives up.
- On Windows with Chrome, sync windows no longer stay behind when ChatsRecall
  quits or crashes during a sync. If old sync windows are still minimized,
  close them once.
- Troubleshoot no longer calls a sync you stopped yourself a failure.
- Cards in the corner of the window no longer cover each other, and the
  buttons on the Help & support page are no longer cut off.

## Removed

- "Use on my phone" is hidden, except on computers that already use it.
