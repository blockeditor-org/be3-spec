README.md            how to read it: requirement levels, IDs, what "done" means
principles.md        the bet, who it's for, stances (no strangers, can leave, formats freeze)
non-goals.md         explicit "we will not" list, needed to spot unnecessary features
glossary.md          block, workspace, app, block type, change…: defined by behaviour

platform/            what every block gets for free
  identity-and-accounts.md
  organization-and-sharing.md   workspaces, folders, members, permissions, contact links
  storage-and-privacy.md        what the server can't see, what survives
  sync-and-offline.md           live editing, offline merge, conflicts visible not lost
  history-and-version-control.md
  undo.md
  foreign-files-and-links.md    the "blocks that stop early" cases
  export-and-leaving.md
  notifications.md, search.md, settings.md

extension/           the promise to third-party developers
  app-model.md       kinds (wasm, native, web), framework independence
  trust-and-sandbox.md  safe automatic preview, install as a higher trust level
  block-types.md     apps bringing their own content and sync
  stability.md       what freezes, and when
  connected-apps.md
  entry-points.md

apps/                one file per editor, each with a first-release / later tier
  text.md, canvas.md, presentation.md, database.md, calendar.md, chat.md,
  files.md, terminal.md, ebook.md, viewers.md, …
  examples.md        demos and tests that are allowed to exist (counter, gallery, games)

platforms/           per target: what "supported" means there
  linux.md, windows.md, macos.md, web.md, android.md, ios.md,
  desktop-session.md, pinenote.md, embedded.md

quality/             things that cut across everything
  performance.md     budgets: large files, startup, frame time, download size
  accessibility.md
  native-feel.md     per-platform expectations (back navigation, selection, IME)
  input.md           keyboard, touch, pen, e-paper

beui.md              only if beui is meant to be a product of its own (VISION hints
                     at embedded Linux); otherwise its goals belong in quality/

open-questions.md