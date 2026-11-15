# Phase 1 - Legal Entity Setup
## Step 1 - Create Legal Entity

Navigate to:
```text
Organization administration
→ Organizations
→ Legal entities
```

Create:

```text
Legal entity ID : KLAB
Name            : Kuettel Labs AG
Country/Region  : Switzerland
Language        : en-US
```

Optional Address:

```text
Kuettel Labs AG
Musterstrasse 1
1234 Musterstadt
Switzerland
```

Switch into:

```text
KLAB
```

---

## Step 2 - Create Fiscal Calendar

Navigate to:

```text
General ledger
→ Ledger setup
→ Fiscal calendars
```

Create:

```text
Fiscal calendar : KLAB
Name            : Kuettel Labs Fiscal Calendar
```

Save.

---

### Create Fiscal Year

Generate:

```text
Fiscal year start : 01.01.2026
Fiscal year end   : 31.12.2026
```

Result:

```text
Period 0  Opening
Period 1  January
Period 2  February
...
Period 12 December
Period 13 Closing
```

---
## Step 3 - Create/Reuse Chart of Accounts

Navigate to:

```text
General ledger
→ Chart of accounts
```

Setup:
```text
Main accounts
Account categories
```
---

## Step 4 - Configure Ledger

Navigate to:

```text
General ledger
→ Ledger setup
→ Ledger
```

For company KLAB configure:

```text
Description         : Kuettel Labs AG
Chart of accounts   : Standard
Fiscal calendar     : KLAB
Accounting currency : CHF
Reporting currency  : CHF
```

---

### Configure Account Structures

The account structure defines 
- Which dimensions can be used 
- Which main accounts are valid 
- Financial posting validation 
- Journal posting behavior.  

Without at least one account structure, the ledger cannot properly validate financial entries.

For a manufacturing company, we need both:
- Balance Sheet accounts
- Profit & Loss accounts

Without a P&L account structure, you'll later run into posting issues for revenue and expense accounts. We want to fix that before creating vendors, items, production orders, and warehouses.

Add:

```text
Manufacturing B/S
Manufacturing P&L
```

Result:

```text
Manufacturing Balance Sheet Structure
Manufacturing Profit & Loss Structure
```

This means KLAB can support both:

- Balance Sheet postings
- Profit & Loss postings
- Manufacturing cost analysis

---

## Step 5 - Financial Dimensions

Because the account structures use:
- BusinessUnit
- Department
- CostCenter

we need to create dimension values before posting transactions because the account structures require:
- Balance Sheet (MainAccount-BusinessUnit-Department)
- Profit & Loss (MainAccount-BusinessUnit-Department-CostCenter-ItemGroup)

### Verify Financial Dimensions

Navigate to:

```text
General ledger
→ Chart of accounts
→ Dimensions
→ Financial dimensions
```

Verify existing values exist for:

```text
BusinessUnit
Department
CostCenter
```

Examples discovered:

#### BusinessUnit

```text
001 Home
002 Auto
003 Management Consulting Practice
004 IT Consulting Practice
005 Electronics
```

#### Department

```text
022 Sales & Marketing
023 Operations
024 Finance
025 IT Department
026 Human Resources
```

#### CostCenter

```text
010 Production
011 Quality Control
012 Logistics
013 Procurement
014 Administration
```
---

## Step 6 - Set Up Number Sequences with the Wizard

Navigate to:

```text
Organization administration
→ Number sequences
→ Number sequences
```

Select **Generate** to open the number sequence wizard. Generate the missing sequence for the general journal batch number reference used in Step 10.

In the wizard:

1. Select the applicable area and reference for General ledger.
2. Choose a scope appropriate for the reference. Use KLAB's company/legal entity scope for company-specific numbering when available.
3. Configure the sequence code and format. For the journal batch number in this guide, use a KLAB-prefixed format such as:

   ```text
   KLAB-######
   ```

4. Complete the wizard, then verify the generated sequence is assigned to the journal batch number reference. If it is not assigned automatically, select it in the General ledger number sequence parameters.

The wizard creates number sequences for references; it does not assign the voucher series on the journal name. Keep the **Gene_704** voucher series assignment in Step 9 separate.

Verify the sequence by creating the general journal in Step 10. The expected batch number is:

```text
KLAB-000001
```

---

## Step 7 - Create Journal Name

Navigate to:

```text
General ledger
→ Journal setup
→ Journal names
```

Create:

```text
Name         : GEN
Description  : General Journal
Journal type : Daily
Account type : Ledger
```

---

### Assign Voucher Series

Voucher Series selected:

```text
Gene_704
```

Configure:

```text
Voucher series             : Gene_704
New voucher                : One voucher number only
Number allocation posting  : No
Posting layer              : Current
```

Save.

---

### - Create First General Journal

Navigate to:

```text
General ledger
→ Journal entries
→ General journals
```

Create new:

```text
Journal name : GEN
```

Result:

```text
Journal batch number : KLAB-000001
Journal name         : GEN
```

Success criteria:

✅ Journal created  
✅ Number sequence works  
✅ Voucher sequence works  
✅ Ledger setup complete  
✅ KLAB company operational
---

## Step 8 - Create Site

Navigate to:

```text
Inventory management
→ Setup
→ Inventory breakdown
→ Sites
```

Create:

```text
Site ID : CH01
Name    : Musterstadt Plant
```

Optional address:

```text
Kuettel Labs AG
Musterstrasse 1
1234 Musterstadt
Switzerland
```

Save.

---

## Step 9 - Create the Main Warehouse

### Objective

Create the primary warehouse for the KLAB manufacturing site.

Current site:

```text
Site ID : CH01
Name    : Bremgarten Plant
```

---

### Navigate

```text
Inventory management
→ Setup
→ Inventory breakdown
→ Warehouses
```

---

### Create Warehouse

Click:

```text
New
```

Enter:

```text
Warehouse : MAIN
Name      : Main Warehouse
Site      : CH01
```

---

### Recommended Demo Settings

```text
Use warehouse management processes : No
Allow negative inventory           : No
```

Keep other settings at their default values.

---


### Expected Result

You should have:

```text
Warehouse : MAIN
Name      : Main Warehouse
Site      : CH01
```

---

### Target Inventory Structure

```text
CH01 - Bremgarten Plant
└── MAIN - Main Warehouse
```

---

### Validation

Confirm that the warehouse appears in the warehouse list:

```text
MAIN | Main Warehouse | CH01
```

---

