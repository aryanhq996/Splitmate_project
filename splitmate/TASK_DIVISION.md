# SplitMate — Two-member task division

## Member 1: Frontend and user experience
**Owns:** `public/index.html`, `public/css/styles.css`, `public/js/app.js`

- Landing/auth screens, dashboard, groups, group details, profile/settings.
- Expense create/edit forms, equal/custom split controls and expense history/detail views.
- Responsive layouts, loading/empty/error states, notifications and confirmation dialogs.
- Fetch API integration, token attachment, form submission and error rendering.
- Test each UI flow on desktop and mobile widths; report API mismatches to Member 2.

## Member 2: Backend and business logic
**Owns:** `src/`, `scripts/seed.js`, backend tests

- Express server, MongoDB/Mongoose connection and environment configuration.
- User/group/expense/settlement models, authentication, JWT and bcrypt.
- REST endpoints, group authorization, validation, error middleware and status codes.
- Paise-based split calculation, balance aggregation, settlement validation and greedy transfer suggestions.
- Seed data, API verification, and test cases for invalid input and permissions.

## Shared responsibility

- Agree on request/response JSON before changing API behavior.
- Integrate through Git branches and pull requests; use small commits and review each other's changes.
- Test registration/login, group membership boundaries, expense CRUD, equal/custom splits, settlements and post-change balance recalculation.
- Both members prepare to explain the full flow in the viva; backend ownership does not mean the frontend owner can ignore APIs or security.

## API contract

- API prefix: `/api`; JSON request and response bodies.
- Success envelope: `{ "success": true, "message": "...", "data": { ... } }`.
- Error envelope: `{ "success": false, "message": "...", "errors": [...] }` (`errors` is included for validation failures).
- Protected routes require `Authorization: Bearer <JWT>`.
- Register: `POST /auth/register` with `{name,email,password}`; login: `POST /auth/login` with `{email,password}`. Both return `data.user` and `data.token`.
- Create group: `POST /groups` with `{name,type,description}`. Add member: `POST /groups/:id/members` with `{email}`.
- Create expense: `POST /groups/:id/expenses` with `{title,amount,payer,participants,category,date,note,shares?}`. `amount` is rupees in the API; backend converts to integer paise. `participants` is an array of user IDs. Optional `shares` is an array of `{user,amountPaise}`; custom shares must sum exactly to total paise.
- Edit expense: `PATCH /expenses/:id`; delete: `DELETE /expenses/:id`.
- Balances: `GET /groups/:id/balances` returns `data.members` with `netPaise` (positive means owed money, negative means owes) and `data.transfers` with `{from,to,amountPaise}`.
- Record settlement: `POST /groups/:id/settlements` with `{from,to,amount,note?}`. `amount` is rupees. It only records transfers that fit current outstanding balances.
- Monetary display uses integer paise from API (`amountPaise`) divided by 100 only for presentation.

## Git workflow

1. Member 2 creates API/models and shares the contract early.
2. Member 1 builds screens against that contract; use a local MongoDB instance and seed data for end-to-end work.
3. Integrate on a shared branch after review; run `npm test`, manually exercise the flows, and inspect browser/server logs.
4. Keep `.env` out of Git. Commit `.env.example`, never tokens, passwords, or real personal data.
