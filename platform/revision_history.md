## be3 documents get revision history for free

ID: ft1uxx · When: user release · Certain: yes

A be3 app which provides a document format gets revision history for free. Revision history is opt-out, not opt-in. Revision history adds low runtime overhead but does cost file size. Some documents with sensitive history may want to limit maximum history duration or opt out.

## Revision history is pruned exponentially

ID: ty60l5 · When: user release · Certain: yes

Revision history is not complete, it does not store every old version that exists. An entry in revision history does not last forever unless it is explicitly pinned. When pruning, we prefer to keep more recent versions and less old versions, and prefer versions that were left for a while over random intermediate versions that are made in the middle of typing. We may also choose to not keep revision history for very large in size documents, where it would be prohibitively expensive, or dynamically adjust this based on available storage.


