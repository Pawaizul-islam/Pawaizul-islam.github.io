
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SEHATCARE - Health Platform</title>

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" rel="stylesheet">

<style>
:root{
 --green:#119b70;
 --dark:#123c35;
 --light:#eaf8f1;
 --bg:#f5f9f7;
}
*{box-sizing:border-box}
body{
 margin:0;
 background:var(--bg);
 color:var(--dark);
 font-family:Arial,sans-serif;
}
.sidebar{
 width:250px;
 height:100vh;
 position:fixed;
 top:0;
 left:0;
 background:white;
 padding:24px 16px;
 overflow-y:auto;
 border-right:1px solid #e8efeb;
 z-index:100;
}
.logo{
 color:var(--green);
 font-size:25px;
 font-weight:800;
 margin-bottom:30px;
}
.menu{
 display:flex;
 align-items:center;
 gap:13px;
 padding:13px;
 margin:5px 0;
 border-radius:10px;
 color:#62736c;
 cursor:pointer;
 transition:.2s;
}
.menu:hover,.menu.active{
 background:var(--light);
 color:var(--green);
}
.menu i{width:22px}
.main{
 margin-left:250px;
 padding:25px;
}
.topbar{
 display:flex;
 justify-content:space-between;
 align-items:center;
 background:white;
 padding:15px 20px;
 border-radius:15px;
 margin-bottom:25px;
}
.hero{
 background:linear-gradient(120deg,#087c5c,#21b78a);
 color:white;
 padding:35px;
 border-radius:20px;
}
.hero h1{
 font-size:clamp(25px,4vw,40px);
 font-weight:800;
}
.card-custom{
 background:white;
 padding:23px;
 border-radius:16px;
 border:1px solid #e8efeb;
 height:100%;
 transition:.25s;
}
.card-custom:hover{
 transform:translateY(-4px);
 box-shadow:0 10px 25px #0000000c;
}
.icon-box{
 width:50px;
 height:50px;
 display:grid;
 place-items:center;
 border-radius:13px;
 background:var(--light);
 color:var(--green);
 font-size:21px;
 margin-bottom:15px;
}
.btn-main{
 background:var(--green);
 color:white;
 border:none;
 padding:11px 20px;
 border-radius:10px;
}
.btn-main:hover{
 background:#087d5a;
 color:white;
}
.page{display:none}
.page.active{display:block}
.form-control,.form-select{
 padding:12px;
 border-radius:10px;
}
.section-title{
 font-weight:800;
 margin:30px 0 20px;
}
.badge-soft{
 background:var(--light);
 color:var(--green);
 padding:7px 12px;
 border-radius:20px;
}
.table{
 background:white;
}
footer{
 text-align:center;
 color:#83938b;
 padding:30px;
}
@media(max-width:850px){
 .sidebar{
 width:70px;
 padding:15px 8px;
 }
 .logo{
 font-size:0;
 text-align:center;
 }
 .logo i{font-size:25px}
 .menu{
 justify-content:center;
 font-size:0;
 }
 .menu i{font-size:18px}
 .main{margin-left:70px;padding:15px}
 .menu span{display:none}
}
@media(max-width:500px){
 .hero{padding:23px}
 .topbar{padding:12px}
 .main{padding:10px}
}
</style>
</head>

<body>

<!-- SIDEBAR -->
<aside class="sidebar">
<div class="logo">
<i class="fa-solid fa-heart-pulse"></i> SEHATCARE
</div>

<div class="menu active" onclick="showPage('home',this)">
<i class="fa fa-house"></i><span>Dashboard</span>
</div>
<div class="menu" onclick="showPage('detect',this)">
<i class="fa fa-stethoscope"></i><span>Deteksi Gejala</span>
</div>
<div class="menu" onclick="showPage('disease',this)">
<i class="fa fa-book-medical"></i><span>Data Penyakit</span>
</div>
<div class="menu" onclick="showPage('medicine',this)">
<i class="fa fa-pills"></i><span>Informasi Obat</span>
</div>
<div class="menu" onclick="showPage('food',this)">
<i class="fa fa-apple-whole"></i><span>Makanan Sehat</span>
</div>
<div class="menu" onclick="showPage('doctor',this)">
<i class="fa fa-user-doctor"></i><span>Konsultasi Dokter</span>
</div>
<div class="menu" onclick="showPage('prescription',this)">
<i class="fa fa-file-prescription"></i><span>Resep Dokter</span>
</div>
<div class="menu" onclick="showPage('booking',this)">
<i class="fa fa-calendar-check"></i><span>Booking Dokter</span>
</div>
<div class="menu" onclick="showPage('history',this)">
<i class="fa fa-clock-rotate-left"></i><span>Riwayat</span>
</div>
<div class="menu" onclick="showPage('article',this)">
<i class="fa fa-newspaper"></i><span>Artikel</span>
</div>
<div class="menu" onclick="showPage('profile',this)">
<i class="fa fa-user"></i><span>Profil Saya</span>
</div>
</aside>

<!-- MAIN -->
<main class="main">

<div class="topbar">
<div>
<strong>SEHATCARE</strong>
<div class="small text-secondary">Health Information System</div>
</div>
<div>
<i class="fa fa-bell text-success me-3"></i>
<i class="fa fa-user-circle fs-4"></i>
</div>
</div>

<!-- DASHBOARD -->
<section id="home" class="page active">

<div class="hero">
<p>SELAMAT DATANG DI SEHATCARE</p>
<h1>Jaga Kesehatan,<br>Mulai Dari Sekarang.</h1>
<p>Platform informasi kesehatan untuk seluruh masyarakat.</p>
<button class="btn btn-light text-success mt-2"
onclick="showPage('detect')">
<i class="fa fa-stethoscope"></i> Periksa Gejala
</button>
</div>

<h4 class="section-title">Ringkasan Layanan</h4>

<div class="row g-3">
<div class="col-md-4">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-book-medical"></i></div>
<h3 id="diseaseCount">8</h3>
Informasi Penyakit
</div>
</div>
<div class="col-md-4">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-pills"></i></div>
<h3 id="medicineCount">6</h3>
Informasi Obat
</div>
</div>
<div class="col-md-4">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-calendar"></i></div>
<h3 id="bookingCount">0</h3>
Jadwal Pemeriksaan
</div>
</div>
</div>

<h4 class="section-title">Layanan Utama</h4>

<div class="row g-3">
<div class="col-md-4">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-heart-pulse"></i></div>
<h5>Deteksi Gejala</h5>
<p class="text-secondary">Catat dan evaluasi awal gejala kesehatan.</p>
<button class="btn btn-main" onclick="showPage('detect')">Mulai</button>
</div>
</div>
<div class="col-md-4">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-apple-whole"></i></div>
<h5>Makanan Sehat</h5>
<p class="text-secondary">Pelajari makanan untuk pola hidup sehat.</p>
<button class="btn btn-main" onclick="showPage('food')">Lihat</button>
</div>
</div>
<div class="col-md-4">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-user-doctor"></i></div>
<h5>Konsultasi</h5>
<p class="text-secondary">Ajukan permintaan konsultasi dokter.</p>
<button class="btn btn-main" onclick="showPage('doctor')">Konsultasi</button>
</div>
</div>
</div>
</section>

<!-- DETEKSI -->
<section id="detect" class="page">
<h3 class="section-title">Pemeriksaan Awal Gejala</h3>
<div class="card-custom">
<p>Pilih semua gejala yang sedang dialami.</p>

<div class="row" id="symptomList">
</div>

<hr>
<h5 class="text-danger">Tanda bahaya</h5>
<div id="dangerList"></div>

<button class="btn btn-main mt-3" onclick="checkSymptoms()">
Periksa Sekarang
</button>

<div id="result" class="mt-4"></div>
</div>
</section>

<!-- PENYAKIT -->
<section id="disease" class="page">
<h3 class="section-title">Informasi Penyakit</h3>
<input class="form-control mb-3" id="searchDisease"
placeholder="Cari penyakit..."
oninput="renderDiseases()">
<div class="row g-3" id="diseaseList"></div>
</section>

<!-- OBAT -->
<section id="medicine" class="page">
<h3 class="section-title">Informasi Obat</h3>
<div class="alert alert-warning">
Informasi ini bersifat edukasi. Penggunaan obat harus mengikuti petunjuk tenaga medis dan label resmi.
</div>
<input class="form-control mb-3" id="searchMedicine"
placeholder="Cari nama obat..."
oninput="renderMedicines()">
<div class="row g-3" id="medicineList"></div>
</section>

<!-- MAKANAN -->
<section id="food" class="page">
<h3 class="section-title">Rekomendasi Makanan Sehat</h3>
<div class="row g-3" id="foodList"></div>
</section>

<!-- DOKTER -->
<section id="doctor" class="page">
<h3 class="section-title">Konsultasi Dokter</h3>
<div class="card-custom">
<h5>Formulir Konsultasi</h5>
<form onsubmit="sendConsultation(event)">
<input required class="form-control mb-3"
id="patientName" placeholder="Nama lengkap">
<select class="form-select mb-3" id="consultType">
<option>Dokter umum</option>
<option>Dokter penyakit dalam</option>
<option>Dokter kulit</option>
<option>Dokter anak</option>
<option>Dokter gizi</option>
</select>
<textarea required class="form-control mb-3"
id="complaint" rows="4"
placeholder="Tuliskan keluhan kesehatan"></textarea>
<button class="btn btn-main">Kirim Permintaan</button>
</form>
<div id="consultResult" class="mt-3"></div>
</div>
</section>

<!-- RESEP -->
<section id="prescription" class="page">
<h3 class="section-title">Resep Dokter</h3>
<div class="alert alert-info">
Resep digital yang sah hanya dapat diterbitkan oleh dokter setelah pemeriksaan. Formulir berikut hanya simulasi tampilan resep.
</div>
<div class="card-custom">
<h5>Informasi Resep Saya</h5>
<div id="prescriptionList">
Belum ada resep yang diterbitkan.
</div>
</div>
</section>

<!-- BOOKING -->
<section id="booking" class="page">
<h3 class="section-title">Booking Pemeriksaan</h3>
<div class="card-custom">
<form onsubmit="bookDoctor(event)">
<input required id="bookName" class="form-control mb-3"
placeholder="Nama pasien">
<select id="bookDoctor" class="form-select mb-3">
<option>Dokter umum</option>
<option>Dokter penyakit dalam</option>
<option>Dokter kulit</option>
<option>Dokter anak</option>
</select>
<input required id="bookDate" type="date"
class="form-control mb-3">
<input required id="bookTime" type="time"
class="form-control mb-3">
<button class="btn btn-main">Buat Booking</button>
</form>
<div id="bookingResult" class="mt-3"></div>
</div>
</section>

<!-- RIWAYAT -->
<section id="history" class="page">
<h3 class="section-title">Riwayat Aktivitas</h3>
<div class="card-custom">
<div id="historyList">Belum ada aktivitas.</div>
</div>
</section>

<!-- ARTIKEL -->
<section id="article" class="page">
<h3 class="section-title">Artikel Kesehatan</h3>
<div class="row g-3">
<div class="col-md-6">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-heart"></i></div>
<h5>Pentingnya Menjaga Kesehatan</h5>
<p>Biasakan hidup sehat, menjaga kebersihan, istirahat cukup dan berolahraga.</p>
</div>
</div>
<div class="col-md-6">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-apple-whole"></i></div>
<h5>Pola Makan Seimbang</h5>
<p>Konsumsi beragam makanan bergizi sesuai kebutuhan tubuh.</p>
</div>
</div>
<div class="col-md-6">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-person-walking"></i></div>
<h5>Manfaat Olahraga</h5>
<p>Aktivitas fisik teratur membantu menjaga kesehatan tubuh.</p>
</div>
</div>
<div class="col-md-6">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-bed"></i></div>
<h5>Pentingnya Istirahat</h5>
<p>Tidur cukup membantu menjaga fungsi tubuh.</p>
</div>
</div>
</div>
</section>

<!-- PROFIL -->
<section id="profile" class="page">
<h3 class="section-title">Profil Pengguna</h3>
<div class="card-custom">
<div class="icon-box"><i class="fa fa-user"></i></div>
<h5>Profil Saya</h5>
<input id="profileName" class="form-control mb-3"
placeholder="Nama lengkap">
<input id="profileEmail" type="email"
class="form-control mb-3" placeholder="Email">
<input id="profilePhone" class="form-control mb-3"
placeholder="Nomor telepon">
<button class="btn btn-main" onclick="saveProfile()">
Simpan Profil
</button>
<div id="profileResult" class="mt-3"></div>
</div>
</section>

<footer>
<strong>SEHATCARE</strong>
<p>Informasi Kesehatan untuk Semua Masyarakat</p>
<small>© 2026 SEHATCARE</small>
</footer>
</main>

<script>
// NAVIGASI
function showPage(id,element){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 document.querySelectorAll('.menu').forEach(m=>m.classList.remove('active'));
 if(element) element.classList.add('active');
 window.scrollTo(0,0);
}

// DATA PENYAKIT
const diseases=[
 {name:"Influenza",category:"Penyakit Dalam",symptom:"Demam, batuk, pilek dan nyeri otot.",care:"Istirahat, cukup cairan dan konsultasi bila gejala memburuk.",food:"Sup, buah dan air putih."},
 {name:"Gastritis",category:"Pencernaan",symptom:"Nyeri ulu hati, mual dan perut tidak nyaman.",care:"Evaluasi penyebab, hindari pemicu yang memperburuk keluhan.",food:"Makanan seimbang sesuai toleransi."},
 {name:"Hipertensi",category:"Penyakit Dalam",symptom:"Sering tanpa gejala, kadang sakit kepala.",care:"Pantau tekanan darah dan ikuti terapi dokter.",food:"Sayuran, buah dan makanan rendah garam."},
 {name:"Diabetes",category:"Penyakit Dalam",symptom:"Sering haus, sering buang air kecil dan mudah lelah.",care:"Pantau gula darah dan ikuti rencana pengobatan dokter.",food:"Sayuran, protein sehat dan karbohidrat terukur."},
 {name:"Dermatitis",category:"Penyakit Kulit",symptom:"Kulit gatal, kemerahan dan iritasi.",care:"Hindari pemicu iritasi dan konsultasi jika memburuk.",food:"Makanan bergizi seimbang."},
 {name:"Anemia",category:"Penyakit Dalam",symptom:"Lemas, pucat dan mudah lelah.",care:"Periksa darah dan cari penyebabnya.",food:"Sumber zat besi dan vitamin C."},
 {name:"Konjungtivitis",category:"Penyakit Mata",symptom:"Mata merah, gatal dan berair.",care:"Jaga kebersihan mata dan periksa bila nyeri atau penglihatan terganggu.",food:"Pola makan bergizi."},
 {name:"Tinea",category:"Penyakit Kulit",symptom:"Ruam melingkar dan gatal.",care:"Pemeriksaan dokter untuk memastikan infeksi jamur.",food:"Pola makan seimbang."}
];

function renderDiseases(){
 let q=document.getElementById('searchDisease').value.toLowerCase();
 document.getElementById('diseaseList').innerHTML=
 diseases.filter(d=>d.name.toLowerCase().includes(q) || d.category.toLowerCase().includes(q))
 .map(d=>`
 <div class="col-md-6">
 <div class="card-custom">
 <span class="badge-soft">${d.category}</span>
 <h5 class="mt-3">${d.name}</h5>
 <p><b>Gejala:</b> ${d.symptom}</p>
 <p><b>Perawatan:</b> ${d.care}</p>
 <p><b>Makanan:</b> ${d.food}</p>
 </div></div>`).join('');
}

// DATA OBAT
const medicines=[
 {name:"Paracetamol",use:"Pereda demam dan nyeri.",warning:"Perhatikan dosis pada label dan hindari penggunaan berlebihan karena dapat merusak hati."},
 {name:"Cetirizine",use:"Antihistamin untuk gejala alergi.",warning:"Dapat menyebabkan kantuk. Konsultasikan penggunaan dengan tenaga medis."},
 {name:"Oralit",use:"Membantu mengganti cairan dan elektrolit saat diare.",warning:"Larutkan sesuai petunjuk kemasan. Periksa bila terdapat tanda dehidrasi berat."},
 {name:"Antasida",use:"Membantu meredakan gejala asam lambung.",warning:"Perhatikan interaksi dengan obat lain dan konsultasikan penggunaan."},
 {name:"Amoxicillin",use:"Antibiotik untuk infeksi bakteri tertentu berdasarkan resep dokter.",warning:"Tidak untuk flu atau infeksi virus. Gunakan hanya atas resep dokter."},
 {name:"Metformin",use:"Obat untuk membantu pengendalian gula darah pada diabetes tipe tertentu.",warning:"Harus berdasarkan resep dan pemantauan tenaga medis."}
];

function renderMedicines(){
 let q=document.getElementById('searchMedicine').value.toLowerCase();
 document.getElementById('medicineList').innerHTML=
 medicines.filter(m=>m.name.toLowerCase().includes(q))
 .map(m=>`
 <div class="col-md-6">
 <div class="card-custom">
 <div class="icon-box"><i class="fa fa-pills"></i></div>
 <h5>${m.name}</h5>
 <p><b>Kegunaan:</b> ${m.use}</p>
 <p class="text-secondary"><b>Perhatian:</b> ${m.warning}</p>
 </div></div>`).join('');
}

// MAKANAN
const foods=[
 ["Sayuran Hijau","Sumber serat, vitamin dan mineral."],
 ["Buah-buahan","Menyediakan vitamin, mineral dan serat."],
 ["Ikan","Sumber protein dan nutrisi penting."],
 ["Telur","Sumber protein berkualitas."],
 ["Oatmeal","Sumber serat yang dapat menjadi bagian pola makan seimbang."],
 ["Yogurt","Mengandung protein dan kalsium."]
];

document.getElementById('foodList').innerHTML=foods.map(f=>`
<div class="col-md-4">
<div class="card-custom">
<div class="icon-box"><i class="fa fa-apple-whole"></i></div>
<h5>${f[0]}</h5><p>${f[1]}</p>
</div></div>`).join('');

// GEJALA
const symptoms=[
"Demam","Batuk","Pilek","Sakit kepala","Pusing","Mual",
"Muntah","Diare","Nyeri perut","Gatal kulit",
"Ruam kulit","Nyeri sendi","Lemas","Sulit tidur"
];

document.getElementById('symptomList').innerHTML=symptoms.map((s,i)=>`
<div class="col-md-6">
<label class="form-check mb-3">
<input class="form-check-input symptom" type="checkbox" value="${s}">
<span class="form-check-label">${s}</span>
</label></div>`).join('');

const dangers=[
["breath","Sesak napas berat"],
["chest","Nyeri dada berat"],
["faint","Pingsan atau penurunan kesadaran"],
["stroke","Wajah mencong atau kelemahan mendadak"],
["bleeding","Pendarahan berat"]
];

document.getElementById('dangerList').innerHTML=dangers.map(d=>`
<div class="form-check mb-2">
<input class="form-check-input danger" type="checkbox" value="${d[0]}" id="${d[0]}">
<label class="form-check-label text-danger" for="${d[0]}">${d[1]}</label>
</div>`).join('');

function checkSymptoms(){
 const selected=[...document.querySelectorAll('.symptom:checked')].map(x=>x.value);
 const danger=[...document.querySelectorAll('.danger:checked')];
 let box=document.getElementById('result');

 if(danger.length){
 box.innerHTML=`<div class="alert alert-danger">
 <h5>PERLU PERTOLONGAN DARURAT</h5>
 Anda melaporkan tanda bahaya. Segera ke IGD atau hubungi layanan darurat medis. Jangan menunggu hasil aplikasi.
 </div>`;
 saveHistory("Pemeriksaan: tanda bahaya dilaporkan");
 return;
 }

 if(!selected.length){
 box.innerHTML='<div class="alert alert-warning">Pilih minimal satu gejala.</div>';
 return;
 }

 box.innerHTML=`
 <div class="alert alert-info">
 <h5>Hasil Pemeriksaan Awal</h5>
 <p>Gejala tercatat: ${selected.map(escapeHTML).join(", ")}</p>
 <p>Sistem belum dapat memastikan penyakit dari gejala tersebut. Kondisi perlu dinilai berdasarkan riwayat kesehatan, pemeriksaan fisik dan bila diperlukan pemeriksaan penunjang.</p>
 <strong>Silakan konsultasikan dengan tenaga medis.</strong>
 </div>`;
 saveHistory("Pemeriksaan gejala: "+selected.join(", "));
}

// KONSULTASI
function sendConsultation(e){
 e.preventDefault();
 let name=document.getElementById('patientName').value;
 let type=document.getElementById('consultType').value;
 let complaint=document.getElementById('complaint').value;

 let record={name,type,complaint,date:new Date().toLocaleString('id-ID')};
 let list=JSON.parse(localStorage.getItem('consultations')||'[]');
 list.push(record);
 localStorage.setItem('consultations',JSON.stringify(list));

 document.getElementById('consultResult').innerHTML=
 '<div class="alert alert-success">Permintaan konsultasi tersimpan di perangkat ini. Ini belum merupakan janji konsultasi dengan dokter.</div>';
 saveHistory("Permintaan konsultasi: "+type);
 e.target.reset();
}

// BOOKING
function bookDoctor(e){
 e.preventDefault();
 let name=document.getElementById('bookName').value;
 let doctor=document.getElementById('bookDoctor').value;
 let date=document.getElementById('bookDate').value;
 let time=document.getElementById('bookTime').value;

 if(date<new Date().toISOString().slice(0,10)){
 alert("Pilih tanggal hari ini atau tanggal mendatang.");
 return;
 }

 let bookings=JSON.parse(localStorage.getItem('bookings')||'[]');
 bookings.push({name,doctor,date,time});
 localStorage.setItem('bookings',JSON.stringify(bookings));

 document.getElementById('bookingResult').innerHTML=
 '<div class="alert alert-success">Data booking disimpan sebagai permintaan lokal. Jadwal belum dikonfirmasi fasilitas kesehatan.</div>';

 document.getElementById('bookingCount').innerText=bookings.length;
 saveHistory("Booking pemeriksaan "+doctor+" - "+date);
 e.target.reset();
}

// RIWAYAT
function saveHistory(activity){
 let history=JSON.parse(localStorage.getItem('history')||'[]');
 history.unshift({activity,date:new Date().toLocaleString('id-ID')});
 localStorage.setItem('history',JSON.stringify(history));
 renderHistory();
}

function renderHistory(){
 let history=JSON.parse(localStorage.getItem('history')||'[]');
 document.getElementById('historyList').innerHTML=history.length?
 history.map(h=>`
 <div class="border-bottom py-3">
 <b>${escapeHTML(h.activity)}</b>
 <div class="text-secondary small">${escapeHTML(h.date)}</div>
 </div>`).join(''):'Belum ada aktivitas.';
}

// PROFIL
function saveProfile(){
 let data={
 name:document.getElementById('profileName').value,
 email:document.getElementById('profileEmail').value,
 phone:document.getElementById('profilePhone').value
 };
 localStorage.setItem('profile',JSON.stringify(data));
 document.getElementById('profileResult').innerHTML=
 '<div class="alert alert-success">Profil tersimpan pada perangkat ini.</div>';
}

function loadProfile(){
 let p=JSON.parse(localStorage.getItem('profile')||'null');
 if(!p)return;
 document.getElementById('profileName').value=p.name||'';
 document.getElementById('profileEmail').value=p.email||'';
 document.getElementById('profilePhone').value=p.phone||'';
}

function escapeHTML(value){
 return String(value).replace(/[&<>"']/g,c=>({
 '&':'&amp;','<':'&lt;','>':'&gt;',
 '"':'&quot;',"'":'&#39;'
 }[c]));
}

// INITIALIZE
renderDiseases();
renderMedicines();
renderHistory();
loadProfile();

document.getElementById('diseaseCount').innerText=diseases.length;
document.getElementById('medicineCount').innerText=medicines.length;
document.getElementById('bookingCount').innerText=
 JSON.parse(localStorage.getItem('bookings')||'[]').length;

</script>
</body>
</html>
