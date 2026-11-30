# sertoriofreitas062-dot.github.io
<!DOCTYPE html>
<html lang="id" class="dark scroll-smooth">
<head>
    <!-- Metadata dasar dan pengaturan viewport responsif untuk mobile & desktop -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sertorio V. S. Freitas | Profil Pribadi</title>

    <!-- Memuat font Inter dari Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Memuat Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Konfigurasi Tailwind CSS untuk font Inter dan dukungan Dark Mode berbasis class -->
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                },
            },
        };
    </script>
</head>
<body class="font-sans antialiased bg-zinc-50 text-zinc-900 dark:bg-zinc-950 dark:text-zinc-100 transition-colors duration-300 selection:bg-amber-500 selection:text-zinc-950 overflow-x-hidden">

    <!-- Latar belakang gradien dekoratif halus -->
    <div aria-hidden="true" class="fixed inset-0 -z-10 overflow-hidden pointer-events-none">
        <div class="absolute -top-32 -right-24 w-72 h-72 sm:w-96 sm:h-96 rounded-full bg-amber-500/15 dark:bg-amber-500/10 blur-3xl"></div>
        <div class="absolute top-1/2 -left-24 w-72 h-72 sm:w-96 sm:h-96 rounded-full bg-rose-500/10 dark:bg-rose-600/10 blur-3xl"></div>
    </div>

    <!-- Navigasi Utama (Sticky & Glassmorphism) -->
    <header class="sticky top-0 z-40 w-full border-b border-zinc-200/80 dark:border-zinc-800/80 bg-white/80 dark:bg-zinc-950/80 backdrop-blur-md">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <!-- Logo / Monogram -->
                <a href="#beranda" class="flex items-center gap-2.5 group focus:outline-none">
                    <span class="flex items-center justify-center w-9 h-9 rounded-xl bg-gradient-to-br from-amber-500 to-rose-600 text-white font-extrabold text-sm shadow-md shadow-amber-500/20 group-hover:scale-105 transition-transform">
                        SF
                    </span>
                    <span class="font-bold tracking-tight text-base sm:text-lg text-zinc-900 dark:text-white">
                        Sertorio<span class="text-amber-500">.</span>
                    </span>
                </a>

                <!-- Menu Navigasi Desktop -->
                <nav class="hidden md:flex items-center gap-1" aria-label="Navigasi Utama">
                    <a href="#beranda" class="px-3.5 py-2 rounded-xl text-sm font-medium text-zinc-600 dark:text-zinc-300 hover:text-amber-600 dark:hover:text-amber-400 hover:bg-zinc-100 dark:hover:bg-zinc-900 transition-colors">Beranda</a>
                    <a href="#biodata" class="px-3.5 py-2 rounded-xl text-sm font-medium text-zinc-600 dark:text-zinc-300 hover:text-amber-600 dark:hover:text-amber-400 hover:bg-zinc-100 dark:hover:bg-zinc-900 transition-colors">Biodata</a>
                    <a href="#pendidikan" class="px-3.5 py-2 rounded-xl text-sm font-medium text-zinc-600 dark:text-zinc-300 hover:text-amber-600 dark:hover:text-amber-400 hover:bg-zinc-100 dark:hover:bg-zinc-900 transition-colors">Pendidikan</a>
                    <a href="#hobi" class="px-3.5 py-2 rounded-xl text-sm font-medium text-zinc-600 dark:text-zinc-300 hover:text-amber-600 dark:hover:text-amber-400 hover:bg-zinc-100 dark:hover:bg-zinc-900 transition-colors">Hobi</a>
                    <a href="#sapa" class="px-3.5 py-2 rounded-xl text-sm font-medium text-zinc-600 dark:text-zinc-300 hover:text-amber-600 dark:hover:text-amber-400 hover:bg-zinc-100 dark:hover:bg-zinc-900 transition-colors">Sapa Saya</a>
                </nav>

                <!-- Tombol Aksi Kanan (Toggle Tema & Menu Mobile) -->
                <div class="flex items-center gap-2">
                    <!-- Tombol Ubah Tema Gelap / Terang -->
                    <button id="themeToggle" type="button" aria-label="Ubah Tema Tampilan" class="p-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 bg-zinc-100/70 dark:bg-zinc-900 text-zinc-700 dark:text-amber-400 hover:bg-zinc-200 dark:hover:bg-zinc-800 transition-colors">
                        <!-- Ikon Matahari (Tampil saat Dark Mode) -->
                        <svg id="sunIcon" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364-6.364l-.707.707M6.343 17.657l-.707.707m12.728 0l-.707-.707M6.343 6.343l-.707-.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
                        </svg>
                        <!-- Ikon Bulan (Tampil saat Light Mode) -->
                        <svg id="moonIcon" class="w-5 h-5 hidden" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
                        </svg>
                    </button>

                    <!-- Tombol Hamburger Mobile -->
                    <button id="mobileMenuBtn" type="button" aria-label="Buka Menu Navigasi" class="md:hidden p-2.5 rounded-xl border border-zinc-200 dark:border-zinc-800 bg-zinc-100/70 dark:bg-zinc-900 text-zinc-700 dark:text-zinc-200 hover:bg-zinc-200 dark:hover:bg-zinc-800 transition-colors">
                        <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
                        </svg>
                    </button>
                </div>
            </div>

            <!-- Dropdown Menu Mobile -->
            <div id="mobileMenu" class="hidden md:hidden pb-4 pt-2 border-t border-zinc-200 dark:border-zinc-800">
                <nav class="flex flex-col gap-1" aria-label="Navigasi Mobile">
                    <a href="#beranda" class="mobile-nav-link px-3 py-3 rounded-xl text-sm font-medium text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-900">Beranda</a>
                    <a href="#biodata" class="mobile-nav-link px-3 py-3 rounded-xl text-sm font-medium text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-900">Biodata Lengkap</a>
                    <a href="#pendidikan" class="mobile-nav-link px-3 py-3 rounded-xl text-sm font-medium text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-900">Pendidikan (UNSRAT)</a>
                    <a href="#hobi" class="mobile-nav-link px-3 py-3 rounded-xl text-sm font-medium text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-900">Hobi &amp; Minat</a>
                    <a href="#sapa" class="mobile-nav-link px-3 py-3 rounded-xl text-sm font-medium text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-900">Sapa Saya</a>
                </nav>
            </div>
        </div>
    </header>

    <!-- Konten Utama -->
    <main class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pb-20">

        <!-- BAGIAN 1: HERO / PERKENALAN -->
        <section id="beranda" class="pt-10 pb-14 sm:pt-16 sm:pb-20">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">

                <!-- Kolom Kiri: Teks Profil -->
                <div class="lg:col-span-7 order-2 lg:order-1 space-y-6">
                    <!-- Lencana Status & Asal -->
                    <div class="flex flex-wrap items-center gap-2.5">
                        <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-semibold bg-amber-500/15 text-amber-700 dark:text-amber-300 border border-amber-500/30">
                            <span class="w-2 h-2 rounded-full bg-amber-500 animate-pulse"></span>
                            Mahasiswa Manajemen • UNSRAT
                        </span>
                        <span class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full text-xs font-semibold bg-zinc-200/80 dark:bg-zinc-900 text-zinc-700 dark:text-zinc-300 border border-zinc-300 dark:border-zinc-800">
                            <!-- Bendera Timor-Leste SVG Mini -->
                            <svg class="w-4 h-3 rounded-sm shrink-0" viewBox="0 0 36 24" aria-hidden="true">
                                <rect width="36" height="24" fill="#DC241F"/>
                                <polygon points="0,0 18,12 0,24" fill="#FFC726"/>
                                <polygon points="0,0 12,12 0,24" fill="#000000"/>
                                <polygon points="4.4,9.2 5.2,11.4 7.5,11.4 5.7,12.8 6.4,15 4.4,13.6 2.4,15 3.1,12.8 1.3,11.4 3.6,11.4" fill="#FFFFFF"/>
                            </svg>
                            Timor-Leste
                        </span>
                    </div>

                    <!-- Judul Nama Utama -->
                    <div class="space-y-3">
                        <p class="text-sm sm:text-base font-medium text-zinc-500 dark:text-zinc-400">
                            Halo, selamat datang di profil pribadi saya
                        </p>
                        <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-tight text-zinc-900 dark:text-white">
                            Sertorio V. S. <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-500 via-orange-500 to-rose-500">Freitas</span>
                        </h1>
                    </div>

                    <!-- Deskripsi Singkat -->
                    <p class="text-base sm:text-lg leading-relaxed text-zinc-600 dark:text-zinc-300 max-w-2xl">
                        Lahir di <strong class="text-zinc-900 dark:text-white font-semibold">Dili, Timor-Leste</strong> dan saat ini menetap di <strong class="text-zinc-900 dark:text-white font-semibold">Manado, Sulawesi Utara</strong> untuk menempuh pendidikan di Program Studi <strong class="text-zinc-900 dark:text-white font-semibold">Manajemen, Fakultas Ekonomi dan Bisnis, Universitas Sam Ratulangi (UNSRAT)</strong>. Di luar aktivitas kuliah, saya menyukai sepak bola dan bermain game.
                    </p>

                    <!-- Tag Ringkas (Zodiak, Lokasi, Hobi) -->
                    <div class="flex flex-wrap gap-2.5 pt-1">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-white dark:bg-zinc-900 border border-zinc-200 dark:border-zinc-800 shadow-sm">
                            <span>♉</span> Zodiak Taurus
                        </span>
                        <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-white dark:bg-zinc-900 border border-zinc-200 dark:border-zinc-800 shadow-sm">
                            <span>📍</span> Manado, Sulawesi Utara
                        </span>
                        <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-white dark:bg-zinc-900 border border-zinc-200 dark:border-zinc-800 shadow-sm">
                            <span>⚽</span> Sepak Bola &amp; 🎮 Game
                        </span>
                    </div>

                    <!-- Tombol Aksi Utama -->
                    <div class="flex flex-wrap items-center gap-3 pt-2">
                        <a href="#biodata" class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-2xl text-sm font-semibold bg-gradient-to-r from-amber-500 to-orange-500 text-zinc-950 shadow-lg shadow-amber-500/20 hover:from-amber-400 hover:to-orange-400 transition-all active:scale-95">
                            Lihat Biodata Lengkap
                            <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                            </svg>
                        </a>
                        <button id="copyProfileBtn" type="button" class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-2xl text-sm font-semibold bg-white dark:bg-zinc-900 text-zinc-800 dark:text-zinc-100 border border-zinc-200 dark:border-zinc-800 hover:border-amber-500/60 dark:hover:border-amber-500/60 shadow-sm transition-all active:scale-95">
                            <svg class="w-4 h-4 text-amber-500" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
                            </svg>
                            Salin Info Profil
                        </button>
                    </div>
                </div>

                <!-- Kolom Kanan: Kartu Foto Profil -->
                <div class="lg:col-span-5 order-1 lg:order-2 flex justify-center">
                    <div class="relative w-full max-w-sm">
                        <!-- Bingkai Gradien Elegan -->
                        <div id="photoDropZone" class="p-1.5 rounded-3xl bg-gradient-to-br from-amber-500/60 via-zinc-700/40 to-rose-500/50 shadow-2xl shadow-black/30 transition-all">
                            <div class="relative overflow-hidden rounded-[1.35rem] bg-zinc-950 aspect-[3/4]">
                                <!-- Foto Profil Pengguna (104863.jpg) dengan fallback aman -->
                                <img
                                    id="profilePhoto"
                                    src="104863.jpg"
                                    alt="Foto Profil Sertorio V. S. Freitas"
                                    class="w-full h-full object-cover object-top transition-transform duration-500 hover:scale-105"
                                    onerror="handleImageFallback(this)"
                                >

                                <!-- Gradasi gelap di bagian bawah foto agar label terbaca jelas -->
                                <div class="absolute inset-x-0 bottom-0 h-36 bg-gradient-to-t from-black/95 via-black/60 to-transparent pointer-events-none"></div>

                                <!-- Overlay Interaktif: Muncul otomatis jika 104863.jpg belum terbaca di Preview -->
                                <div id="photoFallbackOverlay" class="hidden absolute inset-0 z-20 flex flex-col items-center justify-center p-6 text-center bg-zinc-950/90 backdrop-blur-sm">
                                    <div class="w-16 h-16 rounded-2xl bg-amber-500/15 border border-amber-500/30 text-amber-400 flex items-center justify-center mb-4">
                                        <svg class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                        </svg>
                                    </div>
                                    <h3 class="text-base font-bold text-white">Tampilkan Foto Profil Anda</h3>
                                    <p class="text-xs text-zinc-400 mt-1.5 leading-relaxed max-w-[15rem]">
                                        Pilih file <span class="text-amber-400 font-semibold">104863.jpg</span> dari galeri HP/komputer Anda untuk langsung menampilkannya di sini.
                                    </p>

                                    <!-- Tombol Utama Pilih Foto dari Galeri -->
                                    <label for="photoUploadInput" class="mt-5 w-full cursor-pointer inline-flex items-center justify-center gap-2 px-5 py-3.5 rounded-2xl bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-zinc-950 font-bold text-sm shadow-lg shadow-amber-500/25 transition-all active:scale-95">
                                        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
                                        </svg>
                                        Pilih Foto dari Galeri
                                    </label>

                                    <!-- Opsi Alternatif: Tempel URL Foto -->
                                    <button id="toggleUrlBoxBtn" type="button" class="mt-3 text-xs font-medium text-zinc-400 hover:text-amber-400 underline underline-offset-4 transition-colors">
                                        Atau masukkan link/URL foto
                                    </button>

                                    <!-- Form Input URL Foto (Tersembunyi secara default) -->
                                    <form id="photoUrlForm" class="hidden mt-3 w-full space-y-2">
                                        <input
                                            id="photoUrlInput"
                                            type="url"
                                            placeholder="https://contoh.com/foto-saya.jpg"
                                            class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-zinc-700 text-xs text-white placeholder-zinc-500 focus:outline-none focus:border-amber-500"
                                        >
                                        <button type="submit" class="w-full py-2.5 rounded-xl bg-zinc-800 hover:bg-amber-500 hover:text-zinc-950 text-white text-xs font-semibold transition-colors">
                                            Terapkan Link Foto
                                        </button>
                                    </form>
                                </div>

                                <!-- Lencana Info di Atas Foto (Kiri Atas) -->
                                <div class="absolute top-3.5 left-3.5 z-10 flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-black/65 backdrop-blur-md border border-white/15 text-white text-xs font-semibold">
                                    <span class="text-amber-400">♉</span>
                                    <span id="heroAgeBadge">21 Tahun</span>
                                </div>

                                <!-- Tombol Unggah / Ganti Foto (Kanan Atas) -->
                                <label for="photoUploadInput" title="Pilih atau ganti foto profil Anda dari perangkat" class="cursor-pointer absolute top-3.5 right-3.5 z-10 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-black/65 hover:bg-amber-500 hover:text-zinc-950 backdrop-blur-md border border-white/15 text-white text-xs font-medium transition-colors">
                                    <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" />
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z" />
                                    </svg>
        
