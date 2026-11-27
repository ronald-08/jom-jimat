# Feature Specification: Transaction Entry

**Feature Branch**: `001-transaction-entry` (proposed; no branch created by this command)

**Created**: 2026-11-26

**Status**: Draft

**Input**: User description: "Read PRODUCT.md PROJECT_SPEC.md TECH_STACK.md which should have the project overview and look at prototype that's has done in .impeccable as well"

## User Scenarios & Testing *(mandatory)*

The user description points at the project overview documents and the prototype already produced in `.impeccable`. Those sources agree on one next feature: the transaction-entry screen — the most-used surface in JomJimat, prototyped as a single full-height screen for creating and editing expense, income and transfer records. This specification describes that feature, using the prototype's confirmed structure and the product rules in the source documents.

### User Story 1 - File a routine expense in one pass (Priority: P1)

A Malaysian individual is in a queue, phone in one hand, and wants to record what they just spent. They open the entry screen, choose a category from the icon grid, tap the amount into the keypad, optionally add a remark, and save. The record must carry the right category, book, account and date, and the saved amount must be immediately legible before they leave.

**Why this priority**: Manual entry is the core habit of the product. If the hundredth entry is not faster than the first, the user stops recording and every downstream feature (balances, budgets, reports) loses its value.

**Independent Test**: With at least one active account available, open a fresh entry, choose a category, enter `32.40`, add a remark, and save. A single completed expense exists with that category, amount, remark, today's date and the expected account; the amount reads `RM32.40`; the account balance and current-month summaries reflect it. No other feature from this spec is required.

**Acceptance Scenarios**:

1. **Given** an active account and the entry screen opened in Expense mode, **When** the user selects Groceries, keys `32.40`, types "Lunch with Aisyah" and taps save-and-close, **Then** exactly one expense is saved with `RM32.40`, the chosen category, the current book, the last-used account, today's date and the remark, and the screen closes.
2. **Given** the global hide-values preference is on, **When** the user keys an amount, **Then** the amount being typed stays visible while previously saved values elsewhere remain hidden.
3. **Given** no category has been carried over from a recent transaction, **When** the screen opens, **Then** no category is selected and saving remains unavailable until the user explicitly chooses one.
4. **Given** the most recent transaction supplies a category, **When** the screen opens, **Then** that category may be shown as selected and the user can change it before saving.
5. **Given** the settings control at the top right of the screen, **When** the user taps it, **Then** category and subcategory management opens and no management controls appear inside the category grid.
6. **Given** two signed-in users, **When** the first user saves an expense, **Then** the second user cannot see or open that record.

---

### User Story 2 - Record a transfer or card repayment without inventing an expense (Priority: P2)

The user moves money between their own accounts — for example, paying a credit card from a bank account. They switch the entry screen to Transfer, choose source and destination, enter the amount and save. The move must appear once in the timeline and must never inflate income or spending.

**Why this priority**: Incorrect transfers corrupt balances, budgets and reports at the same time. Correct transfer semantics are a stated product principle and can be delivered on their own.

**Independent Test**: In Transfer mode, pick a bank account as source and a credit card as destination, enter an amount and save. Both account balances change consistently, the card debt moves toward zero, one combined transfer entry exists, and monthly income and expense totals are unchanged.

**Acceptance Scenarios**:

1. **Given** two active accounts in the current book, **When** the user selects them as source and destination and saves `RM250.00`, **Then** the source balance falls and the destination balance rises by that amount, and a single transfer entry shows both sides.
2. **Given** Transfer mode, **When** the user saves, **Then** neither monthly income nor monthly expense totals change and no category is required.
3. **Given** the same account is chosen as both source and destination, **When** the user attempts to save, **Then** saving is blocked with a clear explanation.

---

### User Story 3 - Correct a record that was entered earlier (Priority: P3)

The user notices a typo in an existing entry. They open the record from the entry flow in edit mode, change the amount or other details, and save. Details that refer to something no longer available must not be silently changed underneath them.

**Why this priority**: Editing is how the user keeps trust in their own records; it is a common, standalone slice of the screen.

**Independent Test**: Open an existing expense in edit mode, change the remark and amount, save, and confirm the original entry is updated in place with no duplicate created and summaries recalculated.

**Acceptance Scenarios**:

