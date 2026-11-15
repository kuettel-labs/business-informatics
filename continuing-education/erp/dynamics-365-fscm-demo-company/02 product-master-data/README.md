# Phase 2 - Product Master Data
## Step 1 - Create Item Model Group
### Objective

Create an inventory valuation model for Kuettel Labs AG manufacturing products.

Required for:
- Raw Materials
- Finished Goods
- Production Orders
- Inventory Valuation
- BOM Consumption

Current inventory structure:

```text
KLAB
└── CH01 (Bremgarten Plant)
    └── MAIN (Main Warehouse)
```

---

### Navigate

```text
Inventory management
→ Setup
→ Inventory
→ Item model groups
```

---

### Create Inventory Model Group

Click:

```text
New
```

Enter:

```text
Inventory model group : STD
Name                  : Standard Manufacturing
```

---

### Recommended Settings

Enable:

```text
Stocked product             : Yes
Physical inventory          : Yes
Financial inventory         : Yes
Post physical inventory     : Yes
Post financial inventory    : Yes
```

---

### Inventory Valuation Method

Select:

```text
Inventory model : FIFO
```

### Why FIFO?

FIFO is:

- Easy to understand
- Common in manufacturing environments
- Suitable for demo scenarios
- Fully supported for production orders


---

## Expected Result

You should have:

```text
Inventory model group : STD
Name                  : Standard Manufacturing
Inventory model       : FIFO
```

---

### Validation

Verify the new inventory model group appears in the list:

```text
STD | Standard Manufacturing | FIFO
```

---

### Purpose

This inventory model group will later be assigned to:

```text
Raw Materials
Finished Goods
Semi-Finished Goods
```

and used by:

```text
Purchase Orders
Inventory Transactions
Production Orders
BOM Consumption
Inventory Closing
```

---

### Inventory Flow

```text
Purchase Order
       ↓
Raw Material Inventory
       ↓
Production Order
       ↓
BOM Consumption
       ↓
Finished Goods Inventory
       ↓
Sales Order
```

---

## Step 2 - Assign Storage Dimension Group

### Objective

Use a standard Microsoft Storage Dimension Group for Kuettel Labs AG manufacturing products.

Current manufacturing structure:

```text
KLAB
└── CH01 (Bremgarten Plant)
    └── MAIN (Main Warehouse)
```

Existing storage dimension groups available include:

```text
Site
SiteWH
SiteWHLoc
Ware
STD
```

---

### Navigate

```text
Product information management
→ Setup
→ Dimension and variant gropus
→ Storage dimension groups
```

---

### Recommended Configuration

Instead of creating a custom storage dimension group, use the standard Microsoft group:

```text
SiteWH
```

Description:

```text
Site, Warehouse
```

This group already supports:

```text
✔ Site
✔ Warehouse
```

and does not require:

```text
✘ Location
✘ License Plate
✘ Inventory Status
✘ Pallet ID
```

for our manufacturing demo. 【1-caa314】

---

### Storage Hierarchy

```text
Site      = CH01
Warehouse = MAIN
```

Result:

```text
CH01 (Bremgarten Plant)
└── MAIN (Main Warehouse)
```

---

### Validation

Verify that the following group exists:

```text
SiteWH
```

Description:

```text
Site, Warehouse
```

【1-caa314】

---

### Why Use SiteWH?

Advantages:

```text
✓ Standard Microsoft Configuration
✓ No Additional Setup Required
✓ Supports Manufacturing
✓ Supports Inventory Management
✓ Supports Purchase Orders
✓ Supports Sales Orders
✓ Supports Production Orders
✓ Easier Upgrades and Maintenance
```

---

### Product Dimension Framework

```text
Item Model Group (STD)
           ↓
Storage Dimension Group (SiteWH)
           ↓
Tracking Dimension Group
           ↓
Released Product
```

---

### Current Project Status

```text
✅ KLAB Legal Entity
✅ Fiscal Calendar
✅ Ledger (CHF)
✅ Manufacturing B/S
✅ Manufacturing P&L
✅ Financial Dimensions
✅ General Journal (GEN)
✅ Voucher Series (Gene_704)
✅ First Journal (KLAB-000001)
✅ Site (CH01)
✅ Warehouse (MAIN)
✅ Item Model Group (STD)
✅ Storage Dimension Group (SiteWH)
```

