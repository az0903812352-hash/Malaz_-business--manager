# Malaz_-business--manager
عباره عن موقع لي شركه مبيعات
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Malaz Business Manager</title>

<style>
:root {
--purple:#321344;
--violet:#7542a0;
--gold:#e8bd62;
--bg:#f5eff9;
--ink:#2c2037;
--muted:#786b83;
--line:#eadff1;
--green:#16845c;
--red:#c74747;
}

* {
box-sizing:border-box;
}

body {
margin:0;
background:var(--bg);
color:var(--ink);
font-family:Tahoma,Arial,sans-serif;
}

button,input,select {
font:inherit;
}

button {
cursor:pointer;
border:0;
border-radius:10px;
padding:11px 15px;
background:var(--violet);
color:white;
}

button:hover {
filter:brightness(.94);
}

.top {
background:linear-gradient(110deg,#24102f,#67358b);
color:white;
padding:14px 22px;
display:flex;
justify-content:space-between;
gap:12px;
align-items:center;
}

.brand {
font-weight:bold;
font-size:20px;
}

.top small {
color:#ead9f6;
}

.layout {
display:grid;
grid-template-columns:250px 1fr;
min-height:calc(100vh - 58px);
}

aside {
background:linear-gradient(#291036,#4b1e63);
color:white;
padding:18px;
display:flex;
flex-direction:column;
gap:12px;
}

.asideimg {
width:100%;
border-radius:14px;
border:2px solid var(--gold);
}

.brandbox {
text-align:center;
color:var(--gold);
font-size:22px;
font-weight:bold;
}

.nav {
display:grid;
gap:7px;
}

.nav button {
text-align:right;
background:#ffffff14;
border:1px solid #ffffff20;
}

.nav button.active,
.nav button:hover {
background:var(--gold);
color:#30143e;
}

.contact {
margin-top:auto;
font-size:13px;
line-height:2;
color:#f3e7fa;
}

.main {
padding:22px;
max-width:1500px;
width:100%;
margin:auto;
}

.hero {
background:white;
border:1px solid var(--line);
border-radius:16px;
padding:12px;
margin-bottom:18px;
box-shadow:0 5px 20px #3d1b5010;
}

.hero img {
display:block;
width:100%;
max-height:280px;
object-fit:cover;
object-position:center;
border-radius:11px;
}

.hero p {
margin:10px 5px 2px;
color:var(--muted);
font-size:13px;
}

.stats {
display:grid;
grid-template-columns:repeat(4,minmax(0,1fr));
gap:12px;
margin-bottom:18px;
}

.stat,.panel {
background:white;
border:1px solid var(--line);
border-radius:15px;
padding:17px;
box-shadow:0 5px 18px #3d1b500b;
}

.stat span {
color:var(--muted);
font-size:13px;
}

.stat strong {
display:block;
font-size:24px;
color:var(--violet);
margin-top:9px;
}

.grid {
display:grid;
grid-template-columns:repeat(2,minmax(0,1fr));
gap:15px;
}

.panel {
margin-bottom:15px;
}

.panel h2 {
font-size:18px;
color:var(--purple);
margin:0 0 15px;
}

.form {
display:grid;
grid-template-columns:repeat(2,minmax(0,1fr));
gap:9px;
}

.form input,.form select {
width:100%;
padding:11px;
border:1px solid var(--line);
border-radius:9px;
background:white;
min-width:0;
}

.form button {
grid-column:1/-1;
}

.tablewrap {
overflow:auto;
}

table {
width:100%;
border-collapse:collapse;
min-width:520px;
font-size:13px;
}

th,td {
padding:11px;
border-bottom:1px solid var(--line);
text-align:right;
}

th {
background:#f4eafa;
color:var(--purple);
}

.muted {
color:var(--muted);
font-size:13px;
}

.danger {
background:#b94050;
}

.green {
background:var(--green);
}

.tools {
display:flex;
flex-wrap:wrap;
gap:8px;
}

.section {
display:none;
}

.section.show {
display:block;
}

.notice {
padding:11px;
background:#fff7e7;
border:1px solid #f1d99f;
border-radius:10px;
color:#76521a;
margin-bottom:13px;
}

.foot {
text-align:center;
padding:22px;
color:var(--muted);
font-size:12px;
}

.tag {
background:#f0e6f6;
color:#65358a;
border-radius:20px;
padding:4px 9px;
font-size:11px;
}

@media(max-width:850px) {
.layout {
grid-template-columns:1fr;
}

aside {
padding:12px;
}

.asideimg {
max-height:150px;
object-fit:cover;
}

.nav {
grid-template-columns:repeat(3,1fr);
}

.contact {
margin-top:0;
}

.stats {
grid-template-columns:repeat(2,1fr);
}
}

@media(max-width:560px) {
.main {
padding:12px;
}

.grid {
grid-template-columns:1fr;
}

.form {
grid-template-columns:1fr;
}

.top {
flex-direction:column;
text-align:center;
}

.nav {
grid-template-columns:repeat(2,1fr);
}

.hero img {
max-height:160px;
}
}
</style>
</head>

<body>

<header class="top">
<div class="brand">👑 Malaz Digital Studio</div>
<div>
Malaz Business Manager
<small>| نظام إدارة الأعمال الذكي</small>
</div>
</header>

<div class="layout">

<aside>

<img class="asideimg"
src="dashboard.png"
alt="Malaz Business Manager">

<div class="brandbox">
Malaz
<br>
<small style="color:#fff;font-size:12px">
Business Manager
</small>
</div>

<div class="nav" id="nav">

<button class="active" data-page="home">
🏠 لوحة التحكم
</button>

<button data-page="inventory">
📦 المخزون
</button>

<button data-page="sales">
🛒 المبيعات
</button>

<button data-page="debts">
💳 الديون
</button>

<button data-page="expenses">
💰 المصروفات
</button>

<button data-page="people">
👥 العملاء والموردون
</button>

<button data-page="reports">
📊 التقارير والنسخ
</button>

</div>

<div class="contact">
📞 0903812352
<br>
✈️ Telegram: @MalazSulieman
<br>
<span class="tag">Computer Science Student</span>
</div>

</aside>

<main class="main">

<div class="hero">
<img src="dashboard.png" alt="واجهة النظام">

<p>
إدارة المخزون والمبيعات والديون والمصروفات من مكان واحد.
بياناتك تُحفظ في هذا المتصفح على جهازك.
</p>
</div>

<!-- لوحة التحكم -->

<section id="home" class="section show">

<div class="stats">

<div class="stat">
<span>إجمالي المبيعات</span>
<strong id="sSales">0 ج.س</strong>
</div>

<div class="stat">
<span>الديون المتبقية</span>
<strong id="sDebts">0 ج.س</strong>
</div>

<div class="stat">
<span>عدد المنتجات</span>
<strong id="sProducts">0</strong>
</div>

<div class="stat">
<span>المصروفات</span>
<strong id="sExpenses">0 ج.س</strong>
</div>

</div>

<div class="grid">

<div class="panel">

<h2>مرحباً بك في نظامك</h2>

<p>
أضيفي المنتجات أولاً، ثم سجّلي المبيعات
والديون والمصروفات.
ستتحدث الأرقام تلقائياً.
</p>

<div class="tools">

<button onclick="showPage('inventory')">
إضافة منتج
</button>

<button onclick="showPage('sales')">
تسجيل بيع
</button>

</div>
</div>

<div class="panel">
<h2>تنبيه المخزون</h2>
<div id="lowStock" class="muted">
لا توجد تنبيهات حالياً.
</div>
</div>

</div>
</section>

<!-- المخزون -->

<section id="inventory" class="section">

<div class="panel">

<h2>إضافة منتج للمخزون</h2>

<form class="form" id="productForm">

<input id="pName"
placeholder="اسم المنتج" required>

<input id="pQty"
type="number" min="0"
placeholder="الكمية" required>

<input id="pCost"
type="number" min="0"
placeholder="سعر التكلفة للوحدة" required>

<input id="pPrice"
type="number" min="0"
placeholder="سعر البيع للوحدة" required>

<input id="pMin"
type="number" min="0"
placeholder="حد التنبيه"
value="5">

<button>حفظ المنتج</button>

</form>
</div>

<div class="panel">

<h2>قائمة المخزون</h2>

<div class="tablewrap">

<table>

<thead>
<tr>
<th>المنتج</th>
<th>الكمية</th>
<th>التكلفة</th>
<th>سعر البيع</th>
<th>إجراء</th>
</tr>
</thead>

<tbody id="productsTable"></tbody>

</table>
</div>
</div>
</section>

<!-- المبيعات -->

<section id="sales" class="section">

<div class="panel">

<h2>تسجيل عملية بيع</h2>

<form class="form" id="saleForm">

<select id="saleProduct" required>
<option value="">اختاري المنتج</option>
</select>

<input id="saleQty"
type="number" min="1"
placeholder="الكمية المباعة" required>

<input id="salePaid"
type="number" min="0"
placeholder="المبلغ المدفوع الآن" required>

<input id="saleCustomer"
placeholder="اسم العميل (اختياري)">

<button>تسجيل البيع</button>

</form>

<p class="muted">
سعر البيع يُؤخذ تلقائياً من بيانات المنتج.
المبلغ غير المدفوع يُضاف إلى الديون.
</p>

</div>

<div class="panel">

<h2>سجل المبيعات</h2>

<div class="tablewrap">

<table>

<thead>
<tr>
<th>التاريخ</th>
<th>المنتج</th>
<th>الكمية</th>
<th>الإجمالي</th>
<th>المدفوع</th>
<th>المتبقي</th>
</tr>
</thead>

<tbody id="salesTable"></tbody>

</table>
</div>
</div>
</section>

<!-- الديون -->

<section id="debts" class="section">

<div class="panel">

<h2>إضافة دين</h2>

<form class="form" id="debtForm">

<input id="dName"
placeholder="اسم العميل" required>

<input id="dAmount"
type="number" min="1"
placeholder="قيمة الدين" required>

<button>إضافة دين</button>

</form>
</div>

<div class="panel">

<h2>الديون المسجلة</h2>

<div class="tablewrap">

<table>

<thead>
<tr>
<th>العميل</th>
<th>المبلغ المتبقي</th>
<th>تسجيل سداد</th>
</tr>
</thead>

<tbody id="debtsTable"></tbody>

</table>
</div>
</div>
</section>

<!-- المصروفات -->

<section id="expenses" class="section">

<div class="panel">

<h2>إضافة مصروف</h2>

<form class="form" id="expenseForm">

<input id="eName"
placeholder="وصف المصروف" required>

<input id="eAmount"
type="number" min="1"
placeholder="المبلغ" required>

<button>حفظ المصروف</button>

</form>
</div>

<div class="panel">

<h2>سجل المصروفات</h2>

<div class="tablewrap">

<table>

<thead>
<tr>
<th>التاريخ</th>
<th>الوصف</th>
<th>المبلغ</th>
</tr>
</thead>

<tbody id="expensesTable"></tbody>

</table>
</div>
</div>
</section>

<!-- العملاء والموردون -->

<section id="people" class="section">

<div class="panel">

<h2>دليل العملاء والموردين</h2>

<form class="form" id="personForm">

<input id="personName"
placeholder="الاسم" required>

<input id="personPhone"
placeholder="رقم الهاتف">

<select id="personType">
<option>عميل</option>
<option>مورد</option>
</select>

<input id="personNote"
placeholder="ملاحظات">

<button>إضافة إلى الدليل</button>

</form>
</div>

<div class="panel">

<div class="tablewrap">

<table>

<thead>
<tr>
<th>الاسم</th>
<th>النوع</th>
<th>الهاتف</th>
<th>ملاحظات</th>
</tr>
</thead>

<tbody id="peopleTable"></tbody>

</table>
</div>
</div>
</section>

<!-- التقارير -->

<section id="reports" class="section">

<div class="panel">

<h2>التقارير والنسخ الاحتياطي</h2>

<p class="muted">
يمكنك تنزيل بياناتك بصيغة CSV وفتحها باستخدام Excel،
أو حفظ نسخة احتياطية كاملة.
</p>

<div class="tools">

<button onclick="exportCSV()">
📊 تصدير تقرير Excel (CSV)
</button>

<button onclick="backup()">
⬇️ تنزيل نسخة احتياطية
</button>

<button onclick="document.getElementById('restoreFile').click()">
⬆️ استعادة نسخة
</button>

<input id="restoreFile"
type="file"
accept="application/json"
hidden
onchange="restore(event)">

<button class="danger" onclick="clearData()">
حذف كل البيانات
</button>

</div>

<div class="notice" style="margin-top:15px">
مهم: هذه النسخة تحفظ البيانات محلياً في نفس المتصفح والجهاز.
لا توجد مزامنة تلقائية بين الأجهزة ولا إرسال تلقائي إلى Telegram.
</div>

</div>
</section>

<div class="foot">
© 2026 Malaz Digital Studio
— Your Vision, Our Code ♡
</div>

</main>
</div>

<script>

// قاعدة البيانات

const blank = {
products:[],
sales:[],
debts:[],
expenses:[],
people:[]
};

let db = load();

function load() {
try {
return {
...blank,
...JSON.parse(
localStorage.getItem('malazBusinessData') || '{}'
)
};
} catch(e) {
return JSON.parse(JSON.stringify(blank));
}
}

function save() {
localStorage.setItem(
'malazBusinessData',
JSON.stringify(db)
);
render();
}

function money(n) {
return Number(n || 0).toLocaleString('en-US') + ' ج.س';
}

function date() {
return new Date().toLocaleString('ar-EG');
}

function esc(s) {
return String(s ?? '').replace(/[&<>"']/g,c=>({
'&':'&amp;',
'<':'&lt;',
'>':'&gt;',
'"':'&quot;',
"'":'&#39;'
}[c]));
}

// التنقل بين الصفحات

function showPage(id) {

document.querySelectorAll('.section')
.forEach(x=>x.classList.remove('show'));

document.getElementById(id)
.classList.add('show');

document.querySelectorAll('.nav button')
.forEach(b=>{
b.classList.toggle(
'active',
b.dataset.page===id
);
});
}

document.querySelectorAll('.nav button')
.forEach(b=>{
b.addEventListener('click',()=>{
showPage(b.dataset.page);
});
});

// إضافة منتج

document.getElementById('productForm')
.addEventListener('submit',e=>{

e.preventDefault();

db.products.push({
id:Date.now(),
name:pName.value.trim(),
qty:+pQty.value,
cost:+pCost.value,
price:+pPrice.value,
min:+pMin.value
});

e.target.reset();
pMin.value=5;

save();

});

// تسجيل المبيعات

document.getElementById('saleForm')
.addEventListener('submit',e=>{

e.preventDefault();

let p=db.products.find(
x=>x.id===+saleProduct.value
);

let q=+saleQty.value;
let paid=+salePaid.value;

if(!p)
return alert('اختاري منتجاً');

if(q>p.qty)
return alert('الكمية غير متوفرة في المخزون');

let total=q*p.price;

if(paid>total)
return alert('المبلغ المدفوع أكبر من إجمالي الفاتورة');

p.qty-=q;

db.sales.unshift({
date:date(),
product:p.name,
qty:q,
total,
paid,
remaining:total-paid,
customer:saleCustomer.value
});

if(total-paid>0){

let name=saleCustomer.value.trim()||'عميل غير محدد';

let d=db.debts.find(x=>x.name===name);

if(d)
d.amount+=total-paid;

else
db.debts.push({
name,
amount:total-paid
});

}

e.target.reset();

save();

});

// إضافة دين

document.getElementById('debtForm')
.addEventListener('submit',e=>{

e.preventDefault();

db.debts.push({
name:dName.value.trim(),
amount:+dAmount.value
});

e.target.reset();

save();

});

// إضافة مصروف

document.getElementById('expenseForm')
.addEventListener('submit',e=>{

e.preventDefault();

db.expenses.unshift({
date:date(),
name:eName.value.trim(),
amount:+eAmount.value
});

e.target.reset();

save();

});

// إضافة عميل أو مورد

document.getElementById('personForm')
.addEventListener('submit',e=>{

e.preventDefault();

db.people.push({
name:personName.value.trim(),
phone:personPhone.value,
type:personType.value,
note:personNote.value
});

e.target.reset();

save();

});

// تسجيل سداد الدين

function payDebt(i) {

let d=db.debts[i];

let v=+prompt(
'أدخلي مبلغ السداد',
d.amount
);

if(!v || v
