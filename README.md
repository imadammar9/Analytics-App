# Tadawa Analytics

A single-file dashboard for Tadawa clinic exports. Open `index.html` in a browser, then import a file. Everything runs in the browser and no data is uploaded anywhere.

## Supported files

| File | Dashboard |
| --- | --- |
| Billing export (CSV, optionally with Organization / Subscription / Month columns) | Visit pulse: visits, SOAPs and follow-ups, referrals, shifts, doctors, clinics, payment and insurance status, organizations |
| Clinic visit log (Tafileh sheet CSV) | Visit log: monthly visits by shift, visit type, mode, payment and insurer |
| Invoices and claims (CSV) | Revenue: net JOD by payer and month, insurance vs cash, returns, amounts under review |
| Utilization report (Excel .xlsx) | Utilization: claims by month, policy holder, insurer, diagnosis and procedure, including procedures by month |

Every dashboard has a date picker, a filter sidebar, a PDF export, and light and dark themes, and it works on phones.

## Privacy

- Files you import never leave your device.
- The built-in sample ("Open sample export") has patient names replaced with "Patient 0001" style labels.
- The utilization dashboard never shows member names or national IDs.
