# 💻 Aplikasi Kasir Billiard & F&B

Aplikasi kasir ini dirancang untuk mengelola transaksi permainan billiard dan penjualan F&B dalam satu sistem terpadu.  
Dibangun menggunakan **Electron + React (Vite)** dengan **Redux Toolkit** sebagai pengatur state global, **Tailwind CSS** untuk tampilan antarmuka, dan **Electron POS Printer** untuk mencetak struk otomatis.  
Bagian backend berjalan di atas **Node.js + Express** dengan basis data **SQLite** yang ringan dan efisien.

---

## ⚙️ Tech Stack

| Layer                       | Teknologi                         | Fungsi                                                   |
|-----------------------------|-----------------------------------|----------------------------------------------------------|
| **Frontend (UI)**           | React 18 + Vite                   | Membangun antarmuka yang cepat, modular, dan responsif   |
| **State Management**        | Redux Toolkit                     | Mengelola data sesi, meja, dan pesanan secara real-time  |
| **Styling**                 | Tailwind CSS                      | Menyediakan desain yang bersih, modern, dan konsisten    |
| **UI Library**              | Headless UI, Lucide React         | Menyajikan komponen interaktif seperti modal dan ikon    |
| **Desktop Wrapper**         | Electron                          | Menjalankan aplikasi React dalam format desktop          |
| **Printing**                | electron-pos-printer              | Mencetak struk transaksi secara otomatis                 |
| **Backend**                 | Node.js + Express                 | Menangani REST API dan logika bisnis utama               |
| **Database**                | SQLite                            | Menyimpan data transaksi, pengguna, dan konfigurasi      |
| **Auth & Security**         | JWT, bcryptjs                     | Mengatur autentikasi dan kontrol akses berbasis peran    |

---

## 🚀 Fitur Utama

- 🎮 **Manajemen Meja Billiard**  
  Setiap meja dapat dimulai, dipindahkan, ditambah waktu, dan diakhiri dengan mudah.  
  Sistem menghitung biaya otomatis berdasarkan jenis paket dan durasi permainan.

- 🍔 **Pemesanan F&B**  
  Pesanan dapat dilakukan langsung dari kasir atau meja billiard.  
  Setiap transaksi akan otomatis muncul di **halaman dapur** untuk diproses oleh kasir F&B.

- 💰 **Pembayaran & Cetak Struk**  
  Mendukung pembayaran **tunai** dan **QRIS (coming soon)**.  
  Struk dicetak otomatis menggunakan printer thermal yang terhubung ke aplikasi desktop.

- 📜 **Riwayat Transaksi & Dashboard**  
  Menampilkan laporan transaksi terkini dari kasir billiard dan kasir F&B.  
  Dashboard juga menyajikan data statistik harian, seperti produk terlaris dan pendapatan total.

- 👥 **Multi-Role System**  
  Sistem mendukung berbagai peran: **Admin**, **Kasir Billiard**, dan **Kasir F&B**.  
  Setiap peran memiliki hak akses dan fitur yang disesuaikan.

---

## 🧩 Fitur Tambahan

- 💡 **Open Table Billing**  
  Sistem menghitung harga otomatis berdasarkan durasi sesi yang sedang berlangsung.

- 🕒 **Opsi Harga Sesi**  
  Mendukung konfigurasi harga berbeda untuk **weekday** dan **weekend**, termasuk berbagai **paket bermain**.

- 🔍 **Filter & Pencarian Data**  
  Tersedia fitur filter untuk riwayat sesi, transaksi, reservasi, dan daftar menu F&B.

- 🧾 **Manajemen Billiard (Admin)**  
  Admin dapat mengatur harga sesi, paket, serta melakukan manajemen meja.

- 🍽️ **Manajemen F&B (Admin)**  
  Admin dapat menambah, mengedit, atau menghapus menu, serta mengatur harga.

- 📊 **Laporan Pendapatan (Admin)**  
  Menyediakan laporan pendapatan dengan filter waktu dan tipe transaksi.  
  Dapat diekspor ke **CSV** atau **PDF** untuk kebutuhan laporan keuangan.

