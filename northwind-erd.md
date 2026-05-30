# ERD — Northwind Database (MySQL)

---

## Diagram Relasi

```
┌─────────────────┐        ┌──────────────────────────────────────────────────────┐
│  orders_status  │        │                      suppliers                       │
├─────────────────┤        ├──────────────────────────────────────────────────────┤
│ PK id (tinyint) │        │ PK id              (int)                             │
│    status_name  │        │    company         (varchar 50)                      │
└────────┬────────┘        │    last_name       (varchar 50)                      │
         │ 1               │    first_name      (varchar 50)                      │
         │                 │    email_address   (varchar 50)                      │
         │ memiliki status │    job_title       (varchar 50)                      │
         │                 │    business_phone  (varchar 25)                      │
         ▼ N               │    city            (varchar 50)                      │
┌─────────────────────────────────────────────────────┐    │    country_region   (varchar 50)                      │
│                        orders                       │    └──────────────┬───────────────────────────────────────┘
├─────────────────────────────────────────────────────┤                   │ 1
│ PK id              (int)                            │                   │ memasok (via supplier_ids)
│ FK customer_id     (int)  ──► customers.id          │                   │
│ FK employee_id     (int)  ──► employees.id          │                   │ N
│ FK status_id       (tinyint) ──► orders_status.id   │    ┌──────────────▼───────────────────────────────────────┐
│    order_date      (datetime)                       │    │                      products                        │
│    shipped_date    (datetime)                       │    ├──────────────────────────────────────────────────────┤
│    shipper_id      (int)                            │    │ PK id                      (int)                     │
│    ship_name       (varchar 50)                     │    │    product_code             (varchar 25)              │
│    ship_address    (longtext)                       │    │    product_name             (varchar 50)              │
│    ship_city       (varchar 50)                     │    │    description              (longtext)                │
│    ship_country_region (varchar 50)                 │    │    standard_cost            (decimal 19,4)            │
│    shipping_fee    (decimal 19,4)                   │    │    list_price               (decimal 19,4)            │
│    taxes           (decimal 19,4)                   │    │    reorder_level            (int)                     │
│    payment_type    (varchar 50)                     │    │    target_level             (int)                     │
│    paid_date       (datetime)                       │    │    quantity_per_unit        (varchar 50)              │
│    tax_rate        (double)                         │    │    discontinued             (tinyint 1)               │
│    tax_status_id   (tinyint)                        │    │    minimum_reorder_quantity (int)                     │
└──────────────────────┬──────────────────────────────┘    │    category                 (varchar 50)              │
         1             │                                    │    supplier_ids             (longtext)  ◄─────────────┘
                       │ berisi                             └──────────────┬───────────────────────────────────────┘
         N             │                                                   │ 1
                       ▼                                                   │ termuat di
┌─────────────────────────────────────────────────────┐                   │
│                    order_details                     │    N              │
├─────────────────────────────────────────────────────┤ ◄─────────────────┘
│ PK id                  (int)                        │
│ FK order_id            (int)  ──► orders.id         │
│ FK product_id          (int)  ──► products.id       │
│ FK status_id           (int)  ──► order_details_status.id
│    quantity            (decimal 18,4)               │
│    unit_price          (decimal 19,4)               │
│    discount            (double)                     │
│    date_allocated      (datetime)                   │
│    purchase_order_id   (int)                        │
│    inventory_id        (int)                        │
└─────────────────────────────────────────────────────┘
         ▲
         │ memiliki status
         │ N
         │
┌────────┴──────────────────┐
│   order_details_status    │
├───────────────────────────┤
│ PK id          (int)      │
│    status_name (varchar)  │
└───────────────────────────┘


┌──────────────────────────────────────┐    ┌──────────────────────────────────────┐
│             customers                │    │              employees               │
├──────────────────────────────────────┤    ├──────────────────────────────────────┤
│ PK id              (int)             │    │ PK id              (int)             │
│    company         (varchar 50)      │    │    last_name       (varchar 50)      │
│    last_name       (varchar 50)      │    │    first_name      (varchar 50)      │
│    first_name      (varchar 50)      │    │    job_title       (varchar 50)      │
│    email_address   (varchar 50)      │    │    email_address   (varchar 50)      │
│    job_title       (varchar 50)      │    │    business_phone  (varchar 25)      │
│    business_phone  (varchar 25)      │    └──────────────────────┬───────────────┘
│    city            (varchar 50)      │                           │ 1
│    country_region  (varchar 50)      │                           │ memproses
└──────────────────────┬───────────────┘                           ▼ N
                       │ 1                              ┌──────────────────────┐
                       │ menempatkan                    │        orders        │
                       ▼ N                              │   (lihat di atas)    │
              ┌──────────────────────┐                  └──────────────────────┘
              │        orders        │
              │   (lihat di atas)    │
              └──────────────────────┘
```

