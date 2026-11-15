<table>
<tr>
<td width="30%" valign="top">
# KLAB D365 SCM Manufacturing Implementation Diagram Guide

## How to Read the Diagram

The Mermaid diagram documents the complete implementation and execution lifecycle of a manufacturing company in Microsoft Dynamics 365 Supply Chain Management.

The flow proceeds from:

```text
System Foundation
        ↓
Master Data Setup
        ↓
Manufacturing Engineering
        ↓
Production Setup
        ↓
Production Execution
        ↓
Troubleshooting
        ↓
Finished Goods Receipt
        ↓
Production Close
```

---

# Phase 1 - Foundation Setup

## Purpose

Create the financial and operational foundation for KLAB.

### Steps

```text
Step 1.  Legal Entity
Step 2.  Fiscal Calendar
Step 3.  Chart of Accounts
Step 4.  Ledger Setup
Step 5.  Financial Dimensions
Step 6.  Number Sequences
Step 7.  Journal Name
Step 8.  Site CH01
Step 9.  Warehouse MAIN
```

### Result

```text
KLAB company created
Warehouse structure available
Inventory transactions enabled
```

---

# Phase 2 - Product Master Data

## Purpose

Create the items used by manufacturing.

### Steps

```text
Step 1.  Item Model Group
Step 2.  Storage Dimension Groups
Step 3.  Tracking Dimension Groups
Step 4.  Item Model Groups
Step 5.  Released Products
Step 6.  Product Categories
Step 7.  Inventory Initialization
```

---

# Phase 3 - BOM Engineering

## BOM

### Purpose

Define product structure.

### BOM

```text
FG-1001
│
├─ RAW-1001 Qty 1
└─ RAW-1002 Qty 1
```

### Activities

```text
Create BOM
Approve BOM
Activate BOM
```

---

## Phase 4 - Routing

### Purpose

Define manufacturing process.

### Route

```text
10 Material Preparation
        ↓
20 Assembly
        ↓
30 Quality Inspection
```

### Activities

```text
Create Route Group STD
Create Operations
Create Route Version
Approve Route
Activate Route
```

---

# Phase 5 - Costing

## Purpose

Calculate manufacturing cost.

### Configuration

```text
Worker
Shared Category LABOR
Cost Group STD
Cost Category LABOR
Costing Version STD
Cost Category Price CHF 80
```

### Result

```text
Material costs
Labor costs
Production costs
```

can be calculated.

---

# Phase 6 - Capacity Planning

## Resources

```text
MFG-PREP
MFG-ASSY
MFG-QC
```

## Calendar

```text
KLAB-CAL

Monday–Friday
08:00–17:00
```

## Resource Assignment

```text
Operation 10 → MFG-PREP
Operation 20 → MFG-ASSY
Operation 30 → MFG-QC
```

### Result

```text
Job Scheduling enabled
Finite Capacity enabled
```

---

# Phase 7 - Journal Infrastructure

## Journal Names

```text
PICK
ROUTE
JOB
RAF
```

### Purpose

Support:

```text
Material Consumption
Route Reporting
Job Reporting
Report As Finished
```

---

# Phase 8 - Production Defaults

## Production Order Defaults

### Start

```text
Picking List = PICK
Route Card   = ROUTE
```

### Operations

```text
Route Consumption = ROUTE
Picking List      = PICK
```

### Report As Finished

```text
Route Card        = ROUTE
Picking List      = PICK
Report As Finished= RAF
```

### Purpose

Supply default journals during manufacturing execution.

---

# Phase 9 - Site Configuration

## Site

```text
CH01
```

### Site Journal Setup

```text
PICK
ROUTE
JOB
RAF
```

### Site Number Sequences

```text
Prod_491
Prod_492
Prod_493
Prod_494
Prod_495
Prod_496
```

### Result

```text
Site-specific production execution enabled.
```

---

# Phase 10 - Production Order Lifecycle

## Production Order

```text
KLAB-000001
```

### Lifecycle

```text
Created
    ↓
Estimated
    ↓
Job Scheduled
    ↓
Released
    ↓
Started
    ↓
Reported as Finished
    ↓
Ended
```
---

# Phase 11 - Material Consumption

## Picking List Journal

Generated automatically.

### Result

```text
Materials Consumed
BOM Posted
Inventory Reduced
```

---

# Phase 12 - Report As Finished

## Finished Goods Batch

Created:

```text
FG20261103-001
```

---

## Additional RAF Issues

### Route Feedback Missing

