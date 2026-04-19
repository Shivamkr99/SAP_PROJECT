# 📦 Procure-to-Pay (P2P) – SAP MM Full Purchasing Cycle

> **End-to-End Process Documentation & Step-by-Step Guide**  
> KIIT University | SAP Data Analytics | Academic Year 2025-26

---

## 👤 Student Details

| Field | Details |
|---|---|
| **Name** | Shivam Kumar |
| **Branch** | Information Technology |
| **Roll Number** | 2306143 |
| **Subject / Course** | SAP Data Analytics |
| **Specialization** | Supply Chain & Procurement – P2P Domain |
| **Submission Date** | 19 April 2026 |

---

## 📋 Project Overview

This project documents the complete **Procure-to-Pay (P2P)** business process implemented in **SAP Materials Management (MM)**. The P2P cycle covers all activities from identifying a procurement need to making the final payment to a vendor, tightly integrated with **SAP Financial Accounting (FI)**.

The report demonstrates both the **transactional execution** and **backend configuration (SPRO)** required to operationalize this critical business process in a fictitious SAP company setup.

---

## 🔄 P2P Process Flow

```
Purchase          Request for        Purchase        Goods           Invoice          Payment
Requisition  ──►  Quotation (RFQ) ──► Order (PO) ──► Receipt (GR) ──► Verification ──► Processing
(ME51N)           (ME41/ME49)        (ME21N)         (MIGO)          (MIRO)           (F110)
```

---

## 📂 Report Structure

| Section | Topic |
|---|---|
| 1 | Introduction to Procure-to-Pay |
| 2 | P2P Process Overview |
| 3 | Organizational Structure in SAP MM |
| 4 | Master Data in P2P |
| 5 | Step 1 – Purchase Requisition (PR) |
| 6 | Step 2 – Request for Quotation & Vendor Evaluation |
| 7 | Step 3 – Purchase Order (PO) |
| 8 | Step 4 – Goods Receipt (GR) |
| 9 | Step 5 – Invoice Verification (MIRO) |
| 10 | Step 6 – Payment Processing (FI Integration) |
| 11 | Key SAP Transaction Codes – Quick Reference |
| 12 | P2P Cycle – End-to-End Summary Flow |
| 13 | Configuration Steps (SPRO Customization) |
| 14 | Conclusion |

---

## 🏢 Fictitious Company Setup (KIIT Project)

| Org. Unit | Value |
|---|---|
| Company Code | KSAL – KIIT Sales & Logistics Ltd. |
| Plant | K001 – Bhubaneswar Main Plant |
| Storage Location | SL01 – Raw Materials Store |
| Purchase Organization | PO01 – Central Purchase Org |
| Purchase Group | PG1 – Buyer Group (Materials) |

---

## 🔑 Key SAP Transaction Codes

| T-Code | Description | Step |
|---|---|---|
| `ME51N` | Create Purchase Requisition | Step 1 |
| `ME54N` | Release / Approve PR | Step 1 |
| `ME41` | Create Request for Quotation | Step 2 |
| `ME49` | Quotation Price Comparison | Step 2 |
| `ME21N` | Create Purchase Order | Step 3 |
| `ME29N` | Release Purchase Order | Step 3 |
| `MIGO` | Goods Receipt | Step 4 |
| `MMBE` | Stock Overview | Step 4 |
| `MIRO` | Logistics Invoice Verification | Step 5 |
| `MRBR` | Release Blocked Invoices | Step 5 |
| `F110` | Automatic Payment Program | Step 6 |
| `F-53` | Manual Outgoing Payment | Step 6 |
| `MM01` | Create Material Master | Master Data |
| `XK01` | Create Vendor Master | Master Data |
| `ME11` | Create Purchasing Info Record | Master Data |

---

## 💰 Accounting Entries Summary

### On Goods Receipt (MIGO)
```
Dr.  Stock / Inventory Account
Cr.  GR/IR Clearing Account
```

### On Invoice Verification (MIRO)
```
Dr.  GR/IR Clearing Account
Cr.  Vendor Account (Creditor)
Dr.  Tax Account (Input GST/VAT, if applicable)
```

### On Payment (F110 / F-53)
```
Dr.  Vendor Account (Creditor)
Cr.  Bank / Outgoing Payment Account
```

---

## ⚙️ SPRO Configuration Highlights

Key customization steps performed in SAP SPRO (Implementation Guide):

- Define and assign **Company Code, Plant, Storage Location**
- Define **Purchase Organization** and **Purchase Groups**
- Set up **Release Strategy** for PR and PO approval workflows
- Configure **Tolerance Limits** for invoice verification
- Set up **Automatic Payment Program** (FBZP)
- Define **Number Ranges** for procurement documents
- Configure **Valuation Area** and **Price Control** (Moving Average / Standard)

---

## 🧩 Modules Covered

- **SAP MM** – Materials Management (Core P2P)
- **SAP FI** – Financial Accounting (Invoice & Payment)
- **SAP QM** – Quality Management (GR Inspection, optional)

---

## 📄 Report File

The full project report is available as a PDF:  
**`P2P_SAP_MM_Report_Shivam.pdf`**

---

## 📚 References

- SAP Help Portal – [help.sap.com](https://help.sap.com)
- SAP MM Official Documentation – Materials Management
- KIIT University SAP Project Guidelines
- SAP ERP Central Component (ECC 6.0) – MM Module

---

*Submitted as part of the SAP Data Analytics course project at KIIT University.*