---

## Tabel Entitas

### `orders_status`

| Kolom | Tipe | Constraint | Keterangan |
|-------|------|-----------|-----------|
| `id` | `tinyint(4)` | `PK` | |
| `status_name` | `varchar(50)` | `NOT NULL` | |

**Data:** `0=New` · `1=Invoiced` · `2=Shipped` · `3=Closed`

---

### `order_details_status`

| Kolom | Tipe | Constraint | Keterangan |
|-------|------|-----------|-----------|
| `id` | `int(11)` | `PK` | |
| `status_name` | `varchar(50)` | `NOT NULL` | |

**Data:** `0=None` · `1=Allocated` · `2=Invoiced` · `3=Shipped` · `4=On Order` · `5=No Stock`

---

### `suppliers`

| Kolom | Tipe | Constraint | Keterangan |
|-------|------|-----------|-----------|
| `id` | `int(11)` | `PK AUTO_INCREMENT` | |
| `company` | `varchar(50)` | | Nama perusahaan |
| `last_name` | `varchar(50)` | | |
| `first_name` | `varchar(50)` | | |
| `email_address` | `varchar(50)` | | |
| `job_title` | `varchar(50)` | | |
| `business_phone` | `varchar(25)` | | |
| `home_phone` | `varchar(25)` | | |
| `mobile_phone` | `varchar(25)` | | |
| `fax_number` | `varchar(25)` | | |
| `address` | `longtext` | | |
| `city` | `varchar(50)` | `INDEX` | |
| `state_province` | `varchar(50)` | `INDEX` | |
| `zip_postal_code` | `varchar(15)` | `INDEX` | |
| `country_region` | `varchar(50)` | | |
| `web_page` | `longtext` | | |
| `notes` | `longtext` | | |
| `attachments` | `longblob` | | |

---

### `customers`

| Kolom | Tipe | Constraint | Keterangan |
|-------|------|-----------|-----------|
| `id` | `int(11)` | `PK AUTO_INCREMENT` | |
| `company` | `varchar(50)` | `INDEX` | Contoh: `Company A` |
| `last_name` | `varchar(50)` | `INDEX` | |
| `first_name` | `varchar(50)` | `INDEX` | |
| `email_address` | `varchar(50)` | | |
| `job_title` | `varchar(50)` | | |
| `business_phone` | `varchar(25)` | | |
| `home_phone` | `varchar(25)` | | |
| `mobile_phone` | `varchar(25)` | | |
| `fax_number` | `varchar(25)` | | |
| `address` | `longtext` | | |
| `city` | `varchar(50)` | `INDEX` | |
| `state_province` | `varchar(50)` | `INDEX` | |
| `zip_postal_code` | `varchar(15)` | `INDEX` | |
| `country_region` | `varchar(50)` | | |
| `web_page` | `longtext` | | |
| `notes` | `longtext` | | |
| `attachments` | `longblob` | | |

---

### `employees`

| Kolom | Tipe | Constraint | Keterangan |
|-------|------|-----------|-----------|
| `id` | `int(11)` | `PK AUTO_INCREMENT` | |
| `last_name` | `varchar(50)` | | |
| `first_name` | `varchar(50)` | | |
| `job_title` | `varchar(50)` | | |
| `email_address` | `varchar(50)` | | |
| `business_phone` | `varchar(25)` | | |

---

### `products`

| Kolom | Tipe | Constraint | Keterangan |
|-------|------|-----------|-----------|
| `id` | `int(11)` | `PK AUTO_INCREMENT` | |
| `product_code` | `varchar(25)` | `INDEX` | Contoh: `NWTB-1` |
| `product_name` | `varchar(50)` | | Contoh: `Northwind Traders Chai` |
| `description` | `longtext` | | |
| `standard_cost` | `decimal(19,4)` | `DEFAULT 0` | Harga beli |
| `list_price` | `decimal(19,4)` | `NOT NULL DEFAULT 0` | Harga jual |
| `reorder_level` | `int(11)` | | Ambang batas reorder |
| `target_level` | `int(11)` | | Target stok |
| `quantity_per_unit` | `varchar(50)` | | Contoh: `10 boxes x 20 bags` |
| `discontinued` | `tinyint(1)` | `NOT NULL DEFAULT 0` | `0=aktif`, `1=dihentikan` |
| `minimum_reorder_quantity` | `int(11)` | | |
| `category` | `varchar(50)` | | Contoh: `Beverages` |
| `supplier_ids` | `longtext` | | Format: `"4"` atau `"2;6"` (bukan FK formal) |
| `attachments` | `longblob` | | |

