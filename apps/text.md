## (Open) Markdown or rich text by default?

ID: 5ujjcp · When: user release · Certain: yes

I don't know

## The text editor provides wysiwig markdown editing that does not shift around while you are editing it

ID: klftbf · When: user release · Certain: yes

Moving the cursor around, hovering, or clicking around in a text document does not shift the content. For example, **bold indicators** in markdown cannot be hidden in a way that changes width until your cursor is on a specific line, because moving your cursor onto that line will cause the text to shift. An exception is a click action that is obviously user intent to modify content in a way that shifts text.

## The text editor can embed document references, which are visualized, and internally in the text are stored as links

ID: 6jcps7 · When: user release · Certain: yes

This becomes visible to a user if they export a document, or if they use a link to a document inside external source control, so it matters. Links inside a document should work if they are navigated to manually in a browser. Links inside a document can't be changing if you copy/paste them, shallow duplicate the document, move the document, etc because that messes with the file's content unexpectedly. A deep duplicate would need to modify links. Adding a document to in-app source control should also not modify links, as it should be a simple move operation. While this is written just for text, it does also matter to other documents.

## Plaintext documents store binary data interpreted as UTF-8, not UTF-8 specifically, and do not mess with it implicitly.

ID: fvkjbb · When: user release · Certain: yes

If you so desire, you may store a binary file in a text document, and any edits you make using the text editor will only edit that portion, not any other parts of the file. The text app does not automatically normalize line endings, presence of an ending newline, unicode canonicalization, etc without an explicit user action that obviously intends to edit that portion of the document. (Open): Any normalization or format conversions should happen on import, typing, or pasting, if ever.

## It is difficult to make malformed UTF-8 by accident

ID: eogxmd · When: user release · Certain: yes

Despite storing the text internally as binary data, a user interacting with the text editor should not feel this under regular circumstances. Their cursor shouldn't end up halfway through a codepoint unless they explicitly use an uncommon action that you can expect would do that, like 'move cursor left one byte'.
