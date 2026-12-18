# Changelog

## Build 0.8.2

- New Pending Refund box on Admissions (count and total RM; tap to list only those residents).
- Box "Pending" renamed Pending Admission.
- Removed the Belanja button from Duit poket (Duit masuk and Lebihan dipulangkan remain).

## Build 0.8.1

- Fix: deposit payment now follows the database order (deposit record first, status set by the database), so Record Deposit works.
- Fix: discharge with refund paid follows the same order.

## Build 0.8.0

- Residents, next of kin, admissions, deposits, refunds and monthly fees now saved in Supabase (Owner/Admin write, Auditor read, Staff no access).
- Deposit, fee and refund entries create real Cashbook entries (Admin entries wait for Owner approval).
- New pocket money ledger per resident (Duit masuk, Belanja, Lebihan dipulangkan). Duit masuk also records Cash In in the Bank book.
- Admission documents are still stored on this device only (next update).

## Build 0.7.5

- Settings: "Clear resident test data" button (owner, test use only).

## Build 0.7.4

- Paid from option label simplified.

## Build 0.7.3

- Paid from now defaults to Own money (claim back); petty cash is the second choice.

## Build 0.7.2

- Staff and Admin with a wallet can choose Petty cash or Own money (claim back) per expense.
- Approvals and details show Paid from.

## Build 0.7.1

- Settings: Change password (asks for the current password first, no email needed).
- Wallet "Book" button renamed to History.

## Build 0.7.0

- Petty cash wallets: Top-up with slip, Paid from, wallet balance and book, Excel sheet per wallet.
- Bank balance now excludes wallet spending and subtracts top-ups.
- Admin with a wallet can submit expenses (Pending).

## Build 0.6.4

- Removed the extra Take photo button; iPhone already offers Photo Library / Take Photo / Choose Files.

## Build 0.6.3

- Settings shows the app version and the signed-in user.

## Build 0.6.2

- Transaction details: "Add receipt" sits under Receipts and "Add transfer slip" under Transfer slip.

## Build 0.6.1

- Receipt upload: choose from Photos or Files, plus a separate "Take photo" button (iPhone no longer forces the camera).

## Build 0.6.0 — Database

- Transactions, receipts, transfer slips and categories are stored in Supabase.
- Staff: Add expense + receipt, My submissions (Pending / Approved / Rejected with reason).
- Owner: Approve (with optional transfer slip) or Reject (reason required); trash and restore sync to the database.
- Opening balance is stored on the main bank account.
- Storage panel (backup/restore) is Owner-only. Excel Buku Tunai has a Slip column.
- Residents, fees and deposits are still stored on this device only.

## Build 0.5.4

- Per-account setting profiles.can_download: when false, Reports export (CSV/Excel/PDF/Print), backup button and JSON backup are hidden/blocked.

## Build 0.5.3

- Viewer role (auditor): no Residents, no add/approve/trash pages, no backup/restore or connection settings, no Edit/Trash in History. Can view Home, History, Reports, receipts and download Excel/PDF.
- Edit/Trash in History shown to Owner only.

## Build 0.5.2

- Excel export: new "Buku Tunai" sheet (Cash In, Cash Out, running balance, opening/closing, receipt Ya/Tidak) replaces the Transactions sheet. Balance columns are hidden for accounts that cannot see the balance.

## Build 0.5.1

- Per-account setting (profiles.can_see_balance): accounts set to false do not see closing/opening balance on Home or the opening balance form in Settings.

## Build 0.5.0 — Login

- Sign-in with Supabase Auth; role (Owner/Admin/Staff/Viewer) is read from the profiles table.
- Forgot password and set-new-password screens.
- Role selector is locked while signed in; Sign out in Settings.
- Records are still stored on this device (not yet in the database).

## Build 0.4.20

- Phone number is kept for next of kin only.
- Edit resident details and monthly fee (Owner and Admin).
- Clearer fee flow: fee button only for active admissions; paid months are marked.
- Fee reminder opens WhatsApp directly, without leaving a blank page.

## Build 0.4.19

