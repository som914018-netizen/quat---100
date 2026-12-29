<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="theme-color" content="#0d1117">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>100 يوم بلا تدخين - دج</title>
<style>
  :root { --bg:#0d1117; --card:#161b22; --text:#e6edf3; --muted:#8b949e; --green:#3fb950; --red:#f85149; --yellow:#d29922; --line:#30363d; --blue:#58a6ff; }
  * { box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  body { font-family:Tahoma,sans-serif; background:var(--bg); color:var(--text); margin:0; padding:12px; }
  .container { max-width:560px; margin:auto; }
  .card { background:var(--card); border:1px solid var(--line); border-radius:14px; padding:16px; margin-bottom:12px; }
  h1 { text-align:center; font-size:18px; margin:0 0 12px; color:var(--muted); font-weight:normal; }
  h3 { margin:0 0 8px; font-size:14px; color:var(--muted); font-weight:normal; }
  .big { text-align:center; font-size:64px; font-weight:bold; line-height:1; }
  .big-label { text-align:center; font-size:13px; color:var(--muted); margin-bottom:12px; }
  .progress-bar { height:14px; background:var(--line); border-radius:8px; overflow:hidden; margin:8px 0; }
  .progress-fill { height:100%; background:linear-gradient(90deg,#3fb950,#58a6ff); border-radius:8px; transition:width 0.3s; }
  .progress-text { text-align:center; font-size:12px; color:var(--muted); }
  button { width:100%; padding:14px; font-size:16px; border:none; border-radius:10px; cursor:pointer; margin-bottom:8px; font-family:Tahoma; font-weight:bold; }
  .btn-start { background:var(--red); color:#fff; }
  .btn-stop { background:var(--green); color:#fff; }
  .btn-smoked { background:#6e7681; color:#fff; }
  .btn-ghost { background:transparent; color:var(--muted); border:1px solid var(--line); font-weight:normal; font-size:13px; padding:10px; }
  .timer { text-align:center; font-size:42px; font-weight:bold; color:var(--red); margin:8px 0; }
  .stat-row { display:flex; justify-content:space-around; text-align:center; margin-top:8px; }
  .stat-num { font-size:20px; font-weight:bold; }
  .stat-label { font-size:10px; color:var(--muted); margin-top:2px; }
  canvas { width:100%; display:block; }
  select, input { width:100%; padding:10px; margin-bottom:8px; border-radius:8px; border:1px solid var(--line); background:var(--card); color:var(--text); font-family:Tahoma; }
  .hidden { display:none; }
  .trend { text-align:center; font-size:12px; color:var(--muted); margin-top:4px; }
  .row { display:flex; gap:8px; }
  .row > * { flex:1; }
</style>
</head>
<body>
<div class="container">
  <h1>100 يوم بلا تدخين</h1>

  <!-- إعدادات البداية -->
  <div class="card">
    <h3>إعدادات البداية (تُحفظ تلقائياً)</h3>
    <label style="font-size:12px;color:var(--muted)">تاريخ بداية ترك التدخين</label>
    <input type="date" id="startDateInput" onchange="saveSettings()">
    <button class="btn-ghost" onclick="setToday()">اضبط على اليوم</button>

    <label style="font-size:12px;color:var(--muted)">كم سيجارة تدخن في اليوم؟</label>
    <input type="number" id="cigsPerDay" min="1" max="100" value="20" onchange="saveSettings()">

    <label style="font-size:12px;color:var(--muted)">سعر العلبة (دج)</label>
    <input type="number" id="packPrice" min="1" max="5000" value="600" onchange="saveSettings()">

    <label style="font-size:12px;color:var(--muted)">عدد السجائر في العلبة</label>
    <input type="number" id="cigsPerPack" min="1" max="50" value="20" onchange="saveSettings()">

    <div class="trend" id="settingsInfo"></div>
  </div>

  <!-- المقياس الرئيسي -->
  <div class="card">
    <div class="big" id="bigDays">0</div>
    <div class="big-label">يوم بلا تدخين</div>
    <div class="progress-bar"><div class="progress-fill" id="progressFill" style="width:0%"></div></div>
    <div class="progress-text" id="progressText">0% من الهدف (100 يوم)</div>
    <div class="stat-row">
      <div><div class="stat-num" id="currentStreak">0</div><div class="stat-label">السلسلة الحالية</div></div>
      <div><div class="stat-num" id="bestStreak">0</div><div class="stat-label">أفضل سلسلة</div></div>
      <div><div class="stat-num" id="relapses">0</div><div class="stat-label">أيام انتكاس</div></div>
    </div>
  </div>

  <!-- التوفير بالدينار -->
  <div class="card">
    <h3>التوفير (بالدينار الجزائري)</h3>
    <div class="stat-row">
      <div><div class="stat-num" id="saveDay">0</div><div class="stat-label">في اليوم</div></div>
      <div><div class="stat-num" id="saveWeek">0</div><div class="stat-label">في الأسبوع</div></div>
      <div><div class="stat-num" id="saveMonth">0</div><div class="stat-label">في الشهر</div></div>
    </div>
    <div class="stat-row" style="margin-top:8px">
      <div><div class="stat-num" id="saveYear">0</div><div class="stat-label">في السنة</div></div>
      <div><div class="stat-num" id="saveTotal">0</div><div class="stat-label">منذ البداية</div></div>
      <div><div class="stat-num" id="cigsAvoided">0</div><div class="stat-label">سجائر متجنبة</div></div>
    </div>
  </div>

  <!-- مؤشر الإقلاع -->
  <div class="card">
    <h3>مؤشر الإقلاع (0-100)</h3>
    <div class="big" id="indexValue" style="font-size:40px">—</div>
    <div class="trend" id="indexTrend">—</div>
    <canvas id="chart" width="520" height="160" style="margin-top:8px"></canvas>
  </div>

  <!-- الفاصل بين الرغبات -->
  <div class="card">
    <h3>الفاصل بين الرغبات</h3>
    <div class="stat-row">
      <div><div class="stat-num" id="sinceLast">—</div><div class="stat-label">منذ آخر رغبة</div></div>
      <div><div class="stat-num" id="avgGap">—</div><div class="stat-label">متوسط الفاصل</div></div>
      <div><div class="stat-num" id="minGap">—</div><div class="stat-label">أقصر فاصل</div></div>
    </div>
    <div class="stat-row" style="margin-top:8px">
      <div><div class="stat-num" id="maxGap">—</div><div class="stat-label">أطول فاصل</div></div>
      <div><div class="stat-num" id="gapTrend">—</div><div class="stat-label">الاتجاه</div></div>
      <div><div class="stat-num" id="gapCount">—</div><div class="stat-label">عدد الفواصل</div></div>
    </div>
  </div>

  <!-- تسجيل الرغبة -->
  <div class="card">
    <button id="startBtn" class="btn-start" onclick="startUrge()">بدأت الرغبة</button>
    <div id="timerSection" class="hidden">
      <div class="timer" id="timer">5:00</div>
      <select id="intensity">
        <option value="">شدة الرغبة (اختياري)</option>
        <option>1</option><option>2</option><option>3</option><option>4</option><option>5</option>
        <option>6</option><option>7</option><option>8</option><option>9</option><option>10</option>
      </select>
      <button class="btn-stop" onclick="finish('تجاوزت')">تجاوزت الرغبة</button>
      <button class="btn-smoked" onclick="finish('دخنت')">دخنت</button>
    </div>
    <div class="stat-row">
      <div><div class="stat-num" id="todayCount">0</div><div class="stat-label">رغبات اليوم</div></div>
      <div><div class="stat-num" id="winRate">0%</div><div class="stat-label">نسبة التجاوز</div></div>
      <div><div class="stat-num" id="avgDur">0</div><div class="stat-label">متوسط المدة</div></div>
    </div>
  </div>

  <div class="card">
    <button class="btn-smoked" onclick="relapse()">دخنت اليوم (إعادة المقياس للصفر)</button>
    <button class="btn-ghost" onclick="undoLast()">تراجع عن آخر سجل</button>
    <button class="btn-ghost" onclick="exportCSV()">تصدير نسخة احتياطية</button>
    <input type="file" id="importFile" accept=".csv" class="hidden" onchange="importCSV(event)">
    <button class="btn-ghost" onclick="document.getElementById('importFile').click()">استيراد نسخة احتياطية</button>
    <button class="btn-ghost" onclick="resetTest()">تصفير بيانات التجربة</button>
  </div>
</div>

<script>
const KEY = 'quit_v3';
const $ = id => document.getElementById(id);
const todayStr = () => new Date().toISOString().slice(0,10);

const defaultData = {
  urges: [],
  relapses: [],
  startDate: null,
  settings: { cigsPerDay: 20, packPrice: 600, cigsPerPack: 20 }
};

const getData = () => {
  const d = JSON.parse(localStorage.getItem(KEY) || 'null');
  if (!d) return JSON.parse(JSON.stringify(defaultData));
  return Object.assign(JSON.parse(JSON.stringify(defaultData)), d);
};
const saveData = d => localStorage.setItem(KEY, JSON.stringify(d));

let startTime = null, timerInterval = null, remaining = 300;

// ===== إعدادات =====
function saveSettings() {
  const d = getData();
  d.settings.cigsPerDay = Math.max(1, parseInt($('cigsPerDay').value) || 20);
  d.settings.packPrice = Math.max(1, parseFloat($('packPrice').value) || 600);
  d.settings.cigsPerPack = Math.max(1, parseInt($('cigsPerPack').value) || 20);
  const sd = $('startDateInput').value;
  if (sd) d.startDate = sd;
  saveData(d);
  render();
}

function setToday() {
  $('startDateInput').value = todayStr();
  saveSettings();
}

function loadSettingsIntoInputs() {
  const d = getData();
  if (d.startDate) $('startDateInput').value = d.startDate;
  else $('startDateInput').value = todayStr();
  $('cigsPerDay').value = d.settings.cigsPerDay;
  $('packPrice').value = d.settings.packPrice;
  $('cigsPerPack').value = d.settings.cigsPerPack;
}

// ===== تسجيل رغبة =====
function startUrge() {
  startTime = Date.now(); remaining = 300;
  $('startBtn').classList.add('hidden');
  $('timerSection').classList.remove('hidden');
  $('timer').textContent = '5:00';
  timerInterval = setInterval(() => {
    remaining--;
    if (remaining <= 0) { clearInterval(timerInterval); $('timer').textContent = 'انتهت الموجة!'; return; }
    const m = Math.floor(remaining/60), s = remaining%60;
    $('timer').textContent = `${m}:${s.toString().padStart(2,'0')}`;
  }, 1000);
}

function finish(outcome) {
  clearInterval(timerInterval);
  const now = Date.now();
  const durationSec = Math.round((now - startTime)/1000);
  const durationMin = +(durationSec / 60).toFixed(2);
  const data = getData();
  data.urges.push({
    date: todayStr(),
    time: new Date(now).toLocaleTimeString('ar', {hour:'2-digit', minute:'2-digit'}),
    startTime: startTime, endTime: now,
    duration: durationMin, durationSec: durationSec,
    intensity: $('intensity').value || '-', outcome
  });
  if (outcome === 'دخنت') {
    const today = todayStr();
    if (!data.relapses.includes(today)) data.relapses.push(today);
  }
  saveData(data);
  $('timerSection').classList.add('hidden');
  $('startBtn').classList.remove('hidden');
  $('intensity').value = '';
  render();
}

function relapse() {
  if (!confirm('هل دخنت اليوم؟ سيعود المقياس إلى الصفر.')) return;
  const data = getData();
  const today = todayStr();
  if (!data.relapses.includes(today)) data.relapses.push(today);
  data.startDate = today;
  saveData(data);
  $('startDateInput').value = today;
  render();
}

function undoLast() {
  const data = getData();
  if (data.urges.length) {
    data.urges.pop();
    data.relapses = [...new Set(data.urges.filter(x => x.outcome === 'دخنت').map(x => x.date))];
    saveData(data); render();
  }
}

function resetTest() {
  if (!confirm('سيتم مسح كل الرغبات والانتكاسات والبدء من جديد. متابعة؟')) return;
  const d = getData();
  saveData({ urges: [], relapses: [], startDate: todayStr(), settings: d.settings });
  loadSettingsIntoInputs();
  render();
}

function toMinutes(u) {
  if (u.durationSec != null) return +(u.durationSec/60).toFixed(2);
  if (u.duration != null && u.duration > 60) return +(u.duration/60).toFixed(2);
  return +(u.duration || 0);
}

// تحويل تلقائي: دقيقة ← ساعة ← يوم
function fmtDuration(minutes) {
  if (minutes == null || isNaN(minutes)) return '—';
  minutes = Math.round(minutes);
  if (minutes < 60) return minutes + ' د';
  if (minutes < 1440) {
    const h = Math.floor(minutes / 60), m = minutes % 60;
    return m ? `${h} س ${m} د` : `${h} س`;
  }
  const d = Math.floor(minutes / 1440), h = Math.floor((minutes % 1440) / 60);
  return h ? `${d} ي ${h} س` : `${d} ي`;
}

// ===== حساب الأيام =====
function calcStreaks() {
  const data = getData();
  const today = todayStr();
  const relapses = [...new Set(data.relapses)].sort();
  const start = data.startDate || today;
  const lastRelapse = relapses.length ? relapses[relapses.length-1] : null;
  const from = lastRelapse || start;
  let current = Math.max(0, Math.floor((new Date(today) - new Date(from)) / 86400000));
  if (lastRelapse === today) current = 0;
  let best = 0, prev = start;
  [...relapses, today].sort().forEach(d => {
    const diff = Math.floor((new Date(d) - new Date(prev)) / 86400000);
    if (diff > best) best = diff;
    prev = d;
  });
  return { current, best, relapses: relapses.length };
}

// ===== التوفير =====
function calcSavings(days) {
  const d = getData();
  const pricePerCig = d.settings.packPrice / d.settings.cigsPerPack;
  const daily = pricePerCig * d.settings.cigsPerDay;
  return {
    day: daily,
    week: daily * 7,
    month: daily * 30,
    year: daily * 365,
    total: daily * days,
    cigs: d.settings.cigsPerDay * days
  };
}

function fmtMoney(v) {
  return Math.round(v).toLocaleString('ar-DZ') + ' دج';
}

function dayIndex(dateStr) {
  const dayUrges = getData().urges.filter(x => x.date === dateStr);
  if (!dayUrges.length) return null;
  const won = dayUrges.filter(x => x.outcome === 'تجاوزت').length;
  const rate = won / dayUrges.length;
  const avgDurMin = dayUrges.reduce((a,b)=>a+toMinutes(b),0) / dayUrges.length;
  const durScore = Math.max(0, 1 - avgDurMin/10);
  return Math.round((rate*0.65 + durScore*0.35) * 100);
}

function lastNDays(n) {
  const days = [];
  for (let i = n-1; i >= 0; i--) {
    const d = new Date(); d.setDate(d.getDate() - i);
    days.push(d.toISOString().slice(0,10));
  }
  return days;
}

function calcGaps() {
  const urges = getData().urges.filter(x => x.startTime).sort((a,b) => a.startTime - b.startTime);
  if (urges.length < 2) return null;
  const gaps = [];
  for (let i = 1; i < urges.length; i++) {
    const diffMin = Math.round((urges[i].startTime - urges[i-1].startTime) / 60000);
    if (diffMin > 0) gaps.push(diffMin);
  }
  if (!gaps.length) return null;
  return { avg: Math.round(gaps.reduce((a,b)=>a+b,0)/gaps.length), min: Math.min(...gaps), max: Math.max(...gaps), count: gaps.length };
}

function timeSinceLast() {
  const urges = getData().urges.filter(x => x.endTime);
  if (!urges.length) return null;
  const last = urges[urges.length-1];
  const diffMin = Math.floor((Date.now() - last.endTime) / 60000);
  if (diffMin < 0) return null;
  return fmtDuration(diffMin);
}

function renderGaps() {
  $('sinceLast').textContent = timeSinceLast() || '—';
  const g = calcGaps();
  if (!g) { ['avgGap','minGap','maxGap','gapTrend','gapCount'].forEach(id => $(id).textContent = '—'); return; }
  $('avgGap').textContent = fmtDuration(g.avg);
  $('minGap').textContent = fmtDuration(g.min);
  $('maxGap').textContent = fmtDuration(g.max);
  $('gapCount').textContent = g.count;
  $('gapTrend').textContent = g.avg > 120 ? 'ممتاز' : g.avg > 60 ? 'جيد' : g.avg > 30 ? 'متوسط' : 'قصير';
  $('gapTrend').style.color = g.avg > 120 ? 'var(--green)' : g.avg > 60 ? 'var(--blue)' : g.avg > 30 ? 'var(--yellow)' : 'var(--red)';
}

function render() {
  const data = getData();
  if (!data.startDate) { data.startDate = todayStr(); saveData(data); }

  const { current, best, relapses } = calcStreaks();
  $('bigDays').textContent = current;
  $('currentStreak').textContent = current;
  $('bestStreak').textContent = best;
  $('relapses').textContent = relapses;
  const pct = Math.min(100, Math.round(current));
  $('progressFill').style.width = pct + '%';
  $('progressText').textContent = `${pct}% من الهدف (100 يوم)`;

  // التوفير
  const s = calcSavings(current);
  $('saveDay').textContent = fmtMoney(s.day);
  $('saveWeek').textContent = fmtMoney(s.week);
  $('saveMonth').textContent = fmtMoney(s.month);
  $('saveYear').textContent = fmtMoney(s.year);
  $('saveTotal').textContent = fmtMoney(s.total);
  $('cigsAvoided').textContent = s.cigs;

  $('settingsInfo').textContent = `سعر السيجارة: ${(data.settings.packPrice/data.settings.cigsPerPack).toFixed(2)} دج • ${data.settings.cigsPerDay} سيجارة/يوم`;

  // مؤشر اليوم
  const today = todayStr();
  const idx = dayIndex(today);
  if (idx === null) {
    $('indexValue').textContent = '—';
    $('indexTrend').textContent = 'سجّل رغبة اليوم لبدء المؤشر';
  } else {
    $('indexValue').textContent = idx;
    $('indexValue').style.color = idx >= 70 ? 'var(--green)' : idx >= 40 ? 'var(--yellow)' : 'var(--red)';
    const recent = lastNDays(7).map(d => dayIndex(d)).filter(v => v !== null);
    const ema = recent.length ? recent.reduce((a,b)=>a+b,0)/recent.length : idx;
    $('indexTrend').textContent = `متوسط 7 أيام: ${Math.round(ema)} • ${idx > ema+3 ? 'صاعد' : idx < ema-3 ? 'هابط' : 'مستقر'}`;
  }

  const todayUrges = data.urges.filter(x => x.date === today);
  $('todayCount').textContent = todayUrges.length;
  const won = todayUrges.filter(x => x.outcome === 'تجاوزت').length;
  $('winRate').textContent = todayUrges.length ? Math.round(won/todayUrges.length*100)+'%' : '0%';
  const avgMin = todayUrges.length ? (todayUrges.reduce((a,b)=>a+toMinutes(b),0)/todayUrges.length) : 0;
  $('avgDur').textContent = fmtDuration(avgMin);

  renderGaps();
  drawChart();
}

function drawChart() {
  const days = lastNDays(30);
  const values = days.map(d => dayIndex(d));
  const canvas = $('chart');
  const ctx = canvas.getContext('2d');
  const w = canvas.width, h = canvas.height, padL = 28, padR = 8, padT = 10, padB = 18;
  ctx.clearRect(0,0,w,h);
  ctx.strokeStyle = '#30363d'; ctx.lineWidth = 1;
  ctx.font = '9px Tahoma'; ctx.fillStyle = '#8b949e';
  [0,25,50,75,100].forEach(v => {
    const y = h - padB - (v/100)*(h-padT-padB);
    ctx.beginPath(); ctx.moveTo(padL,y); ctx.lineTo(w-padR,y); ctx.stroke();
    ctx.fillText(v, 4, y+3);
  });
  const step = (w - padL - padR) / Math.max(days.length-1, 1);
  const xOf = i => padL + i*step;
  const yOf = v => h - padB - (v/100)*(h-padT-padB);
  ctx.lineWidth = 2; ctx.strokeStyle = '#58a6ff'; ctx.beginPath();
  let started = false;
  values.forEach((v, i) => {
    if (v === null) return;
    const x = xOf(i), y = yOf(v);
    if (!started) { ctx.moveTo(x,y); started = true; } else ctx.lineTo(x,y);
  });
  ctx.stroke();
  values.forEach((v, i) => {
    if (v === null) return;
    const x = xOf(i), y = yOf(v);
    ctx.beginPath(); ctx.arc(x, y, 3, 0, Math.PI*2);
    ctx.fillStyle = v >= 70 ? '#3fb950' : v >= 40 ? '#d29922' : '#f85149';
    ctx.fill();
  });
}

function exportCSV() {
  const data = getData();
  let csv = 'date,time,startTime,endTime,duration_min,duration_sec,intensity,outcome\n';
  data.urges.forEach(x => { csv += `${x.date},${x.time},${x.startTime||''},${x.endTime||''},${toMinutes(x)},${x.durationSec||''},${x.intensity},${x.outcome}\n`; });
  csv += '\nRELAPSES\ndate\n';
  data.relapses.forEach(r => { csv += `${r}\n`; });
  const blob = new Blob([csv], {type:'text/csv;charset=utf-8'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `quit_backup_${todayStr()}.csv`;
  a.click();
}

function importCSV(e) {
  const file = e.target.files[0]; if (!file) return;
  const reader = new FileReader();
  reader.onload = ev => {
    const lines = ev.target.result.split('\n');
    const data = getData();
    let mode = 'urges';
    lines.slice(1).forEach(l => {
      if (!l.trim()) return;
      if (l.startsWith('RELAPSES')) { mode = 'relapses'; return; }
      const parts = l.split(',');
      if (mode === 'urges' && parts.length >= 8) {
        data.urges.push({ date:parts[0], time:parts[1], startTime:+parts[2]||null, endTime:+parts[3]||null, duration:+parts[4]||0, durationSec:+parts[5]||null, intensity:parts[6], outcome:parts[7] });
      } else if (mode === 'relapses' && parts.length >= 1) {
        if (!data.relapses.includes(parts[0])) data.relapses.push(parts[0]);
      }
    });
    saveData(data); render(); alert('تم الاستيراد');
  };
  reader.readAsText(file);
}

// تهيئة
loadSettingsIntoInputs();
render();
</script>
</body>
</html>
