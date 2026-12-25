# vCard (`.vcf`) to Excel Phone & Encoding Fix Reference

A concise, open reference for fixing the three most common issues when converting iPhone iCloud, Android, Gmail, or Microsoft Outlook `.vcf` contact files into Microsoft Excel (`.xlsx`) or CRM CSV spreadsheets.

> Looking for a **100% browser-local** converter that runs offline in Airplane Mode (0 bytes uploaded, native `.xlsx` text cells, free 25-row verification, one-time passes with no subscriptions)? Try **[LocalVCF](https://localvcf.com/convert/vcf-to-excel)**.

---

## 1. Why Excel Corrupts Phone Numbers in Raw `.csv` Files

Double-clicking a `.csv` file in Microsoft Excel forces numeric auto-detection before you can change column types:

| Original contact value | Result after opening CSV in Excel | Cause |
|---|---|---|
| `+14155550199` (US / Intl) | `1.41555E+10` | Converted to IEEE 754 floating-point; trailing digits rounded permanently on save |
| `07700 900123` (UK mobile) | `7700900123` | Leading `0` stripped |
| `0151 23456789` (Germany) | `15123456789` | Leading `0` stripped |
| `02115` (US ZIP code) | `2115` | Leading `0` stripped |

### How to prevent it
- **Option A (Native `.xlsx` text cells)**: Write phone columns as explicit string cells inside `.xlsx` XML (`t="inlineStr"` / `t="s"`), as done locally in [LocalVCF VCF to Excel](https://localvcf.com/convert/vcf-to-excel).
- **Option B (Manual Excel Power Query)**: Open a blank workbook → **Data → From Text/CSV** → set File Origin to `65001: Unicode (UTF-8)` → **Transform Data** → remove the automatic **Changed Type** step → set phone & ZIP columns to **Text** → **Close & Load**.

Full troubleshooting guide: [Fix Excel E+10 Phone Numbers & Missing UK Leading Zeros](https://localvcf.com/blog/fix-excel-scientific-notation-e10-and-uk-leading-zeros)

---

## 2. Outlook vCard 2.1 Quoted-Printable UTF-8 Lookup Table

Older Microsoft Outlook and Exchange exports encode non-ASCII characters in vCard 2.1 using `ENCODING=QUOTED-PRINTABLE;CHARSET=UTF-8` with 76-character soft line wraps (`=` + CRLF):

| Raw Outlook `.vcf` sequence | Decoded UTF-8 character | Example |
|---|---|---|
| `=C3=A9` | `é` | `Jos=C3=A9` → `José` |
| `=C3=BC` | `ü` | `M=C3=BCller` → `Müller` |
| `=C3=B1` | `ñ` | `Pe=C3=B1a` → `Peña` |
| `=C3=A4` / `=C3=B6` | `ä` / `ö` | `Sch=C3=A4fer` → `Schäfer` |
| `=E2=80=99` | `’` | `O=E2=80=99Connor` → `O’Connor` |
| `=0D=0A` | Line break | Multi-line addresses and notes |

Full guide & batch merge notes: [Fix Outlook VCF Quoted-Printable Garbled Names (=C3=A9)](https://localvcf.com/blog/fix-outlook-vcf-quoted-printable-garbled-names)

---

## 3. Standard CRM Column Header Reference

| CRM / Platform | Expected Core Headers |
|---|---|
| **HubSpot** | `First Name`, `Last Name`, `Email`, `Phone Number`, `Company Name`, `Job Title`, `City` |
| **Salesforce** | `FirstName`, `LastName`, `Email`, `Phone`, `Account Name`, `Title`, `MailingCity` |
| **Google Contacts** | `First Name`, `Last Name`, `E-mail 1 - Value`, `Phone 1 - Value`, `Organization 1 - Name` |
| **Mailchimp** | `Email Address`, `First Name`, `Last Name`, `Phone Number`, `Company` |

Direct offline converter with built-in CRM header presets: [VCF to HubSpot & Salesforce CRM CSV](https://localvcf.com/convert/vcf-to-hubspot-salesforce-csv) · [Export iPhone & iCloud Contacts Guide](https://localvcf.com/blog/export-iphone-icloud-contacts-to-excel-crm-without-duplicates)

---

## License

MIT — free to reference, fork, or reuse.