---

## Step 3 - Tracking Dimension Group

### Objective

Assign a standard Microsoft tracking dimension group for Kuettel Labs AG manufacturing products.

Tracking dimensions control:

```text
Batch Tracking
Serial Number Tracking
Product Traceability
Production Lot Control
```

For the KLAB manufacturing demo, we want:

```text
✔ Batch Tracking
✘ Serial Number Tracking
```

The standard Microsoft tracking dimension group **Batch-CP** already provides this configuration and is available in the environment.

---

### Navigate

```text
Product information management
→ Setup
→ Dimension and variant groups
→ Tracking dimension groups
```

---

### Recommended Tracking Dimension Group

Use the existing Microsoft tracking dimension group:

```text
Batch-CP
```

Description:

```text
Batch - Coverage plan
```

---

### Configuration

The Batch-CP group includes:

```text
✔ Batch number
✘ Serial number
```

No additional configuration is required.

---

### Why Use Batch-CP?

Advantages:

```text
✓ Standard Microsoft Configuration
✓ Manufacturing Ready
✓ Batch Traceability
✓ Lower Maintenance
✓ Supports Production Orders
✓ Supports Inventory Tracking
✓ Supports Quality Processes
```

Batch tracking allows inventory traceability from:

```text
Supplier
    ↓
Raw Material Batch
    ↓
Production Order
    ↓
Finished Goods Batch
    ↓
Customer
```

---

### Example

Raw material receipt:

```text
RAW-1001
Batch: RM2026-001
```

Production order:

```text
P000001
```

Finished good:

```text
FG-1001
Batch: FG2026-001
```
---

### Product Dimension Framework

```text
Item Model Group          : STD
Storage Dimension Group   : SiteWH
Tracking Dimension Group  : Batch-CP
```

---

### Expected Product Configuration

Future released products should use:

```text
Item Model Group        = STD
Storage Dimension Group = SiteWH
Tracking Group          = Batch-CP
```

---

### Current Project Status

```text
✅ KLAB Legal Entity
✅ Fiscal Calendar
✅ Ledger (CHF)
✅ Manufacturing B/S
✅ Manufacturing P&L
✅ Financial Dimensions
✅ Journal GEN
✅ Voucher Series (Gene_704)
✅ First Journal (KLAB-000001)
✅ Site CH01
✅ Warehouse MAIN
✅ Item Model Group STD
✅ Storage Dimension Group SiteWH
✅ Tracking Dimension Group Batch-CP
```
---
## Step 4 - Create Item Groups

### Objective

Create Item Groups for Kuettel Labs AG before creating Released Products.  Every manufacturing item should belong to an Item Group.

Item Groups are used to classify inventory items and drive:

```text
Inventory Posting
Purchase Posting
Production Posting
Sales Posting
Cost Accounting
Financial Integration
```

Without an Item Group, you may later get posting errors when:
```text
Purchase Order receipt
Inventory adjustment
Production BOM consumption
Production order reporting
Sales order invoicing
```
---

### Navigate

```text
Inventory management
→ Setup
→ Inventory
→ Item groups
```

---

### Create Raw Material Item Group

Click:

```text
New
```

Create:

```text
Item group : RM
Name       : Raw Materials
```

Purpose:

```text
Purchased components
Purchased materials
Production consumption
```

Examples:

```text
RAW-1001 Aluminum Sheet
RAW-1002 Electronic Controller
```

---

### Create Finished Goods Item Group

Click:

```text
New
```

Create:

```text
Item group : FG
Name       : Finished Goods
```

Purpose:

```text
Manufactured products
Finished inventory
Sales items
```

Examples:

```text
FG-1001 Smart Sensor
```

---

### Expected Item Groups

```text
RM  Raw Materials
FG  Finished Goods
```

---

### Inventory Classification

```text
Raw Materials
    ↓
RM
```

```text
Finished Goods
    ↓
FG
```

---

### Manufacturing Structure

```text
FG-1001 Smart Sensor
│
├── RAW-1001 Aluminum Sheet
└── RAW-1002 Electronic Controller
```

