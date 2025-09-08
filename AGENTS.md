# 📚 Frontend Site Map (HTML + Bootstrap 5)

**Total pages: 23**

**Auth**

1. `auth-login.html`
2. `auth-register.html`
3. `auth-forgot.html`

**Core**
4\) `dashboard.html`
5\) `properties.html` (grid + map split view)
6\) `property-detail.html` (tabs: Units, Leases, Documents, Expenses)
7\) `units.html` (global units list)
8\) `tenants.html`
9\) `tenant-detail.html` (profile + onboarding wizard)

**Leasing & Billing**
10\) `leases.html`
11\) `lease-detail.html`
12\) `invoices.html`
13\) `invoice-detail.html` (includes “Pay” UI, receipt preview)

**Operations**
14\) `expenses.html`
15\) `maintenance.html` (kanban + calendar)
16\) `documents.html` (library)
17\) `messages.html` (inbox/threads)

**Reports**
18\) `reports.html` (tabs: P\&L, Cash Flow, AR Aging, Tax, Budget vs Actual)

**Admin & User**
19\) `admin-users.html`
20\) `settings.html` (payments, email/SMS, taxes, locales)
21\) `profile.html` (user preferences, notifications, API keys placeholder)

**Utility**
22\) `help.html`
23\) `404.html`

---

# 🧠 Main FrontEnd  Context

**Context**
Create a **responsive, accessible web UI** for a Property Management System using **pure HTML + Bootstrap 5** (no frameworks, no jQuery). Use Bootstrap 5 CDN, Bootstrap Icons CDN, Chart.js CDN. Keep JS vanilla and minimal (only for toggles, tabs, offcanvas, validation, toasts). All pages share a consistent layout and components.

**Global Requirements**

* Layout: sticky **top navbar**, left **sidebar** (collapsible to offcanvas on `< lg`), main content, footer.
* Theme: light/dark toggle using `data-bs-theme`.
* Accessibility: proper landmarks (`header`, `nav`, `main`, `footer`), form labels, `aria-*`, focus states.
* Responsiveness: tables stack into cards on `< md`, sidebar becomes offcanvas, filters collapse.
* Components (reusable partials copied into each page):

  * Topbar with brand, global search, notifications dropdown, user menu.
  * Sidebar with sections & active state; collapse/expand groups.
  * Breadcrumbs, page title bar (title, actions, filters).
  * DataTable pattern (toolbar: search, filters, bulk actions; table; pagination).
  * Modals: confirm, form, file upload, share.
  * Offcanvas: quick filters, record detail preview.
  * Toasts: success/error/info.
  * Empty state blocks with CTA.
* Utilities:

  * `app.css` (few custom utilities), `app.js` (navbar/aside toggles, toasts, form validation, table responsive cards).
  * Use **Bootstrap grid**, **cards**, **forms**, **navs/tabs**, **offcanvas**, **modal**, **toast**, **progress**, **spinners**, **badges**, **placeholders**.

**Header / Sidebar Navigation**

* Sections & links (match pages below):

  * Dashboard
  * Properties, Units
  * Tenants, Leases
  * Billing (Invoices)
  * Expenses
  * Maintenance
  * Documents
  * Messages
  * Reports
  * Admin (Users), Settings
  * Help
* Show a **role badge** (Admin/Property Manager/Tenant/Accountant) in user menu.

**Footer**

* Links: Help, Privacy, Terms, Version text, © year.

**Charts**

* Use **Chart.js** (line, bar, doughnut). Do not hardcode colors; let defaults apply.

**Forms**

* Bootstrap validation states, help text, input groups, floating labels where sensible.
* File input with preview (image/PDF icon), size note, and progress bar mock.

---

## Page-by-Page Specs

### 1) `auth-login.html`

* Centered card: email, password, remember me, “Forgot Password?”, submit.
* Social placeholders (optional), link to register.
* Footer links to Privacy/Terms.

