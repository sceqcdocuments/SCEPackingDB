# Packing Materials Inventory Management System - `instructions.md`

## 1. Project Overview & Goals

Build a computerized **Packing Materials Inventory Management System** (designed like a POS/mobile-friendly web app) for **Southern Coast Exports (Pvt) Ltd**. The system must run smoothly on **desktop, Android, and iPhone** devices and operate offline-first in the browser.

---

## 2. Technical Requirements

* **Frontend Stack:** HTML5, CSS3, JavaScript (Vanilla JS or lightweight single-file architecture), and **Tailwind CSS** for responsive mobile-first UI.
* **Database / Storage:** **Dexie.js** (IndexedDB wrapper) for local, persistent, offline-first data storage directly on the device.
* **Mobile & Cross-Platform Support:** Progressive Web App (PWA) ready / responsive design tailored for Android, iPhone, and Desktop browsers.
* **Print Engine:** Dedicated `@media print` CSS layouts formatted strictly to **A4 paper size**.
* **Asset Integration:**
  * `Southern Coast Logo.jpg`: Used as the system badge/logo and placed at the **top left** of all printable sheets, directly in front of the company name (`Southern Coast Exports (Pvt) Ltd`).
  * `Background.jpg`: Used as the background image for the opening/login interface.

---

## 3. Authentication, Security & User Access

* **Password-Protected Access:** The system must require a username and password upon opening.
* **Admin-Only User Management:** Only an **Admin** account can create, edit, or revoke access for other users and assign their login credentials.
* **Session Tracking:** Keep track of the currently logged-in user's name to auto-fill fields such as **"Prepared by"** on Purchase Orders and other forms.

---

## 4. Core Inventory & Operational Modules

### 4.1. Core Data Tracking

* **Receiving Details:** Receiving Date, Items, Supplier, GRN Number, Lot Number.
* **Issue Details:** Issued Date, Items, Issued Quantities for a Shipment, Shipment Name, Damaged Quantities, Returned Quantities.
* **FIFO Tracking (First-In, First-Out):** The system must track stock balances by batch/lot/GRN and enforce or prioritize FIFO when issuing packing materials.

### 4.2. Purchase Order (PO) Management

* **Creatable PO Fields:**
  * Supplier Name *(must support adding a new supplier directly from this view)*
  * Supplier Address
  * PO Number
  * Date
  * Order Item(s)
  * Order Quantity
  * **Prepared by:** Auto-filled with the logged-in user's name.
* **PO Print View (A4):**
  * Top-left logo (`Southern Coast Logo.jpg`) in front of the header text.
  * **Row 1:** `SOUTHERN COAST EXPORT PVT LTD`
  * **Row 2:** `No.173/D/4/1, Gonawila Road/ Kimbulapitiya`
  * **Row 3:** `Purchase order`

### 4.3. Goods Received Note (GRN) Management

* **GRN Fields:**
  * Receiving Date
  * **Auto-filled GRN Number:** Automatically generated using the Julian Date format: `26_juliendate` (e.g., `26_358` where `26` is the year prefix and `juliendate` is the day-of-year).
  * Supplier Name *(must support adding a new supplier directly from this view)*
  * Purchase Order (PO) Number
  * Invoice / Delivery Note Number
  * Lot Number (per item)
* **PO Auto-Fill Function:** When a PO Number is entered, the system must automatically populate the GRN with the ordered items from that PO.
* **Editable Quantities:** While items auto-fill from the PO, the **receiving item quantity must remain editable**.
* **Action Buttons:** Include a **"Print/View"** button for A4 output.

### 4.4. Mandatory Packing Material Inspection (Item-Wise Pop-Up)

* **Mandatory Lock:** The GRN **cannot be saved or printed** until the Packing Material Inspection is completed for **every individual item** on the GRN sheet.
* **UI Behavior:** The inspection form must open as a **pop-up modal window**.
* **Auto-Filled Header Fields:**
  * Date *(auto-filled from GRN)*
  * GRN Number *(auto-filled from GRN)*
  * Time *(auto-filled)*
  * Material Received *(auto-filled from GRN item)*
  * Quantity Received *(auto-filled from GRN item)*
