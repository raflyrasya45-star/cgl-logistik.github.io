<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CGL Logistik - Operasional System</title>
    <script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-firestore-compat.js"></script>
    <style>
        :root { --primary: #0f172a; --accent: #3b82f6; --success: #10b981; --bg: #f8fafc; }
        body { font-family: 'Inter', sans-serif; background: var(--bg); margin: 0; color: #334155; }
        
        /* Login Screen */
        #loginScreen {
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            height: 100vh; background: var(--primary); color: white; padding: 20px; text-align: center;
        }
        
        #mainApp { display: none; }

        header { background: var(--primary); color: white; padding: 15px; text-align: center; border-bottom: 4px solid var(--accent); }
        .container { padding: 15px; max-width: 1000px; margin: auto; }
        
        /* Stats Dashboard */
        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; margin-bottom: 20px; }
        .stat-box { background: white; padding: 15px; border-radius: 12px; text-align: center; box-shadow: 0 2px 4px rgba(0,0,0,0.05); border: 1px solid #e2e8f0; }
        .stat-box span { font-size: 0.65rem; color: #64748b; font-weight: 800; text-transform: uppercase; display: block; margin-bottom: 5px; }
        .stat-box b { font-size: 1.1rem; color: var(--primary); }

        .card { background: white; padding: 20px; border-radius: 16px; margin-bottom: 20px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); }
        h3 { margin: 0 0 15px 0; font-size: 1rem; border-left: 4px solid var(--accent); padding-left: 10px; color: var(--primary); }

        .grid-form { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; }
        @media (max-width: 600px) { .grid-form { grid-template-columns: 1fr; } }

        input, select, button { width: 100%; padding: 12px; margin: 5px 0; border: 1px solid #cbd5e1; border-radius: 8px; box-sizing: border-box; font-size: 0.9rem; }
        button { background: var(--accent); color: white; border: none; font-weight: bold; cursor: pointer; transition: 0.2s; }
        button:active { transform: scale(0.98); }
        
        .table-wrapper { overflow-x: auto; background: white; border-radius: 8px; }
        table { width: 100%; border-collapse: collapse; font-size: 0.8rem; min-width: 700px; }
        th { background: #f1f5f9; padding: 12px; text-align: left; color: #475569; }
        td { padding: 12px; border-bottom: 1px solid #f1f5f9; vertical-align: middle; }

        .status-tag { padding: 4px 8px; border-radius: 6px; font-size: 0.7rem; font-weight: bold; color: white; }
        .Proses { background: #f59e0b; } .Transit { background: #3b82f6; } .Selesai { background: #10b981; }
        .nominal { color: var(--success); font-weight: bold; }
        .berat { color: #6366f1; font-weight: bold; }
    </style>
</head>
<body>

<div id="loginScreen">
    <div style="font-size: 2.5rem; margin-bottom: 10px;">🛡️</div>
    <h2 style="margin-bottom: 5px;">PT CAKRAWALA GLOBAL LOGISTIK</h2>
    <p style="font-size: 0.7rem; opacity: 0.7; margin-bottom: 20px;">OPERATIONAL & LOGISTICS SYSTEM</p>
    <input type="password" id="passInput" placeholder="Masukkan Password" style="max-width: 300px; text-align: center; color: black;">
    <button onclick="checkLogin()" style="max-width: 300px;">Buka Sistem</button>
</div>

<div id="mainApp">
    <header>
        <div style="font-weight: 800; letter-spacing: 1px;">CGL LOGISTIK - CLOUD DASHBOARD</div>
        <div style="font-size: 0.6rem; opacity: 0.6; cursor: pointer;" onclick="logout()">LOGOUT</div>
    </header>

    <div class="container">
        <div class="stats-grid">
            <div class="stat-box"><span>TOTAL PAKET</span><b id="totalPaket">0</b></div>
            <div class="stat-box"><span>TOTAL BERAT</span><b id="totalBerat">0 Kg</b></div>
            <div class="stat-box"><span>TOTAL OMSET</span><b id="totalOmset">Rp 0</b></div>
        </div>

        <div class="card">
            <h3>➕ Input Pengiriman</h3>
            <div class="grid-form">
                <input type="text" id="customer" placeholder="Nama Customer (Pengirim)">
                <input type="text" id="penerima" placeholder="Nama Penerima">
                <input type="text" id="resi" placeholder="Nomor Resi / AWB">
                <input type="number" id="berat" placeholder="Berat Barang (Kg)">
                <input type="number" id="biaya" placeholder="Biaya Kirim (Rp)">
                <input type="text" id="petugas" placeholder="Nama Petugas">
            </div>
            <select id="status">
                <option value="Proses">Gudang (Proses)</option>
                <option value="Transit">Perjalanan (Transit)</option>
                <option value="Selesai">Diterima (Selesai)</option>
            </select>
            <button onclick="tambahData()" id="btnSave">💾 SIMPAN DATA KE CLOUD</button>
        </div>

        <div class="card">
            <h3>📊 Rekapan Data Real-time</h3>
            <div class="table-wrapper">
                <table>
                    <thead>
                        <tr>
                            <th>Waktu & Resi</th>
                            <th>Pengirim/Penerima</th>
                            <th>Berat</th>
                            <th>Biaya</th>
                            <th>Status</th>
                            <th>Aksi</th>
                        </tr>
                    </thead>
                    <tbody id="tabelData"></tbody>
                </table>
            </div>
            <button onclick="exportKeCSV()" style="background:#16a34a; margin-top: 15px; font-size: 0.8rem;">📥 DOWNLOAD CSV UNTUK EXCEL</button>
        </div>
    </div>
</div>

<script>
    // 1. MASUKKAN FIREBASE CONFIG ANDA
    const firebaseConfig = {
        apiKey: "ISI_API_KEY_ANDA",
        authDomain: "ISI_PROJECT_ID.firebaseapp.com",
        projectId: "ISI_PROJECT_ID",
        storageBucket: "ISI_PROJECT_ID.appspot.com",
        messagingSenderId: "ISI_SENDER_ID",
        appId: "ISI_APP_ID"
    };

    const APP_PASSWORD = "CGL123"; // Ganti password di sini

    firebase.initializeApp(firebaseConfig);
    const db = firebase.firestore();

    function checkLogin() {
        if(document.getElementById('passInput').value === APP_PASSWORD) {
            document.getElementById('loginScreen').style.display = 'none';
            document.getElementById('mainApp').style.display = 'block';
            sessionStorage.setItem('isLogged', 'true');
            startRealtime();
        } else { alert("Password Salah!"); }
    }

    if(sessionStorage.getItem('isLogged') === 'true') {
        document.getElementById('loginScreen').style.display = 'none';
        document.getElementById('mainApp').style.display = 'block';
        startRealtime();
    }

    function logout() { sessionStorage.removeItem('isLogged'); location.reload(); }

    function formatRupiah(angka) {
        return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(angka);
    }

    async function tambahData() {
        const btn = document.getElementById('btnSave');
        const data = {
            customer: document.getElementById('customer').value,
            penerima: document.getElementById('penerima').value,
            resi: document.getElementById('resi').value.toUpperCase(),
            berat: parseFloat(document.getElementById('berat').value) || 0,
            biaya: parseInt(document.getElementById('biaya').value) || 0,
            petugas: document.getElementById('petugas').value,
            status: document.getElementById('status').value,
            waktuInput: new Date().toLocaleString('id-ID'),
            timestamp: firebase.firestore.FieldValue.serverTimestamp()
        };

        if (data.resi && data.customer) {
            btn.disabled = true; btn.innerText = "🔄 Menyimpan...";
            try {
                await db.collection("pengiriman").add(data);
                document.querySelectorAll('input').forEach(i => i.value = '');
            } catch (e) { alert("Error: " + e); }
            btn.disabled = false; btn.innerText = "💾 SIMPAN DATA KE CLOUD";
        } else { alert("Harap lengkapi Resi dan Customer!"); }
    }

    function startRealtime() {
        db.collection("pengiriman").orderBy("timestamp", "desc").onSnapshot((qs) => {
            const tabel = document.getElementById('tabelData');
            let totalBiaya = 0;
            let totalBerat = 0;
            tabel.innerHTML = '';
            
            qs.forEach((doc) => {
                const item = doc.data();
                totalBiaya += item.biaya;
                totalBerat += item.berat;
                tabel.innerHTML += `<tr>
                    <td><b>${item.resi}</b><br><small>${item.waktuInput}</small></td>
                    <td><small>D: ${item.customer}</small><br><small>K: ${item.penerima}</small></td>
                    <td class="berat">${item.berat} Kg</td>
                    <td class="nominal">${formatRupiah(item.biaya)}</td>
                    <td><span class="status-tag ${item.status}">${item.status}</span></td>
                    <td><button onclick="hapusData('${doc.id}')" style="background:none; color:red; border:none; cursor:pointer;">🗑️</button></td>
                </tr>`;
            });

            document.getElementById('totalPaket').innerText = qs.size;
            document.getElementById('totalBerat').innerText = totalBerat.toFixed(2) + " Kg";
            document.getElementById('totalOmset').innerText = formatRupiah(totalBiaya);
        });
    }

    function hapusData(id) { if(confirm("Hapus data ini secara permanen?")) db.collection("pengiriman").doc(id).delete(); }

    function exportKeCSV() {
        let csv = "\uFEFFWaktu,Resi,Customer,Penerima,Berat(Kg),Biaya,Petugas,Status\n";
        db.collection("pengiriman").orderBy("timestamp", "desc").get().then((qs) => {
            qs.forEach(doc => {
                const r = doc.data();
                csv += `"${r.waktuInput}","${r.resi}","${r.customer}","${r.penerima}","${r.berat}","${r.biaya}","${r.petugas}","${r.status}"\n`;
            });
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const link = document.createElement("a");
            link.href = URL.createObjectURL(blob);
            link.download = "Rekap_CGL_Logistik.csv";
            link.click();
        });
    }
</script>
</body>
</html>
