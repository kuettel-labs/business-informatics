# Step 18 - Create Route Group

## Navigate

```text
Production control
→ Setup
→ Routes
→ Route groups
```

---

## Create Route Group

```text
Route group : STD
Name        : Standard Manufacturing Route
```

---

## Settings

### Estimation and Costing

```text
✔ Run time
✔ Quantity
✘ Setup time
```

### Automatic Route Consumption

```text
✘ Setup time
✘ Run time
✘ Quantity
```

### Feedback

```text
✘ Report operation as finished
```

---

## Validation

Verify:

```text
Route group : STD
Name        : Standard Manufacturing Route
```

---

## Purpose

The route group will be assigned to production operations for:

```text
FG-1001 Smart Sensor
```

---

# Step 19 - Create Operations

## Navigate

```text
Production control
→ Setup
→ Routes
→ Operations
```

---

## Create Operation 10

```text
Operation : 10
Name      : Material Preparation
```

Purpose:

```text
Material staging
Material preparation
Component verification
```

Save.

---

## Create Operation 20

```text
Operation : 20
Name      : Assembly
```

Purpose:

```text
Product assembly
Manufacturing activity
Component consumption
```

Save.

---

## Create Operation 30

```text
Operation : 30
Name      : Quality Inspection
```

Purpose:

```text
Final inspection
Quality verification
Production acceptance
```

Save.

---

## Validation

Verify:

```text
10 Material Preparation
20 Assembly
30 Quality Inspection
```

---

## Target Manufacturing Route

```text
FG-1001 Smart Sensor

10 Material Preparation
        ↓
20 Assembly
        ↓
30 Quality Inspection
```

---

# Step 20 - Create Route and Route Version

## Navigate

```text
Released products
→ FG-1001
→ Engineer
→ Route versions
```

---

## Create Route

Click:

```text
New
→ Route and route version
```

Enter:

```text
Description : FG-1001 Smart Sensor Route
Site        : CH01
Copy        : No
```

Click:

```text
OK
```

---

## Add Route Operations

### Operation 10

```text
Oper. No.   : 10
Operation   : 10
Name        : Material Preparation
Run time    : 5
Route group : STD
```

### Operation 20

```text
Oper. No.   : 20
Operation   : 20
Name        : Assembly
Run time    : 15
Route group : STD
```

### Operation 30

```text
Oper. No.   : 30
Operation   : 30
Name        : Quality Inspection
Run time    : 2
Route group : STD
```

## KLAB Manufacturing Demo Complete

```text
✅ Legal Entity Created
✅ Warehouse Created
✅ Raw Materials Created
✅ Finished Good Created
✅ BOM Created
✅ Route Created
```
