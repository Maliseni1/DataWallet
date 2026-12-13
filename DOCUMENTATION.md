# DataWallet System Documentation

This document describes the current prototype architecture and provides the practical details needed to run and extend it. For the project summary and quick start, see the [README](README.md).

## 1. System Summary

DataWallet is a responsive mobile-data wallet interface built to explore how balances and bundles from multiple mobile network operators could be presented in one place. The prototype includes ZedMobile, MTN, and Airtel sample accounts.

The system currently consists of a Next.js web application, one server-side API route, and in-memory sample data. It does not connect to a carrier, payment provider, or persistent database. Some screens and actions are UI demonstrations backed by local component state or fixed sample records.

## 2. Technology and Runtime

| Area | Implementation |
| --- | --- |
| Web framework | Next.js 16 App Router |
| UI | React 19 |
| Language | TypeScript |
| CSS | Tailwind CSS 4 with PostCSS |
| Analytics | `@vercel/analytics` |
| Runtime requirement | Node.js 20.9 or later |

The Next.js project root is `datawallet/`, where `package.json` is located. No environment variables are required for the current prototype.

## 3. Architecture

The application follows the Next.js App Router layout:

1. `src/app/layout.tsx` defines document metadata, global CSS, the app-wide provider, and Vercel Analytics.
2. `src/app/providers.tsx` owns the appearance context. It initializes dark mode from browser preference or `localStorage` and exposes a toggle through `useTheme()`.
3. Page components render the dashboard and supporting product screens. Most are client components because they use React state, browser storage, or event handlers.
4. The dashboard requests the selected operator account from the internal API route.
5. `src/app/lib/data.ts` supplies the route with typed, in-memory sample account records.

```text
Browser
	├── App Router pages and shared components
	├── Theme context (localStorage for appearance preference)
	└── GET /api/user/{operatorId}
				└── In-memory records in src/app/lib/data.ts
```

There is no database or external service layer in this version. API changes to the in-memory data do not persist across server restarts, and browser actions do not update a remote account.

## 4. Application Routes

| Path | Purpose | Current behavior |
| --- | --- | --- |
| `/` | Wallet dashboard | Operator selection, account summary, notifications, and prototype actions. Account summary is fetched from the sample API. |
| `/login` | Sign-in concept | Presentation-only flow; it does not authenticate a user. |
| `/profile` | Profile concept | Sample profile UI. |
| `/linked-numbers` | Linked-number concept | Sample UI; numbers are not verified or managed by a backend. |
| `/transactions` | Activity history | Fixed sample transactions with a details dialog. |
| `/settings` | Preferences | Dark-mode preference persists locally; other settings and PIN flow are simulated. |
| `/help` | Help and support | Prototype support content. |

## 5. Sample API

### `GET /api/user/{operatorId}`

Returns the sample account for a supported operator after a short simulated delay.

Supported `operatorId` values are `zedmobile`, `mtn`, and `airtel`.

Example:

```bash
curl http://localhost:3000/api/user/zedmobile
```

Successful response (`200 OK`):

```json
{
	"walletBalanceMB": 1250,
	"autoRenew": false,
	"bundle": {
		"name": "10GB Monthly (Zed)",
		"remainingMB": 6700,
		"expiryDays": 3
	},
	"theme": "zed"
}
```

For an unknown operator, the route returns `404 Not Found` with:

```json
{ "error": "Operator not found" }
```

The response is defined by the `AccountData` type in `src/app/lib/data.ts`. `bundle` may be `null` when an account has no active bundle. This is a prototype contract, not a public or authenticated API.

## 6. Data Model and Appearance

`src/app/lib/data.ts` exports the following types:

- `Bundle`: bundle name, remaining data in MB, and days until expiry.
- `AccountData`: wallet balance in MB, auto-renew state, optional active bundle, and operator theme key.
- `UserAccounts`: account records keyed by `zedmobile`, `mtn`, and `airtel`.

The same module exports `db`, the sample in-memory data source. Operator-specific dashboard classes are selected by the UI using the account's theme/operator state. The global stylesheet contains shared styles and Tailwind theme configuration.

Dark mode is independent of the selected operator. The provider reads and writes the `theme` key in browser `localStorage`; no appearance preference is sent to the server.

## 7. Repository Structure

```text
DataWallet/
├── README.md
├── DOCUMENTATION.md
└── datawallet/
		├── package.json
		├── next.config.mjs
		├── public/
		└── src/app/
				├── api/user/[operatorId]/route.ts
				├── components/
				│   ├── PaymentModal.tsx
				│   └── TransactionDetailsModal.tsx
				├── help/page.tsx
				├── lib/data.ts
				├── linked-numbers/page.tsx
				├── login/page.tsx
				├── profile/page.tsx
				├── settings/page.tsx
				├── transactions/page.tsx
				├── globals.css
				├── layout.tsx
				├── page.tsx
				└── providers.tsx
```

## 8. Local Development

From the repository root:

```bash
cd datawallet
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Available package scripts:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local Next.js development server. |
| `npm run build` | Create a production build. |
| `npm run start` | Serve a previously created production build. |
| `npm run lint` | Run the lint command configured in `package.json`. |

There is currently no test script configured in `package.json`.

## 9. Extending the Prototype

### Add or update a sample operator account

Update the account record and associated types in `src/app/lib/data.ts`. The API route explicitly checks the supported keys, so update its allow-list when introducing a new operator. Update dashboard operator selection and theme styling as well.

### Add a page

Create a route directory and `page.tsx` under `src/app/`. Use a client component only when the page needs client-side state, effects, or browser APIs. Import the theme hook from the appropriate relative path when using global appearance state.

### Change appearance styles

Update shared styles in `src/app/globals.css` and the page/component classes that apply operator colors. Keep operator identity styling separate from the user's light/dark preference.

## 10. Deployment

Deploy the Next.js application using a compatible Node.js hosting platform. Configure the deployment root as `datawallet/`, not the repository root, because that is where the application manifest lives. The current app requires no secrets or environment-specific configuration. Production use requires replacing the sample data and simulated flows with secured backend integrations first.

## 11. Limitations and Security Notes

- All account records and transaction history are sample data; no real user data is fetched or stored.
- The API route has no authentication, authorization, rate limiting, or persistent storage.
- Login, payment, gifting, rollover, and carrier operations are not connected to real services.
- Settings other than appearance are local demonstrations and are not persisted as account preferences.
- Do not put credentials, payment details, or private user information into this prototype.

## 12. Suggested Next Steps

1. Define a backend contract and persistence model for users, operators, bundles, and transactions.
2. Add authentication, phone-number verification, and authorization before exposing account data.
3. Integrate carrier APIs behind a server-side adapter and handle unavailable or stale operator data.
4. Connect payment and gifting workflows to validated services with auditable transaction states.
5. Add automated tests for API validation, account rendering, and important user flows.