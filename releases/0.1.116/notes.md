A small release with one fix.

## Fixed

- Minimized ChatsRecall windows no longer pile up in your browser. If the app
  closed, restarted or the computer slept in the middle of a sync, the
  window that sync opened could stay behind; ChatsRecall now remembers each
  one and closes it the next time it starts. It only closes a minimized
  window with a single tab on a page a sync opens, so your own windows are
  left alone.
- Troubleshoot and the support report now count windows left behind this way.
