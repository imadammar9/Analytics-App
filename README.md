# Tadawa Analytics

A single-file dashboard for Tadawa clinic exports. Open `index.html` in a browser, then import a file. Everything runs in the browser and no data is uploaded anywhere.

## Supported files

| File | Dashboard |
| --- | --- |
| Billing export (CSV, optionally with Organization / Subscription / Month columns) | Visit pulse: visits, SOAPs and follow-ups, referrals, shifts, doctors, clinics, payment and insurance status, organizations |
| Clinic visit log (Tafileh sheet CSV) | Visit log: monthly visits by shift, visit type, mode, payment and insurer |
| Invoices and claims (CSV) | Revenue: net JOD by payer and month, insurance vs cash, returns, amounts under review |
| Taxpayer invoices report, تقرير فواتير المكلف (Excel .xlsx from the tax e-invoicing portal) | Revenue: the same dashboard, with net JOD by buyer and month, on-account (ذمم) vs cash, return invoices as credit notes, common invoice amounts, weekdays and days |
| Utilization report (Excel .xlsx) | Utilization: claims by month, policy holder, insurer, diagnosis and procedure, including procedures by month |

Every dashboard has a date picker, a filter sidebar, a PDF export, and light and dark themes, and it works on phones.

## Privacy

- The page opens behind a password screen. Only a SHA-256 hash of the password is in the code. This keeps casual visitors out; it is not server-side security, which is fine because no data is stored on the site.

- Files you import never leave your device.
- The built-in sample ("Open sample export") has patient names replaced with "Patient 0001" style labels.
- The utilization dashboard never shows member names or national IDs.
- The taxpayer invoices import never reads national IDs, shows cash buyers only as "Cash patients", and groups private people billed on account as "Individuals on account".
