# Design system

A document register in the shared QuestFlows look: light ivory ground, white panels, ink words and pill buttons, one orange thread. The look is decided in the QuestFlows workspace (`questflows-ui/SKIN.md`); this app carries a synced copy of its tokens in `frontend/src/questflows`, which is never edited here. The page is a place to work, not an analytics advertisement.

## Surface contract
Operate mode. Documents and next actions occupy the first viewport. Left navigation is compact; heading, search and status tabs sit above a real document table. A detail view has the document on the left, recipients and evidence on the right. The signer sees the document and one clear completion action.

## Tokens
Everything in `frontend/src/style.css` reads the shared tokens; no literal colours, with one exception. Documents are white paper in both themes, so the page and the signing fields on it use the `--sheet-*` and `--field-*` values at the top of that file.

Orange marks what needs doing now: the current link and tab, signing progress, and the fields a signer still has to fill. A finished field turns green. Type is `var(--font)`, 14px body, 26px page title.

What is inside `.flow-page` is measured by the builder to place text and fields in the PDF. Its widths, paddings, borders and type sizes are part of the document, not of the look.

## Behavior
Keyboard-visible focus, native form controls, explicit labels, error recovery, request-in-flight disabling. On phones the register becomes a list, editor sidebars stack, and the signer's next step stays in a bar at the bottom. Signature fields are positioned as percentages against the actual rendered PDF.

## Identity and feature coverage
The QuestFlows signature icon links home in workspace and signer headers. Light and dark appearances preserve the same hierarchy; PDFs and signature canvases retain white paper. Feature coverage must be checked against docs/FEATURES.md before removing or hiding controls. Advanced settings use labelled disclosure sections or direct native Desk links.

## Document builder

Use a full-width editor, white with a stone canvas behind the page, with one icon toolbar and hover labels. Keep Pages, Variables, Recipients and Settings in the top toolbar. One card library contains blocks and fillable fields. Created content follows a stacked block layout with visible insertion positions; imported PDFs retain their original page layout. Text and table cells edit inline; properties hold spacing and appearance. Text starts with a heading and paragraph. Table actions distinguish rows from columns and addition from deletion; Enter advances down a column or creates a row, while Shift+Enter stays inside the cell. New documents start with the actual title “New Document.” Email templates hide custom subject/body controls, and selecting Custom reveals them.
