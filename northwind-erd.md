# ERD — Northwind Database

Skema lengkap database `northwind` di MariaDB 11.5 (lokal `127.0.0.1:3306`).

---

## Diagram ERD (Mermaid)

```mermaid
erDiagram

    %% ── LOOKUP / STATUS ──────────────────────────────────────────
    orders_status {
        tinyint id PK
        varchar status_name
    }
    orders_tax_status {
        tinyint id PK
        varchar tax_status_name
    }
    order_details_status {
        int id PK
        varchar status_name
    }
    purchase_order_status {
        int id PK
        varchar status
    }
    inventory_transaction_types {
        tinyint id PK
        varchar type_name
    }

    %% ── ENTITAS UTAMA ────────────────────────────────────────────
    customers {
        int id PK
        varchar company
        varchar last_name
        varchar first_name
        varchar email_address
        varchar job_title
        varchar business_phone
        varchar home_phone
        varchar mobile_phone
        varchar fax_number
        longtext address
        varchar city
        varchar state_province
        varchar zip_postal_code
        varchar country_region
        longtext web_page
        longtext notes
        longblob attachments
    }
    employees {
        int id PK
        varchar company
        varchar last_name
        varchar first_name
        varchar email_address
        varchar job_title
        varchar business_phone
        varchar home_phone
        varchar mobile_phone
        varchar fax_number
        longtext address
        varchar city
        varchar state_province
        varchar zip_postal_code
        varchar country_region
        longtext web_page
        longtext notes
        longblob attachments
    }
    suppliers {
        int id PK
        varchar company
        varchar last_name
        varchar first_name
        varchar email_address
        varchar job_title
        varchar business_phone
        varchar home_phone
        varchar mobile_phone
        varchar fax_number
        longtext address
        varchar city
        varchar state_province
        varchar zip_postal_code
        varchar country_region
        longtext web_page
        longtext notes
        longblob attachments
    }
    shippers {
        int id PK
        varchar company
        varchar last_name
        varchar first_name
        varchar email_address
        varchar job_title
        varchar business_phone
        varchar home_phone
        varchar mobile_phone
        varchar fax_number
        longtext address
        varchar city
        varchar state_province
        varchar zip_postal_code
        varchar country_region
        longtext web_page
        longtext notes
        longblob attachments
    }

    %% ── HAK AKSES KARYAWAN ───────────────────────────────────────
    privileges {
        int id PK
        varchar privilege_name
    }
    employee_privileges {
        int employee_id PK "FK → employees"
        int privilege_id PK "FK → privileges"
    }

    %% ── PRODUK ───────────────────────────────────────────────────
    products {
        int id PK
        varchar product_code
        varchar product_name
        longtext description
        decimal standard_cost
        decimal list_price
        int reorder_level
        int target_level
        varchar quantity_per_unit
        tinyint discontinued
        int minimum_reorder_quantity
        varchar category
        longtext supplier_ids "denormalized: '4' atau '2;6'"
        longblob attachments
    }

    %% ── PENJUALAN ────────────────────────────────────────────────
    orders {
        int id PK
        int customer_id FK
        int employee_id FK
        int shipper_id FK
        tinyint status_id FK
        tinyint tax_status_id FK
        datetime order_date
        datetime shipped_date
        varchar ship_name
        longtext ship_address
        varchar ship_city
        varchar ship_state_province
        varchar ship_zip_postal_code
        varchar ship_country_region
        decimal shipping_fee
        decimal taxes
        varchar payment_type
        datetime paid_date
        longtext notes
        double tax_rate
    }
    order_details {
        int id PK
        int order_id FK
        int product_id FK
        int status_id FK
        int inventory_id FK
        int purchase_order_id
        decimal quantity
        decimal unit_price
        double discount
        datetime date_allocated
    }
    invoices {
        int id PK
        int order_id FK
        datetime invoice_date
        datetime due_date
        decimal tax
        decimal shipping
        decimal amount_due
    }

    %% ── PEMBELIAN / PURCHASE ─────────────────────────────────────
    purchase_orders {
        int id PK
        int supplier_id FK
        int created_by FK
        int status_id FK
        int approved_by
        int submitted_by
        datetime submitted_date
        datetime creation_date
        datetime expected_date
        datetime payment_date
        datetime approved_date
        decimal shipping_fee
        decimal taxes
        decimal payment_amount
        varchar payment_method
        longtext notes
    }
    purchase_order_details {
        int id PK
        int purchase_order_id FK
        int product_id FK
        int inventory_id FK
        decimal quantity
        decimal unit_cost
        datetime date_received
        tinyint posted_to_inventory
    }

    %% ── INVENTORI ────────────────────────────────────────────────
    inventory_transactions {
        int id PK
        int product_id FK
        int purchase_order_id FK
        int customer_order_id FK
        tinyint transaction_type FK
        datetime transaction_created_date
        datetime transaction_modified_date
        int quantity
        varchar comments
    }

    %% ── LAPORAN ──────────────────────────────────────────────────
    sales_reports {
        varchar group_by PK
        varchar display
        varchar title
        longtext filter_row_source
        tinyint default
    }
    strings {
        int string_id PK
        varchar string_data
    }

    %% ═══════════════════════════════════════════════════════════
    %% RELASI (Foreign Keys)
    %% ═══════════════════════════════════════════════════════════

    customers             ||--o{ orders                    : "menempatkan"
    employees             ||--o{ orders                    : "memproses"
    shippers              ||--o{ orders                    : "mengirim"
    orders_status         ||--o{ orders                    : "status"
    orders_tax_status     ||--o{ orders                    : "status pajak"

    orders                ||--o{ order_details             : "berisi"
    products              ||--o{ order_details             : "termasuk di"
    order_details_status  ||--o{ order_details             : "status"
    inventory_transactions||o--o{ order_details            : "alokasi"

    orders                ||--o{ invoices                  : "ditagih via"

    suppliers             ||--o{ purchase_orders           : "dipasok dari"
    employees             ||--o{ purchase_orders           : "dibuat oleh"
    purchase_order_status ||--o{ purchase_orders           : "status"

    purchase_orders       ||--o{ purchase_order_details    : "merinci"
    products              ||--o{ purchase_order_details    : "produk"
    inventory_transactions||o--o{ purchase_order_details   : "inventori"

    products              ||--o{ inventory_transactions    : "dicatat untuk"
    purchase_orders       ||--o{ inventory_transactions    : "dari PO"
    orders                ||--o{ inventory_transactions    : "dari order"
    inventory_transaction_types ||--o{ inventory_transactions : "jenis"

    employees             ||--o{ employee_privileges       : "memiliki"
    privileges            ||--o{ employee_privileges       : "diberikan ke"
```

