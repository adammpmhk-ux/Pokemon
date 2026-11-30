# PokéProfit — Trading desk personnel

A premium dark dashboard to track a Pokémon TCG resale side-business. Built with React, TypeScript, Vite, and Lucide icons.

## Included in this MVP
- Responsive dark fintech-inspired interface with electric violet and mint accents.
- Local autosave using browser `localStorage`.
- Purchase records create stock units and update invested capital.
- Sales decrement stock, track fees and calculate revenue/profit.
- Stock table with search, quantity status, editable estimated sell price and delete.
- Goals with progress based on realized profit or revenue.
- Transaction history and CSV export.
- JSON backup and restore, and a destructive reset confirmation.
- GitHub Actions workflow for publishing to GitHub Pages.

> This is a working starter MVP, not yet the complete feature set from the original specification. Monthly analytics, expense management UX, product images, transaction edit flows, lot-level cost basis, real date-filtered charts, and ROI/margin metrics remain to be implemented. Profit calculation currently uses purchase unit cost as a simplified basis and excludes purchase-side fees; review the model before using for accounting decisions.

## Run locally
1. Install Node.js 20+.
2. In the project folder run `npm install`.
3. Run `npm run dev`.
4. Open the Vite localhost URL.


## Build
```bash
npm run build
npm run preview
```

## Deploy to GitHub Pages
1. Create a GitHub repository and upload/push these files to the `main` branch.
2. In repository **Settings → Pages**, choose **GitHub Actions** as the source.
3. Push to `main`. The included workflow installs dependencies, builds the site, and deploys `dist/`.
4. Wait for the Actions workflow to finish, then visit the URL shown in Pages.

The Vite `base` path is automatically configured for GitHub Actions using the repository name.


## Backups
Use **Paramètres → Export JSON** to save your full data. CSV export downloads transactions. To restore, use **Import JSON**. Your records stay in the current browser profile and are not uploaded to a cloud database. Clearing browser site data may remove your records, so keep backup files safe.