---

### `orders`

| Kolom | Tipe | Constraint | Keterangan |
|-------|------|-----------|-----------|
| `id` | `int(11)` | `PK AUTO_INCREMENT` | |
| `customer_id` | `int(11)` | `FK → customers.id` `INDEX` | |
| `employee_id` | `int(11)` | `INDEX` | Referensi ke `employees.id` (tidak ada constraint eksplisit) |
| `order_date` | `datetime` | | |
| `shipped_date` | `datetime` | | |
| `shipper_id` | `int(11)` | `INDEX` | |
| `ship_name` | `varchar(50)` | | |
| `ship_address` | `longtext` | | |
| `ship_city` | `varchar(50)` | | |
| `ship_state_province` | `varchar(50)` | | |
| `ship_zip_postal_code` | `varchar(50)` | `INDEX` | |
| `ship_country_region` | `varchar(50)` | | |
| `shipping_fee` | `decimal(19,4)` | `DEFAULT 0` | |
| `taxes` | `decimal(19,4)` | `DEFAULT 0` | |
| `payment_type` | `varchar(50)` | | |
| `paid_date` | `datetime` | | |
| `notes` | `longtext` | | |
| `tax_rate` | `double` | `DEFAULT 0` | |
| `tax_status_id` | `tinyint(4)` | `INDEX` | |
| `status_id` | `tinyint(4)` | `FK → orders_status.id` `INDEX` | `DEFAULT 0` |

---

### `order_details`

| Kolom | Tipe | Constraint | Keterangan |
|-------|------|-----------|-----------|
| `id` | `int(11)` | `PK AUTO_INCREMENT` | |
| `order_id` | `int(11)` | `FK → orders.id` `NOT NULL` | |
| `product_id` | `int(11)` | `FK → products.id` `INDEX` | |
| `quantity` | `decimal(18,4)` | `NOT NULL DEFAULT 0` | |
| `unit_price` | `decimal(19,4)` | `DEFAULT 0` | |
| `discount` | `double` | `NOT NULL DEFAULT 0` | Nilai `0.0`–`1.0` |
| `status_id` | `int(11)` | `FK → order_details_status.id` | |
| `date_allocated` | `datetime` | | |
| `purchase_order_id` | `int(11)` | `INDEX` | |
| `inventory_id` | `int(11)` | `INDEX` | |

---

## Ringkasan Relasi

| Dari | Ke | Kardinalitas | Via | Tipe FK |
|------|----|-------------|-----|---------|
| `customers` | `orders` | 1 → N | `orders.customer_id` | CONSTRAINT |
| `orders_status` | `orders` | 1 → N | `orders.status_id` | CONSTRAINT |
| `employees` | `orders` | 1 → N | `orders.employee_id` | Tidak ada constraint (logis) |
| `orders` | `order_details` | 1 → N | `order_details.order_id` | CONSTRAINT |
| `products` | `order_details` | 1 → N | `order_details.product_id` | CONSTRAINT |
| `order_details_status` | `order_details` | 1 → N | `order_details.status_id` | CONSTRAINT |
| `suppliers` | `products` | N ↔ N | `products.supplier_ids` (string) | **Tidak ada FK** |

---

## Urutan CREATE TABLE

```
1. orders_status          → tidak ada FK
2. order_details_status   → tidak ada FK
3. suppliers              → tidak ada FK
4. customers              → tidak ada FK
5. employees              → tidak ada FK
6. products               → tidak ada FK
7. orders                 → FK ke customers, orders_status
8. order_details          → FK ke orders, products, order_details_status
```

---

## Catatan Desain

> **`products.supplier_ids`** menyimpan relasi many-to-many ke `suppliers` sebagai string (`"4"` atau `"2;6"`), bukan tabel junction terpisah. Ini memudahkan query sederhana namun mengorbankan integritas referensial — tidak bisa diberi FOREIGN KEY constraint.

> **`orders.employee_id`** secara logis merujuk ke `employees.id` namun tidak memiliki CONSTRAINT FOREIGN KEY eksplisit di DDL Northwind asli.

> **`orders.shipper_id`**, **`order_details.purchase_order_id`**, dan **`order_details.inventory_id`** adalah referensi ke tabel (`shippers`, `purchase_orders`, `inventory`) yang tidak disertakan dalam materi latihan ini.
