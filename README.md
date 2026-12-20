
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#111111">
<title>NOVA | Premium Smart Living UK</title>
<style>
:root{
 --bg:#101010;--surface:#191919;--surface2:#222;
 --gold:#c9a96e;--gold2:#e5c992;--text:#f5f2ec;
 --muted:#aaa39a;--line:#34312c;--green:#6bb88b;--red:#e17b7b;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,sans-serif}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
header{background:#090909;border-bottom:1px solid var(--line);padding:14px 4%;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:5}
.logo{font:32px Georgia,serif;letter-spacing:6px;color:var(--gold)}
.header-actions{display:flex;gap:7px}
button{border-radius:4px}
.outline{background:transparent;border:1px solid var(--gold);color:var(--gold);padding:10px}
.gold{background:var(--gold);border:1px solid var(--gold);color:#15110b;padding:12px 17px;font-weight:bold}
.gold:hover{background:var(--gold2)}
.hero{min-height:380px;padding:65px 20px;display:flex;align-items:center;justify-content:center;text-align:center;background:linear-gradient(120deg,#0b0b0b,#29251f,#111);border-bottom:1px solid var(--line)}
.hero small{letter-spacing:4px;color:var(--gold)}
.hero h1{font:clamp(38px,8vw,65px) Georgia;margin:20px 0}
.hero p{color:#c4bdb1;line-height:1.7}
main{max-width:1200px;margin:auto;padding:25px 15px}
h2{font:30px Georgia,serif}
h3{font:20px Georgia,serif}
.muted,.notice{color:var(--muted);font-size:12px;line-height:1.6}
.section-head{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
input,select,textarea{width:100%;padding:12px;margin:6px 0;background:#242424;border:1px solid #403c35;color:white;border-radius:4px}
input::placeholder,textarea::placeholder{color:#aaa}
textarea{min-height:75px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}
.product{background:var(--surface);border:1px solid var(--line);border-radius:5px;overflow:hidden}
.product img{width:100%;height:160px;object-fit:cover;background:#242424}
.product-info{padding:12px}
.product-info small{color:var(--gold)}
.product-info h3{font-size:17px;min-height:38px}
.product-info p{font-size:12px;color:var(--muted);min-height:32px}
.price{font-size:18px;color:var(--gold2);font-weight:bold;margin:12px 0}
.actions{display:flex;gap:6px}
.actions button{flex:1;padding:10px 4px;font-size:11px}
.filters{display:flex;gap:8px;overflow-x:auto;padding:12px 0}
.filters button{white-space:nowrap;background:#242424;border:1px solid var(--line);color:white;padding:10px 14px}
.filters button.active{background:var(--gold);color:#111;border-color:var(--gold)}
.panel{background:var(--surface);border:1px solid var(--line);padding:16px;margin:18px 0;border-radius:5px}
.cartrow{display:grid;grid-template-columns:1fr auto auto;gap:8px;align-items:center;border-bottom:1px solid var(--line);padding:12px 0}
.qty{display:flex;gap:7px;align-items:center}
.qty button{background:#333;color:white;border:0;padding:8px 11px}
.summary{background:#222;padding:14px;margin:12px 0}
.row{display:flex;justify-content:space-between;gap:10px;margin:10px 0}
.admin{display:none;background:#111;border:1px solid var(--gold)}
.tabs{display:flex;gap:6px;overflow-x:auto;padding:10px 0}
.tabs button{white-space:nowrap;padding:11px;background:#252525;color:white;border:1px solid var(--line)}
.tabs button.active{background:var(--gold);color:#111}
.tabcontent{display:none}
.tabcontent.active{display:block}
.cards{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
.metric{background:#222;padding:14px;border:1px solid var(--line);border-radius:5px}
.metric small{color:var(--muted)}
.metric strong{display:block;color:var(--gold2);font:24px Georgia;margin-top:9px;overflow-wrap:anywhere}
.inventory,.order,.supplier{padding:14px;background:#222;border:1px solid var(--line);margin:10px 0;overflow-wrap:anywhere}
.tag{display:inline-block;background:#493b22;color:var(--gold2);padding:5px 9px;border-radius:15px;font-size:10px}
.smallbtn{background:#333;color:white;border:0;padding:9px;margin:3px}
.danger{background:#512626;color:#ffd0d0}
.modal{display:none;position:fixed;inset:0;z-index:10;background:#000d;overflow:auto;padding:12px}
.modalbox{max-width:500px;background:#191919;border:1px solid var(--gold);padding:20px;margin:20px auto}
.modalbox img{width:100%;max-height:240px;object-fit:contain}
footer{text-align:center;padding:35px;background:#090909;border-top:1px solid var(--line);color:var(--muted)}
footer .logo{font-size:28px}
a{color:var(--gold2)}
@media(min-width:650px){.grid{grid-template-columns:repeat(3,1fr)}.cards{grid-template-columns:repeat(4,1fr)}}
@media(min-width:950px){.grid{grid-template-columns:repeat(4,1fr)}}
</style>
</head>
<body>

<header>
 <div class="logo">NOVA.</div>
 <div class="header-actions">
  <button class="outline" onclick="openAdmin()">ADMIN</button>
  <button class="gold" onclick="goCart()">BAG (<span id="count">0</span>)</button>
 </div>
</header>

<section class="hero">
 <div>
  <small>PREMIUM SMART LIVING · UNITED KINGDOM</small>
  <h1>Discover a better everyday.</h1>
  <p>Modern technology. Smart gadgets. Beautiful living.</p>
  <button class="gold" onclick="document.getElementById('shop').scrollIntoView({behavior:'smooth'})">EXPLORE NOVA</button>
 </div>
</section>

<main>
<section id="shop">
 <div class="section-head">
  <h2>The NOVA Collection</h2>
  <span class="muted">Premium selection · GBP</span>
 </div>
 <input id="search" placeholder="Search products..." oninput="render()">
 <div class="filters">
  <button class="active" onclick="filter('All',this)">All</button>
  <button onclick="filter('Gadgets',this)">Gadgets</button>
  <button onclick="filter('Electronics',this)">Electronics</button>
  <button onclick="filter('Kitchen',this)">Kitchen</button>
  <button onclick="filter('Smart Home',this)">Smart Home</button>
 </div>
 <div class="grid" id="products"></div>
</section>

<section class="panel" id="basket">
 <h2>Your Shopping Bag</h2>
 <div id="cartItems"></div>
 <div class="summary" id="cartSummary"></div>
 <button class="gold" id="checkoutButton" onclick="checkoutOpen()">CHECKOUT</button>
 <p class="notice">Demonstration checkout only. No real payments are collected.</p>
</section>

<section class="admin panel" id="admin">
 <h2>NOVA BUSINESS STUDIO</h2>
 <p class="notice">Version 7.0 · Premium management · GBP (£)</p>
 <div class="tabs">
  <button class="active" onclick="tab('dashboard',this)">Dashboard</button>
  <button onclick="tab('catalog',this)">Products</button>
  <button onclick="tab('suppliers',this)">Suppliers</button>
  <button onclick="tab('ordersTab',this)">Orders</button>
  <button onclick="tab('calculator',this)">Profit</button>
  <button onclick="tab('dataTab',this)">Data</button>
 </div>

 <div id="dashboard" class="tabcontent active">
  <h2>Business overview</h2>
  <div class="cards" id="metrics"></div>
  <div class="panel">
   <h3>Business activity</h3>
   <div id="businessSummary"></div>
  </div>
  <p class="notice">Estimates only. Unknown costs, taxes, returns and other expenses may affect actual profit.</p>
 </div>

 <div id="catalog" class="tabcontent">
  <h2>Product management</h2>
  <form id="productForm">
   <input id="pname" placeholder="Product name" required maxlength="100">
   <select id="pcat">
    <option>Gadgets</option><option>Electronics</option><option>Kitchen</option><option>Smart Home</option>
   </select>
   <input id="pprice" type="number" min=".01" step=".01" placeholder="Selling price (£)" required>
   <textarea id="pdesc" placeholder="Product description"></textarea>
   <input id="pimage" type="url" placeholder="Photo URL (https://...)">
   <label>Supplier</label>
   <select id="psupplier"><option value="">No supplier selected</option></select>
   <input id="psku" placeholder="SKU">
   <input id="pcost" type="number" min="0" step=".01" placeholder="Product cost (£)">
   <input id="pshipping" type="number" min="0" step=".01" placeholder="Shipping cost (£)">
   <input id="pfees" type="number" min="0" step=".01" placeholder="Other fees (£)">
   <select id="pverify">
    <option>Supplier verification pending</option>
    <option>Supplier verified</option>
    <option>Supplier unavailable</option>
   </select>
   <button class="gold" id="saveProduct">ADD PRODUCT</button>
   <button type="button" class="smallbtn" onclick="resetProduct()">CLEAR</button>
  </form>
  <h3>Current products</h3>
  <div id="inventory"></div>
 </div>

 <div id="suppliers" class="tabcontent">
  <h2>Supplier management</h2>
  <form id="supplierForm">
   <input id="sname" placeholder="Supplier name" required>
   <input id="surl" type="url" placeholder="Supplier website">
   <input id="sdelivery" placeholder="Estimated UK delivery">
   <input id="scontact" placeholder="Contact details / notes">
   <select id="sstatus">
    <option>Not verified</option><option>Verified</option><option>Rejected</option>
   </select>
   <button class="gold">SAVE SUPPLIER</button>
  </form>
  <div id="supplierList"></div>
  <p class="notice">Supplier records do not create automatic supplier orders.</p>
 </div>

 <div id="ordersTab" class="tabcontent">
  <h2>Order management</h2>
  <div class="summary" id="orderStats"></div>
  <div id="orders"></div>
 </div>

 <div id="calculator" class="tabcontent">
  <h2>Profit calculator</h2>
  <label>Selling price (£)</label><input id="calcSale" type="number" value="29.99" min="0" step=".01">
  <label>Product cost (£)</label><input id="calcCost" type="number" value="12" min="0" step=".01">
  <label>Shipping (£)</label><input id="calcShip" type="number" value="3" min="0" step=".01">
  <label>Payment fees (£)</label><input id="calcFees" type="number" value="1" min="0" step=".01">
  <label>Other costs (£)</label><input id="calcOther" type="number" value="0" min="0" step=".01">
  <button class="gold" onclick="calculateProfit()">CALCULATE PROFIT</button>
  <div id="calcResult"></div>
  <p class="notice">Margin = profit divided by selling price × 100.</p>
 </div>

 <div id="dataTab" class="tabcontent">
  <h2>Data management</h2>
  <div class="panel">
   <h3>Import product JSON</h3>
   <input type="file" id="importFile" accept=".json,application/json">
   <button class="gold" onclick="importProducts()">IMPORT PRODUCTS</button>
  </div>
  <div class="panel">
   <h3>Export backups</h3>
   <button class="gold" onclick="exportData('products')">PRODUCTS</button>
   <button class="gold" onclick="exportData('orders')">ORDERS</button>
   <button class="outline" onclick="exportData('all')">ALL DATA</button>
  </div>
  <div class="panel">
   <h3>Storage</h3>
   <p class="notice">Data is stored locally in this browser. Export backups regularly.</p>
   <button class="smallbtn danger" onclick="resetDemo()">RESET DEMO DATA</button>
  </div>
 </div>
</section>
</main>

<footer>
 <div class="logo">NOVA.</div>
 <p>PREMIUM SMART LIVING</p>
 <p>UNITED KINGDOM · GBP (£)</p>
 <p>© 2026 NOVA</p>
</footer>

<div class="modal" id="detailModal">
 <div class="modalbox">
  <button class="outline" onclick="closeDetail()">CLOSE ✕</button>
  <div id="detail"></div>
 </div>
</div>

<div class="modal" id="checkoutModal">
 <div class="modalbox">
  <button class="outline" onclick="checkoutClose()">CLOSE ✕</button>
  <h2>Checkout</h2>
  <form id="checkoutForm">
   <input id="cname" placeholder="Full name" required maxlength="100">
   <input id="cemail" type="email" placeholder="Email" required maxlength="150">
   <input id="cphone" type="tel" placeholder="Phone (optional)">
   <input id="caddress" placeholder="Address" required maxlength="150">
   <input id="ccity" placeholder="City" required maxlength="100">
   <input id="cpostcode" placeholder="UK Postcode" required maxlength="12">
   <div class="summary" id="checkoutTotal"></div>
   <button class="gold">PLACE DEMO ORDER</button>
  </form>
  <p class="notice">Test only. No payment is collected. Do not enter real customer information.</p>
 </div>
</div>

<script>
const starter=[
["USB-C Fast Charger","Gadgets",19.99,"Fast charging accessory","photo-1583863788434-e58a36330cf0"],
["Wireless Earbuds","Gadgets",24.99,"Wireless everyday audio","photo-1606220945770-b5b6c2c55bf1"],
["Bluetooth Speaker","Gadgets",29.99,"Portable sound","photo-1608043152269-423dbba4e7e1"],
["Wireless Headphones","Gadgets",34.99,"Wireless listening","photo-1505740420928-5e560c06d30e"],
["Phone Stand","Gadgets",12.99,"Adjustable phone holder","photo-1586953208448-b95a79798f07"],
["Gaming Headset","Electronics",29.99,"Gaming audio","photo-1599669454699-248893623440"],
["Mini Projector","Electronics",59.99,"Home entertainment","photo-1478720568477-152d9b164e26"],
["Power Bank","Electronics",24.99,"Portable power","photo-1609091839311-d5365f9ff1c5"],
["Air Fryer","Kitchen",49.99,"Modern kitchen appliance","photo-1585515320310-259814833e62"],
["Kitchen Scales","Kitchen",16.99,"Digital food scales","photo-1556911220-e15b29be8c8f"],
["Milk Frother","Kitchen",22.99,"Coffee accessory","photo-1495474472287-4d71bcdd2085"],
["Food Thermometer","Kitchen",14.99,"Digital cooking thermometer","photo-1556911220-bff31c812dba"],
["Smart Plug","Smart Home",17.99,"Smart home control","photo-1558002038-1055907df827"],
["Smart LED Bulb","Smart Home",14.99,"Smart lighting","photo-1507473885765-e6ed057f782c"],
["Smart Sensor","Smart Home",19.99,"Home automation sensor","photo-1558002038-1055907df827"]
];

const initial=starter.map((x,i)=>({
 id:i+1,name:x[0],cat:x[1],price:x[2],desc:x[3],
 image:"https://images.unsplash.com/"+x[4]+"?auto=format&fit=crop&w=700&q=80",
 supplierId:null,supplier:"To be confirmed",sku:"",
 cost:null,shipping:0,fees:0,
 verification:"Supplier verification pending"
}));

function load(key,fallback,old){
 try{
  let v=localStorage.getItem(key);
  if(v!==null)return JSON.parse(v);
  if(old){
   let previous=localStorage.getItem(old);
   if(previous!==null)return JSON.parse(previous);
  }
 }catch(e){}
 return fallback;
}
let products=load("nova70_products",initial,"nova62_products");
let cart=load("nova70_cart",[],"nova62_cart");
let orders=load("nova70_orders",[],"nova62_orders");
let suppliers=load("nova70_suppliers",[],"nova62_suppliers");
if(!Array.isArray(products))products=initial;
if(!Array.isArray(cart))cart=[];
if(!Array.isArray(orders))orders=[];
if(!Array.isArray(suppliers))suppliers=[];
products=products.map(p=>({...p,cost:p.cost===undefined?null:p.cost,shipping:Number(p.shipping||0),fees:Number(p.fees||0),supplierId:p.supplierId??null}));

let category="All",editingProduct=null,editingSupplier=null;

function $(id){return document.getElementById(id)}
function money(n){return "£"+Number(n||0).toFixed(2)}
function esc(s){return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function validImage(s){
 try{let u=new URL(s);return ["https:","http:"].includes(u.protocol)?u.href:""}catch(e){return ""}
}
function save(){
 try{
  localStorage.setItem("nova70_products",JSON.stringify(products));
  localStorage.setItem("nova70_cart",JSON.stringify(cart));
  localStorage.setItem("nova70_orders",JSON.stringify(orders));
  localStorage.setItem("nova70_suppliers",JSON.stringify(suppliers));
 }catch(e){alert("Storage unavailable or full. Export a backup.")}
}
function image(p){
 let src=validImage(p.image);
 return src?`<img src="${esc(src)}" alt="${esc(p.name)}" loading="lazy" onerror="this.style.display='none'">`:'<div style="padding:50px;text-align:center;color:#c9a96e">NOVA</div>';
}
function filter(c,b){
 category=c;
 document.querySelectorAll(".filters button").forEach(x=>x.classList.remove("active"));
 b.classList.add("active");render();
}
function render(){
 let q=$("search").value.toLowerCase();
 let list=products.filter(p=>(category==="All"||p.cat===category)&&(p.name+" "+p.desc+" "+p.cat).toLowerCase().includes(q));
 $("products").innerHTML=list.length?list.map(p=>`
 <article class="product">
 ${image(p)}
 <div class="product-info">
 <small>${esc(p.cat)}</small>
 <h3>${esc(p.name)}</h3>
 <p>${esc(p.desc)}</p>
 <span class="tag">${esc(p.verification||"Product")}</span>
 <div class="price">${money(p.price)}</div>
 <div class="actions">
 <button class="outline" onclick="details(${p.id})">DETAILS</button>
 <button class="gold" onclick="add(${p.id})">ADD</button>
 </div>
 </div>
 </article>`).join(""):"<p>No products found.</p>";
 cartRender();
}
function add(id){cart.push(id);save();cartRender()}
function change(id,n){
 if(n>0)cart.push(id);
 else{let i=cart.indexOf(id);if(i>=0)cart.splice(i,1)}
 save();cartRender();
}
function totals(){
 let sub=cart.reduce((s,id)=>s+(Number(products.find(p=>p.id===id)?.price)||0),0);
 let delivery=sub===0||sub>=50?0:3.99;
 return{sub,delivery,total:sub+delivery};
}
function cartRender(){
 $("count").textContent=cart.length;
 let ids=[...new Set(cart)];
 $("cartItems").innerHTML=ids.length?ids.map(id=>{
  let p=products.find(x=>x.id===id),q=cart.filter(x=>x===id).length;
  return p?`<div class="cartrow"><span>${esc(p.name)}<br>${money(p.price)}</span><div class="qty"><button onclick="change(${id},-1)">−</button>${q}<button onclick="change(${id},1)">+</button></div><b>${money(p.price*q)}</b></div>`:"";
 }).join(""):"Your bag is empty.";
 let t=totals();
 $("cartSummary").innerHTML=`<div class="row"><span>Subtotal</span><b>${money(t.sub)}</b></div><div class="row"><span>Delivery</span><b>${t.delivery?money(t.delivery):"FREE"}</b></div><hr><div class="row"><b>Total</b><b>${money(t.total)}</b></div>`;
 $("checkoutButton").disabled=!cart.length;
}
function goCart(){$("basket").scrollIntoView({behavior:"smooth"})}
function details(id){
 let p=products.find(x=>x.id===id);if(!p)return;
 $("detail").innerHTML=`${image(p)}<h2>${esc(p.name)}</h2><p>${esc(p.desc)}</p><h3>${money(p.price)}</h3><button class="gold" onclick="add(${id});closeDetail()">ADD TO BAG</button>`;
 $("detailModal").style.display="block";
}
function closeDetail(){$("detailModal").style.display="none"}
function checkoutOpen(){
 if(!cart.length)return;
 $("checkoutTotal").textContent="Total: "+money(totals().total);
 $("checkoutModal").style.display="block";
}
function checkoutClose(){$("checkoutModal").style.display="none"}

$("checkoutForm").onsubmit=function(e){
 e.preventDefault();
 if(!cart.length)return;
 let postcode=$("cpostcode").value.trim().toUpperCase();
 if(!/^(GIR 0AA|(?:[A-Z]{1,2}[0-9][A-Z0-9]?\s?[0-9][A-Z]{2}))$/.test(postcode)){
  alert("Enter a valid UK postcode.");return;
 }
 let t=totals();
 let items=cart.map(id=>{
  let p=products.find(x=>x.id===id);
  return p?{id:p.id,name:p.name,price:Number(p.price),cost:p.cost===null?null:Number(p.cost),shipping:Number(p.shipping||0),fees:Number(p.fees||0),quantity:1}:null;
 }).filter(Boolean);
 let o={
  id:"NOVA-"+Date.now(),date:new Date().toISOString(),
  name:$("cname").value,email:$("cemail").value,
  phone:$("cphone").value,address:$("caddress").value,
  city:$("ccity").value,postcode,items,
  subtotal:t.sub,delivery:t.delivery,total:t.total,
  status:"New",payment:"Not paid - demo"
 };
 orders.unshift(o);cart=[];save();checkoutClose();this.reset();render();refreshAdmin();
 alert("Demo order created: "+o.id);
};

function openAdmin(){
 $("admin").style.display="block";
 refreshAdmin();
 $("admin").scrollIntoView({behavior:"smooth"});
}
function tab(id,b){
 document.querySelectorAll(".tabcontent").forEach(x=>x.classList.remove("active"));
 document.querySelectorAll(".tabs button").forEach(x=>x.classList.remove("active"));
 $(id).classList.add("active");b.classList.add("active");
}
function refreshAdmin(){
 renderSuppliersSelect();showInventory();showSuppliers();showOrders();showDashboard();
}
function renderSuppliersSelect(){
 let s=$("psupplier"),old=s.value;
 s.innerHTML='<option value="">No supplier selected</option>'+suppliers.map(x=>`<option value="${x.id}">${esc(x.name)}</option>`).join("");
 if(suppliers.some(x=>String(x.id)===old))s.value=old;
}

// PRODUCTS
function resetProduct(){
 editingProduct=null;$("productForm").reset();$("saveProduct").textContent="ADD PRODUCT";
}
$("productForm").onsubmit=function(e){
 e.preventDefault();
 let price=Number($("pprice").value);
 let cost=$("pcost").value===""?null:Number($("pcost").value);
 let ship=Number($("pshipping").value||0),fee=Number($("pfees").value||0);
 let img=$("pimage").value.trim();
 if(!Number.isFinite(price)||price<=0||(cost!==null&&(!Number.isFinite(cost)||cost<0))||ship<0||fee<0||(img&&!validImage(img))){
  alert("Check product information.");return;
 }
 let sid=$("psupplier").value||null;
 let supplier=suppliers.find(s=>String(s.id)===String(sid));
 let data={
  id:editingProduct??Date.now(),name:$("pname").value.trim(),
  cat:$("pcat").value,price,desc:$("pdesc").value.trim(),
  image:validImage(img),supplierId:sid,
  supplier:supplier?supplier.name:"To be confirmed",
  sku:$("psku").value.trim(),cost,shipping:ship,fees:fee,
  verification:$("pverify").value
 };
 let i=products.findIndex(p=>p.id===data.id);
 if(i>=0)products[i]=data;else products.push(data);
 resetProduct();save();render();refreshAdmin();alert("Product saved.");
};
function editProduct(id){
 let p=products.find(x=>x.id===id);if(!p)return;
 editingProduct=id;
 $("pname").value=p.name;$("pcat").value=p.cat;$("pprice").value=p.price;
 $("pdesc").value=p.desc||"";$("pimage").value=p.image||"";
 $("psupplier").value=p.supplierId||"";$("psku").value=p.sku||"";
 $("pcost").value=p.cost??"";$("pshipping").value=p.shipping||0;
 $("pfees").value=p.fees||0;$("pverify").value=p.verification;
 $("saveProduct").textContent="UPDATE PRODUCT";
 $("productForm").scrollIntoView({behavior:"smooth"});
}
function deleteProduct(id){
 if(!confirm("Delete this product?"))return;
 products=products.filter(p=>p.id!==id);cart=cart.filter(x=>x!==id);
 save();render();refreshAdmin();
}
function showInventory(){
 $("inventory").innerHTML=products.map(p=>{
 let known=p.cost!==null&&p.cost!==undefined;
 let profit=known?p.price-p.cost-p.shipping-p.fees:null;
 let s=suppliers.find(x=>String(x.id)===String(p.supplierId));
 return `<div class="inventory"><b>${esc(p.name)}</b>
 <p>Retail: ${money(p.price)} · SKU: ${esc(p.sku||"-")}</p>
 <p>Supplier: ${esc(s?.name||p.supplier||"Not assigned")}</p>
 <p>${esc(p.verification)}</p>
 <p>Estimated profit: ${known?money(profit):"Unknown"} · Margin: ${known?(profit/p.price*100).toFixed(1)+"%":"Unknown"}</p>
 <button class="smallbtn" onclick="editProduct(${p.id})">EDIT</button>
 <button class="smallbtn danger" onclick="deleteProduct(${p.id})">DELETE</button></div>`;
 }).join("");
}

// SUPPLIERS
$("supplierForm").onsubmit=function(e){
 e.preventDefault();
 let url=$("surl").value.trim();
 if(url&&!/^https?:\/\//i.test(url)){alert("Use a valid website link.");return}
 let data={
  id:editingSupplier??Date.now(),name:$("sname").value.trim(),
  url,delivery:$("sdelivery").value.trim(),
  contact:$("scontact").value.trim(),status:$("sstatus").value
 };
 let i=suppliers.findIndex(s=>s.id===data.id);
 if(i>=0)suppliers[i]=data;else suppliers.push(data);
 editingSupplier=null;this.reset();save();refreshAdmin();alert("Supplier saved.");
};
function editSupplier(id){
 let s=suppliers.find(x=>x.id===id);if(!s)return;
 editingSupplier=id;$("sname").value=s.name;$("surl").value=s.url;
 $("sdelivery").value=s.delivery;$("scontact").value=s.contact;$("sstatus").value=s.status;
 $("supplierForm").scrollIntoView({behavior:"smooth"});
}
function deleteSupplier(id){
 if(!confirm("Delete supplier record?"))return;
 suppliers=suppliers.filter(s=>s.id!==id);
 products.forEach(p=>{if(String(p.supplierId)===String(id)){p.supplierId=null;p.supplier="To be confirmed"}});
 save();refreshAdmin();
}
function showSuppliers(){
 $("supplierList").innerHTML=suppliers.length?suppliers.map(s=>`
 <div class="supplier"><b>${esc(s.name)}</b>
 <p><span class="tag">${esc(s.status)}</span></p>
 <p>Website: ${s.url?`<a href="${esc(s.url)}" target="_blank" rel="noopener">Open supplier</a>`:"Not entered"}</p>
 <p>UK delivery: ${esc(s.delivery||"Unknown")}</p>
 <p>Contact: ${esc(s.contact||"-")}</p>
 <button class="smallbtn" onclick="editSupplier(${s.id})">EDIT</button>
 <button class="smallbtn danger" onclick="deleteSupplier(${s.id})">DELETE</button></div>`).join(""):"No suppliers added.";
}

// ORDERS
function showOrders(){
 let revenue=orders.reduce((s,o)=>s+Number(o.total||0),0);
 $("orderStats").innerHTML=`Total orders: <b>${orders.length}</b><br>Recorded value: <b>${money(revenue)}</b><br>New: ${orders.filter(o=>o.status==="New").length}`;
 $("orders").innerHTML=orders.length?orders.map(o=>`
 <div class="order"><b>${esc(o.id)}</b>
 <p>${new Date(o.date).toLocaleString("en-GB")}</p>
 <p>${esc(o.name)} · ${esc(o.email)}</p>
 <p>${esc(o.address)}, ${esc(o.city)}, ${esc(o.postcode)}</p>
 <p>${(o.items||[]).map(i=>esc(i.name)+" × "+Number(i.quantity||1)).join("<br>")}</p>
 <b>${money(o.total)}</b><p>${esc(o.payment||"Demo")}</p>
 <label>Status</label>
 <select onchange="changeStatus('${esc(o.id)}',this.value)">
 ${["New","Processing","Dispatched","Delivered","Cancelled"].map(s=>`<option ${o.status===s?"selected":""}>${s}</option>`).join("")}
 </select></div>`).join(""):"No orders recorded.";
}
function changeStatus(id,status){
 let o=orders.find(x=>x.id===id);if(o)o.status=status;
 save();showOrders();showDashboard();
}

// DASHBOARD
function showDashboard(){
 let active=orders.filter(o=>o.status!=="Cancelled");
 let revenue=active.reduce((s,o)=>s+Number(o.total||0),0);
 let costs=0,unknown=0;
 active.forEach(o=>(o.items||[]).forEach(i=>{
  if(i.cost===null||i.cost===undefined)unknown++;
  else costs+=(Number(i.cost)+Number(i.shipping||0)+Number(i.fees||0))*Number(i.quantity||1);
 }));
 let profit=revenue-costs;
 $("metrics").innerHTML=`
 <div class="metric"><small>Recorded sales</small><strong>${money(revenue)}</strong></div>
 <div class="metric"><small>Recorded costs</small><strong>${money(costs)}</strong></div>
 <div class="metric"><small>Estimated profit*</small><strong>${money(profit)}</strong></div>
 <div class="metric"><small>Profit margin*</small><strong>${revenue?(profit/revenue*100).toFixed(1):"0.0"}%</strong></div>
 <div class="metric"><small>Total orders</small><strong>${orders.length}</strong></div>
 <div class="metric"><small>Delivered</small><strong>${orders.filter(o=>o.status==="Delivered").length}</strong></div>
 <div class="metric"><small>Products</small><strong>${products.length}</strong></div>
 <div class="metric"><small>Suppliers</small><strong>${suppliers.length}</strong></div>`;
 $("businessSummary").innerHTML=`
 <div class="row"><span>Awaiting processing</span><b>${orders.filter(o=>["New","Processing"].includes(o.status)).length}</b></div>
 <div class="row"><span>Dispatched</span><b>${orders.filter(o=>o.status==="Dispatched").length}</b></div>
 <div class="row"><span>Verified suppliers</span><b>${suppliers.filter(s=>s.status==="Verified").length}</b></div>
 <div class="row"><span>Products pending verification</span><b>${products.filter(p=>p.verification==="Supplier verification pending").length}</b></div>
 <p class="notice">*Estimates exclude unknown costs and may omit taxes, refunds, advertising and other expenses. Unknown item costs: ${unknown}.</p>`;
}

// CALCULATOR
function calculateProfit(){
 let s=Number($("calcSale").value),c=Number($("calcCost").value),
 sh=Number($("calcShip").value),f=Number($("calcFees").value),other=Number($("calcOther").value);
 if(![s,c,sh,f,other].every(Number.isFinite)||s<=0||[c,sh,f,other].some(x=>x<0)){
  alert("Enter valid amounts.");return;
 }
 let cost=c+sh+f+other,profit=s-cost;
 $("calcResult").innerHTML=`<div class="summary"><h3>Estimated profit: ${money(profit)}</h3>
 <div class="row"><span>Sale price</span><b>${money(s)}</b></div>
 <div class="row"><span>Total costs</span><b>${money(cost)}</b></div>
 <div class="row"><span>Profit margin</span><b>${(profit/s*100).toFixed(1)}%</b></div>
 <div class="row"><span>Markup on costs</span><b>${cost?(profit/cost*100).toFixed(1)+"%":"N/A"}</b></div></div>`;
}

// IMPORT AND EXPORT
function importProducts(){
 let file=$("importFile").files[0];
 if(!file){alert("Choose a JSON file.");return}
 let reader=new FileReader();
 reader.onload=function(){
  try{
   let data=JSON.parse(reader.result);
   if(!Array.isArray(data))throw Error("Expected a JSON array.");
   let added=0;
   data.forEach(x=>{
    let price=Number(x.price);
    if(!x.name||!Number.isFinite(price)||price<=0)return;
    products.push({
     id:Date.now()+added,name:String(x.name).slice(0,100),
     cat:["Gadgets","Electronics","Kitchen","Smart Home"].includes(x.cat)?x.cat:"Gadgets",
     price,desc:String(x.desc||"").slice(0,500),image:validImage(x.image),
     supplierId:null,supplier:String(x.supplier||"To be confirmed"),
     sku:String(x.sku||""),cost:x.cost==null?null:Number(x.cost),
     shipping:Number(x.shipping||0),fees:Number(x.fees||0),
     verification:"Supplier verification pending"
    });added++;
   });
   save();render();refreshAdmin();alert(added+" products imported.");
  }catch(e){alert("Import error: "+e.message)}
 };
 reader.readAsText(file);
}
function exportData(type){
 let data=type==="products"?products:type==="orders"?orders:{products,suppliers,orders,cart};
 let blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
 let url=URL.createObjectURL(blob),a=document.createElement("a");
 a.href=url;a.download="nova-"+type+"-backup.json";a.click();
 URL.revokeObjectURL(url);
}
function resetDemo(){
 if(!confirm("Delete local NOVA data? Export a backup first."))return;
 ["nova70_products","nova70_cart","nova70_orders","nova70_suppliers"].forEach(k=>localStorage.removeItem(k));
 products=initial;cart=[];orders=[];suppliers=[];
 save();render();refreshAdmin();alert("Demo reset.");
}

save();render();refreshAdmin();
</script>
</body>
</html>
