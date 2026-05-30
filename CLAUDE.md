# CLAUDE.md — databases

## Gambaran Project

Project pelatihan **CRUD multi-database** menggunakan Northwind dataset. Terdiri dari dua bagian utama:

1. **`products-crud/`** — aplikasi Go CLI yang mendemonstrasikan CRUD pada dua database sekaligus (MySQL + MongoDB) dengan satu model bersama.
2. **MCP Servers** — koneksi Claude langsung ke database via `.vscode/mcp.json` untuk query interaktif.

---

## Struktur Direktori

```
databases/
├── CLAUDE.md
├── README.md                    # Panduan setup MCP server
├── northwind-erd.md             # ERD lengkap database Northwind
├── .vscode/
│   └── mcp.json                 # Konfigurasi MCP server (MySQL, MongoDB, Elasticsearch)
└── products-crud/               # Aplikasi Go CRUD
    ├── main.go                  # Entry point — demo CRUD MySQL & MongoDB
    ├── go.mod / go.sum
    ├── config/
    │   └── config.go            # Koneksi MySQL (DSN) dan MongoDB (URI)
    ├── model/
    │   └── product.go           # Struct Product bersama (MySQL + MongoDB)
    └── repository/
        ├── mysql_repo.go        # Repository MySQL — CRUD tabel products
        └── mongo_repo.go        # Repository MongoDB — CRUD collection products
```

---

## Database & Koneksi

| Database | Host | Port | DB/Collection |
|----------|------|------|---------------|
| MariaDB 11.5 (lokal) | `127.0.0.1` | `3306` | `northwind` / `db_products` |
| MongoDB (remote) | `172.29.88.203` | `27017` | `northwind.products` |
| Elasticsearch (remote) | `172.29.88.203` | `9200` | — |

**Credential default MySQL:** `root` tanpa password (`root:@tcp(127.0.0.1:3306)/northwind`).

Ubah koneksi di [products-crud/config/config.go](products-crud/config/config.go) jika credential berbeda.

---

## Menjalankan Aplikasi Go

```powershell
cd products-crud
go run .
```

Aplikasi akan:
1. Connect ke MySQL (MariaDB lokal) dan MongoDB (remote)
2. Menjalankan CRUD penuh (Create → Read satu → Read semua → Update → Delete)
3. Menampilkan hasil di terminal

**Prasyarat:** MariaDB harus aktif sebelum menjalankan.

```powershell
# Cek service MariaDB
Get-Service -Name "MariaDB*"

# Jalankan jika belum aktif
Start-Service -Name "MariaDB"
```

---

## MCP Servers (Claude ↔ Database)

Konfigurasi ada di [.vscode/mcp.json](.vscode/mcp.json). Claude dapat langsung query database tanpa kode tambahan.

**Server tersedia:**
- `mysql-store` — MySQL `northwind` (lokal)
- `mysql-products` — MySQL `db_products` (lokal)
- `mongodb-store` — MongoDB `northwind` (remote `172.29.88.203`)
- `mongodb-products` — MongoDB `northwind` (localhost)
- `elasticsearch-products` — Elasticsearch (remote `172.29.88.203`)

**Cara pakai di chat Claude:**
```
Gunakan mysql-store, tampilkan semua tabel di database northwind
Gunakan mongodb-store, tampilkan collections yang ada
```

---

## Model Data — `Product`

Struct bersama untuk MySQL dan MongoDB ([products-crud/model/product.go](products-crud/model/product.go)):

| Field | MySQL Column | MongoDB Field | Tipe |
|-------|-------------|---------------|------|
| `MySQLID` | `id` (auto inc) | — | `int` |
| `ID` | — | `_id` (ObjectID) | `primitive.ObjectID` |
| `ProductCode` | `product_code` | `product_code` | `string` |
| `ProductName` | `product_name` | `product_name` | `string` |
| `ListPrice` | `list_price` | `list_price` | `float64` |
| `Discontinued` | `discontinued` (tinyint) | `discontinued` | `bool` |
| `SupplierIDs` | `supplier_ids` (string `"1"` atau `"2;6"`) | `supplier_ids` | `string` |

---

## Skema Northwind (Ringkasan)

Tabel utama dan relasinya — detail lengkap di [northwind-erd.md](northwind-erd.md).

```
customers ──1:N──► orders ──1:N──► order_details ◄──N:1── products
                     ▲                    ▲
              orders_status    order_details_status
                                          
suppliers ──(string supplier_ids)──► products
employees ──(logis, no FK)──► orders
```

Urutan CREATE: `orders_status` → `order_details_status` → `suppliers` → `customers` → `employees` → `products` → `orders` → `order_details`

---

## Dependencies Go

```
github.com/go-sql-driver/mysql v1.10.0
go.mongodb.org/mongo-driver    v1.17.9
```

---

## Catatan Penting

- **MongoDB lokal tidak aktif** di mesin ini — hanya MongoDB remote `172.29.88.203` yang digunakan untuk MCP. Aplikasi Go `products-crud` connect ke remote MongoDB.
- **`products.supplier_ids`** bukan FK formal — disimpan sebagai string (`"4"` atau `"2;6"`), tidak bisa diberi constraint.
- **`orders.employee_id`** tidak memiliki FOREIGN KEY constraint eksplisit di DDL Northwind asli.
- MCP package MySQL (`@benborla29/mcp-server-mysql`) diunduh otomatis via `npx` saat pertama kali digunakan — butuh koneksi internet.
