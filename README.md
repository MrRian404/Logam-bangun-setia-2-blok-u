```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portal Transparansi & Manajemen Keuangan RT</title>
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <!-- Chart.js CDN -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    /* Custom scrollbar ringan & print styling */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }

    @media print {
      .no-print {
        display: none !important;
      }
      body {
        background: #ffffff !important;
        color: #0f172a !important;
      }
      .print-shadow-none {
        box-shadow: none !important;
        border: 1px solid #e2e8f0 !important;
      }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

  <!-- Toast / Message Box Notification (Pengganti alert) -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- Top Navigation Header -->
  <header class="bg-slate-900 text-white shadow-md sticky top-0 z-40 no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-wrap items-center justify-between py-3.5 gap-3">
        <!-- Brand / Identitas RT -->
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-emerald-600 flex items-center justify-center text-white shadow-inner shrink-0">
            <i class="fa-solid fa-house-chimney-user text-lg"></i>
          </div>
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <h1 id="header-rt-name" class="font-bold text-base sm:text-lg tracking-tight text-white">RT 00 / RW 00</h1>
              <span id="header-kk-badge" class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-500/30">
                0 KK
              </span>
            </div>
            <p id="header-env-name" class="text-xs text-slate-300">Perumahan Logam Bangun Setia 2 — Blok U</p>
          </div>
        </div>

        <!-- Role Indicator & Switcher -->
        <div class="flex items-center gap-2.5 ml-auto">
          <div id="role-badge" class="flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-800 border border-slate-700 text-xs font-medium text-slate-200">
            <span class="w-2 h-2 rounded-full bg-sky-400"></span>
            <span>Mode Warga (Baca Saja)</span>
          </div>

          <button id="btn-toggle-role" onclick="handleRoleButtonClick()" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-emerald-600 hover:bg-emerald-500 active:bg-emerald-700 text-white transition shadow-sm cursor-pointer">
            <i class="fa-solid fa-lock"></i>
            <span id="btn-toggle-role-text">Login Pengurus</span>
          </button>
        </div>
      </div>

      <!-- Navigation Tabs -->
      <nav class="flex items-center gap-1 overflow-x-auto pb-2 pt-1 border-t border-slate-800/80 text-xs sm:text-sm" aria-label="Menu Utama">
        <button onclick="switchTab('dashboard')" data-tab="dashboard" class="tab-btn active-tab flex items-center gap-2 px-3.5 py-2 rounded-xl font-medium whitespace-nowrap transition bg-emerald-600 text-white">
          <i class="fa-solid fa-chart-pie"></i>
          <span>Ringkasan Kas</span>
        </button>
        <button onclick="switchTab('kas')" data-tab="kas" class="tab-btn flex items-center gap-2 px-3.5 py-2 rounded-xl font-medium whitespace-nowrap transition text-slate-300 hover:text-white hover:bg-slate-800">
          <i class="fa-solid fa-book-open"></i>
          <span>Buku Kas & Mutasi</span>
        </button>
        <button onclick="switchTab('iuran')" data-tab="iuran" class="tab-btn flex items-center gap-2 px-3.5 py-2 rounded-xl font-medium whitespace-nowrap transition text-slate-300 hover:text-white hover:bg-slate-800">
          <i class="fa-solid fa-users-viewfinder"></i>
          <span>Status Iuran Warga</span>
        </button>
        <button onclick="switchTab('info')" data-tab="info" class="tab-btn flex items-center gap-2 px-3.5 py-2 rounded-xl font-medium whitespace-nowrap transition text-slate-300 hover:text-white hover:bg-slate-800">
          <i class="fa-solid fa-bullhorn"></i>
          <span>Info & Pengurus</span>
        </button>
        <button id="nav-tab-pengaturan" onclick="switchTab('pengaturan')" data-tab="pengaturan" class="tab-btn hidden flex items-center gap-2 px-3.5 py-2 rounded-xl font-medium whitespace-nowrap transition text-amber-300 hover:text-amber-200 hover:bg-slate-800">
          <i class="fa-solid fa-sliders"></i>
          <span>Pengaturan RT</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Admin Banner (Hanya muncul saat Mode Admin aktif) -->
  <div id="admin-banner" class="hidden bg-amber-50 border-b border-amber-200 text-amber-900 no-print">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2.5 flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm">
      <div class="flex items-center gap-2">
        <span class="inline-flex items-center justify-center w-6 h-6 rounded-lg bg-amber-200 text-amber-800">
          <i class="fa-solid fa-user-shield text-xs"></i>
        </span>
        <span><strong>Mode Pengurus RT Aktif:</strong> Anda dapat mencatat mutasi kas, menambah data warga Blok U, memperbarui status iuran, dan mengelola pengaturan RT.</span>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="openResetConfirmModal()" class="px-3 py-1 rounded-lg bg-white border border-amber-300 text-amber-800 hover:bg-amber-100 font-medium text-xs transition cursor-pointer">
          <i class="fa-solid fa-rotate-left mr-1"></i> Kosongkan Semua Data
        </button>
      </div>
    </div>
  </div>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

    <!-- ==================== TAB 1: DASHBOARD RINGKASAN ==================== -->
    <section id="section-dashboard" class="tab-section space-y-6">
      <!-- Info Periode & Iuran -->
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-white p-4 sm:p-5 rounded-2xl border border-slate-200/80 shadow-sm">
        <div>
          <span class="text-xs font-semibold uppercase tracking-wider text-emerald-600">Laporan Transparansi Publik</span>
          <h2 class="text-lg sm:text-xl font-bold text-slate-900 mt-0.5">Ringkasan Keuangan & Iuran Warga</h2>
          <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Iuran wajib bulanan: <strong id="dash-iuran-nominal" class="text-slate-800">Rp 100.000</strong> / KK • Total warga terdaftar: <strong id="dash-total-kk">0 KK</strong></p>
        </div>
        <div class="flex items-center gap-2 no-print">
          <label for="dashboard-month-select" class="text-xs font-medium text-slate-500">Periode:</label>
          <select id="dashboard-month-select" onchange="syncMonthSelection(this.value)" class="px-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs sm:text-sm font-semibold text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500">
            <!-- Diisi otomatis via JS -->
          </select>
        </div>
      </div>

      <!-- 4 Kartu Statistik Utama -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <!-- Saldo Kas Saat Ini -->
        <div class="bg-gradient-to-br from-slate-900 to-slate-800 text-white p-5 rounded-2xl shadow-sm border border-slate-700 flex flex-col justify-between">
          <div class="flex items-center justify-between">
            <span class="text-xs font-medium text-slate-300">Saldo Kas RT Saat Ini</span>
            <div class="w-9 h-9 rounded-xl bg-emerald-500/20 text-emerald-400 flex items-center justify-center">
              <i class="fa-solid fa-wallet"></i>
            </div>
          </div>
          <div class="mt-4">
            <p id="stat-saldo-total" class="text-2xl font-extrabold tracking-tight">Rp 0</p>
            <p class="text-[11px] text-slate-400 mt-1">Akumulasi seluruh kas aktif RT</p>
          </div>
        </div>

        <!-- Pemasukan Bulan Terpilih -->
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80 flex flex-col justify-between">
          <div class="flex items-center justify-between">
            <span class="text-xs font-medium text-slate-500">Pemasukan (<span class="label-selected-month">Bulan Ini</span>)</span>
            <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
              <i class="fa-solid fa-arrow-trend-up"></i>
            </div>
          </div>
          <div class="mt-4">
            <p id="stat-pemasukan-bulan" class="text-2xl font-extrabold text-emerald-600 tracking-tight">Rp 0</p>
            <p id="stat-pemasukan-count" class="text-[11px] text-slate-500 mt-1">0 transaksi masuk</p>
          </div>
        </div>

        <!-- Pengeluaran Bulan Terpilih -->
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80 flex flex-col justify-between">
          <div class="flex items-center justify-between">
            <span class="text-xs font-medium text-slate-500">Pengeluaran (<span class="label-selected-month">Bulan Ini</span>)</span>
            <div class="w-9 h-9 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center">
              <i class="fa-solid fa-arrow-trend-down"></i>
            </div>
          </div>
          <div class="mt-4">
            <p id="stat-pengeluaran-bulan" class="text-2xl font-extrabold text-rose-600 tracking-tight">Rp 0</p>
            <p id="stat-pengeluaran-count" class="text-[11px] text-slate-500 mt-1">0 transaksi keluar</p>
          </div>
        </div>

        <!-- Tingkat Kelunasan Iuran 140 KK -->
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80 flex flex-col justify-between">
          <div class="flex items-center justify-between">
            <span class="text-xs font-medium text-slate-500">Iuran Lunas (<span class="label-selected-month">Bulan Ini</span>)</span>
            <div class="w-9 h-9 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
              <i class="fa-solid fa-user-check"></i>
            </div>
          </div>
          <div class="mt-4">
            <div class="flex items-baseline gap-2">
              <p id="stat-iuran-persen" class="text-2xl font-extrabold text-slate-900 tracking-tight">0%</p>
              <span id="stat-iuran-ratio" class="text-xs font-semibold text-slate-500">(0 / 140 KK)</span>
            </div>
            <div class="w-full bg-slate-100 rounded-full h-2 mt-2 overflow-hidden">
              <div id="stat-iuran-bar" class="bg-emerald-500 h-2 rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- Grafik & Ringkasan Kategori -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Grafik Batang Pemasukan vs Pengeluaran -->
        <div class="lg:col-span-2 bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
          <div class="flex items-center justify-between mb-4">
            <div>
              <h3 class="font-bold text-slate-900 text-base">Arus Kas Bulanan (6 Bulan Terakhir)</h3>
              <p class="text-xs text-slate-500">Perbandingan total pemasukan dan pengeluaran kas RT</p>
            </div>
            <span class="text-xs font-medium px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600">Dalam Rupiah</span>
          </div>
          <div class="relative h-64 sm:h-72 w-full">
            <canvas id="cashflowChart"></canvas>
          </div>
        </div>

        <!-- Grafik Donut Alokasi Pengeluaran -->
        <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col">
          <div class="mb-3">
            <h3 class="font-bold text-slate-900 text-base">Alokasi Pengeluaran</h3>
            <p class="text-xs text-slate-500">Distribusi pos belanja periode <span class="label-selected-month font-medium">terpilih</span></p>
          </div>
          <div class="relative h-52 w-full flex items-center justify-center my-auto">
            <canvas id="expenseCategoryChart"></canvas>
          </div>
          <div id="expense-legend-list" class="mt-3 space-y-1.5 text-xs border-t border-slate-100 pt-3">
            <!-- Diisi otomatis via JS -->
          </div>
        </div>
      </div>

      <!-- Mutasi Terbaru & Pengumuman Singkat -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- 5 Mutasi Terakhir -->
        <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
          <div class="p-5 border-b border-slate-100 flex items-center justify-between">
            <div>
              <h3 class="font-bold text-slate-900 text-base">Mutasi Keuangan Terakhir</h3>
              <p class="text-xs text-slate-500">Catatan transaksi terbaru yang masuk ke buku kas</p>
            </div>
            <button onclick="switchTab('kas')" class="text-xs font-semibold text-emerald-600 hover:text-emerald-700 cursor-pointer">
              Lihat Semua <i class="fa-solid fa-arrow-right ml-1"></i>
            </button>
          </div>
          <div class="divide-y divide-slate-100" id="dashboard-recent-tx">
            <!-- Diisi via JS -->
          </div>
        </div>

        <!-- Pengumuman Terbaru -->
        <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden flex flex-col">
          <div class="p-5 border-b border-slate-100 flex items-center justify-between">
            <div>
              <h3 class="font-bold text-slate-900 text-base">Info Lingkungan Terbaru</h3>
              <p class="text-xs text-slate-500">Pengumuman resmi pengurus RT</p>
            </div>
            <button onclick="switchTab('info')" class="text-xs font-semibold text-emerald-600 hover:text-emerald-700 cursor-pointer">
              Semua Info <i class="fa-solid fa-arrow-right ml-1"></i>
            </button>
          </div>
          <div class="p-4 space-y-3 flex-1" id="dashboard-recent-announcements">
            <!-- Diisi via JS -->
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: BUKU KAS & MUTASI ==================== -->
    <section id="section-kas" class="tab-section hidden space-y-6">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm">
        <div>
          <h2 class="text-lg sm:text-xl font-bold text-slate-900">Buku Kas & Mutasi Keuangan RT</h2>
          <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Catatan transparan seluruh pemasukan dan pengeluaran beserta saldo berjalan</p>
        </div>
        <div class="flex flex-wrap items-center gap-2 no-print">
          <!-- Tombol Tambah Transaksi (Khusus Admin) -->
          <button id="btn-open-tx-modal" onclick="openTxModal()" class="hidden inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-semibold shadow-sm transition cursor-pointer">
            <i class="fa-solid fa-plus"></i>
            <span>Catat Transaksi</span>
          </button>
          <!-- Export CSV -->
          <button onclick="exportKasToCSV()" class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-semibold transition cursor-pointer">
            <i class="fa-solid fa-file-csv text-emerald-600"></i>
            <span>Unduh CSV</span>
          </button>
          <!-- Cetak Laporan -->
          <button onclick="window.print()" class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-xs sm:text-sm font-semibold transition cursor-pointer">
            <i class="fa-solid fa-print"></i>
            <span>Cetak / PDF</span>
          </button>
        </div>
      </div>

      <!-- Filter Bar Buku Kas -->
      <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3 no-print">
        <div class="flex flex-wrap items-center gap-2">
          <select id="kas-filter-month" onchange="renderBukuKas()" class="px-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs sm:text-sm font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500">
            <option value="ALL">Semua Periode Bulan</option>
          </select>

          <select id="kas-filter-type" onchange="renderBukuKas()" class="px-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs sm:text-sm font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500">
            <option value="ALL">Semua Jenis (Masuk & Keluar)</option>
            <option value="MASUK">Pemasukan Saja (+)</option>
            <option value="KELUAR">Pengeluaran Saja (-)</option>
          </select>
        </div>

        <div class="relative flex-1 sm:max-w-xs">
          <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
          <input type="text" id="kas-search-input" oninput="renderBukuKas()" placeholder="Cari keterangan atau kategori..." class="w-full pl-9 pr-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:bg-white" />
        </div>
      </div>

      <!-- Ringkasan Filter Buku Kas -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
        <div class="bg-emerald-50/80 border border-emerald-200/80 p-4 rounded-2xl">
          <span class="text-xs font-medium text-emerald-800">Total Pemasukan (Filter Aktif)</span>
          <p id="kas-summary-in" class="text-lg sm:text-xl font-bold text-emerald-700 mt-1">Rp 0</p>
        </div>
        <div class="bg-rose-50/80 border border-rose-200/80 p-4 rounded-2xl">
          <span class="text-xs font-medium text-rose-800">Total Pengeluaran (Filter Aktif)</span>
          <p id="kas-summary-out" class="text-lg sm:text-xl font-bold text-rose-700 mt-1">Rp 0</p>
        </div>
        <div class="bg-slate-800 text-white p-4 rounded-2xl">
          <span class="text-xs font-medium text-slate-300">Selisih Bersih (Filter Aktif)</span>
          <p id="kas-summary-net" class="text-lg sm:text-xl font-bold text-white mt-1">Rp 0</p>
        </div>
      </div>

      <!-- Tabel Mutasi Kas -->
      <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase tracking-wider text-slate-500">
                <th class="py-3.5 px-4">Tanggal</th>
                <th class="py-3.5 px-4">Kategori</th>
                <th class="py-3.5 px-4">Keterangan</th>
                <th class="py-3.5 px-4 text-right">Pemasukan</th>
                <th class="py-3.5 px-4 text-right">Pengeluaran</th>
                <th class="py-3.5 px-4 text-right">Saldo Berjalan</th>
                <th class="py-3.5 px-4 text-center admin-only-col hidden no-print">Aksi</th>
              </tr>
            </thead>
            <tbody id="kas-table-body" class="divide-y divide-slate-100 text-xs sm:text-sm">
              <!-- Diisi via JS -->
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 3: STATUS IURAN 140 KK ==================== -->
    <section id="section-iuran" class="tab-section hidden space-y-6">
      <!-- Header & Info Privasi -->
      <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col lg:flex-row lg:items-center justify-between gap-4">
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <h2 class="text-lg sm:text-xl font-bold text-slate-900">Status Pembayaran Iuran Warga</h2>
            <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800" id="iuran-badge-stats">0 / 0 Lunas</span>
          </div>
          <p class="text-xs sm:text-sm text-slate-500 mt-1">
            Demi privasi warga, data publik hanya menampilkan <strong>Nomor Rumah (Blok U)</strong>, <strong>Nama Kepala Keluarga</strong>, dan <strong>Status Iuran</strong>.
          </p>
        </div>

        <div class="flex flex-wrap items-center gap-2 no-print">
          <button id="btn-open-resident-modal" onclick="openResidentModal()" class="hidden inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-semibold shadow-sm transition cursor-pointer">
            <i class="fa-solid fa-user-plus"></i>
            <span>Tambah Warga</span>
          </button>
          <label for="iuran-month-select" class="text-xs font-medium text-slate-500 whitespace-nowrap">Bulan Iuran:</label>
          <select id="iuran-month-select" onchange="syncMonthSelection(this.value)" class="px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs sm:text-sm font-semibold text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500">
            <!-- Diisi via JS -->
          </select>
        </div>
      </div>

      <!-- Filter & Pencarian Warga -->
      <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3 no-print">
        <div class="flex flex-wrap items-center gap-2">
          <!-- Filter Status -->
          <div class="inline-flex rounded-xl bg-slate-100 p-1 text-xs font-semibold">
            <button onclick="setIuranStatusFilter('ALL')" data-status-filter="ALL" class="iuran-status-pill px-3 py-1.5 rounded-lg bg-white text-slate-900 shadow-sm transition cursor-pointer">
              Semua (<span id="pill-count-all">0</span>)
            </button>
            <button onclick="setIuranStatusFilter('LUNAS')" data-status-filter="LUNAS" class="iuran-status-pill px-3 py-1.5 rounded-lg text-slate-600 hover:text-slate-900 transition cursor-pointer">
              Lunas (<span id="pill-count-lunas">0</span>)
            </button>
            <button onclick="setIuranStatusFilter('BELUM')" data-status-filter="BELUM" class="iuran-status-pill px-3 py-1.5 rounded-lg text-slate-600 hover:text-slate-900 transition cursor-pointer">
              Belum (<span id="pill-count-belum">0</span>)
            </button>
          </div>
        </div>

        <!-- Search Box -->
        <div class="relative flex-1 md:max-w-xs">
          <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
          <input type="text" id="iuran-search-input" oninput="renderIuranList()" placeholder="Cari No. Rumah (mis. U12) atau Nama KK..." class="w-full pl-9 pr-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:bg-white" />
        </div>
      </div>

      <!-- Filter & Pencarian Warga -->
      <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3 no-print">
        <div class="flex flex-wrap items-center gap-2">
          <!-- Filter Blok -->
          <select id="iuran-filter-blok" onchange="renderIuranList()" class="px-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs sm:text-sm font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500">
            <option value="ALL">Semua Blok (A – G)</option>
            <option value="A">Blok A (20 KK)</option>
            <option value="B">Blok B (20 KK)</option>
            <option value="C">Blok C (20 KK)</option>
            <option value="D">Blok D (20 KK)</option>
            <option value="E">Blok E (20 KK)</option>
            <option value="F">Blok F (20 KK)</option>
            <option value="G">Blok G (20 KK)</option>
          </select>

          <!-- Filter Status -->
          <div class="inline-flex rounded-xl bg-slate-100 p-1 text-xs font-semibold">
            <button onclick="setIuranStatusFilter('ALL')" data-status-filter="ALL" class="iuran-status-pill px-3 py-1.5 rounded-lg bg-white text-slate-900 shadow-sm transition cursor-pointer">
              Semua (140)
            </button>
            <button onclick="setIuranStatusFilter('LUNAS')" data-status-filter="LUNAS" class="iuran-status-pill px-3 py-1.5 rounded-lg text-slate-600 hover:text-slate-900 transition cursor-pointer">
              Lunas (<span id="pill-count-lunas">0</span>)
            </button>
            <button onclick="setIuranStatusFilter('BELUM')" data-status-filter="BELUM" class="iuran-status-pill px-3 py-1.5 rounded-lg text-slate-600 hover:text-slate-900 transition cursor-pointer">
              Belum (<span id="pill-count-belum">0</span>)
            </button>
          </div>
        </div>

        <!-- Search Box -->
        <div class="relative flex-1 md:max-w-xs">
          <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
          <input type="text" id="iuran-search-input" oninput="renderIuranList()" placeholder="Cari Blok (mis. B12) atau Nama KK..." class="w-full pl-9 pr-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:bg-white" />
        </div>
      </div>

      <!-- Catatan Otomatisasi Kas untuk Admin -->
      <div id="admin-iuran-helper" class="hidden bg-emerald-50 border border-emerald-200 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3 text-xs sm:text-sm text-emerald-900 no-print">
        <div class="flex items-start sm:items-center gap-2.5">
          <i class="fa-solid fa-circle-info text-emerald-600 mt-0.5 sm:mt-0"></i>
          <span>Klik tombol status pada baris warga untuk mengubah <strong>Lunas / Belum Lunas</strong>.</span>
        </div>
        <label class="inline-flex items-center gap-2 font-semibold cursor-pointer select-none">
          <input type="checkbox" id="auto-record-kas-checkbox" checked class="w-4 h-4 rounded text-emerald-600 focus:ring-emerald-500" />
          <span>Otomatis catat ke Buku Kas saat ditandai Lunas</span>
        </label>
      </div>

      <!-- Grid / Tabel 140 KK -->
      <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase tracking-wider text-slate-500">
                <th class="py-3.5 px-4 w-28">No. Rumah</th>
                <th class="py-3.5 px-4">Kepala Keluarga</th>
                <th class="py-3.5 px-4 hidden sm:table-cell">Status Hunian</th>
                <th class="py-3.5 px-4">Nominal</th>
                <th class="py-3.5 px-4 text-right sm:text-center">Status Iuran (<span class="label-selected-month">Bulan Ini</span>)</th>
                <th class="py-3.5 px-4 text-center admin-resident-col hidden no-print">Hapus</th>
              </tr>
            </thead>
            <tbody id="iuran-table-body" class="divide-y divide-slate-100 text-xs sm:text-sm">
              <!-- Diisi via JS -->
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 4: INFO, PENGUMUMAN & PENGURUS ==================== -->
    <section id="section-info" class="tab-section hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Kolom Kiri (2/3): Papan Pengumuman -->
        <div class="lg:col-span-2 space-y-4">
          <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex items-center justify-between gap-3">
            <div>
              <h2 class="text-lg sm:text-xl font-bold text-slate-900">Papan Pengumuman Lingkungan</h2>
              <p class="text-xs sm:text-sm text-slate-500 mt-0.5">Informasi kerja bakti, jadwal ronda, dan pemberitahuan resmi RT</p>
            </div>
            <button id="btn-open-announcement-modal" onclick="openAnnouncementModal()" class="hidden inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-semibold shadow-sm transition cursor-pointer shrink-0">
              <i class="fa-solid fa-plus"></i>
              <span>Buat Pengumuman</span>
            </button>
          </div>

          <div id="announcements-list" class="space-y-4">
            <!-- Diisi via JS -->
          </div>
        </div>

        <!-- Kolom Kanan (1/3): Struktur Pengurus & Kontak Darurat -->
        <div class="space-y-6">
          <!-- Struktur Pengurus -->
          <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
            <div class="p-5 bg-slate-900 text-white">
              <h3 class="font-bold text-base flex items-center gap-2">
                <i class="fa-solid fa-sitemap text-emerald-400"></i>
                <span>Struktur Pengurus RT</span>
              </h3>
              <p class="text-xs text-slate-300 mt-1">Perumahan Logam Bangun Setia 2 — Blok U</p>
            </div>
            <div id="pengurus-list" class="divide-y divide-slate-100 p-2">
              <!-- Diisi via JS -->
            </div>
          </div>

          <!-- Nomor Darurat Lingkungan -->
          <div class="bg-rose-50 border border-rose-200 rounded-2xl p-5 space-y-3">
            <div class="flex items-center gap-2.5 text-rose-800">
              <div class="w-8 h-8 rounded-xl bg-rose-600 text-white flex items-center justify-center shrink-0">
                <i class="fa-solid fa-shield-halved text-sm"></i>
              </div>
              <div>
                <h4 class="font-bold text-sm">Pos Keamanan & Darurat</h4>
                <p class="text-[11px] text-rose-700">Layanan siaga 24 jam warga</p>
              </div>
            </div>
            <div class="space-y-2 text-xs text-rose-900 pt-1">
              <div class="flex justify-between items-center bg-white/80 px-3 py-2 rounded-xl border border-rose-100">
                <span class="font-medium">Pos Keamanan Blok U</span>
                <span class="font-bold">-</span>
              </div>
              <div class="flex justify-between items-center bg-white/80 px-3 py-2 rounded-xl border border-rose-100">
                <span class="font-medium">Layanan Darurat Nasional</span>
                <span class="font-bold">112 / 119</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 5: PENGATURAN RT (KHUSUS ADMIN) ==================== -->
    <section id="section-pengaturan" class="tab-section hidden space-y-6">
      <div class="max-w-2xl mx-auto bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
        <div class="p-5 border-b border-slate-100 bg-slate-50">
          <h2 class="text-lg font-bold text-slate-900">Pengaturan Identitas & Iuran RT</h2>
          <p class="text-xs text-slate-500 mt-0.5">Sesuaikan profil lingkungan Anda agar siap digunakan untuk keperluan RT setempat</p>
        </div>

        <form onsubmit="saveSettings(event)" class="p-5 space-y-4 text-sm">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Nama RT / RW</label>
            <input type="text" id="set-rt-name" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" placeholder="Contoh: RT 005 / RW 012" />
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Perumahan / Lingkungan / Kelurahan</label>
            <input type="text" id="set-env-name" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" placeholder="Contoh: Perumahan Griya Asri Harmoni" />
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Nominal Iuran Wajib Bulanan per KK (Rp)</label>
            <input type="number" id="set-iuran-amount" min="5000" step="1000" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            <p class="text-[11px] text-slate-500 mt-1">Digunakan sebagai acuan tagihan bulanan 140 KK dan pencatatan otomatis saat warga melunasi iuran.</p>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">PIN Login Pengurus (4 Digit)</label>
            <input type="text" id="set-admin-pin" maxlength="6" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            <p class="text-[11px] text-slate-500 mt-1">Default PIN demo adalah <strong>1234</strong>. Anda dapat menggantinya sesuai kebutuhan.</p>
          </div>

          <div class="pt-3 border-t border-slate-100 flex items-center justify-end gap-3">
            <button type="submit" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold shadow-sm transition cursor-pointer">
              <i class="fa-solid fa-floppy-disk mr-1.5"></i> Simpan Pengaturan
            </button>
          </div>
        </form>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-slate-200/80 mt-12 py-5 text-center text-xs text-slate-500 no-print">
    <div class="max-w-7xl mx-auto px-4">
      <p>Portal Transparansi Keuangan & Administrasi Lingkungan (<span id="footer-rt-name">RT 00 / RW 00</span>) • Perumahan Logam Bangun Setia 2 — Blok U</p>
      <p class="mt-1 text-[11px] text-slate-400">Data tersimpan secara lokal di peramban Anda (LocalStorage). Gunakan Mode Pengurus untuk menambah data warga dan laporan kas.</p>
    </div>
  </footer>

  <!-- ==================== MODALS ==================== -->

  <!-- Modal 1: Login Admin PIN -->
  <div id="modal-login" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center">
            <i class="fa-solid fa-key"></i>
          </div>
          <div>
            <h3 class="font-bold text-slate-900 text-base">Login Pengurus RT</h3>
            <p class="text-xs text-slate-500">Masukkan PIN akses admin</p>
          </div>
        </div>
        <button onclick="closeModal('modal-login')" class="text-slate-400 hover:text-slate-600 p-1 cursor-pointer">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div class="bg-sky-50 border border-sky-200 rounded-xl p-3 text-xs text-sky-900">
        <i class="fa-solid fa-circle-info text-sky-600 mr-1"></i>
        Info Demo: Gunakan PIN <strong id="hint-pin-display" class="font-mono bg-white px-1.5 py-0.5 rounded border border-sky-200">1234</strong> untuk masuk sebagai Pengurus RT.
      </div>

      <form onsubmit="submitAdminLogin(event)" class="space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">PIN Pengurus</label>
          <input type="password" id="input-admin-pin" inputmode="numeric" placeholder="••••" required class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-center text-lg font-bold tracking-widest focus:outline-none focus:ring-2 focus:ring-emerald-500" />
          <p id="login-error-msg" class="hidden text-xs text-rose-600 font-medium mt-1.5">PIN salah. Silakan coba lagi.</p>
        </div>
        <div class="flex items-center gap-2 pt-1">
          <button type="button" onclick="closeModal('modal-login')" class="flex-1 py-2.5 rounded-xl border border-slate-200 text-slate-600 text-xs font-semibold hover:bg-slate-50 cursor-pointer">
            Batal
          </button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold shadow-sm cursor-pointer">
            Masuk Admin
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal 2: Tambah Transaksi Kas -->
  <div id="modal-tx" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="font-bold text-slate-900 text-base">Catat Transaksi Kas RT</h3>
        <button onclick="closeModal('modal-tx')" class="text-slate-400 hover:text-slate-600 p-1 cursor-pointer">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <form onsubmit="submitNewTransaction(event)" class="space-y-3.5 text-xs sm:text-sm">
        <div class="grid grid-cols-2 gap-2 p-1 bg-slate-100 rounded-xl">
          <label class="cursor-pointer">
            <input type="radio" name="tx-type" value="MASUK" checked onchange="updateCategoryOptions()" class="peer sr-only" />
            <div class="text-center py-2 rounded-lg font-semibold text-slate-600 peer-checked:bg-emerald-600 peer-checked:text-white transition">
              <i class="fa-solid fa-plus-circle mr-1"></i> Pemasukan
            </div>
          </label>
          <label class="cursor-pointer">
            <input type="radio" name="tx-type" value="KELUAR" onchange="updateCategoryOptions()" class="peer sr-only" />
            <div class="text-center py-2 rounded-lg font-semibold text-slate-600 peer-checked:bg-rose-600 peer-checked:text-white transition">
              <i class="fa-solid fa-minus-circle mr-1"></i> Pengeluaran
            </div>
          </label>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Tanggal</label>
            <input type="date" id="tx-date" required class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Kategori</label>
            <select id="tx-category" required class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500">
              <!-- Diisi via JS -->
            </select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Nominal (Rp)</label>
          <input type="number" id="tx-amount" min="1000" step="500" placeholder="Contoh: 250000" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Keterangan Rinci</label>
          <input type="text" id="tx-desc" placeholder="Contoh: Honor Satpam Shift Malam Bulan Desember" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>

        <div class="flex items-center gap-2 pt-2">
          <button type="button" onclick="closeModal('modal-tx')" class="flex-1 py-2.5 rounded-xl border border-slate-200 text-slate-600 font-semibold hover:bg-slate-50 cursor-pointer">
            Batal
          </button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold shadow-sm cursor-pointer">
            Simpan Transaksi
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal 3: Buat Pengumuman Baru -->
  <div id="modal-announcement" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="font-bold text-slate-900 text-base">Buat Pengumuman Warga</h3>
        <button onclick="closeModal('modal-announcement')" class="text-slate-400 hover:text-slate-600 p-1 cursor-pointer">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <form onsubmit="submitNewAnnouncement(event)" class="space-y-3.5 text-xs sm:text-sm">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Kategori Info</label>
          <select id="ann-tag" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500">
            <option value="Kerja Bakti">Kerja Bakti & Kebersihan</option>
            <option value="Keamanan">Keamanan & Ronda</option>
            <option value="Keuangan">Iuran & Keuangan</option>
            <option value="Sosial">Sosial & Kegiatan Warga</option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Judul Pengumuman</label>
          <input type="text" id="ann-title" placeholder="Contoh: Kerja Bakti Pembersihan Saluran Air Blok A-C" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Isi Pengumuman</label>
          <textarea id="ann-content" rows="4" placeholder="Tuliskan detail waktu, tempat, dan imbauan untuk warga..." required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500"></textarea>
        </div>

        <div class="flex items-center gap-2 pt-2">
          <button type="button" onclick="closeModal('modal-announcement')" class="flex-1 py-2.5 rounded-xl border border-slate-200 text-slate-600 font-semibold hover:bg-slate-50 cursor-pointer">
            Batal
          </button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold shadow-sm cursor-pointer">
            Terbitkan Info
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal 4: Konfirmasi Reset Data (Pengganti confirm()) -->
  <div id="modal-reset" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl border border-slate-200 space-y-4">
      <div class="flex items-center gap-3 text-amber-600">
        <div class="w-10 h-10 rounded-xl bg-amber-100 flex items-center justify-center shrink-0">
          <i class="fa-solid fa-triangle-exclamation text-lg"></i>
        </div>
        <div>
          <h3 class="font-bold text-slate-900 text-base">Kosongkan Semua Data?</h3>
          <p class="text-xs text-slate-500">Semua data warga, kas, dan pengumuman akan dihapus menjadi 0 (kosong) untuk Perumahan Logam Bangun Setia 2 Blok U.</p>
        </div>
      </div>
      <div class="flex items-center gap-2 pt-2">
        <button onclick="closeModal('modal-reset')" class="flex-1 py-2.5 rounded-xl border border-slate-200 text-slate-600 text-xs font-semibold hover:bg-slate-50 cursor-pointer">
          Batal
        </button>
        <button onclick="confirmResetData()" class="flex-1 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-xs font-semibold shadow-sm cursor-pointer">
          Ya, Kosongkan
        </button>
      </div>
    </div>
  </div>

  <!-- Modal 5: Tambah Data Warga Blok U -->
  <div id="modal-resident" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <div>
          <h3 class="font-bold text-slate-900 text-base">Tambah Data Warga (Blok U)</h3>
          <p class="text-xs text-slate-500">Perumahan Logam Bangun Setia 2</p>
        </div>
        <button onclick="closeModal('modal-resident')" class="text-slate-400 hover:text-slate-600 p-1 cursor-pointer">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <form onsubmit="submitNewResident(event)" class="space-y-3.5 text-xs sm:text-sm">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Nomor Rumah (Blok U)</label>
            <input type="text" id="res-house-no" placeholder="Contoh: U1 atau U12" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 uppercase focus:outline-none focus:ring-2 focus:ring-emerald-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Status Hunian</label>
            <select id="res-status" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500">
              <option value="Warga Tetap">Warga Tetap</option>
              <option value="Kontrak / Sewa">Kontrak / Sewa</option>
            </select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Kepala Keluarga</label>
          <input type="text" id="res-name" placeholder="Contoh: Bpk. Ahmad Fauzi" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>

        <div class="flex items-center gap-2 pt-2">
          <button type="button" onclick="closeModal('modal-resident')" class="flex-1 py-2.5 rounded-xl border border-slate-200 text-slate-600 font-semibold hover:bg-slate-50 cursor-pointer">
            Batal
          </button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold shadow-sm cursor-pointer">
            Simpan Warga
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    // Kunci penyimpanan di LocalStorage (versi bersih Blok U)
    const STORAGE_KEY = 'portal_rt_lbs2_bloku_v1';

    // Daftar 6 bulan periode terakhir
          const houseNo = `${blok}${num}`;
          const fName = firstNames[(idx * 7) % firstNames.length];
          const lName = lastNames[(idx * 13) % lastNames.length];
          const prefix = (idx % 6 === 0) ? 'Ibu ' : 'Bpk. ';
          const statusHunian = (idx % 9 === 0) ? 'Kontrak / Sewa' : 'Warga Tetap';

          // Status pembayaran per bulan (2026-07 s.d. 2026-12)
          const payments = {};
          MONTHS_LIST.forEach((m, mIdx) => {
            if (m.key === '2026-12') {
              // Bulan berjalan: sekitar 82% sudah lunas (115 dari 140 KK)
              payments[m.key] = (idx % 6 !== 0);
            } else if (m.key === '2026-11') {
              // Bulan lalu: 95% lunas
              payments[m.key] = (idx % 20 !== 0);
            } else {
              // Bulan-bulan sebelumnya: hampir 100% lunas
              payments[m.key] = (idx % 45 !== 0);
            }
          });

          residents.push({
            id: `KK-${houseNo}`,
            houseNo,
            blok,
            name: `${prefix}${fName} ${lName}`,
            statusHunian,
            payments,
          });
        }
      });

      // Data transaksi kas contoh (6 bulan)
      const transactions = [
        // Juli 2026
        { id: 'TX-101', date: '2026-07-05', type: 'MASUK', category: 'Iuran Bulanan', desc: 'Rekap Iuran Warga Bulan Juli 2026 (137 KK)', amount: 13700000 },
        { id: 'TX-102', date: '2026-07-25', type: 'KELUAR', category: 'Keamanan / Satpam', desc: 'Honor 3 Petugas Keamanan Lingkungan Juli', amount: 6600000 },
        { id: 'TX-103', date: '2026-07-27', type: 'KELUAR', category: 'Kebersihan / Sampah', desc: 'Retribusi Angkut Sampah 140 KK Juli', amount: 3500000 },
        { id: 'TX-104', date: '2026-07-28', type: 'KELUAR', category: 'Operasional & ATK', desc: 'Token Listrik Pos Satpam & PJU Gang', amount: 450000 },

        // Agustus 2026
        { id: 'TX-105', date: '2026-08-06', type: 'MASUK', category: 'Iuran Bulanan', desc: 'Rekap Iuran Warga Bulan Agustus 2026 (138 KK)', amount: 13800000 },
        { id: 'TX-106', date: '2026-08-10', type: 'MASUK', category: 'Sumbangan / Donasi', desc: 'Donasi Swadaya Warga Kegiatan HUT RI ke-81', amount: 2500000 },
        { id: 'TX-107', date: '2026-08-18', type: 'KELUAR', category: 'Dana Sosial', desc: 'Kegiatan Lomba & Tirakatan HUT RI Warga RT', amount: 3200000 },
        { id: 'TX-108', date: '2026-08-25', type: 'KELUAR', category: 'Keamanan / Satpam', desc: 'Honor 3 Petugas Keamanan Lingkungan Agustus', amount: 6600000 },
        { id: 'TX-109', date: '2026-08-27', type: 'KELUAR', category: 'Kebersihan / Sampah', desc: 'Retribusi Angkut Sampah 140 KK Agustus', amount: 3500000 },

        // September 2026
        { id: 'TX-110', date: '2026-09-07', type: 'MASUK', category: 'Iuran Bulanan', desc: 'Rekap Iuran Warga Bulan September 2026 (137 KK)', amount: 13700000 },
        { id: 'TX-111', date: '2026-09-15', type: 'KELUAR', category: 'Perbaikan Fasum', desc: 'Perbaikan Portal Otomatis & Penggantian Lampu PJU Blok D', amount: 1450000 },
        { id: 'TX-112', date: '2026-09-25', type: 'KELUAR', category: 'Keamanan / Satpam', desc: 'Honor 3 Petugas Keamanan Lingkungan September', amount: 6600000 },
        { id: 'TX-113', date: '2026-09-27', type: 'KELUAR', category: 'Kebersihan / Sampah', desc: 'Retribusi Angkut Sampah 140 KK September', amount: 3500000 },

        // Oktober 2026
        { id: 'TX-114', date: '2026-10-08', type: 'MASUK', category: 'Iuran Bulanan', desc: 'Rekap Iuran Warga Bulan Oktober 2026 (138 KK)', amount: 13800000 },
        { id: 'TX-115', date: '2026-10-14', type: 'KELUAR', category: 'Dana Sosial', desc: 'Santunan Duka & Jenguk Warga Sakit (2 KK)', amount: 800000 },
        { id: 'TX-116', date: '2026-10-25', type: 'KELUAR', category: 'Keamanan / Satpam', desc: 'Honor 3 Petugas Keamanan Lingkungan Oktober', amount: 6600000 },
        { id: 'TX-117', date: '2026-10-27', type: 'KELUAR', category: 'Kebersihan / Sampah', desc: 'Retribusi Angkut Sampah 140 KK Oktober', amount: 3500000 },

        // November 2026
        { id: 'TX-118', date: '2026-11-09', type: 'MASUK', category: 'Iuran Bulanan', desc: 'Rekap Iuran Warga Bulan November 2026 (133 KK)', amount: 13300000 },
        { id: 'TX-119', date: '2026-11-19', type: 'KELUAR', category: 'Perbaikan Fasum', desc: 'Normalisasi Saluran Air / Got Utama Antisipasi Musim Hujan', amount: 1850000 },
        { id: 'TX-120', date: '2026-11-25', type: 'KELUAR', category: 'Keamanan / Satpam', desc: 'Honor 3 Petugas Keamanan Lingkungan November', amount: 6600000 },
        { id: 'TX-121', date: '2026-11-27', type: 'KELUAR', category: 'Kebersihan / Sampah', desc: 'Retribusi Angkut Sampah 140 KK November', amount: 3500000 },

        // Desember 2026 (Bulan Berjalan)
        { id: 'TX-122', date: '2026-12-05', type: 'MASUK', category: 'Iuran Bulanan', desc: 'Setoran Kolektif Iuran Warga Desember (Tahap 1 - 80 KK)', amount: 8000000 },
        { id: 'TX-123', date: '2026-12-10', type: 'MASUK', category: 'Iuran Bulanan', desc: 'Setoran Kolektif Iuran Warga Desember (Tahap 2 - 37 KK)', amount: 3700000 },
        { id: 'TX-124', date: '2026-12-11', type: 'KELUAR', category: 'Operasional & ATK', desc: 'Token Listrik Pos Keamanan & PJU Desember', amount: 475000 },
        { id: 'TX-125', date: '2026-12-12', type: 'KELUAR', category: 'Perbaikan Fasum', desc: 'Pembelian 2 Unit CCTV Tambahan Area Gerbang Belakang', amount: 1650000 },
      ];

      // Pengumuman contoh
      const announcements = [
        {
          id: 'ANN-1',
          date: '12 Desember 2026',
          tag: 'Keamanan',
          title: 'Penambahan Titik CCTV & Penutupan Portal Malam Pukul 23.30 WIB',
          content: 'Demi meningkatkan keamanan lingkungan menjelang libur akhir tahun, pengurus telah memasang 2 kamera CCTV baru di area gerbang belakang. Portal utama akan ditutup mulai pukul 23.30 WIB (akses tetap dilayani petugas jaga).',
        },
        {
          id: 'ANN-2',
          date: '08 Desember 2026',
          tag: 'Kerja Bakti',
          title: 'Jadwal Kerja Bakti Pembersihan Drainase Blok A – Blok G',
          content: 'Mengingat intensitas hujan mulai tinggi, dimohon partisipasi seluruh warga pada hari Minggu pukul 07.00 WIB untuk kerja bakti pembersihan saluran air di depan rumah masing-masing.',
        },
        {
          id: 'ANN-3',
          date: '01 Desember 2026',
          tag: 'Keuangan',
          title: 'Transparansi Pembayaran Iuran Bulanan Melalui Portal RT',
          content: 'Warga kini dapat mengecek status pembayaran iuran bulanan per blok dan memantau laporan keluar-masuk kas RT secara terbuka melalui halaman ini. Terima kasih atas ketertiban Bapak/Ibu.',
        },
      ];

    let cashflowChartInstance = null;
    let expenseChartInstance = null;

    // ==================== 1. INISIALISASI DATA KOSONG (BLOK U - RT 00 / RW 00) ====================
    function createInitialCleanData() {
      return {
        settings: {
          rtName: 'RT 00 / RW 00',
          envName: 'Perumahan Logam Bangun Setia 2 — Blok U',
          iuranAmount: 100000,
          adminPin: '1234',
        },
        residents: [],
        transactions: [],
        announcements: [],
        officials: [
          { role: 'Ketua RT', name: 'Belum Diisi', block: 'Blok U', phone: '-' },
          { role: 'Sekretaris', name: 'Belum Diisi', block: 'Blok U', phone: '-' },
          { role: 'Bendahara', name: 'Belum Diisi', block: 'Blok U', phone: '-' },
        ],
      };
    }

    // ==================== 2. STORAGE & INIT ====================
    function loadData() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          appState.data = JSON.parse(raw);
        } else {
          appState.data = createInitialCleanData();
          saveData();
        }
      } catch (err) {
        console.error('Gagal memuat LocalStorage:', err);
        appState.data = createInitialCleanData();
      }
    }

    function saveData() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState.data));
      } catch (err) {
        console.error('Gagal menyimpan ke LocalStorage:', err);
        showToast('Gagal menyimpan perubahan ke browser.', 'error');
      }
    }

    // ==================== 3. FORMATTER & HELPER ====================
    function formatRupiah(num) {
      return 'Rp ' + Number(num || 0).toLocaleString('id-ID');
    }

    function formatDateIndo(dateStr) {
      if (!dateStr) return '-';
      const [y, m, d] = dateStr.split('-');
      const months = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];
      return `${d} ${months[parseInt(m, 10) - 1]} ${y}`;
    }

    function getMonthLabel(monthKey) {
      const found = MONTHS_LIST.find((m) => m.key === monthKey);
      return found ? found.label : monthKey;
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const isError = type === 'error';
      toast.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-xl shadow-lg border text-xs sm:text-sm font-medium transition-all duration-300 ${
        isError
          ? 'bg-rose-900 text-white border-rose-700'
          : 'bg-slate-900 text-white border-slate-700'
      }`;
      toast.innerHTML = `
        <i class="fa-solid ${isError ? 'fa-circle-exclamation text-rose-400' : 'fa-circle-check text-emerald-400'}"></i>
        <span>${message}</span>
      `;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(8px)';
        setTimeout(() => toast.remove(), 300);
      }, 3000);
    }

    // ==================== 4. NAVIGATION & ROLE SWITCHING ====================
    function switchTab(tabName) {
      if (tabName === 'pengaturan' && !appState.isAdmin) {
        showToast('Menu Pengaturan hanya dapat diakses oleh Pengurus RT.', 'error');
        return;
      }
      appState.activeTab = tabName;

      // Sembunyikan semua section
      document.querySelectorAll('.tab-section').forEach((sec) => sec.classList.add('hidden'));
      const targetSec = document.getElementById(`section-${tabName}`);
      if (targetSec) targetSec.classList.remove('hidden');

      // Update style tombol nav
      document.querySelectorAll('.tab-btn').forEach((btn) => {
        const isCurrent = btn.getAttribute('data-tab') === tabName;
        if (isCurrent) {
          btn.classList.remove('text-slate-300', 'hover:text-white', 'hover:bg-slate-800', 'text-amber-300');
          btn.classList.add('bg-emerald-600', 'text-white');
        } else {
          btn.classList.remove('bg-emerald-600', 'text-white');
          if (btn.getAttribute('data-tab') === 'pengaturan') {
            btn.classList.add('text-amber-300', 'hover:text-amber-200', 'hover:bg-slate-800');
          } else {
            btn.classList.add('text-slate-300', 'hover:text-white', 'hover:bg-slate-800');
          }
        }
      });

      if (tabName === 'dashboard') renderDashboard();
      if (tabName === 'kas') renderBukuKas();
      if (tabName === 'iuran') renderIuranList();
      if (tabName === 'info') renderInfoSection();
      if (tabName === 'pengaturan') populateSettingsForm();
    }

    function handleRoleButtonClick() {
      if (appState.isAdmin) {
        // Logout ke Mode Warga
        appState.isAdmin = false;
        if (appState.activeTab === 'pengaturan') {
          switchTab('dashboard');
        }
        updateRoleUI();
        showToast('Beralih ke Mode Warga (Baca Saja).');
      } else {
        // Buka modal PIN
        document.getElementById('hint-pin-display').textContent = appState.data.settings.adminPin;
        document.getElementById('input-admin-pin').value = '';
        document.getElementById('login-error-msg').classList.add('hidden');
        openModal('modal-login');
        setTimeout(() => document.getElementById('input-admin-pin').focus(), 100);
      }
    }

    function submitAdminLogin(e) {
      e.preventDefault();
      const inputPin = document.getElementById('input-admin-pin').value.trim();
      if (inputPin === appState.data.settings.adminPin) {
        appState.isAdmin = true;
        closeModal('modal-login');
        updateRoleUI();
        showToast('Berhasil masuk sebagai Pengurus RT (Akses Edit Aktif).');
      } else {
        document.getElementById('login-error-msg').classList.remove('hidden');
      }
    }

    function updateRoleUI() {
      const isAdmin = appState.isAdmin;
      const roleBadge = document.getElementById('role-badge');
      const toggleBtn = document.getElementById('btn-toggle-role');
      const toggleBtnText = document.getElementById('btn-toggle-role-text');
      const adminBanner = document.getElementById('admin-banner');
      const navPengaturan = document.getElementById('nav-tab-pengaturan');
      const btnTxModal = document.getElementById('btn-open-tx-modal');
      const btnAnnModal = document.getElementById('btn-open-announcement-modal');
      const btnResModal = document.getElementById('btn-open-resident-modal');
      const adminIuranHelper = document.getElementById('admin-iuran-helper');

      if (isAdmin) {
        roleBadge.innerHTML = `<span class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span><span class="text-amber-200 font-semibold">Mode Pengurus RT</span>`;
        toggleBtn.className = 'inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-rose-600 hover:bg-rose-500 text-white transition shadow-sm cursor-pointer';
        toggleBtn.querySelector('i').className = 'fa-solid fa-right-from-bracket';
        toggleBtnText.textContent = 'Keluar Admin';

        adminBanner.classList.remove('hidden');
        navPengaturan.classList.remove('hidden');
        btnTxModal.classList.remove('hidden');
        btnAnnModal.classList.remove('hidden');
        btnResModal.classList.remove('hidden');
        adminIuranHelper.classList.remove('hidden');
      } else {
        roleBadge.innerHTML = `<span class="w-2 h-2 rounded-full bg-sky-400"></span><span>Mode Warga (Baca Saja)</span>`;
        toggleBtn.className = 'inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-emerald-600 hover:bg-emerald-500 text-white transition shadow-sm cursor-pointer';
        toggleBtn.querySelector('i').className = 'fa-solid fa-lock';
        toggleBtnText.textContent = 'Login Pengurus';

        adminBanner.classList.add('hidden');
        navPengaturan.classList.add('hidden');
        btnTxModal.classList.add('hidden');
        btnAnnModal.classList.add('hidden');
        btnResModal.classList.add('hidden');
        adminIuranHelper.classList.add('hidden');
      }

      // Re-render tampilan aktif agar tombol aksi di tabel ikut diperbarui
      renderBukuKas();
      renderIuranList();
      renderInfoSection();
    }

    // ==================== 5. SYNC IDENTITAS & PERIODE BULAN ====================
    function renderIdentityHeader() {
      const { rtName, envName, iuranAmount } = appState.data.settings;
      const totalKK = appState.data.residents.length;
      document.getElementById('header-rt-name').textContent = rtName;
      document.getElementById('header-env-name').textContent = envName;
      document.getElementById('header-kk-badge').textContent = `${totalKK} KK`;
      document.getElementById('footer-rt-name').textContent = rtName;
      document.getElementById('dash-iuran-nominal').textContent = formatRupiah(iuranAmount);
      document.getElementById('dash-total-kk').textContent = `${totalKK} KK`;
    }

    function initMonthSelectors() {
      const dashSelect = document.getElementById('dashboard-month-select');
      const iuranSelect = document.getElementById('iuran-month-select');
      const kasFilterSelect = document.getElementById('kas-filter-month');

      dashSelect.innerHTML = '';
      iuranSelect.innerHTML = '';
      kasFilterSelect.innerHTML = '<option value="ALL">Semua Periode Bulan</option>';

      MONTHS_LIST.forEach((m) => {
        dashSelect.insertAdjacentHTML('beforeend', `<option value="${m.key}">${m.label}</option>`);
        iuranSelect.insertAdjacentHTML('beforeend', `<option value="${m.key}">${m.label}</option>`);
        kasFilterSelect.insertAdjacentHTML('beforeend', `<option value="${m.key}">${m.label}</option>`);
      });

      dashSelect.value = appState.selectedMonth;
      iuranSelect.value = appState.selectedMonth;
      updateMonthLabels();
    }

    function syncMonthSelection(newMonthKey) {
      appState.selectedMonth = newMonthKey;
      document.getElementById('dashboard-month-select').value = newMonthKey;
      document.getElementById('iuran-month-select').value = newMonthKey;
      updateMonthLabels();
      renderDashboard();
      renderIuranList();
    }

    function updateMonthLabels() {
      const label = getMonthLabel(appState.selectedMonth);
      document.querySelectorAll('.label-selected-month').forEach((el) => {
        el.textContent = label;
      });
    }

    // ==================== 6. RENDER DASHBOARD & CHARTS ====================
    function renderDashboard() {
      const txs = appState.data.transactions;
      const selMonth = appState.selectedMonth;

      // Hitung saldo keseluruhan
      let totalInAll = 0;
      let totalOutAll = 0;
      txs.forEach((t) => {
        if (t.type === 'MASUK') totalInAll += Number(t.amount);
      // Hitung kelunasan KK terdaftar
      const residents = appState.data.residents;
      const paidCount = residents.filter((r) => r.payments[selMonth]).length;
      const totalKK = residents.length;
      const pct = totalKK > 0 ? Math.round((paidCount / totalKK) * 100) : 0;

      document.getElementById('header-kk-badge').textContent = `${totalKK} KK`;
      document.getElementById('dash-total-kk').textContent = `${totalKK} KK`;
      document.getElementById('stat-iuran-persen').textContent = `${pct}%`;
      document.getElementById('stat-iuran-ratio').textContent = `(${paidCount} / ${totalKK} KK)`;
      document.getElementById('stat-iuran-bar').style.width = `${pct}%`;

      // Render 5 mutasi terakhir
      const sortedDesc = [...txs].sort((a, b) => b.date.localeCompare(a.date) || b.id.localeCompare(a.id));
      const recentTxContainer = document.getElementById('dashboard-recent-tx');
      if (sortedDesc.length === 0) {
        recentTxContainer.innerHTML = `
          <div class="px-5 py-8 text-center text-xs sm:text-sm text-slate-400">
            Belum ada catatan mutasi keuangan. Login sebagai Pengurus RT untuk mulai mencatat kas.
          </div>
        `;
      } else {
        recentTxContainer.innerHTML = sortedDesc.slice(0, 5).map((tx) => {
          const isMasuk = tx.type === 'MASUK';
          return `
            <div class="px-5 py-3.5 flex items-center justify-between gap-3 hover:bg-slate-50 transition">
              <div class="flex items-center gap-3 min-w-0">
                <div class="w-9 h-9 rounded-xl flex items-center justify-center shrink-0 ${
                  isMasuk ? 'bg-emerald-50 text-emerald-600' : 'bg-rose-50 text-rose-600'
                }">
                  <i class="fa-solid ${isMasuk ? 'fa-arrow-down-left' : 'fa-arrow-up-right'} text-xs"></i>
                </div>
                <div class="min-w-0">
                  <p class="text-xs sm:text-sm font-semibold text-slate-800 truncate">${tx.desc}</p>
                  <p class="text-[11px] text-slate-500">${formatDateIndo(tx.date)} • <span class="font-medium">${tx.category}</span></p>
                </div>
              </div>
              <span class="text-xs sm:text-sm font-bold whitespace-nowrap ${isMasuk ? 'text-emerald-600' : 'text-rose-600'}">
                ${isMasuk ? '+' : '-'} ${formatRupiah(tx.amount)}
              </span>
            </div>
          `;
        }).join('');
      }

      // Render 2 pengumuman terbaru
      const recentAnnContainer = document.getElementById('dashboard-recent-announcements');
      if (appState.data.announcements.length === 0) {
        recentAnnContainer.innerHTML = `
          <div class="p-6 text-center text-xs text-slate-400 my-auto">
            Belum ada pengumuman lingkungan.
          </div>
        `;
      } else {
        recentAnnContainer.innerHTML = appState.data.announcements.slice(0, 2).map((ann) => `
          <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200/70 space-y-1.5">
            <div class="flex items-center justify-between gap-2">
              <span class="text-[10px] font-bold uppercase px-2 py-0.5 rounded-md bg-emerald-100 text-emerald-800">${ann.tag}</span>
              <span class="text-[11px] text-slate-400">${ann.date}</span>
            </div>
            <h4 class="text-xs sm:text-sm font-bold text-slate-800 leading-snug">${ann.title}</h4>
            <p class="text-xs text-slate-600 line-clamp-2">${ann.content}</p>
          </div>
        `).join('');
      }

      renderCharts(outMonthList);
    }
    // ==================== 8. STATUS IURAN WARGA BLOK U ====================
    function setIuranStatusFilter(status) {
      appState.iuranStatusFilter = status;
      document.querySelectorAll('.iuran-status-pill').forEach((btn) => {
        const isCurrent = btn.getAttribute('data-status-filter') === status;
        if (isCurrent) {
          btn.classList.add('bg-white', 'text-slate-900', 'shadow-sm');
          btn.classList.remove('text-slate-600');
        } else {
          btn.classList.remove('bg-white', 'text-slate-900', 'shadow-sm');
          btn.classList.add('text-slate-600');
        }
      });
      renderIuranList();
    }

    function renderIuranList() {
      const selMonth = appState.selectedMonth;
      const keyword = document.getElementById('iuran-search-input').value.toLowerCase().trim();
      const statusFilter = appState.iuranStatusFilter;
      const nominal = appState.data.settings.iuranAmount;

      const allResidents = appState.data.residents;
      const totalLunas = allResidents.filter((r) => r.payments[selMonth]).length;
      const totalBelum = allResidents.length - totalLunas;

      document.getElementById('iuran-badge-stats').textContent = `${totalLunas} / ${allResidents.length} Lunas`;
      document.getElementById('pill-count-all').textContent = allResidents.length;
      document.getElementById('pill-count-lunas').textContent = totalLunas;
      document.getElementById('pill-count-belum').textContent = totalBelum;

      // Toggle kolom hapus admin
      document.querySelectorAll('.admin-resident-col').forEach((el) => {
        if (appState.isAdmin) el.classList.remove('hidden');
        else el.classList.add('hidden');
      });

      const filtered = allResidents.filter((r) => {
        const isPaid = !!r.payments[selMonth];
        if (statusFilter === 'LUNAS' && !isPaid) return false;
        if (statusFilter === 'BELUM' && isPaid) return false;
        if (
          keyword &&
          !r.houseNo.toLowerCase().includes(keyword) &&
          !r.name.toLowerCase().includes(keyword)
        ) {
          return false;
        }
        return true;
      });

      const tbody = document.getElementById('iuran-table-body');
      if (allResidents.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="6" class="py-10 text-center text-slate-400">
              Data warga Perumahan Logam Bangun Setia 2 Blok U masih kosong.<br/>
              <span class="text-xs">Silakan login sebagai <strong>Pengurus RT</strong> lalu klik tombol <strong>+ Tambah Warga</strong> untuk mulai mengisi daftar KK.</span>
            </td>
          </tr>
        `;
        return;
      }

      if (filtered.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="6" class="py-10 text-center text-slate-400">
              Data warga tidak ditemukan untuk filter/pencarian tersebut.
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = filtered
        .map((r) => {
          const isPaid = !!r.payments[selMonth];
          let statusCellHtml = '';

          if (appState.isAdmin) {
            statusCellHtml = `
              <button onclick="toggleResidentPayment('${r.id}')" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold transition cursor-pointer shadow-2xs ${
                isPaid
                  ? 'bg-emerald-100 text-emerald-800 hover:bg-emerald-200 border border-emerald-300'
                  : 'bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200'
              }">
                <i class="fa-solid ${isPaid ? 'fa-circle-check text-emerald-600' : 'fa-clock text-rose-500'}"></i>
                <span>${isPaid ? 'Lunas' : 'Belum Bayar'}</span>
              </button>
            `;
          } else {
            statusCellHtml = `
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold ${
                isPaid
                  ? 'bg-emerald-50 text-emerald-700 border border-emerald-200/80'
                  : 'bg-amber-50 text-amber-700 border border-amber-200/80'
              }">
                <i class="fa-solid ${isPaid ? 'fa-check' : 'fa-hourglass-half'} text-[10px]"></i>
                <span>${isPaid ? 'Lunas' : 'Belum Bayar'}</span>
              </span>
            `;
          }

          return `
            <tr class="hover:bg-slate-50/90 transition">
              <td class="py-3 px-4 font-bold text-slate-900 whitespace-nowrap">
                <span class="inline-block px-2.5 py-1 rounded-lg bg-slate-100 text-slate-800 text-xs font-extrabold">
                  ${r.houseNo}
                </span>
              </td>
              <td class="py-3 px-4 font-medium text-slate-800">${r.name}</td>
              <td class="py-3 px-4 hidden sm:table-cell text-xs text-slate-500">${r.statusHunian}</td>
              <td class="py-3 px-4 text-slate-600 whitespace-nowrap">${formatRupiah(nominal)}</td>
              <td class="py-3 px-4 text-right sm:text-center whitespace-nowrap">${statusCellHtml}</td>
              <td class="py-3 px-4 text-center no-print ${appState.isAdmin ? '' : 'hidden'}">
                <button onclick="deleteResident('${r.id}')" title="Hapus Data Warga" class="p-1.5 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition cursor-pointer">
                  <i class="fa-solid fa-trash-can"></i>
                </button>
              </td>
            </tr>
          `;
        })
        .join('');
    }

    function openResidentModal() {
      document.getElementById('res-house-no').value = 'U';
      document.getElementById('res-name').value = '';
      document.getElementById('res-status').value = 'Warga Tetap';
      openModal('modal-resident');
      setTimeout(() => document.getElementById('res-house-no').focus(), 100);
    }

    function submitNewResident(e) {
      e.preventDefault();
      if (!appState.isAdmin) return;

      const houseNo = document.getElementById('res-house-no').value.trim().toUpperCase();
      const name = document.getElementById('res-name').value.trim();
      const statusHunian = document.getElementById('res-status').value;

      if (!houseNo || !name) return;

      appState.data.residents.push({
        id: 'KK-' + Date.now(),
        houseNo,
        blok: 'U',
        name,
        statusHunian,
        payments: {},
      });

      // Urutkan otomatis berdasarkan nomor rumah
      appState.data.residents.sort((a, b) => a.houseNo.localeCompare(b.houseNo, 'id', { numeric: true }));

      saveData();
      closeModal('modal-resident');
      renderIdentityHeader();
      renderIuranList();
      renderDashboard();
      showToast(`Warga rumah ${houseNo} berhasil ditambahkan.`);
    }

    function deleteResident(resId) {
      if (!appState.isAdmin) return;
      appState.data.residents = appState.data.residents.filter((r) => r.id !== resId);
      saveData();
      renderIdentityHeader();
      renderIuranList();
      renderDashboard();
      showToast('Data warga dihapus.');
    }
    }

    // ==================== 7. BUKU KAS & MUTASI ====================
    function renderBukuKas() {
      const filterMonth = document.getElementById('kas-filter-month').value;
      const filterType = document.getElementById('kas-filter-type').value;
      const keyword = document.getElementById('kas-search-input').value.toLowerCase().trim();

      // Urutkan kronologis naik untuk menghitung saldo berjalan yang akurat
      const sortedChrono = [...appState.data.transactions].sort(
        (a, b) => a.date.localeCompare(b.date) || a.id.localeCompare(b.id)
      );

      let runningBalance = 0;
      const withRunningBalance = sortedChrono.map((tx) => {
        if (tx.type === 'MASUK') runningBalance += Number(tx.amount);
        else runningBalance -= Number(tx.amount);
        return { ...tx, runningBalance };
      });

      // Terapkan filter tampilan
      const filtered = withRunningBalance.filter((tx) => {
        if (filterMonth !== 'ALL' && !tx.date.startsWith(filterMonth)) return false;
        if (filterType !== 'ALL' && tx.type !== filterType) return false;
        if (
          keyword &&
          !tx.desc.toLowerCase().includes(keyword) &&
          !tx.category.toLowerCase().includes(keyword)
        ) {
          return false;
        }
        return true;
      });

      // Hitung ringkasan filter
      const sumIn = filtered.filter((t) => t.type === 'MASUK').reduce((s, t) => s + Number(t.amount), 0);
      const sumOut = filtered.filter((t) => t.type === 'KELUAR').reduce((s, t) => s + Number(t.amount), 0);
      document.getElementById('kas-summary-in').textContent = formatRupiah(sumIn);
      document.getElementById('kas-summary-out').textContent = formatRupiah(sumOut);
      document.getElementById('kas-summary-net').textContent = formatRupiah(sumIn - sumOut);

      // Tampilkan terbaru di atas tabel
      const displayRows = [...filtered].reverse();
      const tbody = document.getElementById('kas-table-body');

      // Toggle kolom aksi admin
      document.querySelectorAll('.admin-only-col').forEach((el) => {
        if (appState.isAdmin) el.classList.remove('hidden');
        else el.classList.add('hidden');
      });

      if (displayRows.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="7" class="py-10 text-center text-slate-400">
              Tidak ada transaksi yang sesuai dengan filter pencarian.
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = displayRows
        .map((tx) => {
          const isMasuk = tx.type === 'MASUK';
          return `
            <tr class="hover:bg-slate-50/90 transition">
              <td class="py-3.5 px-4 whitespace-nowrap text-slate-600 font-medium">${formatDateIndo(tx.date)}</td>
              <td class="py-3.5 px-4 whitespace-nowrap">
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-lg text-[11px] font-semibold ${
                  isMasuk ? 'bg-emerald-50 text-emerald-700 border border-emerald-200/60' : 'bg-slate-100 text-slate-700 border border-slate-200/80'
                }">
                  ${tx.category}
                </span>
              </td>
              <td class="py-3.5 px-4 text-slate-800 font-medium min-w-[200px]">${tx.desc}</td>
              <td class="py-3.5 px-4 text-right whitespace-nowrap font-semibold text-emerald-600">
                ${isMasuk ? formatRupiah(tx.amount) : '-'}
              </td>
              <td class="py-3.5 px-4 text-right whitespace-nowrap font-semibold text-rose-600">
                ${!isMasuk ? formatRupiah(tx.amount) : '-'}
              </td>
              <td class="py-3.5 px-4 text-right whitespace-nowrap font-bold text-slate-800">
                ${formatRupiah(tx.runningBalance)}
              </td>
              <td class="py-3.5 px-4 text-center no-print ${appState.isAdmin ? '' : 'hidden'}">
                <button onclick="deleteTransaction('${tx.id}')" title="Hapus Transaksi" class="p-1.5 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition cursor-pointer">
                  <i class="fa-solid fa-trash-can"></i>
                </button>
              </td>
            </tr>
          `;
        })
        .join('');
    }

    function openTxModal() {
      document.getElementById('tx-date').value = new Date().toISOString().split('T')[0];
      document.getElementById('tx-amount').value = '';
      document.getElementById('tx-desc').value = '';
      updateCategoryOptions();
      openModal('modal-tx');
    }

    function updateCategoryOptions() {
      const type = document.querySelector('input[name="tx-type"]:checked').value;
      const catSelect = document.getElementById('tx-category');
      const list = type === 'MASUK' ? CATEGORIES_IN : CATEGORIES_OUT;
      catSelect.innerHTML = list.map((c) => `<option value="${c}">${c}</option>`).join('');
    }

    function submitNewTransaction(e) {
      e.preventDefault();
      if (!appState.isAdmin) return;

      const type = document.querySelector('input[name="tx-type"]:checked').value;
      const date = document.getElementById('tx-date').value;
      const category = document.getElementById('tx-category').value;
      const amount = parseInt(document.getElementById('tx-amount').value, 10);
      const desc = document.getElementById('tx-desc').value.trim();

      if (!amount || amount <= 0) return;

      const newTx = {
        id: 'TX-' + Date.now(),
        date,
        type,
        category,
        desc,
        amount,
      };

      appState.data.transactions.push(newTx);
      saveData();
      closeModal('modal-tx');
      renderBukuKas();
      renderDashboard();
      showToast('Transaksi kas berhasil dicatat.');
    }

    function deleteTransaction(txId) {
      if (!appState.isAdmin) return;
      appState.data.transactions = appState.data.transactions.filter((t) => t.id !== txId);
      saveData();
      renderBukuKas();
      renderDashboard();
      showToast('Catatan transaksi dihapus.');
    }

    function exportKasToCSV() {
      const sortedChrono = [...appState.data.transactions].sort(
        (a, b) => a.date.localeCompare(b.date) || a.id.localeCompare(b.id)
      );
      let running = 0;
      const rows = [
        ['Tanggal', 'Jenis', 'Kategori', 'Keterangan', 'Pemasukan (Rp)', 'Pengeluaran (Rp)', 'Saldo Berjalan (Rp)'],
      ];

      sortedChrono.forEach((tx) => {
        const masuk = tx.type === 'MASUK' ? Number(tx.amount) : 0;
        const keluar = tx.type === 'KELUAR' ? Number(tx.amount) : 0;
        running += masuk - keluar;
        rows.push([
          tx.date,
          tx.type,
          `"${tx.category}"`,
          `"${tx.desc.replace(/"/g, '""')}"`,
          masuk,
          keluar,
          running,
        ]);
      });

      const csvContent = 'data:text/csv;charset=utf-8,' + rows.map((e) => e.join(',')).join('\n');
      const encodedUri = encodeURI(csvContent);
      const link = document.createElement('a');
      link.setAttribute('href', encodedUri);
      link.setAttribute('download', `Laporan_Kas_${appState.data.settings.rtName.replace(/[^a-zA-Z0-9]/g, '_')}.csv`);
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      showToast('File CSV Laporan Kas berhasil diunduh.');
    }

    // ==================== 8. STATUS IURAN 140 KK ====================
    function setIuranStatusFilter(status) {
      appState.iuranStatusFilter = status;
      document.querySelectorAll('.iuran-status-pill').forEach((btn) => {
        const isCurrent = btn.getAttribute('data-status-filter') === status;
        if (isCurrent) {
          btn.classList.add('bg-white', 'text-slate-900', 'shadow-sm');
          btn.classList.remove('text-slate-600');
        } else {
          btn.classList.remove('bg-white', 'text-slate-900', 'shadow-sm');
          btn.classList.add('text-slate-600');
        }
      });
      renderIuranList();
    }

    function renderIuranList() {
      const selMonth = appState.selectedMonth;
      const filterBlok = document.getElementById('iuran-filter-blok').value;
      const keyword = document.getElementById('iuran-search-input').value.toLowerCase().trim();
      const statusFilter = appState.iuranStatusFilter;
      const nominal = appState.data.settings.iuranAmount;

      const allResidents = appState.data.residents;
      const totalLunas = allResidents.filter((r) => r.payments[selMonth]).length;
      const totalBelum = allResidents.length - totalLunas;

      document.getElementById('iuran-badge-stats').textContent = `${totalLunas} / ${allResidents.length} Lunas`;
      document.getElementById('pill-count-lunas').textContent = totalLunas;
      document.getElementById('pill-count-belum').textContent = totalBelum;

      const filtered = allResidents.filter((r) => {
        const isPaid = !!r.payments[selMonth];
        if (filterBlok !== 'ALL' && r.blok !== filterBlok) return false;
        if (statusFilter === 'LUNAS' && !isPaid) return false;
        if (statusFilter === 'BELUM' && isPaid) return false;
        if (
          keyword &&
          !r.houseNo.toLowerCase().includes(keyword) &&
          !r.name.toLowerCase().includes(keyword)
        ) {
          return false;
        }
        return true;
      });

      const tbody = document.getElementById('iuran-table-body');
      if (filtered.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="5" class="py-10 text-center text-slate-400">
              Data warga tidak ditemukan untuk filter/pencarian tersebut.
            </td>
          </tr>
        `;
        return;
      }

      tbody.innerHTML = filtered
        .map((r) => {
          const isPaid = !!r.payments[selMonth];
          let statusCellHtml = '';

          if (appState.isAdmin) {
            statusCellHtml = `
              <button onclick="toggleResidentPayment('${r.id}')" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold transition cursor-pointer shadow-2xs ${
                isPaid
                  ? 'bg-emerald-100 text-emerald-800 hover:bg-emerald-200 border border-emerald-300'
                  : 'bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200'
              }">
                <i class="fa-solid ${isPaid ? 'fa-circle-check text-emerald-600' : 'fa-clock text-rose-500'}"></i>
                <span>${isPaid ? 'Lunas' : 'Belum Bayar'}</span>
              </button>
            `;
          } else {
            statusCellHtml = `
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold ${
                isPaid
                  ? 'bg-emerald-50 text-emerald-700 border border-emerald-200/80'
                  : 'bg-amber-50 text-amber-700 border border-amber-200/80'
              }">
                <i class="fa-solid ${isPaid ? 'fa-check' : 'fa-hourglass-half'} text-[10px]"></i>
                <span>${isPaid ? 'Lunas' : 'Belum Bayar'}</span>
              </span>
            `;
          }

          return `
            <tr class="hover:bg-slate-50/90 transition">
              <td class="py-3 px-4 font-bold text-slate-900 whitespace-nowrap">
                <span class="inline-block px-2.5 py-1 rounded-lg bg-slate-100 text-slate-800 text-xs font-extrabold">
                  ${r.houseNo}
                </span>
              </td>
              <td class="py-3 px-4 font-medium text-slate-800">${r.name}</td>
              <td class="py-3 px-4 hidden sm:table-cell text-xs text-slate-500">${r.statusHunian}</td>
              <td class="py-3 px-4 text-slate-600 whitespace-nowrap">${formatRupiah(nominal)}</td>
              <td class="py-3 px-4 text-right sm:text-center whitespace-nowrap">${statusCellHtml}</td>
            </tr>
          `;
        })
        .join('');
    }

    function toggleResidentPayment(residentId) {
      if (!appState.isAdmin) return;
      const selMonth = appState.selectedMonth;
      const resident = appState.data.residents.find((r) => r.id === residentId);
      if (!resident) return;

      const currentStatus = !!resident.payments[selMonth];
      const nextStatus = !currentStatus;
      resident.payments[selMonth] = nextStatus;

      // Jika ditandai Lunas & checkbox otomatisasi kas aktif
      const autoKas = document.getElementById('auto-record-kas-checkbox').checked;
      if (nextStatus && autoKas) {
        const nominal = Number(appState.data.settings.iuranAmount);
        appState.data.transactions.push({
          id: 'TX-' + Date.now(),
          date: new Date().toISOString().split('T')[0],
          type: 'MASUK',
          category: 'Iuran Bulanan',
          desc: `Iuran ${getMonthLabel(selMonth)} - Rumah ${resident.houseNo} (${resident.name})`,
          amount: nominal,
        });
        showToast(`${resident.houseNo} ditandai Lunas & pemasukan dicatat ke Buku Kas.`);
      } else {
        showToast(`Status iuran ${resident.houseNo} diperbarui: ${nextStatus ? 'Lunas' : 'Belum Bayar'}.`);
      }

      saveData();
      renderIuranList();
      renderDashboard();
    }

    // ==================== 9. PENGUMUMAN & STRUKTUR PENGURUS ====================
    function renderInfoSection() {
      const annContainer = document.getElementById('announcements-list');
      const anns = appState.data.announcements;

      if (anns.length === 0) {
        annContainer.innerHTML = `
          <div class="bg-white p-8 rounded-2xl border border-slate-200/80 text-center text-slate-400 text-sm">
            Belum ada pengumuman yang diterbitkan.
          </div>
        `;
      } else {
        annContainer.innerHTML = anns
          .map(
            (ann) => `
            <article class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm space-y-2.5">
              <div class="flex items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                  <span class="text-[11px] font-bold uppercase px-2.5 py-0.5 rounded-lg bg-emerald-50 text-emerald-700 border border-emerald-200/70">
                    ${ann.tag}
                  </span>
                  <span class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${ann.date}</span>
                </div>
                ${
                  appState.isAdmin
                    ? `<button onclick="deleteAnnouncement('${ann.id}')" class="text-xs text-rose-500 hover:text-rose-700 px-2 py-1 rounded-lg hover:bg-rose-50 transition cursor-pointer">
                        <i class="fa-solid fa-trash-can"></i> Hapus
                       </button>`
                    : ''
                }
              </div>
              <h3 class="text-base font-bold text-slate-900">${ann.title}</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${ann.content}</p>
            </article>
          `
          )
          .join('');
      }

      // Render daftar pengurus
      const pengurusContainer = document.getElementById('pengurus-list');
      pengurusContainer.innerHTML = appState.data.officials
        .map(
          (off) => `
          <div class="p-3 hover:bg-slate-50 rounded-xl transition flex items-center justify-between gap-3">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-emerald-600">${off.role}</span>
              <p class="text-xs sm:text-sm font-bold text-slate-800">${off.name}</p>
              <p class="text-[11px] text-slate-500">Rumah ${off.block}</p>
            </div>
            <span class="text-xs font-medium text-slate-600 bg-slate-100 px-2.5 py-1 rounded-lg whitespace-nowrap">
              <i class="fa-brands fa-whatsapp text-emerald-600 mr-1"></i>${off.phone}
            </span>
          </div>
        `
        )
        .join('');
    }

    function openAnnouncementModal() {
      document.getElementById('ann-title').value = '';
      document.getElementById('ann-content').value = '';
      openModal('modal-announcement');
    }

    function submitNewAnnouncement(e) {
      e.preventDefault();
      if (!appState.isAdmin) return;

      const tag = document.getElementById('ann-tag').value;
      const title = document.getElementById('ann-title').value.trim();
      const content = document.getElementById('ann-content').value.trim();
      const todayStr = formatDateIndo(new Date().toISOString().split('T')[0]);

      appState.data.announcements.unshift({
        id: 'ANN-' + Date.now(),
        date: todayStr,
        tag,
        title,
        content,
      });

      saveData();
      closeModal('modal-announcement');
      renderInfoSection();
      renderDashboard();
      showToast('Pengumuman baru berhasil diterbitkan.');
    }

    function deleteAnnouncement(annId) {
      if (!appState.isAdmin) return;
      appState.data.announcements = appState.data.announcements.filter((a) => a.id !== annId);
      saveData();
      renderInfoSection();
      renderDashboard();
      showToast('Pengumuman dihapus.');
    }

    // ==================== 10. PENGATURAN & RESET DATA ====================
    function populateSettingsForm() {
      const { rtName, envName, iuranAmount, adminPin } = appState.data.settings;
      document.getElementById('set-rt-name').value = rtName;
      document.getElementById('set-env-name').value = envName;
      document.getElementById('set-iuran-amount').value = iuranAmount;
      document.getElementById('set-admin-pin').value = adminPin;
    }

    function saveSettings(e) {
      e.preventDefault();
      if (!appState.isAdmin) return;

      appState.data.settings.rtName = document.getElementById('set-rt-name').value.trim();
      appState.data.settings.envName = document.getElementById('set-env-name').value.trim();
      appState.data.settings.iuranAmount = parseInt(document.getElementById('set-iuran-amount').value, 10) || 100000;
      appState.data.settings.adminPin = document.getElementById('set-admin-pin').value.trim() || '1234';

      saveData();
      renderIdentityHeader();
      renderDashboard();
      renderIuranList();
      showToast('Pengaturan identitas & iuran RT berhasil disimpan.');
    }

    function openResetConfirmModal() {
      openModal('modal-reset');
    }

    function confirmResetData() {
      localStorage.removeItem(STORAGE_KEY);
      appState.data = createInitialCleanData();
      saveData();
      closeModal('modal-reset');
      renderIdentityHeader();
      renderDashboard();
      renderBukuKas();
      renderIuranList();
      renderInfoSection();
      if (appState.activeTab === 'pengaturan') populateSettingsForm();
      showToast('Semua data dikosongkan ke pengaturan awal Blok U (RT 00 / RW 00).');
    }

    // ==================== 11. MODAL HELPERS ====================
    function openModal(id) {
      document.getElementById(id).classList.remove('hidden');
    }

    function closeModal(id) {
      document.getElementById(id).classList.add('hidden');
    }

    // Boot Application
    window.addEventListener('DOMContentLoaded', () => {
      loadData();
      renderIdentityHeader();
      initMonthSelectors();
      updateRoleUI();
      renderDashboard();
      renderInfoSection();
    });
  </script>
</body>
</html>
```