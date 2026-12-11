[index (5).html](https://github.com/user-attachments/files/36189244/index.5.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>MinutePulse HR</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box}
html,body{margin:0;max-width:100%;overflow-x:hidden;background:#030712;color:#f3f4f6;font-family:'Cairo','Segoe UI',Tahoma,sans-serif}
.lightning-bg{position:fixed;inset:0;z-index:-1;background:radial-gradient(circle at 20% 30%,rgba(14,116,144,.15),transparent 40%),radial-gradient(circle at 80% 70%,rgba(59,130,246,.1),transparent 50%),linear-gradient(to bottom,#030712,#0b0f19)}
#root{min-height:100vh}
.hdr{background:rgba(15,23,42,.95);border-bottom:1px solid #1e293b;padding:12px 22px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;position:sticky;top:0;z-index:50;backdrop-filter:blur(10px)}
.hdr h1{margin:0;font-size:19px;font-weight:900;background:linear-gradient(to right,#60a5fa,#22d3ee);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.hdr h1 small{font-size:12px;font-weight:400;-webkit-text-fill-color:#9ca3af}
.nav{display:flex;gap:4px;flex-wrap:wrap}.nav button{background:transparent;color:#94a3b8;padding:8px 13px;border-radius:10px;font-size:13.5px;font-weight:600}.nav button:hover,.nav button.on{background:#0891b2;color:#fff}
.sum{max-width:1400px;margin:16px auto;background:rgba(17,24,39,.6);border:1px solid #1f2937;border-radius:16px;padding:16px 22px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;width:calc(100% - 28px)}
.si{display:flex;gap:22px;flex-wrap:wrap;font-size:13.5px}.si span{color:#9ca3af}.si b{color:#38bdf8}
main{max-width:1400px;margin:0 auto;padding:0 14px 40px}
.c{background:rgba(17,24,39,.85);border:1px solid rgba(59,130,246,.2);border-radius:20px;padding:16px;margin-bottom:12px;box-shadow:0 8px 32px rgba(0,0,0,.35)}
.row{display:flex;flex-wrap:wrap;gap:8px;align-items:center}.sp{justify-content:space-between}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:14px}.f{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:8px;margin-bottom:12px}
.card{background:rgba(17,24,39,.85);border:1px solid rgba(59,130,246,.2);border-radius:20px;padding:18px;display:flex;flex-direction:column;gap:12px;box-shadow:0 8px 32px rgba(0,0,0,.4);backdrop-filter:blur(10px);transition:.3s}
.card[data-a]{cursor:pointer}.card:hover{border-color:rgba(59,130,246,.5);transform:translateY(-3px)}
.badge{padding:4px 10px;border-radius:20px;font-size:12px;font-weight:700;border:1px solid}
.ct{font-size:18px;font-weight:700;color:#67e8f9}.cs{font-size:12px;color:#9ca3af}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;text-align:center;background:rgba(3,7,18,.6);padding:12px;border-radius:12px;border:1px solid #1f2937}.stats span{display:block;font-size:11px;color:#9ca3af}.stats b{font-size:14px}
.sd{display:flex;flex-direction:column;gap:7px;font-size:14px}.sr{display:flex;justify-content:space-between;color:#9ca3af}.sr b{color:#fff}.nr{border-top:1px solid #1f2937;padding-top:8px;font-size:16px}.nr b{color:#22d3ee;font-weight:900}
.cb{display:flex;gap:6px}.cb button{flex:1;padding:8px;border-radius:10px}
input,select,button{font-family:inherit;font-size:12.5px;padding:6px 9px;border-radius:8px;border:1px solid #374151;background:#030712;color:#fff;max-width:100%;outline:none}
button{border:0;background:#1f2937;font-weight:700;cursor:pointer;color:#e5e7eb;transition:.2s}button:hover{opacity:.9}button.on{background:#0891b2;color:#fff}
.hb{padding:9px 16px!important;font-size:13.5px!important;border-radius:12px!important}
.pri{background:linear-gradient(to right,#2563eb,#06b6d4)!important;color:#fff!important;box-shadow:0 0 15px rgba(6,182,212,.3)}
.g1{background:#059669!important;color:#fff!important}.y1{background:#fbbf24!important;color:#050b16!important}.r1{background:#e11d48!important;color:#fff!important}.b1{background:#0891b2!important;color:#fff!important}.p1{background:#7c3aed!important;color:#fff!important}
.sc{overflow-x:auto}table{width:100%;border-collapse:collapse;font-size:12px}.sc table{min-width:640px}th,td{padding:6px;border-bottom:1px solid #1e293b;text-align:center;word-break:break-word}th{background:#111827}td input,td select{width:100%}
.mut{color:#9ca3af;font-size:11.5px}.k{display:grid;grid-template-columns:repeat(4,1fr);gap:4px;background:rgba(3,7,18,.6);padding:8px;border-radius:12px;text-align:center;font-size:11px}
.tag{padding:2px 8px;border-radius:99px;border:1px solid;font-size:10.5px;font-weight:800;white-space:nowrap}.s{display:flex;justify-content:space-between;font-size:12px}
.cal{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:6px}.day{cursor:pointer;border:1.5px solid #334155;border-radius:10px;padding:6px;min-height:62px;display:flex;flex-direction:column;justify-content:space-between;font-size:10px}
.ov{position:fixed;inset:0;background:rgba(0,0,0,.82);z-index:99;display:flex;align-items:center;justify-content:center;padding:12px}
.pn{background:#0b1220;border:1px solid rgba(59,130,246,.35);border-radius:20px;padding:18px;width:min(620px,100%);max-height:92vh;overflow:auto}
#toast{position:fixed;bottom:30px;left:50%;transform:translateX(-50%);padding:13px 22px;border-radius:12px;background:#0891b2;color:#fff;font-weight:700;display:none;z-index:999;max-width:90%;box-shadow:0 10px 30px rgba(0,0,0,.6);border:1px solid rgba(255,255,255,.2)}#toast.e{background:#e11d48}
@media print{.np,.lightning-bg{display:none!important}body{background:#fff!important;color:#000}.card,.c{border:1px solid #999;background:#fff;color:#000}}
</style></head>
<body><div class="lightning-bg"></div><div id="root"></div><div id="toast"></div>
<script>
(()=>{"use strict";
const d=document,K1="hr_sys_v1",K2="hr_qr_ext",KL="mp_logo_b64";
const U="https://script.google.com/macros/s/AKfycbxcBHTHUy8-6elfBwFbeuDQ8NOKS8y4MLMo5v2hMZ2qxolhN3_8cRXCugR3H8cD47Q/exec";
const AR=v=>Array.isArray(v)?v:[],OB=v=>v&&typeof v==="object"&&!Array.isArray(v)?v:{};
const num=v=>{const n=Number(v);return Number.isFinite(n)?n:0};
const pad2=n=>String(n).padStart(2,"0");
const esc=v=>String(v==null?"":v).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const uid=p=>p+Date.now().toString(36)+Math.random().toString(36).slice(2,5);
let st={},ex={};
const load=()=>{
  try{st=JSON.parse(localStorage.getItem(K1)||"{}")||{}}catch(_){st={}}
  st.emps=AR(st.emps);st.att=OB(st.att);st.leaves=AR(st.leaves);st.advs=AR(st.advs);st.dels=AR(st.dels);st.locks=AR(st.locks);st.audit=AR(st.audit);
  st.set=Object.assign({days:26,hours:8,grace:15,lateMode:"fixed",lateFixed:200,lateMult:1,earlyMult:1,ot:1,offDays:"5",holidays:"",hubName:"المحطة الرئيسية",paidLeaveDays:true,enforceGeo:false,pin:"",scanReq:true,qrToken:""},st.set||{});if(!st.set.qrToken)st.set.qrToken=Math.random().toString(36).slice(2,8)+Math.random().toString(36).slice(2,8);
  let r={};try{r=JSON.parse(localStorage.getItem(K2)||"{}")||{}}catch(_){}
  ex=Object.assign({geo:{lat:"",lng:"",radius:150},logs:[],url:U,lastSync:""},r);ex.geo=Object.assign({lat:"",lng:"",radius:150},ex.geo||{});ex.logs=AR(ex.logs);
};
load();
const toast=(m,e)=>{const t=d.getElementById("toast");t.textContent=m;t.className=e?"e":"";t.style.display="block";clearTimeout(t._t);t._t=setTimeout(()=>t.style.display="none",3200)};
const save=()=>{try{localStorage.setItem(K1,JSON.stringify(st));localStorage.setItem(K2,JSON.stringify(ex))}catch(_){toast("مساحة التخزين ممتلئة! صدّر نسخة احتياطية",1)}};
const log=t=>{st.audit.unshift({t:new Date().toISOString(),w:t});st.audit=st.audit.slice(0,200)};
const touch=o=>{o.updatedAt=Date.now();return o};
const td=()=>{const n=new Date();return `${n.getFullYear()}-${pad2(n.getMonth()+1)}-${pad2(n.getDate())}`};
const nowHM=()=>{const n=new Date();return `${pad2(n.getHours())}:${pad2(n.getMinutes())}`};
const E=()=>st.emps.filter(e=>e.active!==false);
const monthBounds=m=>{const p=(m||td().slice(0,7)).split("-").map(Number),y=p[0],mo=p[1],l=new Date(y,mo,0).getDate();return{start:`${y}-${pad2(mo)}-01`,end:`${y}-${pad2(mo)}-${pad2(l)}`,n:l}};
const shiftDay=(ds,k,m)=>{const b=monthBounds(m),o=new Date(ds+"T12:00:00");o.setDate(o.getDate()+k);const r=`${o.getFullYear()}-${pad2(o.getMonth()+1)}-${pad2(o.getDate())}`;return r<b.start?b.start:r>b.end?b.end:r};
const smartMonth=()=>{const n=td().slice(0,7);if(Object.keys(st.att).some(k=>k.startsWith(n+"-")))return n;const ms=Object.keys(st.att).map(k=>k.slice(0,7)).sort();return ms.length?ms[ms.length-1]:n};
const isOff=ds=>{const w=String(new Date(ds+"T12:00:00").getDay()),l=x=>String(x||"").split(",").map(s=>s.trim());return l(st.set.offDays).includes(w)||l(st.set.holidays).includes(ds)};
const locked=ds=>st.locks.includes(String(ds).slice(0,7));
const guard=ds=>{if(locked(ds)){toast("الشهر "+String(ds).slice(0,7)+" مقفول",1);return false}return true};
const t2m=v=>{if(!v||typeof v!=="string"||!v.includes(":"))return null;const p=v.split(":"),h=+p[0],m=+p[1];return isNaN(h)||isNaN(m)?null:h*60+m};
const calcMin=(e,inV,outV)=>{let late=0,early=0,ot=0;const si=t2m(e.in||"09:00");let so=t2m(e.out||"17:00");if(so<si)so+=1440;
  if(t2m(inV)!==null){const df=t2m(inV)-si;if(df>num(st.set.grace))late=df}
  if(t2m(outV)!==null){let o=t2m(outV);if(o<si)o+=1440;if(o>so)ot=o-so;else early=so-o}
  return{late,early,ot}};
const recalc=(e,r)=>{if(r.s==="p"){const c=calcMin(e,r.in,r.out);r.late=r.in?c.late:0;r.early=r.out?c.early:0;r.ot=r.out?c.ot:0}else{r.late=0;r.early=0;r.ot=0}};
const setAtt=(ds,id,patch,doRecalc)=>{if(!guard(ds))return false;st.att[ds]=st.att[ds]||{};
  const r=Object.assign({s:"",in:"",out:"",late:0,early:0,ot:0,adj:0,auto:false},st.att[ds][id],patch);
  const e=st.emps.find(x=>x.id===id);if(doRecalc&&e)recalc(e,r);st.att[ds][id]=touch(r);return true};
const advFor=(id,m)=>st.advs.filter(x=>x.empId===id&&(x.month||"")===m).reduce((s,x)=>s+num(x.amount??x.amt),0);
const payOne=(e,m)=>{const S=st.set,days=Math.max(1,num(S.days)||26),hrs=Math.max(1,num(S.hours)||8),base=num(e.salary??e.sal),dayR=base/days,minR=dayR/(hrs*60);
  let p=0,lvD=0,pl=0,a=0,lm=0,ld=0,em=0,om=0,adj=0;
  for(const dt in st.att){if(!dt.startsWith(m+"-"))continue;const r=(st.att[dt]||{})[e.id];if(!r)continue;
    if(r.s==="p")p++;else if(r.s==="l"){lvD++;if(r.leaveType!=="unpaid"&&S.paidLeaveDays!==false)pl++}else if(r.s==="a")a++;
    lm+=num(r.late);if(num(r.late)>0)ld++;em+=num(r.early);om+=num(r.ot);adj+=num(r.adj)}
  const adv=advFor(e.id,m),earnedDays=Math.min(p+pl,days)*dayR;
  const lD=S.lateMode==="fixed"?ld*num(S.lateFixed):lm*minR*(num(S.lateMult)||1),eD=em*minR*(num(S.earlyMult)||1),oP=om*minR*(num(S.ot)||1);
  return{base,dayR,p,pl,lvD,a,lm,ld,em,om,earnedDays,lD,eD,oP,adv,adj,net:earnedDays+oP+adj-lD-eD-adv}};
const smartTag=r=>{
  if(r.a>=3)return{t:"غياب متابعة",c:"#fb7185",al:1};
  if(r.adv>0&&r.base>0&&r.adv>=r.base*.4)return{t:"سلفة مرتفعة",c:"#fbbf24",al:1};
  if(r.ld>=3||r.lm>=120)return{t:"تأخير مرتفع",c:"#fbbf24",al:1};
  if(r.om>=180)return{t:"إضافي عالي",c:"#34d399",al:0};
  return{t:"منتظم",c:"#38bdf8",al:0}};
const missingDays=m=>{const t=td();if(!t.startsWith(m+"-"))return[];const n=+t.slice(8,10),res=[];
  for(let i=1;i<n;i++){const k=`${m}-${pad2(i)}`;if(isOff(k))continue;const dm=st.att[k]||{};if(E().length&&!E().some(e=>dm[e.id]&&dm[e.id].s))res.push(k)}return res};
const report=(e,m)=>{const b=monthBounds(m),r=payOne(e,m);
  return `تقفيل ${e.name} (${b.start} إلى ${b.end})\n• أجر اليوم: ${r.dayR.toFixed(2)}\n• حضور: ${r.p} | إجازة: ${r.lvD} | غياب: ${r.a}\n• مستحق الأيام: ${r.earnedDays.toFixed(2)}\n• أيام تأخير: ${r.ld} (-${r.lD.toFixed(2)})\n• خروج مبكر: ${r.em}د (-${r.eD.toFixed(2)})\n• إضافي: ${r.om}د (+${r.oP.toFixed(2)})\n• تسويات: ${r.adj.toFixed(2)}\n• السلف: ${r.adv.toFixed(2)}\n• الصافي: ${r.net.toFixed(2)}`};
const copyTxt=async t=>{try{await navigator.clipboard.writeText(t);toast("تم نسخ التقرير")}catch(_){prompt("انسخ التقرير:",t)}};
const dist=(a,b,c,e)=>{const R=6371000,r=x=>x*Math.PI/180,h=Math.sin(r(c-a)/2)**2+Math.cos(r(a))*Math.cos(r(c))*Math.sin(r(e-b)/2)**2;return 2*R*Math.asin(Math.sqrt(h))};
const geoOk=cb=>{const g=ex.geo;if(!st.set.enforceGeo||g.lat===""||g.lng==="")return cb(null);if(!navigator.geolocation)return toast("المتصفح لا يدعم اللوكيشن",1);toast("جاري تحديد الموقع...");
  navigator.geolocation.getCurrentPosition(p=>{const D=dist(+g.lat,+g.lng,p.coords.latitude,p.coords.longitude);if(D>num(g.radius))return toast(`خارج نطاق الفرع (${Math.round(D)} م)`,1);cb({d:Math.round(D)})},()=>toast("تعذر تحديد الموقع",1),{enableHighAccuracy:true,timeout:15000,maximumAge:0})};
const sha=async s=>{try{const b=await crypto.subtle.digest("SHA-256",new TextEncoder().encode("mp:"+s));return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,"0")).join("")}catch(_){return btoa(unescape(encodeURIComponent("mp:"+s)))}};

/* ---------- Sync (محلي أولاً، الشيت نسخة احتياطية) ---------- */
const mergeList=(loc,rem)=>{const m=new Map(loc.map(x=>[x.id,x]));AR(rem).forEach(x=>{if(!x||!x.id||st.dels.includes(x.id))return;const o=m.get(x.id);if(!o||num(x.updatedAt)>num(o.updatedAt))m.set(x.id,x)});return[...m.values()]};
const mergeRemote=r=>{st.emps=mergeList(st.emps,r.emps);st.leaves=mergeList(st.leaves,r.leaves);st.advs=mergeList(st.advs,r.advs);
  const ids=new Set(st.emps.map(e=>e.id)),ra=OB(r.att);
  Object.keys(ra).forEach(dt=>{const rd=OB(ra[dt]);Object.keys(rd).forEach(id=>{if(!ids.has(id)||st.dels.includes(dt+"|"+id))return;st.att[dt]=st.att[dt]||{};const o=st.att[dt][id];if(!o||num(rd[id].updatedAt)>num(o.updatedAt))st.att[dt][id]=rd[id]})})};
let syncing=false,pend=false,syncMsg="";
const sig=()=>JSON.stringify([st.emps,st.att,st.leaves,st.advs]);
const syncSheet=async silent=>{save();const url=(ex.url||"").trim();if(!url){if(!silent)toast("ضع رابط Web App في الإعدادات",1);return}
  if(syncing){pend=true;return}syncing=true;if(!silent){syncMsg="جاري المزامنة...";draw()}
  const before=sig();
  try{const res=await fetch(url,{method:"POST",headers:{"Content-Type":"text/plain;charset=utf-8"},body:JSON.stringify({action:"sync",payload:{emps:st.emps,att:st.att,leaves:st.leaves,advs:st.advs,set:Object.assign({},st.set,{pin:"",qrToken:""}),period:monthBounds(curM)}})});
    let data=null;try{data=JSON.parse(await res.text())}catch(_){}
    if(data&&data.ok&&data.data)mergeRemote(data.data);
    ex.lastSync=new Date().toLocaleString("ar-EG");save();syncMsg=`تمت المزامنة (${ex.lastSync})`}
  catch(err){if(!silent)syncMsg="تعذر الاتصال بالشيت: "+(err&&err.message||"خطأ شبكة")}
  finally{syncing=false}
  if(pend){pend=false;syncSheet(true)}
  if(!silent||sig()!==before)draw()};
const commit=()=>{save();draw();syncSheet(true)};

const PK="hr_photos";let photos={};try{photos=JSON.parse(localStorage.getItem(PK)||"{}")||{}}catch(_){photos={}}
const savePhoto=(k,img)=>{photos[k]=img;let ks=Object.keys(photos);while(ks.length>150)delete photos[ks.shift()];
  for(let i=0;i<4;i++){try{localStorage.setItem(PK,JSON.stringify(photos));return}catch(_){ks=Object.keys(photos);ks.slice(0,Math.ceil(ks.length/2)).forEach(x=>delete photos[x])}}};
const selfie=cb=>{if(!st.set.selfie)return cb(null);
  if(!navigator.mediaDevices||!navigator.mediaDevices.getUserMedia)return toast("الكاميرا غير مدعومة (لازم رابط HTTPS)",1);
  navigator.mediaDevices.getUserMedia({video:{facingMode:"user"},audio:false}).then(stream=>{
    const ov=d.createElement("div");ov.style.cssText="position:fixed;inset:0;background:rgba(0,0,0,.88);z-index:99;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px";
    ov.innerHTML='<video autoplay playsinline muted style="max-width:92vw;max-height:65vh;border-radius:14px"></video><div class="row"><button class="g1" id="shot">التقاط الصورة</button><button class="r1" id="cnl">إلغاء</button></div>';
    d.body.appendChild(ov);const v=ov.querySelector("video");v.srcObject=stream;
    const close=()=>{stream.getTracks().forEach(t=>t.stop());ov.remove()};
    ov.querySelector("#cnl").onclick=close;
    ov.querySelector("#shot").onclick=()=>{const c=d.createElement("canvas"),k=320/(v.videoWidth||320);c.width=320;c.height=Math.round((v.videoHeight||240)*k);c.getContext("2d").drawImage(v,0,0,c.width,c.height);const img=c.toDataURL("image/jpeg",.6);close();cb(img)}
  }).catch(()=>toast("تعذر فتح الكاميرا — اسمح للموقع باستخدام الكاميرا",1))};
const showImgs=keys=>{const ks=keys.filter(k=>photos[k]);if(!ks.length)return toast("لا توجد صورة لهذا التسجيل",1);
  const ov=d.createElement("div");ov.style.cssText="position:fixed;inset:0;background:rgba(0,0,0,.88);z-index:99;display:flex;flex-wrap:wrap;align-items:center;justify-content:center;gap:12px;padding:12px";
  ov.innerHTML=ks.map(k=>`<div style="text-align:center"><img src="${photos[k]}" style="max-width:80vw;width:300px;border-radius:14px"><div class="mut">${esc(k.split("|")[2]==="out"?"انصراف":"حضور")} ${esc(k.split("|")[0])}</div></div>`).join("");
  ov.onclick=()=>ov.remove();d.body.appendChild(ov)};
const loadScript=src=>new Promise((res,rej)=>{const x=d.createElement("script");x.src=src;x.onload=res;x.onerror=rej;d.head.appendChild(x)});
const forceGeo=cb=>{if(!navigator.geolocation)return toast("المتصفح لا يدعم اللوكيشن",1);toast("جاري فتح اللوكيشن...");
  navigator.geolocation.getCurrentPosition(p=>{const g=ex.geo;let D=null;if(g.lat!==""&&g.lng!==""){D=Math.round(dist(+g.lat,+g.lng,p.coords.latitude,p.coords.longitude));if(D>num(g.radius))return toast(`خارج نطاق الفرع (${D} م)`,1)}cb({d:D,lat:p.coords.latitude,lng:p.coords.longitude})},()=>toast("لازم تسمح باللوكيشن علشان التسجيل يتم",1),{enableHighAccuracy:true,timeout:15000,maximumAge:0})};
const scan=cb=>{const ov=d.createElement("div");ov.className="ov";ov.style.flexDirection="column";ov.style.gap="12px";
  ov.innerHTML='<div style="font-weight:800;font-size:16px">امسح QR الفرع للمتابعة</div><video autoplay playsinline muted style="max-width:92vw;max-height:50vh;border-radius:14px"></video><div class="mut" id="scs">وجّه الكاميرا على كود الفرع...</div><div class="row" id="scm" style="display:none"><input id="scin" placeholder="اكتب كود الفرع"><button class="g1" id="scok">تأكيد</button></div><button class="r1" id="scx">إلغاء</button>';
  d.body.appendChild(ov);let stream,stop=false,timer;
  const close=()=>{stop=true;clearInterval(timer);stream&&stream.getTracks().forEach(t=>t.stop());ov.remove()};
  const done=code=>{if(stop)return;close();cb(code)};
  ov.querySelector("#scx").onclick=close;
  const manual=m=>{ov.querySelector("#scs").textContent=m;ov.querySelector("#scm").style.display="flex";ov.querySelector("#scok").onclick=()=>done(ov.querySelector("#scin").value.trim())};
  if(!navigator.mediaDevices||!navigator.mediaDevices.getUserMedia)return manual("الكاميرا غير متاحة — اكتب كود الفرع");
  navigator.mediaDevices.getUserMedia({video:{facingMode:{ideal:"environment"}},audio:false}).then(async sm=>{stream=sm;const v=ov.querySelector("video");v.srcObject=sm;
    let det=null;if(window.BarcodeDetector){try{det=new BarcodeDetector({formats:["qr_code"]})}catch(_){}}
    if(!det){try{await loadScript("https://cdnjs.cloudflare.com/ajax/libs/jsQR/1.4.0/jsQR.min.js")}catch(_){return manual("تعذر تحميل القارئ — اكتب كود الفرع")}}
    const cv=d.createElement("canvas"),cx=cv.getContext("2d",{willReadFrequently:true});
    timer=setInterval(async()=>{if(stop||!v.videoWidth)return;try{
      if(det){const r=await det.detect(v);if(r.length)done(r[0].rawValue)}
      else{cv.width=v.videoWidth;cv.height=v.videoHeight;cx.drawImage(v,0,0);const im=cx.getImageData(0,0,cv.width,cv.height),q=window.jsQR&&jsQR(im.data,im.width,im.height);if(q&&q.data)done(q.data)}}catch(_){}},300)
  }).catch(()=>manual("تعذر فتح الكاميرا — اكتب كود الفرع"))};
const gate=cb=>{if(!st.set.scanReq)return geoOk(cb);scan(code=>{const t=st.set.qrToken;if(code!==t&&code!=="MP:"+t)return toast("QR غير صحيح — امسح كود الفرع الصحيح",1);forceGeo(cb)})};
const showDetail=id=>{const e=st.emps.find(x=>x.id===id);if(!e)return;const m=curM,r=payOne(e,m),tg=smartTag(r);
  const recs=Object.keys(st.att).filter(k=>k.startsWith(m+"-")&&st.att[k][id]&&st.att[k][id].s).sort().reverse();
  const ad=st.advs.filter(x=>x.empId===id&&x.month===m);
  const row=(l,v,c)=>`<div class="sr"><span>${l}</span><b ${c?`style="color:${c}"`:""}>${v}</b></div>`;
  const stl={p:"حضور",a:"غياب",l:"إجازة"},ph=(k,mode)=>photos[k+"|"+id+"|"+mode]?`<img src="${photos[k+"|"+id+"|"+mode]}" data-a="showph" data-i="${esc(k+"|"+id+"|"+mode)}" style="width:30px;height:30px;object-fit:cover;border-radius:6px;cursor:pointer">`:"";
  const ov=d.createElement("div");ov.className="ov";
  ov.innerHTML=`<div class="pn"><div class="row sp"><div><div class="ct">${esc(e.name)}</div><div class="cs">${esc(e.job||"-")} • ${esc(e.in||"09:00")}-${esc(e.out||"17:00")}${e.phone?" • "+esc(e.phone):""} • شهر ${m}</div></div><div class="row"><span class="badge" style="color:${tg.c};border-color:${tg.c}66">${tg.t}</span><button class="r1" data-x="1">✕</button></div></div>
  <div class="stats" style="margin:12px 0 8px"><div><span>حضور</span><b style="color:#4ade80">${r.p}</b></div><div><span>غياب</span><b style="color:#f87171">${r.a}</b></div><div><span>إجازة</span><b style="color:#38bdf8">${r.lvD}</b></div><div><span>أيام تأخير</span><b style="color:#facc15">${r.ld}</b></div></div>
  <div class="stats" style="margin-bottom:12px"><div><span>دقائق تأخير</span><b>${r.lm}</b></div><div><span>خروج مبكر</span><b>${r.em}</b></div><div><span>إضافي (د)</span><b style="color:#4ade80">${r.om}</b></div><div><span>تسويات</span><b>${r.adj.toFixed(0)}</b></div></div>
  <div class="sd">${row("الراتب الأساسي",r.base.toFixed(2))}${row("أجر اليوم",r.dayR.toFixed(2))}${row(`مستحق الأيام (${r.p+r.pl})`,r.earnedDays.toFixed(2),"#38bdf8")}${row("خصم التأخير","-"+r.lD.toFixed(2),"#f87171")}${row("خصم الخروج المبكر","-"+r.eD.toFixed(2),"#f87171")}${row("أجر الإضافي","+"+r.oP.toFixed(2),"#4ade80")}${row("السلف","-"+r.adv.toFixed(2),"#f87171")}<div class="sr nr"><span>الصافي</span><b>${r.net.toFixed(2)}</b></div></div>
  <h4 style="margin:14px 0 6px">سلف الشهر</h4>${ad.length?ad.map(x=>`<div class="sr"><span>${esc(x.note||"سلفة")}</span><b style="color:#f87171">${num(x.amount??x.amt).toFixed(2)}</b></div>`).join(""):'<div class="mut">لا توجد سلف</div>'}
  <h4 style="margin:14px 0 6px">سجل الحضور</h4><div class="sc"><table style="min-width:480px"><tr><th>اليوم<th>الحالة<th>دخول<th>خروج<th>تأخير/مبكر/إضافي<th>صور</tr>${recs.map(k=>{const q=st.att[k][id];return `<tr><td>${k.slice(8)}<td>${stl[q.s]||""}<td>${esc(q.in||"--")}<td>${esc(q.out||"--")}<td>${num(q.late)}/${num(q.early)}/${num(q.ot)}<td>${ph(k,"in")}${ph(k,"out")}</tr>`}).join("")||'<tr><td colspan="6">لا توجد سجلات'}</table></div>
  <div class="row" style="margin-top:14px">${B("pin",id,"تسجيل حضور","g1")}${B("pout",id,"تسجيل انصراف","y1")}${B("cp",id,"نسخ التقرير","b1")}${B("wa",id,"واتساب","g1")}${B("slip",id,"قسيمة","p1")}${B("openCal",id,"الكالندر")}</div></div>`;
  ov.onclick=ev=>{if(ev.target===ov||ev.target.closest("[data-x]"))return ov.remove();const b=ev.target.closest("[data-a]");if(b&&A[b.dataset.a]){ov.remove();A[b.dataset.a](b.dataset.i)}};
  d.body.appendChild(ov)};
const geoStatus=()=>`📍 ${st.set.enforceGeo&&ex.geo.lat!==""?`الموقع مفعّل (نطاق ${num(ex.geo.radius)||150} م)`:"الموقع غير مفعّل — فعّله من الإعدادات"} • 📷 ${st.set.selfie?"الصورة مطلوبة":"الصورة غير مفعّلة"} • 🔳 QR: ${st.set.scanReq?"إجباري":"غير مفعّل"}`;
/* ---------- State ---------- */
const root=d.getElementById("root");
let cur="cards",curM=smartMonth(),attDt=td(),calEmp=(E()[0]||{}).id||"",srchQ="",onlyAlert=false;
const tabs=[["cards","البطاقات"],["sup","المتابعة اليوم"],["qr","🔳 QR واللوكيشن"],["cal","الكالندر"],["att","الحضور"],["adv","السلف"],["lv","الإجازات"],["emp","الموظفين"],["set","الإعدادات"],["aud","السجل"]];
const fLogo=d.createElement("input");fLogo.type="file";fLogo.accept="image/*";fLogo.style.display="none";d.body.appendChild(fLogo);
fLogo.onchange=()=>{const f=fLogo.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{try{localStorage.setItem(KL,r.result)}catch(_){toast("الصورة كبيرة",1)}draw()};r.readAsDataURL(f)};
const fRest=d.createElement("input");fRest.type="file";fRest.accept=".json";fRest.style.display="none";d.body.appendChild(fRest);
fRest.onchange=()=>{const f=fRest.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{try{const o=JSON.parse(r.result);if(!o.st||!Array.isArray(o.st.emps))throw 0;if(!confirm("استبدال كل البيانات الحالية بالنسخة الاحتياطية؟"))return;localStorage.setItem(K1,JSON.stringify(o.st));load();commit();toast("تم الاسترجاع")}catch(_){toast("ملف غير صالح",1)}};r.readAsText(f);fRest.value=""};
const logoHtml=()=>{const s=localStorage.getItem(KL);return s?`<img src="${s}" alt="" style="width:44px;height:44px;object-fit:cover;border-radius:12px;border:1.5px solid rgba(251,191,36,.7)">`:`<div style="width:44px;height:44px;border-radius:12px;background:linear-gradient(135deg,#0ea5e9,#6366f1);display:grid;place-items:center;font-weight:900">MP</div>`};
const dl=(name,txt,type)=>{const a=d.createElement("a");a.href=URL.createObjectURL(new Blob([txt],{type}));a.download=name;d.body.appendChild(a);a.click();d.body.removeChild(a);setTimeout(()=>URL.revokeObjectURL(a.href),1000)};
const csvq=v=>{v=String(v);if(/^[=+\-@]/.test(v))v="'"+v;return `"${v.replace(/"/g,'""')}"`};
const exportCsv=m=>{const h=["الاسم","الحالة","الوظيفة","أجر اليوم","حضور","إجازة","غياب","مستحق الأيام","أيام تأخير","دقائق تأخير","خروج مبكر(د)","إضافي(د)","خصم تأخير","خصم مبكر","أجر إضافي","تسويات","السلف","الصافي"];
  const rows=E().map(e=>{const r=payOne(e,m);return[csvq(e.name),csvq(smartTag(r).t),csvq(e.job||""),r.dayR.toFixed(2),r.p,r.lvD,r.a,r.earnedDays.toFixed(2),r.ld,r.lm,r.em,r.om,r.lD.toFixed(2),r.eD.toFixed(2),r.oP.toFixed(2),r.adj.toFixed(2),r.adv.toFixed(2),r.net.toFixed(2)].join(",")});
  dl(`payroll_${m}.csv`,"\uFEFF"+h.join(",")+"\n"+rows.join("\n"),"text/csv;charset=utf-8")};
const slip=e=>{const m=curM,r=payOne(e,m),w=window.open("","_blank");if(!w)return toast("اسمح بالنوافذ المنبثقة",1);
  const rows=[["أجر اليوم",r.dayR.toFixed(2)],["أيام الحضور / الإجازة المدفوعة",`${r.p} / ${r.lvD}`],["مستحق الأيام",r.earnedDays.toFixed(2)],["أجر إضافي",r.oP.toFixed(2)],["تسويات",r.adj.toFixed(2)],["خصم تأخير",r.lD.toFixed(2)],["خصم خروج مبكر",r.eD.toFixed(2)],["سلف",r.adv.toFixed(2)],["الصافي",r.net.toFixed(2)]];
  w.document.write(`<html dir="rtl" lang="ar"><meta charset="utf-8"><title>قسيمة ${esc(e.name)}</title><body style="font-family:Tahoma;max-width:520px;margin:20px auto"><h2>${esc(st.set.hubName)} — قسيمة مرتب ${m}</h2><h3>${esc(e.name)} (${esc(e.job||"")})</h3><table border="1" cellpadding="7" style="width:100%;border-collapse:collapse">${rows.map(x=>`<tr><td>${x[0]}</td><td><b>${x[1]}</b></td></tr>`).join("")}</table><p style="margin-top:40px">توقيع الموظف: ____________</p><script>print()<\/script></body></html>`);w.document.close()};
const waLink=(e,m)=>{let p=String(e.phone||"").replace(/\D/g,"");if(!p)return toast("أضف رقم الموبايل للموظف أولاً",1);if(p.startsWith("0"))p="2"+p;window.open(`https://wa.me/${p}?text=${encodeURIComponent(report(e,m))}`,"_blank")};

/* ---------- Views ---------- */
const inp=(id,v="",x="")=>`<input id="${id}" value="${esc(v)}" ${x}>`;
const empOpts=(sel)=>E().map(e=>`<option value="${esc(e.id)}" ${sel===e.id?"selected":""}>${esc(e.name)}</option>`).join("");
const B=(a,i,l,c="",x="")=>`<button data-a="${a}" ${i!==""&&i!=null?`data-i="${esc(i)}"`:""} class="${c}" ${x}>${l}</button>`;
const empty=t=>`<p class="mut">${t}</p>`;

const vCards=(m)=>{
  const list=E().filter(e=>{const q=srchQ.trim().toLowerCase();return(!q||(e.name||"").toLowerCase().includes(q)||(e.job||"").toLowerCase().includes(q))&&(!onlyAlert||smartTag(payOne(e,m)).al)});
  return `<div class="row sp np" style="margin-bottom:18px"><div class="row"><input type="month" id="mInp" value="${m}" style="padding:8px 12px;border-radius:12px">${B("smartM","","الشهر الحالي الذكي","pri hb")}${B("alertF","",onlyAlert?"عرض الكل":"الاستثناءات فقط","hb")}</div><input id="srchInp" value="${esc(srchQ)}" placeholder="البحث بالاسم أو الوظيفة..." style="width:280px;max-width:100%;padding:10px 15px;border-radius:12px;font-size:13px"></div>
  <div class="grid" style="grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:20px">${list.map(e=>{const r=payOne(e,m),tg=smartTag(r);return `<div class="card" data-a="detail" data-i="${esc(e.id)}" style="border-color:${tg.al?tg.c+"88":"rgba(59,130,246,.2)"}">
   <div class="row sp"><span class="badge" style="color:${tg.c};border-color:${tg.c}55;background:${tg.c}1a">${tg.t}</span>${B("detail",e.id,"إجراءات","","style=\"padding:3px 10px;font-size:11px;border:1px solid #374151\"")}</div>
   <div><div class="ct">${esc(e.name)}</div><div class="cs">${esc(e.job||"-")} • ${esc(e.in||"09:00")}-${esc(e.out||"17:00")}</div></div>
   <div class="stats"><div><span>حضور</span><b>${r.p}</b></div><div><span>غياب</span><b style="color:#f87171">${r.a}</b></div><div><span>تأخير</span><b style="color:#facc15">${r.lm}د</b></div><div><span>إضافي</span><b style="color:#4ade80">${r.om}د</b></div></div>
   <div class="sd"><div class="sr"><span>يومي:</span><b>${r.dayR.toFixed(0)}</b></div><div class="sr"><span>أيام (${r.p+r.pl}):</span><b>${r.earnedDays.toFixed(0)}</b></div><div class="sr"><span>خصومات:</span><b style="color:#f87171">${(r.lD+r.eD).toFixed(2)}</b></div><div class="sr"><span>سلف:</span><b style="color:#f87171">${r.adv.toFixed(2)}</b></div><div class="sr nr"><span>صافي:</span><b>${r.net.toFixed(2)}</b></div></div>
   <input type="number" data-qamt="${esc(e.id)}" placeholder="سلفة فورية..." style="width:100%;padding:8px 12px;border-radius:10px">
   <div class="cb">${B("qadv",e.id,"+ سلفة","g1")}${B("openCal",e.id,"الكالندر","")}${B("cp",e.id,"نسخ","b1")}</div></div>`}).join("")||empty('لا توجد بطاقات — أضف موظفين من تبويب "الموظفين"')}</div>`};

let qrTest="";
const vQR=()=>{const S=st.set,g=ex.geo,ok=g.lat!==""&&g.lng!=="",q=(id,l,v,t="text")=>`<div><label class="mut" style="display:block;margin-bottom:4px">${l}</label><input id="${id}" type="${t}" ${t==="number"?'step="any"':""} value="${esc(v)}" style="width:100%"></div>`,ck=(id,on,l)=>`<label class="mut" style="display:block;margin:6px 0"><input type="checkbox" id="${id}" ${on?"checked":""} style="width:auto"> ${l}</label>`;
  return `<h3 style="margin:0 0 6px;font-size:16px">🔳 اسكان QR الفرع + اللوكيشن</h3><div class="mut" style="margin-bottom:12px">المشرف لازم يمسح QR الفرع قبل أي تسجيل، وبعدها بيتفتح اللوكيشن تلقائياً ويتحقق إنه جوه نطاق الفرع.</div>
  <div class="stats" style="grid-template-columns:repeat(3,1fr);margin-bottom:14px"><div><span>الاسكان الإجباري</span><b style="color:${S.scanReq!==false?"#4ade80":"#f87171"}">${S.scanReq!==false?"مفعّل":"موقوف"}</b></div><div><span>موقع الفرع</span><b style="color:${ok?"#4ade80":"#f87171"}">${ok?"محدد":"غير محدد!"}</b></div><div><span>النطاق</span><b>${num(g.radius)||150} م</b></div></div>
  ${ok?"":'<div class="mut" style="color:#fbbf24;margin-bottom:10px">⚠️ لسه محددتش موقع الفرع: وانت واقف في المحل اضغط "التقاط موقعي الحالي" ثم احفظ.</div>'}
  <div class="f">${q("qTok","كود QR الفرع",S.qrToken)}${q("qLat","Lat الفرع",g.lat)}${q("qLng","Lng الفرع",g.lng)}${q("qRad","النطاق (متر)",num(g.radius)||150,"number")}</div>
  ${ck("qScan",S.scanReq!==false,"اسكان QR إجباري قبل أي تسجيل (بيفتح اللوكيشن تلقائياً)")}${ck("qGeo",!!S.enforceGeo,"اشتراط التواجد في نطاق الفرع (للتسجيل بدون اسكان)")}${ck("qSelfie",!!S.selfie,"اشتراط صورة (سيلفي) عند التسجيل")}
  <div class="row" style="margin-top:12px">${B("getLoc2","","📍 التقاط موقعي الحالي","p1 hb")}${B("showQR","","عرض / طباعة QR الفرع","y1 hb")}${B("newTok","","كود جديد","r1 hb")}${B("saveQR","","حفظ","g1 hb")}</div>
  <div class="c" style="margin-top:14px;background:#0a1224"><b>تجربة الاسكان</b><div class="mut" style="margin:4px 0 8px">اضغط وامسح QR الفرع، وهيفتح اللوكيشن ويعرض لك النتيجة من غير ما يسجل حضور.</div>${B("testScan","","🔳 جرّب الاسكان واللوكيشن","pri hb")}<div style="margin-top:10px;font-size:13px">${esc(qrTest)}</div></div>`};
const vSup=(m)=>{const t=td();let pres=0,pend=0,abs=0,lvs=0;
  E().forEach(e=>{const r=(st.att[t]||{})[e.id];if(!r||!r.s)pend++;else if(r.s==="p")pres++;else if(r.s==="l")lvs++;else abs++});
  return `<div class="row sp" style="margin-bottom:12px"><h3 style="margin:0;font-size:15px">متابعة اليوم (${t})${isOff(t)?" — إجازة":""}</h3><div class="mut">${geoStatus()} ${B("go","qr","إعداد QR/الموقع","b1")}</div><div class="row" style="font-size:12px"><span>حاضر: <b style="color:#34d399">${pres}</b></span><span>لم يسجل: <b style="color:#fbbf24">${pend}</b></span><span>غياب/إجازة: <b style="color:#fb7185">${abs} / ${lvs}</b></span></div></div>
  <div class="grid" style="margin-bottom:16px">${E().map(e=>{const rec=(st.att[t]||{})[e.id]||{},p=payOne(e,m),col=rec.s==="p"?"#34d399":rec.s==="l"?"#38bdf8":rec.s==="a"?"#fb7185":"#fbbf24",tx=rec.s==="p"?"حاضر":rec.s==="l"?"إجازة":rec.s==="a"?"غياب":"لم يسجل";
   return `<div class="card" style="border-color:${col}"><div class="row sp"><div><b>${esc(e.name)}</b><div class="mut">${esc(e.job||"")} • ${esc(e.in||"09:00")}-${esc(e.out||"17:00")}</div></div><span class="tag" style="color:${col}">${tx}</span></div>
   <div class="k" style="grid-template-columns:repeat(3,1fr)"><div><div class="mut">دخول</div><b style="color:#38bdf8">${esc(rec.in||"--:--")}</b></div><div><div class="mut">خروج</div><b style="color:#fbbf24">${esc(rec.out||"--:--")}</b></div><div><div class="mut">تأخير/مبكر/إضافي</div><b>${num(rec.late)}/${num(rec.early)}/${num(rec.ot)}</b></div></div>
   <div class="s"><span>حضور الشهر: <b style="color:#34d399">${p.p}</b></span><span>صافي: <b style="color:#fbbf24">${p.net.toFixed(0)}</b></span></div>
   <div class="row np">${B("pin",e.id,"تسجيل حضور","g1","style=\"flex:1\"")}${B("pout",e.id,"تسجيل انصراف","y1","style=\"flex:1\"")}</div></div>`}).join("")||empty("لا يوجد موظفون")}</div>
  <h4 style="margin:0 0 8px">سجل الحركات (${ex.logs.length})</h4><div class="sc"><table><tr><th>الوقت<th>الاسم<th>الحركة<th>الساعة<th>المصدر<th>صورة</tr>${ex.logs.slice(0,25).map(l=>`<tr><td>${esc(l.time)}<td><b>${esc(l.emp)}</b><td style="color:${l.mode==="out"?"#fbbf24":"#34d399"}">${l.mode==="out"?"انصراف":"حضور"}<td>${esc(l.hm)}<td>${esc(l.geo)}${l.loc?` <a href="https://maps.google.com/?q=${esc(l.loc)}" target="_blank" style="color:#38bdf8">📍</a>`:""}<td>${l.ph&&photos[l.ph]?`<img src="${photos[l.ph]}" data-a="showph" data-i="${esc(l.ph)}" style="width:38px;height:38px;object-fit:cover;border-radius:8px;cursor:pointer">`:"—"}</tr>`).join("")||'<tr><td colspan="6">لا توجد حركات'}</table></div>`};

const vCal=(m,b)=>{const first=new Date(+m.split("-")[0],+m.split("-")[1]-1,1).getDay();
  return `<div class="row sp" style="margin-bottom:10px"><h3 style="margin:0;font-size:15px">الكالندر (${b.start} → ${b.end})${locked(m)?" 🔒":""}</h3><div class="row"><input type="month" id="calM" value="${m}"><select id="calEmp">${empOpts(calEmp)}</select></div></div>
  <div class="cal">${["الأحد","الإثنين","الثلاثاء","الأربعاء","الخميس","الجمعة","السبت"].map(w=>`<div class="mut" style="text-align:center">${w}</div>`).join("")}${Array.from({length:first}).map(()=>"<div></div>").join("")}
  ${Array.from({length:b.n},(_,i)=>{const ds=`${m}-${pad2(i+1)}`,r=(st.att[ds]||{})[calEmp]||{},bc=r.s==="p"?"#10b981":r.s==="l"?"#38bdf8":r.s==="a"?"#f43f5e":"#334155",bg=r.s==="p"?"rgba(16,185,129,.12)":r.s==="l"?"rgba(56,189,248,.12)":r.s==="a"?"rgba(244,63,94,.12)":isOff(ds)?"#0a1224":"#121e36";
   return `<div class="day" data-a="pick" data-i="${ds}" style="background:${bg};border-color:${ds===td()?"#fbbf24":bc};opacity:${isOff(ds)&&!r.s?.55:1}"><div class="row sp"><b style="font-size:12.5px">${i+1}</b><span class="mut">${r.s==="p"?"حضور":r.s==="l"?"إجازة":r.s==="a"?"غياب":isOff(ds)?"راحة":"-"}</span></div><div style="color:#fbbf24">${num(r.late)?`${num(r.late)}ت `:""}${num(r.early)?`${num(r.early)}م `:""}${num(r.ot)?`${num(r.ot)}ض`:""}</div><div class="mut">${esc(r.in||"--:--")}-${esc(r.out||"--:--")}</div></div>`}).join("")}</div>`};

const vAtt=(m,b)=>{const dt=attDt;let c={p:0,a:0,l:0,n:0};E().forEach(e=>{const r=(st.att[dt]||{})[e.id];if(!r||!r.s)c.n++;else c[r.s]++});
  const num_=(id,k,v,col)=>`<input type="number" step="any" data-f="${esc(id)}" data-k="${k}" value="${num(v)}" style="color:${col}">`;
  return `<div class="row sp" style="margin-bottom:10px"><div><h3 style="margin:0;font-size:15px">الحضور (${dt})${isOff(dt)?" — يوم راحة":""}${locked(m)?" 🔒":""}</h3><div class="mut">حاضر: <b style="color:#34d399">${c.p}</b> | غياب: <b style="color:#fb7185">${c.a}</b> | إجازة: <b style="color:#38bdf8">${c.l}</b> | غير مسجل: <b style="color:#fbbf24">${c.n}</b></div></div>
  <div class="row">${B("prev","","&lt; السابق")}<input type="date" id="dtInp" min="${b.start}" max="${b.end}" value="${dt}">${B("next","","التالي &gt;")}${B("today","","النهاردة","p1")}${B("markAll","","تحضير الكل","g1")}${B("closeDay","","إقفال اليوم (غياب لغير المسجلين)","y1")}</div></div>
  <div class="sc"><table><tr><th style="width:15%">الاسم<th>الحالة<th>دخول<th>خروج<th>تأخير(د)<th>مبكر(د)<th>إضافي(د)<th>تسوية±<th>إدخال سريع<th></tr>${E().map(e=>{const r=(st.att[dt]||{})[e.id]||{s:"",in:"",out:"",late:0,early:0,ot:0,adj:0},id=esc(e.id),o=(v,l)=>`<option value="${v}" ${r.s===v?"selected":""}>${l}</option>`;
   return `<tr><td><b>${esc(e.name)}</b>${r.auto?' <span class="mut" title="تسجيل تلقائي">⚙</span>':""}<td><select data-f="${id}" data-k="s">${o("","-")}${o("p","حضور")}${o("l","إجازة")}${o("a","غياب")}</select><td><input type="time" data-f="${id}" data-k="in" value="${esc(r.in||"")}"><td><input type="time" data-f="${id}" data-k="out" value="${esc(r.out||"")}"><td>${num_(e.id,"late",r.late,"#fbbf24")}<td>${num_(e.id,"early",r.early,"#fb7185")}<td>${num_(e.id,"ot",r.ot,"#34d399")}<td>${num_(e.id,"adj",r.adj,"#38bdf8")}
   <td>${B("shift",e.id,"شيفت","g1")} ${B("nowin",e.id,"دخول","b1")} ${B("nowout",e.id,"خروج","y1")}<td>${B("ph",e.id,"📷")} ${B("clr",e.id,"مسح")}</tr>`}).join("")||'<tr><td colspan="10">لا يوجد موظفون'}</table></div>`};

const vAdv=(m)=>`<h3 style="margin:0 0 10px;font-size:15px">إدارة السلف (${m})</h3><div class="f"><select id="advE">${empOpts("")}</select><input type="month" id="advM" value="${m}"><input type="number" step="any" id="advAmt" placeholder="قيمة السلفة"><input type="number" id="advN" value="1" min="1" max="12" title="عدد الأقساط"><input id="advNote" placeholder="ملاحظة">${B("addAdv","","تسجيل سلفة","g1")}</div><div class="mut" style="margin:-6px 0 10px">خانة الأقساط: لو كتبت 3 السلفة بتتقسم على 3 شهور بداية من الشهر المختار.</div>
  <div class="sc"><table><tr><th>الموظف<th>الشهر<th>المبلغ<th>ملاحظة<th>حذف</tr>${st.advs.slice().sort((a,b)=>(b.month||"").localeCompare(a.month||"")).map(x=>{const e=st.emps.find(z=>z.id===x.empId);return `<tr><td><b>${esc(e?e.name:x.empId)}</b><td>${esc(x.month)}<td style="color:#fb7185"><b>${num(x.amount??x.amt).toFixed(2)}</b><td>${esc(x.note||"-")}<td>${B("delAdv",x.id,"حذف","r1")}</tr>`}).join("")||'<tr><td colspan="5">لا توجد سلف'}</table></div>`;

const vLv=(b)=>`<h3 style="margin:0 0 10px;font-size:15px">إضافة إجازة</h3><div class="f"><select id="lvE">${empOpts("")}</select><select id="lvT"><option value="paid">مدفوعة</option><option value="casual">عارضة</option><option value="sick">مرضي</option><option value="unpaid">بدون أجر</option></select><input type="date" id="lvF" value="${b.start}"><input type="date" id="lvTo" value="${b.start}">${B("addLv","","تسجيل إجازة","g1")}</div><div class="mut" style="margin:-6px 0 10px">أيام الراحة الأسبوعية والعطلات بتتخطاها تلقائياً.</div>
  <div class="sc"><table><tr><th>الموظف<th>النوع<th>من<th>إلى<th>الأيام<th>حذف</tr>${st.leaves.map(x=>{const e=st.emps.find(z=>z.id===x.empId);return `<tr><td><b>${esc(e?e.name:x.empId)}</b><td>${esc(x.type)}<td>${esc(x.from)}<td>${esc(x.to)}<td>${x.days||1}<td>${B("delLv",x.id,"حذف","r1")}</tr>`}).join("")||'<tr><td colspan="6">لا توجد إجازات'}</table></div>`;

const vEmp=()=>{const cell=(e,k,t="text",w="")=>`<td><input type="${t}" ${t==="number"?'step="any"':""} data-ee="${esc(e.id)}" data-ek="${k}" value="${esc(k==="salary"?num(e.salary??e.sal):e[k]||(k==="in"?"09:00":k==="out"?"17:00":""))}" ${w}>`;
  return `<h3 style="margin:0 0 10px;font-size:15px">الموظفين</h3><div class="f">${inp("nName","","placeholder='الاسم'")}${inp("nJob","","placeholder='الوظيفة'")}<input id="nSal" type="number" step="any" placeholder="الراتب الشهري"><input id="nIn" type="time" value="09:00"><input id="nOut" type="time" value="17:00">${inp("nPh","","placeholder='موبايل (للواتساب)'")}${B("addEmp","","إضافة","g1")}</div>
  <div class="sc"><table><tr><th>الاسم<th>الوظيفة<th>الراتب<th>دخول<th>خروج<th>موبايل<th></tr>${st.emps.map(e=>`<tr style="opacity:${e.active===false?.45:1}">${cell(e,"name")}${cell(e,"job")}${cell(e,"salary","number")}${cell(e,"in","time")}${cell(e,"out","time")}${cell(e,"phone")}<td>${B("toggleEmp",e.id,e.active===false?"تفعيل":"إيقاف",e.active===false?"g1":"r1")}</tr>`).join("")||'<tr><td colspan="7">لا يوجد موظفون'}</table></div><div class="mut" style="margin-top:8px">"إيقاف" بيخفي الموظف من الحضور والرواتب وبيحافظ على سجلاته القديمة.</div>`};

const vSet=()=>{const S=st.set,fld=(id,l,v,t="text")=>`<div><label class="mut" style="display:block;margin-bottom:4px">${l}</label><input id="${id}" type="${t}" ${t==="number"?'step="any"':""} value="${esc(v)}" style="width:100%"></div>`,m=curM;
  return `<h3 style="margin:0 0 10px;font-size:15px">الإعدادات</h3><div class="f">${fld("sHub","اسم المحطة",S.hubName)}${fld("sDays","أيام الشهر للراتب",num(S.days)||26,"number")}${fld("sHrs","ساعات اليوم",num(S.hours)||8,"number")}${fld("sGr","سماح التأخير (د)",num(S.grace),"number")}
  <div><label class="mut" style="display:block;margin-bottom:4px">طريقة خصم التأخير</label><select id="sLM" style="width:100%"><option value="fixed" ${S.lateMode==="fixed"?"selected":""}>مبلغ ثابت لكل يوم تأخير</option><option value="minute" ${S.lateMode==="minute"?"selected":""}>بالدقيقة</option></select></div>
  ${fld("sLF","مبلغ الخصم الثابت",num(S.lateFixed),"number")}${fld("sLX","معامل خصم التأخير (بالدقيقة)",num(S.lateMult),"number")}${fld("sEX","معامل خصم الخروج المبكر",num(S.earlyMult),"number")}${fld("sOT","معامل الإضافي",num(S.ot),"number")}
  ${fld("sOff","أيام الراحة (0=أحد … 5=جمعة، 6=سبت)",S.offDays)}${fld("sHol","عطلات رسمية (تواريخ YYYY-MM-DD بفاصلة)",S.holidays)}${fld("sPin","قفل الشاشة: رقم سري جديد (اتركه فاضي لعدم التغيير)","","password")}</div>
  <div class="row" style="margin-bottom:12px"><label class="mut"><input type="checkbox" id="sPaidLv" ${S.paidLeaveDays!==false?"checked":""} style="width:auto"> احتساب الإجازات المدفوعة كأيام دفع</label><label class="mut"><input type="checkbox" id="sGeo" ${S.enforceGeo?"checked":""} style="width:auto"> اشتراط التواجد في نطاق الفرع عند التسجيل</label><label class="mut"><input type="checkbox" id="sSelfie" ${S.selfie?"checked":""} style="width:auto"> اشتراط صورة (سيلفي) عند تسجيل الحضور/الانصراف</label><label class="mut"><input type="checkbox" id="sScan" ${S.scanReq!==false?"checked":""} style="width:auto"> اسكان QR الفرع إجباري قبل أي تسجيل (بيفتح اللوكيشن تلقائياً)</label></div>
  <div class="f">${fld("gLat","Lat الفرع",ex.geo.lat)}${fld("gLng","Lng الفرع",ex.geo.lng)}${fld("gRad","النطاق (متر)",num(ex.geo.radius)||150,"number")}<div style="display:flex;align-items:flex-end">${B("getLoc","","التقاط موقعي الحالي","p1","style=\"width:100%\"")}</div></div>
  <div class="mut" style="margin:-6px 0 12px">تنبيه: التحقق من الموقع هنا بيتم على المتصفح، فهو مناسب لو المدير/المشرف هو اللي بيسجل. لو الموظفين هيسجلوا بنفسهم لازم نسخة السيرفر.</div>
  <div class="f">${fld("sTok","كود QR الفرع",S.qrToken)}<div style="display:flex;align-items:flex-end;gap:6px">${B("showQR","","عرض / طباعة QR الفرع","y1")}${B("newTok","","كود جديد","r1")}</div></div><div class="c" style="background:#0a1224"><b>📦 البيانات المحفوظة على الجهاز ده:</b> ${st.emps.length} موظف • ${Object.keys(st.att).length} يوم حضور • ${st.advs.length} سلفة • ${Object.keys(photos).length} صورة<div class="mut" style="margin-top:4px">لو بياناتك القديمة مش ظاهرة: (1) افتح نفس الرابط القديم ونفس المتصفح اللي كنت شغال عليه، أو (2) اضغط "مزامنة الآن مع الشيت" علشان تسحبها من الشيت. الصور بتتحفظ على الجهاز ده بس ومش بتتزامن مع الشيت.</div></div><div style="margin-bottom:12px">${fld("sUrl","رابط Web App (مزامنة Google Sheet)",ex.url||U)}</div>
  <div class="row">${B("saveSet","","حفظ الإعدادات","g1")}${B("sync","","مزامنة الآن مع الشيت","b1")}${B("backup","","نسخة احتياطية (JSON)","y1")}${B("restore","","استرجاع نسخة")}${B("lock","",locked(m)?`فك قفل ${m}`:`قفل شهر ${m}`,locked(m)?"y1":"r1")}</div>
  <div class="mut" style="margin-top:10px">${esc(syncMsg||(ex.lastSync?`آخر مزامنة: ${ex.lastSync}`:""))}</div>`};

const vAud=()=>`<h3 style="margin:0 0 10px;font-size:15px">سجل العمليات (آخر 100)</h3><div class="sc"><table><tr><th>الوقت<th>العملية</tr>${st.audit.slice(0,100).map(x=>`<tr><td>${new Date(x.t).toLocaleString("ar-EG")}<td>${esc(x.w)}</tr>`).join("")||'<tr><td colspan="2">لا توجد عمليات'}</table></div>`;

function draw(){
  const m=curM,b=monthBounds(m);
  if(!attDt||!attDt.startsWith(m+"-"))attDt=td().startsWith(m+"-")?td():b.start;
  if(!calEmp||!E().some(e=>e.id===calEmp))calEmp=(E()[0]||{}).id||"";
  let net=0,adv=0,earned=0;E().forEach(e=>{const r=payOne(e,m);net+=r.net;adv+=r.adv;earned+=r.earnedDays});
  const miss=missingDays(m),left=td().startsWith(m+"-")?Math.max(0,b.n-(+td().slice(8,10))):b.n;
  const view={cards:()=>vCards(m),sup:()=>vSup(m),qr:vQR,cal:()=>vCal(m,b),att:()=>vAtt(m,b),adv:()=>vAdv(m),lv:()=>vLv(b),emp:vEmp,set:vSet,aud:vAud}[cur]();
  root.innerHTML=`<header class="hdr np"><div class="row">${logoHtml()}<h1>⚡ MinutePulse HR <small>(${esc(st.set.hubName)} • ${E().length})</small></h1>${B("logo","","تغيير اللوجو","","style=\"font-size:11px;padding:4px 10px\"")}</div><nav class="nav">${tabs.map(([k,l])=>B("go",k,l,cur===k?"on":"")).join("")}</nav></header>
  <section class="sum np"><div class="si"><div><span>الفترة:</span> <b>${b.start} ← ${b.end}</b>${locked(m)?" 🔒":""}</div><div><span>اليوم:</span> <b>${td()}</b></div><div><span>متبقي:</span> <b style="color:#facc15">${left} يوم</b></div><div><span>مستحق الأيام:</span> <b style="color:#4ade80">${earned.toFixed(2)}</b></div><div><span>السلف:</span> <b style="color:#f87171">${adv.toFixed(2)}</b></div><div><span>الصافي:</span> <b style="color:#22d3ee">${net.toFixed(2)}</b></div></div>
  <div class="row">${B("sync","","تحديث من الشيت","pri hb")}${B("markToday","","تحضير اليوم للكل","g1 hb")}${B("csv","","تصدير CSV","p1 hb")}${B("prt","","طباعة","hb")}${miss.length?B("miss","",`أيام ناقصة (${miss.length})`,"r1 hb"):""}</div></section>
  <main>${cur==="cards"?view:`<div class="c">${view}</div>`}</main>`};

/* ---------- Actions ---------- */
const $v=id=>{const e=d.getElementById(id);return e?e.value:""};
const quickPunch=(id,mode)=>{const e=st.emps.find(x=>x.id===id);if(!e)return;gate(pos=>selfie(img=>{const t=td(),hm=nowHM(),pk=t+"|"+id+"|"+mode;
  if(!setAtt(t,id,{s:"p",[mode==="out"?"out":"in"]:hm,auto:false},true))return;if(img)savePhoto(pk,img);
  ex.logs.unshift({time:new Date().toLocaleTimeString("ar-EG"),emp:e.name,mode,hm,geo:(st.set.hubName||"لوحة التحكم")+(pos&&pos.d!=null?` • ${pos.d} م من الفرع`:""),ph:img?pk:"",loc:pos&&pos.lat?`${pos.lat.toFixed(5)},${pos.lng.toFixed(5)}`:""});ex.logs=ex.logs.slice(0,50);log(`${mode==="out"?"انصراف":"حضور"} ${e.name} ${hm}`);commit()}))};
const A={
 go:i=>{cur=i;if(i==="att")attDt=td().startsWith(curM+"-")?td():monthBounds(curM).start;draw()},
 logo:()=>fLogo.click(),
 getLoc2:()=>{if(!navigator.geolocation)return toast("المتصفح لا يدعم اللوكيشن",1);navigator.geolocation.getCurrentPosition(p=>{d.getElementById("qLat").value=p.coords.latitude.toFixed(6);d.getElementById("qLng").value=p.coords.longitude.toFixed(6);toast("اتلتقط — اضغط حفظ")},e=>toast("تعذر تحديد الموقع: "+e.message,1),{enableHighAccuracy:true})},
 saveQR:()=>{const S=st.set;S.scanReq=d.getElementById("qScan").checked;S.enforceGeo=d.getElementById("qGeo").checked;S.selfie=d.getElementById("qSelfie").checked;S.qrToken=$v("qTok").trim()||S.qrToken;ex.geo.lat=$v("qLat").trim();ex.geo.lng=$v("qLng").trim();ex.geo.radius=Math.max(1,num($v("qRad"))||150);log("تعديل إعدادات QR واللوكيشن");save();draw();toast("تم الحفظ")},
 testScan:()=>scan(code=>{const t=st.set.qrToken;if(code!==t&&code!=="MP:"+t){qrTest="❌ الكود غير صحيح";return draw()}forceGeo(p=>{qrTest=`✅ تم التحقق — المسافة من الفرع: ${p.d==null?"غير محددة (حدد موقع الفرع أولاً)":p.d+" م"} • إحداثياتك: ${p.lat.toFixed(5)}, ${p.lng.toFixed(5)}`;draw()})}),detail:i=>showDetail(i),markToday:()=>{curM=td().slice(0,7);attDt=td();A.markAll()},
 newTok:()=>{if(!confirm("كود جديد؟ لازم تطبع QR جديد وتستبدل القديم"))return;st.set.qrToken=Math.random().toString(36).slice(2,8)+Math.random().toString(36).slice(2,8);log("كود QR جديد");commit()},
 showQR:async()=>{const tok="MP:"+st.set.qrToken,ov=d.createElement("div");ov.className="ov";
  ov.innerHTML=`<div class="pn" style="text-align:center;max-width:360px"><div class="ct">QR الفرع — ${esc(st.set.hubName)}</div><div id="qrbox" style="background:#fff;padding:14px;border-radius:14px;margin:12px auto;width:max-content;min-width:100px;min-height:100px;color:#000"></div><div class="mut" style="margin-bottom:10px;direction:ltr">${esc(tok)}</div><div class="row" style="justify-content:center"><button class="y1" id="qrp">طباعة</button><button class="r1" data-x="1">إغلاق</button></div></div>`;
  ov.onclick=e=>{if(e.target===ov||e.target.closest("[data-x]"))ov.remove()};d.body.appendChild(ov);
  try{await loadScript("https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js");new QRCode(ov.querySelector("#qrbox"),{text:tok,width:240,height:240})}catch(_){ov.querySelector("#qrbox").textContent="تعذر تحميل مولّد QR — اتصل بالإنترنت"}
  ov.querySelector("#qrp").onclick=()=>{const cv=ov.querySelector("#qrbox canvas"),im=ov.querySelector("#qrbox img"),src=cv?cv.toDataURL():im&&im.src;if(!src)return;const w=window.open("","_blank");if(!w)return toast("اسمح بالنوافذ المنبثقة",1);w.document.write(`<html dir="rtl"><meta charset="utf-8"><body style="text-align:center;font-family:Tahoma"><h2>${esc(st.set.hubName)}</h2><p>امسح الكود لتسجيل الحضور</p><img src="${src}" style="width:320px"><script>print()<\/script></body></html>`);w.document.close()}},
 sync:()=>syncSheet(false),csv:()=>exportCsv(curM),prt:()=>window.print(),
 miss:()=>{const x=missingDays(curM);if(x.length){attDt=x[0];cur="att";draw()}},
 smartM:()=>{curM=smartMonth();attDt=td().startsWith(curM+"-")?td():monthBounds(curM).start;draw()},
 alertF:()=>{onlyAlert=!onlyAlert;draw()},
 openCal:i=>{calEmp=i;cur="cal";draw()},openAtt:()=>{attDt=td().startsWith(curM+"-")?td():monthBounds(curM).start;cur="att";draw()},
 cp:i=>{const e=st.emps.find(x=>x.id===i);if(e)copyTxt(report(e,curM))},
 wa:i=>{const e=st.emps.find(x=>x.id===i);if(e)waLink(e,curM)},
 slip:i=>{const e=st.emps.find(x=>x.id===i);if(e)slip(e)},
 qadv:i=>{const inp=Array.from(root.querySelectorAll("[data-qamt]")).find(x=>x.dataset.qamt===i),a=num(inp&&inp.value);if(a<=0)return toast("أدخل مبلغ السلفة",1);if(!guard(curM))return;
  st.advs.unshift(touch({id:uid("adv_"),empId:i,month:curM,amount:a,note:"سلفة فورية"}));log(`سلفة ${a} للموظف ${(st.emps.find(x=>x.id===i)||{}).name}`);commit()},
 pin:i=>quickPunch(i,"in"),pout:i=>quickPunch(i,"out"),
 pick:i=>{attDt=i;cur="att";draw()},
 prev:()=>{attDt=shiftDay(attDt,-1,curM);draw()},next:()=>{attDt=shiftDay(attDt,1,curM);draw()},today:()=>{curM=td().slice(0,7);attDt=td();draw()},
 markAll:()=>{if(!guard(attDt))return;if(!confirm(`تسجيل حضور بمواعيد الشيفت لكل الموظفين يوم ${attDt}؟ (الإجازات بتفضل زي ما هي)`))return;
  E().forEach(e=>{if((st.att[attDt]||{})[e.id]?.s!=="l")setAtt(attDt,e.id,{s:"p",in:e.in||"09:00",out:e.out||"17:00",auto:true},true)});log("تحضير الكل "+attDt);commit()},
 closeDay:()=>{if(!guard(attDt))return;if(isOff(attDt))return toast("اليوم ده راحة",1);const miss=E().filter(e=>!((st.att[attDt]||{})[e.id]||{}).s);if(!miss.length)return toast("كله مسجل");
  if(!confirm(`تسجيل غياب لـ ${miss.length} موظف لم يسجلوا؟`))return;miss.forEach(e=>setAtt(attDt,e.id,{s:"a",auto:true},true));log(`إقفال يوم ${attDt} (${miss.length} غياب)`);commit()},
 shift:i=>{const e=st.emps.find(x=>x.id===i);if(e&&setAtt(attDt,i,{s:"p",in:e.in||"09:00",out:e.out||"17:00",auto:false},true))commit()},
 nowin:i=>gate(()=>selfie(img=>{if(setAtt(attDt,i,{s:"p",in:nowHM(),auto:false},true)){if(img)savePhoto(attDt+"|"+i+"|in",img);commit()}})),
 nowout:i=>gate(()=>selfie(img=>{if(setAtt(attDt,i,{s:"p",out:nowHM(),auto:false},true)){if(img)savePhoto(attDt+"|"+i+"|out",img);commit()}})),
 showph:i=>showImgs([i]),ph:i=>showImgs([attDt+"|"+i+"|in",attDt+"|"+i+"|out"]),
 clr:i=>{if(!guard(attDt))return;if(st.att[attDt]&&st.att[attDt][i]){delete st.att[attDt][i];st.dels.push(attDt+"|"+i);log("مسح حضور "+attDt);commit()}},
 addAdv:()=>{const empId=$v("advE"),m0=$v("advM")||curM,amt=num($v("advAmt")),n=Math.min(12,Math.max(1,Math.floor(num($v("advN"))||1))),note=$v("advNote").trim();
  if(!empId||amt<=0)return toast("أدخل قيمة سلفة صحيحة",1);
  const ms=Array.from({length:n},(_,k)=>{const p=m0.split("-").map(Number),o=new Date(p[0],p[1]-1+k,1);return `${o.getFullYear()}-${pad2(o.getMonth()+1)}`});
  if(ms.some(x=>locked(x)))return toast("أحد الشهور مقفول",1);const each=Math.round(amt/n*100)/100;
  ms.forEach((mm,k)=>st.advs.unshift(touch({id:uid("adv_"),empId,month:mm,amount:each,note:n>1?`${note} (قسط ${k+1}/${n})`.trim():note})));log(`سلفة ${amt} (${n} قسط)`);commit()},
 delAdv:i=>{const x=st.advs.find(a=>a.id===i);if(!x||!guard(x.month+"-01")||!confirm("حذف السلفة؟"))return;st.advs=st.advs.filter(a=>a.id!==i);st.dels.push(i);log("حذف سلفة "+x.amount);commit()},
 addLv:()=>{const empId=$v("lvE"),type=$v("lvT"),from=$v("lvF"),to=$v("lvTo");if(!empId||!from||!to||to<from)return toast("تحقق من التواريخ",1);
  const ds=[];for(let c=new Date(from+"T12:00:00"),en=new Date(to+"T12:00:00");c<=en;c.setDate(c.getDate()+1)){const k=`${c.getFullYear()}-${pad2(c.getMonth()+1)}-${pad2(c.getDate())}`;if(!isOff(k))ds.push(k)}
  if(!ds.length)return toast("كل الأيام دي راحة",1);if(ds.some(k=>locked(k)))return toast("فيه شهر مقفول",1);
  const id=uid("lv_");st.leaves.unshift(touch({id,empId,type,from,to,days:ds.length,dates:ds}));ds.forEach(k=>setAtt(k,empId,{s:"l",leaveType:type,leaveId:id,in:"",out:"",auto:false},true));log(`إجازة ${type} ${ds.length} يوم`);commit()},
 delLv:i=>{const lv=st.leaves.find(x=>x.id===i);if(!lv||!(lv.dates||[]).every(k=>!locked(k))||!confirm("حذف الإجازة؟"))return toast("لا يمكن (شهر مقفول)",1);
  (lv.dates||[]).forEach(k=>{const r=(st.att[k]||{})[lv.empId];if(r&&r.leaveId===i){delete st.att[k][lv.empId];st.dels.push(k+"|"+lv.empId)}});st.leaves=st.leaves.filter(x=>x.id!==i);st.dels.push(i);log("حذف إجازة");commit()},
 addEmp:()=>{const name=$v("nName").trim();if(!name)return toast("اكتب الاسم",1);st.emps.push(touch({id:uid("e_"),name,job:$v("nJob")||"",salary:num($v("nSal")),in:$v("nIn")||"09:00",out:$v("nOut")||"17:00",phone:$v("nPh").trim()}));log("إضافة موظف "+name);commit()},
 toggleEmp:i=>{const e=st.emps.find(x=>x.id===i);if(!e)return;e.active=e.active===false;touch(e);log((e.active?"تفعيل ":"إيقاف ")+e.name);commit()},
 getLoc:()=>{if(!navigator.geolocation)return toast("المتصفح لا يدعم اللوكيشن",1);navigator.geolocation.getCurrentPosition(p=>{d.getElementById("gLat").value=p.coords.latitude.toFixed(6);d.getElementById("gLng").value=p.coords.longitude.toFixed(6);toast("اتلتقط — اضغط حفظ")},e=>toast("تعذر تحديد الموقع: "+e.message,1),{enableHighAccuracy:true})},
 saveSet:async()=>{const S=st.set;S.hubName=$v("sHub").trim()||"المحطة الرئيسية";S.days=Math.max(1,num($v("sDays"))||26);S.hours=Math.max(1,num($v("sHrs"))||8);S.grace=Math.max(0,num($v("sGr")));
  S.lateMode=$v("sLM");S.lateFixed=num($v("sLF"));S.lateMult=num($v("sLX"))||1;S.earlyMult=num($v("sEX"))||1;S.ot=num($v("sOT"))||1;S.offDays=$v("sOff").trim();S.holidays=$v("sHol").trim();
  S.paidLeaveDays=d.getElementById("sPaidLv").checked;S.enforceGeo=d.getElementById("sGeo").checked;S.selfie=d.getElementById("sSelfie").checked;S.scanReq=d.getElementById("sScan").checked;S.qrToken=$v("sTok").trim()||S.qrToken;
  if($v("sPin"))S.pin=await sha($v("sPin"));
  ex.geo.lat=$v("gLat").trim();ex.geo.lng=$v("gLng").trim();ex.geo.radius=Math.max(1,num($v("gRad"))||150);ex.url=$v("sUrl").trim();log("تعديل الإعدادات");save();draw();toast("تم حفظ الإعدادات")},
 backup:()=>dl(`hr_backup_${td()}.json`,JSON.stringify({st,v:2}),"application/json"),
 restore:()=>fRest.click(),
 lock:()=>{const m=curM;if(locked(m)){if(!confirm("فك قفل "+m+"؟"))return;st.locks=st.locks.filter(x=>x!==m);log("فك قفل "+m)}else{if(!confirm("بعد القفل مفيش تعديل في شهر "+m+". متأكد؟"))return;st.locks.push(m);log("قفل "+m)}commit()}
};
root.onclick=e=>{if(e.target.closest("input,select,textarea"))return;const b=e.target.closest("[data-a]");if(b&&A[b.dataset.a])A[b.dataset.a](b.dataset.i,b)};
root.onchange=e=>{const t=e.target;
  if(t.dataset.f){const id=t.dataset.f,k=t.dataset.k,v=t.type==="number"?num(t.value):t.value,patch={[k]:v,auto:false};
    if(k==="s"&&v==="p"){const em=st.emps.find(x=>x.id===id);const cr=(st.att[attDt]||{})[id]||{};if(!cr.in&&em)patch.in=em.in||"09:00";if(!cr.out&&em)patch.out=em.out||"17:00"}
    if((k==="in"||k==="out")&&v&&!((st.att[attDt]||{})[id]||{}).s)patch.s="p";
    if(setAtt(attDt,id,patch,["s","in","out"].includes(k)))commit();else draw()}
  else if(t.dataset.ee){const em=st.emps.find(x=>x.id===t.dataset.ee);if(!em)return;em[t.dataset.ek]=t.type==="number"?num(t.value):t.value;touch(em);log("تعديل بيانات "+em.name);commit()}
  else if(t.id==="mInp"&&t.value){curM=t.value;attDt=td().startsWith(curM+"-")?td():monthBounds(curM).start;draw()}
  else if(t.id==="calM"&&t.value){curM=t.value;draw()}
  else if(t.id==="calEmp"){calEmp=t.value;draw()}
  else if(t.id==="dtInp"&&t.value){attDt=t.value;curM=attDt.slice(0,7);draw()}};
root.oninput=e=>{if(e.target.id==="srchInp"){srchQ=e.target.value;draw();const n=d.getElementById("srchInp");if(n){n.focus();n.setSelectionRange(n.value.length,n.value.length)}}};
window.addEventListener("storage",ev=>{if(ev.key===K1||ev.key===K2){load();draw()}});

/* ---------- Lock screen ---------- */
const start=()=>{draw();syncSheet(true)};
const lockScreen=()=>{const has=!!st.set.pin;
  root.innerHTML=`<div class="c" style="max-width:360px;margin:12vh auto;text-align:center"><div style="display:flex;justify-content:center;margin-bottom:10px">${logoHtml()}</div><h3 style="margin:0 0 6px">MinutePulse HR</h3><div class="mut" style="margin-bottom:10px">${has?"أدخل الرقم السري":"اختر رقم سري لحماية الشاشة (أو تخطَّ)"}</div><input id="pn" type="password" inputmode="numeric" style="width:100%;margin-bottom:10px" ${has?"":'placeholder="4 أرقام على الأقل"'}><div class="row" style="justify-content:center"><button class="on" id="pgo">${has?"دخول":"حفظ"}</button>${has?"":'<button id="pskip">تخطي</button>'}</div></div>`;
  const ok=()=>{sessionStorage.setItem("hr_ok","1");start()};
  d.getElementById("pgo").onclick=async()=>{const v=d.getElementById("pn").value;
    if(has){if(await sha(v)===st.set.pin)ok();else toast("الرقم السري غلط",1)}
    else{if(v.length<4)return toast("4 أرقام على الأقل",1);st.set.pin=await sha(v);save();ok()}};
  d.getElementById("pn").onkeydown=e=>{if(e.key==="Enter")d.getElementById("pgo").click()};
  const sk=d.getElementById("pskip");if(sk)sk.onclick=()=>{st.set.pin="";save();ok()}};
if(st.set.pin&&!sessionStorage.getItem("hr_ok")||(!st.set.pin&&!localStorage.getItem("hr_pinasked")&&!sessionStorage.getItem("hr_ok"))){if(!st.set.pin)localStorage.setItem("hr_pinasked","1");lockScreen()}else start();
})();
</script></body></html>
