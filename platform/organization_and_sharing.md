## Documents created in be-host can be shared and live edited

ID: kwc45t · When: user release · Certain: yes


## Documents created in be-host can be organized with the rest of your files from other be3 apps

ID: jpd8x0 · When: user release · Certain: yes

## About the document tree

ID: lqfvyv · When: user release · Certain: yes

A document has:
- A parent
- References
- A type, which is a reference to a document that contains a be3 document format module
- Opaque, encrypted metadata, which is a mixture between metadata managed by the document format module and metadata managed by the user. For example, an intrinsic/automatic name is managed by the document format module, but a user-defined name is managed by the user. Apps may define metadata keys.
- Opaque, encrypted content, managed by the document format module

Documents are kept alive by their direct parent chain only, not by references. For example, given documents A, B, and C, where A has references `[C]`, B has references `[C]`, and C has parent A, if A is moved to the trash, C is in the trash too and B's reference to C will eventually become dead once C gets deleted from the trash.

## (Open) By-hash documents

ID: 5rz38i · When: 3rd party apps · Certain: maybe

We probably want to support by-hash documents sometimes (content-addressible storage), these would be kept alive by any reference, and multiple by-hash documents owned by separate individual users would share storage on the server and probably bill a fraction of, with care taken to make sure that is secure and doesn't leak too much information. It makes sense to use these for content which there will be many copies of within an organization, for example to store be-host-native apps, document format modules, default fonts and icon libraries, etc. They may also be useful for content which there is only one copy of. By-hash documents are a special kind of document that cannot be modified after it is created, is referenced by the hash of its content rather than an identifier. By-hash documents would otherwise be regular documents, with all the properties a regular document has. Presumably they have to be encrypted too. This is unclear, and multiple purposes are mixed up here.

## (Open) Access levels

ID: vwz7vp · When: user release · Certain: no

Each level also implies the permissions given by every level below it:

- Owner. Ownership may be transferred, the new owner must accept. Ownership of a top-level document decides who it bills to. Documents within a tree bill based on the owner of their top-level document by following their direct parent chain.
- Manage: The server allows the client to share the document with other people. A client has the encryption keys needed to modify settings associated with the document.
- Edit, or Host: A client has the encryption keys needed to modify the document's content, except a settings document associated with the document.
- View: A client has the encryption keys needed to view the document's content, but does not have the encryption keys needed to write to the document.
- Join: A client has the encryption keys needed to talk with other clients connected to this document, but does not have the encryption keys needed to modify the document.
- Knows Exists: A client has the encryption keys needed to read metadata of the document, like its name and icon.
- None: A client does not have any encryption keys related to the document. In addition, server-enforced, the client does not know the document exists. This conflicts with allowing clients to choose UUIDs with their own document, because that necessitates clients being able to figure out if a document exists, so maybe this can't be properly server-enforced.

Each permission is granted to a full direct child tree (with the settings exception), and Knows Exists access is granted to all references of all direct children.

It is unclear how to make this nicely extensible for the variety of permission needs an app may have. It is unclear how to make attached settings documents less special.

Note that a server may mangle data, or sometimes claim old data as accurate, but may not claim its own data as accurate. Offline-first clients should withstand this, but online-first clients can experience data loss.

## Removing someone stops them decrypting what is written after

ID: 3i2s2c · When: user release · Certain: yes

When a member is removed from a document or workspace, they can't read any edit made after their removal, even if they kept a copy of the keys they had. The server also documents them from accessing the encrypted document content, and 1st party UI documents this too, though it is possible to bypass by saving the document in advance or using a modified client.

## Apps get easy access to presence

ID: ttaizd · When: 3rd party apps · Certain: yes

An app can show who else has a document open and where they are in it (their cursor, selection or viewport) without its own networking. The SDK aides with supporting presence, and be-host shows the people in the document's chrome. An app only decides what "where they are" means for its content.