1. **Given** an existing expense opened for editing, **When** the screen loads, **Then** its current type, category, amount, book, account, date, remark, pending state and receipt/split state are shown ready to change.
2. **Given** the record's category or account has since been retired, **When** the user saves without touching those fields, **Then** the original associations and their historical names are preserved.
3. **Given** the user deliberately reassigns a retired account or category to an active one, **When** they save, **Then** the new association applies to that record only and past entries are untouched.
4. **Given** a transfer opened for editing, **When** the user changes either side or the amount, **Then** both account effects are updated consistently and the entry remains a single transfer.

---

### User Story 4 - Split one purchase across categories (Priority: P4)

A single supermarket payment covers groceries and household items. The user splits the amount across two or four categories, sees how much is still unallocated, and saves only when the parts add up exactly to the total.

**Why this priority**: Splits affect category budgets and report accuracy. They are a distinct flow that can be built and tested on their own after basic entry works.

**Independent Test**: Create a `RM100.00` expense split `RM70.00` Groceries and `RM30.00` Household; confirm saving is enabled, one expense is stored, and each category budget counts only its own allocation.

**Acceptance Scenarios**:

1. **Given** an amount of `RM100.00`, **When** the user allocates `RM70.00` and `RM30.00` across two categories, **Then** the remaining amount shows as zero and saving is allowed.
2. **Given** an unbalanced allocation with `RM15.00` left, **When** the user looks at the amount row, **Then** the remaining amount is visibly flagged and both save actions are unavailable.
3. **Given** a saved split expense, **When** it appears in the timeline, **Then** it appears as one entry while each category's budget receives only its allocated share.
4. **Given** an amount changed after allocations were entered, **When** the new total no longer matches the allocations, **Then** saving stays blocked until the allocations are adjusted.

---

### User Story 5 - Mark a future-dated entry as pending and attach a receipt (Priority: P5)

The user is planning a payment that will happen later, or wants to keep proof of a purchase. They use the options panel to mark the entry pending, choose a future date, and attach a receipt. The amount row shows the state at a glance so it cannot be mistaken for a completed spend.

**Why this priority**: Pending entries and receipts change what counts as finalized spending; showing their state clearly prevents the user from believing a planned amount has already been spent.

**Independent Test**: Create an entry with a future date, mark it pending and attach a receipt; confirm the status row reads `PENDING · RECEIPT`, the record is visibly pending in the timeline, and finalized balances, budgets and summaries exclude it. Completing it later applies its effect once.

**Acceptance Scenarios**:

1. **Given** a future date selected, **When** the user saves without marking the entry pending, **Then** saving is blocked and the user is told to mark it pending or choose today or an earlier date.
2. **Given** pending is set, **When** the user picks a future date and saves, **Then** the record is stored as pending and is excluded from finalized balances, budget consumption and financial summaries.
3. **Given** a receipt has been attached, **When** the entry is at rest, **Then** the amount row includes a receipt indicator and the attached image remains associated with the saved record.
4. **Given** a pending entry linked to a retired account, **When** the user tries to complete it, **Then** completion is blocked until an active account is chosen.

---

### User Story 6 - Enter several records back to back (Priority: P6)

The user has a batch of receipts to file. Instead of leaving the screen after each save, they use the second save action to keep the same entry screen open with a fresh, ready-to-use entry.

**Why this priority**: Batch entry multiplies the value of a fast keypad; it is a small, independently testable extension to the basic save flow.

**Independent Test**: Save one expense with save-and-close disabled by choosing save-and-new; confirm the first record is stored and a blank entry appears with the same defaults, ready for the next amount.

**Acceptance Scenarios**:

1. **Given** a valid expense, **When** the user taps save-and-new, **Then** the record is saved and the screen resets to a fresh entry without returning to the previous screen.
2. **Given** a fresh entry opened through save-and-new, **When** it loads, **Then** the account default and date default follow the same rules as a newly opened screen and any previous remark or amount is cleared.

---

### Edge Cases

