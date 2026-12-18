Jangan Lupa Tersenyum Hari ini
<html lang="id">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Absensi Pegawai Puskesmas Camplong</title>
<style>
:root{--g:#087f5b;--d:#075b43;--bg:#f3f7f5;--line:#dce7e1}
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:var(--bg);color:#20312a}
header{background:linear-gradient(120deg,var(--d),#0b9870);color:#fff;text-align:center;padding:25px 15px}
header h1{margin:0 0 7px;font-size:24px}header p{margin:0}
main{max-width:950px;margin:22px auto;padding:0 14px}.card{background:#fff;border:1px solid var(--line);border-radius:14px;padding:18px;margin-bottom:18px;box-shadow:0 4px 15px #1231}
h2{font-size:18px;color:var(--d);margin:0 0 15px}.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
label{display:block;font-weight:600;font-size:14px;margin-bottom:6px}input,select,button{font:inherit}
input[type=text],input[type=date],select{width:100%;padding:11px;border:1px solid #cbd8d1;border-radius:8px;background:white}
.timebox{background:#e8f5ef;border-radius:10px;padding:14px;margin:14px 0;text-align:center}
#clock{font-size:30px;font-weight:bold;color:var(--d);font-variant-numeric:tabular-nums}#today{font-size:14px;margin-top:4px}
.actions{display:flex;flex-wrap:wrap;gap:9px;margin-top:14px}button{border:0;border-radius:8px;padding:11px 15px;background:var(--g);color:#fff;font-weight:bold;cursor:pointer}
button.secondary{background:#e8f0ec;color:#245443}button.danger{background:#b42318}
.camera{display:grid;grid-template-columns:1fr 1fr;gap:12px}video,.preview{width:100%;max-height:280px;aspect-ratio:4/3;object-fit:cover;border-radius:10px;background:#17251f}
.preview{display:flex;align-items:center;justify-content:center;color:#66766e;background:#edf2ef;border:1px dashed #aabbb1;background-size:cover;background-position:center}
.note{font-size:13px;color:#5b6b63;line-height:1.5}.status{font-size:13px;margin-top:7px;min-height:18px}.ok{color:#087f5b}.err{color:#b42318}
.tablewrap{overflow-x:auto}table{width:100%;border-collapse:collapse;min-width:700px;font-size:14px}th,td{padding:10px;border-bottom:1px solid var(--line);text-align:left}th{background:#edf5f0;color:#245443}td img{width:55px;height:55px;object-fit:cover;border-radius:7px}
footer{text-align:center;color:#66766e;font-size:12px;padding:20px}
@media(max-width:650px){.grid,.camera{grid-template-columns:1fr}header h1{font-size:21px}.card{padding:14px}}
</style>
</head>
<body>
<header><h1>ABSENSI PEGAWAI</h1><p>PUSKESMAS CAMPLONG</p></header>
<main>
<section class="card">
<h2>Form Absensi</h2>
<div class="timebox"><div id="clock">00:00:00</div><div id="today"></div></div>
<div class="grid">
 <div><label for="nip">NIP / NIK *</label><input id="nip" type="text" inputmode="numeric" autocomplete="off" placeholder="Masukkan NIP, lalu tunggu data pegawai"><div id="lookupStatus" class="status"></div></div>
 <div><label for="nama">Nama Pegawai</label><input id="nama" type="text" readonly placeholder="Terisi otomatis dari Google Sheets"></div>
 <div><label for="unit">Unit / Ruangan</label><input id="unit" type="text" readonly placeholder="Terisi otomatis dari Google Sheets"></div>
 <div><label for="status">Jenis Absensi *</label><select id="status"><option>Masuk</option><option>Pulang</option><option>Dinas Luar</option></select></div>
</div>
<p class="note">Masukkan NIP/NIK yang terdaftar pada Google Sheets. Nama dan unit akan terisi otomatis. Pastikan NIP/NIK sesuai dengan data master pegawai.</p>
<h2 style="margin-top:20px">Foto Kehadiran</h2>
<div class="camera">
 <div><video id="video" autoplay playsinline muted></video><div class="actions"><button type="button" id="startCamera">Aktifkan Kamera</button><button type="button" id="takePhoto" class="secondary" disabled>Ambil Foto</button></div></div>
 <div><div id="preview" class="preview">Foto akan tampil di sini</div><p class="note">Pilih foto kehadiran dari galeri atau file perangkat Android. Jika kamera tidak tersedia, pilih foto dari perangkat.</p><input id="photoFile" type="file" accept="image/*" capture="user"><
</div>
<div class="actions"><button type="button" id="save">Simpan Absensi</button><button type="button" class="secondary" id="reset">Bersihkan Form</button></div>
<p class="note">Tanggal dan waktu dicatat otomatis mengikuti jam perangkat.</p>
</section>
<section class="card">
<h2>Riwayat Absensi pada Perangkat Ini</h2>
<div class="grid" style="margin-bottom:12px"><div><label for="filterDate">Filter Tanggal</label><input type="date" id="filterDate"></div><div style="display:flex;align-items:end;gap:8px"><button id="export" type="button">Unduh CSV</button><button id="clearAll" type="button" class="danger">Hapus Semua</button></div></div>
<div class="tablewrap"><table><thead><tr><th>No</th><th>Foto</th><th>NIP/NIK</th><th>Nama</th><th>Unit</th><th>Status</th><th>Tanggal & Waktu</th></tr></thead><tbody id="records"><tr><td colspan="7">Belum ada data.</td></tr></tbody></table></div>
<p class="note">Tabel ini merupakan salinan riwayat pada browser yang sedang digunakan. Data absensi utama dikirim ke Google Sheets melalui Apps Script.</p>
</section>
</main><footer>Absensi Pegawai — Puskesmas Camplong</footer>
<script>
/* GANTI URL DI BAWAH DENGAN URL WEB APP APPS SCRIPT SETELAH DEPLOY */
const GOOGLE_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbzsyarxv7uHXIQEVgUOfCTMBw-PUMgxnlMyUEqSV1B88wfhVLLsGbdPTGnES3pvGhhZtA/exec"; // URL berakhiran /exec
const $=id=>document.getElementById(id), KEY='absensi_camplong_v2';
let stream=null,photoData='',lookupTimer=null,lookupRequest=0,pegawaiValid=false;
const pad=n=>String(n).padStart(2,'0');
function clock(){const d=new Date();$('clock').textContent=`${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;$('today').textContent=d.toLocaleDateString('id-ID',{weekday:'long',year:'numeric',month:'long',day:'numeric'});}
setInterval(clock,1000);clock();
function statusLookup(msg,cls=''){ $('lookupStatus').textContent=msg;$('lookupStatus').className='status '+cls; }
function clearEmployee(){ $('nama').value='';$('unit').value='';pegawaiValid=false; }
function lookupNIP(){
 const nip=$('nip').value.trim(); const req=++lookupRequest; clearEmployee();
 if(!nip){statusLookup('');return;}
 if(GOOGLE_SCRIPT_URL.includes('TEMPEL_URL')){statusLookup('URL Google Apps Script belum dipasang di file HTML.','err');return;}
 statusLookup('Mencari data pegawai...');
 const callback='pegawaiCallback'+Date.now()+Math.floor(Math.random()*10000);
 const script=document.createElement('script');
 const cleanup=()=>{delete window[callback];script.remove();};
 window[callback]=(result)=>{
   cleanup();if(req!==lookupRequest)return;
   if(result && result.success && result.data){
     $('nama').value=result.data.nama||'';$('unit').value=result.data.unit||'';
     pegawaiValid=!!result.data.nama;
     statusLookup(pegawaiValid?'Data pegawai ditemukan.':'Data pegawai tidak lengkap.','ok');
   }else{statusLookup((result&&result.message)||'NIP/NIK tidak ditemukan pada data Google Sheets.','err');}
 };
 script.onerror=()=>{cleanup();if(req===lookupRequest)statusLookup('Gagal menghubungi Google Sheets. Periksa URL/deployment dan koneksi internet.','err');};
 script.src=GOOGLE_SCRIPT_URL+'?action=pegawai&nip='+encodeURIComponent(nip)+'&callback='+callback;
 document.body.appendChild(script);
}
$('nip').addEventListener('input',()=>{clearTimeout(lookupTimer);clearEmployee();statusLookup('');lookupTimer=setTimeout(lookupNIP,500);});
$('nip').addEventListener('change',()=>{clearTimeout(lookupTimer);lookupNIP();});
function getRows(){try{return JSON.parse(localStorage.getItem(KEY)||'[]')}catch(e){return []}}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function render(){
 const f=$('filterDate').value,rows=getRows().filter(r=>!f||r.date===f);
 $('records').innerHTML=rows.length?rows.slice().reverse().map((r,i)=>`<tr><td>${rows.length-i}</td><td>${r.photo?`<img src="${r.photo}" alt="Foto pegawai">`:'-'}</td><td>${esc(r.nip)}</td><td>${esc(r.nama)}</td><td>${esc(r.unit||'-')}</td><td>${esc(r.status)}</td><td>${esc(r.datetime)}</td></tr>`).join(''):'<tr><td colspan="7">Tidak ada data.</td></tr>';
}
function showPhoto(src){photoData=src;$('preview').style.backgroundImage=`url("${src}")`;$('preview').textContent='';}
$('startCamera').onclick=async()=>{try{stream=await navigator.mediaDevices.getUserMedia({video:{facingMode:'user'},audio:false});$('video').srcObject=stream;$('takePhoto').disabled=false;}catch(e){alert('Kamera tidak dapat diakses. Izinkan akses kamera atau pilih foto dari perangkat.');}};
$('takePhoto').onclick=()=>{const v=$('video'),c=document.createElement('canvas');if(!v.videoWidth){alert('Kamera belum siap.');return;}c.width=v.videoWidth;c.height=v.videoHeight;c.getContext('2d').drawImage(v,0,0);showPhoto(c.toDataURL('image/jpeg',.72));};
$('photoFile').onchange=e=>{const f=e.target.files[0];if(!f)return;const rd=new FileReader();rd.onload=()=>showPhoto(rd.result);rd.readAsDataURL(f);};
$('save').onclick=async()=>{
 const nip=$('nip').value.trim(),nama=$('nama').value.trim();
 if(!nip){alert('Masukkan NIP/NIK.');return;}
 if(!pegawaiValid||!nama){alert('Data pegawai belum ditemukan. Pastikan NIP/NIK terdaftar di Google Sheets.');return;}
 if(!photoData){alert('Ambil atau pilih foto kehadiran terlebih dahulu.');return;}
 if(GOOGLE_SCRIPT_URL.includes('TEMPEL_URL')){alert('URL Web App Apps Script belum dipasang.');return;}
 const d=new Date(),date=`${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`;
 const record={nip,nama,unit:$('unit').value,status:$('status').value,date,datetime:d.toLocaleString('id-ID'),photo:photoData};
 const btn=$('save');btn.disabled=true;btn.textContent='Mengirim...';
 try{
   // no-cors menghindari preflight lintas domain pada Web App Apps Script.
   // Respons tidak dapat dibaca browser; status final harus diverifikasi di Google Sheets.
   const body=new URLSearchParams({payload:JSON.stringify(record)});
   await fetch(GOOGLE_SCRIPT_URL,{method:'POST',mode:'no-cors',body});
   const rows=getRows();rows.push(record);localStorage.setItem(KEY,JSON.stringify(rows));render();
   alert('Permintaan absensi sudah dikirim ke Google Sheets. Silakan periksa tab Absensi untuk memastikan data masuk.');
   $('nip').value='';clearEmployee();statusLookup('');$('photoFile').value='';photoData='';$('preview').style.backgroundImage='';$('preview').textContent='Foto akan tampil di sini';
 }catch(e){alert('Pengiriman gagal. Periksa koneksi internet dan URL Web App Apps Script. Data belum dapat dipastikan masuk ke Google Sheets.');}
 finally{btn.disabled=false;btn.textContent='Simpan Absensi';}
};
$('reset').onclick=()=>{$('nip').value='';clearEmployee();statusLookup('');$('photoFile').value='';photoData='';$('preview').style.backgroundImage='';$('preview').textContent='Foto akan tampil di sini';};
$('filterDate').onchange=render;
$('export').onclick=()=>{const rows=getRows().filter(r=>!$('filterDate').value||r.date===$('filterDate').value);if(!rows.length){alert('Tidak ada data untuk diunduh.');return;}const q=v=>'"'+String(v??'').replace(/"/g,'""')+'"';const csv=[['NIP/NIK','Nama','Unit','Status','Tanggal','Waktu'].join(';'),...rows.map(r=>[r.nip,r.nama,r.unit,r.status,r.date,r.datetime].map(q).join(';'))].join('\r\n');const a=document.createElement('a');a.href=URL.createObjectURL(new Blob(['\ufeff'+csv],{type:'text/csv;charset=utf-8;'}));a.download='absensi-puskesmas-camplong.csv';a.click();URL.revokeObjectURL(a.href);};
$('clearAll').onclick=()=>{if(confirm('Hapus seluruh riwayat pada perangkat ini?')){localStorage.removeItem(KEY);render();}};
render();window.addEventListener('beforeunload',()=>{if(stream)stream.getTracks().forEach(t=>t.stop());});
</script>
</body></html>
