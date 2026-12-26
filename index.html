<!DOCTYPE html>
<html lang="tr"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>MY365</title><link rel="manifest" href="manifest.json"><link rel="icon" href="icon-192.png"><meta name="theme-color" content="#000000">
<style>
:root{--bg:#000;--card:#141414;--fg:#f2f2f2;--mut:#8a8a8a;--ac:#e0e0e0;--on:#000}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;transition:background-color .35s,color .35s,border-color .35s}
body{margin:0;background:var(--bg);color:var(--fg);font:15px system-ui,sans-serif;padding:12px;max-width:1100px;margin:auto}
.main{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,2fr);gap:8px;height:calc(100dvh - 24px);min-height:300px;margin-bottom:24px}.main>.card{margin:0;display:flex;flex-direction:column;gap:6px;min-height:0}
.list{display:flex;flex-direction:column;gap:5px;overflow:auto;flex:1;min-height:0}.list button{text-align:left;flex:none;min-height:44px}.list{overscroll-behavior:contain;touch-action:pan-y}.cal{display:grid;grid-template-columns:repeat(7,1fr);gap:3px;text-align:center}.cal button{padding:7px 0}.cal button:disabled{opacity:.3}.day{display:flex;gap:4px}.day input{flex:1;min-width:0;background:var(--bg);color:var(--fg);border:1px solid var(--ac);border-radius:10px;font:inherit;padding:4px}
#chart{flex:1;min-height:0;position:relative}#chart svg{position:absolute;inset:0;height:100%}
@media(max-width:600px){.main{grid-template-columns:1fr;height:auto}#chart{height:300px;flex:none}}
header{display:flex;justify-content:space-between;align-items:center}h1{font-size:22px;margin:4px 0}h3{margin:0 0 10px;font-size:15px}
button{background:var(--card);color:var(--fg);border:1px solid transparent;border-radius:10px;padding:9px 11px;font:inherit}
button.sel{background:color-mix(in srgb,var(--ac) 28%,var(--card));border-color:var(--ac)}
.card{background:var(--card);border-radius:14px;padding:12px;margin:10px 0}.card button:not(.sel):not(.hex){background:color-mix(in srgb,var(--fg) 7%,var(--card))}
.row{display:flex;gap:6px;flex-wrap:wrap;align-items:center}.mut{color:var(--mut);font-size:13px}
.grid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center}
.card button.hex{border:0;border-radius:0;clip-path:polygon(50% 0,100% 25%,100% 75%,50% 100%,0 75%,0 25%);aspect-ratio:1/1.1;padding:0;background:color-mix(in srgb,var(--fg) 12%,var(--card))}
.card button.hex.done{background:var(--ac);color:var(--on);font-weight:700}.card button.hex:disabled{opacity:.35}.card button.hex.today{box-shadow:inset 0 0 0 3px var(--ac)}
.stats{display:flex;gap:10px}.goals{width:120px;flex:none;display:flex;flex-direction:column;gap:5px}.goals button{text-align:left;font-size:13px}
svg{width:100%;height:auto;flex:1;min-width:0}svg text{fill:var(--mut);font-size:10px}
dialog{background:var(--card);color:var(--fg);border:1px solid var(--ac);border-radius:14px;width:min(320px,92vw)}dialog::backdrop{background:#0008}
.sw{width:100%;aspect-ratio:1;border-radius:50%!important;padding:0}.pal{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:12px 0}
</style></head><body>
<div id="app"></div><dialog id="dlg"></dialog><input type="file" id="file" accept=".json" hidden>
<script>
const COL=[["Siyah","#000000","#e0e0e0"],["Pembe","#24101a","#ff6fb0"],["Mavi","#0b1424","#4d96ff"],["Mor","#160f24","#a878ff"],["Turuncu","#22130a","#ff922b"],["Turkuaz","#08201f","#2ed9c3"],["Açık","#f4f4f6","#3b5bdb"],["Kırmızı","#220b0b","#ff5c5c"],["Sarı","#1f1b06","#ffd43b"],["Yeşil","#0b1d0f","#51cf66"],["Camgöbeği","#071d25","#22c7ee"],["Mercan","#23120f","#ff8a75"],["Nane","#0c1f18","#8ce9be"],["Lavanta","#181525","#c5b3ff"],["Çivit","#0e1028","#748ffc"],["Gül kurusu","#201316","#d4838f"]];
const AY=["Ocak","Şubat","Mart","Nisan","Mayıs","Haziran","Temmuz","Ağustos","Eylül","Ekim","Kasım","Aralık"];
const KEY="my365",BK="my365-backups",$=id=>document.getElementById(id);
const fresh=()=>({theme:0,goals:["🏀 Basketbol","🏋️ Spor","📚 Kitap okuma","🧠 Kendini geliştirme","🇬🇧 İngilizce"].map((n,i)=>({id:"g"+i,name:n,days:{}}))});
const valid=d=>d&&Array.isArray(d.goals)&&d.goals.length&&d.goals.every(g=>typeof g.id=="string"&&/^\w+$/.test(g.id)&&typeof g.name=="string"&&g.days&&typeof g.days=="object");
const read=k=>{try{return JSON.parse(localStorage.getItem(k))}catch(e){return null}};
const write=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){alert("Kayıt yapılamadı. Yedek indir.")}};
let S=read(KEY);if(!valid(S))S=fresh();
const todayStr=()=>new Intl.DateTimeFormat("en-CA",{timeZone:"Europe/Prague",year:"numeric",month:"2-digit",day:"2-digit"}).format(new Date());
let T=todayStr(),Y=+T.slice(0,4),M=+T.slice(5,7)-1,sel=T;
const esc=s=>s.replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const ds=(y,m,d)=>`${y}-${String(m+1).padStart(2,"0")}-${String(d).padStart(2,"0")}`;
const len=(y,m)=>new Date(y,m+1,0).getDate();
function backup(){const b=read(BK)||{};b[todayStr()]=S;Object.keys(b).sort().slice(0,-365).forEach(k=>delete b[k]);try{localStorage.setItem(BK,JSON.stringify(b))}catch(e){const k=Object.keys(b).sort();k.slice(0,Math.ceil(k.length/2)).forEach(x=>delete b[x]);try{localStorage.setItem(BK,JSON.stringify(b))}catch(_){}}}
function save(){write(KEY,S);backup();draw()}
function theme(){const[,bg,ac]=COL[S.theme]||COL[0],r=document.documentElement.style,light=S.theme==6;
r.setProperty("--bg",bg);r.setProperty("--ac",ac);r.setProperty("--card",`color-mix(in srgb,${bg} 90%,${light?"#000":"#fff"})`);r.setProperty("--fg",light?"#161616":"#f2f2f2");r.setProperty("--mut",light?"#666":"#999");r.setProperty("--on",light?"#fff":"#000");document.querySelector("meta[name=theme-color]").content=bg}
const AYL=()=>`${+sel.slice(8)} ${AY[+sel.slice(5,7)-1]} ${sel.slice(0,4)}`;
const count=(x,p)=>Object.keys(x.days).filter(k=>k.startsWith(p)).length;
function draw(){theme();const top=($("list")||{}).scrollTop||0;
$("app").innerHTML=`<div class="main"><div class="card"><div class="row" style="justify-content:space-between;flex-wrap:nowrap"><button data-act="cal">📅 ${AYL()}</button><button data-act="menu" aria-label="Ayarlar">⋮</button></div>
<div class="list" id="list">${S.goals.map(x=>`<button data-today="${x.id}" class="${x.days[sel]?"sel":""}">${x.days[sel]?"✓":"○"} ${esc(x.name)}</button>`).join("")}<button data-act="add">+ Yeni hedef</button></div></div>
<div class="card"><div class="row" style="justify-content:space-between"><button data-act="prev">‹</button><b>${AY[M]} ${Y}</b><button data-act="next">›</button></div><div id="chart"></div><div class="mut">${AYL()}: ${S.goals.filter(x=>x.days[sel]).length}/${S.goals.length} hedef tamamlandı</div></div></div>
<div class="card"><h3>Yıllık gelişim · ${Y}</h3><div id="year"></div></div>`;
$("list").scrollTop=top;chart()}
// yumuşak eğri: noktalar arasında yatay teğet, sıfırın altına taşmaz
const curve=p=>p.map((q,i)=>{if(!i)return`M${q}`;const a=p[i-1],m=(a[0]+q[0])/2;return`C${m},${a[1]} ${m},${q[1]} ${q}`}).join(" ");
const area=(p,base)=>p.length?`<path d="${curve(p)} L${p[p.length-1][0]},${base} L${p[0][0]},${base}Z" fill="var(--ac)" opacity=".18"/><path d="${curve(p)}" fill="none" stroke="var(--ac)" stroke-width="3" stroke-linecap="round"/>`:"";
function chart(){const el=$("chart"),W=el.clientWidth,H=el.clientHeight,n=len(Y,M),max=S.goals.length,step=(W-28)/(n-1),ph=H-32,base=H-22;let b="",hit="",p=[];
for(let i=0;i<=max;i+=Math.ceil(max/6))b+=`<text x="0" y="${base+3-i/max*ph}">${i}</text><line x1="18" x2="${W}" y1="${base-i/max*ph}" y2="${base-i/max*ph}" stroke="var(--mut)" opacity=".18"/>`;
for(let d=1;d<=n;d++){const k=ds(Y,M,d),x=22+(d-1)*step,y=base-S.goals.filter(g=>g.days[k]).length/max*ph;if(k<=T)p.push([x,y]);
if(d==1||d%5==0)b+=`<text x="${x}" y="${H-5}" text-anchor="middle">${d}</text>`;
hit+=`<g data-pick="${k}"><rect x="${x-step/2}" y="0" width="${step}" height="${H}" fill="transparent"/>${k==sel?`<circle cx="${x}" cy="${y}" r="6" fill="var(--ac)" stroke="var(--card)" stroke-width="2"/>`:""}</g>`}
el.innerHTML=`<svg viewBox="0 0 ${W} ${H}">${b}${area(p,base)}${hit}</svg>`;
const ye=$("year"),w=ye.clientWidth,months=AY.map((_,m)=>S.goals.reduce((t,g)=>t+count(g,ds(Y,m,1).slice(0,8)),0)),top=Math.max(...months,1);
const q=months.map((v,m)=>[18+m*(w-36)/11,130-v/top*110]).filter((_,m)=>ds(Y,m,1)<=T);
ye.innerHTML=`<svg viewBox="0 0 ${w} 152">${area(q,130)}${q.map((c,m)=>`<circle cx="${c[0]}" cy="${c[1]}" r="3" fill="var(--ac)"/><text x="${c[0]}" y="${c[1]-8}" text-anchor="middle">${months[m]}</text>`).join("")}${AY.map((a,m)=>`<text x="${18+m*(w-36)/11}" y="148" text-anchor="middle">${a.slice(0,3)}</text>`).join("")}</svg>`}
addEventListener("resize",()=>chart());
let CY,CM;
function cal(){let h=`<div class="row" style="justify-content:space-between"><button data-m="cprev">‹</button><b>${AY[CM]} ${CY}</b><button data-m="cnext">›</button></div><div class="cal" style="margin:10px 0">${["Pzt","Sal","Çar","Per","Cum","Cmt","Paz"].map(d=>`<small class="mut">${d}</small>`).join("")}${"<span></span>".repeat((new Date(CY,CM,1).getDay()+6)%7)}`;
for(let d=1;d<=len(CY,CM);d++){const k=ds(CY,CM,d);h+=`<button data-d="${k}" class="${k==sel?"sel":""}" ${k>T?"disabled":""}>${d}</button>`}
dlg.innerHTML=h+`</div><div class="row"><button data-d="${T}">Bugün</button><button data-m="close">Kapat</button></div>`;if(!dlg.open)dlg.showModal()}
const setDay=k=>{if(!k||k>todayStr())return draw();sel=k;Y=+k.slice(0,4);M=+k.slice(5,7)-1;draw()};
const toggle=(id,k)=>{if(k>todayStr())return;const d=S.goals.find(x=>x.id==id).days;d[k]?delete d[k]:d[k]=1;save()};
$("app").onclick=e=>{const t=e.target.closest("[data-today],[data-goal],[data-day],[data-pick],[data-act]");if(!t)return;const a=t.dataset;
if(a.today)toggle(a.today,sel);
else if(a.pick){if(a.pick<=T)setDay(a.pick)}
else if(a.act=="menu")menu();
else if(a.act=="cal"){CY=+sel.slice(0,4);CM=+sel.slice(5,7)-1;cal()}
else if(a.act=="prev"||a.act=="next"){M+=a.act=="next"?1:-1;if(M<0){M=11;Y--}if(M>11){M=0;Y++}draw()}
else if(a.act=="add"){const n=(prompt("Hedef adı:")||"").trim();if(n){S.goals.push({id:"g"+Date.now(),name:n,days:{}});save();$("list").scrollTop=1e4}}};
const dlg=$("dlg");
function menu(p){const close='<button data-m="close">Kapat</button>';
dlg.innerHTML=p=="goals"?`<h3>Hedefler</h3>${S.goals.map(g=>`<div class="row" style="flex-wrap:nowrap;margin:5px 0"><span style="flex:1">${esc(g.name)}</span><button data-m="ren" data-g="${g.id}" aria-label="Adlandır">✎</button><button data-m="del" data-g="${g.id}" aria-label="Sil">🗑</button></div>`).join("")}${close}`
:p=="look"?`<h3>Görünüm</h3><div class="row"><button data-m="colors">Renkler ›</button>${close}</div>`
:p=="colors"?`<h3>Renkler</h3><div class="pal">${COL.map((c,i)=>`<div style="text-align:center"><button class="sw" data-c="${i}" aria-label="${c[0]}" style="background:linear-gradient(135deg,${c[1]} 50%,${c[2]} 50%);border:2px solid ${i==S.theme?"var(--fg)":"#8886"}"></button><small>${c[0]}</small></div>`).join("")}</div>${close}`
:p=="backup"?`<h3>Yedekleme</h3><p class="mut">Uygulamayı açtığında ve her işaretlemede günlük yedek telefonda tutulur (son 365 gün).</p><div class="row"><button data-m="exp">Yedek indir</button><button data-m="imp">Dosyadan yükle</button></div><p><select id="old" style="width:100%">${Object.keys(read(BK)||{}).sort().reverse().map(k=>`<option>${esc(k)}</option>`).join("")}</select></p><div class="row"><button data-m="rest">Bu güne dön</button>${close}</div>`
:`<h3>Ayarlar <small class="mut">· sürüm 3</small></h3><div class="row"><button data-m="look">Görünüm ›</button><button data-m="goals">Hedefler ›</button><button data-m="backup">Yedekleme ›</button>${close}</div>`;
if(!dlg.open)dlg.showModal()}
dlg.onclick=e=>{const c=e.target.dataset.c,m=e.target.dataset.m;
const d0=e.target.dataset.d,g=S.goals.find(x=>x.id==e.target.dataset.g);
if(d0){dlg.close();setDay(d0)}else if(c!=null){S.theme=+c;save();menu("colors")}else if(!m)return;
else if(m=="cprev"||m=="cnext"){CM+=m=="cnext"?1:-1;if(CM<0){CM=11;CY--}if(CM>11){CM=0;CY++}cal()}
else if(m=="ren"){const n=(prompt("Yeni ad:",g.name)||"").trim();if(n){g.name=n;save();menu("goals")}}
else if(m=="del"){if(S.goals.length>1&&confirm(g.name+" ve kayıtları silinsin mi?")){S.goals=S.goals.filter(x=>x!=g);save();menu("goals")}}
else if(m=="close")dlg.close();
else if(m=="exp"){const a=document.createElement("a");a.href=URL.createObjectURL(new Blob([JSON.stringify(S)],{type:"application/json"}));a.download=`MY365-yedek-${T}.json`;a.click()}
else if(m=="imp")$("file").click();
else if(m=="rest"){const d=(read(BK)||{})[$("old").value];if(valid(d)&&confirm("Mevcut veriler bu yedekle değişsin mi?")){S=d;write(KEY,S);dlg.close();draw()}}
else menu(m)};
$("file").onchange=async e=>{try{const d=JSON.parse(await e.target.files[0].text());if(!valid(d))throw 0;if(confirm("Mevcut veriler bu yedekle değişsin mi?")){S=d;save();dlg.close()}}catch(_){alert("Geçerli bir MY365 yedeği değil.")}e.target.value=""};
const tick=()=>{const t=todayStr();if(t!=T){const follow=sel==T;T=t;backup();follow?setDay(t):draw()}};
setInterval(tick,30000);document.addEventListener("visibilitychange",tick);
backup();draw();
navigator.storage&&navigator.storage.persist&&navigator.storage.persist();
"serviceWorker"in navigator&&navigator.serviceWorker.register("sw.js").catch(()=>{});
</script></body></html>
{"name":"MY365","short_name":"MY365","start_url":"./","display":"standalone","orientation":"landscape","background_color":"#000000","theme_color":"#000000","icons":[{"src":"icon-192.png","sizes":"192x192","type":"image/png"},{"src":"icon-512.png","sizes":"512x512","type":"image/png"}]}
const C="my365-v7",F=["./","index.html","manifest.json","icon-192.png","icon-512.png"];
self.addEventListener("install",e=>e.waitUntil(caches.open(C).then(c=>c.addAll(F)).then(()=>skipWaiting())));
self.addEventListener("activate",e=>e.waitUntil(caches.keys().then(k=>Promise.all(k.filter(x=>x!=C).map(x=>caches.delete(x)))).then(()=>clients.claim())));
self.addEventListener("fetch",e=>e.respondWith(fetch(e.request).catch(()=>caches.match(e.request,{ignoreSearch:true}))));
