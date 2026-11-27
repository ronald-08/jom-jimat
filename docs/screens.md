# JomJimat screen map

Source of truth: `PRODUCT.md`, `PROJECT_SPEC.md` (especially §5 navigation), `TECH_STACK.md`, and
`.impeccable/surfaces/src-app-transaction-new.md`. This file only decides **which surfaces exist,
how they connect, and what each one is for**. It does not restate financial rules.

Wireframes: `docs/mockups/all-screens.html` is the contact sheet; each surface also has its own
self-contained file in `docs/mockups/screens/`, named `<module>-<number>-<screen-name>.html`
(for example `auth-01-sign-in.html`). Values are illustrative only — the app ships with no demo data.
The retired quick-add sheet is not included; the floating + now opens entry directly.
Split-category baseline is `flow-05-split-category.html`. The exploration under
`docs/mockups/decisions/01-expense-split-category/` records both rounds; round 2 chose the two-pane
layout that keeps the entry screen and its keypad.

## Navigation decisions

- Five bottom tabs, in the order fixed by the spec: **Home, Transactions, Budgets, Accounts, More**.
- One global **+** action on the four working tabs; it opens the **transaction entry screen in
  Expense mode directly**. No chooser sheet: switching type happens in the entry screen's segmented
  control.
- Top-level screens use native-style stack pushes and sheets. Transaction **detail is a bottom sheet**,
  not a separate tab; edit opens the shared entry screen.
- Auth is a route group outside the tabs; the user lands on Home after sign-in. No onboarding
  carousel: the Home empty state teaches the first account setup.
- Books are a first-class grouping. A **Books** surface is reachable from Accounts and the entry
  book chip. `PRODUCT.md` requires books; `PROJECT_SPEC.md` does not name a screen for them, so the
  Books surface is the smallest place that can create and switch them.
- **Profile & Settings is one screen** (the spec lists it as one More destination) with profile,
  appearance, privacy, sign out and deletion sections. Delete confirmation is a pushed danger screen.

## Screen inventory

| # | Surface | Route / file | Entry point | Job |
|---|---|---|---|---|
| A1 | Sign in | `src/app/(auth)/sign-in.tsx` | cold start, sign out | Email/password, Google, links to A2/A3 |
| A2 | Create account | `src/app/(auth)/register.tsx` | A1 | Name, email, password; enter Home on success |
| A3 | Reset password | `src/app/(auth)/forgot-password.tsx` | A1 | Request reset email |
| T1 | Home | `src/app/(tabs)/index.tsx` | tab | Six fixed sections in spec order; empty state with first-account action |
| T2 | Transactions | `src/app/(tabs)/transactions.tsx` | tab | Paginated timeline, search, filters; tap opens F5 |
| T3 | Budgets | `src/app/(tabs)/budgets.tsx` | tab | Month switcher, overall cap, category limits, alerts |
| T4 | Accounts | `src/app/(tabs)/accounts.tsx` | tab | Unified ordered account list, balances, books, adjustments |
| T5 | More | `src/app/(tabs)/more.tsx` | tab | Directory for M1–M5 and M6-books |
| F2 | Transaction entry | `src/app/transaction/new.tsx` | global +, edit, transfer | Shared create/edit/transfer; binding layout from the surface brief |
| F3 | Entry options | in-screen sheet in F2 | F2 `⋯` metadata chip | Pending, split, receipt only in MVP |
| F4 | Split category | `src/app/transaction/new.tsx` (split mode, two-pane) | F3 | Selected allocations in the left pane, category picker right, keypad below; commit blocked until balanced |
| F5 | Transaction detail | `src/app/transaction/[id].tsx` (sheet) | T2 row | Summary with Edit, Add refund, Delete; pending completion |
| F6 | Refund editor | `src/app/transaction/[id]/refund.tsx` | F5 | Partial refund linked to original expense; optional receipt |

