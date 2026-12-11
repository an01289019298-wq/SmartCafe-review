# Member 3 — Frontend Orders, QR, Booking, Barista Dashboard, UI/UX & QA (~25%)

## Branch Name
`feature/frontend-dashboard-qa`

## Included Files (19 files)
Everything inside `smartcafe-frontend/` for order tracking, mock payment, table booking, QR codes/scanner, barista dashboard, and Vitest tests:
- Pages: `OrderPage.jsx`, `BookingPage.jsx`, `DashboardPage.jsx`, `QrCodesPage.jsx`, `NotFoundPage.jsx`
- Components: `OrderTracker`, `PaymentMock`, `BookingForm`, `BookingList`, `QrScannerModal`, `DashboardOrders`, `DashboardTables`
- Services: `orderService.js`, `bookingService.js`, `tableService.js`
- Tests & Docs: `src/test/SmartCafe.test.jsx`, `src/test/setup.js`, `FINAL-REPORT.md`, `README.md`

## Additional DEPI Tasks for You
1. Place UI/UX design files (Figma link or Wireframes/Mockups) inside `docs/design/`.
2. After Member 2's PR is merged (or based on it), run `npm install`, `npm test`, and `npm run build` inside `smartcafe-frontend/` and confirm everything passes.
3. Send the Test Cases table & Bug Reports (Section 6) to Member 4 for the final PDF report.

## How to Upload to `SmartCafe` (Your 25% Contribution)
1. Pull latest `main` from `https://github.com/mdiaad03-cloud/SmartCafe.git`
2. Create your branch: `git checkout -b feature/frontend-dashboard-qa`
3. Copy `smartcafe-frontend/` and `docs/` from here into the root of `SmartCafe`.
4. Commit & push:
   ```bash
   git add smartcafe-frontend/ docs/design/
   git commit -m "feat(frontend): add order tracking, QR scanner, booking, barista dashboard, and tests"
   git push -u origin feature/frontend-dashboard-qa
   ```
5. Open a **Pull Request** into `main` on GitHub.
