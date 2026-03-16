<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rumah 🏡 Geografi SMA DTBS Putra</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');
        :root { --primary: #1e3a8a; --secondary: #064e3b; --accent: #f59e0b; }
        body { font-family: 'Plus Jakarta Sans', sans-serif; background: #f1f5f9; color: #1e293b; }
        .dt-gradient { background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%); }
        .materi-card { transition: all 0.3s ease; border: 1px solid #e2e8f0; background: white; cursor: pointer; position: relative; }
        .materi-card:hover { transform: translateY(-3px); box-shadow: 0 10px 25px rgba(0,0,0,0.1); border-color: var(--primary); }
        .materi-card.filled { border-left: 5px solid #10b981; }
        .form-input { width: 100%; padding: 12px; border: 2px solid #e2e8f0; border-radius: 12px; font-size: 14px; transition: 0.2s; background: #fff; }
        .form-input:focus { border-color: var(--primary); outline: none; background: #f8fafc; }
        .label-form { font-size: 11px; font-weight: 800; color: #64748b; text-transform: uppercase; margin-bottom: 4px; display: block; }
    </style>
</head>
<body class="min-h-screen">

    <header class="dt-gradient text-white p-5 sticky top-0 z-50 border-b-4 border-yellow-500 shadow-2xl">
        <div class="container mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
            <div onclick="location.reload()" class="cursor-pointer group">
                <h1 class="text-xl font-extrabold tracking-tighter">RUMAH 🏡 GEOGRAFI</h1>
                <p class="text-[10px] font-bold text-emerald-300 tracking-widest uppercase">SMA DTBS Putra</p>
            </div>

            <div class="w-full md:w-1/3 relative">
                <input type="text" id="materiSearch" oninput="searchMateri()" placeholder="Cari materi geografi..." 
                       class="w-full px-5 py-2.5 rounded-full text-slate-800 text-sm focus:ring-4 focus:ring-yellow-400/50 outline-none shadow-inner">
            </div>

            <div class="flex items-center gap-3">
                <select id="year-selector" onchange="changeYear(this.value)" class="bg-white/10 text-white font-bold px-3 py-1.5 rounded-lg text-xs outline-none border border-white/20 cursor-pointer"></select>
                <button onclick="authTeacher()" id="auth-btn" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center hover:bg-yellow-500 transition-all shadow-lg">🔑</button>
            </div>
        </div>
    </header>

    <div id="teacher-panel" class="hidden container mx-auto mt-6 px-4">
        <div class="bg-blue-600 p-4 rounded-2xl text-white flex flex-col md:flex-row justify-between items-center gap-4 shadow-xl border-2 border-white/20">
            <div class="flex items-center gap-3">
                <div class="bg-white/20 p-2 rounded-xl text-xl">📁</div>
                <div>
                    <p class="text-[10px] font-black uppercase tracking-widest opacity-80">Backup & Google Drive Terintegrasi</p>
                    <a href="https://drive.google.com/drive/folders/1BrPCJoR4H9xyasxffKH99jxSdCmqwncO?usp=sharing" target="_blank" class="text-xs font-bold underline hover:text-yellow-300">Buka Folder Master Data ↗️</a>
                </div>
            </div>
            <div class="flex gap-2">
                <button onclick="exportData()" class="bg-emerald-500 px-4 py-2 rounded-xl text-[10px] font-black uppercase">Unduh Backup JSON</button>
                <button onclick="logoutTeacher()" class="bg-red-500 px-4 py-2 rounded-xl text-[10px] font-black uppercase">Keluar Mode Guru</button>
            </div>
        </div>
    </div>

    <main class="container mx-auto p-4 md:p-8">
        <div id="breadcrumb" class="mb-6 inline-block bg-white px-4 py-2 rounded-full text-[10px] font-black text-slate-400 uppercase tracking-widest shadow-sm cursor-pointer hover:text-blue-600" onclick="renderMainMenu()">🏠 Beranda</div>
        
        <div id="main-content" class="space-y-8">
            </div>
    </main>

    <div id="modal-form" class="fixed inset-0 bg-slate-900/95 hidden flex items-center justify-center z-[60] p-4 backdrop-blur-sm">
        <div class="bg-white w-full max-w-xl rounded-[2.5rem] max-h-[90vh] flex flex-col shadow-2xl overflow-hidden border-4 border-white">
            <div class="p-6 border-b bg-slate-50 flex justify-between items-center">
                <div>
                    <h2 class="text-xl font-black text-slate-900 uppercase">Kelola Konten</h2>
                    <p id="modal-subtitle" class="text-[10px] text-blue-600 font-bold italic uppercase"></p>
                </div>
                <button onclick="closeModal()" class="w-10 h-10 rounded-full bg-slate-200 text-xl font-black">&times;</button>
            </div>
            <div id="input-fields" class="p-8 space-y-5 overflow-y-auto flex-grow bg-white">
                </div>
            <div class="p-6 bg-slate-50 border-t">
                <button onclick="saveMateri()" class="w-full dt-gradient text-white py-4 rounded-2xl font-black uppercase text-sm shadow-xl active:scale-95 transition-all">Simpan & Perbarui Data</button>
            </div>
        </div>
    </div>

    <script>
        const teacherPin = "050613";
        let isAuthorized = false;
        let currentYear = localStorage.getItem('dtbs_geo_year') || "2025";
        let storageData = JSON.parse(localStorage.getItem(`dtbs_geo_db_${currentYear}`)) || {};
        let currentKey = "";

        // Definisi Field Berdasarkan Kategori
        const fieldsConfig = {
            "Reguler": [
                {id: "modul", label: "01. Link Modul"},
                {id: "pembuka", label: "02. Kalimat Pembuka", type: "area"},
                {id: "absensi", label: "03. Link Absensi"},
                {id: "imgA", label: "04. Apersepsi (A) - Link Gambar"},
                {id: "imgB", label: "04. Apersepsi (B) - Link Gambar"},
                {id: "imgC", label: "04. Apersepsi (C) - Link Gambar"},
                {id: "vidD", label: "04. Apersepsi (D) - Link Video"},
                {id: "vidE", label: "04. Apersepsi (E) - Link Video"},
                {id: "ppt", label: "05a. Link PPT"},
                {id: "doc", label: "05b. Link Doc"},
                {id: "pdf", label: "05c. Link PDF"},
                {id: "kuis", label: "06. Link Latihan/Kuis"},
                {id: "tugas", label: "07. Link Pengumpulan Tugas"},
                {id: "remed", label: "08. Link Remedial"},
                {id: "pengayaan", label: "09. Link Pengayaan"},
                {id: "refleksi", label: "10. Link Refleksi"},
                {id: "kumpulRef", label: "11. Link Pengumpulan Refleksi"}
            ],
            "Eskul": [
                {id: "desk", label: "02. Deskripsi Kegiatan", type: "area"},
                {id: "matLink", label: "03. Link MateriUtama"},
                {id: "r1", label: "04. Rangkuman Link 1"},
                {id: "r2", label: "04. Rangkuman Link 2"},
                {id: "r3", label: "04. Rangkuman Link 3"},
                {id: "r4", label: "04. Rangkuman Link 4"},
                {id: "r5", label: "04. Rangkuman Link 5"},
                {id: "absenManual", label: "06. Isi Absen Manual", type: "area"}
            ],
            "Osn": [
                {id: "ppt", label: "02a. Link PPT"},
                {id: "pdf", label: "02b. Link PDF"},
                {id: "doc", label: "02c. Link DOC"},
                {id: "k1", label: "03. Rangkuman Kolom 1", type: "area"},
                {id: "k2", label: "03. Rangkuman Kolom 2", type: "area"},
                {id: "k3", label: "03. Rangkuman Kolom 3", type: "area"},
                {id: "k4", label: "03. Rangkuman Kolom 4", type: "area"},
                {id: "k5", label: "03. Rangkuman Kolom 5", type: "area"},
                {id: "k6", label: "03. Rangkuman Kolom 6", type: "area"},
                {id: "absenManual", label: "04. Absensi Manual", type: "area"}
            ]
        };

        function setupYear() {
            const sel = document.getElementById('year-selector');
            for(let i=0; i<=25; i++) {
                const y = 2025 + i;
                const opt = document.createElement('option');
                opt.value = y; opt.text = `TA ${y}`;
                opt.style.color = "#000";
                if(y == currentYear) opt.selected = true;
                sel.appendChild(opt);
            }
        }

        function renderMainMenu() {
            document.getElementById('breadcrumb').innerHTML = "🏠 Beranda";
            document.getElementById('main-content').innerHTML = `
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    ${['Kelas 10', 'Kelas 11', 'Kelas 12'].map(k => `
                        <div onclick="renderKelas('${k}')" class="bg-white p-10 rounded-[2.5rem] shadow-sm border border-slate-200 text-center cursor-pointer hover:border-blue-500 transition-all group">
                            <span class="text-5xl block mb-4 group-hover:scale-110 transition-transform">🌍</span>
                            <h3 class="font-black text-slate-800 uppercase tracking-tighter">${k}</h3>
                        </div>`).join('')}
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div onclick="renderList('Eskul', 20, '🏹 Eskul Geografi')" class="bg-emerald-700 text-white p-8 rounded-[2.5rem] shadow-xl cursor-pointer hover:bg-emerald-800 transition-all">
                        <h3 class="font-black text-2xl italic uppercase tracking-tighter">🏹 Eskul Geografi</h3>
                    </div>
                    <div onclick="renderOsn()" class="bg-red-700 text-white p-8 rounded-[2.5rem] shadow-xl cursor-pointer hover:bg-red-800 transition-all">
                        <h3 class="font-black text-2xl italic uppercase tracking-tighter">🏆 Program OSN</h3>
                    </div>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div onclick="renderList('Info', 10, '📢 Informasi Umum')" class="bg-white p-5 rounded-2xl border-2 border-dashed flex justify-between items-center cursor-pointer font-black text-xs uppercase text-slate-500">📢 Informasi Umum <span>➡️</span></div>
                    <div onclick="renderList('Apps', 10, '🛠️ Aplikasi Pendukung')" class="bg-white p-5 rounded-2xl border-2 border-dashed flex justify-between items-center cursor-pointer font-black text-xs uppercase text-slate-500">🛠️ Aplikasi Pendukung <span>➡️</span></div>
                </div>
            `;
        }

        function renderKelas(kls) {
            document.getElementById('breadcrumb').innerHTML = `🏠 Beranda / ${kls.toUpperCase()}`;
            document.getElementById('main-content').innerHTML = `
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-10">
                    <div class="bg-blue-50/50 p-8 rounded-[3rem] border border-blue-100">
                        <h2 class="font-black text-blue-900 mb-6 uppercase italic tracking-widest text-sm">Semester 1</h2>
                        <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">${generateSlots(kls, 1, 15)}</div>
                    </div>
                    <div class="bg-emerald-50/50 p-8 rounded-[3rem] border border-emerald-100">
                        <h2 class="font-black text-emerald-900 mb-6 uppercase italic tracking-widest text-sm">Semester 2</h2>
                        <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">${generateSlots(kls, 2, 15)}</div>
                    </div>
                </div>`;
        }

        function generateSlots(prefix, sem, count) {
            let html = "";
            for(let i=1; i<=count; i++) {
                const key = sem === 0 ? `${prefix}_P${i}` : `${prefix}_S${sem}_M${i}`;
                const data = storageData[key];
                html += `
                    <div onclick="openMateri('${key}')" class="materi-card p-4 rounded-2xl text-center ${data ? 'filled border-emerald-200' : 'opacity-40 border-dashed'}">
                        <p class="text-[8px] font-black text-slate-400 mb-1 uppercase">Materi ${i}</p>
                        <p class="text-[10px] font-extrabold uppercase truncate">${data ? data.judul : 'Kosong'}</p>
                    </div>`;
            }
            return html;
        }

        function openMateri(key) {
            currentKey = key;
            if(storageData[key]) renderDetail(storageData[key]);
            else if(isAuthorized) showForm();
            else alert("Materi belum diisi oleh Guru.");
        }

        function renderDetail(data) {
            let html = `
                <div class="bg-white p-8 md:p-12 rounded-[3rem] shadow-2xl max-w-4xl mx-auto border-4 border-white animate-fade">
                    <div class="mb-10 border-b pb-6 flex justify-between items-start">
                        <div>
                            <p class="text-[10px] font-black text-blue-600 uppercase mb-2">ID: ${currentKey} • TA ${currentYear}</p>
                            <h1 class="text-3xl font-black text-slate-900 uppercase tracking-tighter">${data.judul}</h1>
                        </div>
                        ${isAuthorized ? `<button onclick="showForm()" class="bg-slate-900 text-white px-5 py-2 rounded-xl text-[10px] font-black uppercase">Edit</button>` : ''}
                    </div>
                    <div class="space-y-4">`;
            
            for(let k in data) {
                if(k === 'judul' || !data[k]) continue;
                if(data[k].startsWith('http')) {
                    html += `<a href="${data[k]}" target="_blank" class="block bg-slate-50 p-5 rounded-2xl border-2 border-slate-100 hover:border-blue-500 transition-all font-black text-[10px] uppercase text-slate-600">Buka ${k.toUpperCase()} ↗️</a>`;
                } else {
                    html += `
                        <div class="bg-slate-50 p-6 rounded-2xl">
                            <p class="text-[9px] font-black text-slate-400 uppercase mb-2">${k}</p>
                            <p class="text-sm font-bold text-slate-700 whitespace-pre-line">${data[k]}</p>
                        </div>`;
                }
            }
            html += `</div>
                <button onclick="renderMainMenu()" class="mt-10 w-full py-4 bg-slate-100 rounded-2xl font-black text-[10px] uppercase text-slate-400 hover:text-slate-600">Kembali</button>
            </div>`;
            document.getElementById('main-content').innerHTML = html;
        }

        function showForm() {
            let type = "Reguler";
            if(currentKey.includes('Eskul')) type = "Eskul";
            else if(currentKey.includes('OSN')) type = "Osn";
            else if(currentKey.includes('Info') || currentKey.includes('Apps')) type = "Reguler"; // Reuse reguler for simplicity or map to 'Lainnya'

            document.getElementById('modal-form').classList.remove('hidden');
            document.getElementById('modal-subtitle').innerText = `${currentKey} - Kategori: ${type}`;
            
            let html = `
                <div>
                    <label class="label-form">Judul Utama Materi/Kegiatan</label>
                    <input type="text" id="in-judul" value="${storageData[currentKey]?.judul || ''}" class="form-input font-black text-blue-700" placeholder="Contoh: Tektonisme & Seisme">
                </div>`;

            const fields = fieldsConfig[type] || fieldsConfig["Reguler"];
            fields.forEach(f => {
                html += `
                    <div>
                        <label class="label-form">${f.label}</label>
                        ${f.type === 'area' ? 
                            `<textarea id="in-${f.id}" class="form-input h-28" placeholder="Masukkan konten teks...">${storageData[currentKey]?.[f.id] || ''}</textarea>` :
                            `<input type="text" id="in-${f.id}" value="${storageData[currentKey]?.[f.id] || ''}" class="form-input" placeholder="Masukkan link https://...">`
                        }
                    </div>`;
            });
            document.getElementById('input-fields').innerHTML = html;
        }

        function saveMateri() {
            const entry = { judul: document.getElementById('in-judul').value };
            if(!entry.judul) return alert("Wajib mengisi judul!");

            document.querySelectorAll('#input-fields input, #input-fields textarea').forEach(el => {
                if(el.id !== 'in-judul') entry[el.id.replace('in-', '')] = el.value;
            });

            storageData[currentKey] = entry;
            localStorage.setItem(`dtbs_geo_db_${currentYear}`, JSON.stringify(storageData));
            alert("Data tersimpan!");
            closeModal();
            renderDetail(entry);
        }

        function searchMateri() {
            const q = document.getElementById('materiSearch').value.toLowerCase();
            if(!q) return renderMainMenu();
            let results = [];
            for(let key in storageData) {
                if(storageData[key].judul.toLowerCase().includes(q)) {
                    results.push(`
                        <div onclick="openMateri('${key}')" class="bg-white p-5 rounded-2xl border-2 border-blue-50 cursor-pointer hover:border-blue-400">
                            <p class="text-[8px] font-black text-blue-300 uppercase">${key}</p>
                            <p class="font-black text-slate-800 text-xs">${storageData[key].judul}</p>
                        </div>`);
                }
            }
            document.getElementById('main-content').innerHTML = `
                <p class="text-[10px] font-black uppercase text-slate-400 mb-4">Hasil Pencarian Otomatis:</p>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">${results.join('') || '<p class="text-slate-400 italic">Tidak ditemukan...</p>'}</div>`;
        }

        function renderOsn() {
            document.getElementById('breadcrumb').innerHTML = "🏠 Beranda / OSN";
            document.getElementById('main-content').innerHTML = `
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    ${['OSN-Geografi', 'OSN-Kebumian', 'OSN-Astronomi'].map(o => `
                        <div onclick="renderList('${o}', 20, '🏆 ${o}')" class="bg-white p-10 rounded-[2.5rem] border border-slate-200 text-center font-black cursor-pointer hover:bg-red-50">
                            <span class="text-4xl block mb-2">🔭</span> ${o.split('-')[1]}
                        </div>`).join('')}
                </div>`;
        }

        function renderList(prefix, count, title) {
            document.getElementById('breadcrumb').innerHTML = `🏠 Beranda / ${prefix.toUpperCase()}`;
            document.getElementById('main-content').innerHTML = `
                <div class="bg-white p-8 rounded-[3rem] border shadow-sm">
                    <h2 class="font-black text-xl mb-6 uppercase italic">${title}</h2>
                    <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-3">${generateSlots(prefix, 0, count)}</div>
                </div>`;
        }

        function authTeacher() {
            const pin = prompt("🔐 PIN Pengelola:");
            if(pin === teacherPin) {
                isAuthorized = true;
                document.getElementById('teacher-panel').classList.remove('hidden');
                document.getElementById('auth-btn').classList.replace('bg-white/10', 'bg-yellow-500');
                renderMainMenu();
                alert("Mode Guru Aktif. Selamat bekerja!");
            }
        }

        function logoutTeacher() { isAuthorized = false; location.reload(); }
        function closeModal() { document.getElementById('modal-form').classList.add('hidden'); }
        function changeYear(y) { localStorage.setItem('dtbs_geo_year', y); location.reload(); }
        function exportData() {
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(storageData));
            const dlAnchorElem = document.createElement('a');
            dlAnchorElem.setAttribute("href", dataStr);
            dlAnchorElem.setAttribute("download", `BACKUP_GEOGRAFI_TA_${currentYear}.json`);
            dlAnchorElem.click();
        }

        setupYear();
        renderMainMenu();
    </script>
</body>
</html>
