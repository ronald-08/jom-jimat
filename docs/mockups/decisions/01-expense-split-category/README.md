# Split-category UX — decision closed

Status: **both rounds decided**. Round 1 chose the inline idea upgraded into a dedicated screen;
round 2 replaced it with the two-pane split inside the entry screen, which is now the baseline at
`docs/mockups/screens/flow-05-split-category.html`. Both sets of sketches are kept as the decision
record. Round 2's framing and comparison live in `round2-README.md` and `round2-index.html`.

## Decision

Enable split mode from the entry screen's `⋯` options, then move to a dedicated split screen. Each
time a category is selected it is promoted into a selected group at the top; subcategories expand as
indented rows under their parent, so the unselected category grid stays stable. The parent amount is
the sum of its expanded children. Apply is blocked until allocations equal the expense total.

## Scope for this round

- **Expense first.** Income and transfer keep the deferred treatment for all the extra transaction data.
- The extra expense data in scope is: **category split allocation**, **pending/completed state with date**,
  **receipt attachment**, and **refund linked to the original expense**. Only split allocation is being
  designed now; the other three are parked.
- First pitch: open a **bottom popup modal** from the `⋯` options chip so the user stays on the entry
  screen. The ideas below test that pitch rather than assume it.
- Total amount is already keyed on the entry screen; allocations must add up exactly to it.

## The ideas

| File | Thesis | Strongest point | Main risk |
|---|---|---|---|
| `split-01-inline-cards.html` | Turn the category grid into split mode; each card holds its own amount field, subcategories expand below the parent | Keeps category context and direct manipulation; closest to the original pitch | Grid reflow, keyboard covering cards, ragged cards when one parent expands |
| `split-02-bottom-sheet.html` | Tall bottom sheet with one allocation per row; subcategories are indented rows | Preserves the pinned entry screen; full-width rows make amounts and subcategories easy to scan | Category context is hidden behind the sheet; one more layer |
| `split-03-two-step.html` | Step 1 multi-select categories, step 2 enter amounts | Removes the "choose and type at once" burden; familiar progressive flow | Two steps for a small 2–4 category split |
| `split-04-equal-split.html` | Pick a category count, split equally, then nudge amounts | Fastest path for the common case; keeps the keypad out of the flow | Weak when allocations are deliberately uneven |

`index.html` shows all four side by side.

## Argument against committing to the inline idea yet

The inline grid is the most context-preserving option and worth taking seriously: the user sees the
categories they already know and types into the card itself. For a two-category split it is probably
the fastest.

The part I would push on is **subcategories and the keyboard**. Expanding a child row changes the
height of one card in a three-column grid, which makes the remaining cards ragged; and as soon as the
amount field takes focus, the on-screen keyboard can cover the very cards being edited. A bottom
sheet with full-width allocation rows avoids both problems because subcategories become indented rows
and the keyboard only competes with the sheet, not the category grid.

If we choose the inline direction, I would keep three guards: a sticky "RM x left" banner, amount
fields only on selected cards, and parent amounts shown as the sum of their expanded children rather
than a separate editable number.

The two-step and equal-split ideas are included because the typical case is 2–4 categories. They may
beat both of the above on speed even though they add a step or constrain the allocation.

## Open questions to resolve before choosing

1. Is a parent category an independent allocation, or only the sum of its selected subcategories?
2. How are categories added/removed inside split mode — tap to toggle, or an explicit add row?
3. What happens to existing allocations when the main amount is edited after the split?
4. Where does the numeric keypad live while editing an allocation, especially on a 667pt screen?
5. Does an unbalanced split keep both commit keys disabled, and is the remaining amount always visible?
6. How does editing a saved split differ from creating one?

## Next drill-down

Pick one idea, then mock its states: empty split, one category chosen, subcategory expanded,
unbalanced, balanced, keyboard open, and edit-existing.
