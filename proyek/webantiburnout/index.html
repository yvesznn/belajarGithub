<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Anti-Burnout Scheduler</title>
  <style>
    body { font-family: sans-serif; background: #1e1e2e; color: #cdd6f4; padding: 20px; max-width: 950px; margin: auto; }
    input, select, button { padding: 8px; margin: 4px; border-radius: 6px; border: none; }
    button { background: #cba6f7; color: #11111b; font-weight: bold; cursor: pointer; }
    button:disabled { background: #585b70; color: #a6adc8; cursor: not-allowed; }
    table { width: 100%; border-collapse: collapse; margin-top: 15px; font-size: 12px; }
    th, td { border: 1px solid #45475a; padding: 6px; text-align: center; }
    .alert { background: #f38ba8; color: #11111b; padding: 10px; border-radius: 6px; margin-top: 10px; font-weight: bold; }
    .ok { background: #a6e3a1; color: #11111b; padding: 10px; border-radius: 6px; margin-top: 10px; font-weight: bold; }
    .chip { display: inline-flex; align-items: center; background: #313244; padding: 4px 10px; margin: 4px; border-radius: 16px; font-size: 13px; }
    .chip button { background: #f38ba8; color: #11111b; padding: 2px 6px; margin-left: 8px; border-radius: 50%; font-size: 11px; }
  </style>
</head>
<body>

<h2>Anti-Burnout Scheduler</h2>

<div>
  <input id="nama" placeholder="Nama kegiatan (misal: Nugas C++)">
  <select id="kategori">
    <option value="tidur">Tidur</option>
    <option value="nugas">Nugas</option>
    <option value="organisasi">Organisasi</option>
    <option value="nongkrong">Nongkrong</option>
  </select>

  <select id="hari">
    <option value="semua">Setiap Hari (Senin - Minggu)</option>
    <option value="0">Senin</option>
    <option value="1">Selasa</option>
    <option value="2">Rabu</option>
    <option value="3">Kamis</option>
    <option value="4">Jumat</option>
    <option value="5">Sabtu</option>
    <option value="6">Minggu</option>
  </select>

  <input id="durasi" type="number" min="1" max="12" placeholder="Durasi (jam)">
  <select id="prioritas">
    <option value="1">Prioritas 1 (Wajib/Urgent)</option>
    <option value="2">Prioritas 2 (Sedang)</option>
    <option value="3">Prioritas 3 (Santai)</option>
  </select>
  <button onclick="tambahKegiatan()">+ Tambah</button>
  <button onclick="buatJadwal()">Susun Jadwal</button>
  <button id="btnUndo" onclick="undo()" style="background: #89b4fa;" disabled>Undo</button>
  <button id="btnRedo" onclick="redo()" style="background: #94e2d5;" disabled>Redo</button>
  <button onclick="resetSemua()" style="background: #f38ba8;">Reset</button>
</div>

<div id="listInput"></div>
<div id="peringatan"></div>
<div id="tabelHasil"></div>

<script>
  let daftarTugas = [];
  let riwayatUndo = [];
  let riwayatRedo = [];

  let jadwal = Array.from({ length: 7 }, () => Array(24).fill("KOSONG"));
  const namaHari = ["Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu", "Minggu"];

  function simpanState() {
    riwayatUndo.push(JSON.parse(JSON.stringify(daftarTugas)));
    riwayatRedo = [];
    updateTombolHistory();
  }

  function updateTombolHistory() {
    document.getElementById("btnUndo").disabled = riwayatUndo.length === 0;
    document.getElementById("btnRedo").disabled = riwayatRedo.length === 0;
  }

  function undo() {
    if (riwayatUndo.length === 0) return;
    riwayatRedo.push(JSON.parse(JSON.stringify(daftarTugas)));
    daftarTugas = riwayatUndo.pop();
    renderAntrean();
    updateTombolHistory();
  }

  function redo() {
    if (riwayatRedo.length === 0) return;
    riwayatUndo.push(JSON.parse(JSON.stringify(daftarTugas)));
    daftarTugas = riwayatRedo.pop();
    renderAntrean();
    updateTombolHistory();
  }

  function tambahKegiatan() {
    const nama = document.getElementById("nama").value.trim();
    const kategori = document.getElementById("kategori").value;
    const hariVal = document.getElementById("hari").value;
    const durasi = parseInt(document.getElementById("durasi").value);
    const prioritas = parseInt(document.getElementById("prioritas").value);

    if (!nama || isNaN(durasi) || durasi <= 0) {
      alert("Isi nama kegiatan dan durasi (minimal 1 jam) dulu!");
      return;
    }

    simpanState();

    if (hariVal === "semua") {
      for (let h = 0; h < 7; h++) {
        daftarTugas.push({ nama, kategori, hari: h, durasi, prioritas });
      }
    } else {
      daftarTugas.push({ nama, kategori, hari: parseInt(hariVal), durasi, prioritas });
    }

    renderAntrean();
  }

  function hapusKegiatan(index) {
    simpanState();
    daftarTugas.splice(index, 1);
    renderAntrean();
  }

  function renderAntrean() {
    const container = document.getElementById("listInput");
    if (daftarTugas.length === 0) {
      container.innerHTML = "";
      return;
    }
    const itemsHtml = daftarTugas.map((t, idx) =>
      `<span class="chip">${t.nama} [${namaHari[t.hari]}, ${t.durasi}j, P${t.prioritas}] <button onclick="hapusKegiatan(${idx})" title="Hapus">x</button></span>`
    ).join("");
    container.innerHTML = `<p><strong>Antrean (${daftarTugas.length}):</strong><br>${itemsHtml}</p>`;
  }

  function cekBentrok(hari, jamMulai, durasi) {
    if (jamMulai + durasi > 24) return true;
    for (let j = jamMulai; j < jamMulai + durasi; j++) {
      if (jadwal[hari][j] !== "KOSONG") return true;
    }
    return false;
  }

  function buatJadwal() {
    jadwal = Array.from({ length: 7 }, () => Array(24).fill("KOSONG"));
    let urut = [...daftarTugas].sort((a, b) => a.prioritas - b.prioritas);

    let gagalMasuk = [];
    let totalTidur = 0;
    let totalNugas = 0;

    for (let tugas of urut) {
      let masuk = false;
      let startJam = tugas.kategori === "tidur" ? 0 : 7;

      for (let jam = startJam; jam < 24; jam++) {
        if (!cekBentrok(tugas.hari, jam, tugas.durasi)) {
          for (let k = jam; k < jam + tugas.durasi; k++) {
            jadwal[tugas.hari][k] = `${tugas.nama} (${tugas.kategori})`;
          }
          if (tugas.kategori === "tidur") totalTidur += tugas.durasi;
          if (tugas.kategori === "nugas") totalNugas += tugas.durasi;
          masuk = true;
          break;
        }
      }
      if (!masuk) gagalMasuk.push(tugas.nama);
    }

    let pesan = [];
    if (totalTidur < 42) pesan.push(`Kurang tidur! Total tidur seminggu cuma ${totalTidur} jam (minimal 42 jam / 6 jam per hari).`);
    if (totalNugas > 40) pesan.push(`Overwork! Total nugas ${totalNugas} jam seminggu, rawan burnout.`);
    if (gagalMasuk.length > 0) pesan.push(`Jadwal penuh, gagal masuk: ${gagalMasuk.join(", ")}`);

    const boxPeringatan = document.getElementById("peringatan");
    boxPeringatan.innerHTML = pesan.length > 0
      ? `<div class="alert">${pesan.join("<br>")}</div>`
      : `<div class="ok">Jadwal seimbang! Aman dari burnout.</div>`;

    renderTabel();
  }

  function resetSemua() {
    if (daftarTugas.length > 0) simpanState();
    daftarTugas = [];
    jadwal = Array.from({ length: 7 }, () => Array(24).fill("KOSONG"));

    renderAntrean();
    document.getElementById("peringatan").innerHTML = "";
    document.getElementById("tabelHasil").innerHTML = "";

    document.getElementById("nama").value = "";
    document.getElementById("hari").value = "semua";
    document.getElementById("durasi").value = "";
  }

  function renderTabel() {
    let html = `<table><tr><th>Jam</th>${namaHari.map(h => `<th>${h}</th>`).join("")}</tr>`;
    for (let j = 0; j < 24; j++) {
      html += `<tr><td>${String(j).padStart(2, "0")}:00</td>`;
      for (let h = 0; h < 7; h++) {
        let isi = jadwal[h][j];
        html += `<td style="background:${isi === "KOSONG" ? "transparent" : "#313244"}">${isi}</td>`;
      }
      html += `</tr>`;
    }
    html += `</table>`;
    document.getElementById("tabelHasil").innerHTML = html;
  }
</script>
</body>
</html>