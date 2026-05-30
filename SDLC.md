# SDLC — Northwind Multi-Database CRUD

**Versi:** 1.0.0
**Tanggal:** 2026-05-23
**Status:** Active Development

---

## Daftar Isi

1. [Project Charter](#1-project-charter)
2. [Requirements](#2-requirements)
3. [System Design](#3-system-design)
4. [Development Guide](#4-development-guide)
5. [Testing Guide](#5-testing-guide)
6. [Deployment Guide](#6-deployment-guide)
7. [Maintenance & Operations](#7-maintenance--operations)
8. [Change Log](#8-change-log)

---

## 1. Project Charter

### 1.1 Latar Belakang

Project ini adalah materi pelatihan untuk memahami perbedaan implementasi operasi CRUD (Create, Read, Update, Delete) pada tiga jenis database yang berbeda paradigmanya: **relasional (MySQL/MariaDB)**, **dokumen (MongoDB)**, dan **search engine (Elasticsearch)**. Dataset yang digunakan adalah **Northwind** — dataset standar industri yang merepresentasikan sistem informasi bisnis ritel/distribusi.

### 1.2 Tujuan

| # | Tujuan | Ukuran Keberhasilan |
|---|--------|---------------------|
| 1 | Peserta memahami perbedaan cara kerja CRUD di MySQL vs MongoDB | Bisa menjelaskan perbedaan query dan struktur data |
| 2 | Peserta mampu menggunakan Claude (AI) untuk query database via MCP | Berhasil menjalankan query melalui chat tanpa menulis kode manual |
| 3 | Peserta memahami arsitektur Repository Pattern di Go | Bisa menambahkan repository baru untuk database lain |
| 4 | Peserta memahami desain ERD Northwind | Bisa menjawab pertanyaan tentang relasi antar tabel |

### 1.3 Scope

**Dalam scope:**
- CRUD pada tabel `products` di MySQL (database `northwind`)
- CRUD pada collection `products` di MongoDB (database `northwind`)
- Query interaktif via Claude MCP ke MySQL, MongoDB, dan Elasticsearch
- ERD dan dokumentasi skema Northwind

**Di luar scope:**
- Autentikasi & otorisasi pengguna
- REST API / HTTP endpoint
- Frontend / UI
- Production deployment
- Data pipeline / ETL antar database

### 1.4 Stakeholder

| Peran | Tanggung Jawab |
|-------|----------------|
| Instruktur | Menyiapkan lingkungan, membimbing sesi |
| Peserta | Menjalankan kode, eksplorasi query |
| Claude (AI) | Query database via MCP dalam sesi praktek |

### 1.5 Timeline

| Fase | Durasi | Keterangan |
|------|--------|-----------|
| Setup lingkungan | 30 menit | Install tools, verifikasi koneksi |
| Pengenalan ERD & Skema | 45 menit | Memahami struktur Northwind |
| Demo CRUD Go | 30 menit | Jalankan `products-crud`, baca kode |
| Praktek MCP + Claude | 60 menit | Query interaktif, eksplorasi data |
| Diskusi & Evaluasi | 30 menit | Perbandingan, Q&A |

---

## 2. Requirements

### 2.1 Functional Requirements

#### FR-01: CRUD MySQL

| ID | Requirement |
|----|-------------|
| FR-01-1 | Sistem dapat menyimpan produk baru ke tabel `products` MySQL |
| FR-01-2 | Sistem dapat membaca satu produk berdasarkan `id` integer |
| FR-01-3 | Sistem dapat membaca semua produk dengan filter `discontinued` |
| FR-01-4 | Sistem dapat memperbarui semua field produk berdasarkan `id` |
| FR-01-5 | Sistem dapat menghapus produk berdasarkan `id`, return error jika tidak ditemukan |

#### FR-02: CRUD MongoDB

| ID | Requirement |
|----|-------------|
| FR-02-1 | Sistem dapat menyimpan produk baru ke collection `products` MongoDB |
| FR-02-2 | Sistem dapat membaca satu produk berdasarkan `ObjectID` hex string |
| FR-02-3 | Sistem dapat membaca semua produk dengan filter `discontinued` |
| FR-02-4 | Sistem dapat mencari produk berdasarkan `category` |
| FR-02-5 | Sistem dapat memperbarui produk berdasarkan `ObjectID` |
| FR-02-6 | Sistem dapat menghapus produk berdasarkan `ObjectID` |

#### FR-03: MCP Server

| ID | Requirement |
|----|-------------|
| FR-03-1 | Claude dapat terhubung ke MySQL `northwind` via `mysql-store` |
| FR-03-2 | Claude dapat terhubung ke MySQL `db_products` via `mysql-products` |
| FR-03-3 | Claude dapat terhubung ke MongoDB `northwind` via `mongodb-store` |
| FR-03-4 | Claude dapat terhubung ke Elasticsearch via `elasticsearch-products` |
| FR-03-5 | MCP server mengizinkan operasi INSERT, UPDATE, DELETE |

### 2.2 Non-Functional Requirements

| ID | Kategori | Requirement |
|----|----------|-------------|
| NFR-01 | Performa | Query operasi CRUD selesai dalam < 2 detik pada kondisi normal |
| NFR-02 | Koneksi | Timeout koneksi database maksimal 10 detik |
| NFR-03 | Pool | MySQL max 10 koneksi aktif, 5 idle |
| NFR-04 | Keamanan | Credential database tidak dikodekan dalam version-controlled file (training exception: root tanpa password hanya untuk lokal) |
| NFR-05 | Kompatibilitas | Berjalan di Go 1.24+, Windows 11 |
| NFR-06 | Keterbacaan | Kode mengikuti konvensi Go standar (`gofmt`) |

### 2.3 Constraint

- Database MySQL harus sudah berjalan sebelum aplikasi dijalankan
- MongoDB remote `172.29.88.203` harus dapat dijangkau dari jaringan lokal
- Node.js 18+ harus terinstall untuk menjalankan MCP server
- MCP hanya berjalan dalam konteks VS Code dengan extension Claude

---

## 3. System Design

### 3.1 Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────────┐
│                        Developer / User                      │
└───────────────┬─────────────────────────┬───────────────────┘
                │ go run .                │ chat prompt
                ▼                         ▼
┌──────────────────────┐    ┌─────────────────────────────────┐
│   products-crud      │    │         Claude Code (VS Code)   │
│   (Go CLI App)       │    │                                 │
│                      │    │  ┌────────────────────────────┐ │
│  main.go             │    │  │      MCP Client            │ │
│  ├─ config/          │    │  └──────────┬─────────────────┘ │
│  │  └─ config.go     │    └─────────────┼───────────────────┘
│  ├─ model/           │                  │ stdio
│  │  └─ product.go    │    ┌─────────────▼───────────────────┐
│  └─ repository/      │    │         MCP Servers             │
│     ├─ mysql_repo.go │    │  ┌─────────────────────────┐   │
│     └─ mongo_repo.go │    │  │ mysql-store (npx)        │   │
└──────┬───────┬───────┘    │  │ mysql-products (npx)     │   │
       │       │            │  │ mongodb-store             │   │
       │       │            │  │ mongodb-products          │   │
       │       │            │  │ elasticsearch-products    │   │
       │       │            │  └──────────────────────────┘   │
       │       │            └────┬──────┬──────────┬──────────┘
       │       │                 │      │          │
       ▼       ▼                 ▼      ▼          ▼
┌──────────┐ ┌────────┐  ┌──────────┐ ┌────────┐ ┌───────────────┐
│  MySQL   │ │MongoDB │  │  MySQL   │ │MongoDB │ │Elasticsearch  │
│127.0.0.1 │ │172.29..│  │127.0.0.1 │ │172.29..│ │172.29.88.203  │
│  :3306   │ │ :27017 │  │  :3306   │ │ :27017 │ │    :9200      │
│northwind │ │northwin│  │northwind │ │northwin│ │               │
└──────────┘ └────────┘  └──────────┘ └────────┘ └───────────────┘
```

### 3.2 Layer Architecture (Go App)

```
┌─────────────────────────┐
│      main.go            │  ← Orchestration layer
│  (demoMySQL, demoMongo) │    menginisialisasi dan menjalankan demo
└────────────┬────────────┘
             │ memanggil
┌────────────▼────────────┐
│      repository/        │  ← Data access layer
│  MySQLProductRepo       │    encapsulates semua SQL/driver calls
│  MongoProductRepo       │    tidak ada business logic di sini
└────────────┬────────────┘
             │ menggunakan
┌────────────▼────────────┐
│      model/             │  ← Domain model
│  Product (struct)       │    shared antara MySQL dan MongoDB
│  tag: bson + json       │    satu struct, dua database
└─────────────────────────┘
             │
┌────────────▼────────────┐
│      config/            │  ← Infrastructure layer
│  NewMySQL() *sql.DB     │    koneksi dan konfigurasi
│  NewMongo() *mongo.Coll │    hanya dipanggil sekali di main
└─────────────────────────┘
```

### 3.3 Data Model

#### Struct `Product` (shared model)

```go
type Product struct {
    ID                     primitive.ObjectID  // MongoDB _id (omitempty)
    MySQLID                int                 // MySQL id (bson:"-", tidak ke Mongo)
    ProductCode            string
    ProductName            string
    Description            string
    StandardCost           float64
    ListPrice              float64
    ReorderLevel           int
    TargetLevel            int
    QuantityPerUnit        string
    Discontinued           bool                // MySQL: tinyint(0/1), Mongo: bool
    MinimumReorderQuantity int
    Category               string
    SupplierIDs            string              // Format: "1" atau "2;6" (bukan FK)
}
```

#### Mapping Tipe Data

| Field | MySQL Type | MongoDB Type | Catatan |
|-------|-----------|--------------|---------|
| `id` / `_id` | `INT AUTO_INCREMENT` | `ObjectID` | Berbeda per database |
| `discontinued` | `TINYINT(1)` (0/1) | `Boolean` | Harus di-cast saat scan MySQL |
| `supplier_ids` | `LONGTEXT` | `string` | Relasi M:N via string, bukan FK |
| `standard_cost` | `DECIMAL(19,4)` | `float64` | Presisi berbeda |
| `list_price` | `DECIMAL(19,4)` | `float64` | Presisi berbeda |

### 3.4 Database Schema — Northwind (Ringkasan)

Relasi utama:

```
customers ──1:N──► orders ──1:N──► order_details ◄──N:1── products ◄──(string)── suppliers
                     ▲                    ▲
              orders_status    order_details_status
employees ──(logis)──► orders
```

Detail lengkap: lihat [northwind-erd.md](northwind-erd.md)

### 3.5 MCP Server Configuration

File: [.vscode/mcp.json](.vscode/mcp.json)

| Server Name | Transport | Command | Database |
|-------------|-----------|---------|----------|
| `mysql-store` | stdio | `npx @benborla29/mcp-server-mysql` | MySQL `northwind` lokal |
| `mysql-products` | stdio | `npx @benborla29/mcp-server-mysql` | MySQL `northwind` lokal |
| `mongodb-store` | stdio | `mongodb-mcp-server` | MongoDB `northwind` remote |
| `mongodb-products` | stdio | `mongodb-mcp-server` | MongoDB `northwind` remote |
| `elasticsearch-products` | stdio | `npx @elastic/mcp-server-elasticsearch` | ES remote |

---

## 4. Development Guide

### 4.1 Prerequisites

| Tool | Versi Minimum | Cara Verifikasi |
|------|--------------|-----------------|
| Go | 1.24 | `go version` |
| Node.js | 18.x | `node --version` |
| npm | 9.x | `npm --version` |
| MariaDB / MySQL | 11.x / 8.x | `Get-Service -Name "MariaDB*"` |
| mongodb-mcp-server | latest | `mongodb-mcp-server --version` |
| VS Code | latest | — |
| Claude Code extension | latest | — |

### 4.2 Setup Lingkungan

#### Clone / Buka Project

```powershell
cd d:\Apps\Go\src\databases
code .
```

#### Install MCP Server (jika belum)

```powershell
npm install -g mongodb-mcp-server
```

Package MySQL MCP (`@benborla29/mcp-server-mysql`) dan Elasticsearch MCP (`@elastic/mcp-server-elasticsearch`) diinstall otomatis via `npx` saat pertama digunakan.

#### Verifikasi Koneksi Database

```powershell
# MariaDB
Get-Service -Name "MariaDB*"
& "C:\Program Files\MariaDB 11.5\bin\mysql.exe" -u root -h 127.0.0.1 -P 3306 -e "SHOW DATABASES;"

# MongoDB remote
Test-NetConnection -ComputerName 172.29.88.203 -Port 27017

# Elasticsearch remote
Test-NetConnection -ComputerName 172.29.88.203 -Port 9200
```

### 4.3 Struktur Package Go

```
products-crud/
├── main.go           # Entry point, demo orchestration
├── go.mod            # Module: products-crud, Go 1.24
├── go.sum
├── config/
│   └── config.go     # Koneksi DB — hanya constants dan fungsi New*()
├── model/
│   └── product.go    # Struct Product dengan BSON + JSON tags
└── repository/
    ├── mysql_repo.go  # MySQLProductRepo: Create, GetByID, GetAll, Update, Delete
    └── mongo_repo.go  # MongoProductRepo: Create, GetByID, GetAll, GetByCategory, Update, Delete
```

### 4.4 Coding Standards

#### Konvensi Penamaan

- Package: lowercase, satu kata (`config`, `model`, `repository`)
- Struct: PascalCase (`MySQLProductRepo`, `MongoProductRepo`)
- Method: PascalCase untuk exported, camelCase untuk internal
- Error wrapping: `fmt.Errorf("context: %w", err)`

#### Repository Pattern

Setiap repository harus mengimplementasikan operasi standar:

```go
Create(p *model.Product) (<id>, error)
GetByID(id <type>) (*model.Product, error)
GetAll(onlyActive bool) ([]model.Product, error)
Update(id <type>, p *model.Product) error
Delete(id <type>) error
```

#### Context & Timeout

Semua operasi MongoDB harus menggunakan context dengan timeout:

```go
func ctx() (context.Context, context.CancelFunc) {
    return context.WithTimeout(context.Background(), 10*time.Second)
}
// Selalu: c, cancel := ctx(); defer cancel()
```

#### Error Handling

- Gunakan `log.Fatalf` di `main.go` untuk demo (acceptable untuk CLI sederhana)
- Gunakan `fmt.Errorf("prefix: %w", err)` di repository untuk wrapping
- Cek `sql.ErrNoRows` dan `mongo.ErrNoDocuments` secara eksplisit

### 4.5 Workflow Development

```
1. Buat branch fitur (jika pakai git)
       git checkout -b feature/nama-fitur

2. Edit kode

3. Format kode
       cd products-crud && go fmt ./...

4. Vet kode
       go vet ./...

5. Jalankan
       go run .

6. Commit
       git add -p
       git commit -m "feat: deskripsi singkat"
```

### 4.6 Menambah Repository Database Baru

Untuk menambah database baru (misal: PostgreSQL):

1. Tambah dependency di `go.mod`:
   ```
   go get github.com/lib/pq
   ```

2. Tambah koneksi di `config/config.go`:
   ```go
   func NewPostgres() *sql.DB { ... }
   ```

3. Buat file `repository/postgres_repo.go` dengan struct `PostgresProductRepo`

4. Implementasikan method CRUD sesuai pola yang sama dengan `mysql_repo.go`

5. Inisialisasi dan panggil di `main.go`

---

## 5. Testing Guide

### 5.1 Strategi Testing

| Level | Tipe | Tools | Target |
|-------|------|-------|--------|
| Unit | Fungsi isolasi | `testing` stdlib | Repository methods |
| Integration | Koneksi nyata | `testing` + DB real | End-to-end CRUD |
| Manual | Eksplorasi | Claude MCP | Query interaktif |

> **Catatan:** Project ini adalah materi pelatihan — fokus utama adalah *demonstrasi*, bukan production quality. Automated test bersifat opsional namun direkomendasikan untuk latihan.

### 5.2 Manual Testing — Aplikasi Go

Jalankan aplikasi dan verifikasi output:

```powershell
cd products-crud
go run .
```

**Expected output MySQL:**
```
[MySQL] terhubung ke northwind
[CREATE] produk baru id=<N>
[READ satu]
  product_code  : NWTGO-99
  product_name  : Northwind Traders Go Tea
  ...
[READ semua aktif] total <N> produk
[UPDATE] product_name='Northwind Traders Go Tea — UPDATED'  list_price=13.50
[DELETE] produk id=<N> berhasil dihapus
```

**Expected output MongoDB:**
```
[MongoDB] terhubung ke northwind.products
[CREATE] produk baru _id=<ObjectID>
[READ satu] ...
[READ semua aktif] total <N> produk
[READ by category='Beverages'] total <N> produk
[UPDATE] ...
[DELETE] produk _id=<ObjectID> berhasil dihapus
```

### 5.3 Manual Testing — MCP via Claude

Buka Claude Code di VS Code, gunakan prompt berikut:

#### Verifikasi Koneksi

```
Gunakan mysql-store, tampilkan semua tabel di database northwind
```
Expected: daftar tabel `customers, employees, order_details, ...`

```
Gunakan mongodb-store, tampilkan semua collection di database northwind
```
Expected: daftar collection termasuk `products`

#### Test CRUD via MCP

```
Gunakan mysql-store, tampilkan 5 produk termahal dari tabel products
```

```
Gunakan mongodb-store, hitung total produk per category di collection products
```

```
Gunakan mysql-store, tampilkan pesanan (orders) bulan terakhir beserta nama customer
```

### 5.4 Test Cases — Unit Test (Opsional)

Jika ingin menambah unit test, buat file `repository/mysql_repo_test.go`:

```go
package repository_test

import (
    "testing"
    "products-crud/config"
    "products-crud/model"
    "products-crud/repository"
)

func TestMySQLCreate(t *testing.T) {
    db := config.NewMySQL()
    defer db.Close()

    repo := repository.NewMySQLProductRepo(db)
    p := &model.Product{
        ProductCode: "TEST-001",
        ProductName: "Test Product",
        ListPrice:   10.0,
    }

    id, err := repo.Create(p)
    if err != nil {
        t.Fatalf("Create gagal: %v", err)
    }

    // cleanup
    defer repo.Delete(int(id))

    got, err := repo.GetByID(int(id))
    if err != nil {
        t.Fatalf("GetByID gagal: %v", err)
    }
    if got.ProductCode != p.ProductCode {
        t.Errorf("ProductCode mismatch: got %s, want %s", got.ProductCode, p.ProductCode)
    }
}
```

Jalankan:
```powershell
cd products-crud
go test ./repository/... -v
```

### 5.5 Checklist Testing

Sebelum sesi pelatihan dimulai, verifikasi:

- [ ] `go run .` berhasil tanpa error
- [ ] MySQL `northwind` memiliki data (tabel `products` tidak kosong)
- [ ] MongoDB remote `172.29.88.203:27017` dapat dijangkau
- [ ] MCP `mysql-store` berhasil diaktifkan di Claude
- [ ] MCP `mongodb-store` berhasil diaktifkan di Claude
- [ ] Query SELECT via MCP mengembalikan data yang benar
- [ ] INSERT/UPDATE/DELETE via MCP berjalan (jika diperagakan)

---

## 6. Deployment Guide

### 6.1 Environment

| Environment | Keterangan | Status |
|-------------|-----------|--------|
| Local Dev | Mesin instruktur/peserta | **Active** |
| Staging | — | Tidak ada |
| Production | — | Tidak ada (training project) |

### 6.2 Setup Database Lokal

#### MariaDB / MySQL

```powershell
# 1. Pastikan service aktif
Start-Service -Name "MariaDB"

# 2. Test koneksi
& "C:\Program Files\MariaDB 11.5\bin\mysql.exe" -u root -h 127.0.0.1 -P 3306 -e "SHOW DATABASES;"

# 3. Import schema Northwind (jika belum ada)
# Download: https://github.com/jpwhite3/northwind-SQLite3 (atau versi MySQL)
& "C:\Program Files\MariaDB 11.5\bin\mysql.exe" -u root -h 127.0.0.1 < northwind.sql
```

Verifikasi tabel yang dibutuhkan tersedia:
```sql
USE northwind;
SHOW TABLES;
-- Harus ada: customers, employees, order_details, order_details_status,
--            orders, orders_status, products, suppliers
```

#### MongoDB (Remote)

MongoDB hanya tersedia di server remote `172.29.88.203`. Tidak perlu setup lokal.

Verifikasi koneksi:
```powershell
Test-NetConnection -ComputerName 172.29.88.203 -Port 27017
# TcpTestSucceeded harus True
```

#### Elasticsearch (Remote)

Elasticsearch tersedia di `172.29.88.203:9200` dengan credentials `elastic:elastic`.

Verifikasi:
```powershell
Invoke-WebRequest -Uri "https://172.29.88.203:9200" `
    -Credential (New-Object PSCredential("elastic", (ConvertTo-SecureString "elastic" -AsPlainText -Force))) `
    -UseBasicParsing | Select-Object -ExpandProperty Content
```

### 6.3 Setup MCP Server

```powershell
# Install Node.js 18+ (jika belum)
winget install OpenJS.NodeJS.LTS

# Install MongoDB MCP
npm install -g mongodb-mcp-server

# Verifikasi
mongodb-mcp-server --version
node --version    # harus 18+
npm --version
```

Konfigurasi MCP sudah tersedia di [.vscode/mcp.json](.vscode/mcp.json). VS Code + Claude extension akan membacanya otomatis.

Untuk restart MCP server di VS Code:
1. `Ctrl+Shift+P`
2. Ketik `Claude: Restart MCP Servers`

### 6.4 Setup Go App

```powershell
cd products-crud

# Download dependencies
go mod download

# Verifikasi
go vet ./...

# Jalankan
go run .
```

### 6.5 Konfigurasi Environment

Jika perlu mengubah koneksi database, edit konstanta di [products-crud/config/config.go](products-crud/config/config.go):

```go
const (
    MySQLDSN  = "root:PASSWORD@tcp(HOST:3306)/northwind?parseTime=true"
    MongoURI  = "mongodb://HOST:27017"
    MongoDB   = "northwind"
    MongoColl = "products"
)
```

Untuk environment yang lebih aman (non-training), gunakan environment variable:
```go
MySQLDSN = os.Getenv("MYSQL_DSN")
MongoURI = os.Getenv("MONGO_URI")
```

---

## 7. Maintenance & Operations

### 7.1 Monitoring Koneksi Database

```powershell
# Cek port MySQL
netstat -an | findstr "3306"

# Cek port MongoDB remote
Test-NetConnection -ComputerName 172.29.88.203 -Port 27017

# Cek port Elasticsearch remote
Test-NetConnection -ComputerName 172.29.88.203 -Port 9200

# Status service MariaDB
Get-Service -Name "MariaDB*"
```

### 7.2 Troubleshooting

#### Aplikasi Go — Error "mysql ping: ..."

**Gejala:** `log.Fatalf("mysql ping: %v", err)` saat `go run .`

**Penyebab:** MariaDB tidak berjalan.

**Solusi:**
```powershell
Start-Service -Name "MariaDB"
# Tunggu 3-5 detik, lalu coba lagi
go run .
```

#### Aplikasi Go — Error "mongo ping: ..."

**Gejala:** Timeout saat koneksi ke MongoDB remote.

**Penyebab:** Server `172.29.88.203` tidak dapat dijangkau (VPN/jaringan).

**Solusi:**
```powershell
Test-NetConnection -ComputerName 172.29.88.203 -Port 27017
# Jika gagal, cek koneksi jaringan/VPN
```

#### MCP — Server tidak muncul di Claude

**Penyebab:** File `.vscode/mcp.json` tidak terbaca atau JSON invalid.

**Solusi:**
1. Pastikan project dibuka sebagai **folder** (bukan file tunggal) di VS Code
2. Validasi JSON di `.vscode/mcp.json` (tidak ada trailing comma)
3. Restart VS Code sepenuhnya
4. `Ctrl+Shift+P` → `Claude: Restart MCP Servers`

#### MCP — Error `@benborla29/mcp-server-mysql` gagal

**Penyebab:** `npx` tidak bisa mengunduh package (offline) atau Node.js tidak di PATH.

**Solusi:**
```powershell
# Pre-install manual
npm install -g @benborla29/mcp-server-mysql

# Ubah mcp.json — ganti "command": "npx" dan "args" menjadi:
"command": "mcp-server-mysql"
# (hapus "args")
```

#### MCP — Error Elasticsearch SSL

**Gejala:** Error certificate saat connect ke `https://172.29.88.203:9200`.

**Solusi:** Pastikan konfigurasi `mcp.json` menggunakan `https://` dan credentials yang benar (`elastic:elastic`).

### 7.3 Pengelolaan Data Test

Data yang dibuat oleh `go run .` (produk dengan `product_code = "NWTGO-99"`) akan dihapus otomatis di akhir setiap run karena demo mengeksekusi DELETE setelah UPDATE. Tidak ada data residual.

Jika terjadi crash sebelum DELETE, hapus manual:

```sql
-- MySQL
DELETE FROM products WHERE product_code = 'NWTGO-99';
```

```javascript
// MongoDB (via Claude MCP)
// Gunakan mongodb-store: hapus dokumen dengan product_code = "NWTGO-99"
```

### 7.4 Update Dependencies

```powershell
cd products-crud

# Update semua dependency ke versi terbaru yang kompatibel
go get -u ./...

# Update go.sum
go mod tidy

# Verifikasi
go vet ./...
go run .
```

### 7.5 Menambah MCP Server Baru

Edit `.vscode/mcp.json`, tambahkan entri baru di `"servers"`:

```json
"nama-server-baru": {
  "type": "stdio",
  "command": "npx",
  "args": ["-y", "@nama/mcp-package"],
  "env": {
    "HOST": "alamat-server",
    "PORT": "5432",
    "DB": "nama_database"
  }
}
```

Restart MCP server di VS Code setelah perubahan.

---

## 8. Change Log

| Versi | Tanggal | Perubahan |
|-------|---------|-----------|
| 1.0.0 | 2026-05-23 | Versi awal — CRUD MySQL & MongoDB, 5 MCP server, ERD Northwind |

---

*Dokumentasi ini dibuat sesuai standar SDLC untuk keperluan pelatihan internal.*
*Update dokumentasi ini setiap kali ada perubahan signifikan pada arsitektur, requirement, atau environment.*
