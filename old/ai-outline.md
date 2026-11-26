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

---

Revision history versus version control

I don't think you need to settle where they overlap before writing anything. There are three groups of entries.

Ones that seem certain now:

Revision history is automatic and covers every document. This is the one you already have.
Version control is explicit and opt-in for a tree of documents. You make a repository on purpose. Nothing is versioned that way by accident.
A worktree is an ordinary folder. It can be opened, shared and organized like any other, and apps don't know they're inside one.
Merging is free with SDK types. Merging between branches or worktrees uses the same three-way merge as offline edits, so an app gets it with no version-control code. This would be "free with SDK types".
Committing pins. The revisions a commit points at are never pruned. This ties in with ty60l5.
Low learning cost. Someone who understands "save a copy" and "track changes" can use branches and worktrees without learning git's model. Be careful with this one, because it's the hardest to check.

Open entries for the overlap you're unsure about:

Inside a repository, is a document's history its own line of revisions, the commits it was part of, or both grouped together?
In a worktree, does a document have its own history, or share history with the same document in other worktrees?
Is there one diff and restore view for both, or two?
Does committing replace pinning, or are they separate?

A starting point for the overlap: revision history protects you without any action, and version control is for coordinating and naming states. If you write each feature's purpose that way, an overlap that does neither job is a candidate to drop. For example, a restore that ignores commits, or commits that duplicate pins.