- Settings button now shows a profile icon (the old gear looked like a light-mode sun).

## Build 0.4.18 — Berry design and fee reminder

- New Berry look: header, bottom bar with centre + button, welcome heading, balance card, round shortcuts.
- Spending by category is now a donut chart.
- Unpaid fees card (Owner and Admin) with a WhatsApp reminder to next of kin; the message can be edited before sending.
- Admin: + opens Add Resident; Record fee shortcut.
- Stored data is unchanged.

## Build 0.4.7 — Refund visibility and payment completion

- Admission Details displays discharge date, current-month fee-paid selection, refund amount, refund status, amount still due, and refund payment details when present.
- Added a read-only Owner diagnostic that compares in-memory refund fields with the admission record persisted under the existing `rpd_bookkeeping_v2` localStorage key.
- Added Owner workflow to record a previously pending refund as paid.
- Captures actual refund payment date, method, optional reference, and notes.
- Creates one linked, posted Cash Out transaction under `REFUND (DISCAJ)` when a pending refund is paid.
- Blocks a second linked system-generated refund transaction for the same admission.
- Adds audit event `DEPOSIT_REFUND_PAID` for a later refund payment.
- Retains existing localStorage key to preserve current browser test data.
- Bumps service-worker cache to `rpd-hub-047`.

## Build 0.4.6

- Discharge asks whether the calculated refund has actually been paid.
- Paid refunds create a linked posted Cash Out transaction.
- Pending refunds are saved on the admission and do not affect Cashbook totals.
- Adds discharge/refund audit events.

## Build 0.4.5

- Modern SaaS visual refresh.
- Admissions summary by selected month.
- Report letterhead and improved print/PDF layout.
- Existing discharge refund rules retained.

## Build 0.4.4

- Resident Profile discharge action.
- 30-day discharge refund calculation.
- Expanded CSV, Excel, PDF, and print reporting.

## Build 0.4.8 — Reports and official letterhead correction

- Separated the exact RPD Hub app icon from the official letterhead logo.
- Reports preview, PDF and Print use the user-supplied official letterhead logo and only the approved company details.
- Fixed mobile Reports overflow caused by the letterhead image rendering at its natural dimensions.
- Improved iPhone report controls, metrics and transaction layout.
- PDF now repeats the official letterhead and transaction table headings across pages.
- Preserved the existing localStorage key and bumped the service-worker cache to `rpd-hub-048`.

## Build 0.4.9
- Corrected print stylesheet specificity so mobile transaction cards cannot leak into print output.
- Restored high-contrast tabular transaction layout, repeating column headers, and page-break-safe rows.
- Repeated official RPD letterhead on printed pages; retained the supplied approved logo files unchanged.
- Added thousands separators to PDF transaction amounts.
- Updated service-worker cache and PWA version; preserved application data key and workflows.

## Build 0.4.10 — iOS print flow and date input correction

- Removed fixed-position print letterhead overlay that caused content overlap in iOS print preview.
- Added an isolated, normal-flow A4 print document with explicit page groups, repeated letterhead and table headings.
- Strengthened iOS Reports date picker and select sizing with border-box constraints.
- Preserved original app/letterhead assets and localStorage key `rpd_bookkeeping_v2`.

## Build 0.4.11
- Admission diagnosis and multiple supporting documents; backup/restore includes documents.

## Build 0.4.12
- Deposit payment now creates a Cash In (category DEPOSIT). Earlier paid deposits can be recorded once from Admission Details.
- Service worker loads the newest files when online.

## Build 0.4.13
- Monthly fee payments create a Cash In (category YURAN PELATIH), once per month per admission. Deposit form can record the first month fee at the same time.

## Build 0.4.14
- Paid deposits of current admissions are recorded as Cash In automatically when the app opens.

## Build 0.4.15
- Category filled from everyday words; refund wording and records name the next of kin; date box, History, chart legend and PDF layout fixes.

## Build 0.4.16
- Coloured Dashboard cards (Fresh theme).

## Build 0.4.17
- Home Screen icon without the inner border and shadow.
