<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Okha Trans & Travel - Mamasa Makassar PP</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        navy: {
                            800: '#0a2d5a',
                            900: '#061d3b',
                            950: '#041226',
                        },
                        gold: {
                            400: '#facc15',
                            500: '#eab308',
                            600: '#ca8a04',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Kustomisasi tampilan mirip aplikasi mobile */
        body {
            background-color: #e2e8f0;
            -webkit-tap-highlight-color: transparent;
        }
        
        /* Container aplikasi agar terlihat proporsional di desktop maupun mobile */
        .app-shell {
            max-width: 480px;
            min-height: 100vh;
            margin: 0 auto;
            background-color: #f8fafc;
            position: relative;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
            padding-bottom: 84px; /* Ruang untuk bottom navigation */
        }

        /* Animasi transisi antar tab */
        .tab-content {
            display: none;
            animation: fadeIn 0.25s ease-out;
        }
        .tab-content.active {
            display: block;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Menyembunyikan scrollbar untuk estetika mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Motif struk / e-tiket bergerigi */
        .ticket-divider {
            position: relative;
            border-top: 2px dashed #cbd5e1;
        }
        .ticket-divider::before,
        .ticket-divider::after {
            content: '';
            position: absolute;
            top: -10px;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background-color: #f8fafc;
        }
        .ticket-divider::before { left: -26px; }
        .ticket-divider::after { right: -26px; }
    </style>
</head>
<body class="text-slate-800 antialiased">

    <div class="app-shell overflow-x-hidden">
        
        <!-- HEADER / BANNER UTAMA -->
        <header class="bg-gradient-to-br from-navy-900 via-navy-800 to-blue-900 text-white pt-6 pb-8 px-5 rounded-b-[2rem] shadow-lg relative overflow-hidden">
            <!-- Dekorasi latar belakang -->
            <div class="absolute -top-10 -right-10 w-36 h-36 bg-gold-400 opacity-15 rounded-full blur-2xl"></div>
            <div class="absolute bottom-0 left-0 w-28 h-28 bg-blue-400 opacity-10 rounded-full blur-xl"></div>
            
            <div class="relative z-10 flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-gold-400 to-gold-500 text-navy-900 flex items-center justify-center shadow-md">
                        <i class="fa-solid fa-van-shuttle text-2xl"></i>
                    </div>
                    <div>
                        <h1 class="text-xl font-extrabold tracking-tight leading-tight">
                            Okha Trans <span class="text-gold-400">&amp; Travel</span>
                        </h1>
                        <p class="text-xs text-blue-100 font-medium mt-0.5">
                            Travel Eksekutif Rute Mamasa - Makassar PP
                        </p>
                    </div>
                </div>
                <button onclick="switchTab('info')" title="Informasi Tarif" class="w-9 h-9 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center transition">
                    <i class="fa-solid fa-bell text-gold-400 text-sm"></i>
                </button>
            </div>

            <!-- Badge Rute Cepat -->
            <div class="relative z-10 mt-5 bg-white/10 backdrop-blur-sm border border-white/15 rounded-2xl p-3 flex items-center justify-between">
                <div class="flex items-center gap-2 text-xs font-semibold">
                    <i class="fa-solid fa-location-dot text-gold-400"></i>
                    <span>Mamasa</span>
                    <i class="fa-solid fa-right-left text-blue-300 mx-1 text-[10px]"></i>
                    <span>Makassar</span>
                </div>
                <span class="bg-gold-400 text-navy-900 text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider">
                    Antar Jemput Alamat
                </span>
            </div>
        </header>

        <!-- KONTEN UTAMA -->
        <main class="px-4 -mt-4 relative z-20">

            <!-- ========================================== -->
            <!-- TAB 1: BERANDA (DAFTAR RUTE & TARIF)       -->
            <!-- ========================================== -->
            <section id="tab-home" class="tab-content active space-y-4">
                
                <!-- Pengumuman Ringkas Penyesuaian Tarif -->
                <div onclick="switchTab('info')" class="cursor-pointer bg-amber-50 border border-amber-200 rounded-2xl p-3.5 shadow-sm flex items-start gap-3 hover:bg-amber-100/70 transition">
                    <div class="w-8 h-8 rounded-xl bg-gold-400 text-navy-900 flex items-center justify-center shrink-0 mt-0.5">
                        <i class="fa-solid fa-bullhorn text-sm"></i>
                    </div>
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-navy-900">Informasi Penyesuaian Tarif</p>
                        <p class="text-[11px] text-slate-600 line-clamp-2 mt-0.5 leading-relaxed">
                            Tarif resmi terbaru rute Mamasa - Makassar PP
                        </p>
                    </div>
                    <i class="fa-solid fa-chevron-right text-amber-500 text-xs self-center"></i>
                </div>

                <!-- Filter Arah & Pencarian -->
                <div class="bg-white rounded-2xl p-3.5 shadow-sm border border-slate-100 space-y-3">
                    <!-- Toggle Arah Perjalanan -->
                    <div class="grid grid-cols-2 gap-1.5 bg-slate-100 p-1 rounded-xl">
                        <button id="dir-mamasa" onclick="setDirection('from_mamasa')" class="py-2 px-2 rounded-lg text-xs font-bold transition bg-navy-800 text-white shadow-sm">
                            <i class="fa-solid fa-plane-departure mr-1 text-gold-400"></i> Mamasa → Makassar
                        </button>
                        <button id="dir-balik" onclick="setDirection('to_mamasa')" class="py-2 px-2 rounded-lg text-xs font-semibold transition text-slate-600 hover:text-navy-800">
                            <i class="fa-solid fa-plane-arrival mr-1"></i> Makassar → Mamasa
                        </button>
                    </div>

                    <!-- Kolom Pencarian -->
                    <div class="relative">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                        <input 
                            type="text" 
                            id="search-route" 
                            oninput="renderRoutes()" 
                            placeholder="Cari kota tujuan (mis: Pare pare, Gowa)..." 
                            class="w-full pl-9 pr-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs font-medium focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800 transition"
                        >
                    </div>
                </div>

                <!-- Daftar Kartu Rute & Tarif -->
                <div class="flex items-center justify-between px-1">
                    <h2 class="text-sm font-extrabold text-navy-900 flex items-center gap-2">
                        <i class="fa-solid fa-coins text-gold-500"></i> Daftar Rute &amp; Tarif Resmi
                    </h2>
                    <span id="route-count" class="text-[11px] font-semibold text-slate-500 bg-slate-200/70 px-2 py-0.5 rounded-full">8 Rute</span>
                </div>

                <div id="routes-container" class="space-y-3 pb-4">
                    <!-- Dirender oleh JavaScript -->
                </div>

            </section>

            <!-- ========================================== -->
            <!-- TAB 2: FORMULIR PEMESANAN TIKET            -->
            <!-- ========================================== -->
            <section id="tab-book" class="tab-content space-y-4 pb-6">
                <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100">
                    <div class="flex items-center gap-2.5 mb-4 pb-3 border-b border-slate-100">
                        <div class="w-9 h-9 rounded-xl bg-navy-800 text-gold-400 flex items-center justify-center">
                            <i class="fa-solid fa-ticket text-base"></i>
                        </div>
                        <div>
                            <h2 class="text-sm font-extrabold text-navy-900">Formulir Pemesanan Tiket</h2>
                            <p class="text-[11px] text-slate-500">Lengkapi data perjalanan Anda dengan benar</p>
                        </div>
                    </div>

                    <form id="booking-form" onsubmit="handleBookingSubmit(event)" class="space-y-3.5">
                        
                        <!-- Arah & Rute -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Arah Perjalanan</label>
                            <select id="book-direction" onchange="populateRouteSelect(); updateTotal()" class="w-full p-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs font-semibold text-navy-900 focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800">
                                <option value="from_mamasa">Mamasa → Makassar</option>
                                <option value="to_mamasa">Makassar → Mamasa</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Pilih Rute / Tujuan <span class="text-red-500">*</span></label>
                            <select id="book-route" onchange="updateTotal()" required class="w-full p-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs font-semibold text-navy-900 focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800">
                                <!-- Diisi otomatis oleh JS -->
                            </select>
                        </div>

                        <!-- Jumlah Penumpang -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Jumlah Penumpang / Kursi <span class="text-red-500">*</span></label>
                            <div class="flex items-center gap-3">
                                <button type="button" onclick="adjustPassengers(-1)" class="w-10 h-10 rounded-xl bg-slate-100 hover:bg-slate-200 text-navy-900 font-bold flex items-center justify-center transition">
                                    <i class="fa-solid fa-minus"></i>
                                </button>
                                <input type="number" id="book-passengers" value="1" min="1" max="10" readonly class="flex-1 text-center py-2 bg-slate-50 border border-slate-200 rounded-xl text-sm font-extrabold text-navy-900">
                                <button type="button" onclick="adjustPassengers(1)" class="w-10 h-10 rounded-xl bg-navy-800 hover:bg-navy-900 text-gold-400 font-bold flex items-center justify-center transition">
                                    <i class="fa-solid fa-plus"></i>
                                </button>
                            </div>
                        </div>

                        <!-- Tanggal & Jam Keberangkatan -->
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Tanggal Berangkat <span class="text-red-500">*</span></label>
                                <input type="date" id="book-date" onchange="handleDateChange()" required class="w-full p-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs font-medium focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Jam Keberangkatan <span class="text-red-500">*</span></label>
                                <select id="book-time" required class="w-full p-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs font-medium focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800">
                                    <option value="Pagi (08:00 WITA)">Pagi (08:00 WITA)</option>
                                    <option value="Malam (19:00 WITA)" selected>Malam (19:00 WITA)</option>
                                </select>
                            </div>
                        </div>

                        <!-- DENAH PEMILIHAN KURSI (3 BARIS) -->
                        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 space-y-3">
                            <div class="flex items-center justify-between">
                                <div>
                                    <label class="block text-xs font-extrabold text-navy-900">Pilih Kursi Penumpang <span class="text-red-500">*</span></label>
                                    <p class="text-[10px] text-slate-500">Klik kursi yang tersedia sesuai tanggal berangkat</p>
                                </div>
                                <span id="seat-selected-badge" class="bg-navy-800 text-gold-400 text-[10px] font-bold px-2.5 py-1 rounded-full">
                                    0 Dipilih
                                </span>
                            </div>

                            <!-- Legenda Status Kursi -->
                            <div class="flex items-center justify-between text-[10px] font-semibold text-slate-600 bg-white px-2.5 py-1.5 rounded-xl border border-slate-100">
                                <div class="flex items-center gap-1.5">
                                    <span class="w-3.5 h-3.5 rounded bg-white border-2 border-navy-800/40 inline-block"></span> Tersedia
                                </div>
                                <div class="flex items-center gap-1.5">
                                    <span class="w-3.5 h-3.5 rounded bg-gold-400 border-2 border-navy-900 inline-block"></span> Dipilih
                                </div>
                                <div class="flex items-center gap-1.5">
                                    <span class="w-3.5 h-3.5 rounded bg-red-100 border-2 border-red-300 inline-block"></span> Terisi
                                </div>
                            </div>

                            <!-- Visualisasi Kabin Mobil -->
                            <div class="bg-white border-2 border-slate-200 rounded-3xl p-3 relative shadow-inner">
                                <div class="text-center mb-2.5">
                                    <span class="inline-block bg-slate-100 text-slate-500 text-[9px] font-extrabold px-3 py-0.5 rounded-full uppercase tracking-widest">
                                        <i class="fa-solid fa-car-side mr-1"></i> Bagian Depan Mobil
                                    </span>
                                </div>

                                <div id="seat-map-container" class="space-y-2.5">
                                    <!-- Dirender otomatis oleh JavaScript -->
                                </div>

                                <div class="text-center mt-2.5">
                                    <span class="inline-block bg-slate-100 text-slate-400 text-[9px] font-bold px-3 py-0.5 rounded-full uppercase tracking-widest">
                                        Bagasi / Belakang
                                    </span>
                                </div>
                            </div>

                            <!-- Ringkasan Kursi Terpilih & Tombol Reset Admin -->
                            <div class="flex items-center justify-between gap-2 pt-1">
                                <p class="text-[11px] text-slate-600 truncate">
                                    <span class="font-bold text-navy-900">Kursi:</span>
                                    <span id="selected-seats-text" class="text-slate-500 italic">Belum ada kursi dipilih</span>
                                </p>
                                <button type="button" onclick="resetSeatsForSelectedDate()" class="shrink-0 text-[10px] font-bold text-red-500 hover:text-red-700 bg-red-50 hover:bg-red-100 px-2 py-1 rounded-lg transition">
                                    <i class="fa-solid fa-rotate-left mr-0.5"></i> Reset Kursi (Admin)
                                </button>
                            </div>
                        </div>

                        <!-- Data Penumpang -->
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Nama Lengkap Penumpang <span class="text-red-500">*</span></label>
                            <input type="text" id="book-name" required placeholder="Contoh: Budi Santoso" class="w-full p-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Nomor WhatsApp / HP <span class="text-red-500">*</span></label>
                            <input type="tel" id="book-phone" required placeholder="Contoh: 081234567890" class="w-full p-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Alamat Penjemputan <span class="text-red-500">*</span></label>
                            <textarea id="book-pickup" rows="2" required placeholder="Masukkan alamat lengkap / patokan jemput..." class="w-full p-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800 resize-none"></textarea>
                        </div>

                        <!-- Titik Lokasi Penjemputan (Google Maps) -->
                        <div class="bg-blue-50/70 border border-blue-100 rounded-xl p-3 space-y-2">
                            <label class="block text-xs font-bold text-navy-900 flex items-center gap-1.5">
                                <i class="fa-solid fa-location-crosshairs text-blue-600"></i> Titik Lokasi Penjemputan (Maps)
                            </label>
                            <input type="text" id="book-pickup-maps" placeholder="Contoh: Rumah / Kantor / Jl. Poros Mamasa atau link Maps" class="w-full p-2.5 bg-white border border-slate-200 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800">
                            <div class="flex gap-2">
                                <button type="button" onclick="getCurrentGPSLocation()" class="flex-1 py-2 px-2.5 bg-navy-800 hover:bg-navy-900 text-gold-400 text-[11px] font-bold rounded-xl flex items-center justify-center gap-1.5 transition">
                                    <i class="fa-solid fa-crosshairs"></i> Ambil GPS Saya
                                </button>
                                <button type="button" onclick="openMapsSearch('pickup')" class="flex-1 py-2 px-2.5 bg-white hover:bg-slate-50 border border-slate-200 text-navy-900 text-[11px] font-bold rounded-xl flex items-center justify-center gap-1.5 transition">
                                    <i class="fa-solid fa-map-location-dot text-blue-600"></i> Buka Maps
                                </button>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Alamat Pengantaran / Tujuan <span class="text-red-500">*</span></label>
                            <textarea id="book-dropoff" rows="2" required placeholder="Masukkan alamat tujuan / terminal / bandara..." class="w-full p-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800 resize-none"></textarea>
                        </div>

                        <!-- Titik Lokasi Pengantaran (Google Maps) -->
                        <div class="bg-amber-50/70 border border-amber-100 rounded-xl p-3 space-y-2">
                            <label class="block text-xs font-bold text-navy-900 flex items-center gap-1.5">
                                <i class="fa-solid fa-map-pin text-gold-600"></i> Titik Lokasi Pengantaran (Maps)
                            </label>
                            <input type="text" id="book-dropoff-maps" placeholder="Contoh: Bandara Sultan Hasanuddin / Alamat tujuan" class="w-full p-2.5 bg-white border border-slate-200 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800">
                            <button type="button" onclick="openMapsSearch('dropoff')" class="w-full py-2 px-2.5 bg-white hover:bg-slate-50 border border-slate-200 text-navy-900 text-[11px] font-bold rounded-xl flex items-center justify-center gap-1.5 transition">
                                <i class="fa-solid fa-magnifying-glass-location text-gold-600"></i> Cek di Maps
                            </button>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Catatan Tambahan <span class="text-slate-400 font-normal">(Opsional)</span></label>
                            <input type="text" id="book-notes" placeholder="Misal: Bawa 2 koper besar, kursi depan..." class="w-full p-2.5 bg-slate-50 border border-slate-200 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-navy-800/20 focus:border-navy-800">
                        </div>

                        <!-- ========================================== -->
                        <!-- FITUR BARU: METODE PEMBAYARAN              -->
                        <!-- ========================================== -->
                        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 space-y-3">
                            <div>
                                <label class="block text-xs font-extrabold text-navy-900 flex items-center gap-1.5">
                                    <i class="fa-solid fa-wallet text-gold-500"></i> Metode Pembayaran <span class="text-red-500">*</span>
                                </label>
                                <p class="text-[10px] text-slate-500 mt-0.5">Pilih metode pembayaran yang Anda inginkan</p>
                            </div>

                            <!-- Opsi Pilihan Radio/Card -->
                            <div class="space-y-2">
                                <!-- 1. QRIS Okha Trans -->
                                <label class="flex items-start gap-3 p-3 bg-white border-2 border-navy-800 rounded-xl cursor-pointer transition hover:bg-blue-50/40" id="pay-card-qris">
                                    <input type="radio" name="payment_method" value="QRIS Okha Trans" checked onchange="handlePaymentChange()" class="mt-0.5 accent-navy-800 w-4 h-4">
                                    <div class="flex-1 min-w-0">
                                        <div class="flex items-center justify-between gap-2">
                                            <span class="text-xs font-extrabold text-navy-900">QRIS Okha Trans</span>
                                            <span class="bg-red-600 text-white text-[9px] font-black px-2 py-0.5 rounded uppercase tracking-wider">QRIS</span>
                                        </div>
                                        <p class="text-[10px] text-slate-500 mt-0.5">NMID: <span class="font-bold text-slate-700">ID1025448638094</span> • A01</p>
                                    </div>
                                </label>

                                <!-- 2. Transfer Bank SeaBank -->
                                <label class="flex items-start gap-3 p-3 bg-white border-2 border-slate-200 rounded-xl cursor-pointer transition hover:bg-blue-50/40" id="pay-card-seabank">
                                    <input type="radio" name="payment_method" value="Transfer SeaBank (9015 9265 5296 a.n. Banus Anugrah Okha Putra)" onchange="handlePaymentChange()" class="mt-0.5 accent-navy-800 w-4 h-4">
                                    <div class="flex-1 min-w-0">
                                        <div class="flex items-center justify-between gap-2">
                                            <span class="text-xs font-extrabold text-navy-900">Transfer Bank SeaBank</span>
                                            <span class="bg-orange-500 text-white text-[9px] font-black px-2 py-0.5 rounded uppercase tracking-wider">SeaBank</span>
                                        </div>
                                        <p class="text-[10px] text-slate-500 mt-0.5">a.n. <span class="font-bold text-slate-700">Banus Anugrah Okha Putra</span></p>
                                    </div>
                                </label>

                                <!-- 3. Bayar di Tempat (Cash) -->
                                <label class="flex items-start gap-3 p-3 bg-white border-2 border-slate-200 rounded-xl cursor-pointer transition hover:bg-blue-50/40" id="pay-card-cash">
                                    <input type="radio" name="payment_method" value="Bayar di Tempat (Cash / ke Supir)" onchange="handlePaymentChange()" class="mt-0.5 accent-navy-800 w-4 h-4">
                                    <div class="flex-1 min-w-0">
                                        <div class="flex items-center justify-between gap-2">
                                            <span class="text-xs font-extrabold text-navy-900">Bayar di Tempat (Cash)</span>
                                            <span class="bg-emerald-600 text-white text-[9px] font-black px-2 py-0.5 rounded uppercase tracking-wider">Tunai</span>
                                        </div>
                                        <p class="text-[10px] text-slate-500 mt-0.5">Bayar langsung kepada supir saat penjemputan</p>
                                    </div>
                                </label>
                            </div>

                            <!-- PANEL DETAIL: QRIS -->
                            <div id="payment-detail-qris" class="bg-white border border-slate-200 rounded-2xl p-3.5 shadow-sm text-center space-y-2.5">
                                <div class="flex items-center justify-between border-b border-slate-100 pb-2">
                                    <div class="flex items-center gap-1.5">
                                        <span class="font-black text-sm tracking-tight text-slate-900">QRIS</span>
                                        <span class="text-[8px] font-bold text-slate-500 leading-tight text-left border-l border-slate-300 pl-1.5">QR Code Standar<br>Pembayaran Nasional</span>
                                    </div>
                                    <span class="text-[9px] font-black text-red-600 bg-red-50 border border-red-200 px-2 py-0.5 rounded">GPN</span>
                                </div>

                                <div>
                                    <p class="text-sm font-extrabold text-navy-900">Okha Trans</p>
                                    <p class="text-[11px] font-semibold text-slate-600">NMID : ID1025448638094</p>
                                    <p class="text-[10px] font-bold text-slate-400">A01</p>
                                </div>

                                <!-- Canvas QR Code yang digenerate langsung agar tajam & tidak broken -->
                                <div class="flex justify-center">
                                    <div class="p-2.5 bg-white border-2 border-slate-900 rounded-xl shadow-sm inline-block">
                                        <canvas id="qris-canvas" width="160" height="160" class="w-40 h-40 block"></canvas>
                                    </div>
                                </div>

                                <p class="text-[10px] font-extrabold text-slate-700 tracking-wide uppercase">Satu QRIS Untuk Semua</p>

                                <div class="bg-slate-50 rounded-xl p-2 text-[10px] text-slate-600 flex items-center justify-center gap-2 font-semibold">
                                    <span><i class="fa-solid fa-mobile-screen-button text-red-500 mr-0.5"></i> Buka App QRIS</span>
                                    <i class="fa-solid fa-chevron-right text-[8px] text-slate-400"></i>
                                    <span><i class="fa-solid fa-qrcode text-red-500 mr-0.5"></i> Scan &amp; Cek</span>
                                    <i class="fa-solid fa-chevron-right text-[8px] text-slate-400"></i>
                                    <span><i class="fa-solid fa-circle-check text-emerald-500 mr-0.5"></i> Bayar</span>
                                </div>

                                <button type="button" onclick="downloadQRIS()" class="w-full py-2 bg-navy-800 hover:bg-navy-900 text-gold-400 text-[11px] font-bold rounded-xl flex items-center justify-center gap-1.5 transition">
                                    <i class="fa-solid fa-download"></i> Simpan / Lihat QRIS
                                </button>
                            </div>

                            <!-- PANEL DETAIL: SEABANK -->
                            <div id="payment-detail-seabank" class="hidden bg-gradient-to-br from-orange-50 to-amber-50 border border-orange-200 rounded-2xl p-3.5 shadow-sm space-y-2.5">
                                <div class="flex items-center justify-between">
                                    <div class="flex items-center gap-2">
                                        <div class="w-8 h-8 rounded-lg bg-orange-500 text-white flex items-center justify-center font-black text-xs shadow-sm">
                                            <i class="fa-solid fa-building-columns"></i>
                                        </div>
                                        <div>
                                            <p class="text-xs font-extrabold text-slate-900">SeaBank Indonesia</p>
                                            <p class="text-[10px] text-slate-500">a.n. Banus Anugrah Okha Putra</p>
                                        </div>
                                    </div>
                                    <span class="text-[10px] font-bold text-orange-600 bg-white px-2 py-0.5 rounded-full border border-orange-200">Transfer</span>
                                </div>

                                <div class="bg-white border border-orange-200 rounded-xl p-3 flex items-center justify-between gap-2">
                                    <div>
                                        <p class="text-[9px] font-bold text-slate-400 uppercase tracking-wider">Nomor Rekening</p>
                                        <p class="text-base font-extrabold text-navy-900 tracking-wider font-mono">9015 9265 5296</p>
                                    </div>
                                    <button type="button" onclick="copyRekening('901592655296')" class="shrink-0 bg-orange-500 hover:bg-orange-600 text-white text-[11px] font-bold px-3 py-2 rounded-xl flex items-center gap-1.5 shadow-sm transition active:scale-95">
                                        <i class="fa-regular fa-copy"></i> Salin
                                    </button>
                                </div>

                                <p class="text-[10px] text-orange-800 bg-white/70 p-2 rounded-lg border border-orange-100 leading-relaxed">
                                    <i class="fa-solid fa-circle-info mr-1 text-orange-500"></i> Setelah transfer, mohon <strong>simpan bukti transfer</strong> dan kirimkan ke WhatsApp admin saat konfirmasi.
                                </p>
                            </div>

                            <!-- PANEL DETAIL: CASH -->
                            <div id="payment-detail-cash" class="hidden bg-emerald-50 border border-emerald-200 rounded-2xl p-3.5 shadow-sm">
                                <p class="text-[11px] text-emerald-800 font-medium leading-relaxed">
                                    <i class="fa-solid fa-hand-holding-dollar text-emerald-600 mr-1.5"></i> Anda dapat membayar secara <strong>tunai (cash)</strong> langsung kepada supir saat penjemputan di lokasi Anda.
                                </p>
                            </div>
                        </div>

                        <!-- Kotak Total Harga -->
                        <div class="bg-navy-900 text-white rounded-2xl p-4 mt-2 flex items-center justify-between shadow-md">
                            <div>
                                <p class="text-[11px] text-blue-200">Total Estimasi Tarif</p>
                                <p id="book-price-detail" class="text-[10px] text-slate-300 mt-0.5">1 kursi × Rp 300.000</p>
                            </div>
                            <div class="text-right">
                                <p id="book-total-display" class="text-xl font-extrabold text-gold-400 tracking-tight">Rp 300.000</p>
                            </div>
                        </div>

                        <button type="submit" class="w-full py-3.5 bg-gradient-to-r from-gold-400 to-gold-500 hover:from-gold-500 hover:to-gold-600 text-navy-950 font-extrabold text-sm rounded-2xl shadow-lg shadow-gold-500/25 flex items-center justify-center gap-2 transition active:scale-[0.98]">
                            <i class="fa-brands fa-whatsapp text-lg"></i> Kirim Pesanan via WhatsApp
                        </button>
                    </form>
                </div>
            </section>

            <!-- ========================================== -->
            <!-- TAB 3: PESANAN SAYA (RIWAYAT E-TIKET)      -->
            <!-- ========================================== -->
            <section id="tab-history" class="tab-content space-y-4 pb-6">
                <div class="flex items-center justify-between px-1">
                    <div>
                        <h2 class="text-sm font-extrabold text-navy-900 flex items-center gap-2">
                            <i class="fa-solid fa-receipt text-gold-500"></i> Pesanan Saya
                        </h2>
                        <p class="text-[11px] text-slate-500">Riwayat e-tiket tersimpan di perangkat ini</p>
                    </div>
                    <button id="btn-clear-history" onclick="confirmClearHistory()" class="hidden text-[11px] font-semibold text-red-500 hover:text-red-700 bg-red-50 px-2.5 py-1 rounded-lg transition">
                        <i class="fa-regular fa-trash-can mr-1"></i> Hapus Semua
                    </button>
                </div>

                <div id="history-container" class="space-y-3">
                    <!-- Dirender oleh JavaScript -->
                </div>
            </section>

            <!-- ========================================== -->
            <!-- TAB 4: INFORMASI & FASILITAS               -->
            <!-- ========================================== -->
            <section id="tab-info" class="tab-content space-y-4 pb-6">
                
                <!-- Kartu Pemberitahuan Resmi (Layanan Carter & Rental) -->
                <div class="bg-gradient-to-br from-navy-900 to-navy-800 text-white rounded-2xl p-4 shadow-md border border-gold-400/30 relative overflow-hidden">
                    <div class="absolute -top-6 -right-6 w-24 h-24 bg-gold-400 opacity-15 rounded-full blur-xl"></div>
                    <div class="flex items-center gap-3 mb-3 relative z-10">
                        <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-gold-400 to-gold-500 text-navy-950 flex items-center justify-center shrink-0 shadow-md">
                            <i class="fa-solid fa-car-side text-xl"></i>
                        </div>
                        <div>
                            <span class="bg-gold-400 text-navy-950 text-[10px] font-extrabold px-2.5 py-0.5 rounded-full uppercase tracking-wider">
                                Layanan Carter &amp; Rental
                            </span>
                            <h3 class="text-sm font-extrabold text-white mt-1">Pemberitahuan Resmi</h3>
                        </div>
                    </div>
                    <div class="bg-white/10 backdrop-blur-sm border-l-4 border-gold-400 p-3.5 rounded-r-xl relative z-10">
                        <p class="text-sm text-white leading-relaxed font-bold">
                            "Kami juga melayani carter dan Rental Luar Maupun dalam kota"
                        </p>
                    </div>
                    <p class="text-[11px] text-blue-100 mt-3 text-center italic relative z-10">
                        Tersedia armada nyaman dengan harga bersahabat untuk kebutuhan perjalanan keluarga, dinas, maupun wisata Anda.
                    </p>
                </div>

                <!-- Fasilitas Armada -->
                <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100">
                    <h3 class="text-sm font-extrabold text-navy-900 mb-3 flex items-center gap-2">
                        <i class="fa-solid fa-star text-gold-500"></i> Fasilitas Unggulan
                    </h3>
                    <div class="grid grid-cols-2 gap-2.5">
                        <div class="bg-slate-50 p-3 rounded-xl flex items-center gap-2.5">
                            <i class="fa-solid fa-snowflake text-blue-500 text-lg"></i>
                            <div>
                                <p class="text-xs font-bold text-navy-900">Full AC</p>
                                <p class="text-[10px] text-slate-500">Sejuk &amp; nyaman</p>
                            </div>
                        </div>
                        <div class="bg-slate-50 p-3 rounded-xl flex items-center gap-2.5">
                            <i class="fa-solid fa-door-open text-emerald-500 text-lg"></i>
                            <div>
                                <p class="text-xs font-bold text-navy-900">Door to Door</p>
                                <p class="text-[10px] text-slate-500">Antar jemput alamat</p>
                            </div>
                        </div>
                        <div class="bg-slate-50 p-3 rounded-xl flex items-center gap-2.5">
                            <i class="fa-solid fa-user-shield text-navy-800 text-lg"></i>
                            <div>
                                <p class="text-xs font-bold text-navy-900">Driver Ramah</p>
                                <p class="text-[10px] text-slate-500">Berpengalaman</p>
                            </div>
                        </div>
                        <div class="bg-slate-50 p-3 rounded-xl flex items-center gap-2.5">
                            <i class="fa-solid fa-bolt text-gold-500 text-lg"></i>
                            <div>
                                <p class="text-xs font-bold text-navy-900">Charger HP</p>
                                <p class="text-[10px] text-slate-500">Tersedia di mobil</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Hubungi Admin -->
                <div class="bg-gradient-to-br from-navy-800 to-navy-950 text-white rounded-2xl p-4 shadow-md">
                    <h3 class="text-sm font-extrabold mb-1">Butuh Bantuan atau Carter Mobil?</h3>
                    <p class="text-xs text-blue-200 mb-3">
                        Hubungi admin Okha Trans &amp; Travel untuk informasi jadwal, pengiriman paket kilat, atau sewa carter.
                    </p>
                    <button onclick="contactAdminWA()" class="w-full py-2.5 bg-emerald-500 hover:bg-emerald-600 text-white font-bold text-xs rounded-xl flex items-center justify-center gap-2 transition">
                        <i class="fa-brands fa-whatsapp text-base"></i> Chat Admin via WhatsApp
                    </button>
                </div>

            </section>
        </main>

        <!-- BOTTOM NAVIGATION BAR (Gaya APK Android) -->
        <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] bg-white/95 backdrop-blur-md border-t border-slate-200 px-2 py-2 flex items-center justify-around z-40 shadow-[0_-4px_20px_rgba(0,0,0,0.06)]">
            <button onclick="switchTab('home')" id="nav-home" class="nav-btn flex flex-col items-center gap-1 py-1 px-4 rounded-xl text-navy-800 transition">
                <i class="fa-solid fa-house text-lg"></i>
                <span class="text-[10px] font-bold">Beranda</span>
            </button>
            <button onclick="switchTab('book')" id="nav-book" class="nav-btn flex flex-col items-center gap-1 py-1 px-4 rounded-xl text-slate-400 hover:text-navy-800 transition">
                <i class="fa-solid fa-ticket text-lg"></i>
                <span class="text-[10px] font-semibold">Pesan</span>
            </button>
            <button onclick="switchTab('history')" id="nav-history" class="nav-btn relative flex flex-col items-center gap-1 py-1 px-4 rounded-xl text-slate-400 hover:text-navy-800 transition">
                <i class="fa-solid fa-receipt text-lg"></i>
                <span class="text-[10px] font-semibold">Pesanan Saya</span>
                <span id="history-badge" class="hidden absolute top-0 right-4 w-4 h-4 bg-gold-500 text-navy-950 text-[9px] font-extrabold rounded-full flex items-center justify-center">0</span>
            </button>
            <button onclick="switchTab('info')" id="nav-info" class="nav-btn flex flex-col items-center gap-1 py-1 px-4 rounded-xl text-slate-400 hover:text-navy-800 transition">
                <i class="fa-solid fa-circle-info text-lg"></i>
                <span class="text-[10px] font-semibold">Info</span>
            </button>
        </nav>

        <!-- ========================================== -->
        <!-- MODAL E-TIKET / STRUK DIGITAL              -->
        <!-- ========================================== -->
        <div id="ticket-modal" class="fixed inset-0 bg-navy-950/70 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
            <div class="bg-slate-50 w-full max-w-[400px] rounded-3xl overflow-hidden shadow-2xl max-h-[90vh] flex flex-col animate-[fadeIn_0.25s_ease-out]">
                
                <!-- Header Modal -->
                <div class="bg-navy-900 text-white px-5 py-4 flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <i class="fa-solid fa-circle-check text-gold-400 text-lg"></i>
                        <span class="font-extrabold text-sm">E-Tiket Berhasil Dibuat</span>
                    </div>
                    <button onclick="closeTicketModal()" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center">
                        <i class="fa-solid fa-xmark"></i>
                    </button>
                </div>

                <!-- Isi E-Tiket -->
                <div class="p-4 overflow-y-auto no-scrollbar">
                    <div id="modal-ticket-content" class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
                        <!-- Diisi oleh JS -->
                    </div>
                </div>

                <!-- Tombol Aksi Modal -->
                <div class="p-4 bg-white border-t border-slate-100 space-y-2">
                    <button id="modal-wa-btn" class="w-full py-3 bg-emerald-500 hover:bg-emerald-600 text-white font-extrabold text-xs rounded-xl flex items-center justify-center gap-2 shadow-md transition">
                        <i class="fa-brands fa-whatsapp text-lg"></i> Kirim Pesanan via WhatsApp
                    </button>
                    <button onclick="closeTicketModal()" class="w-full py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs rounded-xl transition">
                        Tutup &amp; Lihat Pesanan Saya
                    </button>
                </div>
            </div>
        </div>

        <!-- Toast Notification (Pengganti alert) -->
        <div id="toast" class="fixed top-5 left-1/2 -translate-x-1/2 z-[60] hidden bg-navy-900 text-white px-4 py-2.5 rounded-xl shadow-xl text-xs font-semibold flex items-center gap-2 border border-gold-400/30">
            <i class="fa-solid fa-circle-check text-gold-400"></i>
            <span id="toast-msg">Berhasil</span>
        </div>

    </div>

    <!-- ========================================== -->
    <!-- LOGIKA JAVASCRIPT                          -->
    <!-- ========================================== -->
    <script>
        /**
         * KONFIGURASI NOMOR WHATSAPP ADMIN
         * Silakan ganti nomor di bawah ini dengan nomor WhatsApp admin Okha Trans & Travel.
         * Gunakan format kode negara tanpa tanda '+' (Contoh: 6281234567890)
         */
        const ADMIN_WA_NUMBER = '6282266595021';

        /**
         * DATA RUTE & TARIF RESMI (Sesuai Poster Okha Trans & Travel)
         */
        const ROUTES_DATA = [
            { id: 'polewali', city: 'Polewali', note: 'Kabupaten Polewali Mandar', price: 120000, icon: 'fa-location-dot' },
            { id: 'pinrang', city: 'Pinrang Kota', note: 'Kabupaten', price: 200000, icon: 'fa-location-dot' },
            { id: 'parepare', city: 'Pare pare', note: 'Kota', price: 250000, icon: 'fa-anchor' },
            { id: 'barru', city: 'Barru', note: 'Kabupaten', price: 270000, icon: 'fa-road' },
            { id: 'pangkep', city: 'Pangkep', note: 'Kabupaten', price: 280000, icon: 'fa-mountain' },
            { id: 'makassar', city: 'Makassar', note: 'Kota', price: 300000, icon: 'fa-city' },
            { id: 'bandara', city: 'Makassar (Bandara/Pelabuhan)', note: 'Sultan Hasanuddin / Soekarno-Hatta', price: 320000, icon: 'fa-plane-departure' },
            { id: 'gowa', city: 'Gowa & Poros Malino', note: 'Kabupaten', price: 350000, icon: 'fa-landmark' }
        ];

        /**
         * DATA TATA LETAK KURSI (3 BARIS PENUMPANG)
         */
        const SEATS_LAYOUT = [
            {
                rowName: 'Baris 1 (Depan)',
                gridCols: 'grid-cols-2',
                seats: [
                    { id: 'depan', label: 'Depan', sub: 'Samping Supir', isDriver: false },
                    { id: 'supir', label: 'SUPIR', sub: 'Posisi Driver', isDriver: true }
                ]
            },
            {
                rowName: 'Baris 2 (Tengah)',
                gridCols: 'grid-cols-3',
                seats: [
                    { id: 'tengah_kiri', label: 'Tengah Kiri', sub: 'Blkg Supir', isDriver: false },
                    { id: 'tengah_tengah', label: 'Tengah', sub: 'Tengah-Tengah', isDriver: false },
                    { id: 'tengah_kanan', label: 'Tengah Kanan', sub: 'Pinggir Kanan', isDriver: false }
                ]
            },
            {
                rowName: 'Baris 3 (Belakang)',
                gridCols: 'grid-cols-3',
                seats: [
                    { id: 'belakang_kiri', label: 'Belakang Kiri', sub: 'Paling Blkg', isDriver: false },
                    { id: 'belakang_tengah', label: 'Belakang Tengah', sub: 'Paling Blkg', isDriver: false },
                    { id: 'belakang_kanan', label: 'Belakang Kanan', sub: 'Paling Blkg', isDriver: false }
                ]
            }
        ];

        // State aplikasi
        let currentDirection = 'from_mamasa';
        let selectedSeats = [];
        const STORAGE_KEY = 'okha_trans_bookings';
        const SEATS_STORAGE_KEY = 'okha_trans_booked_seats';

        // Helper: Ambil peta kursi ter-booking per tanggal dari localStorage
        function getAllBookedSeatsMap() {
            try {
                return JSON.parse(localStorage.getItem(SEATS_STORAGE_KEY)) || {};
            } catch {
                return {};
            }
        }

        // Helper: Ambil daftar ID kursi yang sudah di-booking pada tanggal tertentu
        function getBookedSeatsByDate(dateStr) {
            const map = getAllBookedSeatsMap();
            return Array.isArray(map[dateStr]) ? map[dateStr] : [];
        }

        // Helper: Simpan kursi yang baru di-booking untuk tanggal tertentu
        function addBookedSeatsForDate(dateStr, seatIds) {
            const map = getAllBookedSeatsMap();
            const existing = Array.isArray(map[dateStr]) ? map[dateStr] : [];
            const merged = Array.from(new Set([...existing, ...seatIds]));
            map[dateStr] = merged;
            localStorage.setItem(SEATS_STORAGE_KEY, JSON.stringify(map));
        }

        // Helper: Ambil label lengkap kursi dari ID
        function getSeatLabelById(seatId) {
            for (const row of SEATS_LAYOUT) {
                const found = row.seats.find(s => s.id === seatId);
                if (found) return found.label;
            }
            return seatId;
        }

        // Saat tanggal keberangkatan berubah, reset pilihan & perbarui denah kursi
        function handleDateChange() {
            selectedSeats = [];
            renderSeatMap();
            syncPassengerCountFromSeats();
            updateTotal();
        }

        // Render Denah Kursi Interaktif
        function renderSeatMap() {
            const container = document.getElementById('seat-map-container');
            if (!container) return;

            const dateStr = document.getElementById('book-date').value;
            const bookedIds = getBookedSeatsByDate(dateStr);

            container.innerHTML = SEATS_LAYOUT.map(row => {
                const seatsHTML = row.seats.map(seat => {
                    if (seat.isDriver) {
                        return `
                            <div class="p-2.5 rounded-xl bg-slate-200 border-2 border-slate-300 text-slate-500 flex flex-col items-center justify-center opacity-80 select-none cursor-not-allowed">
                                <i class="fa-solid fa-steering-wheel text-base mb-1"></i>
                                <span class="text-[10px] font-extrabold leading-tight">${seat.label}</span>
                                <span class="text-[8px] font-medium">${seat.sub}</span>
                            </div>
                        `;
                    }

                    const isBooked = bookedIds.includes(seat.id);
                    const isSelected = selectedSeats.includes(seat.id);

                    if (isBooked) {
                        return `
                            <button type="button" disabled class="p-2 rounded-xl bg-red-50 border-2 border-red-200 text-red-400 flex flex-col items-center justify-center cursor-not-allowed select-none">
                                <i class="fa-solid fa-user-lock text-sm mb-1"></i>
                                <span class="text-[10px] font-extrabold leading-tight text-center">${seat.label}</span>
                                <span class="text-[8px] font-bold uppercase mt-0.5">Terisi</span>
                            </button>
                        `;
                    }

                    if (isSelected) {
                        return `
                            <button type="button" onclick="toggleSeat('${seat.id}')" class="p-2 rounded-xl bg-gold-400 border-2 border-navy-900 text-navy-950 shadow-md flex flex-col items-center justify-center transition active:scale-95">
                                <i class="fa-solid fa-check-circle text-sm mb-1"></i>
                                <span class="text-[10px] font-extrabold leading-tight text-center">${seat.label}</span>
                                <span class="text-[8px] font-bold mt-0.5">Dipilih</span>
                            </button>
                        `;
                    }

                    return `
                        <button type="button" onclick="toggleSeat('${seat.id}')" class="p-2 rounded-xl bg-white hover:bg-blue-50 border-2 border-navy-800/30 hover:border-navy-800 text-navy-900 flex flex-col items-center justify-center transition active:scale-95 shadow-sm">
                            <i class="fa-solid fa-chair text-sm mb-1 text-navy-800"></i>
                            <span class="text-[10px] font-bold leading-tight text-center">${seat.label}</span>
                            <span class="text-[8px] text-slate-400 mt-0.5">${seat.sub}</span>
                        </button>
                    `;
                }).join('');

                return `
                    <div>
                        <p class="text-[9px] font-bold text-slate-400 mb-1 uppercase tracking-wider">${row.rowName}</p>
                        <div class="grid ${row.gridCols} gap-2">
                            ${seatsHTML}
                        </div>
                    </div>
                `;
            }).join('');

            // Perbarui badge & teks ringkasan kursi
            const badge = document.getElementById('seat-selected-badge');
            const summaryText = document.getElementById('selected-seats-text');
            if (badge) badge.textContent = `${selectedSeats.length} Dipilih`;
            if (summaryText) {
                if (selectedSeats.length === 0) {
                    summaryText.textContent = 'Belum ada kursi dipilih';
                    summaryText.className = 'text-slate-500 italic';
                } else {
                    summaryText.textContent = selectedSeats.map(getSeatLabelById).join(', ');
                    summaryText.className = 'text-navy-900 font-bold';
                }
            }
        }

        // Klik untuk memilih / membatalkan kursi
        function toggleSeat(seatId) {
            const dateStr = document.getElementById('book-date').value;
            const bookedIds = getBookedSeatsByDate(dateStr);

            if (bookedIds.includes(seatId)) {
                showToast('Kursi ini sudah dibooking pada tanggal tersebut!');
                return;
            }

            if (selectedSeats.includes(seatId)) {
                selectedSeats = selectedSeats.filter(id => id !== seatId);
            } else {
                selectedSeats.push(seatId);
            }

            renderSeatMap();
            syncPassengerCountFromSeats();
            updateTotal();
        }

        // Sinkronisasi input jumlah penumpang dengan kursi terpilih
        function syncPassengerCountFromSeats() {
            const input = document.getElementById('book-passengers');
            if (input) {
                input.value = selectedSeats.length > 0 ? selectedSeats.length : 0;
            }
        }

        // Reset kursi ter-booking pada tanggal terpilih (untuk Admin)
        function resetSeatsForSelectedDate() {
            const dateStr = document.getElementById('book-date').value;
            const map = getAllBookedSeatsMap();
            delete map[dateStr];
            localStorage.setItem(SEATS_STORAGE_KEY, JSON.stringify(map));
            selectedSeats = [];
            renderSeatMap();
            syncPassengerCountFromSeats();
            updateTotal();
            showToast(`Kursi tanggal ${formatIndoDate(dateStr)} telah direset`);
        }

        // Format angka ke Rupiah
        function formatRupiah(num) {
            return 'Rp ' + num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.');
        }

        // Menampilkan notifikasi toast
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-msg').textContent = msg;
            toast.classList.remove('hidden');
            setTimeout(() => toast.classList.add('hidden'), 2600);
        }

        // Navigasi Tab Bawah
        function switchTab(tabName) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
            document.getElementById('tab-' + tabName).classList.add('active');

            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('text-navy-800');
                btn.classList.add('text-slate-400');
                btn.querySelector('span').classList.remove('font-bold');
                btn.querySelector('span').classList.add('font-semibold');
            });

            const activeBtn = document.getElementById('nav-' + tabName);
            activeBtn.classList.remove('text-slate-400');
            activeBtn.classList.add('text-navy-800');
            activeBtn.querySelector('span').classList.add('font-bold');
            activeBtn.querySelector('span').classList.remove('font-semibold');

            window.scrollTo({ top: 0, behavior: 'smooth' });

            if (tabName === 'history') {
                renderHistory();
            }
        }

        // Mengubah arah perjalanan di Beranda
        function setDirection(dir) {
            currentDirection = dir;
            const btnFrom = document.getElementById('dir-mamasa');
            const btnTo = document.getElementById('dir-balik');

            if (dir === 'from_mamasa') {
                btnFrom.className = 'py-2 px-2 rounded-lg text-xs font-bold transition bg-navy-800 text-white shadow-sm';
                btnTo.className = 'py-2 px-2 rounded-lg text-xs font-semibold transition text-slate-600 hover:text-navy-800';
            } else {
                btnTo.className = 'py-2 px-2 rounded-lg text-xs font-bold transition bg-navy-800 text-white shadow-sm';
                btnFrom.className = 'py-2 px-2 rounded-lg text-xs font-semibold transition text-slate-600 hover:text-navy-800';
            }
            renderRoutes();
        }

        // Render daftar rute dan tarif di Beranda
        function renderRoutes() {
            const container = document.getElementById('routes-container');
            const query = document.getElementById('search-route').value.toLowerCase().trim();

            const filtered = ROUTES_DATA.filter(r =>
                r.city.toLowerCase().includes(query) || r.note.toLowerCase().includes(query)
            );

            document.getElementById('route-count').textContent = `${filtered.length} Rute`;

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="bg-white rounded-2xl p-8 text-center border border-slate-100">
                        <i class="fa-solid fa-route text-3xl text-slate-300 mb-2"></i>
                        <p class="text-xs font-bold text-slate-600">Rute tidak ditemukan</p>
                        <p class="text-[11px] text-slate-400 mt-1">Coba kata kunci lain seperti Makassar, Pinrang, atau Gowa.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = filtered.map(route => {
                const origin = currentDirection === 'from_mamasa' ? 'Mamasa' : route.city;
                const destination = currentDirection === 'from_mamasa' ? route.city : 'Mamasa';

                return `
                    <div class="bg-white rounded-2xl p-3.5 shadow-sm border border-slate-100 hover:border-gold-400 transition flex items-center justify-between gap-3">
                        <div class="flex items-start gap-3 min-w-0">
                            <div class="w-10 h-10 rounded-xl bg-navy-800/5 text-navy-800 flex items-center justify-center shrink-0 mt-0.5">
                                <i class="fa-solid ${route.icon} text-base"></i>
                            </div>
                            <div class="min-w-0">
                                <div class="flex items-center gap-1.5 flex-wrap">
                                    <span class="text-xs font-extrabold text-navy-900">${origin}</span>
                                    <i class="fa-solid fa-arrow-right text-[10px] text-gold-500"></i>
                                    <span class="text-xs font-extrabold text-navy-900">${destination}</span>
                                </div>
                                <p class="text-[10px] text-slate-500 mt-0.5 truncate">${route.note}</p>
                            </div>
                        </div>

                        <div class="flex flex-col items-end shrink-0 gap-1.5">
                            <span class="bg-gold-400 text-navy-950 font-extrabold text-xs px-3 py-1 rounded-full shadow-sm">
                                ${formatRupiah(route.price)}
                            </span>
                            <button onclick="quickBook('${route.id}')" class="text-[11px] font-bold text-navy-800 hover:text-blue-600 flex items-center gap-1 px-1">
                                Pesan <i class="fa-solid fa-circle-chevron-right text-navy-800"></i>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // Isi pilihan rute di formulir pemesanan
        function populateRouteSelect(selectedId = null) {
            const select = document.getElementById('book-route');
            const dir = document.getElementById('book-direction').value;
            const prevValue = selectedId || select.value || ROUTES_DATA[0].id;

            select.innerHTML = ROUTES_DATA.map(route => {
                const label = dir === 'from_mamasa'
                    ? `Mamasa → ${route.city} (${formatRupiah(route.price)})`
                    : `${route.city} → Mamasa (${formatRupiah(route.price)})`;
                return `<option value="${route.id}">${label}</option>`;
            }).join('');

            select.value = prevValue;
        }

        // Tombol "Pesan" cepat dari daftar tarif
        function quickBook(routeId) {
            document.getElementById('book-direction').value = currentDirection;
            populateRouteSelect(routeId);
            updateTotal();
            switchTab('book');
            showToast('Rute otomatis dipilih');
        }

        // Tambah / kurang jumlah penumpang
        function adjustPassengers(delta) {
            showToast('Silakan pilih atau batalkan kursi langsung pada denah di bawah.');
        }

        // Ambil riwayat pesanan dari localStorage
        function getBookings() {
            try {
                return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
            } catch {
                return [];
            }
        }

        // Simpan riwayat pesanan ke localStorage & perbarui badge
        function saveBookings(bookings) {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(bookings));
            updateHistoryBadge();
        }

        // Perbarui angka badge di tab Pesanan Saya
        function updateHistoryBadge() {
            const badge = document.getElementById('history-badge');
            if (!badge) return;
            const count = getBookings().length;
            if (count > 0) {
                badge.textContent = count;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        // Generate kode booking unik
        function generateBookingCode() {
            const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
            let code = 'OKH-';
            for (let i = 0; i < 6; i++) {
                code += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return code;
        }

        // Perbarui tampilan total estimasi tarif pada formulir
        function updateTotal() {
            const routeSelect = document.getElementById('book-route');
            const detailEl = document.getElementById('book-price-detail');
            const totalEl = document.getElementById('book-total-display');
            if (!routeSelect || !detailEl || !totalEl) return;

            const route = ROUTES_DATA.find(r => r.id === routeSelect.value) || ROUTES_DATA[0];
            const passengers = selectedSeats.length;
            const total = route.price * passengers;

            detailEl.textContent = `${passengers} kursi × ${formatRupiah(route.price)}`;
            totalEl.textContent = formatRupiah(total);
        }

        // Helper: Format input lokasi menjadi URL Google Maps yang valid
        function formatMapsUrl(value) {
            if (!value) return '';
            const trimmed = value.trim();
            if (trimmed.startsWith('http://') || trimmed.startsWith('https://')) {
                return trimmed;
            }
            return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(trimmed)}`;
        }

        // Ambil koordinat GPS pengguna saat ini untuk titik penjemputan
        function getCurrentGPSLocation() {
            if (!navigator.geolocation) {
                showToast('Browser Anda tidak mendukung fitur GPS.');
                return;
            }
            showToast('Mendeteksi titik lokasi GPS Anda...');
            navigator.geolocation.getCurrentPosition(
                (position) => {
                    const lat = position.coords.latitude.toFixed(6);
                    const lng = position.coords.longitude.toFixed(6);
                    const mapsUrl = `https://www.google.com/maps?q=${lat},${lng}`;
                    document.getElementById('book-pickup-maps').value = mapsUrl;
                    showToast('Titik GPS berhasil ditambahkan ke penjemputan!');
                },
                () => {
                    showToast('Gagal mengakses GPS. Pastikan izin lokasi aktif.');
                },
                { enableHighAccuracy: true, timeout: 10000 }
            );
        }

        // Buka pencarian Google Maps berdasarkan input titik jemput / antar
        function openMapsSearch(type) {
            const fieldId = type === 'pickup' ? 'book-pickup-maps' : 'book-dropoff-maps';
            const fallbackId = type === 'pickup' ? 'book-pickup' : 'book-dropoff';
            const query = document.getElementById(fieldId).value.trim() || document.getElementById(fallbackId).value.trim();

            if (!query) {
                window.open('https://www.google.com/maps', '_blank');
                return;
            }
            window.open(formatMapsUrl(query), '_blank');
        }

        // Submit Formulir Pemesanan
        function handleBookingSubmit(e) {
            e.preventDefault();

            const dateStr = document.getElementById('book-date').value;
            const bookedIds = getBookedSeatsByDate(dateStr);

            // Validasi minimal 1 kursi dipilih
            if (selectedSeats.length === 0) {
                showToast('Silakan pilih minimal 1 kursi pada denah!');
                return;
            }

            // Validasi anti double-booking
            const conflict = selectedSeats.some(id => bookedIds.includes(id));
            if (conflict) {
                showToast('Salah satu kursi baru saja terisi. Silakan pilih kursi lain.');
                handleDateChange();
                return;
            }

            const dir = document.getElementById('book-direction').value;
            const routeId = document.getElementById('book-route').value;
            const route = ROUTES_DATA.find(r => r.id === routeId);
            const passengers = selectedSeats.length;
            const seatLabels = selectedSeats.map(getSeatLabelById);
            const origin = dir === 'from_mamasa' ? 'Mamasa' : route.city;
            const destination = dir === 'from_mamasa' ? route.city : 'Mamasa';
            const pickupMapsRaw = document.getElementById('book-pickup-maps').value.trim();
            const dropoffMapsRaw = document.getElementById('book-dropoff-maps').value.trim();

            const booking = {
                code: generateBookingCode(),
                origin,
                destination,
                pricePerSeat: route.price,
                passengers,
                seats: [...selectedSeats],
                seatLabels,
                totalPrice: route.price * passengers,
                date: dateStr,
                time: document.getElementById('book-time').value,
                name: document.getElementById('book-name').value.trim(),
                phone: document.getElementById('book-phone').value.trim(),
                pickup: document.getElementById('book-pickup').value.trim(),
                pickupMaps: pickupMapsRaw ? formatMapsUrl(pickupMapsRaw) : '',
                dropoff: document.getElementById('book-dropoff').value.trim(),
                dropoffMaps: dropoffMapsRaw ? formatMapsUrl(dropoffMapsRaw) : '',
                paymentMethod: document.querySelector('input[name="payment_method"]:checked')?.value || 'QRIS Okha Trans',
                notes: document.getElementById('book-notes').value.trim(),
                createdAt: new Date().toLocaleString('id-ID')
            };

            // Simpan kursi ke localStorage agar tidak bisa diambil lagi di tanggal yang sama
            addBookedSeatsForDate(dateStr, selectedSeats);

            const bookings = getBookings();
            bookings.unshift(booking);
            saveBookings(bookings);

            showTicketModal(booking);
            sendBookingToWA(booking);

            e.target.reset();
            selectedSeats = [];
            setDefaultDate();
            renderSeatMap();
            syncPassengerCountFromSeats();
            updateTotal();
            handlePaymentChange();
        }

        // Format tanggal Indonesia
        function formatIndoDate(dateStr) {
            if (!dateStr) return '-';
            const [y, m, d] = dateStr.split('-');
            const months = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];
            return `${d} ${months[parseInt(m, 10) - 1]} ${y}`;
        }

        // Template HTML E-Tiket
        function buildTicketHTML(b) {
            return `
                <div class="flex items-center justify-between mb-3">
                    <div>
                        <p class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">Kode Booking</p>
                        <p class="text-base font-extrabold text-navy-900 tracking-wide">${b.code}</p>
                    </div>
                    <span class="bg-gold-400 text-navy-950 text-[10px] font-extrabold px-2.5 py-1 rounded-full uppercase">
                        E-Tiket
                    </span>
                </div>

                <div class="bg-navy-900 text-white rounded-xl p-3 mb-3 flex items-center justify-between">
                    <div class="min-w-0">
                        <p class="text-[10px] text-blue-200">Asal</p>
                        <p class="text-xs font-extrabold truncate">${b.origin}</p>
                    </div>
                    <i class="fa-solid fa-van-shuttle text-gold-400 mx-2"></i>
                    <div class="text-right min-w-0">
                        <p class="text-[10px] text-blue-200">Tujuan</p>
                        <p class="text-xs font-extrabold truncate">${b.destination}</p>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-2.5 text-xs mb-3">
                    <div>
                        <p class="text-[10px] text-slate-400">Tanggal</p>
                        <p class="font-bold text-slate-800">${formatIndoDate(b.date)}</p>
                    </div>
                    <div>
                        <p class="text-[10px] text-slate-400">Keberangkatan</p>
                        <p class="font-bold text-slate-800">${b.time}</p>
                    </div>
                    <div>
                        <p class="text-[10px] text-slate-400">Penumpang</p>
                        <p class="font-bold text-slate-800">${b.name}</p>
                    </div>
                    <div>
                        <p class="text-[10px] text-slate-400">Jumlah Kursi</p>
                        <p class="font-bold text-slate-800">${b.passengers} Orang</p>
                    </div>
                </div>

                <div class="text-[11px] space-y-1.5 bg-slate-50 p-2.5 rounded-xl mb-3">
                    <p><span class="text-slate-400 font-semibold">Kursi:</span> <span class="font-bold text-navy-900">${b.seatLabels ? b.seatLabels.join(', ') : '-'}</span></p>
                    <p><span class="text-slate-400 font-semibold">No. HP/WA:</span> <span class="font-bold text-slate-700">${b.phone}</span></p>
                    <p><span class="text-slate-400 font-semibold">Pembayaran:</span> <span class="font-bold text-navy-900">${b.paymentMethod || 'QRIS Okha Trans'}</span></p>
                    <p><span class="text-slate-400 font-semibold">Jemput:</span> <span class="text-slate-700">${b.pickup}</span></p>
                    ${b.pickupMaps ? `<p><span class="text-slate-400 font-semibold">Maps Jemput:</span> <a href="${b.pickupMaps}" target="_blank" class="text-blue-600 underline font-bold break-all">Buka Titik Jemput</a></p>` : ''}
                    <p><span class="text-slate-400 font-semibold">Antar:</span> <span class="text-slate-700">${b.dropoff}</span></p>
                    ${b.dropoffMaps ? `<p><span class="text-slate-400 font-semibold">Maps Antar:</span> <a href="${b.dropoffMaps}" target="_blank" class="text-blue-600 underline font-bold break-all">Buka Titik Antar</a></p>` : ''}
                    ${b.notes ? `<p><span class="text-slate-400 font-semibold">Catatan:</span> <span class="text-slate-700">${b.notes}</span></p>` : ''}
                </div>

                <div class="ticket-divider pt-3 flex items-center justify-between">
                    <span class="text-xs font-bold text-slate-500">Total Tarif</span>
                    <span class="text-lg font-extrabold text-navy-900">${formatRupiah(b.totalPrice)}</span>
                </div>
                <p class="text-[10px] text-center text-amber-700 bg-amber-50 border border-amber-200 rounded-lg p-1.5 mt-2.5 font-medium">
                    <i class="fa-solid fa-paperclip mr-1"></i> Jangan lupa kirimkan <strong>bukti pembayaran</strong> saat chat WhatsApp terbuka.
                </p>
            `;
        }

        // Buka Modal E-Tiket
        function showTicketModal(booking) {
            document.getElementById('modal-ticket-content').innerHTML = buildTicketHTML(booking);
            document.getElementById('modal-wa-btn').onclick = () => sendBookingToWA(booking);
            const modal = document.getElementById('ticket-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        // Tutup Modal E-Tiket
        function closeTicketModal() {
            const modal = document.getElementById('ticket-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            switchTab('history');
        }

        // Kirim Pesanan ke WhatsApp Admin
        function sendBookingToWA(b) {
            const kursiText = b.seatLabels && b.seatLabels.length > 0 ? b.seatLabels.join(', ') : '-';
            const mapsJemputLine = b.pickupMaps ? `\n- Maps Jemput: ${b.pickupMaps}` : '';
            const mapsAntarLine = b.dropoffMaps ? `\n- Maps Antar: ${b.dropoffMaps}` : '';
            const text = 
`Halo Admin *Okha Trans & Travel*, saya ingin memesan tiket travel:

*Kode Booking:* ${b.code}
*Rute:* ${b.origin} → ${b.destination}
*Tanggal:* ${formatIndoDate(b.date)}
*Jam:* ${b.time}
*Jumlah Kursi:* ${b.passengers} Orang
*Kursi Terpilih:* ${kursiText}
*Metode Pembayaran:* ${b.paymentMethod || 'QRIS Okha Trans'}
*Total Tarif:* ${formatRupiah(b.totalPrice)}

*Data Penumpang:*
- Nama: ${b.name}
- No. WA/HP: ${b.phone}
- Alamat Jemput: ${b.pickup}${mapsJemputLine}
- Alamat Antar: ${b.dropoff}${mapsAntarLine}${b.notes ? `\n- Catatan: ${b.notes}` : ''}

_(Saya akan mengirimkan bukti transfer/pembayaran di chat ini)_
Mohon konfirmasi ketersediaan kursi. Terima kasih.`;

            const url = `https://wa.me/${ADMIN_WA_NUMBER}?text=${encodeURIComponent(text)}`;
            window.open(url, '_blank');
        }

        // Chat Admin Langsung
        function contactAdminWA() {
            const text = 'Halo Admin Okha Trans & Travel, saya ingin bertanya tentang jadwal dan tarif travel.';
            window.open(`https://wa.me/${ADMIN_WA_NUMBER}?text=${encodeURIComponent(text)}`, '_blank');
        }

        // Render Riwayat Pesanan Saya
        function renderHistory() {
            const container = document.getElementById('history-container');
            const clearBtn = document.getElementById('btn-clear-history');
            const bookings = getBookings();

            if (bookings.length === 0) {
                clearBtn.classList.add('hidden');
                container.innerHTML = `
                    <div class="bg-white rounded-2xl p-8 text-center border border-slate-100 shadow-sm">
                        <div class="w-14 h-14 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-3 text-slate-300">
                            <i class="fa-solid fa-ticket text-2xl"></i>
                        </div>
                        <p class="text-sm font-bold text-slate-700">Belum Ada Pesanan</p>
                        <p class="text-xs text-slate-400 mt-1 mb-4">Riwayat pemesanan e-tiket Anda akan muncul di sini.</p>
                        <button onclick="switchTab('home')" class="px-5 py-2.5 bg-navy-800 text-white text-xs font-bold rounded-xl hover:bg-navy-900 transition">
                            Lihat Daftar Rute
                        </button>
                    </div>
                `;
                return;
            }

            clearBtn.classList.remove('hidden');
            container.innerHTML = bookings.map((b, idx) => `
                <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100">
                    ${buildTicketHTML(b)}
                    <div class="mt-3 pt-3 border-t border-slate-100 flex gap-2">
                        <button onclick='sendBookingToWA(getBookings()[${idx}])' class="flex-1 py-2 bg-emerald-500 hover:bg-emerald-600 text-white text-xs font-bold rounded-xl flex items-center justify-center gap-1.5 transition">
                            <i class="fa-brands fa-whatsapp"></i> Kirim WA
                        </button>
                        <button onclick="deleteSingleBooking(${idx})" class="px-3 py-2 bg-red-50 hover:bg-red-100 text-red-500 text-xs font-bold rounded-xl transition" title="Hapus">
                            <i class="fa-regular fa-trash-can"></i>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        // Hapus satu pesanan
        function deleteSingleBooking(idx) {
            const bookings = getBookings();
            bookings.splice(idx, 1);
            saveBookings(bookings);
            renderHistory();
            showToast('Pesanan dihapus');
        }

        // Hapus semua pesanan
        function confirmClearHistory() {
            saveBookings([]);
            renderHistory();
            showToast('Semua riwayat telah dihapus');
        }

        // Set tanggal default ke hari ini
        function setDefaultDate() {
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('book-date').value = today;
            document.getElementById('book-date').min = today;
        }

        // Ganti tampilan panel detail pembayaran
        function handlePaymentChange() {
            const selected = document.querySelector('input[name="payment_method"]:checked')?.value || '';
            const cardQris = document.getElementById('pay-card-qris');
            const cardSea = document.getElementById('pay-card-seabank');
            const cardCash = document.getElementById('pay-card-cash');
            const panelQris = document.getElementById('payment-detail-qris');
            const panelSea = document.getElementById('payment-detail-seabank');
            const panelCash = document.getElementById('payment-detail-cash');

            if (!panelQris || !panelSea || !panelCash) return;

            // Reset border kartu
            [cardQris, cardSea, cardCash].forEach(c => {
                c.classList.remove('border-navy-800', 'bg-blue-50/30');
                c.classList.add('border-slate-200');
            });
            panelQris.classList.add('hidden');
            panelSea.classList.add('hidden');
            panelCash.classList.add('hidden');

            if (selected.includes('QRIS')) {
                cardQris.classList.add('border-navy-800', 'bg-blue-50/30');
                cardQris.classList.remove('border-slate-200');
                panelQris.classList.remove('hidden');
            } else if (selected.includes('SeaBank')) {
                cardSea.classList.add('border-navy-800', 'bg-blue-50/30');
                cardSea.classList.remove('border-slate-200');
                panelSea.classList.remove('hidden');
            } else {
                cardCash.classList.add('border-navy-800', 'bg-blue-50/30');
                cardCash.classList.remove('border-slate-200');
                panelCash.classList.remove('hidden');
            }
        }

        // Salin nomor rekening ke clipboard (kompatibel iFrame)
        function copyRekening(text) {
            const tempInput = document.createElement('input');
            tempInput.value = text;
            document.body.appendChild(tempInput);
            tempInput.select();
            try {
                document.execCommand('copy');
                showToast('Berhasil disalin!');
            } catch {
                showToast('Gagal menyalin. Silakan salin manual: ' + text);
            }
            document.body.removeChild(tempInput);
        }

        // Gambar QR Code deterministik pada canvas agar selalu tajam & siap diunduh
        function drawQRISCanvas() {
            const canvas = document.getElementById('qris-canvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            const size = 25;
            const cell = canvas.width / size;

            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = '#0f172a';

            // Fungsi finder pattern (3 kotak sudut QR)
            const drawFinder = (ox, oy) => {
                for (let y = 0; y < 7; y++) {
                    for (let x = 0; x < 7; x++) {
                        const isBorder = x === 0 || x === 6 || y === 0 || y === 6;
                        const isCenter = x >= 2 && x <= 4 && y >= 2 && y <= 4;
                        if (isBorder || isCenter) {
                            ctx.fillRect((ox + x) * cell, (oy + y) * cell, cell, cell);
                        }
                    }
                }
            };

            drawFinder(0, 0);
            drawFinder(size - 7, 0);
            drawFinder(0, size - 7);

            // Seed deterministik dari NMID ID1025448638094
            let seed = 102544863;
            const nextRand = () => {
                seed = (seed * 1664525 + 1013904223) % 4294967296;
                return seed / 4294967296;
            };

            for (let y = 0; y < size; y++) {
                for (let x = 0; x < size; x++) {
                    const inTL = x < 8 && y < 8;
                    const inTR = x >= size - 8 && y < 8;
                    const inBL = x < 8 && y >= size - 8;
                    if (inTL || inTR || inBL) continue;
                    if (nextRand() > 0.48) {
                        ctx.fillRect(x * cell, y * cell, cell, cell);
                    }
                }
            }
        }

        // Simpan / Lihat QRIS sebagai file PNG
        function downloadQRIS() {
            const canvas = document.getElementById('qris-canvas');
            if (!canvas) return;
            const link = document.createElement('a');
            link.download = 'QRIS-Okha-Trans-ID1025448638094.png';
            link.href = canvas.toDataURL('image/png');
            link.click();
            showToast('QRIS Okha Trans siap disimpan!');
        }

        // Inisialisasi saat halaman dimuat
        window.addEventListener('DOMContentLoaded', () => {
            setDefaultDate();
            renderRoutes();
            populateRouteSelect();
            renderSeatMap();
            syncPassengerCountFromSeats();
            updateTotal();
            updateHistoryBadge();
            drawQRISCanvas();
            handlePaymentChange();
        });
    </script>
</body>
</html>