* **Inspection Checklist Table:**
  * Must contain **9 Criteria**, **6 Checking Requirements (`A`, `B`, `C`, `D`, `E`, `F`)**, and a **`Comment`** column.
  * Each active checking requirement cell must provide checkboxes for: **`YES`**, **`NO`**, and **`N/A`**.
  * **Exact Compliance Matrix (Active vs. Leave Blank):**

| \# | Inspection Criteria | A | B | C | D | E | F | Comment |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | Transportation of goods | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | *(Blank)* | *(Blank)* | *(Blank)* | Text input |
| 2 | Packing / storage condition | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | *(Blank)* | *(Blank)* | Text input |
| 3 | Physical measures | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | Text input |
| 4 | Cleanliness of received goods | YES/NO/N/A | YES/NO/N/A | *(Blank)* | *(Blank)* | *(Blank)* | *(Blank)* | Text input |
| 5 | Manufacturer details available | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | YES/NO/N/A | *(Blank)* | Text input |
| 6 | No any unapproved materials including allergens | YES/NO/N/A | *(Blank)* | *(Blank)* | *(Blank)* | *(Blank)* | *(Blank)* | Text input |
| 7 | COA available for each receipt | YES/NO/N/A | *(Blank)* | *(Blank)* | *(Blank)* | *(Blank)* | *(Blank)* | Text input |
| 8 | No any pest attacks/ contamination | YES/NO/N/A | *(Blank)* | *(Blank)* | *(Blank)* | *(Blank)* | *(Blank)* | Text input |
| 9 | Invoice received & tally the order | YES/NO/N/A | *(Blank)* | *(Blank)* | *(Blank)* | *(Blank)* | *(Blank)* | Text input |

* **Saving & Traceability:** Include a **Save** button on the modal. Inspection records must be saved alongside their parent GRN and be viewable later inside the **Trace Back** sheet.

### 4.5. Materials Issue to Shipment

* **Separate Dedicated Section** containing:
  * Issued Date
  * Shipment Name
  * Shipment Invoice Number
  * Requested by
  * Material issued by
  * Item(s) & Quantity Issued (with **FIFO** batch/GRN selection)
* **Live Stock Balance:** Display the **available balance** of each material directly inside the issuing section.

### 4.6. Returned & Damaged Materials Recording

* **Dedicated Section** to record any packing materials that are **returned** or **damaged** after being issued to a shipment, updating inventory balances and shipment traceability accordingly.

### 4.7. Trace Back System (Most Important)

* Users must be able to search by **Shipment Name**, **Date**, or **Invoice Number**.
* **Search Results Must Display:**
  * Issued packing material details
  * Associated **GRN Number(s)**
  * **Lot Number(s)**
  * **Quantities** issued (plus returned/damaged quantities if applicable)
  * **Supplier(s)**
  * Direct link/view to the saved **Packing Material Inspection Report** for that GRN.

---

## 5. Printable Document Standards (A4 Size) & Editable Settings

All printable sheets must be styled for **A4 paper size** with:

* **Logo:** `Southern Coast Logo.jpg` at the **top left** of the sheet, directly in front of the company name.
* **Company Header:**
  * **Row 1:** `Southern Coast Exports (Pvt) Ltd`
  * **Row 2:** `No.173/D/4/1, Gonawila road, Kimbulapitiya`

All document control metadata below **must be editable inside a Settings page** so admins can update them without changing code:

### 5.1. GRN Receipts (Document Control)

* **Document Ref:** `SCE/FORM/81-01`
* **Issue No.:** `01`
* **Issued Date:** `20th DECEMBER 2026`
* **Revision No.:** `00`
* **Revised Date:** *(blank by default)*
* **Approved By:** `MD`

### 5.2. Packing Material Inspection Report (Footer Document Control)

* **Document Ref:** `SCE/ FORM/55`
* **Issue No.:** `01`
* **Issued Date:** `1 ST, AUGUST 2021`
* **Revision No.:** `01`
* **Revised Date:** `21st DECEMBER 2026`
* **Approved By:** `MD`

### 5.3. Shipment Issue Note (Document Control)

* **Document Ref:** `SCE/FORM/81-02`
* **Issue No.:** `01`
* **Issued Date:** `20th DECEMBER 2026`
* **Revision No.:** `00`
* **Revised Date:** *(blank by default)*
* **Approved By:** `MD`