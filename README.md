<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Mercatus Globalis — Shop</title>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">
<style>
:root{
--blue-1:#0a4cff;
--blue-2:#0036d6;
--green-1:#00c873;
--muted:#596671;
--card:#ffffff;
}
*{box-sizing:border-box}
html,body{height:100%;margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,Arial;color:#052028;background:linear-gradient(180deg,var(--blue-1),#0df3a0)}
.wrap{max-width:980px;margin:0 auto;min-height:100vh;padding-bottom:96px}
header{display:flex;align-items:center;gap:12px;padding:12px 16px;position:sticky;top:0;z-index:80;background:linear-gradient(90deg,rgba(3,12,50,0.15),rgba(0,0,0,0.06));backdrop-filter:blur(6px)}
.brand{display:flex;align-items:center;gap:10px}
.logoMark{width:44px;height:44px;border-radius:10px;background:linear-gradient(135deg,var(--blue-2),var(--green-1));display:flex;align-items:center;justify-content:center;color:#fff;font-weight:800;font-size:18px}
.brand h1{color:#fff;font-size:18px;margin:0;letter-spacing:0.2px}
.search{flex:1}
.search input{width:100%;padding:8px 12px;border-radius:999px;border:0;font-size:14px}
.cats{display:flex;gap:10px;overflow-x:auto;padding:12px 16px}
.cat{flex:0 0 auto;padding:8px 14px;background:rgba(255,255,255,0.95);color:#07252a;border-radius:999px;font-weight:700;cursor:pointer;white-space:nowrap;border:0;box-shadow:0 6px 18px rgba(10,20,40,0.06)}
.cat.active{box-shadow:0 12px 30px rgba(3,18,70,0.18);transform:translateY(-3px)}
main{padding:14px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(170px,1fr));gap:14px}
.card{background:var(--card);border-radius:12px;padding:12px;display:flex;flex-direction:column;gap:8px;box-shadow:0 10px 30px rgba(3,12,34,0.06);min-height:260px}
.card img{width:100%;height:140px;object-fit:cover;border-radius:8px}
.title{font-weight:700;font-size:15px;color:#07252a}
.desc{font-size:13px;color:var(--muted);min-height:40px}
.meta{display:flex;justify-content:space-between;align-items:center;gap:8px}
.price{font-weight:800;color:var(--green-1);font-size:16px}
.material{font-size:12px;color:var(--muted)}
.actions{display:flex;gap:8px;margin-top:auto}
.btn{flex:1;padding:10px;border-radius:10px;border:0;font-weight:800;cursor:pointer}
.orderBtn{background:linear-gradient(90deg,var(--blue-2),var(--blue-1));color:#fff}
.waBtn{background:#fff;border:1px solid #eee}
.fab{position:fixed;right:16px;bottom:16px;background:linear-gradient(90deg,var(--green-1),#00e07a);color:#063;padding:12px 14px;border-radius:999px;font-weight:800;box-shadow:0 16px 40px rgba(2,6,23,0.25);cursor:pointer}
footer{padding:18px;text-align:center;color:#042029;font-weight:700}
.modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(2,6,23,0.5);z-index:200;padding:16px}
.modal.show{display:flex}
.box{width:100%;max-width:520px;background:#fff;padding:18px;border-radius:12px;box-shadow:0 30px 90px rgba(2,6,23,0.35)}
.box h3{margin:0 0 8px 0;color:#07252a}
.row{display:flex;gap:8px}
.field{margin:8px 0}
.field input,.field select,.field textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #e6e9ee;font-size:14px}
.closeBtn{float:right;background:#ff5b5b;color:#fff;padding:6px 8px;border:0;border-radius:8px;cursor:pointer}
@media (max-width:480px){
.grid{grid-template-columns:repeat(2,1fr)}
.card{min-height:240px}
.logoMark{width:36px;height:36px;font-size:16px}
}
</style>
</head>
<body>
<div class="wrap">
<header>
<div class="brand"><div class="logoMark">MG</div><h1>Mercatus Globalis</h1></div>
<div class="search"><input id="search" placeholder="Search products or description..." /></div>
</header>
<div class="cats" id="cats"></div>
<main><div id="grid" class="grid">Loading products…</div></main>
<div class="fab" onclick="openContact()">Contact / Orders</div>
<footer>© Mercatus Globalis</footer>
</div>

<div id="modal" class="modal" aria-hidden="true">
<div class="box" role="dialog" aria-modal="true">
<button class="closeBtn" onclick="closeModal()">Close</button>
<h3 id="modalTitle">Order</h3>
<div class="field"><label>Product</label><div id="modalProduct"></div></div>
<div class="field"><label>Size</label><select id="f_size"></select></div>
<div class="field"><input id="f_name" placeholder="Full Name" /></div>
<div class="field"><input id="f_phone" placeholder="Phone Number" /></div>
<div class="field"><input id="f_state" placeholder="State" /></div>
<div class="field"><input id="f_city" placeholder="City" /></div>
<div class="field"><input id="f_village" placeholder="Village" /></div>
<div class="field"><input id="f_pin" placeholder="Pincode" /></div>
<div class="field"><label>Payment Method</label><select id="f_payment"><option>Online Payment</option><option>Cash on Delivery</option></select></div>
<div style="margin-top:12px; display:flex; gap:8px">
<button class="btn orderBtn" onclick="sendWhatsOrder()">Send on WhatsApp</button>
<button class="btn" style="background:#f5f7f8;border:1px solid #eee" onclick="closeModal()">Cancel</button>
</div>
</div>
</div>

<script>
const SHEET_ID = "1mdwssLvXos6BG-ajTUlIbwzguTHjD7LP3jRiDITMbIY";
const SHEET_GID = "0";
const SHEET_URL = `https://docs.google.com/spreadsheets/d/${SHEET_ID}/gviz/tq?tqx=out:json&gid=${SHEET_GID}`;
const WH_NUMBER = "919332307996";
const CATEGORY_ORDER = ["Caps","T-Shirts","Pants","Jackets","Shoes","Gadgets","Other"];

let products = [];
let activeCategory = null;
let activeProduct = null;

fetch(SHEET_URL)
.then(r => r.text())
.then(t => {
const json = JSON.parse(t.substring(47, t.length-2));
const rows = json.table.rows || [];
products = rows.map(r=>{
const c = r.c||[];
return {
id:(c[0]?.v||"")+"_"+Math.random().toString(36).slice(2,8),
name:c[0]?.v||"Untitled",
price:c[1]?.v||"0",
material:c[2]?.v||"",
desc:c[3]?.v||"",
category:c[4]?.v||"Other",
sizeRaw:c[5]?.v||"",
img:c[6]?.v||""
};
});
initCategories();
renderProducts();
attachSearch();
})
.catch(err=>{
console.error(err);
document.getElementById('grid').innerHTML="<div style='grid-column:1/-1;padding:20px;background:#fff;border-radius:12px'>Failed to load products. Make sure sheet is public.</div>";
});

function initCategories(){
const cats = Array.from(new Set(products.map(p=>p.category)))
.sort((a,b)=>{
const ai=CATEGORY_ORDER.indexOf(a);
const bi=CATEGORY_ORDER.indexOf(b);
if(ai===-1&&bi===-1) return a.localeCompare(b);
if(ai===-1) return 1;
if(bi===-1) return -1;
return ai-bi;
});
const wrap=document.getElementById('cats');
wrap.innerHTML=cats.map(c=>`<button class="cat" onclick="selectCat('${c}')">${c}</button>`).join('');
if(cats.length) selectCat(cats[0]);
}

function selectCat(cat){
activeCategory=cat;
document.querySelectorAll('.cat').forEach(b=>b.classList.toggle('active',b.textContent===cat));
renderProducts();
}

function attachSearch(){
document.getElementById('search').addEventListener('input',()=>renderProducts());
}

function renderProducts(){
const grid=document.getElementById('grid');
const q=(document.getElementById('search').value||"").toLowerCase();
const filtered=products.filter(p=>p.category===activeCategory && (p.name.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q) || p.material.toLowerCase().includes(q)));
if(!filtered.length){
grid.innerHTML=`<div style="grid-column:1/-1;padding:20px;background:rgba(255,255,255,0.9);border-radius:12px">No products found</div>`;
return;
}
grid.innerHTML=filtered.map(p=>`
<div class="card">
<img src="${p.img||'https://via.placeholder.com/300x200?text=No+Image'}" alt="${p.name}" />
<div class="title">${p.name}</div>
<div class="desc">${p.desc}</div>
<div class="meta"><div><div class="price">₹${p.price}</div><div class="material">${p.material}</div></div></div>
<div><small>Sizes: ${p.sizeRaw||'—'}</small></div>
<div class="actions"><button class="btn orderBtn" onclick="openOrder('${p.id}')">Order</button></div>
</div>
`).join('');
}

function openOrder(id){
const p=products.find(x=>x.id===id);
if(!p) return;
activeProduct=p;
document.getElementById('modalTitle').innerText=`Order: ${p.name}`;
document.getElementById('modalProduct').innerText=`${p.name} — ₹${p.price}`;
const sel=document.getElementById('f_size');
const sizes=p.sizeRaw.split(/[,\\/|;]/).map(s=>s.trim()).filter(Boolean);
sel.innerHTML=sizes.map(sz=>`<option value="${sz}">${sz}</option>`).join('');
["f_name","f_phone","f_state","f_city","f_village","f_pin"].forEach(id=>document.getElementById(id).value="");
document.getElementById('f_payment').value="Online Payment";
document.getElementById('modal').classList.add('show');
}

function closeModal(){document.getElementById('modal').classList.remove('show');}

function sendWhatsOrder(){
const name=document.getElementById('f_name').value||"—";
const size=document.getElementById('f_size').value||"—";
const phone=document.getElementById('f_phone').value||"—";
const state=document.getElementById('f_state').value||"—";
const city=document.getElementById('f_city').value||"—";
const village=document.getElementById('f_village').value||"—";
const pin=document.getElementById('f_pin').value||"—";
const payment=document.getElementById('f_payment').value||"—";
const prod=activeProduct?activeProduct.name:"—";
const price=activeProduct?activeProduct.price:"—";

const msg=`Alert ⚠️ Mercatus Globalis order requests
Product: ${prod}
Price: ₹${price}
Size: ${size}
Name: ${name}
Phone Number: ${phone}
State: ${state}
City: ${city}
Village: ${village}
Pincode: ${pin}
Payment Method: ${payment}`;

window.open(`https://wa.me/${WH_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
closeModal();
}

function openContact(){
window.open(`https://wa.me/${WH_NUMBER}?text=${encodeURIComponent('Hello Mercatus Globalis – I have a query / order')}`, '_blank');
}
</script>
</body>
</html>
