<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panduan Belajar Interaktif - Ujian Sekolah PAIBP</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }
        .glass-panel {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(229, 231, 235, 0.5);
        }
        .card-hover {
            transition: all 0.3s ease;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
        }
        body {
            background-color: #f8fafc;
            color: #1e293b;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
    </style>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            50: '#ecfdf5',
                            100: '#d1fae5',
                            500: '#10b981',
                            600: '#059669',
                            700: '#047857',
                            900: '#064e3b',
                        },
                        accent: {
                            500: '#f59e0b',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="antialiased selection:bg-brand-500 selection:text-white pb-12">

    <!-- Chosen Palette: Islamic Modern Minimalism (Emerald Green, Warm White, Slate Gray, Amber Accent) -->
    <!-- Application Structure Plan: The SPA is designed as an interactive study dashboard for students. It moves away from a linear document to a faceted, exploratory model. 
         1. Header/Hero: Establishes context (SMKN 2 Bandung, Exam Prep).
         2. Overview Analytics (Charts): Gives students a quick visual understanding of exam weighting (which grades and topics are tested most), helping them prioritize study time.
         3. Interactive Study Matrix: The core tool. Instead of scrolling a long table, students can filter by 'Elemen' (Topic) or 'Kelas' (Grade). This task-oriented view lets them tackle one area at a time.
         4. Key Tips Section: Actionable advice extracted from the source material. -->
    <!-- Visualization & Content Choices: 
         - Data: Question distribution by Topic -> Goal: Inform/Compare -> Viz: Donut Chart -> Justification: Shows part-to-whole relationship clearly for topics -> Library: Chart.js Canvas.
         - Data: Question distribution by Grade -> Goal: Compare -> Viz: Bar Chart -> Justification: Easily compares the volume of questions per grade level -> Library: Chart.js Canvas.
         - Data: Specific Question Indicators -> Goal: Organize/Actionable -> Viz: Filterable Card Grid -> Justification: Breaks down intimidating tables into bite-sized, focusable tasks. Supports interactive filtering -> Method: HTML/Tailwind + Vanilla JS. 
         - Confirming NO SVG/Mermaid. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->

    <header class="bg-brand-900 text-white shadow-lg sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex flex-col sm:flex-row justify-between items-center">
            <div class="flex items-center space-x-3 mb-2 sm:mb-0">
                <div class="text-3xl">&#127891;</div>
                <div>
                    <h1 class="text-xl font-bold tracking-tight">Portal Siap Ujian (US)</h1>
                    <p class="text-xs text-brand-100 opacity-80">SMKN 2 Bandung &bull; Tahun Ajaran 2025-2026</p>
                </div>
            </div>
            <div class="text-right">
                <span class="inline-block bg-brand-700 text-brand-50 text-xs font-semibold px-3 py-1 rounded-full">PAIBP Kelas XII</span>
            </div>
        </div>
    </header>

    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-8 space-y-12">

        <section id="overview">
            <div class="mb-6">
                <h2 class="text-2xl font-bold text-slate-800 flex items-center gap-2">
                    <span>&#128202;</span> Peta Sebaran Soal Ujian
                </h2>
                <p class="text-slate-600 mt-2 max-w-3xl">Bagian ini memberikan gambaran umum tentang komposisi soal ujian berdasarkan topik (Elemen) dan tingkat kelas. Gunakan informasi ini untuk memprioritaskan fokus belajarmu secara strategis.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                <div class="glass-panel rounded-2xl p-6 shadow-sm">
                    <h3 class="text-lg font-semibold text-center text-slate-700 mb-4">Komposisi Berdasarkan Elemen / Topik</h3>
                    <div class="chart-container">
                        <canvas id="elemenChart"></canvas>
                    </div>
                </div>
                
                <div class="glass-panel rounded-2xl p-6 shadow-sm">
                    <h3 class="text-lg font-semibold text-center text-slate-700 mb-4">Distribusi Soal Berdasarkan Kelas</h3>
                    <div class="chart-container">
                        <canvas id="kelasChart"></canvas>
                    </div>
                </div>
            </div>
        </section>

        <section id="tips" class="bg-gradient-to-r from-amber-50 to-brand-50 border border-amber-100 rounded-2xl p-6 shadow-sm">
            <h2 class="text-xl font-bold text-slate-800 flex items-center gap-2 mb-4">
                <span>&#128161;</span> Strategi Belajar Efektif
            </h2>
            <p class="text-slate-700 mb-4">Terdapat 40 soal Pilihan Ganda (PG). Waktu pengerjaan 90 menit.</p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-sm text-slate-700">
                <div class="bg-white p-4 rounded-xl shadow-sm border border-slate-100">
                    <div class="font-bold text-brand-600 mb-1">&#10145; Fokus Utama (Kelas XII)</div>
                    Sebagian besar soal (No. 26-40) berasal dari materi Kelas XII. Kuasai materi tentang Mawaris, Ijtihad, dan Organisasi Islam di Indonesia.
                </div>
                <div class="bg-white p-4 rounded-xl shadow-sm border border-slate-100">
                    <div class="font-bold text-brand-600 mb-1">&#10145; Penguasaan Ayat Al-Qur'an</div>
                    Untuk materi Al-Qur'an (Al-Maidah, Al-Isra, dll), pastikan kamu hafal terjemahan potongan kata/kalimat dan hukum tajwid yang sering muncul.
                </div>
            </div>
        </section>

        <section id="explorer">
            <div class="mb-6">
                <h2 class="text-2xl font-bold text-slate-800 flex items-center gap-2">
                    <span>&#128214;</span> Eksplorasi Kisi-Kisi Interaktif
                </h2>
                <p class="text-slate-600 mt-2 max-w-3xl">Gunakan filter di bawah ini untuk mengisolasi materi belajar yang ingin kamu kuasai. Klik pada topik atau pilih tingkatan kelas untuk mempersempit daftar indikator soal.</p>
            </div>

            <div class="glass-panel rounded-2xl p-6 shadow-sm mb-6">
                <div class="flex flex-col md:flex-row gap-6">
                    <div class="flex-1">
                        <label class="block text-sm font-medium text-slate-700 mb-2">Filter Berdasarkan Elemen (Topik):</label>
                        <div class="flex flex-wrap gap-2" id="elemenFilters">
                        </div>
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-slate-700 mb-2">Filter Kelas:</label>
                        <div class="flex bg-slate-100 rounded-lg p-1 w-fit" id="kelasFilters">
                            <button class="px-4 py-2 text-sm font-medium rounded-md bg-white shadow-sm text-brand-600 transition-colors" data-kelas="Semua">Semua</button>
                            <button class="px-4 py-2 text-sm font-medium rounded-md text-slate-500 hover:text-slate-700 transition-colors" data-kelas="X">Kelas X</button>
                            <button class="px-4 py-2 text-sm font-medium rounded-md text-slate-500 hover:text-slate-700 transition-colors" data-kelas="XI">Kelas XI</button>
                            <button class="px-4 py-2 text-sm font-medium rounded-md text-slate-500 hover:text-slate-700 transition-colors" data-kelas="XII">Kelas XII</button>
                        </div>
                    </div>
                </div>
            </div>

            <div class="flex justify-between items-center mb-4 px-2">
                <div class="text-sm text-slate-500 font-medium">Menampilkan <span id="itemCount" class="text-brand-600 font-bold">40</span> indikator soal</div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6" id="kisiContainer">
            </div>
        </section>

    </main>

    <footer class="bg-slate-800 text-slate-300 py-8 mt-12 text-center text-sm">
        <p>Aplikasi Panduan Belajar Interaktif &bull; SMKN 2 Bandung</p>
        <p class="opacity-60 mt-2">Dibuat untuk mempermudah pemahaman Kisi-Kisi Ujian Sekolah PAIBP</p>
    </footer>

    <script>
        const kisiData = [
            { no: 1, elemen: "Al-Qur'an dan Al-Hadits", kelas: "X", indikator: "Mengartikan kalimat bergaris bawah pada penggalan QS. Al Maidah/5: 48 (Kompetisi dalam kebaikan)." },
            { no: 2, elemen: "Sejarah Peradaban Islam", kelas: "X", indikator: "Menjelaskan strategi dakwah para ulama penyebar islam di Indonesia." },
            { no: 3, elemen: "Al-Qur'an dan Al-Hadits", kelas: "X", indikator: "Menganalisis hukum tajwid pada kata yang digarisbawahi dalam Q.S. Al-Isra /17: 32." },
            { no: 4, elemen: "Al-Qur'an dan Al-Hadits", kelas: "X", indikator: "Menyimpulkan contoh perilaku menghindari pergaulan bebas/zina dari narasi QS. Al Isra/17: 32." },
            { no: 5, elemen: "Akidah", kelas: "X", indikator: "Mengidentifikasi cabang-cabang iman pada ranah ma'rifatun bil qolbi (hati)." },
            { no: 6, elemen: "Akhlak", kelas: "X", indikator: "Memasangkan istilah dan arti kosa kata tentang akhlak mahmudah dan madzmumah." },
            { no: 7, elemen: "Fiqih", kelas: "X", indikator: "Menjelaskan pengertian al-kulliyatu al-khamsah dari sebuah narasi." },
            { no: 8, elemen: "Sejarah Peradaban Islam", kelas: "X", indikator: "Menjelaskan rute jalur masuknya Islam ke wilayah nusantara (jalur ekonomi)." },
            { no: 9, elemen: "Sejarah Peradaban Islam", kelas: "X", indikator: "Menyebutkan nama tokoh wali sanga yang berdakwah dengan toleran & akulturasi budaya." },
            
            { no: 10, elemen: "Al-Qur'an dan Al-Hadits", kelas: "XI", indikator: "Menjelaskan kandungan makna hadis tentang perintah berfikir kritis, ilmu pengetahuan, & teknologi." },
            { no: 11, elemen: "Akidah", kelas: "XI", indikator: "Menyebutkan bahaya dari sebuah janji (ingkar janji) dalam kehidupan sehari-hari." },
            { no: 12, elemen: "Akhlak", kelas: "XI", indikator: "Menyebutkan tahapan pengharaman khamr dari narasi sebab-sebab hukumnya." },
            { no: 13, elemen: "Fiqih", kelas: "XI", indikator: "Menjelaskan pengertian dakwah secara benar." },
            { no: 14, elemen: "Fiqih", kelas: "XI", indikator: "Menentukan rukun khutbah dari pernyataan yang disajikan." },
            { no: 15, elemen: "Fiqih", kelas: "XI", indikator: "Menentukan metode dakwah sesuai terjemah QS. an-Nahl/16: 125." },
            { no: 16, elemen: "Akhlak", kelas: "XI", indikator: "Menjelaskan adab-adab menggunakan media sosial (Etika Digital)." },
            { no: 19, elemen: "Fiqih", kelas: "XI", indikator: "Menentukan pengertian pernikahan dalam Islam dari narasi ikatan lahir batin." },
            { no: 20, elemen: "Fiqih", kelas: "XI", indikator: "Menentukan hukum pernikahan jika salah satu mengidap penyakit menular." },
            { no: 25, elemen: "Akhlak", kelas: "XI", indikator: "Menyebutkan ciri-ciri orang munafik berdasarkan QS. Al Baqarah: 1-20." },
            
            { no: 17, elemen: "Al-Qur'an dan Al-Hadits", kelas: "XII", indikator: "Menentukan contoh perilaku toleran kepada teman di lingkungan sekolah." },
            { no: 18, elemen: "Al-Qur'an dan Al-Hadits", kelas: "XII", indikator: "Menentukan maksud kandungan kalimat pada Q.S. Al-Maidah/ 5: 32 (Memelihara kehidupan)." },
            { no: 21, elemen: "Al-Qur'an dan Al-Hadits", kelas: "XII", indikator: "Memasangkan potongan kalimat Q.S. al-Qasas/28: 85 dengan artinya." },
            { no: 22, elemen: "Al-Qur'an dan Al-Hadits", kelas: "XII", indikator: "Menerjemahkan salah satu kata dalam hadits tentang moderasi beragama." },
            { no: 23, elemen: "Akidah", kelas: "XII", indikator: "Menganalisis contoh kondisi keimanan seseorang berdasarkan ciri khas iman." },
            { no: 24, elemen: "Akidah", kelas: "XII", indikator: "Menganalisis indikator seorang muslim dari suatu landasan pernyataan." },
            { no: 26, elemen: "Fiqih", kelas: "XII", indikator: "Menganalisis ahli waris yang berfungsi sebagai ashabah binnafsi (menerima sisa)." },
            { no: 27, elemen: "Fiqih", kelas: "XII", indikator: "Menentukan masing-masing bagian harta bagi ahli waris dari ilustrasi pembagian." },
            { no: 28, elemen: "Sejarah Peradaban Islam", kelas: "XII", indikator: "Menyebutkan tokoh pembaharuan islam di dunia." },
            { no: 29, elemen: "Al-Qur'an dan Al-Hadits", kelas: "XII", indikator: "Menganalisis maksud dari hadits tentang sabar dalam menghadapi musibah." },
            { no: 30, elemen: "Al-Qur'an dan Al-Hadits", kelas: "XII", indikator: "Menganalisis sikap yang wajib dilakukan mukmin ketika menerima ujian." },
            { no: 31, elemen: "Al-Qur'an dan Al-Hadits", kelas: "XII", indikator: "Menganalisis ciri hati seseorang saat musibah berdasarkan ilustrasi cerita." },
            { no: 32, elemen: "Akidah", kelas: "XII", indikator: "Menganalisis sumber dasar argumentasi aqliyah seorang mutakalimin." },
            { no: 33, elemen: "Akidah", kelas: "XII", indikator: "Menganalisis manfaat ilmu kalam sesuai teks QS. al-Baqarah: 257." },
            { no: 34, elemen: "Akidah", kelas: "XII", indikator: "Menganalisis pernyataan yang termasuk tujuan dari ilmu kalam." },
            { no: 35, elemen: "Akhlak", kelas: "XII", indikator: "Menganalisis sikap inovatif/organisatoris yang tercermin pada seorang tokoh." },
            { no: 36, elemen: "Fiqih", kelas: "XII", indikator: "Menganalisis pengertian ijtihad sebagai sumber hukum Islam." },
            { no: 37, elemen: "Sejarah Peradaban Islam", kelas: "XII", indikator: "Menganalisis organisasi keagamaan yang didirikan tokoh pencetak kader dakwah." },
            { no: 38, elemen: "Sejarah Peradaban Islam", kelas: "XII", indikator: "Menganalisis faktor-faktor berdirinya organisasi Muhammadiyah." },
            { no: 39, elemen: "Sejarah Peradaban Islam", kelas: "XII", indikator: "Menganalisis tokoh-tokoh pendiri Nahdlatul Ulama." },
            { no: 40, elemen: "Sejarah Peradaban Islam", kelas: "XII", indikator: "Menganalisis letak geografis berdirinya organisasi Persis." }
        ];

        let state = {
            elemen: 'Semua',
            kelas: 'Semua'
        };

        const elemenList = [...new Set(kisiData.map(item => item.elemen))];

        function initCharts() {
            const elemenCounts = elemenList.map(el => kisiData.filter(i => i.elemen === el).length);
            const ctxElemen = document.getElementById('elemenChart').getContext('2d');
            new Chart(ctxElemen, {
                type: 'doughnut',
                data: {
                    labels: elemenList,
                    datasets: [{
                        data: elemenCounts,
                        backgroundColor: ['#10b981', '#3b82f6', '#f59e0b', '#8b5cf6', '#ec4899'],
                        borderWidth: 0,
                        hoverOffset: 4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { position: 'bottom', labels: { font: { family: "'Segoe UI', sans-serif" } } }
                    }
                }
            });

            const kelasList = ['X', 'XI', 'XII'];
            const kelasCounts = kelasList.map(k => kisiData.filter(i => i.kelas === k).length);
            const ctxKelas = document.getElementById('kelasChart').getContext('2d');
            new Chart(ctxKelas, {
                type: 'bar',
                data: {
                    labels: ['Kelas X', 'Kelas XI', 'Kelas XII'],
                    datasets: [{
                        label: 'Jumlah Soal',
                        data: kelasCounts,
                        backgroundColor: '#059669',
                        borderRadius: 6
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: { beginAtZero: true, ticks: { stepSize: 5 } }
                    },
                    plugins: {
                        legend: { display: false }
                    }
                }
            });
        }

        function renderFilters() {
            const elContainer = document.getElementById('elemenFilters');
            
            const btnAll = document.createElement('button');
            btnAll.className = 'px-4 py-2 rounded-full text-sm font-medium transition-colors bg-brand-600 text-white shadow-md';
            btnAll.innerText = 'Semua Elemen';
            btnAll.onclick = () => updateElemenFilter('Semua', btnAll);
            elContainer.appendChild(btnAll);

            elemenList.forEach(el => {
                const btn = document.createElement('button');
                btn.className = 'px-4 py-2 rounded-full text-sm font-medium transition-colors bg-white border border-slate-200 text-slate-600 hover:border-brand-300 hover:text-brand-600';
                btn.innerText = el;
                btn.onclick = () => updateElemenFilter(el, btn);
                elContainer.appendChild(btn);
            });
        }

        function updateElemenFilter(selected, btnElement) {
            state.elemen = selected;
            const buttons = document.getElementById('elemenFilters').children;
            for(let btn of buttons) {
                btn.className = 'px-4 py-2 rounded-full text-sm font-medium transition-colors bg-white border border-slate-200 text-slate-600 hover:border-brand-300 hover:text-brand-600';
            }
            btnElement.className = 'px-4 py-2 rounded-full text-sm font-medium transition-colors bg-brand-600 text-white shadow-md';
            renderData();
        }

        function setupKelasFilters() {
            const buttons = document.getElementById('kelasFilters').children;
            for(let btn of buttons) {
                btn.addEventListener('click', (e) => {
                    const selected = e.target.getAttribute('data-kelas');
                    state.kelas = selected;
                    
                    for(let b of buttons) {
                        b.className = 'px-4 py-2 text-sm font-medium rounded-md text-slate-500 hover:text-slate-700 transition-colors';
                    }
                    e.target.className = 'px-4 py-2 text-sm font-medium rounded-md bg-white shadow-sm text-brand-600 transition-colors';
                    
                    renderData();
                });
            }
        }

        function getElemenIcon(elemenName) {
            if(elemenName.includes("Qur'an")) return "&#128214;";
            if(elemenName.includes("Akidah")) return "&#128150;";
            if(elemenName.includes("Akhlak")) return "&#129309;";
            if(elemenName.includes("Fiqih")) return "&#9878;";
            if(elemenName.includes("Sejarah")) return "&#127983;";
            return "&#128203;";
        }

        function renderData() {
            const container = document.getElementById('kisiContainer');
            container.innerHTML = '';

            const filtered = kisiData.filter(item => {
                const matchElemen = state.elemen === 'Semua' || item.elemen === state.elemen;
                const matchKelas = state.kelas === 'Semua' || item.kelas === state.kelas;
                return matchElemen && matchKelas;
            });

            document.getElementById('itemCount').innerText = filtered.length;

            if (filtered.length === 0) {
                container.innerHTML = '<div class="col-span-full text-center py-12 text-slate-500">Tidak ada data yang sesuai dengan filter yang dipilih.</div>';
                return;
            }

            filtered.sort((a, b) => a.no - b.no).forEach(item => {
                const card = document.createElement('div');
                card.className = 'bg-white rounded-xl p-5 border border-slate-100 shadow-sm card-hover flex flex-col h-full relative overflow-hidden';
                
                let borderColor = 'border-l-4 border-slate-300';
                if(item.kelas === 'X') borderColor = 'border-l-4 border-blue-400';
                if(item.kelas === 'XI') borderColor = 'border-l-4 border-amber-400';
                if(item.kelas === 'XII') borderColor = 'border-l-4 border-brand-500';

                card.innerHTML = `
                    <div class="absolute left-0 top-0 bottom-0 w-1 ${borderColor.replace('border-l-4 ', '')}"></div>
                    <div class="flex justify-between items-start mb-3 pl-2">
                        <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-medium bg-slate-100 text-slate-800">
                            Kelas ${item.kelas}
                        </span>
                        <span class="text-xs font-bold text-brand-600 bg-brand-50 px-2 py-1 rounded">Soal No. ${item.no}</span>
                    </div>
                    <div class="mb-2 pl-2 text-xs font-semibold text-slate-500 flex items-center gap-1 uppercase tracking-wider">
                        <span>${getElemenIcon(item.elemen)}</span> ${item.elemen}
                    </div>
                    <p class="text-slate-800 text-sm leading-relaxed pl-2 flex-grow">${item.indikator}</p>
                `;
                container.appendChild(card);
            });
        }

        window.onload = () => {
            initCharts();
            renderFilters();
            setupKelasFilters();
            renderData();
        };
    </script>
</body>
</html>
