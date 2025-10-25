
# Basic App Requirements

## Overview

This app is designed to manage and log inventory data for different storage sections (e.g., Dry Store, Cool Room 1, Cool Room 2).
For the initial version, we will **only work on the Dry Store module**.

---

## 🧩 Functional Requirements

### 1. Home Screen

* When the app opens, users will see multiple options:

  * **Dry Store**
  * **Cool Room 1**
  * **Cool Room 2**
* *(For now, only **Dry Store** will be functional.)*

---

### 2. Dry Store Screen

* Upon selecting **Dry Store**, a **list view** will appear.
* The list should be displayed in **decreasing order** (latest entry first).
* Users can:

  * **Create a new record**, or
  * **Edit an existing record**

---

### 3. List Structure

Each record (row) in the list will contain the following columns:

| Column Name        | Description                                |
| ------------------ | ------------------------------------------ |
| **Time**           | Timestamp when the item was taken          |
| **Item Taken**     | Name or description of the item            |
| **Use By / Batch** | Expiry date or batch number                |
| **Item Used For**  | Purpose or location where the item is used |
| **Quantity Taken** | Amount or quantity removed                 |
| **Initial**        | Initials of the person who took the item   |

---

### 4. Data Integration

* Whenever the user **adds or edits** a record:

  * The update should be **synced to a Google Sheet** in real-time.
* The Google Sheet acts as the **main data source** and **backup log**.



Would you like me to include a small **“Future Plans”** section (for Cool Room 1/2 and analytics) to make it look more professional for GitHub?