Resulting Item Group assignment:

```text
RAW-1001 → RM
RAW-1002 → RM
FG-1001  → FG
```

---

### Validation

Verify the Item Groups exist:

```text
RM | Raw Materials
FG | Finished Goods
```

---

### Why Create Item Groups First?

Released Products require several foundational configurations:

```text
Item Model Group
Storage Dimension Group
Tracking Dimension Group
Item Group
```

Creating Item Groups first ensures products can be configured consistently and prevents inventory posting issues later.

---

## Step 5 - Create Released Products

### Objective

Create the initial products for the Kuettel Labs AG manufacturing demo.

These products will be used for:

```text
Purchase Orders
Inventory Management
Bills of Materials (BOM)
Production Orders
Sales Orders
Costing
```

---

### Product Master Data Prerequisites

Verify the following setup exists before creating products:

```text
Item Model Group        : STD
Storage Dimension Group : SiteWH
Tracking Dimension Group: Batch-CP

Item Groups:
RM - Raw Materials
FG - Finished Goods
```

---

### Navigate

```text
Product information management
→ Products
→ Released products
```

---

### Create Product RAW-1001

Click:

```text
New
```

Enter:

```text
Product number : RAW-1001
Product name   : Aluminum Sheet
Product type   : Item
Product subtype: Product
```

#### Product Configuration

Assign:

```text
Item Model Group         : STD
Item Group               : RM
Storage Dimension Group  : SiteWH
Tracking Dimension Group : Batch-CP
```

#### Units of Measure

Recommended:

```text
Inventory unit : ea
Purchase unit  : ea
Sales unit     : ea
BOM unit       : ea
```

Save.

---

### Create Product RAW-1002

Create:

```text
Product number : RAW-1002
Product name   : Electronic Controller
Product type   : Item
Product subtype: Product
```

#### Product Configuration

Assign:

```text
Item Model Group         : STD
Item Group               : RM
Storage Dimension Group  : SiteWH
Tracking Dimension Group : Batch-CP
```

#### Units of Measure

```text
Inventory unit : ea
Purchase unit  : ea
Sales unit     : ea
BOM unit       : ea
```

Save.

---

### Create Product FG-1001

Create:

```text
Product number : FG-1001
Product name   : Smart Sensor
Product type   : Item
Product subtype: Product
```

#### Product Configuration

Assign:

```text
Item Model Group         : STD
Item Group               : FG
Storage Dimension Group  : SiteWH
Tracking Dimension Group : Batch-CP
```

#### Units of Measure

```text
Inventory unit : ea
Purchase unit  : ea
Sales unit     : ea
BOM unit       : ea
```

Save.

---

## Manufacturing Structure

```text
FG-1001 Smart Sensor
│
├── RAW-1001 Aluminum Sheet
└── RAW-1002 Electronic Controller
```

---

## Item Group Assignment

### Raw Materials

```text
RAW-1001 → RM
RAW-1002 → RM
```

### Finished Goods

```text
FG-1001 → FG
```

---

## Standard Product Configuration

All products should use:

```text
Item Model Group         = STD
Storage Dimension Group  = SiteWH
Tracking Dimension Group = Batch-CP
```

Item Group assignment:

```text
Raw Materials  = RM
Finished Goods = FG
```

---

## Validation

Verify the released products list contains:

```text
RAW-1001  Aluminum Sheet
RAW-1002  Electronic Controller
FG-1001   Smart Sensor
```

---

## Expected Inventory Hierarchy

```text
Company: KLAB
    ↓
Site: CH01
    ↓
Warehouse: MAIN
    ↓
Released Products
```

---

## Step 6 - Create Product Categories

### Objective

Create product categories for Kuettel Labs AG to organize products and support reporting, purchasing, inventory management, and manufacturing.

Current released products:

```text
RAW-1001  Aluminum Sheet
RAW-1002  Electronic Controller
FG-1001   Smart Sensor
```

---

### Why Product Categories?

Product categories help:

```text
Product Classification
Procurement Analysis
Inventory Reporting
Manufacturing Reporting
Future Commerce Integration
Product Governance
```

---

### Navigate

