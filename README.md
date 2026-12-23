<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>متابعة كشف اللبن</title>
<style>
body{font-family:Arial;background:#f2f5f7;margin:0;padding:15px}
h2{text-align:center;color:#176b45}
.container{background:white;padding:12px;border-radius:12px}
button{background:#168653;color:white;border:0;padding:12px;border-radius:8px;margin:5px;font-size:15px}
.table-wrap{overflow-x:auto}
table{border-collapse:collapse;width:100%;min-width:750px;margin-top:15px}
th,td{border:1px solid #ccc;padding:8px;text-align:center}
th{background:#176b45;color:white}
input{width:95%;padding:9px;border:1px solid #ccc;border-radius:5px;box-sizing:border-box}
.delete{background:#c0392b}
</style>
</head>
<body>
<div class="container">
<h2>🥛 برنامج متابعة كشف اللبن</h2>
<p>متابعة الموردين ونسب البروتين والمياه</p>

<button onclick="addRow()">+ إضافة مورد</button>
<button onclick="clearData()">مسح جميع البيانات</button>

<div class="table-wrap">
<table>
<thead>
<tr>
<th>اسم المورد</th>
<th>نسبة البروتين %</th>
<th>نسبة المياه %</th>
<th>الأيام</th>
<th>الملاحظات</th>
<th>حذف</th>
</tr>
</thead>
<tbody id="data"></tbody>
</table>
</div>
</div>

<script>
const tbody=document.getElementById("data");

function addRow(values=["","","","",""]){
let row=document.createElement("tr");
values.forEach(value=>{
let td=document.createElement("td");
let input=document.createElement("input");
input.value=value;
input.oninput=saveData;
td.appendChild(input);
row.appendChild(td);
});
let td=document.createElement("td");
let btn=document.createElement("button");
btn.textContent="حذف";
btn.className="delete";
btn.onclick=()=>{row.remove();saveData()};
td.appendChild(btn);
row.appendChild(td);
tbody.appendChild(row);
saveData();
}

function saveData(){
let rows=[];
tbody.querySelectorAll("tr").forEach(row=>{
rows.push([...row.querySelectorAll("input")].map(i=>i.value));
});
localStorage.setItem("milkData",JSON.stringify(rows));
}

function loadData(){
let rows=JSON.parse(localStorage.getItem("milkData")||"[]");
if(rows.length) rows.forEach(addRow);
else addRow();
}

function clearData(){
if(confirm("هل تريد مسح جميع البيانات؟")){
localStorage.removeItem("milkData");
tbody.innerHTML="";
addRow();
}
}

loadData();
</script>
</body>
</html>
