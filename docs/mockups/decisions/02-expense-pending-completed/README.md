# Expense pending / completed — open exploration

Status: **open**. Four directions are sketched here. Nothing is chosen yet.

## Product rules this design must protect

- A pending expense is excluded from finalized balances, budget consumption and summaries until it is
  completed. Completing applies its effect once.
- The date defaults to today; earlier dates are allowed for completed entries. A **future date is only
  valid while pending** — a completed entry must never carry one.
- The status row above amount/remark is the at-a-glance truth; it appears when pending is set.
- Completing a pending entry linked to a retired account must be blocked until an active account is
  chosen. That edge case belongs to the chosen design's states, not to this round.

## Versions

| File | Thesis | Best for | Cost |
|---|---|---|---|
| `pending-01-options-sheet.html` | Status lives in the existing `⋯` options sheet with Completed / Pending and the date | Keeps the entry screen quiet; one place for all extra data | Status is hidden behind a tap; easy to save a future date as completed if the guard is weak |
| `pending-02-date-first.html` | Tapping the Date chip opens a picker; choosing a future date automatically switches status to Pending with an amber explanation | Prevents the invalid state structurally | Status and date are coupled, which may surprise a user who wanted a backdated completed entry |
| `pending-03-inline-status.html` | A status pill sits directly above the keypad; tapping toggles Pending / Completed and turns the date amber | Fastest, most visible control | Adds a persistent status element, which conflicts with "metadata only when set" unless the pill hides while completed |
| `pending-04-complete-from-detail.html` | Pending is set at entry; completion happens later from the transaction detail sheet with a "Mark completed" action | Clear separation of planning and finalizing | Does not by itself solve how pending is first set |

`index.html` shows all four side by side.

## My read

Version 2 is the strongest guard because it ties the invalid state to the date choice itself: choosing
a future date cannot silently produce a completed expense. It also fits the existing `⋯`/Date chip
model without adding new chrome. The cost is that status becomes a consequence of date, so the design
must still let a user explicitly mark a backdated entry pending.

Version 1 is the most conservative and matches the current options-sheet concept, but it needs a hard
validation message when a future date is paired with Completed. Version 3 is quickest but risks making
the entry screen busier than the agreed "metadata only when set" rule. Version 4 is not a competing
way to set the status — it is the necessary completion half, and will likely be combined with one of
the first three.

## Questions to settle next

1. Is status an independent choice, or is it derived from whether the date is in the future?
2. Does tapping a future date auto-switch to Pending, or ask for confirmation first?
3. Can a backdated entry still be marked Pending deliberately, and why would the user do that?
4. Where does the completed/pending state appear while editing an existing record?
5. What happens to the status row and commit keys when a future date is chosen but status stays Completed?
6. How is "Mark completed" confirmed, and what is shown if the linked account has been retired?

Pick one direction (or a combination), then mock its states: completed default, pending with today,
pending with future date, invalid future+completed, and completion from detail.
