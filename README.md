Incomplete/WIP. This repo is the human-validated source of truth for what be3 should contain.

## Index:

- platform: if you develop an app greenfield for be3, what do you get for free?

## Definitions:

- be3 app: any app for be3, whether be-host-native, platform-native, etc.
- be-host-native app: an app built natively for be-host
- platform-native app: an app built natively for a specific platform: macOS/Windows/Linux/iOS/Android/Web/etc
- be3 app SDK: a package for a programming language that helps you write be3 apps
- be3 document: a live collaborative document
- be3 document format module: a module which is part of a be3 app which defines how its be3 document formats behave. Typically composed of collaborative types. Ideally kept minimal, with complicated logic in the main be3 app.
- SDK collaborative type: a composable helper provided by a be3 SDK for constructing complex document formats that get undo/redo, semantically good live collaboration, offline merges, fine-grained reactivity, list reordering, etc for free without custom code. A document format composed from an SDK's built-in collaborative types provide these for free, custom collaborative types need these implemented and depend on the implementer doing a good job.
- Revision history: history of a document
- A be3 document's references: Documents have a list of references to other documents, provided by the document format based on the opaque content of the document. Any document that an editor needs should be available in the editor's document's reference chain or via a settings document.
- A be3 document's parent: Documents have a parent, which is a reference to another document or a root.
- A be3 document's direct children: A and B are be3 documents. B is a direct child of A iff A's references list contains B and B's parent is A.
- A be3 document's direct parent: A and B are be3 documents. B's direct parent is A iff A's references list contains B and B's parent is A. Note that if A's reference list does not contain B but B's parent is A, A is not B's direct parent.
- A feature the platform provides for free: This requires no specific code or thought on the part of a developer unless they want to tune the behaviour. It is not about price.

### TODO: apply these definitions and update existing ones:

- be3 shell: the main app where you can access all your files, create files, manage things, etc. a third party app that is installed separately should let you store data without having any shell app installed, and migrate your data into your workspace if you later install a shell app.
- be-host: the runtime that runs be-host-native apps, akin to an "operating system" for live collaborative apps.
- be3: the platform

## Format:

```
## Title

ID: % · When: % · Certain: % · Applies to: %
```

### ID generation:

```
-join (1..6 | ForEach-Object { Get-Random -InputObject ([char[]]'abcdefghijklmnopqrstuvwxyz0123456789') }) | Set-Clipboard
```

### Certain:

- yes
- probably
- maybe
- no

These have no formal definition.

### Rough release schedule:

(in dependency order, any order beyond that)
- important:
    - user release
    - web release, depends on user release
    - iOS release, depends on user release
    - 3rd party apps, depends on user release
    - be-host-native apps, depends on 3rd party apps
    - platform-native apps, depends on 3rd party apps
    - iOS 3rd party apps release, depends on iOS release and 3rd party apps release
- nice to have:
    - backlog
    - linux desktop
    - pinenote, depends on linux desktop
    - openxr windows
    - beui release

### Applies to / free for

- SDK collaborative types: data stored inside structures composed out of sdk-provided collaborative types
- be3 documents: data stored within be3
- be3 first party apps, and we recommend that 3rd party apps choose to adopt these but do not enforce it
- be3 shell
