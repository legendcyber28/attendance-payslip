# Attendance and Payslip

Staff attendance, PF/ESI salary and a bank transfer CSV for a small shop.

**Live:** https://attendance-payslip.vercel.app/

![Attendance and Payslip](screenshot.png)

## What it does

- Employee list with designation, monthly gross, PF and ESI, bank and IFSC
- Monthly attendance in one screen, with all-present and skip-Sunday helpers
- Payslip per employee with the working shown under each deduction
- Print or PDF one payslip, or all of them at once
- Bank transfer CSV for the whole month
- PF and ESI percentages, ceilings and the 87A rebate are settings, not hard-coded

## Run

Open `index.html` in a browser. Nothing to install.

## Deploy

It is a static folder, so any static host works. On Vercel:

```
vercel --prod
```

## Data

- Data is in `localStorage` on the device. `Export JSON` is the backup.

## Keys

- No keys, no accounts.

## License

No license file is included yet. Ask the owner before you redistribute it.
