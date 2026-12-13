<div align="center">

# DataWallet

### One wallet experience for mobile data across network operators.

An interactive prototype exploring how people could track, manage, and share mobile data across ZedMobile, MTN, and Airtel.

[System Documentation](DOCUMENTATION.md) · [Application source](datawallet/)

</div>

> **Project status:** Prototype. Account data is stored in memory, and several screens and actions are simulated. This project is not connected to carrier systems and should not be used to manage real accounts or payments.

## Overview

DataWallet brings operator-specific data balances and bundle information into a single interface. The dashboard demonstrates operator switching, bundle expiry visibility, wallet balances, and a theme that follows the selected operator. Supporting screens explore profile, linked numbers, transaction history, settings, and help workflows.

The application is built with the Next.js App Router. Its only application API currently serves mock account data for the selected operator; there is no production database, authentication service, or carrier integration.

## Features

- **Operator dashboard:** switch between ZedMobile, MTN, and Airtel sample accounts.
- **Bundle and wallet overview:** inspect remaining data, expiry, wallet balance, and auto-renew status.
- **Operator-aware styling:** dashboard colors reflect the selected network.
- **Light and dark appearance:** dark-mode preference is stored in browser local storage.
- **Prototype flows:** payment dialogs, notifications, profile, linked numbers, settings, help, and transaction details illustrate possible product workflows.
- **Sample API:** a Next.js route returns account data from an in-memory data module.

## Technology

| Area | Technology |
| --- | --- |
| Framework | Next.js 16, App Router |
| UI | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| Analytics | Vercel Analytics |

## Run Locally

### Requirements

- Node.js 20.9 or later
- npm

### Setup

```bash
git clone git@github.com:Maliseni1/DataWallet.git
cd DataWallet/datawallet
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The Next.js app and its `package.json` are in the `datawallet/` directory.

### Production build

```bash
npm run build
npm run start
```

## Repository Layout

```text
DataWallet/
├── DOCUMENTATION.md       # System and developer reference
├── README.md              # GitHub project overview
└── datawallet/             # Next.js application
	├── public/             # Static assets
	└── src/app/
		├── api/             # App Router API endpoints
		├── components/      # Shared dialogs and UI components
		├── lib/             # Types and in-memory sample data
		└── ...              # Dashboard and product screens
```

## Documentation

See [DOCUMENTATION.md](DOCUMENTATION.md) for the architecture, routes, sample API contract, data model, development workflow, and current limitations.

## Roadmap

- Replace in-memory sample data with a persistent backend.
- Add secure sign-in and phone-number verification.
- Integrate supported carrier APIs for balances, bundles, and rollover.
- Connect payment and gifting flows to real services.
- Add automated tests and production observability.
