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

/* ---------- 顶部角色 + 资源 ---------- */
.hdr{padding:8px 16px 2px;flex:none;}
.hero{display:flex;align-items:center;gap:12px;}
.avatar{
  width:78px;height:92px;flex:none;
  filter:drop-shadow(0 4px 14px rgba(120,80,220,.38));
}
.avatar svg{width:100%;height:100%;display:block;overflow:visible;}
.hero-info{flex:1;min-width:0;}
.res{display:flex;align-items:baseline;gap:6px;}
.res .num{
  font-size:29px;font-weight:800;letter-spacing:.5px;
  font-variant-numeric:tabular-nums;
  background:linear-gradient(180deg,#fff5d0,#ffd76e 55%,#f0a93b);
  -webkit-background-clip:text;background-clip:text;color:transparent;
}
.res .unit{font-size:12px;color:#9d93bd;font-weight:600;}
.sub{margin-top:3px;font-size:12px;color:#8b83a8;display:flex;gap:14px;}
.sub b{color:#c9b8ff;font-weight:700;font-variant-numeric:tabular-nums;}
.gender-switch{display:flex;gap:6px;margin-top:7px;}
.gbtn{
  border:0;border-radius:9px;padding:5px 11px;font-size:11.5px;font-weight:700;
  background:#1b1533;color:#7d7599;font-family:inherit;
  touch-action:manipulation;cursor:pointer;transition:.15s;
}
.gbtn.on{
  background:linear-gradient(180deg,#3b2a6e,#2a1f52);color:#d8ccff;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.12);
}

/* 角色呼吸 + 灵气粒子 */
.breathe{animation:breathe 4.5s ease-in-out infinite;}
@keyframes breathe{
  0%,100%{transform:translateY(0);}
  50%{transform:translateY(-2.5px);}
}
.p{opacity:0;}
.p1{animation:rise 3.2s ease-in infinite;}
.p2{animation:rise 3.6s ease-in .8s infinite;}
.p3{animation:rise 4s ease-in 1.6s infinite;}
.p4{animation:rise 3.4s ease-in 2.4s infinite;}
@keyframes rise{
  0%{transform:translateY(0);opacity:0;}
  15%{opacity:.9;}
  100%{transform:translateY(-56px);opacity:0;}
}

/* ---------- 标签页 ---------- */
.tabs{flex:none;display:flex;gap:5px;padding:8px 16px 5px;}
.tab{
  flex:1;padding:8px 0;border:0;border-radius:11px;
  background:#161129;color:#8b83a8;font-size:12.5px;font-weight:700;
  font-family:inherit;touch-action:manipulation;transition:.15s;cursor:pointer;
}
.tab.active{
  background:linear-gradient(180deg,#3b2a6e,#2a1f52);color:#d8ccff;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.12),0 4px 12px rgba(80,50,180,.28);
}

/* ---------- 面板 ---------- */
.panel{
  flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;
  padding:4px 16px 16px;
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
.row1{display:flex;align-items:center;gap:6px;flex-wrap:wrap;}
.nm{font-size:14.5px;font-weight:700;color:#e8e4f5;}
.ct{
  font-size:10.5px;color:#5eead4;background:rgba(94,234,212,.14);
  padding:1px 7px;border-radius:20px;font-weight:700;
}
.ds{font-size:11.5px;color:#7d7599;margin-top:2px;line-height:1.5;}
.rt{text-align:right;flex:none;}
.cost{font-size:13px;font-weight:800;color:#ffd76e;font-variant-numeric:tabular-nums;}
.cost.no{color:#5f5878;}
.cost.owned{color:#a78bfa;}
.cost.worn{color:#5eead4;}
.out{font-size:11px;color:#5eead4;margin-top:2px;font-variant-numeric:tabular-nums;}

.empty{
  text-align:center;color:#5f5878;font-size:13px;
  padding:44px 20px;line-height:2;
}
.empty span{font-size:11.5px;color:#4a4460;}

/* ---------- 商店 ---------- */
.shop-title{
  display:flex;justify-content:space-between;align-items:baseline;
  padding:6px 2px 12px;font-size:15px;font-weight:800;color:#e8e4f5;
  gap:8px;
}
.shop-title span{font-size:11px;color:#7d7599;font-weight:600;text-align:right;}
.shop-tip{
  margin-top:8px;font-size:11.5px;color:#6b6486;
  line-height:1.8;text-align:center;
}

/* ---------- 自动点击卡片 ---------- */
.auto-card{
  border-radius:16px;padding:14px 16px;margin-bottom:12px;
  background:linear-gradient(180deg,#1e1838,#171129);
  border:1px solid rgba(167,139,250,.18);
}
.auto-title{
  font-size:15px;font-weight:800;color:#e8e4f5;
  display:flex;justify-content:space-between;align-items:center;
}
.auto-badge{
  font-size:11px;padding:2px 9px;border-radius:20px;
  background:rgba(255,255,255,.05);color:#5f5878;font-weight:700;
}
.auto-status{
  font-size:14px;color:#5eead4;font-weight:800;margin-top:8px;
  font-variant-numeric:tabular-nums;
}
.auto-status.off{color:#5f5878;}
.auto-desc{font-size:11.5px;color:#7d7599;margin-top:4px;line-height:1.6;}

/* ---------- 点击区（底部） ---------- */
.tapzone{
  flex:none;padding:8px 16px 10px;position:relative;
}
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
.tapbtn.auto-on{
  box-shadow:inset 0 1px 0 rgba(255,255,255,.18),0 8px 22px rgba(94,234,212,.28),0 0 0 1px rgba(94,234,212,.38);
}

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
    <div class="hero">
      <div class="avatar" id="avatar"></div>
      <div class="hero-info">
        <div class="res">
          <span class="num" id="stones">0</span>
          <span class="unit">灵石</span>
        </div>
        <div class="sub">
          <span>⚡ <b id="eps">0</b> /秒</span>
          <span>👆 <b id="cpc">1</b> /次</span>
        </div>
        <div class="gender-switch">
          <button class="gbtn on" data-g="male">♂ 男修</button>
          <button class="gbtn" data-g="female">♀ 女修</button>
        </div>
      </div>
    </div>
  </header>

  <nav class="tabs">
    <button class="tab active" data-tab="build">洞府</button>
    <button class="tab" data-tab="up">功法</button>
    <button class="tab" data-tab="shop">商店</button>
    <button class="tab" data-tab="auto">自动</button>
    <button class="tab" data-tab="reb">转世</button>
  </nav>

  <main class="panel" id="panel"></main>

  <div class="tapzone" id="tapzone">
    <button class="tapbtn" id="tapbtn">
      <span class="glyph">☯</span>
      <span>汲 取 灵 气</span>
    </button>
  </div>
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

addUp({id:'c1',name:'指尖生辉',desc:'点击灵石 +3',   cost:100,   req:s=>s.clicks>=10,  eff:{t:'clickAdd', v:3}});
addUp({id:'c2',name:'掌中乾坤',desc:'点击灵石 ×2',   cost:1500,  req:s=>s.clicks>=50,  eff:{t:'clickMult',v:2}});
addUp({id:'c3',name:'点石成金',desc:'点击灵石 +20',  cost:20000, req:s=>s.clicks>=120, eff:{t:'clickAdd', v:20}});
addUp({id:'c4',name:'一指惊雷',desc:'点击灵石 ×3',   cost:3e5,   req:s=>s.clicks>=250, eff:{t:'clickMult',v:3}});
addUp({id:'c5',name:'万法归宗',desc:'点击灵石 ×4',   cost:2e7,   req:s=>s.clicks>=500, eff:{t:'clickMult',v:4}});
addUp({id:'c6',name:'大道无形',desc:'点击灵石 ×6',   cost:2e9,   req:s=>s.clicks>=1000,eff:{t:'clickMult',v:6}});

addUp({id:'g1',name:'天人合一',desc:'全部产出 ×1.5', cost:1e6,  req:s=>s.total>=5e5,  eff:{t:'globalMult',v:1.5}});
addUp({id:'g2',name:'灵气潮汐',desc:'全部产出 ×2',   cost:1e8,  req:s=>s.total>=5e7,  eff:{t:'globalMult',v:2}});
addUp({id:'g3',name:'万象更新',desc:'全部产出 ×2',   cost:1e10, req:s=>s.total>=5e9,  eff:{t:'globalMult',v:2}});
addUp({id:'g4',name:'大道五十',desc:'全部产出 ×3',   cost:1e12, req:s=>s.total>=5e11, eff:{t:'globalMult',v:3}});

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

const AUTO_INTERVAL = 0.5;
const AUTO_TIERS = [
  {id:'a30',  label:'30分钟', cost:100,       dur:30*60*1000},
  {id:'a60',  label:'1小时',  cost:1000,      dur:60*60*1000},
  {id:'a24',  label:'24小时', cost:1500,      dur:24*60*60*1000},
  {id:'aperm',label:'永久',   cost:100000000, dur:Infinity}
];

/* ============================================================
   时装配置
   ============================================================ */
const SKIN = '#f2d3b3';
const HAIR = '#1a1430';

const OUTFITS = [
  {id:'default',   name:'素色道袍',   cost:0,      desc:'初入仙门的朴素装扮', icon:'👘'},
  {id:'swimsuit',  name:'泳装·经典',  cost:5000,   desc:'炎炎夏日，清凉一夏', icon:'👙'},
  {id:'swimsuit2', name:'泳装·夏日',  cost:12000,  desc:'遮阳帽与沙滩球，度假风', icon:'🏖️'},
  {id:'summer',    name:'夏日清凉装', cost:8000,   desc:'短袖短裤，清爽自在', icon:'☀️'},
  {id:'maid',      name:'女仆/执事装',cost:15000,  desc:'黑白配色，庄重又可爱', icon:'🎀'},
  {id:'kemono',    name:'兽耳萌装',   cost:25000,  desc:'猫耳与尾巴，萌力十足', icon:'🐱'},
  {id:'magic',     name:'魔法少女/魔导师',cost:50000, desc:'华美魔法礼服与尖帽', icon:'✨'},
  {id:'festival',  name:'节日礼服',   cost:100000, desc:'红白圣诞风格', icon:'🎄'},
  {id:'xianxia',   name:'仙侠华服',   cost:200000, desc:'飘逸长袍，云纹缭绕', icon:'☁️'},
  {id:'yukata',    name:'清凉浴衣',   cost:300000, desc:'和风浴衣，夏日祭典', icon:'🎐'},
  {id:'star',      name:'星空战衣',   cost:500000, desc:'星辰之力，暗夜流光', icon:'🌟'}
];

/* 时装绘制：body 在头部之前，over 在头发之后 */
const OUTFIT_DRAW = {

  default: {
    body: function(g){
      const isM = g === 'male';
      const robe = isM ? '#3b2a6e' : '#6b3fa0';
      const robeHi = isM ? '#5844a8' : '#8a5cc9';
      return `
        <ellipse cx="60" cy="106" rx="37" ry="13" fill="${robe}"/>
        <path d="M52 46 L68 46 L86 60 Q90 80 86 98 L34 98 Q30 80 34 60 Z" fill="${robe}"/>
        <path d="M52 46 L60 56 L68 46 L63 46 L60 51 L57 46 Z" fill="${robeHi}"/>
        <circle cx="52" cy="78" r="4" fill="${SKIN}"/>
        <circle cx="68" cy="78" r="4" fill="${SKIN}"/>
      `;
    },
    over: function(){ return ''; }
  },

  swimsuit: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="34" ry="12" fill="${SKIN}"/>
          <path d="M52 46 L68 46 L70 84 L50 84 Z" fill="${SKIN}"/>
          <path d="M50 82 L70 82 L72 96 Q60 102 48 96 Z" fill="#2a4a7a"/>
          <path d="M50 82 L70 82 L70 86 L50 86 Z" fill="#1e3558"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="34" ry="12" fill="${SKIN}"/>
        <path d="M53 46 L67 46 L69 82 L51 82 Z" fill="${SKIN}"/>
        <path d="M52 48 L60 58 L68 48 L64 48 L60 53 L56 48 Z" fill="#e84a8a"/>
        <circle cx="53" cy="50" r="2.4" fill="#e84a8a"/>
        <circle cx="67" cy="50" r="2.4" fill="#e84a8a"/>
        <path d="M51 80 L69 80 L70 90 L50 90 Z" fill="#e84a8a"/>
      `;
    },
    over: function(g){
      if(g === 'male') return '';
      return `
        <ellipse cx="60" cy="20" rx="22" ry="5" fill="#ffe08a"/>
        <path d="M44 20 Q60 8 76 20 Z" fill="#ffd76e"/>
        <path d="M44 20 Q60 24 76 20" stroke="#e8b84a" stroke-width="1.4" fill="none"/>
      `;
    }
  },

  swimsuit2: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="34" ry="12" fill="${SKIN}"/>
          <path d="M52 46 L68 46 L70 84 L50 84 Z" fill="${SKIN}"/>
          <path d="M50 82 L70 82 L72 96 Q60 102 48 96 Z" fill="#1e5a8a"/>
          <path d="M50 82 L70 82 L70 86 L50 86 Z" fill="#154268"/>
          <circle cx="86" cy="102" r="8" fill="#ffd76e"/>
          <path d="M80 98 Q86 94 92 98" stroke="#e8b84a" stroke-width="1.4" fill="none"/>
          <path d="M80 106 Q86 110 92 106" stroke="#e8b84a" stroke-width="1.4" fill="none"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="34" ry="12" fill="${SKIN}"/>
        <path d="M53 46 L67 46 L69 82 L51 82 Z" fill="${SKIN}"/>
        <path d="M52 48 L60 58 L68 48 L64 48 L60 53 L56 48 Z" fill="#3aa0e8"/>
        <circle cx="53" cy="50" r="2.4" fill="#3aa0e8"/>
        <circle cx="67" cy="50" r="2.4" fill="#3aa0e8"/>
        <path d="M51 80 L69 80 L70 90 L50 90 Z" fill="#3aa0e8"/>
      `;
    },
    over: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="18" rx="20" ry="5" fill="#cfe8ff"/>
          <path d="M46 18 Q60 6 74 18 Z" fill="#a8d0f0"/>
        `;
      }
      return `
        <ellipse cx="60" cy="18" rx="24" ry="6" fill="#cfe8ff"/>
        <path d="M42 18 Q60 4 78 18 Z" fill="#a8d0f0"/>
        <ellipse cx="55" cy="35" rx="5" ry="3.5" fill="#1a1a1a" opacity=".9"/>
        <ellipse cx="65" cy="35" rx="5" ry="3.5" fill="#1a1a1a" opacity=".9"/>
        <rect x="50" y="34" width="20" height="1.2" fill="#1a1a1a"/>
      `;
    }
  },

  summer: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="32" ry="11" fill="${SKIN}"/>
          <path d="M52 46 L68 46 L72 74 L48 74 Z" fill="#7ec8e3"/>
          <path d="M50 74 L70 74 L72 94 L48 94 Z" fill="#2a4a7a"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="32" ry="11" fill="${SKIN}"/>
        <path d="M53 46 L67 46 L70 74 L50 74 Z" fill="#ffd76e"/>
        <path d="M50 74 L70 74 L72 92 L48 92 Z" fill="#4a6fa5"/>
      `;
    },
    over: function(){ return ''; }
  },

  maid: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="36" ry="12" fill="#1a1430"/>
          <path d="M52 46 L68 46 L74 86 L46 86 Z" fill="#1a1430"/>
          <path d="M56 46 L64 46 L64 70 L56 70 Z" fill="#ffffff"/>
          <path d="M57 48 L63 48 L60 54 Z" fill="#e84a8a"/>
          <path d="M50 86 L70 86 L72 98 L48 98 Z" fill="#1a1430"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="36" ry="12" fill="#1a1430"/>
        <path d="M48 46 L72 46 L80 94 L40 94 Z" fill="#1a1430"/>
        <path d="M54 50 L66 50 L70 86 L50 86 Z" fill="#ffffff"/>
        <path d="M48 46 L60 54 L72 46 L68 46 L60 50 L52 46 Z" fill="#ffffff"/>
      `;
    },
    over: function(g){
      if(g === 'male'){
        return `
          <circle cx="52" cy="78" r="4" fill="#ffffff"/>
          <circle cx="68" cy="78" r="4" fill="#ffffff"/>
        `;
      }
      return `
        <ellipse cx="60" cy="20" rx="14" ry="4" fill="#ffffff"/>
        <circle cx="60" cy="16" r="3" fill="#ffffff"/>
        <path d="M46 20 Q60 14 74 20" stroke="#1a1430" stroke-width="1" fill="none"/>
      `;
    }
  },

  kemono: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="34" ry="12" fill="${SKIN}"/>
          <path d="M52 46 L68 46 L72 84 L48 84 Z" fill="#e8e4f5"/>
          <path d="M52 46 L60 54 L68 46" stroke="#a78bfa" stroke-width="2" fill="none"/>
          <path d="M50 84 L70 84 L72 96 L48 96 Z" fill="#3b2a6e"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="34" ry="12" fill="${SKIN}"/>
        <path d="M52 46 L68 46 L74 88 L46 88 Z" fill="#f4a8d8"/>
        <path d="M52 46 L60 54 L68 46" stroke="#ffffff" stroke-width="2" fill="none"/>
      `;
    },
    over: function(){
      return `
        <path d="M48 26 L52 12 L58 22 Z" fill="${HAIR}"/>
        <path d="M62 22 L68 12 L72 26 Z" fill="${HAIR}"/>
        <path d="M74 78 Q90 86 86 106 Q82 96 74 92" stroke="${HAIR}" stroke-width="3" fill="none" stroke-linecap="round"/>
      `;
    }
  },

  magic: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="36" ry="12" fill="#2a1f52"/>
          <path d="M50 46 L70 46 L78 100 L42 100 Z" fill="#2a1f52"/>
          <path d="M54 46 L66 46 L66 66 L54 66 Z" fill="#3b2a6e"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="36" ry="12" fill="#f4a8d8"/>
        <path d="M48 46 L72 46 L84 96 L36 96 Z" fill="#f4a8d8"/>
        <path d="M48 46 L60 54 L72 46 L68 46 L60 50 L52 46 Z" fill="#ffffff"/>
        <path d="M50 62 L42 56 L42 68 Z" fill="#ff6ba8"/>
        <path d="M70 62 L78 56 L78 68 Z" fill="#ff6ba8"/>
        <circle cx="60" cy="62" r="2.5" fill="#ff6ba8"/>
      `;
    },
    over: function(g){
      if(g === 'male'){
        return `
          <path d="M46 22 L60 4 L74 22 Z" fill="#2a1f52"/>
          <ellipse cx="60" cy="22" rx="16" ry="3" fill="#3b2a6e"/>
          <circle cx="60" cy="6" r="2" fill="#ffd76e"/>
        `;
      }
      return `
        <line x1="88" y1="40" x2="88" y2="90" stroke="#a78bfa" stroke-width="2"/>
        <circle cx="88" cy="36" r="4" fill="#ffd76e"/>
        <path d="M84 36 L92 36" stroke="#fff" stroke-width="1"/>
      `;
    }
  },

  festival: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="36" ry="12" fill="#c0392b"/>
          <path d="M50 46 L70 46 L78 92 L42 92 Z" fill="#c0392b"/>
          <path d="M52 46 L68 46 L68 60 L52 60 Z" fill="#ffffff"/>
          <path d="M50 92 L70 92 L72 100 L48 100 Z" fill="#1a1430"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="36" ry="12" fill="#c0392b"/>
        <path d="M48 46 L72 46 L82 94 L38 94 Z" fill="#c0392b"/>
        <path d="M52 46 L68 46 L68 60 L52 60 Z" fill="#ffffff"/>
      `;
    },
    over: function(){
      return `
        <path d="M46 22 Q60 6 74 22 Z" fill="#c0392b"/>
        <ellipse cx="60" cy="22" rx="15" ry="3" fill="#ffffff"/>
        <circle cx="60" cy="7" r="3" fill="#ffffff"/>
      `;
    }
  },

  xianxia: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="36" ry="12" fill="#e8e4f5"/>
          <path d="M50 46 L70 46 L82 100 Q60 108 38 100 Z" fill="#e8e4f5"/>
          <path d="M52 46 L68 46 L68 60 L52 60 Z" fill="#a78bfa"/>
          <path d="M38 100 Q60 108 82 100" stroke="#a78bfa" stroke-width="2" fill="none"/>
          <path d="M40 80 Q30 90 34 104" stroke="#a78bfa" stroke-width="2" fill="none"/>
          <path d="M80 80 Q90 90 86 104" stroke="#a78bfa" stroke-width="2" fill="none"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="36" ry="12" fill="#e8e4f5"/>
        <path d="M48 46 L72 46 L84 100 Q60 110 36 100 Z" fill="#e8e4f5"/>
        <path d="M52 46 L60 56 L68 46" stroke="#a78bfa" stroke-width="2" fill="none"/>
        <path d="M36 100 Q60 110 84 100" stroke="#a78bfa" stroke-width="2" fill="none"/>
        <path d="M38 80 Q28 92 32 106" stroke="#a78bfa" stroke-width="2" fill="none"/>
        <path d="M82 80 Q92 92 88 106" stroke="#a78bfa" stroke-width="2" fill="none"/>
      `;
    },
    over: function(){ return ''; }
  },

  yukata: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="36" ry="12" fill="#3a5a8a"/>
          <path d="M50 46 L70 46 L78 98 L42 98 Z" fill="#3a5a8a"/>
          <path d="M52 46 L60 58 L68 46" stroke="#ffffff" stroke-width="3" fill="none"/>
          <rect x="48" y="74" width="24" height="6" fill="#ff6ba8"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="36" ry="12" fill="#d94a6a"/>
        <path d="M48 46 L72 46 L84 98 Q60 106 36 98 Z" fill="#d94a6a"/>
        <path d="M52 46 L60 58 L68 46" stroke="#ffffff" stroke-width="3" fill="none"/>
        <rect x="46" y="74" width="28" height="6" fill="#ffd76e"/>
      `;
    },
    over: function(){ return ''; }
  },

  star: {
    body: function(g){
      if(g === 'male'){
        return `
          <ellipse cx="60" cy="106" rx="34" ry="12" fill="#1a1430"/>
          <path d="M52 46 L68 46 L70 86 L50 86 Z" fill="#1a1430"/>
          <path d="M52 46 L60 54 L68 46" stroke="#a78bfa" stroke-width="2" fill="none"/>
          <circle cx="56" cy="58" r="1.5" fill="#fff"/>
          <circle cx="64" cy="68" r="1.5" fill="#fff"/>
          <circle cx="58" cy="78" r="1.5" fill="#fff"/>
          <circle cx="66" cy="54" r="1" fill="#ffd76e"/>
        `;
      }
      return `
        <ellipse cx="60" cy="106" rx="34" ry="12" fill="#1a1430"/>
        <path d="M53 46 L67 46 L69 86 L51 86 Z" fill="#1a1430"/>
        <path d="M53 46 L60 54 L67 46" stroke="#a78bfa" stroke-width="2" fill="none"/>
        <circle cx="56" cy="58" r="1.5" fill="#fff"/>
        <circle cx="64" cy="68" r="1.5" fill="#fff"/>
        <circle cx="58" cy="78" r="1.5" fill="#fff"/>
      `;
    },
    over: function(){
      return `<path d="M50 94 L70 94" stroke="#a78bfa" stroke-width="1" opacity=".5"/>`;
    }
  }
};

/* ============================================================
   状态
   ============================================================ */
const KEY = 'lingqi_save_v1';
let S = {
  stones: 0,
  total: 0,
  allTime: 0,
  clicks: 0,
  buildings: {},
  upgrades: {},
  karma: 0,
  rebirths: 0,
  autoUntil: 0,
  autoPerm: false,
  gender: 'male',
  outfits: { default: true },
  worn: 'default',
  lastTick: Date.now()
};

let EPS = 0, CLICK = 1, OUT = {};
let BUY = 1, currentTab = 'build';
let bRefs = {}, upRefs = {}, upSig = '';
let autoRefs = {}, autoStatusEl = null, autoBadgeEl = null;
let lastRender = 0, lastFrame = performance.now();
let pendingOffline = null;
let autoAccum = 0;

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

function fmtCountdown(ms){
  if(ms <= 0) return '已结束';
  const s = Math.floor(ms/1000);
  const d = Math.floor(s/86400);
  const h = Math.floor((s%86400)/3600);
  const m = Math.floor((s%3600)/60);
  const sec = s%60;
  if(d > 0) return d + '天' + h + '小时';
  if(h > 0) return h + '小时' + m + '分';
  if(m > 0) return m + '分' + sec + '秒';
  return sec + '秒';
}

/* ============================================================
   核心计算
   ============================================================ */
function ownedOutfitCount(){
  return OUTFITS.filter(o => o.id !== 'default' && S.outfits[o.id]).length;
}

function recompute(){
  let clickAdd = 0, clickMult = 1, allMult = 1;
  let globalMult = 1 + (S.karma||0) * 0.1;

  // 时装收集加成：每套 +1% 全局产出
  const outfitBonus = ownedOutfitCount() * 0.01;
  globalMult *= (1 + outfitBonus);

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

function autoActive(){
  return !!S.autoPerm || (S.autoUntil && S.autoUntil > Date.now());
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
      S.autoUntil = S.autoUntil || 0;
      S.autoPerm  = !!S.autoPerm;
    }
  }catch(e){}
  S.gender = (S.gender === 'female') ? 'female' : 'male';
  S.outfits = S.outfits || {};
  S.outfits.default = true;
  if(!S.worn || !OUTFITS.find(o => o.id === S.worn)) S.worn = 'default';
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
   角色 SVG
   ============================================================ */
function avatarSVG(){
  const g = S.gender;
  const id = S.worn;
  const draw = OUTFIT_DRAW[id] || OUTFIT_DRAW.default;

  let backHair = '';
  if(g === 'female'){
    backHair = `
      <ellipse cx="44" cy="60" rx="7" ry="27" fill="${HAIR}"/>
      <ellipse cx="76" cy="60" rx="7" ry="27" fill="${HAIR}"/>
    `;
  }

  const head = `
    <ellipse cx="60" cy="36" rx="13" ry="14" fill="${SKIN}"/>
    <path d="M52 37 q3.5 3 7 0" stroke="#2a2038" stroke-width="1.6" fill="none" stroke-linecap="round"/>
    <path d="M61 37 q3.5 3 7 0" stroke="#2a2038" stroke-width="1.6" fill="none" stroke-linecap="round"/>
    <path d="M56 44 q4 2.5 8 0" stroke="#b07a5a" stroke-width="1.4" fill="none" stroke-linecap="round"/>
  `;

  let frontHair = '';
  if(g === 'male'){
    frontHair = `
      <circle cx="60" cy="14" r="4.5" fill="${HAIR}"/>
      <path d="M50 26 Q60 9 70 26 Q60 21 50 26 Z" fill="${HAIR}"/>
      <path d="M47 33 Q60 20 73 33 Q60 27 47 33 Z" fill="${HAIR}"/>
    `;
  }else{
    frontHair = `
      <circle cx="60" cy="13" r="5" fill="${HAIR}"/>
      <path d="M46 32 Q60 16 74 32 Q60 24 46 32 Z" fill="${HAIR}"/>
    `;
  }

  return `<svg viewBox="0 0 120 140" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <radialGradient id="auraGrad" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="#a78bfa" stop-opacity="0.55"/>
        <stop offset="60%" stop-color="#7c5cf5" stop-opacity="0.22"/>
        <stop offset="100%" stop-color="#7c5cf5" stop-opacity="0"/>
      </radialGradient>
    </defs>
    <ellipse cx="60" cy="72" rx="44" ry="52" fill="url(#auraGrad)"/>
    <circle class="p p1" cx="34" cy="88" r="2" fill="#a78bfa"/>
    <circle class="p p2" cx="86" cy="92" r="1.6" fill="#c4b5fd"/>
    <circle class="p p3" cx="60" cy="80" r="1.8" fill="#8b5cf6"/>
    <circle class="p p4" cx="44" cy="96" r="1.4" fill="#a78bfa"/>
    <g class="breathe">
      ${backHair}
      ${draw.body(g)}
      ${head}
      ${frontHair}
      ${draw.over(g)}
    </g>
  </svg>`;
}

function updateAvatar(){
  const el = $('avatar');
  if(el) el.innerHTML = avatarSVG();
}

function setGender(g){
  if(S.gender === g) return;
  S.gender = g;
  document.querySelectorAll('.gbtn').forEach(b=>{
    b.classList.toggle('on', b.dataset.g === g);
  });
  updateAvatar();
  if(currentTab === 'shop') buildShopPanel();
  render();
  save();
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
    shakeNode(bRefs[id]);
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
    shakeNode(upRefs[id]);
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
   商店 / 时装
   ============================================================ */
function outfitIcon(o){
  if(o.id === 'swimsuit'){
    return S.gender === 'male' ? '🩳' : '👙';
  }
  return o.icon;
}

function buildShopPanel(){
  panel.innerHTML = '';

  const ownedCount = ownedOutfitCount();
  const totalCount = OUTFITS.filter(o => o.id !== 'default').length;

  const title = document.createElement('div');
  title.className = 'shop-title';
  title.innerHTML = '时装商店 <span>已收集 ' + ownedCount + '/' + totalCount +
    ' · 全局产出 +' + ownedCount + '%</span>';
  panel.appendChild(title);

  OUTFITS.forEach(o=>{
    const owned = !!S.outfits[o.id];
    const worn = S.worn === o.id;
    const canBuy = !owned && S.stones >= o.cost;

    const node = document.createElement('div');
    node.className = 'item' + ((canBuy || (owned && !worn)) ? ' can' : '');
    node.innerHTML =
      '<div class="ic">' + outfitIcon(o) + '</div>' +
      '<div class="body">' +
        '<div class="row1">' +
          '<span class="nm">' + o.name + '</span>' +
          (worn ? '<span class="ct">穿戴中</span>' : '') +
        '</div>' +
        '<div class="ds">' + o.desc + '</div>' +
      '</div>' +
      '<div class="rt">' +
        '<div class="cost' + (worn ? ' worn' : owned ? ' owned' : '') + '">' +
          (worn ? '穿戴中' : owned ? '已拥有' : fmt(o.cost)) +
        '</div>' +
      '</div>';
    node.addEventListener('click', ()=>clickOutfit(o));
    panel.appendChild(node);
  });

  const tip = document.createElement('div');
  tip.className = 'shop-tip';
  tip.textContent = '点击时装即可购买或穿戴。每收集一套时装，全局产出 +1%。';
  panel.appendChild(tip);
}

function clickOutfit(o){
  if(S.worn === o.id){
    toast('已经穿戴这套时装了');
    return;
  }
  if(S.outfits[o.id]){
    S.worn = o.id;
    updateAvatar();
    buildShopPanel();
    render();
    save();
    toast('已穿戴 ' + o.name);
    return;
  }
  if(S.stones < o.cost){
    toast('灵石不足，还差 ' + fmt(o.cost - S.stones));
    return;
  }
  S.stones -= o.cost;
  S.outfits[o.id] = true;
  S.worn = o.id;
  recompute();
  updateAvatar();
  buildShopPanel();
  render();
  save();
  toast('购买并穿戴 ' + o.name + '！全局产出 +1%');
}

/* ============================================================
   自动点击面板
   ============================================================ */
function buildAutoPanel(){
  panel.innerHTML = '';
  autoRefs = {};

  const card = document.createElement('div');
  card.className = 'auto-card';
  card.innerHTML =
    '<div class="auto-title">自动点击 <span class="auto-badge" id="auto-badge">未解锁</span></div>' +
    '<div class="auto-status off" id="auto-status">未解锁</div>' +
    '<div class="auto-desc">每 0.5 秒自动汲取一次灵气，获得当前点击值</div>';
  panel.appendChild(card);
  autoStatusEl = card.querySelector('#auto-status');
  autoBadgeEl  = card.querySelector('#auto-badge');

  AUTO_TIERS.forEach(t=>{
    const isPerm = t.dur === Infinity;
    const node = document.createElement('div');
    node.className = 'item';
    node.innerHTML =
      '<div class="ic">' + (isPerm ? '♾️' : '⏳') + '</div>' +
      '<div class="body">' +
        '<div class="row1"><span class="nm">自动点击 · ' + t.label + '</span></div>' +
        '<div class="ds">' + (isPerm ? '永久自动汲取灵气' : '持续 ' + t.label + ' 自动汲取灵气') + '</div>' +
      '</div>' +
      '<div class="rt"><div class="cost">' + fmt(t.cost) + '</div></div>';
    node.addEventListener('click', ()=>buyAuto(t));
    panel.appendChild(node);
    autoRefs[t.id] = { node: node, costEl: node.querySelector('.cost'), tier: t };
  });
}

function updateAutoPanel(){
  const now = Date.now();
  const active = S.autoPerm || (S.autoUntil && S.autoUntil > now);

  if(autoStatusEl){
    if(S.autoPerm){
      autoStatusEl.textContent = '永久生效中';
      autoStatusEl.classList.remove('off');
    }else if(S.autoUntil && S.autoUntil > now){
      autoStatusEl.textContent = '剩余 ' + fmtCountdown(S.autoUntil - now);
      autoStatusEl.classList.remove('off');
    }else{
      autoStatusEl.textContent = '未解锁';
      autoStatusEl.classList.add('off');
    }
  }

  if(autoBadgeEl){
    autoBadgeEl.textContent = active ? '运行中' : '未解锁';
    autoBadgeEl.style.color = active ? '#5eead4' : '#5f5878';
    autoBadgeEl.style.background = active ? 'rgba(94,234,212,.15)' : 'rgba(255,255,255,.05)';
  }

  for(const id in autoRefs){
    const r = autoRefs[id];
    const t = r.tier;
    let can, owned;
    if(t.dur === Infinity){
      owned = !!S.autoPerm;
      can = !owned && S.stones >= t.cost;
      r.costEl.textContent = owned ? '已解锁' : fmt(t.cost);
    }else{
      owned = !!S.autoPerm;
      can = !owned && S.stones >= t.cost;
      r.costEl.textContent = owned ? '永久已解锁' : fmt(t.cost);
    }
    r.node.classList.toggle('can', can);
    r.costEl.classList.toggle('no', !can);
  }
}

function buyAuto(t){
  const now = Date.now();

  if(S.autoPerm){
    toast('已拥有永久自动点击');
    return;
  }

  if(t.dur === Infinity){
    if(S.stones < t.cost){
      shakeNode(autoRefs[t.id]);
      return;
    }
    S.stones -= t.cost;
    S.autoPerm = true;
    toast('已解锁永久自动点击！');
  }else{
    if(S.stones < t.cost){
      shakeNode(autoRefs[t.id]);
      return;
    }
    S.stones -= t.cost;
    const base = (S.autoUntil && S.autoUntil > now) ? S.autoUntil : now;
    S.autoUntil = base + t.dur;
    toast('自动点击已延长至 ' + fmtCountdown(S.autoUntil - now));
  }

  updateAutoPanel();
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
      '<div class="reb-row"><span>时装收集加成</span><b id="reb-outfit">+0%</b></div>' +
      '<div class="reb-row"><span>本轮累计灵石</span><b id="reb-total">0</b></div>' +
      '<div class="reb-row"><span>本次可得仙缘点</span><b id="reb-gain" class="gold">+0</b></div>' +
    '</div>' +
    '<button class="reb-btn" id="reb-btn">转 世 重 修</button>' +
    '<div class="reb-note">' +
      '转世将重置灵石、洞府与已修功法，<br>' +
      '但仙缘点、自动点击权限与已购时装永久保留。<br>' +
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
  $('reb-outfit').textContent = '+' + ownedOutfitCount() + '%';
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
    buildings:{}, upgrades:{}, karma:0, rebirths:0,
    autoUntil:0, autoPerm:false,
    gender:'male', outfits:{ default:true }, worn:'default',
    lastTick:Date.now()
  };
  autoAccum = 0;
  recompute();
  document.querySelectorAll('.gbtn').forEach(b=>{
    b.classList.toggle('on', b.dataset.g === 'male');
  });
  updateAvatar();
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
  else if(t === 'shop')  buildShopPanel();
  else if(t === 'auto')  buildAutoPanel();
  else                   buildRebirthPanel();

  render();
}

document.querySelectorAll('.tab').forEach(btn=>{
  btn.addEventListener('click', ()=>switchTab(btn.dataset.tab));
});

/* ============================================================
   抖动反馈
   ============================================================ */
function shakeNode(r){
  if(!r || !r.node) return;
  r.node.animate(
    [{transform:'translateX(0)'},{transform:'translateX(-5px)'},{transform:'translateX(5px)'},{transform:'translateX(0)'}],
    {duration:220}
  );
}

/* ============================================================
   渲染
   ============================================================ */
function render(){
  $('stones').textContent = fmt(S.stones);
  $('eps').textContent = fmt(EPS);
  $('cpc').textContent = fmt(CLICK);

  tapbtn.classList.toggle('auto-on', autoActive());

  if(currentTab === 'build')      updateBuildings();
  else if(currentTab === 'up')    updateUpgrades();
  else if(currentTab === 'auto')  updateAutoPanel();
  else if(currentTab === 'reb')   updateRebirth();
  // 商店不逐帧刷新，点击时重建
}

/* ============================================================
   主循环
   ============================================================ */
function loop(now){
  requestAnimationFrame(loop);

  let dt = (now - lastFrame) / 1000;
  lastFrame = now;
  if(dt < 0) dt = 0;
  if(dt > 0.5) dt = 0.5;

  if(EPS > 0){
    const gain = EPS * dt;
    S.stones  += gain;
    S.total   += gain;
    S.allTime += gain;
  }

  if(autoActive()){
    autoAccum += dt;
    let ticks = Math.floor(autoAccum / AUTO_INTERVAL);
    if(ticks > 0){
      ticks = Math.min(ticks, 10);
      autoAccum -= ticks * AUTO_INTERVAL;
      const v = CLICK * ticks;
      S.stones  += v;
      S.total   += v;
      S.allTime += v;
      S.clicks  += ticks;
    }
  }else{
    autoAccum = 0;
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

  document.querySelectorAll('.gbtn').forEach(b=>{
    b.classList.toggle('on', b.dataset.g === S.gender);
    b.addEventListener('click', ()=>setGender(b.dataset.g));
  });
  updateAvatar();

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
