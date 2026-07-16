<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Gatsby National Bank</title>
  <style>
    :root{--bg:#090909;--panel:#151515;--gold:#d5ad4f;--cream:#f5eddc;--muted:#aaa}
    *{box-sizing:border-box} body{margin:0;font-family:Georgia,serif;background:radial-gradient(circle at top,#242016,#090909 55%);color:var(--cream);min-height:100vh}
    .wrap{max-width:760px;margin:auto;padding:22px}.frame{border:2px solid var(--gold);padding:22px;position:relative;background:rgba(0,0,0,.7);box-shadow:0 0 25px #000}
    .frame:before,.frame:after{content:"◆";color:var(--gold);position:absolute;top:6px}.frame:before{left:10px}.frame:after{right:10px}
    h1,h2{text-align:center;letter-spacing:.08em;color:var(--gold);margin:.3em 0}.sub{text-align:center;color:var(--muted)}
    input,button,select{width:100%;padding:13px;margin:7px 0;border-radius:7px;border:1px solid #4b4025;background:#111;color:#fff;font-size:16px}
    button{background:linear-gradient(#e0bc61,#a87d22);color:#111;font-weight:700;cursor:pointer;border:none}.secondary{background:#222;color:var(--cream);border:1px solid var(--gold)}
    .balance{font-size:44px;text-align:center;color:var(--gold);margin:20px 0}.card{background:var(--panel);border:1px solid #4b4025;border-radius:10px;padding:14px;margin:10px 0}
    .row{display:flex;gap:8px}.row>*{flex:1}.hidden{display:none}.small{font-size:13px;color:var(--muted)}
    .leader{display:grid;grid-template-columns:38px 1fr auto;gap:8px;padding:10px;border-bottom:1px solid #332d1c}.tx{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid #2a2a2a}.plus{color:#7fe38b}.minus{color:#ff8c8c}
    #qr canvas,#qr img{display:block;margin:12px auto;background:white;padding:8px}.adminBadge{position:fixed;right:10px;bottom:10px;color:#777;font-size:11px}
  </style>
</head>
<body>
<div class="wrap"><div class="frame">
  <h1>GATSBY NATIONAL BANK</h1><p class="sub">La fortune sourit aux plus audacieux.</p>

  <section id="setup" class="hidden card">
    <h2>Configuration requise</h2>
    <p>Ouvre le fichier <b>index.html</b> et remplace les valeurs de <code>firebaseConfig</code>, puis redéploie le dossier.</p>
  </section>

  <section id="join" class="hidden">
    <h2>Ouvrir mon compte</h2>
    <input id="name" maxlength="30" placeholder="Votre prénom ou surnom" />
    <button id="joinBtn">OUVRIR MON COMPTE — 0 $</button>
    <p class="small">Un seul compte par téléphone.</p>
  </section>

  <section id="player" class="hidden">
    <div class="card"><div class="small">Compte de</div><h2 id="playerName"></h2><div id="balance" class="balance">0 $</div></div>
    <div class="row"><button class="secondary" id="showBoard">CLASSEMENT</button><button class="secondary" id="showHistory">HISTORIQUE</button></div>
    <div id="playerContent"></div>
  </section>

  <section id="adminLogin" class="hidden">
    <h2>Accès banquier</h2><input id="pin" type="password" inputmode="numeric" placeholder="Code secret"/><button id="loginBtn">ENTRER</button>
  </section>

  <section id="admin" class="hidden">
    <h2>Tableau du banquier</h2>
    <div class="card"><select id="playerSelect"></select><input id="reason" placeholder="Motif : Charleston, toast, pénalité…" />
      <div class="row"><button data-amt="500">+500</button><button data-amt="1000">+1 000</button><button data-amt="2000">+2 000</button></div>
      <div class="row"><button data-amt="3000">+3 000</button><button data-amt="5000">+5 000</button><button data-amt="10000">+10 000</button></div>
      <div class="row"><button class="secondary" data-amt="-1000">−1 000</button><button class="secondary" data-amt="-5000">−5 000</button></div>
    </div>
    <button class="secondary" id="adminBoard">VOIR LE CLASSEMENT</button>
    <div id="adminContent"></div>
    <div class="card"><h2>QR code des invités</h2><div id="qr"></div><p class="small" id="guestUrl"></p></div>
  </section>
</div></div><div class="adminBadge">Gatsby Bank v2</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script type="module">
import { initializeApp } from 'https://www.gstatic.com/firebasejs/12.2.1/firebase-app.js';
import { getDatabase, ref, set, get, onValue, push, update, runTransaction } from 'https://www.gstatic.com/firebasejs/12.2.1/firebase-database.js';

// COLLE ICI LA CONFIGURATION FOURNIE PAR FIREBASE
const firebaseConfig = {
  apiKey: "AIzaSyA-GeTME_0x9MUjBJnltAkzuIjlIPotL_I",
  authDomain: "gatsby-bank.firebaseapp.com",
  databaseURL: "https://gatsby-bank-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "gatsby-bank",
  storageBucket: "gatsby-bank.firebasestorage.app",
  messagingSenderId: "420852758453",
  appId: "1:420852758453:web:e445446b8b75942b500bfc"
};
const ADMIN_PIN = "1925"; // change ce code
const $=id=>document.getElementById(id); const money=n=>new Intl.NumberFormat('fr-FR').format(n||0)+' $';
const configured=!firebaseConfig.apiKey.includes('REMPLACE');
if(!configured){$('setup').classList.remove('hidden'); throw new Error('Firebase non configuré');}
const app=initializeApp(firebaseConfig), db=getDatabase(app);
const isAdmin=new URLSearchParams(location.search).has('admin');
let currentId=localStorage.getItem('gatsbyPlayerId');

function show(id){['join','player','adminLogin','admin'].forEach(x=>$(x).classList.add('hidden'));$(id).classList.remove('hidden')}
async function join(){const name=$('name').value.trim();if(!name)return alert('Entre ton prénom.');const id=crypto.randomUUID();await set(ref(db,'players/'+id),{name,balance:0,createdAt:Date.now()});localStorage.setItem('gatsbyPlayerId',id);currentId=id;openPlayer()}
function openPlayer(){show('player');onValue(ref(db,'players/'+currentId),s=>{if(!s.exists()){localStorage.removeItem('gatsbyPlayerId');location.reload();return}const p=s.val();$('playerName').textContent=p.name;$('balance').textContent=money(p.balance)});renderBoard('playerContent')}
function renderBoard(target){onValue(ref(db,'players'),s=>{const arr=Object.entries(s.val()||{}).map(([id,p])=>({id,...p})).sort((a,b)=>(b.balance||0)-(a.balance||0));$(target).innerHTML='<div class="card"><h2>Classement</h2>'+arr.map((p,i)=>`<div class="leader"><b>${i+1}</b><span>${escapeHtml(p.name)}</span><b>${money(p.balance)}</b></div>`).join('')+'</div>'})}
function renderHistory(){onValue(ref(db,'transactions/'+currentId),s=>{const arr=Object.values(s.val()||{}).sort((a,b)=>b.at-a.at);$('playerContent').innerHTML='<div class="card"><h2>Historique</h2>'+ (arr.length?arr.map(t=>`<div class="tx"><span>${escapeHtml(t.reason||'Transaction')}</span><b class="${t.amount>=0?'plus':'minus'}">${t.amount>=0?'+':''}${money(t.amount)}</b></div>`).join(''):'<p class="small">Aucune transaction.</p>')+'</div>'})}
function escapeHtml(s){return String(s).replace(/[&<>'"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;',"'":'&#39;','"':'&quot;'}[c]))}
function openAdmin(){show('admin');onValue(ref(db,'players'),s=>{const players=s.val()||{};$('playerSelect').innerHTML=Object.entries(players).sort((a,b)=>a[1].name.localeCompare(b[1].name)).map(([id,p])=>`<option value="${id}">${escapeHtml(p.name)} — ${money(p.balance)}</option>`).join('')});renderBoard('adminContent');const guest=location.origin+location.pathname;$('guestUrl').textContent=guest;$('qr').innerHTML='';new QRCode($('qr'),{text:guest,width:190,height:190})}
async function transact(amount){const id=$('playerSelect').value;if(!id)return alert('Aucun joueur.');const reason=$('reason').value.trim()||'Défi Gatsby';await runTransaction(ref(db,'players/'+id+'/balance'),v=>(v||0)+amount);await push(ref(db,'transactions/'+id),{amount,reason,at:Date.now()});$('reason').value=''}

$('joinBtn').onclick=join;$('showBoard').onclick=()=>renderBoard('playerContent');$('showHistory').onclick=renderHistory;
$('loginBtn').onclick=()=>{if($('pin').value===ADMIN_PIN){sessionStorage.setItem('gatsbyAdmin','1');openAdmin()}else alert('Code incorrect')};$('adminBoard').onclick=()=>renderBoard('adminContent');
document.querySelectorAll('[data-amt]').forEach(b=>b.onclick=()=>transact(Number(b.dataset.amt)));
if(isAdmin){sessionStorage.getItem('gatsbyAdmin')==='1'?openAdmin():show('adminLogin')}else if(currentId)openPlayer();else show('join');
</script>
</body></html>
