
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#17202c">
<title>NOVA | Premium Smart Living</title>

<style>
:root{
 --dark:#17202c;
 --gold:#c9ad7e;
 --cream:#f5f3ee;
 --white:#fff;
 --muted:#777;
}
*{box-sizing:border-box}
body{
 margin:0;background:var(--cream);
 color:#252a32;font-family:Arial,sans-serif;
}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
header{
 background:var(--dark);color:white;padding:16px;
 display:flex;align-items:center;justify-content:space-between;
 position:sticky;top:0;z-index:5;
}
.logo{font:29px Georgia;letter-spacing:5px;color:var(--gold)}
.header-actions{display:flex;gap:7px}
.header-actions button{
 background:transparent;color:white;
 border:1px solid #68717d;padding:9px;border-radius:5px;
}
.hero{
 background:linear-gradient(130deg,#17202c,#46566a);
 color:white;text-align:center;padding:60px 20px;
}
.hero small{letter-spacing:3px;color:var(--gold)}
.hero h1{font:42px Georgia;margin:20px 0}
.hero p{color:#d6dbe0;line-height:1.7}
main{max-width:1100px;margin:auto;padding:25px 16px}
h2{font:28px Georgia}
.gold{
 background:var(--gold);color:#17202c;border:0;
 padding:13px 18px;border-radius:4px;font-weight:bold;
}
.secondary{
 background:#eae8e2;color:#252a32;
 border:0;padding:10px;border-radius:4px;
}
.danger{background:#f5dddd;color:#922b2b}
.search,.field{
 width:100%;padding:13px;border:1px solid #ddd;
 border-radius:5px;margin:8px 0;background:white;
}
.filters{display:flex;gap:8px;overflow-x:auto;padding:12px 0 18px}
.filters button{
 flex-shrink:0;background:white;border:1px solid #ddd;
 padding:10px 14px;border-radius:20px;
}
.filters button.active{background:var(--dark);color:white}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}
.product{
 background:white;border:1px solid #e8e5df;
 border-radius:7px;overflow:hidden;
}
.product img{
 width:100%;height:160px;object-fit:cover;
 display:block;background:#ddd;
}
.placeholder{
 height:160px;display:grid;place-items:center;
 background:#e6e2d9;font:38px Georgia;color:#485466;
}
.info{padding:12px}
.info small{color:#897653}
.info h3{font:17px Georgia;margin:8px 0}
.info p{font-size:12px;color:#777;min-height:30px}
.price{font-weight:bold;margin:12px 0}
.actions{display:flex;gap:6px}
.actions button{flex:1;font-size:11px;padding:11px 5px}
.stock{
 display:inline-block;font-size:10px;padding:5px 8px;
 border-radius:20px;background:#eee;color:#555;
}
.available{background:#e0eee3;color:#24643b}
.unavailable{background:#f6e2e0;color:#a12e28}
.panel{
 background:white;padding:18px;border-radius:8px;margin-top:25px;
}
.cartrow{
 display:grid;grid-template-columns:1fr auto auto;
 align-items:center;gap:9px;padding:13px 0;
 border-bottom:1px solid #eee;
}
.qty{display:flex;align-items:center;gap:8px}
.qty button{
 width:30px;height:30px;border:0;
 background:#eae8e2;border-radius:4px;
}
.admin{display:none;background:#eeece6}
.admin input,.admin select,.admin textarea{
 display:block;width:100%;padding:13px;margin:9px 0;
 border:1px solid #d8d5ce;border-radius:5px;background:white;
}
.admin textarea{min-height:75px}
.admin-section{
 background:white;padding:15px;border-radius:7px;margin:18px 0;
}
.inventory,.order{
 background:#f7f6f2;padding:14px;margin:10px 0;border-radius:6px;
 overflow-wrap:anywhere;
}
.order select{max-width:230px}
.notice{font-size:12px;color:#777;line-height:1.6}
.modal{
 display:none;position:fixed;inset:0;background:#0009;
 z-index:10;overflow:auto;padding:15px;
}
.modalbox{
 max-width:490px;margin:20px auto;background:white;
 border-radius:9px;padding:20px;
}
.modalbox img{width:100%;max-height:260px;object-fit:contain}
.summary{
 background:#f5f3ee;padding:14px;border-radius:6px;margin:15px 0;
}
.rowline{display:flex;justify-content:space-between;gap:10px;margin:9px 0}
.empty{text-align:center;color:#777;padding:20px}
footer{
 background:var(--dark);color:#d6c6aa;
 text-align:center;padding:30px;margin-top:35px;
}
@media(min-width:650px){
 .grid{grid-template-columns:repeat(3,1fr)}
 .hero h1{font-size:54px}
}
@media(min-width:950px){
 .grid{grid-template-columns:repeat(4,1fr)}
}
</style>
</head>

<body>

<header>
 <div class="logo">NOVA.</div>
 <div class="header-actions">
  <button onclick="openAdmin()">ADMIN</button>
  <button onclick="goCart()">BAG (<span id="count">0</span>)</button>
 </div>
</header>

<section class="hero">
 <small>SMART LIVING · BETTER EVERYDAY</small>
 <h1>Technology meets lifestyle.</h1>
 <p>Discover smart gadgets, electronics and modern home essentials.</p>
 <button class="gold"
 onclick="document.getElementById('shop').scrollIntoView({behavior:'smooth'})">
 EXPLORE PRODUCTS
 </button>
</section>

<main id="shop">

<h2>Discover NOVA</h2>

<input id="search" class="search"
 placeholder="Search products..." oninput="render()">

<div class="filters">
 <button class="active" onclick="setCategory('All',this)">All</button>
 <button onclick="setCategory('Gadgets',this)">Gadgets</button>
 <button onclick="setCategory('Electronics',this)">Electronics</button>
 <button onclick="setCategory('Kitchen',this)">Kitchen</button>
 <button onclick="setCategory('Home',this)">Home</button>
</div>

<div class="grid" id="products"></div>

<section class="panel" id="basket">
 <h2>Your Shopping Bag</h2>
 <div id="cartItems"></div>
 <div class="summary" id="cartSummary"></div>
 <button class="gold" id="checkoutButton" onclick="openCheckout()" block>
 PROCEED TO CHECKOUT
 </button>
 <p class="notice">Demonstration checkout. No online payment is collected.</p>
</section>

<section class="admin panel" id="admin">
 <h2>NOVA ADMIN</h2>
 <p>Manage products, orders and business performance.</p>

 <form id="productForm">
  <input id="pname" placeholder="Product name" required maxlength="80">

  <select id="pcat">
   <option>Gadgets</option>
   <option>Electronics</option>
   <option>Kitchen</option>
   <option>Home</option>
  </select>

  <input id="pprice" type="number" min="0.01" step="0.01"
   placeholder="Selling price (£)" required>

  <textarea id="pdesc" placeholder="Product description" maxlength="500"></textarea>
  <input id="pimage" type="url" placeholder="Product image URL">

  <h3>Supplier information</h3>
  <select id="psupplier">
   <option>Maibo</option>
   <option>Droper</option>
   <option>AMEEGO</option>
   <option>Other</option>
  </select>

  <input id="psku" placeholder="Supplier SKU">
  <input id="pcost" type="number" min="0" step="0.01" placeholder="Product cost (£)">
  <input id="pshipping" type="number" min="0" step="0.01" placeholder="Supplier shipping (£)">
  <input id="pfees" type="number" min="0" step="0.01" placeholder="Payment fees (£)">

  <select id="pstock">
   <option value="Check stock">Check stock</option>
   <option value="In stock">In stock</option>
   <option value="Out of stock">Out of stock</option>
  </select>

  <button class="gold" type="submit" id="saveButton">ADD PRODUCT</button>
  <button class="secondary" type="button" onclick="resetForm()">CLEAR</button>
  <button class="secondary" type="button" onclick="closeAdmin()">CLOSE</button>
 </form>

 <div class="admin-section">
  <h2>Profit Calculator</h2>
  <input id="calcSale" type="number" min="0" placeholder="Selling price (£)">
  <input id="calcCost" type="number" min="0" placeholder="Product cost (£)">
  <input id="calcShipping" type="number" min="0" placeholder="Shipping (£)">
  <input id="calcFees" type="number" min="0" placeholder="Fees (£)">
  <button class="gold" onclick="calculateProfit()">CALCULATE</button>
  <div id="profitResult"></div>
 </div>

 <div class="admin-section">
  <h2>Inventory</h2>
  <div id="inventory"></div>
 </div>

 <div class="admin-section">
  <h2>Order Management</h2>
  <div id="orderStats"></div>
  <div id="orders"></div>
 </div>

 <p class="notice">
  Local demonstration only. The admin panel is not password protected.
 </p>
</section>

</main>

<footer>
 <div class="logo">NOVA.</div>
 <p>SMART LIVING · BETTER EVERYDAY</p>
 <p>UNITED KINGDOM · GBP (£)</p>
 <p>© 2026 NOVA</p>
</footer>

<!-- PRODUCT DETAILS -->
<div class="modal" id="detailModal" onclick="if(event.target===this)closeDetails()">
 <div class="modalbox">
  <button class="secondary" onclick="closeDetails()">CLOSE ✕</button>
  <div id="detailContent"></div>
 </div>
</div>

<!-- CHECKOUT -->
<div class="modal" id="checkoutModal">
 <div class="modalbox">
  <button class="secondary" onclick="closeCheckout()">CLOSE ✕</button>
  <h2>Checkout</h2>
  <p>Delivery address – United Kingdom</p>

  <form id="checkoutForm">
   <input class="field" id="cname" placeholder="Full name" required maxlength="100">
   <input class="field" id="cemail" type="email" placeholder="Email address" required maxlength="150">
   <input class="field" id="cphone" type="tel" placeholder="Phone number" required maxlength="30">
   <input class="field" id="caddress" placeholder="Address line 1" required maxlength="150">
   <input class="field" id="caddress2" placeholder="Address line 2 (optional)" maxlength="150">
   <input class="field" id="ccity" placeholder="Town / City" required maxlength="100">
   <input class="field" id="ccounty" placeholder="County (optional)" maxlength="100">
   <input class="field" id="cpostcode" placeholder="UK Postcode" required maxlength="12">

   <div class="summary" id="checkoutSummary"></div>

   <button class="gold" type="submit" style="width:100%">
    PLACE DEMO ORDER
   </button>
  </form>

  <p class="notice">
   This is a demonstration order. No payment will be taken.
   Do not enter real customer information in this local test version.
  </p>
 </div>
</div>

<!-- ORDER CONFIRMATION -->
<div class="modal" id="confirmationModal">
 <div class="modalbox">
  <h2>Thank you!</h2>
  <p>Your demonstration order has been created.</p>
  <div class="summary" id="confirmationContent"></div>
  <button class="gold" onclick="closeConfirmation()">CONTINUE SHOPPING</button>
 </div>
</div>

<script>

const initial=[
{id:1,name:"Wireless Earbuds",cat:"Gadgets",price:24.99,desc:"Wireless audio accessories for everyday use.",image:"https://images.unsplash.com/photo-1606220945770-b5b6c2c55bf1?w=700",supplier:"Maibo",sku:"",cost:null,shipping:0,fees:0,stock:"Check stock"},
{id:2,name:"Smart Watch",cat:"Gadgets",price:39.99,desc:"Modern wearable technology.",image:"https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=700",supplier:"Maibo",sku:"",cost:null,shipping:0,fees:0,stock:"Check stock"},
{id:3,name:"Bluetooth Speaker",cat:"Electronics",price:29.99,desc:"Portable audio entertainment.",image:"https://images.unsplash.com/photo-1608043152269-423dbba4e7e1?w=700",supplier:"Droper",sku:"",cost:null,shipping:0,fees:0,stock:"Check stock"},
{id:4,name:"Mini Projector",cat:"Electronics",price:59.99,desc:"Compact home entertainment.",image:"https://images.unsplash.com/photo-1478720568477-152d9b164e26?w=700",supplier:"Droper",sku:"",cost:null,shipping:0,fees:0,stock:"Check stock"},
{id:5,name:"Air Fryer",cat:"Kitchen",price:49.99,desc:"Modern kitchen appliance.",image:"https://images.unsplash.com/photo-1585515320310-259814833e62?w=700",supplier:"AMEEGO",sku:"",cost:null,shipping:0,fees:0,stock:"Check stock"},
{id:6,name:"Coffee Machine",cat:"Kitchen",price:69.99,desc:"Coffee for everyday living.",image:"https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=700",supplier:"AMEEGO",sku:"",cost:null,shipping:0,fees:0,stock:"Check stock"},
{id:7,name:"Robot Vacuum",cat:"Home",price:89.99,desc:"Smart home cleaning.",image:"https://images.unsplash.com/photo-1558317374-067fb5f30001?w=700",supplier:"Droper",sku:"",cost:null,shipping:0,fees:0,stock:"Check stock"},
{id:8,name:"Air Purifier",cat:"Home",price:54.99,desc:"Home air care.",image:"https://images.unsplash.com/photo-1585771724684-38269d6639fd?w=700",supplier:"Maibo",sku:"",cost:null,shipping:0,fees:0,stock:"Check stock"}
];

function load(key,fallback){
 try{
  const v=localStorage.getItem(key);
  return v===null?fallback:JSON.parse(v);
 }catch(e){return fallback}
}

let products=load("nova_products",initial);
let cart=load("nova_cart",[]);
let orders=load("nova_orders",[]);
let category="All";
let editing=null;

if(!Array.isArray(products))products=initial;
if(!Array.isArray(cart))cart=[];
if(!Array.isArray(orders))orders=[];

products=products.map(p=>{
 const original=initial.find(x=>x.id===p.id);
 if(original&&!p.image)p.image=original.image;
 return p;
});

function persist(){
 try{
  localStorage.setItem("nova_products",JSON.stringify(products));
  localStorage.setItem("nova_cart",JSON.stringify(cart));
  localStorage.setItem("nova_orders",JSON.stringify(orders));
 }catch(e){
  alert("Storage unavailable. Please check browser storage.");
 }
}

function money(v){
 return "£"+Number(v).toFixed(2);
}

function safeImage(value){
 if(!value)return "";
 try{
  const u=new URL(value);
  return ["https:","http:"].includes(u.protocol)?u.href:"";
 }catch(e){return ""}
}

function esc(v){
 return String(v??"").replace(/[&<>"']/g,c=>({
  "&":"&amp;","<":"&lt;",">":"&gt;",
  '"':"&quot;","'":"&#39;"
 })[c]);
}

function picture(url,name){
 const src=safeImage(url);
 if(!src)return '<div class="placeholder">N.</div>';
 return `<img src="${esc(src)}" alt="${esc(name)}" loading="lazy"
 onerror="this.outerHTML='<div class=placeholder>N.</div>'">`;
}

function setCategory(value,button){
 category=value;
 document.querySelectorAll(".filters button").forEach(b=>b.classList.remove("active"));
 button.classList.add("active");
 render();
}

function render(){
 const q=document.getElementById("search").value.toLowerCase();

 const list=products.filter(p=>
  (category==="All"||p.cat===category)&&
  (p.name.toLowerCase().includes(q)||
   p.cat.toLowerCase().includes(q)||
   (p.desc||"").toLowerCase().includes(q))
 );

 document.getElementById("products").innerHTML=list.length?
 list.map(p=>`
 <article class="product">
  ${picture(p.image,p.name)}
  <div class="info">
   <small>${esc(p.cat)}</small>
   <h3>${esc(p.name)}</h3>
   <p>${esc(p.desc)}</p>
   <span class="stock ${
    p.stock==="In stock"?"available":
    p.stock==="Out of stock"?"unavailable":""
   }">${esc(p.stock||"Check stock")}</span>
   <div class="price">${money(p.price)}</div>
   <div class="actions">
    <button class="secondary" onclick="details(${p.id})">DETAILS</button>
    <button class="gold" onclick="add(${p.id})"
     ${p.stock==="Out of stock"?"disabled":""}>ADD</button>
   </div>
  </div>
 </article>
 `).join("")
 :'<p class="empty">No products found.</p>';

 updateCart();
}

function add(id){
 const p=products.find(x=>x.id===id);
 if(!p||p.stock==="Out of stock")return;
 cart.push(id);
 persist();
 updateCart();
}

function changeQty(id,change){
 const qty=cart.filter(x=>x===id).length;
 if(change>0){
  const p=products.find(x=>x.id===id);
  if(!p||p.stock==="Out of stock")return;
  cart.push(id);
 }else if(qty>0){
  const index=cart.indexOf(id);
  if(index!==-1)cart.splice(index,1);
 }
 persist();
 updateCart();
}

function updateCart(){
 const grouped={};
 cart.forEach(id=>{
  const p=products.find(x=>x.id===id);
  if(p)grouped[id]=(grouped[id]||0)+1;
 });

 const ids=Object.keys(grouped);
 const total=ids.reduce((sum,id)=>{
  const p=products.find(x=>x.id===Number(id));
  return sum+(p?Number(p.price)*grouped[id]:0);
 },0);

 const count=ids.reduce((sum,id)=>sum+grouped[id],0);
 const shipping=total===0?0:(total>=50?0:3.99);

 document.getElementById("count").textContent=count;

 document.getElementById("cartItems").innerHTML=ids.length?
 ids.map(id=>{
  const p=products.find(x=>x.id===Number(id));
  const qty=grouped[id];
  return `
  <div class="cartrow">
   <span><b>${esc(p.name)}</b><br>${money(p.price)} each</span>
   <div class="qty">
    <button onclick="changeQty(${p.id},-1)">−</button>
    <b>${qty}</b>
    <button onclick="changeQty(${p.id},1)">+</button>
   </div>
   <b>${money(p.price*qty)}</b>
  </div>`;
 }).join("")
 :'<p class="empty">Your bag is empty.</p>';

 document.getElementById("cartSummary").innerHTML=`
  <div class="rowline"><span>Subtotal</span><b>${money(total)}</b></div>
  <div class="rowline"><span>Delivery</span><b>${total===0?"£0.00":shipping===0?"FREE":money(shipping)}</b></div>
  <hr>
  <div class="rowline"><b>Total</b><b>${money(total+shipping)}</b></div>
  <small>Free delivery on demonstration orders of £50 or more.</small>
 `;

 document.getElementById("checkoutButton").disabled=count===0;
}

function goCart(){
 document.getElementById("basket").scrollIntoView({behavior:"smooth"});
}

function details(id){
 const p=products.find(x=>x.id===id);
 if(!p)return;

 document.getElementById("detailContent").innerHTML=`
 ${picture(p.image,p.name)}
 <small>${esc(p.cat)}</small>
 <h2>${esc(p.name)}</h2>
 <p>${esc(p.desc)}</p>
 <h3>${money(p.price)}</h3>
 <button class="gold" onclick="add(${p.id});closeDetails()">ADD TO BAG</button>
 `;

 document.getElementById("detailModal").style.display="block";
}

function closeDetails(){
 document.getElementById("detailModal").style.display="none";
}

function openCheckout(){
 if(!cart.length){
  alert("Your bag is empty.");
  return;
 }

 const totals=getTotals();
 document.getElementById("checkoutSummary").innerHTML=`
  <div class="rowline"><span>Subtotal</span><b>${money(totals.subtotal)}</b></div>
  <div class="rowline"><span>Delivery</span><b>${totals.shipping===0?"FREE":money(totals.shipping)}</b></div>
  <hr>
  <div class="rowline"><b>Total</b><b>${money(totals.total)}</b></div>
 `;

 document.getElementById("checkoutModal").style.display="block";
}

function closeCheckout(){
 document.getElementById("checkoutModal").style.display="none";
}

function getTotals(){
 const grouped={};
 cart.forEach(id=>grouped[id]=(grouped[id]||0)+1);

 const items=Object.entries(grouped).map(([id,qty])=>{
  const p=products.find(x=>x.id===Number(id));
  return p?{
   id:p.id,name:p.name,price:Number(p.price),quantity:qty,
   cost:p.cost,shippingCost:p.shipping,fees:p.fees,
   supplier:p.supplier,sku:p.sku
  }:null;
 }).filter(Boolean);

 const subtotal=items.reduce((s,p)=>s+p.price*p.quantity,0);
 const shipping=subtotal===0?0:subtotal>=50?0:3.99;

 return {items,subtotal,shipping,total:subtotal+shipping};
}

function placeOrder(e){
 e.preventDefault();

 if(!cart.length){
  alert("Your bag is empty.");
  closeCheckout();
  return;
 }

 const name=document.getElementById("cname").value.trim();
 const email=document.getElementById("cemail").value.trim();
 const phone=document.getElementById("cphone").value.trim();
 const address=document.getElementById("caddress").value.trim();
 const address2=document.getElementById("caddress2").value.trim();
 const city=document.getElementById("ccity").value.trim();
 const county=document.getElementById("ccounty").value.trim();
 const postcode=document.getElementById("cpostcode").value.trim().toUpperCase();

 const postcodePattern=/^(GIR 0AA|(?:[A-Z]{1,2}[0-9][A-Z0-9]?\s?[0-9][A-Z]{2}))$/i;

 if(!postcodePattern.test(postcode)){
  alert("Please enter a valid UK postcode.");
  return;
 }

 if(!name||!email||!phone||!address||!city){
  alert("Please complete all required fields.");
  return;
 }

 const totals=getTotals();

 if(!totals.items.length)return;

 const order={
  id:"NOVA-"+Date.now().toString().slice(-9),
  date:new Date().toISOString(),
  customer:{name,email,phone,address,address2,city,county,postcode,country:"United Kingdom"},
  items:totals.items,
  subtotal:totals.subtotal,
  delivery:totals.shipping,
  total:totals.total,
  status:"New",
  payment:"Not paid - demo"
 };

 orders.unshift(order);
 cart=[];
 persist();
 document.getElementById("checkoutForm").reset();
 closeCheckout();
 render();

 document.getElementById("confirmationContent").innerHTML=`
  <h3>${esc(order.id)}</h3>
  <p>Order total: <b>${money(order.total)}</b></p>
  <p>Status: New demonstration order</p>
  <p>Delivery to: ${esc(postcode)}</p>
 `;
 document.getElementById("confirmationModal").style.display="block";
}

document.getElementById("checkoutForm").addEventListener("submit",placeOrder);

function closeConfirmation(){
 document.getElementById("confirmationModal").style.display="none";
 document.getElementById("shop").scrollIntoView({behavior:"smooth"});
}

function openAdmin(){
 document.getElementById("admin").style.display="block";
 showInventory();
 showOrders();
 document.getElementById("admin").scrollIntoView({behavior:"smooth"});
}

function closeAdmin(){
 document.getElementById("admin").style.display="none";
}

function resetForm(){
 editing=null;
 document.getElementById("productForm").reset();
 document.getElementById("saveButton").textContent="ADD PRODUCT";
}

document.getElementById("productForm").addEventListener("submit",function(e){
 e.preventDefault();

 const name=document.getElementById("pname").value.trim();
 const cat=document.getElementById("pcat").value;
 const price=Number(document.getElementById("pprice").value);
 const desc=document.getElementById("pdesc").value.trim();
 const image=document.getElementById("pimage").value.trim();
 const supplier=document.getElementById("psupplier").value;
 const sku=document.getElementById("psku").value.trim();
 const cv=document.getElementById("pcost").value;
 const sv=document.getElementById("pshipping").value;
 const fv=document.getElementById("pfees").value;
 const stock=document.getElementById("pstock").value;

 const cost=cv===""?null:Number(cv);
 const shipping=sv===""?0:Number(sv);
 const fees=fv===""?0:Number(fv);

 if(!name||!Number.isFinite(price)||price<=0||
  (image&&!safeImage(image))||
  (cost!==null&&(!Number.isFinite(cost)||cost<0))||
  !Number.isFinite(shipping)||shipping<0||
  !Number.isFinite(fees)||fees<0){
  alert("Please check the product details and costs.");
  return;
 }

 const data={
  name,cat,price,desc,image:safeImage(image),
  supplier,sku,cost,shipping,fees,stock
 };

 if(editing!==null){
  const p=products.find(x=>x.id===editing);
  if(p)Object.assign(p,data);
 }else{
  products.push({id:Date.now(),...data});
 }

 persist();
 resetForm();
 render();
 showInventory();
 alert("Product saved!");
});

function editProduct(id){
 const p=products.find(x=>x.id===id);
 if(!p)return;

 editing=id;
 document.getElementById("pname").value=p.name;
 document.getElementById("pcat").value=p.cat;
 document.getElementById("pprice").value=p.price;
 document.getElementById("pdesc").value=p.desc||"";
 document.getElementById("pimage").value=p.image||"";
 document.getElementById("psupplier").value=p.supplier||"Maibo";
 document.getElementById("psku").value=p.sku||"";
 document.getElementById("pcost").value=p.cost??"";
 document.getElementById("pshipping").value=p.shipping??0;
 document.getElementById("pfees").value=p.fees??0;
 document.getElementById("pstock").value=p.stock||"Check stock";
 document.getElementById("saveButton").textContent="UPDATE PRODUCT";
 document.getElementById("pname").scrollIntoView({behavior:"smooth"});
}

function deleteProduct(id){
 if(!confirm("Delete this product?"))return;
 products=products.filter(p=>p.id!==id);
 cart=cart.filter(x=>x!==id);
 persist();
 render();
 showInventory();
}

function showInventory(){
 document.getElementById("inventory").innerHTML=products.length?
 products.map(p=>{
  const hasCost=p.cost!==null&&p.cost!==undefined;
  const expenses=hasCost?Number(p.cost)+Number(p.shipping||0)+Number(p.fees||0):null;
  const profit=expenses===null?null:Number(p.price)-expenses;
  const margin=profit===null?null:profit/Number(p.price)*100;

  return `
  <div class="inventory">
   <b>${esc(p.name)}</b>
   <p>Sale: ${money(p.price)}</p>
   <p>Supplier: ${esc(p.supplier||"Unknown")}</p>
   <p>SKU: ${esc(p.sku||"-")}</p>
   <p>Stock: ${esc(p.stock||"Check stock")}</p>
   <p>Estimated profit: ${profit===null?"Add product cost":money(profit)}</p>
   <p>Margin: ${margin===null?"Not calculated":margin.toFixed(1)+"%"}</p>
   <button onclick="editProduct(${p.id})">EDIT</button>
   <button class="secondary danger" onclick="deleteProduct(${p.id})">DELETE</button>
  </div>`;
 }).join("")
 :'<p>No products yet.</p>';
}

function calculateProfit(){
 const sale=Number(document.getElementById("calcSale").value);
 const cost=Number(document.getElementById("calcCost").value);
 const shipping=Number(document.getElementById("calcShipping").value);
 const fees=Number(document.getElementById("calcFees").value);

 if(!Number.isFinite(sale)||sale<=0||
 !Number.isFinite(cost)||cost<0||
 !Number.isFinite(shipping)||shipping<0||
 !Number.isFinite(fees)||fees<0){
  alert("Enter valid amounts.");
  return;
 }

 const expenses=cost+shipping+fees;
 const profit=sale-expenses;

 document.getElementById("profitResult").innerHTML=`
 <div class="inventory">
  <h3>Profit: ${money(profit)}</h3>
  <p>Total costs: ${money(expenses)}</p>
  <p>Margin: ${(profit/sale*100).toFixed(1)}%</p>
 </div>`;
}

function showOrders(){
 const total=orders.reduce((s,o)=>s+Number(o.total||0),0);
 const pending=orders.filter(o=>o.status==="New").length;

 document.getElementById("orderStats").innerHTML=`
  <div class="summary">
   <p>Total orders: <b>${orders.length}</b></p>
   <p>New orders: <b>${pending}</b></p>
   <p>Recorded order value: <b>${money(total)}</b></p>
  </div>
 `;

 document.getElementById("orders").innerHTML=orders.length?
 orders.map(o=>`
 <div class="order">
  <h3>${esc(o.id)}</h3>
  <p>${new Date(o.date).toLocaleString("en-GB")}</p>
  <p><b>${esc(o.customer.name)}</b></p>
  <p>${esc(o.customer.email)} · ${esc(o.customer.phone)}</p>
  <p>${esc(o.customer.address)}, ${esc(o.customer.city)}, ${esc(o.customer.postcode)}</p>
  <p>${o.items.map(i=>esc(i.name)+" × "+i.quantity).join("<br>")}</p>
  <p>Order total: <b>${money(o.total)}</b></p>
  <p>Payment: ${esc(o.payment)}</p>
  <label>Order status</label>
  <select onchange="changeOrderStatus('${esc(o.id)}',this.value)">
   ${["New","Processing","Dispatched","Delivered","Cancelled"].map(s=>
    `<option value="${s}" ${o.status===s?"selected":""}>${s}</option>`
   ).join("")}
  </select>
  <button class="secondary danger" onclick="deleteOrder('${esc(o.id)}')">DELETE ORDER</button>
 </div>
 `).join("")
 :'<p class="empty">No orders have been placed.</p>';
}

function changeOrderStatus(id,status){
 const o=orders.find(x=>x.id===id);
 if(!o)return;
 o.status=status;
 persist();
 showOrders();
}

function deleteOrder(id){
 if(!confirm("Delete this order permanently?"))return;
 orders=orders.filter(o=>o.id!==id);
 persist();
 showOrders();
}

function renderAll(){
 render();
 showInventory();
 showOrders();
}

persist();
renderAll();

</script>
</body>
</html>
 