### 2) `auth-register.html`

* Card with: name, email, phone, password, confirm, role (Tenant default).
* Checkbox T\&C; submit; link to login.

### 3) `auth-forgot.html`

* Email input, submit; success alert placeholder.

---

### 4) `dashboard.html`

* KPIs (cards): Occupancy %, Monthly Recurring Revenue, AR Aging total, Open Maintenance.
* Charts:

  * Line: Rent collected by month (12m)
  * Bar: Expenses by category (YTD)
  * Doughnut: Units status (Occupied/Vacant/Notice)
* Panels: Recent invoices, Latest maintenance, Activity feed.
* Quick actions: Add Property, Create Lease, New Invoice, Log Expense.

### 5) `properties.html`

* Toolbar: search, type filter, city filter, add property.
* **Split view**: left grid (cards with photo, name, units, occupancy), right map placeholder (Google Maps container).
* Offcanvas “Filters” for mobile.
* Each card: Actions (View, Edit, Documents).

### 6) `property-detail.html`

* Header: name, address, tags, occupancy pill; actions: Edit, Add Unit, Upload Doc.
* **Tabs**:

  * Units: DataTable (Unit, Beds, Baths, sqft, Rent, Status), Add Unit modal.
  * Leases: DataTable (Tenant, Term, Rent, Status, End Date), actions: Renew/Terminate.
  * Documents: file grid/list, upload modal.
  * Expenses: DataTable (Vendor, Category, Amount, Date), add expense modal.
* Side panel: property summary, contact, notes.

### 7) `units.html`

* DataTable (Property, Unit, Beds, Baths, Rent, Status).
* Filters: status, beds, price range; bulk update status.

### 8) `tenants.html`

* DataTable (Name, Email/Phone, Properties, Leases, Balance, Status).
* Filters: balance status, active/inactive.
* Action: “Onboard Tenant” (opens wizard page).

### 9) `tenant-detail.html`

* Header: avatar, contact, payment methods (icons), balance pill.
* **Tabs**:

  * Profile (KYC fields, co-tenants, emergency contact).
  * Leases (list with status, actions).
  * Payments (history table).
  * Documents (ID proof, lease scans).
* **Onboarding wizard** section (multi-step on same page): Profile → KYC → Payment Method placeholder → Review.

### 10) `leases.html`

* DataTable (Property/Unit, Tenant, Start, End, Rent, Status).
* Filters: expiring in X days, active, terminated.
* Actions: Create Lease (modal or link to editor).

### 11) `lease-detail.html`

* Timeline (sign → start → renewals → termination).
* Cards: Lease Summary, Rent & Deposit, Terms.
* Actions: Renew (modal), Terminate (modal), Generate PDF (placeholder).
* Attachments list.

### 12) `invoices.html`