- **No active account exists**: the user cannot save an income or expense; the screen directs them to create an account first instead of failing silently.
- **Empty, zero or malformed amount**: both save actions stay unavailable and the reason is clear; familiar decimal input such as `12.50` is accepted and shown as `RM12.50`, with a thousand separator for larger values.
- **Arithmetic in the amount**: entering a simple expression such as `10+2.50` produces `RM12.50`; an incomplete or invalid expression is not saved.
- **Split total differs by any amount**: the remaining amount is flagged and saving is blocked until the parts match the total exactly.
- **Future date without pending**: blocked for a completed record; a future date is permitted only while pending.
- **Transfer with identical source and destination**: blocked before saving.
- **Retired account or category while editing**: the historical association and its original name remain until the user explicitly changes it; a pending entry on a retired account cannot be completed without reassignment.
- **Connectivity lost during entry or save**: the user sees a clear connection message and a retry path, with no duplicate record created by retrying.
- **Repeated tap on a save action**: only one record is created.
- **Small phone screen**: the keypad occupies the lower part of the screen and at least four rows of categories remain visible; nothing in the middle of the screen competes with the amount.
- **Hidden values preference enabled**: the amount currently being typed stays visible while the preference continues to hide values elsewhere.
- **Category with subcategories**: only those categories show a disclosure indicator; a chosen subcategory is carried onto the saved record.
- **Receipt capture declined or unavailable**: the entry can still be saved without a receipt.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The entry screen MUST offer Expense, Income and Transfer as three choices in a centred control at the top, with the current choice clearly indicated.
- **FR-002**: For expense and income, the screen MUST show a scrollable grid of the user's personally ordered categories, three per row, with an icon and name on each plate and a disclosure indicator only where subcategories exist.
- **FR-003**: The user MUST be able to choose a category explicitly, and no category MUST be preselected unless one is carried over from the most recent transaction.
- **FR-004**: The area between the category grid and the amount MUST contain no interactive controls or decorative content.
- **FR-005**: The screen MUST show, in the lower portion, a status row, the amount prefixed with `RM`, a remark field, and a calculator-style keypad with numerals, a decimal point, addition, subtraction and backspace.
- **FR-006**: The amount MUST be displayed with exactly two decimal places and thousand separators, at the largest text scale on the screen, and MUST remain visible without scrolling.
- **FR-007**: The user MUST be able to enter a familiar decimal amount and a simple arithmetic expression, and the result MUST be used as the record amount.
- **FR-008**: A compact rail beside the keypad MUST give access to date, book, account and an options panel, with one chip aligned to each keypad row.
- **FR-009**: The date MUST default to today; the user MUST be able to choose an earlier date, and MUST NOT be able to save a completed record with a future date.
- **FR-010**: The book and account chips MUST show the current selections and allow the user to change them to available options; income and expense MUST default to the last-used account.
- **FR-011**: In Transfer mode, the screen MUST replace the category grid with separate source and destination account selectors and MUST NOT require a category.
- **FR-012**: A saved transfer MUST update both accounts consistently, appear as one combined timeline entry, and MUST NOT be counted as income or expense; a transfer to a credit card account MUST reduce the card debt without creating a second expense.
- **FR-013**: The options panel MUST provide pending status, split allocation and receipt attachment for the current entry; the status row above the amount MUST always reflect which of these are active.
- **FR-014**: The user MUST be able to mark an entry pending, and a pending entry MUST be excluded from finalized balances, budget consumption and summaries until completed.
- **FR-015**: The user MUST be able to split one expense across two or more categories; each allocation MUST have a category and an amount.
- **FR-016**: Saving MUST remain unavailable while split allocations do not add up exactly to the transaction total, and the remaining amount MUST be shown while it is unbalanced.
- **FR-017**: A balanced split MUST be stored as one transaction whose allocations each contribute to their category's budget.
- **FR-018**: The user MUST be able to attach a receipt image from the entry screen and MUST be able to save the record without one.
- **FR-019**: The screen MUST provide two commit actions: one that saves and closes, and one that saves and opens a fresh entry.
- **FR-020**: Saving MUST be blocked when required information is missing or invalid, with a message that identifies what must be corrected.
- **FR-021**: On save, the record MUST retain the selected type, amount, category or transfer sides, book, account, date, remark, pending state, allocations and receipt, and MUST show a confirmation before the user leaves the screen.
- **FR-022**: Editing MUST open the existing values for change, MUST update the same record rather than create a duplicate, and MUST preserve retired category or account associations unless the user explicitly reassigns them.
- **FR-023**: The screen MUST support a settings entry point to category and subcategory management; those management screens themselves are outside this feature.
- **FR-024**: The entry screen MUST apply the global hide-values preference to saved figures but MUST NOT hide the amount being typed.
- **FR-025**: The entry screen MUST keep the keypad in the lower portion of the display and show at least four category rows on a 667-point-tall screen.
- **FR-026**: A failed save due to connectivity MUST show a clear error and retry path and MUST NOT create a duplicate when retried.
- **FR-027**: Records created through this screen MUST be private to the signed-in user and MUST NOT be visible to any other user.
- **FR-028**: A transfer or an edit of a transfer MUST keep both account effects consistent and MUST NOT change income or expense totals.