---

## Daftar Tabel & Fungsi

| Tabel | Jenis | Fungsi |
|-------|-------|--------|
| `customers` | Entitas | Data pelanggan |
| `employees` | Entitas | Data karyawan |
| `suppliers` | Entitas | Data pemasok |
| `shippers` | Entitas | Data perusahaan pengiriman |
| `products` | Master | Katalog produk |
| `orders` | Transaksi | Header pesanan penjualan |
| `order_details` | Transaksi | Baris item tiap pesanan |
| `invoices` | Transaksi | Tagihan per pesanan |
| `purchase_orders` | Transaksi | Header pesanan pembelian ke supplier |
| `purchase_order_details` | Transaksi | Baris item tiap PO |
| `inventory_transactions` | Transaksi | Mutasi stok masuk/keluar |
| `employee_privileges` | Junction | Relasi N:M employee ↔ privilege |
| `privileges` | Lookup | Daftar hak akses |
| `orders_status` | Lookup | Status pesanan penjualan |
| `orders_tax_status` | Lookup | Status pajak pesanan |
| `order_details_status` | Lookup | Status baris item pesanan |
| `purchase_order_status` | Lookup | Status PO |
| `inventory_transaction_types` | Lookup | Jenis mutasi inventori |
| `sales_reports` | Konfigurasi | Definisi laporan penjualan |
| `strings` | Utilitas | Storage string generik |

---

## Relasi Antar Tabel (Foreign Keys)

```
customers ──1:N──► orders
employees ──1:N──► orders
employees ──1:N──► purchase_orders  (created_by)
shippers  ──1:N──► orders

orders ──1:N──► order_details
orders ──1:N──► invoices
orders ──1:N──► inventory_transactions  (customer_order_id)

products ──1:N──► order_details
products ──1:N──► purchase_order_details
products ──1:N──► inventory_transactions

suppliers ──1:N──► purchase_orders
purchase_orders ──1:N──► purchase_order_details
purchase_orders ──1:N──► inventory_transactions

inventory_transactions ──1:1──► purchase_order_details  (inventory_id)
inventory_transactions ──1:1──► order_details            (inventory_id)

employees ──N:M──► privileges  (via employee_privileges)

orders_status            ──1:N──► orders
orders_tax_status        ──1:N──► orders
order_details_status     ──1:N──► order_details
purchase_order_status    ──1:N──► purchase_orders
inventory_transaction_types ──1:N──► inventory_transactions
```

---

## Catatan Khusus

- **`products.supplier_ids`** — bukan FK formal; disimpan sebagai string denormalized (`"4"` atau `"2;6"`). Tidak ada constraint ke tabel `suppliers`.
- **`orders.employee_id`** — ada FK constraint ke `employees.id` (berbeda dari DDL Northwind asli yang kadang tidak menyertakan FK ini).
- **`purchase_orders.approved_by`** dan **`purchase_orders.submitted_by`** — merujuk ke `employees.id` secara logis, tetapi tidak ada FK constraint formal di DDL.
- **`order_details.purchase_order_id`** — disimpan sebagai referensi logis ke `purchase_orders`, tetapi tidak ada FK formal.
- **`sales_reports`** dan **`strings`** — tabel pendukung, tidak berrelasi FK dengan tabel lain.

---

## Urutan CREATE (Dependency Order)

```
1. orders_status
2. orders_tax_status
3. order_details_status
4. purchase_order_status
5. inventory_transaction_types
6. privileges
7. suppliers
8. customers
9. employees
10. shippers
11. products
12. orders
13. order_details
14. invoices
15. purchase_orders
16. purchase_order_details
17. inventory_transactions
18. employee_privileges
19. sales_reports
20. strings
```
