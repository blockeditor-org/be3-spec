## be3 document formats defined reasonably using collaborative types are safe from accidental data loss

ID: yaigle · When: 3rd party apps · Certain: yes

An app SDK provides helpers for composing complex types which are reasonably safe from accidental data loss for live and offline editing. This does not apply to an app using an that chooses to implement a custom format or bypass the SDK's collaborative type model entirely. Data loss immediately in view of a live editor is not as important as offline data loss, because it can often be noticed quickly and fixed. Data loss is also mitigated by revision history.