```text
Jobs not reported
Feedback from last operation = 0
```

### Resolution

```text
Post Route Card Journal
Provide Route Feedback
Retry RAF
```

### Result

```text
Report As Finished successful.
```

---

# Phase 13 - Production Closure

## End Production Order

### Activities

```text
Calculate Material Costs
Calculate Labor Costs
Calculate Variances
Inventory Settlement
Close Production Order
```

### Result

```text
Status = Ended
```

---

# Final Deliverables

```text
✅ Legal Entity KLAB
✅ Site CH01
✅ Warehouse MAIN

✅ Raw Materials
✅ Finished Goods

✅ BOM
✅ Route
✅ Costing

✅ Resources
✅ Calendars

✅ Journals
✅ Production Defaults
✅ Site Configuration

✅ Production Order
✅ Material Consumption
✅ Finished Goods Receipt
✅ Production Close

✅ Visual Studio Debugging
✅ SysLastValue Root Cause Analysis
✅ Manufacturing End-to-End Validation
```

---

# Final Manufacturing Flow

```text
Master Data
        ↓
BOM
        ↓
Route
        ↓
Costing
        ↓
Resources
        ↓
Scheduling
        ↓
Release
        ↓
Start
        ↓
Consume Materials
        ↓
Route Reporting
        ↓
Report As Finished
        ↓
Receive Finished Goods
        ↓
End Production Order
        ↓
Cost Settlement
        ↓
Production Complete
```

---

# Appendix A - Production Start Troubleshooting

## Original Error

```text
Journal name does not exist.
```

---

## Investigation

The following areas were validated:

```text
Production Groups
Journal Names
Production Defaults
Site Parameters
Number Sequences
```

All configuration appeared correct.

---

## Visual Studio Debugging

### Classes Investigated

```text
ProdUpdStartUp
ProdMultiStartUp
BOMCalcData
ProdParmStartUp
```

### Discovery

```text
ProdParmStartUp

BOMJournalNameId   = ""
RouteJournalNameId = ""
```

---

## Root Cause

### Cached Startup Parameters

Stored in:

```text
SysLastValue
```

### Effect

Blank values were copied into:

```text
ProdParmStartUp
```

causing:

```text
Journal name does not exist.
```

---

## Resolution

Clear:

```text
Usage Data
SysLastValue
```

### Result

```text
BOMJournalNameId   = PICK
RouteJournalNameId = ROUTE
```

Production Start succeeded.
---

# Appendix B - Batch Tracking Troubleshooting

## Error

```text
Inventory dimension
Batch number must be specified.
```

### Resolution

Verify inventory batches:

```text
RM2026-001
RM2026-002
```

### Result

```text
Production Start successful.
```

</td>
 
<td width="70%" valign="top">

## Solution Architecture

This functional view summarizes the KLAB company setup and manufacturing capabilities in Dynamics 365 Finance & Operations. It shows the documented business components, not a deployment or integration topology.

```mermaid
flowchart LR
    subgraph D365["Dynamics 365 Finance & Operations"]
        subgraph KLAB["Legal entity KLAB"]
            Foundation["Financial foundation<br/>Ledger · CHF · dimensions · periods"]
            Site["Operations<br/>Site CH01 · Warehouse MAIN"]
            Products["Released products<br/>RAW-1001 · RAW-1002 · FG-1001"]
            Engineering["Engineering<br/>BOM · route · costing"]
            Capacity["Capacity<br/>Resources · calendars"]
            Production["Production control<br/>Orders · journals · reporting"]
            Inventory["Inventory<br/>Raw materials · finished goods"]
            Finance["Financial results<br/>Material and labor costs · settlement"]
        end
    end

    Foundation --> Finance
    Site --> Inventory
    Products --> Engineering
    Products --> Inventory
    Engineering --> Production
    Capacity --> Production
    Inventory -->|materials available and consumed| Production
    Production -->|finished goods received| Inventory
    Production -->|consumption and order settlement| Finance

    classDef setup fill:#eaf2f8,stroke:#2874a6,color:#17202a
    classDef execution fill:#e8f8f5,stroke:#148f77,color:#17202a
    class Foundation,Site,Products,Engineering,Capacity setup
    class Production,Inventory,Finance execution
```

## End-to-End Implementation Flow

