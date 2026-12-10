A big update: search works differently, and there are new things to try.

## Highlights

- :search: **Search shows why a result matched** The word you searched for
  now shows on every card, the best results come first under Top matches,
  and matches that only a tool printed are labelled and listed last.
- :link: **Use ChatsRecall on your phone** Settings > Other apps > Use on my
  phone links a phone to this computer with one scan of a QR code: the phone
  can then list, search and open your conversations. You can see each linked
  phone, pause it or remove it, and it stays off until you turn it on.
- :sparkles: **Suggest a better title** In a conversation, ask your AI for a
  title written from all of its prompts. It is kept in ChatsRecall only, and
  the original title stays one click away.

> search, first sync, Claude, Windows, Settings

## Added

- Use on my phone, in Settings > Other apps: turn it on, show a QR code that
  works once and for a few minutes, and manage the phones and apps linked to
  this computer. A switch decides whether they may use Ask AI.
- Suggest a better title, next to Rename in a conversation's header. Before
  anything is sent it says which AI will read the prompts and how many; the
  AI's replies are never sent.
- Top matches: the results where your own words match best, above the rest.
- Copies of one exchange, such as a session also saved as imported emails,
  fold into one card with "+N copies"; each copy still opens.
- Settings > Search: a private log of your searches (query, number of results
  and what you opened), kept only on this computer to measure search quality
  and never sent anywhere. It is on; turn it off there.
- Settings > Search: let your AI title the part of a result that holds your
  words. Off by default, at most 40 a day, and it costs a little on your AI
  key.

## Improved

- Search cards always show the word you searched for, and say where it was
  found. Matches only in a tool's output are labelled and come after the
  rest, and routing text at the start of a title, such as a ticket number,
  moves into a small tag.
- Pasted boilerplate and instructions repeated across conversations no
  longer push the conversations you meant down the list.
- A search finds and highlights a word whether or not you typed its accents,
  including in filters that match the start of a word.
- The first sync of every AI and account brings in its newest 25
  conversations first, so they are searchable within minutes. Before, only
  the very first AI you set up got this.
- Every Projects control has a tooltip saying what it does.
- Wave conversations show the time as well as the date.
- The Files page and the New Chat card refresh when your library changes.
- The "Last synced" stamp no longer reads every sync's log every five
  seconds, which on a well-used library was about 100 MB each time. Sync logs
  older than 14 days are now deleted.
- "All Sources" in the sidebar follows your theme's accent colour.
- Claude Code's summaries of a compacted session are kept apart from your own
  prompts.

## Fixed

- On some Windows PCs the browser extension never connected to the app, in
  Chrome or Edge, because a Windows component it needed wasn't installed. The
  app now brings everything it needs.
- Renaming or pinning a Claude conversation could say it worked when Claude
  had not changed it.
- Closing the first-run setup with its X marked setup as done, and quitting a
  replay of it brought it back at every launch.
- An AI you chose not to sync showed as Skipped in sync history instead of
  asking for your OK.
- The window shown while the database upgrades was always dark, and a failed
  upgrade said nothing.
- Images in Ask archive answers no longer load from addresses outside your
  library.
- A network folder can no longer be chosen as the projects folder, where it
  failed quietly.
- The Settings sidebar starts at the top of the window, and its title lines
  up with ChatsRecall beside it.
- If the email you gave for ChatsRecall news never reached us, the app sends
  it again, at most once a day, until it does.
