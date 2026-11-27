# Split category — round 2: keep the entry screen

Status: **decided**. Version 4, the two-pane split inside the entry screen, is the chosen direction.
It is now the baseline at `docs/mockups/screens/flow-05-split-category.html`. Round 1 chose the
inline-then-dedicated-screen direction, but the concern was valid: leaving the entry screen means
leaving the keypad, and most splits still need amounts typed immediately after a category is chosen.

All four versions below stay on the entry screen and keep the calculator available. The baseline
screen now reflects the chosen two-pane version; the other sketches remain as the decision record.

## Versions

| File | Thesis | Best for | Cost |
|---|---|---|---|
| `round2-01-inline-focused.html` | Grid becomes split mode; selected cards promoted to the top; keypad retargets to the focused allocation | Direct manipulation with no extra layer | Keyboard can cover cards; focused-card state must be unmistakable |
| `round2-02-split-tray.html` | Grid stays normal; selected categories collect in a compact tray above the keypad | Lowest disruption to the pinned entry layout | Tray needs overflow behaviour past ~3–4 categories |
| `round2-03-sheet-with-keypad.html` | Allocation sheet occupies the middle; keypad docked below it, editing the highlighted row | Room for subcategory rows while keeping keys visible | Busy vertical stack; sheet + keypad may feel cramped on short phones |
| `round2-04-two-pane.html` | Selected allocations on the left, category picker on the right, keypad below | Clear separation of "chosen" and "available" | Densest option; small tap targets in the right grid |

`round2-index.html` shows all four side by side.

## My read

Version 2 is the safest evolution of the current screen: the category grid and the four-chip metadata
column remain exactly where they are, and a slim tray makes the selected set and the focused amount
obvious. It also degrades gracefully — the tray can scroll or collapse once it has more categories
than fit.

Version 1 is the most faithful to the original pitch and probably fastest for two categories, but it
asks the grid to do two jobs at once: choose categories and show editable amounts. On a 667pt screen
the keyboard is the real constraint, not the grid.

Version 3 answers the subcategory problem best but reintroduces a sheet-like layer, which is close to
the concern that started this round. Version 4 is the most information-dense and may be overbuilt for
the typical 2–4 category split.

## Questions to settle next

1. When split mode turns on but nothing is focused, does the keypad edit the expense total or wait?
2. Does tapping a category immediately focus its amount field, or only add it to the split?
3. How does the tray/grid behave after the fourth or fifth selected category?
4. Can the user exit split mode without losing allocations, and where is that control?
5. Does the parent amount stay auto-summed from subcategories in every version?

No decision yet — review and pick one to drill into states.