### Key Entities *(include if feature involves data)*

- **Transaction**: a single user-owned record of an expense, income or transfer, with type, amount in MYR, book, account or transfer sides, category where applicable, date, optional remark, pending or completed state, and creation/update history.
- **Category / Subcategory**: a named, user-ordered classification shown in the grid; retired categories remain attached to historical records under their original name.
- **Book**: a user-named grouping (for example Personal or Business) that owns account membership; every new entry is filed against the active book.
- **Account**: a named balance the user owns (cash, bank, e-wallet, credit card or custom type), used as the source, destination or single account of an entry.
- **Split allocation**: one category-and-amount part of a split expense; the parts must total the transaction amount exactly.
- **Receipt attachment**: an image kept with the transaction as proof of spend.
- **Status indicators**: the pending, receipt and split states shown in the amount row and reflected on the saved record.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In a usability test, at least 90% of participants save a routine expense in under 10 seconds from opening the screen, without asking for help.
- **SC-002**: At least 95% of participants complete a first expense, a first transfer and a split expense correctly on their first attempt.
- **SC-003**: 100% of saved entries carry a valid amount, a date that is not in the future unless pending, an active account and a book; 100% of split entries have allocations summing exactly to the total.
- **SC-004**: In a review of 20 transfer scenarios, 100% produce one combined record with consistent account effects and zero change to income or expense totals.
- **SC-005**: 100% of unbalanced splits are blocked from both save actions, with the outstanding amount visible.
- **SC-006**: On a 667-point-tall phone, the keypad and at least four category rows are visible simultaneously for 100% of tested devices.
- **SC-007**: Participants rate the amount's readability at arm's length at least 4.5 out of 5, and at least 90% correctly identify an entry's pending or receipt state without opening any other screen.
- **SC-008**: Saving the same entry twice in quick succession, or retrying after a connection failure, produces no more than one record in 100% of trials.

## Assumptions

- The feature described by the user's instruction is the transaction-entry screen, because that is the only surface prototyped in `.impeccable` (`surfaces/src-app-transaction-new.md`, `artifact: src/app/transaction/new.tsx`) and the overview documents identify it as the most-used screen and a binding layout commitment. The overview documents are `PRODUCT.md`, `PROJECT_SPEC.md` and `TECH_STACK.md`.
- The user is already signed in; authentication screens, account creation, category management, transaction history, its record-summary panel and report screens are dependencies outside this feature.
- At least one active account exists in the chosen book for income and expense entry; the product's Home empty state handles the case where none exists.
- Categories, books and accounts already exist and are selected from available options; this feature does not create or delete them.
- The MVP is for one user, in English, with Malaysian Ringgit as the only currency.
- An active network connection is required; offline entry is not part of the MVP.
- Where the source documents differ on category preselection, the prototype's rule applies: a category may be carried over from the most recent transaction, otherwise none is preselected.
- Where the prototype leaves the options panel's extra actions open, the MVP panel contains pending, split and receipt only; duplicate and save-as-recurring actions are deferred.
- Where the prototype leaves book switching open, the account selection is kept if that account belongs to the newly chosen book; otherwise the account chip is cleared and the user must choose an active account before saving.
- Visual structure from the prototype is binding: centred type selector, full category grid, deliberately empty middle, right-aligned status/amount/remark block, flat keypad with an operator column, two commit actions, and a four-chip rail. Colour, type and spacing details belong to the prototype's design contract rather than to this specification.
- The amount range used for design and testing is `RM0.50` to `RM5,000.00`, with splits of two to four categories as the typical case.