* DataTable (Invoice #, Tenant/Lease, Due, Amount, Status).
* Filters: due this week, unpaid, partially paid.
* Bulk: send reminders (toast mock).
* Create Invoice modal (line items, tax %, notes).

### 13) `invoice-detail.html`

* Header: invoice meta, status badge.
* Sections: Bill To, Line Items, Tax, Total, Notes.
* Buttons: **Pay** (opens payment modal placeholder for Stripe Elements), Download PDF.
* Right column: Payment History (receipts list), Activity log.

### 14) `expenses.html`

* DataTable (Property, Vendor, Category, Amount, Date, Attachment).
* Filters: category, date range, property.
* Add Expense modal (with file upload + preview).

### 15) `maintenance.html`

* **Kanban** columns: Open, In Progress, Closed (cards with priority badges).
* Toolbar: New Request (modal), Priority filter.
* **Calendar** tab (maintenance schedule) using simple table/calendar markup.
* Offcanvas: assign technician, due date.

### 16) `documents.html`

* Library: grid/list toggle, file type filters, search.
* Upload modal; tags chips; preview offcanvas.

### 17) `messages.html`

* Two-pane: threads list (with unread badges) + message area.
* Composer: textarea + attachments, send.
* Thread actions: mark read, archive.

### 18) `reports.html`

* Nav pills/tabs: **P\&L**, **Cash Flow**, **AR Aging**, **Tax**, **Budget vs Actual**.
* Each tab: top filters (date range, properties), KPIs row, **Chart.js** chart, data table, export buttons (CSV/PDF placeholders).

  * P\&L: income vs expenses table summary.
  * Cash Flow: monthly inflow/outflow bar chart.
  * AR Aging: 0–30 / 31–60 / 61–90 / 90+ buckets.
  * Tax: taxable revenues, tax amounts, report notes.
  * Budget vs Actual: per-month table with variance %.

### 19) `admin-users.html`

* DataTable (Name, Email, Role, Status, Last Login).
* Filters: role, status.
* Create User modal, Edit modal (role dropdown), Reset password action.

### 20) `settings.html`

* Sections (accordion or tabs):

  * **Payments** (Stripe keys placeholders).
  * **Email/SMS** (SendGrid/Twilio placeholders).
  * **Taxes** (default rate, per-property override).
  * **Localization** (timezone `Asia/Kolkata`, language dropdown).
  * **Document Storage** (S3/local placeholder).
* Save buttons, validation, help texts.

### 21) `profile.html`

* User info form, avatar upload.
* Preferences: theme (light/dark), notifications (email/SMS/in-app).
* API tokens placeholder (view/revoke buttons).

### 22) `help.html`

* FAQ accordion, contact form, links to docs.

### 23) `404.html`

* Friendly message, search bar, Back to Dashboard button.

---

## Common UI Elements (include on all applicable pages)

* **Breadcrumbs**: Home / Section / Page.
* **Search + Filters**: inline on lg+, Offcanvas on sm/md.
* **Table to Card** responsive: on `< md`, each row renders as card with key fields.
* **Modals**: standardized header/body/footer, primary/secondary buttons.
* **Toasts**: bottom-right stack for actions (saved/sent/failed).
* **Empty States**: icon, short text, primary CTA.

---

## File & Asset Structure

```
/assets/css/app.css
/assets/js/app.js
/assets/img/ (logos, placeholders, icons)
/auth-login.html
/auth-register.html
/auth-forgot.html
/dashboard.html
/properties.html
/property-detail.html
/units.html
/tenants.html
/tenant-detail.html
/leases.html
/lease-detail.html
/invoices.html
/invoice-detail.html
/expenses.html
/maintenance.html
/documents.html
/messages.html
/reports.html
/admin-users.html
/settings.html
/profile.html
/help.html
/404.html
```

---

## Technical Notes for the Generator

* **Include CDNs**: Bootstrap 5 CSS/JS, Bootstrap Icons, Chart.js.
* **No jQuery.** Vanilla JS only for toggles, validation, toasts, offcanvas.
* **Dark mode**: toggle sets `document.documentElement.dataset.bsTheme = 'dark' | 'light'`.
* **Form validation**: Bootstrap validation classes on submit.
* **Charts**: create placeholder datasets; one chart per card.
* **Maps**: in `properties.html`, add a right-column `<div id="map" class="h-100">` (no API key needed; just placeholder container).
* **Print styles**: add print-friendly CSS for `invoice-detail.html`.

---

## Deliverables

* Fully responsive HTML files listed above.
* Shared header/sidebar/footer duplicated per page (no includes).
* `app.css` with light styling for tables-as-cards, sticky header, utility spacing.
* `app.js` with:

  * sidebar/offcanvas toggle
  * dark mode toggle
  * form validation helper
  * toast helper
  * simple “table → cards” transformation for `< md`
* Sample placeholder data in tables (5–10 rows each).
* Comments in HTML explaining section purposes.


