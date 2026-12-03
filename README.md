<!DOCTYPE html>
<html lang="bn"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#3b5bdb"><title>গণিত অ্যারেনা – নবম–দশম</title>
<link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--bg:#f6f8fc;--card:#fff;--tx:#1b2433;--mu:#5d6b82;--pr:#3b5bdb;--prt:#fff;--ok:#2b8a3e;--okb:#e6f6ea;--no:#c92a2a;--nob:#fdeaea;--bd:#dde3ee;--soft:#eef2ff}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#111622;--card:#1a2133;--tx:#e8edf7;--mu:#9aa7c0;--pr:#7c96ff;--prt:#0f1530;--ok:#69db7c;--okb:#16301d;--no:#ff8787;--nob:#3a1a1a;--bd:#2c364d;--soft:#222c48}}
:root[data-theme=dark]{color-scheme:dark;--bg:#111622;--card:#1a2133;--tx:#e8edf7;--mu:#9aa7c0;--pr:#7c96ff;--prt:#0f1530;--ok:#69db7c;--okb:#16301d;--no:#ff8787;--nob:#3a1a1a;--bd:#2c364d;--soft:#222c48}
*{box-sizing:inherit}html,body{margin:0;background:var(--bg);color:var(--tx);font-family:"Hind Siliguri","Noto Sans Bengali",system-ui,sans-serif;line-height:1.6}
main{max-width:560px;margin:0 auto;padding:16px 14px 40px}
h1{font-size:1.5rem;margin:6px 0}h2{font-size:1.2rem;margin:4px 0 10px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:18px;padding:16px;margin-bottom:12px}
.btn{background:var(--pr);color:var(--prt);border:0;border-radius:12px;padding:11px 18px;font:inherit;font-weight:600;cursor:pointer}
.btn.g{background:var(--soft);color:var(--pr)}.btn:disabled{opacity:.45}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.tile{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:14px;text-align:left;cursor:pointer;color:var(--tx);font:inherit}
.tile:hover{border-color:var(--pr)}.tile b{display:block}.tile small{color:var(--mu)}
input{font:inherit;width:100%;padding:10px 14px;border-radius:12px;border:2px solid var(--bd);background:var(--bg);color:var(--tx);margin:6px 0}
.av{position:relative;width:76px;height:76px;border-radius:50%;display:grid;place-items:center;font-size:2.4rem;flex:none}
.av s{position:absolute;top:-14px;font-size:1.5rem;text-decoration:none}
.row{display:flex;gap:12px;align-items:center}.sp{justify-content:space-between}
.opt{display:inline-grid;place-items:center;width:46px;height:46px;border-radius:12px;border:2px solid var(--bd);font-size:1.5rem;cursor:pointer;margin:3px;background:var(--card)}
.opt.on{border-color:var(--pr);background:var(--soft)}
.bar{height:8px;background:var(--soft);border-radius:8px;overflow:hidden}.bar i{display:block;height:100%;background:var(--pr);transition:width .3s}
.q{font-size:1.25rem;font-weight:600;margin:10px 0}
.fb{margin-top:10px;padding:10px 14px;border-radius:12px}.fb.ok{background:var(--okb);color:var(--ok)}.fb.no{background:var(--nob);color:var(--no)}
.mu{color:var(--mu)}.big{font-size:2rem;font-weight:700;text-align:center}
.sw{min-height:78vh;display:grid;place-items:center;text-align:center;align-content:center}.logo{font-size:3.2rem;font-weight:700;color:var(--pr);animation:pop .9s ease both}.em{font-size:4rem;animation:pop .9s ease both}.ld{width:200px;height:6px;background:var(--soft);border-radius:6px;overflow:hidden;margin:18px auto 8px}.ld i{display:block;height:100%;background:var(--pr);animation:fill 1.6s ease forwards}@keyframes pop{from{opacity:0;transform:scale(.6)}to{opacity:1;transform:scale(1)}}@keyframes fill{from{width:0}to{width:100%}}.pol{max-height:150px;overflow:auto;background:var(--soft);border-radius:12px;padding:10px 12px;font-size:.92rem;margin:8px 0}.nav{position:fixed;left:0;right:0;bottom:0;display:flex;justify-content:space-around;background:var(--card);border-top:1px solid var(--bd);padding:6px 0 calc(6px + env(safe-area-inset-bottom,0px));z-index:5}.nav button{background:none;border:0;font:inherit;color:var(--mu);cursor:pointer}.nav .on{color:var(--pr);font-weight:700}main{padding-bottom:90px!important}.lb{display:flex;gap:10px;align-items:center;padding:6px 0;border-bottom:1px solid var(--bd)}.lb .av{width:40px;height:40px;font-size:1.3rem}.lb .av s{font-size:.8rem;top:-8px}
</style></head><body><main id="app"><p class="mu">লোড হচ্ছে…</p></main>
<script>
var BANK=[{"c":"বাস্তব সংখ্যা","q":"০.৪৪৪... = ৪/? হরের মান কত?","a":9,"h":"এক অঙ্ক আবৃত হলে হর ৯"},{"c":"বাস্তব সংখ্যা","q":"√৮১ + ∛২৭ = ?","a":12,"h":"৯ + ৩"},{"c":"সেট ও ফাংশন","q":"n(A) = ১২, n(B) = ৮, n(A ∩ B) = ৫ হলে n(A ∪ B) = ?","a":15,"h":"১২ + ৮ − ৫"},{"c":"সেট ও ফাংশন","q":"f(x) = x² − ৩ হলে f(৪) = ?","a":13,"h":"১৬ − ৩"},{"c":"বীজগাণিতিক রাশি","q":"৯৮² = ?","a":9604,"h":"(১০০ − ২)² = ১০০০০ − ৪০০ + ৪"},{"c":"বীজগাণিতিক রাশি","q":"a + b = ৭ এবং ab = ১০ হলে a² + b² = ?","a":29,"h":"৪৯ − ২০"},{"c":"সূচক ও লগারিদম","q":"২⁵ ÷ ২² = ?","a":8,"h":"২⁵⁻² = ২³"},{"c":"সূচক ও লগারিদম","q":"log₃ ৮১ = ?","a":4,"h":"৩⁴ = ৮১"},{"c":"এক চলকবিশিষ্ট সমীকরণ","q":"৩x − ৭ = ২০ হলে x = ?","a":9,"h":"৩x = ২৭"},{"c":"এক চলকবিশিষ্ট সমীকরণ","q":"x² − ৭x + ১২ = ০ এর বড় বীজ?","a":4,"h":"(x − ৩)(x − ৪) = ০"},{"c":"রেখা, কোণ ও ত্রিভুজ","q":"দুই কোণ ৫০° ও ৬০° হলে তৃতীয় কোণ কত ডিগ্রি?","a":70,"h":"১৮০ − ১১০"},{"c":"রেখা, কোণ ও ত্রিভুজ","q":"৩৫° কোণের পূরক কোণ কত ডিগ্রি?","a":55,"h":"৯০ − ৩৫"},{"c":"ব্যবহারিক জ্যামিতি","q":"দুই বাহু ৫ ও ৭ সেমি। তৃতীয় বাহুর সর্বোচ্চ পূর্ণসংখ্যা মান কত?","a":11,"h":"৫ + ৭ = ১২, তৃতীয় বাহু ১২-এর চেয়ে ছোট"},{"c":"ব্যবহারিক জ্যামিতি","q":"১২ সেমি রেখাংশ সমদ্বিখণ্ডিত হলে প্রতি অংশ কত সেমি?","a":6,"h":"১২ ÷ ২"},{"c":"বৃত্ত","q":"কেন্দ্রস্থ কোণ ১০০° হলে বৃত্তস্থ কোণ কত ডিগ্রি?","a":50,"h":"১০০ ÷ ২"},{"c":"বৃত্ত","q":"এক কোণ ৮৫° হলে বিপরীত কোণ কত ডিগ্রি?","a":95,"h":"১৮০ − ৮৫"},{"c":"ত্রিকোণমিতিক অনুপাত","q":"লম্ব ৩, ভূমি ৪ হলে অতিভুজ = ?","a":5,"h":"৯ + ১৬ = ২৫"},{"c":"ত্রিকোণমিতিক অনুপাত","q":"tan ৪৫° + ২ sin ৩০° = ?","a":2,"h":"১ + ২ × ১/২"},{"c":"দূরত্ব ও উচ্চতা","q":"৪৫° উন্নতি কোণে ১০ মিটার দূর থেকে গাছের উচ্চতা কত মিটার?","a":10,"h":"উচ্চতা = ১০ × ১"},{"c":"দূরত্ব ও উচ্চতা","q":"১০ মিটার মই ভূমির সাথে ৩০° কোণে থাকলে দেয়ালে কত মিটার উঁচুতে পৌঁছায়?","a":5,"h":"১০ × sin ৩০°"},{"c":"বীজগাণিতিক অনুপাত ও সমানুপাত","q":"x : ৪ = ১৫ : ১২ হলে x = ?","a":5,"h":"১২x = ৬০"},{"c":"বীজগাণিতিক অনুপাত ও সমানুপাত","q":"দুই সংখ্যার অনুপাত ৩ : ৫ ও যোগফল ৪০ হলে ছোট সংখ্যা কত?","a":15,"h":"৮k = ৪০, k = ৫"},{"c":"দুই চলকবিশিষ্ট সমীকরণজোট","q":"x + y = ১০, x − y = ২ হলে x = ?","a":6,"h":"২x = ১২"},{"c":"দুই চলকবিশিষ্ট সমীকরণজোট","q":"২x + y = ১১, x + y = ৭ হলে x = ?","a":4,"h":"(২x + y) − (x + y) = ১১ − ৭"},{"c":"সসীম ধারা","q":"৩, ৭, ১১, ... ধারার ৮ম পদ = ?","a":31,"h":"d = ৪, ৩ + ৭ × ৪"},{"c":"সসীম ধারা","q":"১ + ২ + ৩ + ... + ১০০ = ?","a":5050,"h":"১০০ × ১০১ ÷ ২"},{"c":"অনুপাত, সদৃশতা ও প্রতিসমতা","q":"অনুরূপ বাহু ৩ ও ৬ সেমি। ছোটটির ক্ষেত্রফল ৯ হলে বড়টির কত?","a":36,"h":"৯ × ৪"},{"c":"অনুপাত, সদৃশতা ও প্রতিসমতা","q":"বর্গের প্রতিসাম্য রেখা কয়টি?","a":4,"h":"দুই কর্ণ ও দুই মধ্যরেখা"},{"c":"ক্ষেত্রফল সম্পর্কিত উপপাদ্য ও সম্পাদ্য","q":"ভূমি ১০ সেমি, উচ্চতা ৬ সেমি হলে ক্ষেত্রফল কত বর্গ সেমি?","a":30,"h":"½ × ১০ × ৬"},{"c":"ক্ষেত্রফল সম্পর্কিত উপপাদ্য ও সম্পাদ্য","q":"সামান্তরিকের ক্ষেত্রফল ৪৮ বর্গ সেমি হলে ত্রিভুজের ক্ষেত্রফল কত?","a":24,"h":"৪৮ ÷ ২"},{"c":"পরিমিতি","q":"ব্যাসার্ধ ৭ সেমি হলে ক্ষেত্রফল কত বর্গ সেমি?","a":154,"h":"২২/৭ × ৭ × ৭"},{"c":"পরিমিতি","q":"বাহু ৫ সেমি হলে আয়তন কত ঘন সেমি?","a":125,"h":"৫ × ৫ × ৫"},{"c":"পরিসংখ্যান","q":"৪, ৮, ৬, ১০, ১২ এর গড় = ?","a":8,"h":"৪০ ÷ ৫"},{"c":"পরিসংখ্যান","q":"২, ৩, ৩, ৫, ৭, ৩, ৯ এর প্রচুরক = ?","a":3,"h":"৩ আছে তিনবার"}];
var D="০১২৩৪৫৬৭৮৯",bn=function(s){return String(s).replace(/\d/g,function(d){return D[d]})},en=function(s){return String(s).replace(/[০-৯]/g,function(d){return D.indexOf(d)}).replace(/−/g,"-").trim()};
var esc=function(s){return String(s==null?"":s).replace(/[&<>"']/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]})};
var FACES=["😀","😎","🤓","🧑‍🚀","🦊","🐯","🐼","🤖","🦉","🐲"],BGS=["#ffd8a8","#b2f2bb","#a5d8ff","#eebefa","#ffc9c9","#fff3bf"],ACCS=["","🎩","👑","🎓","⭐","🎧"];
var app=document.getElementById("app"),me=null;
var CH=[];BANK.forEach(function(b){if(CH.indexOf(b.c)<0)CH.push(b.c)});
function lv(){return Math.floor(me.xp/100)+1}
function av(p,x){return '<div class="av" style="background:'+esc(p.bg)+'">'+esc(p.face)+(p.acc?'<s>'+esc(p.acc)+'</s>':'')+'</div>'}
function pub(){return{name:me.name,face:me.face,bg:me.bg,acc:me.acc,xp:me.xp,solved:me.solved,wins:me.wins,games:me.games,streak:me.streak||0,last:me.last||"",dl:me.dl||"",st:me.st||{}}}
async function save(){try{if(cur){var U=users();if(U[cur]){U[cur].p=me;putUsers(U)}}}catch(e){}
}
async function boot(){
 try{cur=localStorage.getItem("ga_cur");var U0=users();if(cur&&!U0[cur])cur=null;me=cur?U0[cur].p:null}catch(e){}
 var t0=Date.now(),sl=function(ms){return new Promise(function(r){setTimeout(r,ms)})};
 app.innerHTML='<div class="sw"><div><div class="em">🎯</div><div class="logo">গণিত অ্যারেনা</div><div class="mu">নবম–দশম শ্রেণি · NCTB</div></div></div>';
 var tl=sl(1500).then(function(){app.innerHTML='<div class="sw"><div><div class="em">🧮</div><div class="ld"><i></i></div><div class="mu">লোড হচ্ছে…</div></div></div>'});
 await tl;await sl(Math.max(0,3100-(Date.now()-t0)));
 if(me)home();else welcome();
}
var cur=null;
function users(){try{return JSON.parse(localStorage.getItem("ga_users")||"{}")}catch(e){return{}}}
function putUsers(U){try{localStorage.setItem("ga_users",JSON.stringify(U))}catch(e){}}
async function hsh(pw,salt){var t=salt+"|"+pw;if(window.crypto&&crypto.subtle){var b=await crypto.subtle.digest("SHA-256",new TextEncoder().encode(t));return Array.from(new Uint8Array(b)).map(function(x){return x.toString(16).padStart(2,"0")}).join("")}var h=5381;for(var i=0;i<t.length;i++)h=(h*33^t.charCodeAt(i))>>>0;return "x"+h}
function logout(){try{localStorage.removeItem("ga_cur")}catch(e){}me=null;cur=null;welcome()}
function welcome(msg,mode){
 mode=mode||"l";var R=mode=="r";
 app.innerHTML='<div class="sw" style="min-height:0;padding:18px 0 6px"><div><div class="em" style="font-size:3rem">🎯</div><div class="logo" style="font-size:2.2rem">গণিত অ্যারেনা</div><div class="mu">শেখো, লড়ো, র‍্যাংকে ওঠো</div></div></div>'+
 '<div class="card"><div class="row" style="margin-bottom:8px"><button class="btn'+(R?' g':'')+'" id="tl" style="flex:1">লগইন</button><button class="btn'+(R?'':' g')+'" id="tr" style="flex:1">রেজিস্ট্রেশন</button></div>'+
 '<input id="un" maxlength="16" autocomplete="username" placeholder="ইউজারনেম (ইংরেজি অক্ষর/সংখ্যা)"><input id="pw" type="password" autocomplete="'+(R?'new-password':'current-password')+'" placeholder="পাসওয়ার্ড (কমপক্ষে ৬ অক্ষর)">'+
 (R?'<input id="p2" type="password" autocomplete="new-password" placeholder="পাসওয়ার্ড আবার লেখো"><b>গোপনীয়তা নীতি</b><div class="pol">• ইউজারনেম, পাসওয়ার্ড, অ্যাভাটার, XP ও স্কোর এই ডিভাইসের ব্রাউজারে সংরক্ষিত হয়।<br>• পাসওয়ার্ড সরাসরি রাখা হয় না, শুধু এনক্রিপ্টেড হ্যাশ থাকে।<br>• ইমেইল বা ফোন নম্বর নেওয়া হয় না।<br>• তোমার তথ্য এই ডিভাইসের বাইরে কোথাও পাঠানো হয় না।<br>• নাম, অ্যাভাটার ও XP এই ডিভাইসের লিডারবোর্ডে দেখা যায়।</div><label style="display:flex;gap:8px;align-items:center"><input type="checkbox" id="ag" style="width:auto;margin:0"> আমি গোপনীয়তা নীতিতে সম্মত</label>':'')+
 '<div id="wm" class="fb no" style="'+(msg?'':'display:none')+'">'+esc(msg||'')+'</div><p><button class="btn" id="go" style="width:100%">'+(R?'অ্যাকাউন্ট তৈরি করো':'লগইন করো')+'</button></p></div>';
 var $=function(i){return document.getElementById(i)};
 $("tl").onclick=function(){welcome("","l")};$("tr").onclick=function(){welcome("","r")};
 $("go").onclick=async function(){
  var u=$("un").value.trim().toLowerCase(),w=$("pw").value,U=users(),err=function(m){welcome(m,mode)};
  if(!/^[a-z0-9_]{3,16}$/.test(u))return err("ইউজারনেম ৩–১৬ অক্ষরের, শুধু ইংরেজি ছোট অক্ষর, সংখ্যা বা _ হতে হবে।");
  if(w.length<6)return err("পাসওয়ার্ড কমপক্ষে ৬ অক্ষরের হতে হবে।");
  if(R){
   if(w!==$("p2").value)return err("দুটি পাসওয়ার্ড মেলেনি।");
   if(!$("ag").checked)return err("এগিয়ে যেতে গোপনীয়তা নীতিতে সম্মত হও।");
   if(U[u])return err("এই ইউজারনেম আগেই নেওয়া হয়েছে।");
   var sl=Math.random().toString(36).slice(2);U[u]={s:sl,h:await hsh(w,sl),p:null};putUsers(U);
   cur=u;localStorage.setItem("ga_cur",u);setup();
  }else{
   if(!U[u]||U[u].h!==await hsh(w,U[u].s))return err("ইউজারনেম বা পাসওয়ার্ড ভুল।");
   cur=u;localStorage.setItem("ga_cur",u);me=U[u].p;
   if(me)home();else setup();
  }
 };
}
function setup(edit){
 var t=edit?me:{name:cur||"",face:FACES[0],bg:BGS[0],acc:"",xp:0,solved:0,wins:0,games:0};
 function draw(){
  app.innerHTML='<h1>'+(edit?'প্রোফাইল সম্পাদনা':'অ্যাভাটার ও প্রোফাইল বানাও 🎯')+'</h1><div class="card"><div class="row">'+av(t)+'<div style="flex:1"><input id="nm" maxlength="16" placeholder="তোমার নাম / ইউজারনেম" value="'+esc(t.name)+'"></div></div>'+
  '<p class="mu">চেহারা</p>'+FACES.map(function(f,i){return '<span class="opt'+(t.face==f?' on':'')+'" data-k="face" data-v="'+f+'">'+f+'</span>'}).join('')+
  '<p class="mu">রং</p>'+BGS.map(function(c){return '<span class="opt'+(t.bg==c?' on':'')+'" data-k="bg" data-v="'+c+'" style="background:'+c+'"></span>'}).join('')+
  '<p class="mu">অ্যাক্সেসরি</p>'+ACCS.map(function(a){return '<span class="opt'+(t.acc==a?' on':'')+'" data-k="acc" data-v="'+a+'">'+(a||'✖')+'</span>'}).join('')+
  '<p><button class="btn" id="ok">'+(edit?'সংরক্ষণ':'শুরু করো')+'</button> '+(edit?'<button class="btn g" id="bk">পিছনে</button>':'')+'</p></div>';
  var nm=document.getElementById("nm");nm.oninput=function(){t.name=nm.value};
  app.querySelectorAll(".opt").forEach(function(o){o.onclick=function(){t[o.dataset.k]=o.dataset.v;draw()}});
  document.getElementById("ok").onclick=function(){if(!t.name.trim()){nm.focus();return}t.name=t.name.trim();me=t;save();home()};
  if(edit)document.getElementById("bk").onclick=home;
 }draw();
}
var BADGES=[{i:"🌱",t:"প্রথম সমাধান",f:function(m){return m.solved>=1}},{i:"🎯",t:"১০টি সমাধান",f:function(m){return m.solved>=10}},{i:"💯",t:"৫০টি সমাধান",f:function(m){return m.solved>=50}},{i:"🔥",t:"৩ দিনের স্ট্রিক",f:function(m){return (m.streak||0)>=3}},{i:"⚔️",t:"প্রথম জয়",f:function(m){return m.wins>=1}},{i:"👑",t:"লেভেল ৫",f:function(m){return m.xp>=400}}];
/* নতুন মোড যোগ করতে এই তালিকায় এক লাইন যোগ করলেই হোমে কার্ড চলে আসবে */
var MODES=[{ic:"📘",t:"অনুশীলন",d:"NCTB অধ্যায়ভিত্তিক",fn:function(){chapters()}},{ic:"📝",t:"বোর্ড ধাঁচ",d:"প্রতিবার নতুন (AI)",fn:function(){boardAI()}},{ic:"📅",t:"আজকের চ্যালেঞ্জ",d:function(){return me.dl==today()?"✅ আজ সম্পন্ন":"৫টি প্রশ্ন · দ্বিগুণ XP"},fn:function(){daily()}},{ic:"⚔️",t:"ব্যাটেল",d:"রোবোর সাথে লড়াই",fn:function(){battleMenu()}}];
var TITLES=["শিক্ষানবিশ","অনুসন্ধানী","গণিতপ্রেমী","সমাধানকারী","গণিত যোদ্ধা","গণিত গুরু"];
function today(){return new Date().toLocaleDateString("en-CA")}
function touch(){var y=new Date(Date.now()-864e5).toLocaleDateString("en-CA");if(me.last!==today()){me.streak=me.last===y?(me.streak||0)+1:1;me.last=today()}}
function track(c,r){me.st=me.st||{};var a=me.st[c]=me.st[c]||[0,0];a[1]++;if(r)a[0]++;touch()}
function nv(c){var T=[["h","🏠","হোম"],["p","📘","অনুশীলন"],["b","⚔️","ব্যাটেল"],["r","🏆","র‍্যাংক"]];return '<div class="nav">'+T.map(function(t){return '<button class="'+(t[0]==c?'on':'')+'" onclick="go(\''+t[0]+'\')">'+t[1]+'<br><small>'+t[2]+'</small></button>'}).join('')+'</div>'}
function go(k){({h:home,p:chapters,b:battleMenu,r:board})[k]()}
function home(){
 me.st=me.st||{};var nx=me.xp%100,weak=null,wa=2;
 Object.keys(me.st).forEach(function(c){var t=me.st[c];if(t[1]>=2&&t[0]/t[1]<wa){wa=t[0]/t[1];weak=c}});
 var bd=BADGES.map(function(b){return '<span title="'+b.t+'" style="font-size:1.6rem;opacity:'+(b.f(me)?1:.22)+'">'+b.i+'</span>'}).join(' ');
 var ms=Object.keys(me.st).map(function(c){var t=me.st[c],q=Math.round(t[0]/t[1]*100);return '<div class="row sp mu" style="font-size:.9rem"><span>'+esc(c)+'</span><span>'+bn(q)+'%</span></div><div class="bar" style="margin:2px 0 8px"><i style="width:'+q+'%"></i></div>'}).join('');
 app.innerHTML='<div class="card"><div class="row">'+av(me)+'<div style="flex:1"><h2 style="margin:0">'+esc(me.name)+'</h2><div class="mu">'+TITLES[Math.min(5,lv()-1)]+' · লেভেল '+bn(lv())+' · '+bn(me.xp)+' XP</div><div class="bar" style="margin-top:8px"><i style="width:'+nx+'%"></i></div></div></div>'+
 '<div class="row sp" style="margin-top:12px"><span>🔥 '+bn(me.streak||0)+' দিনের স্ট্রিক</span><span class="mu">সমাধান '+bn(me.solved)+' · জয় '+bn(me.wins)+'</span></div><div style="margin-top:8px">'+bd+'</div></div>'+
 '<div class="grid">'+MODES.map(function(m,i){return '<button class="tile" data-i="'+i+'">'+m.ic+'<b>'+m.t+'</b><small>'+(typeof m.d=="function"?m.d():m.d)+'</small></button>'}).join('')+'</div>'+
 (weak?'<p><button class="btn g" id="wk" style="width:100%">🎯 দুর্বল অধ্যায় ঝালাই: '+esc(weak)+'</button></p>':'')+
 (ms?'<div class="card" style="margin-top:12px"><b>অধ্যায়ভিত্তিক দক্ষতা</b><div style="margin-top:8px">'+ms+'</div></div>':'')+
 '<p class="row"><button class="btn g" id="ed">✏️ প্রোফাইল</button><button class="btn g" id="lo">লগআউট</button></p><p class="row"><button class="btn g" id="bx">⬇️ ব্যাকআপ</button><button class="btn g" id="bi">⬆️ পুনরুদ্ধার</button><input type="file" id="bf" accept=".json" style="display:none"></p>'+nv("h");
 app.querySelectorAll(".tile").forEach(function(b){b.onclick=MODES[b.dataset.i].fn});
 if(weak)document.getElementById("wk").onclick=function(){run(BANK.filter(function(x){return x.c==weak}),weak)};
 document.getElementById("ed").onclick=function(){setup(true)};
 document.getElementById("lo").onclick=function(){logout()};
 document.getElementById("bx").onclick=function(){var a=document.createElement("a");a.href=URL.createObjectURL(new Blob([JSON.stringify(users())],{type:"application/json"}));a.download="math-arena-backup.json";a.click()};
 var bf=document.getElementById("bf");document.getElementById("bi").onclick=function(){bf.click()};
 bf.onchange=function(){var r=new FileReader();r.onload=function(){try{var o=JSON.parse(r.result),U=users();Object.keys(o).forEach(function(k){if(o[k]&&o[k].h&&o[k].s)U[k]=o[k]});putUsers(U);me=U[cur].p;alert("পুনরুদ্ধার সম্পন্ন");home()}catch(e){alert("ফাইলটি সঠিক নয়")}};r.readAsText(bf.files[0])};
}
function daily(){
 if(me.dl==today()){app.innerHTML='<div class="card">✅ আজকের চ্যালেঞ্জ সম্পন্ন! কাল আবার এসো।</div>'+nv("h");return}
 var seed=+today().replace(/-/g,""),rnd=function(){seed=(seed*1664525+1013904223)%4294967296;return seed/4294967296},pool=BANK.slice(),it=[];
 for(var k=0;k<5;k++)it.push(pool.splice(Math.floor(rnd()*pool.length),1)[0]);
 me.dl=today();save();run(it,"আজকের চ্যালেঞ্জ",{mult:2});
}
function botBattle(){
 var pool=BANK.slice(),it=[],opp={name:"🤖 রোবো",n:0},pr=Math.min(.8,.4+lv()*.04);
 for(var k=0;k<5;k++)it.push(pool.splice(Math.floor(Math.random()*pool.length),1)[0]);
 run(it,"ব্যাটেল",{battle:1,opp:opp,onAns:function(){if(Math.random()<pr)opp.n++},onFinish:function(ok){
  var w=ok>opp.n?1:ok<opp.n?-1:0;me.games++;if(w>0){me.wins++;me.xp+=50}save();
  app.innerHTML='<div class="card"><div class="big">'+(w>0?'🏆 তুমি জিতেছ! +৫০ XP':w<0?'😅 রোবো জিতেছে':'🤝 ড্র')+'</div><p style="text-align:center">তুমি '+bn(ok)+' – '+bn(opp.n)+' রোবো</p><p style="text-align:center"><button class="btn" id="hm">হোমে ফিরো</button></p></div>';
  document.getElementById("hm").onclick=home}});
}
function chapters(){
 app.innerHTML='<h1>অধ্যায় বাছাই করো</h1><div class="grid">'+CH.map(function(c,i){return '<button class="tile" data-i="'+i+'"><b>'+esc(c)+'</b><small>'+bn(BANK.filter(function(b){return b.c==c}).length)+'টি প্রশ্ন</small></button>'}).join('')+'</div>'+nv("p");
 app.querySelectorAll(".tile").forEach(function(b){b.onclick=function(){var c=CH[b.dataset.i];run(BANK.filter(function(x){return x.c==c}),c)}});
}
function run(items,title,opts){
 opts=opts||{};var i=0,ok=0,done=false;
 function show(){
  if(i>=items.length){fin();return}
  var q=items[i];
  app.innerHTML='<div class="row sp mu"><span>'+esc(title)+'</span><span>'+bn(i+1)+'/'+bn(items.length)+(opts.opp?' · ⚔️ '+esc(opts.opp.name)+': '+bn(opts.opp.n||0)+'':'')+'</span></div><div class="bar" style="margin:8px 0"><i style="width:'+(i/items.length*100)+'%"></i></div><div class="card"><div class="q">'+esc(q.q)+'</div><input id="an" inputmode="decimal" placeholder="উত্তর লেখো" autocomplete="off"><div id="fb"></div><p class="row"><button class="btn" id="go">জমা দাও</button></p></div>';
  var an=document.getElementById("an"),go=document.getElementById("go"),fb=document.getElementById("fb"),sub=false;an.focus();
  function act(){
   if(sub){i++;show();return}
   var v=parseFloat(en(an.value));if(isNaN(v)){an.focus();return}
   sub=true;var r=Math.abs(v-Number(q.a))<1e-6;track(q.c,r);
   var g=(opts.battle?5:10)*(opts.mult||1);if(r){ok++;me.xp+=g;me.solved++;fb.className="fb ok";fb.textContent="✅ সঠিক! +"+bn(g)+" XP"}
   else{fb.className="fb no";fb.textContent="❌ সঠিক উত্তর: "+bn(q.a)+(q.h?" — ইঙ্গিত: "+q.h:"")}
   an.disabled=true;go.textContent=i+1>=items.length?"শেষ":"পরের প্রশ্ন";if(opts.onAns)opts.onAns(ok,i+1);save();
  }
  go.onclick=act;an.onkeydown=function(e){if(e.key=="Enter")act()};
 }
 function fin(){
  if(opts.onFinish){opts.onFinish(ok);return}
  app.innerHTML='<div class="card"><div class="big">🎉 '+bn(ok)+'/'+bn(items.length)+'</div><p class="mu" style="text-align:center">মোট '+bn(me.xp)+' XP · লেভেল '+bn(lv())+'</p><p style="text-align:center"><button class="btn" id="hm">হোমে ফিরো</button></p></div>';
  document.getElementById("hm").onclick=home;
 }
 show();
}
function ri(a,b){return a+Math.floor(Math.random()*(b-a+1))}
function sup(n){return String(n).replace(/\d/g,function(d){return "⁰¹²³⁴⁵⁶⁷⁸⁹"[d]})}
/* নতুন ধরনের প্রশ্ন যোগ করতে GEN-এ একটি ফাংশন যোগ করো: {c:অধ্যায়, q:প্রশ্ন, a:সংখ্যা, h:ইঙ্গিত} */
var GEN=[
function(){var k=ri(1,9),n=100-k;return{c:"বীজগাণিতিক রাশি",q:bn(n)+"² = ?",a:n*n,h:"("+bn(100)+" − "+bn(k)+")² সূত্র ব্যবহার করো"}},
function(){var a=ri(2,9),b=ri(2,9);return{c:"বীজগাণিতিক রাশি",q:"a + b = "+bn(a+b)+" এবং ab = "+bn(a*b)+" হলে a² + b² = ?",a:a*a+b*b,h:"(a + b)² − ২ab"}},
function(){var x=ri(2,15),m=ri(2,9),k=ri(1,20);return{c:"এক চলকবিশিষ্ট সমীকরণ",q:bn(m)+"x + "+bn(k)+" = "+bn(m*x+k)+" হলে x = ?",a:x,h:"আগে "+bn(k)+" সরাও, তারপর "+bn(m)+" দিয়ে ভাগ করো"}},
function(){var r=ri(1,6),t=ri(r+1,9);return{c:"এক চলকবিশিষ্ট সমীকরণ",q:"x² − "+bn(r+t)+"x + "+bn(r*t)+" = ০ এর বড় বীজ কত?",a:t,h:"যোগফল "+bn(r+t)+", গুণফল "+bn(r*t)+" এমন দুটি সংখ্যা খোঁজো"}},
function(){var b=ri(2,3),m=ri(3,6),n=ri(2,5),k=ri(1,m+n-1);return{c:"সূচক ও লগারিদম",q:bn(b)+sup(m)+" × "+bn(b)+sup(n)+" ÷ "+bn(b)+sup(k)+" = ?",a:Math.pow(b,m+n-k),h:"গুণে ঘাত যোগ, ভাগে ঘাত বিয়োগ"}},
function(){var b=ri(2,5),e=ri(2,4);return{c:"সূচক ও লগারিদম",q:bn(b)+" ভিত্তিতে "+bn(Math.pow(b,e))+" এর লগারিদম কত?",a:e,h:bn(b)+" কত ঘাত হলে "+bn(Math.pow(b,e))+" হয়?"}},
function(){var a=ri(30,80),b=ri(30,80);return{c:"রেখা, কোণ ও ত্রিভুজ",q:"ত্রিভুজের দুই কোণ "+bn(a)+"° ও "+bn(b)+"° হলে তৃতীয় কোণ কত ডিগ্রি?",a:180-a-b,h:"তিন কোণের সমষ্টি "+bn(180)+"°"}},
function(){var x=ri(10,30),y=ri(10,30),z=ri(2,9);return{c:"সেট ও ফাংশন",q:"n(A) = "+bn(x)+", n(B) = "+bn(y)+", n(A ∩ B) = "+bn(z)+" হলে n(A ∪ B) = ?",a:x+y-z,h:"n(A) + n(B) − n(A ∩ B)"}},
function(){var m=ri(2,6),t=ri(2,9),k=ri(1,Math.min(9,m*t-1));return{c:"সেট ও ফাংশন",q:"f(x) = "+bn(m)+"x − "+bn(k)+" হলে f("+bn(t)+") = ?",a:m*t-k,h:"x-এর জায়গায় "+bn(t)+" বসাও"}},
function(){var a=ri(2,9),b=ri(2,12);return{c:"বাস্তব সংখ্যা",q:"√"+bn(a*a)+" + √"+bn(b*b)+" = ?",a:a+b,h:"প্রতিটি বর্গমূল আলাদা করে বের করো"}}
];
function boardAI(){
 var q=GEN[ri(0,GEN.length-1)]();
 run([q],"বোর্ড ধাঁচ · "+q.c,{onFinish:function(ok){
  app.innerHTML='<div class="card"><div class="big">'+(ok?'✅ দারুণ!':'💪 চালিয়ে যাও')+'</div><p class="row" style="justify-content:center"><button class="btn" id="nx">আরেকটি প্রশ্ন</button><button class="btn g" id="hm">হোম</button></p></div>';
  document.getElementById("nx").onclick=boardAI;document.getElementById("hm").onclick=home}});
}
function board(){
 var U=users(),L=Object.keys(U).filter(function(k){return U[k].p}).map(function(k){return Object.assign({u:k},U[k].p)}).sort(function(a,b){return b.xp-a.xp});
 app.innerHTML='<h1>🏆 লিডারবোর্ড</h1><div class="card">'+(L.map(function(p,i){var m=p.u==cur;return '<div class="lb" style="'+(m?'background:var(--soft);border-radius:10px;padding-left:6px':'')+'"><b>'+bn(i+1)+'</b>'+av(p)+'<div style="flex:1">'+esc(p.name)+(m?' (তুমি)':'')+'<div class="mu">জয় '+bn(p.wins||0)+' · 🔥 '+bn(p.streak||0)+'</div></div><b>'+bn(p.xp||0)+' XP</b></div>'}).join('')||'এখনও কেউ নেই।')+'</div><p class="mu">এই ডিভাইসের সব খেলোয়াড়ের র‍্যাংক।</p>'+nv("r");
}
function battleMenu(){
 app.innerHTML='<h1>⚔️ ব্যাটেল</h1><div class="card"><b>🤖 রোবোর সাথে লড়াই</b><p class="mu">৫টি প্রশ্ন, জিতলে +৫০ XP। তোমার লেভেল বাড়লে রোবোও কঠিন হয়।</p><button class="btn" id="bt">শুরু করো</button></div>'+nv("b");
 document.getElementById("bt").onclick=botBattle;
}
boot();
</script></body></html>

