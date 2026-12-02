# my-health-dashboard
Personal Health Tracker Dashboard

<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Health Tracker</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
body{margin:0;font-family:Arial,sans-serif;background:#f3f6fb;color:#263449}
header{background:linear-gradient(135deg,#4267d5,#8295eb);color:white;padding:30px 20px}
main{max-width:1000px;margin:25px auto;padding:16px}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
.card,.panel{background:white;padding:18px;border-radius:14px;box-shadow:0 3px 12px #0001;margin-bottom:15px}
.number{font-size:26px;font-weight:bold;color:#4267d5;margin-top:10px}
.table-wrap{overflow-x:auto}
table{width:100%;min-width:600px;border-collapse:collapse}
th,td{padding:12px;text-align:center;border-bottom:1px solid #eee}
th{background:#f1f4fc}
input{width:75px;padding:7px;border:1px solid #ddd;border-radius:6px}
button{background:#4267d5;color:white;border:0;padding:11px 16px;border-radius:8px;margin-top:12px}
.charts{display:grid;grid-template-columns:1fr 1fr;gap:15px}
.chart-box{height:250px}
footer{text-align:center;padding:25px;color:#888}
@media(max-width:650px){.grid{grid-template-columns:repeat(2,1fr)}.charts{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
<h1>💙 My Health Tracker</h1>
<p>แดชบอร์ดบันทึกสุขภาพประจำสัปดาห์</p>
</header>
<main>
<h2>📊 ภาพรวมสุขภาพ 7 วัน</h2>
<div class="grid">
<div class="card">วันที่ออกกำลังกาย<div class="number" id="days">0 วัน</div></div>
<div class="card">เวลาออกกำลังกายรวม<div class="number" id="exercise">0 นาที</div></div>
<div class="card">ชั่วโมงนอนเฉลี่ย<div class="number" id="sleep">0 ชม.</div></div>
<div class="card">ดื่มน้ำเฉลี่ย<div class="number" id="water">0 ลิตร</div></div>
</div>
<div class="panel">
<h2>📝 บันทึกกิจกรรมรายวัน</h2>
<div class="table-wrap">
<table>
<thead><tr><th>วัน</th><th>กิจกรรม</th><th>เวลา (นาที)</th><th>นอน (ชม.)</th><th>น้ำ (ลิตร)</th></tr></thead>
<tbody id="records"></tbody>
</table>
</div>
<button onclick="calculate()">คำนวณข้อมูลใหม่</button>
</div>
<h2>📈 กราฟแนวโน้มสุขภาพ</h2>
<div class="charts">
<div class="panel"><h3>เวลานอนแต่ละวัน</h3><div class="chart-box"><canvas id="sleepChart"></canvas></div></div>
<div class="panel"><h3>ปริมาณน้ำแต่ละวัน</h3><div class="chart-box"><canvas id="waterChart"></canvas></div></div>
</div>
</main>
<footer>My Health Tracker | Personal Health Dashboard</footer>
<script>
const days=[
{day:"จันทร์",a:"วิ่ง",m:30,s:7.2,w:1.8},
{day:"อังคาร",a:"ปั่นจักรยาน",m:45,s:6.5,w:1.5},
{day:"พุธ",a:"",m:0,s:0,w:0},
{day:"พฤหัสบดี",a:"",m:0,s:0,w:0},
{day:"ศุกร์",a:"",m:0,s:0,w:0},
{day:"เสาร์",a:"",m:0,s:0,w:0},
{day:"อาทิตย์",a:"",m:0,s:0,w:0}
];
const tbody=document.getElementById("records");
days.forEach((d,i)=>{
tbody.innerHTML+=`<tr>
<td>${d.day}</td>
<td><input id="a${i}" value="${d.a}" style="width:110px"></td>
<td><input id="m${i}" type="number" min="0" value="${d.m}"></td>
<td><input id="s${i}" type="number" min="0" step=".1" value="${d.s}"></td>
<td><input id="w${i}" type="number" min="0" step=".1" value="${d.w}"></td>
</tr>`;
});
let sleepChart,waterChart;
function calculate(){
const data=days.map((d,i)=>({
day:d.day,
m:Number(document.getElementById("m"+i).value)||0,
s:Number(document.getElementById("s"+i).value)||0,
w:Number(document.getElementById("w"+i).value)||0
}));
const active=data.filter(d=>d.m>0).length;
const total=data.reduce((n,d)=>n+d.m,0);
const sleeps=data.filter(d=>d.s>0).map(d=>d.s);
const waters=data.filter(d=>d.w>0).map(d=>d.w);
const avgS=sleeps.length?sleeps.reduce((a,b)=>a+b,0)/sleeps.length:0;
const avgW=waters.length?waters.reduce((a,b)=>a+b,0)/waters.length:0;
document.getElementById("days").textContent=active+" วัน";
document.getElementById("exercise").textContent=total+" นาที";
document.getElementById("sleep").textContent=avgS.toFixed(1)+" ชม.";
document.getElementById("water").textContent=avgW.toFixed(1)+" ลิตร";
if(sleepChart)sleepChart.destroy();
if(waterChart)waterChart.destroy();
sleepChart=new Chart(document.getElementById("sleepChart"),{
type:"line",
data:{labels:data.map(d=>d.day),datasets:[{label:"ชั่วโมงนอน",data:data.map(d=>d.s),borderColor:"#4267d5",backgroundColor:"#4267d522",fill:true,tension:.3}]},
options:{responsive:true,maintainAspectRatio:false}
});
waterChart=new Chart(document.getElementById("waterChart"),{
type:"bar",
data:{labels:data.map(d=>d.day),datasets:[{label:"น้ำ (ลิตร)",data:data.map(d=>d.w),backgroundColor:"#62b6e8"}]},
options:{responsive:true,maintainAspectRatio:false}
});
}
calculate();
</script>
</body>
</html>
