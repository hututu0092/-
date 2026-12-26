<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#0a0813">
<title>灵气复苏 · 放置修仙</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html,body{height:100%;overflow:hidden;}
body{
  font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Helvetica Neue",sans-serif;
  background:#0a0813;color:#e8e4f5;
  -webkit-user-select:none;user-select:none;
  -webkit-touch-callout:none;
  -webkit-font-smoothing:antialiased;
}
#app{
  position:fixed;inset:0;
  display:flex;flex-direction:column;
  padding-top:env(safe-area-inset-top);
  padding-bottom:env(safe-area-inset-bottom);
  background:radial-gradient(ellipse at 50% -10%,#241a4a 0%,#0a0813 55%);
}

/* ---------- 顶部资源 ---------- */
.hdr{padding:10px 16px 2px;text-align:center;flex:none;}
.res{display:flex;align-items:baseline;justify-content:center;gap:6px;}
.res .num{
  font-size:31px;font-weight:800;letter-spacing:.5px;
  font-variant-numeric:tabular-nums;
  background:linear-gradient(180deg,#fff5d0,#ffd76e 55%,#f0a93b);
  -webkit-background-clip:text;background-clip:text;color:transparent;
}
.res .unit{font-size:12px;color:#9d93bd;font-weight:600;}
.sub{margin-top:3px;font-size:12px;color:#8b83a8;display:flex;gap:16px;justify-content:center;}
.sub b{color:#c9b8ff;font-weight:700;font-variant-numeric:tabular-nums;}

/* ---------- 点击区 ---------- */
.tapzone{flex:none;padding:10px 16px 4px;position:relative;}
.tapbtn{
  position:relative;width:100%;height:76px;border:0;border-radius:20px;
  background:linear-gradient(160deg,#3b2a6e,#241a45);
  box-shadow:inset 0 1px 0 rgba(255,255,255,.13),0 8px 22px rgba(80,50,180,.32);
  color:#e9e2ff;font-size:16px;font-weight:700;letter-spacing:2px;
  display:flex;align-items:center;justify-content:center;gap:10px;
  touch-action:manipulation;cursor:pointer;overflow:hidden;
  transition:transform .07s ease,box-shadow .07s ease;
  font-family:inherit;
}
.tapbtn:active{transform:scale(.973);box-shadow:inset 0 1px 0 rgba(255,255,255,.22),0 2px 10px rgba(80,50,180,.55);}
.tapbtn .glyph{font-size:25px;filter:drop-shadow(0 0 9px rgba(167,139,250,.85));animation:spin 9s linear infinite;}
@keyframes spin{to{transform:rotate(360deg)}}
.tapbtn::after{
  content:'';position:absolute;inset:-45%;pointer-events:none;
  background:radial-gradient(circle,rgba(167,139,250,.30),transparent 62%);
  animation:pulse 2.8s ease-in-out infinite;
}
@keyframes pulse{0%,100%{opacity:.30;transform:scale(.88)}50%{opacity:.85;transform:scale(1.12)}}

.float{
  position:absolute;pointer-events:none;font-weight:800;font-size:16px;
  color:#ffd76e;text-shadow:0 0 12px rgba(255,215,110,.75);
  transform:translate(-50%,0);animation:floatUp .8s ease-out forwards;z-index:9;
  font-variant-numeric:tabular-nums;
}
@keyframes floatUp{
  0%{transform:translate(-50%,0) scale(.7);opacity:1}
  100%{transform:translate(-50%,-62px) scale(1.15);opacity:0}
}

/* ---------- 标签页 ---------- */
.tabs{flex:none;display:flex;gap:7px;padding:10px 16px 6px;}
.tab{
  flex:1;padding:9px 0;border:0;border-radius:12px;
  background:#161129;color:#8b83a8;font-size:14px;font-weight:700;
  font-family:inherit;touch-action:manipulation;transition:.15s;cursor:pointer;
}
.tab.active{
  background:linear-gradient(180deg,#3b2a6e,#2a1f52);color:#d8ccff;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.12),0 4px 12px rgba(80,50,180,.28);
}

/* ---------- 面板 ---------- */
.panel{
  flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;
  padding:4px 16px 30px;
}
.panel::-webkit-scrollbar{display:none;}

.buybar{
  position:sticky;top:0;z-index:5;
  display:flex;align-items:center;gap:8px;
  padding:8px 2px 10px;margin-bottom:2px;
  background:linear-gradient(180deg,#0d0a1a 72%,rgba(13,10,26,0));
  font-size:12px;color:#7d7599;
}
.buybar button{
  border:0;border-radius:8px;padding:5px 12px;font-size:12px;font-weight:700;
  background:#1e1838;color:#8b83a8;font-family:inherit;touch-action:manipulation;cursor:pointer;
}
.buybar button.on{background:#3b2a6e;color:#d8ccff;}

.item{
  display:flex;align-items:center;gap:10px;
  padding:10px 12px;margin-bottom:8px;border-radius:14px;
  background:linear-gradient(180deg,#1b1533,#171129);
  border:1px solid rgba(255,255,255,.05);
  transition:transform .1s ease,border-color .15s ease,background .15s ease;
  cursor:pointer;touch-action:manipulation;
}
.item.can{
  border-color:rgba(167,139,250,.38);
  background:linear-gradient(180deg,#231b41,#1a1432);
  box-shadow:0 0 16px rgba(120,80,220,.13);
}
.item:active{transform:scale(.985);}
.ic{font-size:22px;width:30px;text-align:center;flex:none;}
.body{flex:1;min-width:0;}
.row1{display:flex;align-items:center;gap:6px;}
.nm{font-size:14.5px;font-weight:700;color:#e8e4f5;}
.ct{
  font-size:11px;color:#a78bfa;background:rgba(167,139,250,.15);
  padding:1px 7px;border-radius:20px;font-variant-numeric:tabular-nums;font-weight:700;
}
.ds{font-size:11.5px;color:#7d7599;margin-top:2px;}
.rt{text-align:right;flex:none;}
.cost{font-size:13px;font-weight:800;color:#ffd76e;font-variant-numeric:tabular-nums;}
.cost.no{color:#5f5878;}
.out{font-size:11px;color:#5eead4;margin-top:2px;font-variant-numeric:tabular-nums;}

.empty{
  text-align:center;color:#5f5878;font-size:13px;
  padding:44px 20px;line-height:2;
}
.empty span{font-size:11.5px;color:#4a4460;}

/* ---------- 转世 ---------- */
.reb-card{
  border-radius:16px;padding:14px 16px;margin-bottom:14px;
  background:linear-gradient(180deg,#1e1838,#171129);
  border:1px solid rgba(167,139,250,.18);
}
.reb-row{
  display:flex;justify-content:space-between;align-items:center;
  padding:8px 0;font-size:13px;color:#8b83a8;
  border-bottom:1px solid rgba(255,255,255,.05);
}
.reb-row:last-child{border-bottom:0;}
.reb-row b{color:#d8ccff;font-size:15px;font-weight:800;font-variant-numeric:tabular-nums;}
.reb-row b.gold{color:#ffd76e;}

.reb-btn{
  width:100%;padding:15px;border:0;border-radius:16px;
  background:linear-gradient(160deg,#8b5cf6,#6d28d9);
  color:#fff;font-size:16px;font-weight:800;letter-spacing:2px;
  font-family:inherit;touch-action:manipulation;cursor:pointer;
  box-shadow:0 8px 22px rgba(109,40,217,.42);transition:.15s;
}
.reb-btn:active{transform:scale(.98);}
.reb-btn:disabled{
  background:#1e1838;color:#5f5878;box-shadow:none;
}
.reb-btn.armed{background:linear-gradient(160deg,#f87171,#dc2626);box-shadow:0 8px 22px rgba(220,38,38,.4);}
.reb-note{
  margin-top:14px;font-size:11.5px;color:#6b6486;line-height:1.9;text-align:center;
}
.reset-btn{
  margin-top:26px;width:100%;padding:11px;border:0;border-radius:12px;
  background:transparent;color:#4a4460;font-size:12px;font-family:inherit;
  touch-action:manipulation;cursor:pointer;
}

/* ---------- Toast ---------- */
.toast{
  position:fixed;left:50%;bottom:calc(22px + env(safe-area-inset-bottom));
  transform:translate(-50%,18px);opacity:0;pointer-events:none;
  background:rgba(38,28,68,.96);border:1px solid rgba(167,139,250,.35);
  color:#d8ccff;padding:11px 20px;border-radius:24px;font-size:13px;
  transition:.32s cubic-bezier(.2,.8,.3,1);z-index:99;
  backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);
  max-width:86vw;text-align:center;
}
.toast.show{opacity:1;transform:translate(-50%,0);}
</style>
</head>
<body>
<div id="app">
  <header class="hdr">
    <div class="res">
      <span class="num" id="stones">0</span>
      <span class="unit">灵石</span>
    </div>
    <div class="sub">
      <span>⚡ <b id="eps">0</b> /秒</span>
      <span>👆 <b id="cpc">1</b> /次</span>
    </div>
  </header>

  <div class="tapzone" id="tapzone">
    <button class="tapbtn" id="tapbtn">
      <span class="glyph">☯</span>
      <span>汲 取 灵 气</span>
    </button>
  </div>

  <nav class="tabs">
    <button class="tab active" data-tab="build">洞府</button>
    <button class="tab" data-tab="up">功法</button>
    <button class="tab" data-tab="reb">转世</button>
  </nav>

  <main class="panel" id="panel"></main>
</div>
<div class="toast" id="toast"></div>

<script>
(function(){
'use strict';

/* ============================================================
   配置数据
   ============================================================ */
const BUILDINGS = [
  {id:'b1', name:'聚灵阵',   icon:'🌀', desc:'汇聚天地灵气',   base:15,      rate:0.15},
  {id:'b2', name:'灵田',     icon:'🌱', desc:'种植灵草灵谷',   base:100,     rate:1},
  {id:'b3', name:'丹房',     icon:'⚗️', desc:'炼制灵丹妙药',   base:1100,    rate:8},
  {id:'b4', name:'器阁',     icon:'⚔️', desc:'锻造神兵法宝',   base:12000,   rate:47},
  {id:'b5', name:'灵兽园',   icon:'🐉', desc:'豢养上古灵兽',   base:130000,  rate:260},
  {id:'b6', name:'洞天福地', icon:'⛰️', desc:'开辟一方小世界', base:1.4e6,   rate:1400},
  {id:'b7', name:'天机阁',   icon:'🔮', desc:'推演天机命数',   base:2e7,     rate:7800},
  {id:'b8', name:'星辰殿',   icon:'✨', desc:'摘星拿月造化',   base:3.3e8,   rate:44000},
  {id:'b9', name:'混沌熔炉', icon:'🔥', desc:'炼化混沌本源',   base:5.1e9,   rate:260000}
];

const UPGRADES = [];
function addUp(u){ UPGRADES.push(u); }

/* --- 点击类 --- */
addUp({id:'c1',name:'指尖生辉',desc:'点击灵石 +3',   cost:100,   req:s=>s.clicks>=10,  eff:{t:'clickAdd', v:3}});
addUp({id:'c2',name:'掌中乾坤',desc:'点击灵石 ×2',   cost:1500,  req:s=>s.clicks>=50,  eff:{t:'clickMult',v:2}});
addUp({id:'c3',name:'点石成金',desc:'点击灵石 +20',  cost:20000, req:s=>s.clicks>=120, eff:{t:'clickAdd', v:20}});
addUp({id:'c4',name:'一指惊雷',desc:'点击灵石 ×3',   cost:3e5,   req:s=>s.clicks>=250, eff:{t:'clickMult',v:3}});
addUp({id:'c5',name:'万法归宗',desc:'点击灵石 ×4',   cost:2e7,   req:s=>s.clicks>=500, eff:{t:'clickMult',v:4}});
addUp({id:'c6',name:'大道无形',desc:'点击灵石 ×6',   cost:2e9,   req:s=>s.clicks>=1000,eff:{t:'clickMult',v:6}});

/* --- 全局类 --- */
addUp({id:'g1',name:'天人合一',desc:'全部产出 ×1.5', cost:1e6,  req:s=>s.total>=5e5,  eff:{t:'globalMult',v:1.5}});
addUp({id:'g2',name:'灵气潮汐',desc:'全部产出 ×2',   cost:1e8,  req:s=>s.total>=5e7,  eff:{t:'globalMult',v:2}});
addUp({id:'g3',name:'万象更新',desc:'全部产出 ×2',   cost:1e10, req:s=>s.total>=5e9,  eff:{t:'globalMult',v:2}});
addUp({id:'g4',name:'大道五十',desc:'全部产出 ×3',   cost:1e12, req:s=>s.total>=5e11, eff:{t:'globalMult',v:3}});

/* --- 建筑类（自动生成） --- */
const TIERS = [
  {n:5,  cm:12,   m:2, nm:'入门'},
  {n:20, cm:120,  m:2, nm:'小成'},
  {n:50, cm:1200, m:3, nm:'大成'}
];
BUILDINGS.forEach(b=>{
  TIERS.forEach((t,i)=>{
    addUp({
      id: b.id+'_u'+i,
      name: b.name+'·'+t.nm,
      desc: b.name+' 产出 ×'+t.m,
      cost: b.base * t.cm,
      req: s => (s.buildings[b.id]||0) >= t.n,
      eff: {t:'buildMult', target:b.id, v:t.m}
    });
  });
});

/* ============================================================
   状态
   ============================================================ */
const KEY = 'lingqi_save_v1';
let S = {
  stones: 0,
  total: 0,        // 本轮累计（用于转世）
  allTime: 0,
  clicks: 0,
  buildings: {},
  upgrades: {},
  karma: 0,
  rebirths: 0,
  lastTick: Date.now()
};

let EPS = 0, CLICK = 1, OUT = {};
let BUY = 1, currentTab = 'build';
let bRefs = {}, upRefs = {}, upSig = '';
let lastRender = 0, lastFrame = performance.now();
let pendingOffline = null;

const $ = id => document.getElementById(id);
const panel = $('panel');
const tapzone = $('tapzone');
const tapbtn = $('tapbtn');

/* ============================================================
   数字格式化
   ============================================================ */
function fmt(n){
  if(!isFinite(n)) return '∞';
  if(n < 0) return '-' + fmt(-n);
  if(n < 1000){
    if(n < 10) return (Math.round(n*10)/10).toString();
    return Math.floor(n).toString();
  }
  if(n < 1e4) return Math.floor(n).toLocaleString('en-US');
  if(n < 1e8) return (n/1e4).toFixed(2) + '万';
  if(n < 1e12) return (n/1e8).toFixed(2) + '亿';
  if(n < 1e16) return (n/1e12).toFixed(2) + '兆';
  if(n < 1e20) return (n/1e16).toFixed(2) + '京';
  return n.toExponential(2).replace('e+','e');
}

function fmtTime(sec){
  sec = Math.floor(sec);
  if(sec < 60) return sec + '秒';
  if(sec < 3600) return Math.floor(sec/60) + '分钟';
  return (sec/3600).toFixed(1) + '小时';
}

/* ============================================================
   核心计算
   ============================================================ */
function recompute(){
  let clickAdd = 0, clickMult = 1, allMult = 1;
  let globalMult = 1 + (S.karma||0) * 0.1;
  const bm = {};

  for(const u of UPGRADES){
    if(!S.upgrades[u.id]) continue;
    const e = u.eff;
    if(e.t === 'clickAdd')       clickAdd += e.v;
    else if(e.t === 'clickMult') clickMult *= e.v;
    else if(e.t === 'buildMult') bm[e.target] = (bm[e.target]||1) * e.v;
    else if(e.t === 'allMult')   allMult *= e.v;
    else if(e.t === 'globalMult')globalMult *= e.v;
  }

  let eps = 0;
  const out = {};
  for(const b of BUILDINGS){
    const c = S.buildings[b.id] || 0;
    const v = c * b.rate * (bm[b.id]||1) * allMult * globalMult;
    out[b.id] = v;
    eps += v;
  }

  EPS = eps;
  OUT = out;
  CLICK = (1 + clickAdd) * clickMult * globalMult + eps * 0.05;
}

function costOf(b, owned, n){
  const r = 1.15;
  return b.base * Math.pow(r, owned) * (Math.pow(r, n) - 1) / (r - 1);
}

function rebirthGain(){
  return Math.floor(Math.sqrt(Math.max(0, S.total) / 1e5));
}

/* ============================================================
   存档
   ============================================================ */
function save(){
  try{
    S.lastTick = Date.now();
    localStorage.setItem(KEY, JSON.stringify(S));
  }catch(e){}
}

function load(){
  try{
    const raw = localStorage.getItem(KEY);
    if(!raw) return;
    const d = JSON.parse(raw);
    if(d && typeof d === 'object'){
      S = Object.assign(S, d);
      S.buildings = S.buildings || {};
      S.upgrades  = S.upgrades  || {};
    }
  }catch(e){}
}

/* ============================================================
   Toast
   ============================================================ */
let toastTimer = null;
function toast(msg){
  const t = $('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(()=>t.classList.remove('show'), 2600);
}

/* ============================================================
   点击
   ============================================================ */
function doClick(e){
  const v = CLICK;
  S.stones += v;
  S.total  += v;
  S.allTime+= v;
  S.clicks++;

  // 飘字
  const br = tapbtn.getBoundingClientRect();
  const zr = tapzone.getBoundingClientRect();
  let cx = br.left + br.width/2, cy = br.top + br.height/2;
  if(e && typeof e.clientX === 'number' && e.clientX > 0){
    cx = e.clientX; cy = e.clientY;
  }
  const d = document.createElement('div');
  d.className = 'float';
  d.textContent = '+' + fmt(v);
  d.style.left = (cx - zr.left) + 'px';
  d.style.top  = (cy - zr.top)  + 'px';
  tapzone.appendChild(d);
  setTimeout(()=>{ if(d.parentNode) d.parentNode.removeChild(d); }, 820);
}

tapbtn.addEventListener('pointerdown', function(e){
  e.preventDefault();
  doClick(e);
}, {passive:false});

// 阻止双击缩放
document.addEventListener('dblclick', e=>e.preventDefault(), {passive:false});
document.addEventListener('gesturestart', e=>e.preventDefault(), {passive:false});

/* ============================================================
   洞府列表
   ============================================================ */
function buildBuildingList(){
  panel.innerHTML = '';
  bRefs = {};

  const bar = document.createElement('div');
  bar.className = 'buybar';
  bar.innerHTML = '<span>购买数量</span>' +
    '<button data-n="1">×1</button>' +
    '<button data-n="10">×10</button>';
  bar.querySelectorAll('button').forEach(btn=>{
    btn.classList.toggle('on', +btn.dataset.n === BUY);
    btn.addEventListener('click', ()=>{
      BUY = +btn.dataset.n;
      bar.querySelectorAll('button').forEach(b=>{
        b.classList.toggle('on', +b.dataset.n === BUY);
      });
      render();
    });
  });
  panel.appendChild(bar);

  BUILDINGS.forEach(b=>{
    const node = document.createElement('div');
    node.className = 'item';
    node.innerHTML =
      '<div class="ic">' + b.icon + '</div>' +
      '<div class="body">' +
        '<div class="row1"><span class="nm">' + b.name + '</span><span class="ct"></span></div>' +
        '<div class="ds">' + b.desc + '</div>' +
      '</div>' +
      '<div class="rt">' +
        '<div class="cost"></div>' +
        '<div class="out"></div>' +
      '</div>';
    node.addEventListener('click', ()=>buyBuilding(b.id));
    panel.appendChild(node);
    bRefs[b.id] = {
      node: node,
      ct: node.querySelector('.ct'),
      cost: node.querySelector('.cost'),
      out: node.querySelector('.out')
    };
  });
}

function updateBuildings(){
  for(const b of BUILDINGS){
    const r = bRefs[b.id];
    if(!r) continue;
    const owned = S.buildings[b.id] || 0;
    const cost = costOf(b, owned, BUY);
    const can = S.stones >= cost;

    r.ct.textContent = '×' + owned;
    r.cost.textContent = fmt(cost);
    r.out.textContent = '+' + fmt(OUT[b.id] || 0) + '/秒';
    r.node.classList.toggle('can', can);
    r.cost.classList.toggle('no', !can);
  }
}

function buyBuilding(id){
  const b = BUILDINGS.find(x=>x.id === id);
  if(!b) return;
  const owned = S.buildings[id] || 0;
  const cost = costOf(b, owned, BUY);
  if(S.stones < cost){
    // 轻微反馈
    const r = bRefs[id];
    if(r){ r.node.animate(
      [{transform:'translateX(0)'},{transform:'translateX(-5px)'},{transform:'translateX(5px)'},{transform:'translateX(0)'}],
      {duration:220}
    ); }
    return;
  }
  S.stones -= cost;
  S.buildings[id] = owned + BUY;
  recompute();
  render();
  save();
}

/* ============================================================
   功法列表
   ============================================================ */
function buildUpgradeList(){
  const avail = UPGRADES.filter(u => !S.upgrades[u.id] && u.req(S));
  avail.sort((a,b)=>a.cost - b.cost);
  upSig = avail.map(u=>u.id).join(',');

  panel.innerHTML = '';
  upRefs = {};

  if(avail.length === 0){
    panel.innerHTML =
      '<div class="empty">暂无可修功法<br><span>继续积累灵石，或建造更多洞府</span></div>';
    return;
  }

  for(const u of avail){
    const node = document.createElement('div');
    node.className = 'item';
    node.innerHTML =
      '<div class="ic">📜</div>' +
      '<div class="body">' +
        '<div class="row1"><span class="nm">' + u.name + '</span></div>' +
        '<div class="ds">' + u.desc + '</div>' +
      '</div>' +
      '<div class="rt"><div class="cost">' + fmt(u.cost) + '</div></div>';
    node.addEventListener('click', ()=>buyUpgrade(u.id));
    panel.appendChild(node);
    upRefs[u.id] = { node: node, costEl: node.querySelector('.cost'), cost: u.cost };
  }
}

function updateUpgrades(){
  const avail = UPGRADES.filter(u => !S.upgrades[u.id] && u.req(S));
  const sig = avail.map(u=>u.id).join(',');
  if(sig !== upSig){
    buildUpgradeList();
    return;
  }
  for(const id in upRefs){
    const r = upRefs[id];
    const can = S.stones >= r.cost;
    r.node.classList.toggle('can', can);
    r.costEl.classList.toggle('no', !can);
  }
}

function buyUpgrade(id){
  const u = UPGRADES.find(x=>x.id === id);
  if(!u || S.upgrades[id]) return;
  if(S.stones < u.cost){
    const r = upRefs[id];
    if(r){ r.node.animate(
      [{transform:'translateX(0)'},{transform:'translateX(-5px)'},{transform:'translateX(5px)'},{transform:'translateX(0)'}],
      {duration:220}
    ); }
    return;
  }
  S.stones -= u.cost;
  S.upgrades[id] = 1;
  recompute();
  buildUpgradeList();
  render();
  save();
}

/* ============================================================
   转世面板
   ============================================================ */
let rebArmed = false;

function buildRebirthPanel(){
  panel.innerHTML =
    '<div class="reb-card">' +
      '<div class="reb-row"><span>仙缘点</span><b id="reb-karma">0</b></div>' +
      '<div class="reb-row"><span>转世加成</span><b id="reb-mult">×1.00</b></div>' +
      '<div class="reb-row"><span>本轮累计灵石</span><b id="reb-total">0</b></div>' +
      '<div class="reb-row"><span>本次可得仙缘点</span><b id="reb-gain" class="gold">+0</b></div>' +
    '</div>' +
    '<button class="reb-btn" id="reb-btn">转 世 重 修</button>' +
    '<div class="reb-note">' +
      '转世将重置灵石、洞府与已修功法，<br>' +
      '但仙缘点永久保留。<br>' +
      '每点仙缘点提升 <b style="color:#c9b8ff">10%</b> 全部产出。' +
    '</div>' +
    '<button class="reset-btn" id="reset-btn">清空全部存档</button>';

  $('reb-btn').addEventListener('click', onRebirthClick);
  $('reset-btn').addEventListener('click', onResetClick);
  rebArmed = false;
}

function updateRebirth(){
  const k = $('reb-karma');
  if(!k) return;
  const gain = rebirthGain();
  k.textContent = S.karma;
  $('reb-mult').textContent = '×' + (1 + S.karma * 0.1).toFixed(2);
  $('reb-total').textContent = fmt(S.total);
  $('reb-gain').textContent = '+' + gain;

  const btn = $('reb-btn');
  if(!btn) return;
  if(gain <= 0){
    btn.disabled = true;
    btn.textContent = '尚需积累更多灵石';
    btn.classList.remove('armed');
    rebArmed = false;
  }else{
    btn.disabled = false;
    if(rebArmed){
      btn.textContent = '确认转世？（' + gain + ' 仙缘点）';
      btn.classList.add('armed');
    }else{
      btn.textContent = '转 世 重 修';
      btn.classList.remove('armed');
    }
  }
}

function onRebirthClick(){
  const gain = rebirthGain();
  if(gain <= 0) return;
  if(!rebArmed){
    rebArmed = true;
    updateRebirth();
    setTimeout(()=>{ if(rebArmed){ rebArmed = false; updateRebirth(); } }, 4000);
    return;
  }
  rebArmed = false;
  S.karma += gain;
  S.rebirths++;
  S.stones = 0;
  S.total = 0;
  S.buildings = {};
  S.upgrades = {};
  recompute();
  buildRebirthPanel();
  render();
  save();
  toast('转世成功！获得 ' + gain + ' 点仙缘点');
}

function onResetClick(){
  if(!confirm('确定要清空全部存档吗？此操作不可恢复。')) return;
  try{ localStorage.removeItem(KEY); }catch(e){}
  S = {
    stones:0, total:0, allTime:0, clicks:0,
    buildings:{}, upgrades:{}, karma:0, rebirths:0, lastTick:Date.now()
  };
  recompute();
  buildRebirthPanel();
  render();
  toast('存档已清空');
}

/* ============================================================
   标签页
   ============================================================ */
function switchTab(t){
  currentTab = t;
  document.querySelectorAll('.tab').forEach(b=>{
    b.classList.toggle('active', b.dataset.tab === t);
  });
  panel.scrollTop = 0;
  upSig = '';

  if(t === 'build')      buildBuildingList();
  else if(t === 'up')    buildUpgradeList();
  else                   buildRebirthPanel();

  render();
}

document.querySelectorAll('.tab').forEach(btn=>{
  btn.addEventListener('click', ()=>switchTab(btn.dataset.tab));
});

/* ============================================================
   渲染
   ============================================================ */
function render(){
  $('stones').textContent = fmt(S.stones);
  $('eps').textContent = fmt(EPS);
  $('cpc').textContent = fmt(CLICK);

  if(currentTab === 'build')      updateBuildings();
  else if(currentTab === 'up')    updateUpgrades();
  else                            updateRebirth();
}

/* ============================================================
   主循环
   ============================================================ */
function loop(now){
  requestAnimationFrame(loop);

  let dt = (now - lastFrame) / 1000;
  lastFrame = now;
  if(dt < 0) dt = 0;
  if(dt > 0.5) dt = 0.5;   // 卡顿保护

  if(EPS > 0){
    const gain = EPS * dt;
    S.stones  += gain;
    S.total   += gain;
    S.allTime += gain;
  }

  if(now - lastRender > 90){
    lastRender = now;
    render();
  }
}

/* ============================================================
   离线收益
   ============================================================ */
function applyOffline(){
  const now = Date.now();
  const dt = Math.max(0, (now - (S.lastTick || now)) / 1000);
  if(dt < 60) return;
  recompute();
  if(EPS <= 0) return;
  const capped = Math.min(dt, 8 * 3600);
  const gain = EPS * capped;
  if(gain > 0){
    S.stones  += gain;
    S.total   += gain;
    S.allTime += gain;
    pendingOffline = { t: capped, g: gain };
  }
}

/* ============================================================
   后台/前台切换补偿
   ============================================================ */
let hiddenAt = 0;
document.addEventListener('visibilitychange', function(){
  if(document.hidden){
    hiddenAt = Date.now();
    save();
  }else{
    if(hiddenAt){
      const dt = Math.min((Date.now() - hiddenAt) / 1000, 8 * 3600);
      hiddenAt = 0;
      if(dt > 30 && EPS > 0){
        const gain = EPS * dt;
        S.stones  += gain;
        S.total   += gain;
        S.allTime += gain;
        toast('离开 ' + fmtTime(dt) + '，获得 ' + fmt(gain) + ' 灵石');
      }
      lastFrame = performance.now();
    }
  }
});

/* ============================================================
   启动
   ============================================================ */
function boot(){
  load();
  recompute();
  applyOffline();

  switchTab('build');
  requestAnimationFrame(loop);

  setInterval(save, 8000);
  window.addEventListener('pagehide', save);
  window.addEventListener('beforeunload', save);

  if(pendingOffline){
    const p = pendingOffline;
    pendingOffline = null;
    setTimeout(()=>{
      toast('离线 ' + fmtTime(p.t) + '，获得 ' + fmt(p.g) + ' 灵石');
    }, 600);
  }
}

boot();

})();
</script>
</body>
</html>
