## A graphing calculator demonstrates what the be3 SDK provides

ID: mzqvha · When: be-host-native apps · Certain: yes · Applies to: be3 first party apps

Build a small collaborative graphing calculator to measure the work an app author has to do. The graph is the main view. A dockable side panel holds equations with structured fraction and exponent editing and animated drag-and-drop reordering. Start with explicit functions of x. Include a discontinuous function such as `1/x` to exercise curve sampling.

### What should be free

Free requires zero feature-specific app code. Defining and registering the document format using built-in SDK collaborative types is baseline app work. Sharing, file naming and organization, revision history, and offline merge should come from the standard host and SDK surfaces. For undo and redo, the editor may mark where a logical edit ends. The SDK should apply undo and redo and handle their interaction with concurrent edits.

### What should be easy

Pan and zoom, presence, simultaneous live edits to one field, animated reorder, docking, and responsive layout should be as easy as or easier than using common libraries for equivalent behavior. Compare the integration an app author has to write and maintain with libraries such as D3 Zoom, dnd-kit, Yjs, and a docking library. Track any framework improvements separately from the integration a second app author would write.

Run the same app code on native desktop, web, and a touch device. Use the equation panel to assess whether the dock's shared styling, resize affordances, and behavior on narrow screens work well for application side panels.

### Structured equation editing

Use MathLive as a reference for the interaction. The goal is to show that a developer can easily build a specialized math editor on be3. The math library owns expression syntax, layout rules, and editing commands. beui should provide generic support for editable subregions, caret navigation, selection, and grouped edits. A fraction is the first test. Wrap a selection in a fraction, navigate between numerator and denominator, and undo the wrap as one edit.

### Acceptance scenarios

- Share a graph, rename and move it in the file UI, then open and restore a revision using the standard host surfaces.
- Have two people type in the same equation field at the same time. Both edits survive and peer carets stay anchored. Reorder the equation while it is being edited and verify that the editor keeps its focus and caret.
- Take one device offline. Edit the same equation in different places on both devices and reorder it on the online device. Reconnect and verify that both edits and the reorder survive. Undo and redo the reorder on the device that made it and verify that the text edits survive.
- Pan and pinch-zoom the graph, use the zoom controls, and scroll the equation list independently. Show peer pointers at the correct graph coordinates when people use different zoom levels.
- Dock and resize the equation panel on desktop. On a narrow touch screen, open the panel and edit with the keyboard up. Keep the caret reachable and enough of the graph visible to see the effect of the edit. Fold the panel away and return to the graph.

### Deliverables

1. A working demo app that exercises these scenarios.
2. A guide that walks an app author through building the demo. Import domain-specific math and plotting code from an existing Rust crate or publish a crate for the demo. Show the document format and the BE3 integration code in the guide.
3. A feature-by-feature assessment that identifies which features take zero feature-specific app code, compares the remaining integrations with common libraries, and records any gaps.