F1 is retired: the global + goes straight to F2 in Expense mode.
| M1 | Categories | `src/app/categories/index.tsx` | T5, F2 gear | Reorder, subcategories, add; retired labels stay in history |
| M2 | Category editor | `src/app/categories/[id].tsx` | M1 | Name, icon, colour, subcategories |
| M3 | Books | `src/app/books.tsx` | T4, F2 book chip | List, switch, add books; accounts belong to a book |
| M4 | Account editor | `src/app/accounts/form.tsx` | T4 | Create/edit account; type, opening balance, icon, colour |
| M5 | Balance adjustment | `src/app/accounts/adjust.tsx` | T4 | Actual balance → distinct adjustment record |
| N1 | Reports | `src/app/more/reports.tsx` | T5 | Date ranges, income/expense, by-category, budgets, balances, CSV |
| N2 | Recurring | `src/app/more/recurring.tsx` | T5 | Active/paused templates and non-posting upcoming preview |
| N3 | Recurring editor | `src/app/more/recurring/[id].tsx` | N2 | Type, amount, category, account, interval, notes |
| N4 | Notifications | `src/app/more/notifications.tsx` | T5 | Chronological in-app list; no read state or filters |
| N5 | Profile & Settings | `src/app/more/profile.tsx` | T5 | Profile, theme, accent, hide values, sign out |
| N6 | Delete account | `src/app/more/delete-account.tsx` | N5 | Recent-auth confirmation and destructive warning |

Shared pickers/sheets (not standalone screens): date picker, book picker, account picker,
subcategory picker, category-management entry from F2 gear, filter sheet on T2, range picker on N1.
The entry metadata column calls the book a **Ledger**; the Books surface is where ledgers are managed.

## Explicit decisions

- No separate "Statistics" tab: reports live under More because the spec fixes five tabs.
- No savings goals, insights, streaks, mascot, web app or offline mode — all deferred by the product.
- No book/tab customisation: Home's six sections are fixed.
- Money formatting and hide-values are global behaviours, not per-screen settings.
- Entry screen: centred type control, category grid, empty middle. Every category carries a caret
  for selecting or managing subcategories; icon and name sit on the same line.
- Entry bottom: amount sits with the calculator on the left, remark sits with the date / Ledger /
  account / options column on the right. Status chips (pending, receipt, split, reimbursement if
  ever added) appear only when set, in a row above amount and remark.
- Keypad commit keys live in the bottom row: single ✓ saves and closes; double ✓✓ saves and starts a
  fresh entry. There is no separate action row below the keypad and no `00` key.
- Top-right gear opens category management; the `⋯` metadata chip opens options. The pinned expense
  data in focus is split allocation, pending/completed with date, receipt, and linked refund.
- Pending/completed UX is open for exploration in `docs/mockups/decisions/02-expense-pending-completed/`.
- Expense is the first surface to drill into. The same extra data for income and transfer is deferred.
- Split category stays inside the entry screen: the left pane holds selected allocations (with
  subcategories indented under their parent), the right pane holds the remaining categories, and the
  keypad remains at the bottom editing the highlighted allocation. The focused amount is mirrored in
  the amount/remark row; Apply stays disabled until allocations equal the expense total.
- The mockup shows realistic sample figures for legibility only; the bootstrap ships empty states.

## Open decisions (do not invent answers in code)

1. Which two or three products are the transaction-entry craft bar (surface brief's reference set).
2. Whether switching ledger mid-entry keeps an account that belongs to the new ledger or clears the chip.
3. Whether duplicate / save-as-recurring appear in the `⋯` sheet on create, edit, or neither.
4. Whether delete-account reconfirm uses password or a provider-specific re-auth prompt.
5. Whether **reimbursement** is a status flag or a separate record. It is not in the current product:
   refunds are linked records against an original expense and restore category budget capacity.

These are safe to leave unresolved in the foundation: no route or component commits to an answer.
