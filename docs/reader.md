# Reader internals

Design decisions that the code does not make obvious. Code: [`src/lib/`](../src/lib/), [`src/components/`](../src/components/), [`modules/pdf-viewer/`](../modules/pdf-viewer/).

## Loading

The graph and the PDF load independently. The graph is usable while the PDF downloads; passage navigation starts once the PDF is indexed. PDF failures stay in the PDF pane.

All pdf.js use (imports, worker, document lifetime, rendering, text extraction) goes through `modules/pdf-viewer`. The browser uses the legacy pdf.js build; so do Node fixture tools and tests.

## Graph

- Saved maps are read-only. Display keys are derived in stored node order, counted per type; matching type prefixes are stripped from titles. Links, anchors, and selection use original IDs.
- Dangling links are dropped; unquoted relations are marked inferred.
- Each paper opens in Full Graph, laid out with dagre. View and scope choices apply to the open reader only. Node opacity is reduced only in On screen scope; Sequence always uses full opacity.
- A margin-mark click centers its node at the current zoom until the visible node set changes.
- Sequence places records in passage order and interpolates scroll between panes. Only user-initiated scrolls synchronize.

## PDF anchoring

Quotes are matched against normalized PDF text that maps each character back to page, item, and offset. Normalization handles ligatures, hyphenation, and repeated page furniture; repeated exact matches are preserved; token overlap is the fallback. Records without a usable quote can get a visibly estimated location.

Highlights are measured against the rendered text layer. They persist regardless of margin-mark visibility; hover and selection only change opacity. Approximate and estimated matches keep dashed and dotted underlines.

## Browser compatibility

Verified on Chromium 131. The legacy pdf.js library and worker polyfill newer APIs (such as `Uint8Array.prototype.toHex`). Before importing the reader, the app checks for Web Workers, `DOMMatrix`, and `Path2D`.

Run `pnpm verify:pdf-viewer` when upgrading pdf.js or changing its integration. It checks URL and byte loading, the worker, canvas output, selectable text, and the no-worker message.
