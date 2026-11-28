<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>NFT Gift Estimator</title>
<script src="https://telegram.org"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif}
body{background:#0b0b0e;color:#fff;padding:14px;max-width:480px;margin:0 auto}
.hdr{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}
.title{font-size:18px;font-weight:800;letter-spacing:-.3px}
.curr{display:flex;background:#16161c;border:1px solid #262630;border-radius:12px;padding:3px}
.cbtn{padding:6px 10px;border:none;background:none;color:#8e8e9c;font-size:12px;font-weight:700;border-radius:9px;cursor:pointer}
.cbtn.act{background:#2563eb;color:#fff}
.card{background:#15151b;border:1px solid #24242e;border-radius:16px;padding:14px;margin-bottom:12px}
.lbl{font-size:12px;color:#9ca3af;font-weight:600;margin-bottom:6px;display:block}
select,input{width:100%;background:#1e1e26;border:1px solid #2f2f3d;color:#fff;padding:11px 12px;border-radius:12px;font-size:14px;font-weight:600;outline:none;margin-bottom:12px}
select:focus,input:focus{border-color:#3b82f6}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.res{background:linear-gradient(145deg,#181c2e,#12131a);border:1px solid #2b3554;border-radius:18px;padding:16px;text-align:center;margin-bottom:12px}
.r-sub{font-size:11px;color:#60a5fa;font-weight:800;text-transform:uppercase;letter-spacing:.6px;margin-bottom:4px}
.r-val{font-size:28px;font-weight:900;color:#fbbf24;margin-bottom:4px}
.r-alt{font-size:12px;color:#9ca3af;margin-bottom:12px}
.tags{display:flex;flex-wrap:wrap;gap:6px;justify-content:center}
.tag{background:#1f2436;color:#93c5fd;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px}
.prof-box{display:flex;justify-content:space-between;align-items:center;background:#111116;padding:10px 12px;border-radius:12px;margin-top:8px;font-size:13px}
.pos{color:#10b981;font-weight:800}
.neg{color:#ef4444;font-weight:800}
.btn{width:100%;padding:12px;border:none;border-radius:12px;background:#2563eb;color:#fff;font-weight:700;font-size:14px;cursor:pointer}
.btn:active{transform:scale(.98)}
.hint{font-size:11px;color:#6b7280;text-align:center;margin-top:10px}
</style>
</head>
<body>
<div class="hdr">
  <div class="title">💎 Оценщик NFT</div>
  <div class="curr">
    <button class="cbtn act" onclick="setC('STAR',this)">⭐ Stars</button>
    <button class="cbtn" onclick="setC('TON',this)">💎 TON</button>
    <button class="cbtn" onclick="setC('GRAM',this)">🪙 GRAM</button>
  </div>
</div>

<div class="card">
  <label class="lbl">1. Выбери коллекцию подарка</label>
  <select id="gift" onchange="calc()"></select>
  <div class="grid2">
    <div>
      <label class="lbl">2. Модель / Скин</label>
      <select id="skin" onchange="calc()">
        <option value="1.0">Обычная (x1.0)</option>
        <option value="1.35">Редкая 1–3% (x1.35)</option>
        <option value="2.1">Эпик 0.5% (x2.1)</option>
        <option value="3.4">Монохром / Black (x3.4)</option>
      </select>
    </div>
    <div>
      <label class="lbl">3. Фон и узор</label>
      <select id="bg" onchange="calc()">
        <option value="1.0">Стандартный</option>
        <option value="1.25">Редкий / в тон (x1.25)</option>
        <option value="1.6">Идеальный сет (x1.6)</option>
      </select>
    </div>
  </div>
  <div class="grid2">
    <div>
      <label class="lbl">4. Номер минта (#)</label>
      <input type="number" id="num" placeholder="Напр. 777" min="1" oninput="calc()">
    </div>
    <div>
      <label class="lbl">5. Цена покупки (опц.)</label>
      <input type="number" id="buy" placeholder="В выбранной валюте" min="0" oninput="calc()">
    </div>
  </div>
</div>
<div class="res">
  <div class="r-sub">Справедливая оценка</div>
  <div class="r-val" id="outMain">0 ⭐</div>
  <div class="r-alt" id="outAlt">≈ 0 TON • 0 GRAM</div>
  <div class="tags" id="tags"></div>
  <div id="profWrap" style="display:none">
    <div class="prof-box">
      <span style="color:#9ca3af">Чистый профит (с учётом 5% ком.):</span>
      <span id="outProf" class="pos">+0</span>
    </div>
  </div>
</div>

<button class="btn" onclick="copyRes()">📋 Скопировать расчёт для сделки</button>
<div class="hint">Курсы ориентировочные: 1 TON ≈ 285 ⭐ • 1 GRAM ≈ 1.4 ⭐</div>

<script>
const tg = window.Telegram?.WebApp;
if(tg){ tg.expand(); tg.setHeaderColor('#0b0b0e'); tg.setBackgroundColor('#0b0b0e'); }

const GIFTS = new Array(
  {n:"Розовый мишка", p:450}, {n:"Пасхальный зайка", p:850},
  {n:"Шлем Спартанца", p:1300}, {n:"Лошадка 2026", p:1900},
  {n:"Маска Джейсона", p:2600}, {n:"Череп", p:3400},
  {n:"Снуп Догг", p:4800}, {n:"Золотой бицепс", p:6500},
  {n:"Рюкзак ТГ", p:8900}, {n:"Статуя Свободы", p:12500},
  {n:"Папаха", p:17500}, {n:"Винтажная сигара", p:24000},
  {n:"Редо", p:32000}, {n:"Машина Снуп Догга", p:45000},
  {n:"Испуганный кот", p:62000}, {n:"Кофта Дурова", p:85000},
  {n:"Игрушка Дурова", p:120000}, {n:"Поцелуй лягушки", p:175000},
  {n:"Плюшевый Пепе", p:350000}
);

const RATES = { STAR: 1, TON: 285, GRAM: 1.4 };
let cur = 'STAR', lastSummary = '';
const sel = document.getElementById('gift');
GIFTS.forEach((g, i) => {
  let o = document.createElement('option');
  o.value = i;
  o.text = `${g.n} (флор ~${g.p.toLocaleString()} ⭐)`;
  sel.appendChild(o);
});

function setC(c, el){
  cur = c;
  document.querySelectorAll('.cbtn').forEach(b => b.classList.remove('act'));
  el.classList.add('act');
  calc();
}

function getNumMult(n){
  if(!n || n <= 0) return {m:1, label:''};
  let s = String(n);
  if(n <= 10) return {m:3.0, label:`Топ-10 минт (#${n})`};
  if(n <= 99) return {m:1.8, label:`Двузначный (#${n})`};
  if(/^(\d)\1+$/.test(s)) return {m:2.2, label:`Солид номер (#${n})`};
  if(n % 1000 === 0) return {m:1.5, label:`Ровная тысяча (#${n})`};
  if(s.endsWith('777') || s.endsWith('666') || s.endsWith('000')) return {m:1.35, label:`Красивый номер (#${n})`};
  return {m:1.0, label:`Минт #${n}`};
}

function fmt(val, c){
  if(c === 'STAR') return Math.round(val).toLocaleString('ru-RU') + ' ⭐';
  if(c === 'TON') return (val / RATES.TON).toFixed(2) + ' TON';
  return Math.round(val / RATES.GRAM).toLocaleString('ru-RU') + ' GRAM';
}

function calc(){
  const g = GIFTS[document.getElementById('gift').value];
  const sk = parseFloat(document.getElementById('skin').value);
  const bg = parseFloat(document.getElementById('bg').value);
  const numVal = parseInt(document.getElementById('num').value);
  const buyVal = parseFloat(document.getElementById('buy').value);
  const nm = getNumMult(numVal);
  const totalStars = g.p * sk * bg * nm.m;

  document.getElementById('outMain').innerText = fmt(totalStars, cur);
  document.getElementById('outAlt').innerText = `≈ ${fmt(totalStars,'STAR')} • ${fmt(totalStars,'TON')} • ${fmt(totalStars,'GRAM')}`;

  let t = [`Флор: ${g.p.toLocaleString()} ⭐`];
  if(sk > 1) t.push(`Скин x${sk}`);
  if(bg > 1) t.push(`Фон x${bg}`);
  if(nm.label) t.push(nm.label);
  document.getElementById('tags').innerHTML = t.map(x => `<span class="tag">${x}</span>`).join('');

  const pw = document.getElementById('profWrap');
  if(buyVal > 0){
    pw.style.display = 'block';
    const netStars = (totalStars * 0.95) - (buyVal * RATES[cur]);
    const outP = document.getElementById('outProf');
    outP.innerText = (netStars >= 0 ? '+' : '') + fmt(netStars, cur);
    outP.className = netStars >= 0 ? 'pos' : 'neg';
  } else {
    pw.style.display = 'none';
  }
  lastSummary = `💎 Оценка: ${g.n}${numVal ? ' #'+numVal : ''}\n💰 Цена: ${fmt(totalStars, cur)} (${fmt(totalStars,'TON')})`;
}

function copyRes(){
  navigator.clipboard?.writeText(lastSummary);
  if(tg?.HapticFeedback) tg.HapticFeedback.notificationOccurred('success');
  const b = document.querySelector('.btn');
  b.innerText = '✅ Скопировано в буфер!';
  setTimeout(() => b.innerText = '📋 Скопировать расчёт для сделки', 1800);
}
calc();
</script>
</body>
</html>
