## be3 document formats defined reasonably using collaborative types are safe from accidental data loss

ID: yaigle · When: 3rd party apps · Certain: yes

An app SDK provides helpers for composing complex types which are reasonably safe from accidental data loss for live and offline editing. This does not apply to an app using an that chooses to implement a custom format or bypass the SDK's collaborative type model entirely. Data loss immediately in view of a live editor is not as important as offline data loss, because it can often be noticed quickly and fixed. Data loss is also mitigated by revision history.

## Everything works offline

ID: 1udn1b · When: user release · Certain: yes

With no connection you can open, edit, create, move, rename and delete documents, as long as you had opened them on this device before, or give time for them to be synchronized in the background. Everything syncs when the connection comes back. Being offline is shown, but never blocks you or asks you to wait. This behaviour can be configured, might not necessarily default on for all documents to reduce storage usage (for example, this does not inhibit creating a photo storage system where only low quality copies are stored offline by default), non-lazy synchronization may be off by default, and company organizations may forcefully configure or disable it for their members.

## SDK collaborative type offline merges execute by 3-way diff, not by 2-way CRDT automerges

ID: 7u9vqa · When: user release · Certain: probably

CRDT automerges can easily lead to accidental data loss, SDK collaborative types therefore do not use them for offline merges.

## A real clash between edits is shown, never silently resolved

ID: x4bw31 · When: 3rd party apps · Certain: no

For SDK collaborative types, when two offline edits can't both apply, for example because one person rewrote a paragraph that the other deleted, be-host keeps both sides and shows the 3-way diff clash. It does not pick one and drop the other. When possible, the user can keep working and sort it out later. All three versions stay in revision history whatever the choice was, until they get purged.

## Files no app can edit live are locked rather than merged

ID: nedz0k · When: user release · Certain: yes

A foreign file, such as a .blend, has no editor that can merge it, so be-host locks it instead:

- "Alex is editing this file. Edit anyway?"
- "You are offline. Edit anyway?"
- "This file was edited offline. Keep your version or theirs?", with a preview of both so the choice is less blind, and a base available to view also.

Note that these strings are examples, not exact messages to copy.

All three versions stay in revision history for some time, so a wrong choice can be undone.

## Document formats may bypass SDK collaborative types, they are optional helpers. They may even store only a short link or nothing at all.

ID: xwal0l · When: backlog · Certain: yes

An app whose content is better as a game's own netcode can bypass the SDK's collaborative types and the server's ordering. It still gets identity, sharing, organization, network tunneling, and, if it stores through be3, encryption and revision history.

For example, a game could choose to use be3 only to find other players and set up a connection.

## Apps may bring their own sync and keep the rest of the platform

ID: 5uaapr · When: backlog · Certain: maybe

An app whose content is better as a CRDT, or as operational transforms may choose to represent it in that way. This only applies if it can be done in a clean way that naturally emerges as a property of the system, not if it requires three special cases for 'CRDT' / 'OT' / 'Online ordered operations + Offline 3-way merge'.

## Large documents never have to be loaded whole

ID: yyo0he · When: user release · Certain: yes

Opening a large video, PDF, long chat or huge text file streams only what is needed for what is on screen. An app built on the SDK gets this for its own large content (long lists, large blobs) without writing paging code.