```text
Product information management
→ Setup
→ Categories and attributes
→ Category hierarchies
```

---

### Create Category Hierarchy

Click:

```text
New
```

Create:

```text
Category hierarchy : KLAB
Name               : Kuettel Labs Product Categories
Purpose            : Procurement
```

#### Associate Product Hierarchy

Click:
```Associate hierarchy type
New
```
---

### Create Root Category

Create:

```text
Products
```

Hierarchy:

```text
Products
```

---

### Create Raw Materials Category

Under:

```text
Products
```

Create:

```text
Raw Materials
```

Hierarchy:

```text
Products
└── Raw Materials
```

---

### Create Finished Goods Category

Under:

```text
Products
```

Create:

```text
Finished Goods
```

Hierarchy:

```text
Products
└── Finished Goods
```

---

### Final Category Structure

```text
Products
├── Raw Materials
└── Finished Goods
```

---

### Assign Products to Categories

#### Raw Materials

Assign:

```text
RAW-1001 Aluminum Sheet
RAW-1002 Electronic Controller
```

to:

```text
Raw Materials
```

#### Finished Goods

Assign:

```text
FG-1001 Smart Sensor
```

to:

```text
Finished Goods
```

---

### Product Classification Matrix

| Product | Category |
|----------|----------|
| RAW-1001 | Raw Materials |
| RAW-1002 | Raw Materials |
| FG-1001  | Finished Goods |

---

### Manufacturing Structure

```text
FG-1001 Smart Sensor
│
├── RAW-1001 Aluminum Sheet
└── RAW-1002 Electronic Controller
```

Categories:

```text
Raw Materials
├── RAW-1001
└── RAW-1002

Finished Goods
└── FG-1001
```

---

### Validation

Verify:

```text
Products
├── Raw Materials
└── Finished Goods
```

and all three products are assigned correctly.

---

### Current Project Status

```text
✅ KLAB Legal Entity
✅ Fiscal Calendar
✅ Ledger (CHF)
✅ Manufacturing Account Structures
✅ Financial Dimensions
✅ Journal Setup
✅ Site CH01
✅ Warehouse MAIN

✅ Item Model Group STD
✅ Storage Dimension Group SiteWH
✅ Tracking Dimension Group Batch-CP

✅ Item Groups
   ├── RM
   └── FG

✅ Released Products
   ├── RAW-1001
   ├── RAW-1002
   └── FG-1001

✅ Product Categories
```

---

## Step 7 - # Inventory Adjustment (Opening Inventory)

### Purpose

Load opening inventory for raw materials before manufacturing.

This inventory will be consumed during:

```text
Production Order Start
Picking List Posting
BOM Consumption
```

### Navigate

```text
Inventory management
→ Journal entries
→ Item journals
→ Movement
```

### Add Inventory

Create:

```text
Name         : MOV
Description  : Inventory Movement
Journal type : Movement
Voucher series: Inve_1072
```

### RAW-1001

```text
Item number : RAW-1001
Quantity    : 100

Site        : CH01
Warehouse   : MAIN
Batch       : RM2026-001
```

---

### RAW-1002

```text
Item number : RAW-1002
Quantity    : 100

Site        : CH01
Warehouse   : MAIN
Batch       : RM2026-002
```

---

### Journal Header

Configure:

```text
Offset account type : Ledger
Offset account      : 140000
```

Save.

---

### Validate

Click:

```text
Validate
```

Expected:

```text
Journal is OK.
```

---

### Post

Click:

```text
Post
```

Expected:

```text
Journal posted successfully.
```

---

### Verify Inventory

## Navigate

```text
Inventory management
→ Inquiries and reports
→ On-hand inventory
```

Verify:

### RAW-1001

```text
Site      : CH01
Warehouse : MAIN
Batch     : RM2026-001
Quantity  : 100
```

### RAW-1002

```text
Site      : CH01
Warehouse : MAIN
Batch     : RM2026-002
Quantity  : 100
```

---

### Result

Inventory available for manufacturing:

```text
RAW-1001
Batch RM2026-001
Qty 100

RAW-1002
Batch RM2026-002
Qty 100
```

These materials can now be consumed during:

```text
Production Order Start
Picking List Posting
BOM Consumption
```