```mermaid
flowchart TB

%% =========================================================
%% KLAB D365 SCM IMPLEMENTATION
%% COMPLETE JOURNEY - STEP 1 TO STEP 31
%% =========================================================

%% =========================================================
%% FOUNDATION SETUP
%% =========================================================

A[Phase 1 Foundation<br/>Step 1 Create Legal Entity] --> B[Step 2 Fiscal Calendar]

B --> C[Step 3<br/>Chart of Accounts]

C --> D[Step 4<br/>Ledger Setup]

D --> E[Step 5<br/>Financial Dimensions]

E --> F[Step 6<br/>Number Sequences]

F --> G[Step 7<br/>Inventory Parameters]

G --> H[Step 8<br/>Site CH01]

H --> I[Step 9<br/>Warehouse MAIN]

%% =========================================================
%% PRODUCT MASTER DATA
%% =========================================================

I --> J[Phase 2 Master Data<br/>Step 10 Storage Dimension Groups]

J --> K[Step 11<br/>Tracking Dimension Groups]

K --> K1[Storage]
K --> K2[Storage + Batch]
K --> K3[Batch-CD]

K3 --> L[Step 12<br/>Item Model Groups]

L --> M[Step 13<br/>Product Groups]

M --> N[Step 14<br/>Released Products]

N --> N1[RAW-1001<br/>Aluminum Sheet]
N --> N2[RAW-1002<br/>Electronic Controller]
N --> N3[FG-1001<br/>Smart Sensor]

%% =========================================================
%% INVENTORY
%% =========================================================

N3 --> O[Phase 3 Inventory<br/>Step 15 Inventory Setup]

O --> O1[RAW-1001 Inventory]
O --> O2[RAW-1002 Inventory]

O1 --> O3[Batch RM2026-001]
O2 --> O4[Batch RM2026-002]

%% =========================================================
%% BOM
%% =========================================================

O4 --> P[Phase 4 Engineering<br/>Step 16 Create BOM]

P --> P1[FG-1001 BOM]

P1 --> P2[RAW-1001 Qty 1]
P1 --> P3[RAW-1002 Qty 1]

P3 --> P4[Approve BOM]

P4 --> P5[Activate BOM]

%% =========================================================
%% PRODUCTION GROUPS
%% =========================================================

P5 --> Q[Step 17<br/>Production Group]

Q --> Q1[STD]

%% =========================================================
%% ROUTING
%% =========================================================

Q1 --> R[Step 18<br/>Route Group STD]

R --> R1[Run Time Costing]
R --> R2[Quantity Costing]
R --> R3[No Auto Route Consumption]

R3 --> S[Step 19<br/>Operations]

S --> S1[10 Material Preparation]
S --> S2[20 Assembly]
S --> S3[30 Quality Inspection]

S3 --> T[Step 20<br/>Route Version]

T --> T1[Assign Operations]
T --> T2[Assign Route Group STD]

%% =========================================================
%% COSTING
%% =========================================================

T2 --> U[Phase 5 Costing<br/>Step 21 Costing Configuration]

U --> U1[Create Worker]
U --> U2[Shared Category LABOR]
U --> U3[Cost Group STD]
U --> U4[Cost Category LABOR]
U --> U5[Costing Version STD]
U --> U6[Cost Category Price CHF 80]

U6 --> U7[Assign Cost Categories]

U7 --> U8[Approve Route]

U8 --> U9[Activate Route]

%% =========================================================
%% PRODUCTION ORDER
%% =========================================================

U9 --> V[Step 22<br/>Production Order]

V --> V1[KLAB-000001]

V1 --> V2[Estimate]

V2 --> V3[Status Estimated]

%% =========================================================
%% RESOURCES
%% =========================================================

V3 --> W[Phase 6 Capacity Planning Step 22 Resource Group]

W --> W1[MFG]

W1 --> W2[MFG-PREP]
W1 --> W3[MFG-ASSY]
W1 --> W4[MFG-QC]

W4 --> X[Working Time Template]

X --> X1[STANDARD]

X1 --> Y[Working Time Calendar]

Y --> Y1[KLAB-CAL]

Y1 --> Z[Assign Calendars]

Z --> Z1[MFG-PREP -> KLAB-CAL]
Z --> Z2[MFG-ASSY -> KLAB-CAL]
Z --> Z3[MFG-QC -> KLAB-CAL]

Z3 --> AA[Assign Resource Requirements]

AA --> AA1[Operation 10 -> MFG-PREP]
AA --> AA2[Operation 20 -> MFG-ASSY]
AA --> AA3[Operation 30 -> MFG-QC]

%% =========================================================
%% JOURNALS
%% =========================================================

AA3 --> AB[Phase 7 Journal Infrastructure Step 23 Production Journals]

AB --> AB1[PICK]
AB --> AB2[ROUTE]
AB --> AB3[JOB]
AB --> AB4[RAF]

AB4 --> AB5[Voucher Sequence Prod_493]

%% =========================================================
%% PRODUCTION ORDER DEFAULTS
%% =========================================================

AB5 --> AC[Phase 8 Production Defaults Step 24 Production Order Defaults]

AC --> AC1[Start Tab]
AC1 --> AC11[Picking List = PICK]
AC1 --> AC12[Route Card = ROUTE]

AC --> AC2[Operations Tab]
AC2 --> AC21[Route Consumption = ROUTE]
AC2 --> AC22[Picking List = PICK]

AC --> AC3[RAF Tab]
AC3 --> AC31[Picking List = PICK]
AC3 --> AC32[Route Card = ROUTE]
AC3 --> AC33[RAF = RAF]

%% =========================================================
%% SITE PARAMETERS
%% =========================================================

AC33 --> AD[Phase 9 Site Configuration Step 25 Production Parameters by Site]

AD --> AD1[CH01]

AD1 --> AD2[PICK]
AD1 --> AD3[ROUTE]
AD1 --> AD4[JOB]
AD1 --> AD5[RAF]

AD5 --> AD6[Production Number Sequences]

%% =========================================================
%% SCHEDULING
%% =========================================================

AD6 --> AE[Step 26<br/>Job Scheduling]

AE --> AE1[Schedule Successful]

AE1 --> AE2[Release]

AE2 --> AE3[Status Released]

%% =========================================================
%% START PRODUCTION
%% =========================================================

AE3 --> AF[Step 27<br/>Start Production]

%% =========================================================
%% START SUCCESS
%% =========================================================

AF --> AX[Production Start Successful]

AX --> AX1[Picking List Journal Created]

AX1 --> AX2[Picking List Journal Posted]

AX2 --> AX3[Materials Consumed]

AX3 --> AX4[Status Started]

%% =========================================================
%% REPORT AS FINISHED
%% =========================================================

AX4 --> AY[Step 30<br/>Report As Finished]

AY --> AY1[ERROR<br/>Batch Number Required]

AY1 --> AZ[Create Finished Goods Batch]

AZ --> AZ1[FG20261103-001]

AZ1 --> BA[Retry RAF]

%% =========================================================
%% ROUTE FEEDBACK ISSUE
%% =========================================================

BA --> BB[ERROR<br/>Jobs Not Finished]

BB --> BB1[KLAB-000034]
BB --> BB2[KLAB-000035]
BB --> BB3[KLAB-000036]

BB3 --> BC[Post Route Card Journal]

BC --> BC1[Route Card Posted]

BC1 --> BD[Retry RAF]

BD --> BE[ERROR<br/>Feedback from Last Operation = 0]

BE --> BF[Review Jobs]

BF --> BF1[Operation 30 Quality Inspection]

BF1 --> BG[Provide Route Feedback]

BG --> BH[Retry RAF]

%% =========================================================
%% RAF SUCCESS
%% =========================================================

BH --> BI[Report As Finished Successful]

BI --> BI1[FG-1001 Received]

BI --> BI2[Batch Assigned]

BI --> BI3[Status Reported As Finished]

%% =========================================================
%% CLOSE PRODUCTION
%% =========================================================

BI3 --> BJ[Step 31<br/>End Production Order]

BJ --> BJ1[Calculate Material Cost]

BJ --> BJ2[Calculate Labor Cost]

BJ --> BJ3[Calculate Variances]

BJ --> BJ4[Inventory Settlement]

BJ4 --> BK[Production Order Ended]

%% =========================================================
%% FINAL STATE
%% =========================================================

BK --> BL[KLAB Manufacturing Implementation Complete]

BL --> BL1[Master Data Complete]
BL --> BL2[BOM Complete]
BL --> BL3[Routing Complete]
BL --> BL4[Costing Complete]
BL --> BL5[Resources Complete]
BL --> BL6[Calendars Complete]
BL --> BL7[Journals Complete]
BL --> BL8[Scheduling Complete]
BL --> BL9[Production Execution Complete]
BL --> BL10[Debugging Complete]
BL --> BL11[Finished Goods Produced]
BL --> BL12[Production Order Closed]

%% =========================================================
%% COLORS
%% =========================================================

style AX fill:#d5f5e3
style BI fill:#d6eaf8
style BK fill:#c9f7c9
style BL fill:#a9dfbf
```
</td>
</tr>
</table>