- 💵 **Laporan Keuangan (Admin)**  
  Menampilkan arus kas masuk dan keluar dengan opsi filter data dan periode waktu.  
  Dilengkapi fitur ekspor ke **Excel** untuk dokumentasi.

- 👤 **User Management (Admin)**  
  Admin dapat menambah, mengedit, dan menghapus akun pengguna dengan mudah.

- 🔄 **Quick Role Toggle**  
  Fitur pergantian cepat antara **Kasir Billiard** dan **Kasir F&B**, memudahkan perpindahan peran tanpa logout.

---




# 💻 Billiard & F&B POS Application

This project is a **desktop-based cashier system** designed to manage both billiard table sessions and food & beverage (F&B) sales in one integrated platform.  
Built with **Electron + React (Vite)** for the desktop interface, powered by **Redux Toolkit** for state management, **Tailwind CSS** for styling, and **Electron POS Printer** for automated receipt printing.  
The backend runs on **Node.js + Express**, with **SQLite** as a lightweight, file-based database solution.

---

## ⚙️ Tech Stack

| Layer                     | Technology                         | Function                                                   |
|---------------------------|------------------------------------|------------------------------------------------------------|
| **Frontend (UI)**         | React 18 + Vite                    | Builds a fast, modular, and responsive interface           |
| **State Management**      | Redux Toolkit                      | Manages session, table, and order data in real-time        |
| **Styling**               | Tailwind CSS                       | Provides a modern, consistent, and scalable UI             |
| **UI Library**            | Headless UI, Lucide React          | Powers interactive components like modals and icons        |
| **Desktop Wrapper**       | Electron                           | Runs the React app as a cross-platform desktop application |
| **Printing**              | electron-pos-printer               | Enables automatic thermal receipt printing                 |
| **Backend**               | Node.js + Express                  | Handles REST APIs and core business logic                  |
| **Database**              | SQLite                             | Stores user, transaction, and configuration data           |
| **Auth & Security**       | JWT, bcryptjs                      | Manages authentication and role-based access control       |

---

## 🚀 Core Features

- 🎮 **Billiard Table Management**  
  Start, move, extend, or stop a table session effortlessly.  
  The system automatically calculates fees based on selected packages and play duration.

- 🍔 **F&B Ordering System**  
  Orders can be placed directly from the billiard cashier or the main POS counter.  
  Every confirmed transaction automatically appears in the **kitchen order list** for processing.

- 💰 **Payment & Receipt Printing**  
  Supports **cash** and **QRIS** payments (QRIS support coming soon).  
  Generates instant thermal receipts through connected printers using Electron.

- 📜 **Transaction History & Dashboard**  
  Displays real-time transaction logs from both billiard and F&B cashiers.  
  The dashboard highlights daily statistics, revenue insights, and top-selling items.

- 👥 **Multi-Role System**  
  Three user roles — **Admin**, **Billiard Cashier**, and **F&B Cashier** — each with tailored access permissions and workflows.

---

## 🧩 Additional Features

- 💡 **Open Table Billing**  
  Automatically calculates the active table’s billing based on real-time duration.

- 🕒 **Flexible Pricing Options**  
  Supports dynamic pricing for **weekday** and **weekend** rates, including multiple package types.

- 🔍 **Smart Filtering & Search**  
  Provides detailed filters for session history, F&B orders, reservations, and menu management.

- 🧾 **Billiard Management (Admin)**  
  Admins can configure pricing, manage tables, and define available packages.

- 🍽️ **F&B Management (Admin)**  
  Manage menus easily — add, edit, or remove items and set pricing directly in the dashboard.

- 📊 **Revenue Reports (Admin)**  
  Generate detailed revenue reports filtered by date or transaction type.  
  Export reports to **CSV** or **PDF** for bookkeeping and analysis.

- 💵 **Financial Reports (Admin)**  
  View cash inflows and outflows, filter by period, and export data to **Excel** for financial records.

- 👤 **User Management (Admin)**  
  Create, edit, and delete user accounts with complete control over access levels.

- 🔄 **Quick Role Toggle**  
  Instantly switch between **Billiard Cashier** and **F&B Cashier** roles without logging out.

---
