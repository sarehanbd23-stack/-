# -<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>আলোর পথে – কুরআনের আয়াত ও হাদিস</title>
<link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Hind+Siliguri:wght@400;500;600;700&family=Tiro+Bangla&display=swap" rel="stylesheet">
<style>
:root{--bg:#f4f8f5;--card:#ffffff;--ink:#1d2b25;--muted:#667a70;--line:#dbe7df;--g:#0f6b4f;--g2:#1c9a73;--gold:#c99a2e;--shadow:0 8px 26px rgba(15,70,50,.12)}
body.dark{--bg:#0d1512;--card:#15221d;--ink:#e8f1ec;--muted:#93a89d;--line:#25372f;--g:#3fc59a;--g2:#2a9d78;--gold:#e0b64d;--shadow:0 8px 26px rgba(0,0,0,.5)}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
body{font-family:"Hind Siliguri","Noto Sans Bengali",system-ui,sans-serif;background:var(--bg);color:var(--ink);transition:background .3s,color .3s;line-height:1.6}
button,input{font:inherit;color:inherit}
button{cursor:pointer}
.wrap{max-width:860px;margin:0 auto;padding:0 16px}
header{position:relative;overflow:hidden;background:linear-gradient(160deg,#0b4f3b,#0f6b4f 55%,#1c9a73);color:#fff;text-align:center;padding:18px 16px 54px;border-radius:0 0 36px 36px}
header::before{content:"";position:absolute;inset:0;opacity:.13;background:
 conic-gradient(from 45deg at 50% 50%,#fff 0 25%,transparent 0 50%,#fff 0 75%,transparent 0) 0 0/46px 46px}
header::after{content:"☪";position:absolute;right:-18px;top:30px;font-size:9rem;opacity:.1;transform:rotate(-14deg)}
.top{position:relative;display:flex;justify-content:space-between;align-items:center;max-width:860px;margin:0 auto}
.brand{font-family:"Tiro Bangla",serif;font-size:1.35rem;font-weight:700;display:flex;gap:8px;align-items:center}
.ibtn{width:40px;height:40px;border-radius:50%;border:1px solid rgba(255,255,255,.4);background:rgba(255,255,255,.12);color:#fff;font-size:1.05rem}
.bism{position:relative;font-family:Amiri,serif;font-size:clamp(1.7rem,6vw,2.5rem);margin-top:26px;color:#f7e3a1}
header h1{position:relative;font-family:"Tiro Bangla",serif;font-size:clamp(2rem,7vw,3rem);margin-top:6px}
header p{position:relative;max-width:480px;margin:6px auto 0;opacity:.9}
.tools{margin-top:-28px;position:relative;z-index:2}
.search{display:flex;gap:8px;background:var(--card);border-radius:18px;box-shadow:var(--shadow);padding:8px 14px;align-items:center;border:1px solid var(--line)}
.search input{flex:1;border:0;background:transparent;outline:0;padding:8px 2px;font-size:1rem}
.tabs{display:flex;gap:8px;margin:14px 0;overflow-x:auto;padding-bottom:4px}
.tab{white-space:nowrap;padding:8px 16px;border-radius:999px;border:1px solid var(--line);background:var(--card);font-size:.95rem}
.tab.on{background:var(--g);border-color:var(--g);color:#fff}
body.dark .tab.on{color:#08211a}
.size{margin-left:auto;display:flex;gap:6px}
.size button{width:38px;height:36px;border-radius:10px;border:1px solid var(--line);background:var(--card)}
h2{font-family:"Tiro Bangla",serif;font-size:1.4rem;margin:22px 0 10px;color:var(--g)}
.daily{display:grid;gap:14px;grid-template-columns:1fr 1fr}
@media(max-width:700px){.daily{grid-template-columns:1fr}}
.card{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:18px 18px 14px;box-shadow:var(--shadow);position:relative;margin-bottom:14px}
.daily .card{margin:0}
.card::before{content:"";position:absolute;right:0;top:22px;bottom:22px;width:4px;border-radius:4px 0 0 4px;background:linear-gradient(var(--gold),var(--g2))}
.badge{display:inline-block;font-size:.78rem;padding:2px 11px;border-radius:999px;background:color-mix(in srgb,var(--g) 14%,transparent);color:var(--g);font-weight:600;margin-bottom:10px}
.badge.h{background:color-mix(in srgb,var(--gold) 20%,transparent);color:#9a7413}
body.dark .badge.h{color:var(--gold)}
.ar{font-family:Amiri,"Scheherazade New",serif;direction:rtl;text-align:right;font-size:var(--ar,1.7rem);line-height:2.2;color:var(--ink)}
.bn{margin-top:10px;font-size:1.02rem;border-top:1px dashed var(--line);padding-top:10px}
.ref{margin-top:8px;font-size:.85rem;color:var(--muted)}
.acts{display:flex;gap:8px;margin-top:10px}
.acts button{padding:6px 14px;border-radius:999px;border:1px solid var(--line);background:transparent;font-size:.88rem}
.acts button:active{background:var(--line)}
.fav.on{color:#d6336c;border-color:#d6336c}
.empty{text-align:center;color:var(--muted);padding:30px 10px}
.note{font-size:.84rem;color:var(--muted);background:var(--card);border:1px solid var(--line);border-radius:14px;padding:12px 14px;margin:18px 0}
footer{text-align:center;color:var(--muted);font-size:.85rem;padding:20px 0 40px}
.toast{position:fixed;left:50%;bottom:26px;transform:translateX(-50%) translateY(20px);background:var(--ink);color:var(--bg);padding:10px 18px;border-radius:999px;opacity:0;transition:.3s;pointer-events:none;font-size:.9rem;z-index:9}
.toast.show{opacity:1;transform:translateX(-50%)}
</style>
</head>
<body>

<header>
  <div class="top">
    <div class="brand">🌙 আলোর পথে</div>
    <button class="ibtn" id="theme" title="থিম বদলান">🌓</button>
  </div>
  <div class="bism">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</div>
  <h1>কুরআনের আয়াত ও হাদিস</h1>
  <p>জীবনকে আলোকিত করার মতো কিছু গুরুত্বপূর্ণ আয়াত ও সহিহ হাদিস</p>
</header>

<div class="wrap">
  <div class="tools">
    <div class="search">🔍<input id="q" type="search" placeholder="খুঁজুন… (যেমন: ধৈর্য, নিয়ত, বুখারি)"></div>
  </div>

  <h2>✨ আজকের বাণী</h2>
  <div class="daily" id="daily"></div>

  <div class="tabs" id="tabs">
    <button class="tab on" data-f="all">সব</button>
    <button class="tab" data-f="ayah">📖 আয়াত</button>
    <button class="tab" data-f="hadith">🕋 হাদিস</button>
    <button class="tab" data-f="fav">❤️ প্রিয়</button>
    <div class="size"><button id="ar-" title="আরবি ছোট">A−</button><button id="ar+" title="আরবি বড়">A+</button></div>
  </div>

  <div id="list"></div>

  <div class="note">📌 বাংলা অংশটি আয়াত ও হাদিসের ভাবার্থ, আক্ষরিক অনুবাদ নয়। হাদিস নম্বর প্রচলিত সংস্করণ অনুযায়ী দেওয়া, সংস্করণভেদে সামান্য আলাদা হতে পারে। প্রচার বা প্রকাশের আগে আরবি পাঠ ও অনুবাদ নির্ভরযোগ্য মুসহাফ ও হাদিসগ্রন্থ বা আলেমের সাহায্যে মিলিয়ে নিন।</div>
  <footer>আল্লাহ আমাদের সবাইকে কুরআন ও সুন্নাহ অনুযায়ী চলার তাওফিক দিন 🤲</footer>
</div>
<div class="toast" id="toast"></div>

<script>
(function(){
"use strict";
/* ============ কনটেন্ট – এখানে নতুন আয়াত/হাদিস যোগ করতে পারেন ============ */
var DATA=[
{t:"ayah",ar:"اللَّهُ لَا إِلَٰهَ إِلَّا هُوَ الْحَيُّ الْقَيُّومُ ۚ لَا تَأْخُذُهُ سِنَةٌ وَلَا نَوْمٌ ۚ لَهُ مَا فِي السَّمَاوَاتِ وَمَا فِي الْأَرْضِ ۗ مَنْ ذَا الَّذِي يَشْفَعُ عِنْدَهُ إِلَّا بِإِذْنِهِ ۚ يَعْلَمُ مَا بَيْنَ أَيْدِيهِمْ وَمَا خَلْفَهُمْ ۖ وَلَا يُحِيطُونَ بِشَيْءٍ مِنْ عِلْمِهِ إِلَّا بِمَا شَاءَ ۚ وَسِعَ كُرْسِيُّهُ السَّمَاوَاتِ وَالْأَرْضَ ۖ وَلَا يَئُودُهُ حِفْظُهُمَا ۚ وَهُوَ الْعَلِيُّ الْعَظِيمُ",
 bn:"আল্লাহ ছাড়া কোনো ইলাহ নেই; তিনি চিরঞ্জীব, সবকিছুর ধারক। তন্দ্রা ও নিদ্রা তাঁকে স্পর্শ করে না। আসমান ও জমিনে যা কিছু আছে সবই তাঁর। তাঁর অনুমতি ছাড়া কে তাঁর কাছে সুপারিশ করতে পারে? তিনি মানুষের সামনের ও পেছনের সবকিছু জানেন। তিনি যতটুকু চান, ততটুকু ছাড়া তাঁর জ্ঞানের কিছুই কেউ আয়ত্ত করতে পারে না। তাঁর কুরসি আসমান ও জমিন জুড়ে বিস্তৃত, এ দুটির সংরক্ষণ তাঁকে ক্লান্ত করে না। তিনি সুউচ্চ, মহান।",ref:"সূরা আল-বাকারা, ২:২৫৫ (আয়াতুল কুরসি)"},
{t:"ayah",ar:"فَإِنَّ مَعَ الْعُسْرِ يُسْرًا ۝ إِنَّ مَعَ الْعُسْرِ يُسْرًا",bn:"নিশ্চয়ই কষ্টের সাথে স্বস্তি আছে। নিশ্চয়ই কষ্টের সাথে স্বস্তি আছে।",ref:"সূরা আল-ইনশিরাহ, ৯৪:৫–৬"},
{t:"ayah",ar:"الَّذِينَ آمَنُوا وَتَطْمَئِنُّ قُلُوبُهُمْ بِذِكْرِ اللَّهِ ۗ أَلَا بِذِكْرِ اللَّهِ تَطْمَئِنُّ الْقُلُوبُ",bn:"যারা ঈমান এনেছে এবং আল্লাহর স্মরণে যাদের অন্তর প্রশান্ত হয়। জেনে রাখো, আল্লাহর স্মরণেই অন্তর প্রশান্তি লাভ করে।",ref:"সূরা আর-রাদ, ১৩:২৮"},
{t:"ayah",ar:"لَا يُكَلِّفُ اللَّهُ نَفْسًا إِلَّا وُسْعَهَا",bn:"আল্লাহ কোনো মানুষের ওপর তার সাধ্যের বাইরে দায়িত্ব চাপিয়ে দেন না।",ref:"সূরা আল-বাকারা, ২:২৮৬ (অংশ)"},
{t:"ayah",ar:"وَمَنْ يَتَّقِ اللَّهَ يَجْعَلْ لَهُ مَخْرَجًا ۝ وَيَرْزُقْهُ مِنْ حَيْثُ لَا يَحْتَسِبُ ۚ وَمَنْ يَتَوَكَّلْ عَلَى اللَّهِ فَهُوَ حَسْبُهُ",bn:"যে আল্লাহকে ভয় করে, আল্লাহ তার জন্য উত্তরণের পথ বের করে দেন এবং তাকে এমন উৎস থেকে রিজিক দেন যা সে কল্পনাও করে না। যে আল্লাহর ওপর ভরসা করে, তার জন্য আল্লাহই যথেষ্ট।",ref:"সূরা আত-তালাক, ৬৫:২–৩ (অংশ)"},
{t:"ayah",ar:"قُلْ يَا عِبَادِيَ الَّذِينَ أَسْرَفُوا عَلَىٰ أَنْفُسِهِمْ لَا تَقْنَطُوا مِنْ رَحْمَةِ اللَّهِ ۚ إِنَّ اللَّهَ يَغْفِرُ الذُّنُوبَ جَمِيعًا ۚ إِنَّهُ هُوَ الْغَفُورُ الرَّحِيمُ",bn:"বলুন, হে আমার বান্দারা, যারা নিজেদের ওপর বাড়াবাড়ি (গুনাহ) করেছ, তোমরা আল্লাহর রহমত থেকে নিরাশ হয়ো না। নিশ্চয়ই আল্লাহ সমস্ত গুনাহ ক্ষমা করে দেন। তিনিই ক্ষমাশীল, পরম দয়ালু।",ref:"সূরা আয-যুমার, ৩৯:৫৩"},
{t:"ayah",ar:"يَا أَيُّهَا الَّذِينَ آمَنُوا اسْتَعِينُوا بِالصَّبْرِ وَالصَّلَاةِ ۚ إِنَّ اللَّهَ مَعَ الصَّابِرِينَ",bn:"হে ঈমানদারগণ, ধৈর্য ও নামাজের মাধ্যমে সাহায্য প্রার্থনা করো। নিশ্চয়ই আল্লাহ ধৈর্যশীলদের সাথে আছেন।",ref:"সূরা আল-বাকারা, ২:১৫৩"},
{t:"ayah",ar:"فَاذْكُرُونِي أَذْكُرْكُمْ وَاشْكُرُوا لِي وَلَا تَكْفُرُونِ",bn:"তোমরা আমাকে স্মরণ করো, আমিও তোমাদের স্মরণ করব। আমার শোকর আদায় করো এবং অকৃতজ্ঞ হয়ো না।",ref:"সূরা আল-বাকারা, ২:১৫২"},
{t:"ayah",ar:"إِنَّ أَكْرَمَكُمْ عِنْدَ اللَّهِ أَتْقَاكُمْ",bn:"নিশ্চয়ই আল্লাহর কাছে তোমাদের মধ্যে সবচেয়ে সম্মানিত সেই, যে সবচেয়ে বেশি তাকওয়া অবলম্বনকারী।",ref:"সূরা আল-হুজুরাত, ৪৯:১৩ (অংশ)"},
{t:"ayah",ar:"قُلْ هُوَ اللَّهُ أَحَدٌ ۝ اللَّهُ الصَّمَدُ ۝ لَمْ يَلِدْ وَلَمْ يُولَدْ ۝ وَلَمْ يَكُن لَّهُ كُفُوًا أَحَدٌ",bn:"বলুন, তিনি আল্লাহ, এক ও অদ্বিতীয়। আল্লাহ অমুখাপেক্ষী। তিনি কাউকে জন্ম দেননি এবং তাঁকেও জন্ম দেওয়া হয়নি। আর তাঁর সমকক্ষ কেউ নেই।",ref:"সূরা আল-ইখলাস, ১১২:১–৪"},

{t:"hadith",ar:"إِنَّمَا الْأَعْمَالُ بِالنِّيَّاتِ، وَإِنَّمَا لِكُلِّ امْرِئٍ مَا نَوَى",bn:"সমস্ত কাজের ফলাফল নির্ভর করে নিয়তের ওপর। প্রত্যেক ব্যক্তি তা-ই পাবে, যা সে নিয়ত করেছে।",ref:"সহিহ বুখারি, ১; সহিহ মুসলিম, ১৯০৭ (উমর ইবনুল খাত্তাব রা.)"},
{t:"hadith",ar:"الْمُسْلِمُ مَنْ سَلِمَ الْمُسْلِمُونَ مِنْ لِسَانِهِ وَيَدِهِ",bn:"প্রকৃত মুসলিম সে, যার জিহ্বা ও হাত থেকে অন্য মুসলিমরা নিরাপদ থাকে।",ref:"সহিহ বুখারি, ১০; সহিহ মুসলিম, ৪০ (আব্দুল্লাহ ইবনে আমর রা.)"},
{t:"hadith",ar:"لَا يُؤْمِنُ أَحَدُكُمْ حَتَّى يُحِبَّ لِأَخِيهِ مَا يُحِبُّ لِنَفْسِهِ",bn:"তোমাদের কেউ প্রকৃত ঈমানদার হতে পারবে না, যতক্ষণ না সে নিজের জন্য যা পছন্দ করে, তার ভাইয়ের জন্যও তা-ই পছন্দ করে।",ref:"সহিহ বুখারি, ১৩; সহিহ মুসলিম, ৪৫ (আনাস রা.)"},
{t:"hadith",ar:"خَيْرُكُمْ مَنْ تَعَلَّمَ الْقُرْآنَ وَعَلَّمَهُ",bn:"তোমাদের মধ্যে সর্বোত্তম সেই ব্যক্তি, যে কুরআন শেখে এবং অন্যকে শেখায়।",ref:"সহিহ বুখারি, ৫০২৭ (উসমান ইবনে আফফান রা.)"},
{t:"hadith",ar:"الدِّينُ النَّصِيحَةُ",bn:"দ্বীন হলো কল্যাণ কামনা।",ref:"সহিহ মুসলিম, ৫৫ (তামিম আদ-দারি রা.)"},
{t:"hadith",ar:"تَبَسُّمُكَ فِي وَجْهِ أَخِيكَ لَكَ صَدَقَةٌ",bn:"তোমার ভাইয়ের সামনে তোমার মুচকি হাসিও তোমার জন্য সদকা।",ref:"জামে আত-তিরমিজি, ১৯৫৬ (আবু যার রা.)"},
{t:"hadith",ar:"مَنْ كَانَ يُؤْمِنُ بِاللَّهِ وَالْيَوْمِ الْآخِرِ فَلْيَقُلْ خَيْرًا أَوْ لِيَصْمُتْ",bn:"যে আল্লাহ ও আখিরাতের দিনে বিশ্বাস রাখে, সে যেন ভালো কথা বলে, অথবা চুপ থাকে।",ref:"সহিহ বুখারি, ৬০১৮; সহিহ মুসলিম, ৪৭ (আবু হুরাইরা রা.)"},
{t:"hadith",ar:"الطُّهُورُ شَطْرُ الْإِيمَانِ",bn:"পবিত্রতা ঈমানের অর্ধেক।",ref:"সহিহ মুসলিম, ২২৩ (আবু মালিক আল-আশআরি রা.)"},
{t:"hadith",ar:"أَحَبُّ الْأَعْمَالِ إِلَى اللَّهِ أَدْوَمُهَا وَإِنْ قَلَّ",bn:"আল্লাহর কাছে সবচেয়ে প্রিয় আমল সেটি, যা নিয়মিত করা হয়, তা পরিমাণে অল্প হলেও।",ref:"সহিহ বুখারি, ৬৪৬৪; সহিহ মুসলিম, ৭৮৩ (আয়িশা রা.)"},
{t:"hadith",ar:"مَنْ لَا يَرْحَمْ لَا يُرْحَمْ",bn:"যে দয়া করে না, তাকে দয়া করা হয় না।",ref:"সহিহ বুখারি, ৫৯৯৭ (জারির ইবনে আব্দুল্লাহ রা.)"}
];
/* ============================================================== */

var $=function(i){return document.getElementById(i)};
var BN="০১২৩৪৫৬৭৮৯",bn=function(n){return String(n).replace(/\d/g,function(d){return BN[d]})};
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function toast(m){var t=$("toast");t.textContent=m;t.classList.add("show");clearTimeout(toast._t);toast._t=setTimeout(function(){t.classList.remove("show")},1800)}
function get(k,d){try{var v=localStorage.getItem(k);return v===null?d:JSON.parse(v)}catch(e){return d}}
function set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}

DATA.forEach(function(d,i){d.id=i});
var favs=get("nn:fav",[]),filter="all",query="",arSize=get("nn:ar",1.7);

/* থিম */
function dark(on){document.body.classList.toggle("dark",on);set("nn:dark",on)}
dark(get("nn:dark",false));
$("theme").onclick=function(){dark(!document.body.classList.contains("dark"))};

/* আরবি অক্ষরের মাপ */
function applySize(){document.documentElement.style.setProperty("--ar",arSize+"rem")}
applySize();
$("ar+").onclick=function(){arSize=Math.min(3,arSize+.2);set("nn:ar",arSize);applySize()};
$("ar-").onclick=function(){arSize=Math.max(1.2,arSize-.2);set("nn:ar",arSize);applySize()};

function card(d){
  var f=favs.indexOf(d.id)>-1;
  return '<div class="card"><span class="badge '+(d.t==="hadith"?"h":"")+'">'+(d.t==="hadith"?"🕋 হাদিস":"📖 আয়াত")+'</span>'+
    '<div class="ar" lang="ar">'+esc(d.ar)+'</div><div class="bn">'+esc(d.bn)+'</div><div class="ref">— '+esc(d.ref)+'</div>'+
    '<div class="acts"><button data-a="copy" data-id="'+d.id+'">📋 কপি</button><button data-a="share" data-id="'+d.id+'">📤 শেয়ার</button>'+
    '<button class="fav'+(f?" on":"")+'" data-a="fav" data-id="'+d.id+'">'+(f?"❤️ প্রিয়":"🤍 প্রিয়")+'</button></div></div>';
}
function render(){
  var q=query.trim().toLowerCase();
  var items=DATA.filter(function(d){
    if(filter==="ayah"||filter==="hadith"){if(d.t!==filter)return false}
    if(filter==="fav"&&favs.indexOf(d.id)<0)return false;
    return !q||(d.bn+" "+d.ref+" "+d.ar).toLowerCase().indexOf(q)>-1;
  });
  $("list").innerHTML=items.length?items.map(card).join(""):'<div class="empty">'+(filter==="fav"&&!q?"এখনো কোনো প্রিয় নেই। কার্ডের নিচে 🤍 চাপুন।":"কিছু পাওয়া যায়নি 🔎")+'</div>';
}
function daily(){
  var day=Math.floor(Date.now()/864e5),A=DATA.filter(function(d){return d.t==="ayah"}),H=DATA.filter(function(d){return d.t==="hadith"});
  $("daily").innerHTML=card(A[day%A.length])+card(H[day%H.length]);
}
function text(d){return d.ar+"\n\n"+d.bn+"\n— "+d.ref}
document.addEventListener("click",function(e){
  var b=e.target.closest("[data-a]");
  if(b){
    var d=DATA[+b.dataset.id],a=b.dataset.a;
    if(a==="copy"){(navigator.clipboard?navigator.clipboard.writeText(text(d)):Promise.reject()).then(function(){toast("কপি হয়েছে ✅")},function(){toast("কপি করা যায়নি")})}
    else if(a==="share"){
      if(navigator.share)navigator.share({title:"আলোর পথে",text:text(d)}).catch(function(){});
      else if(navigator.clipboard)navigator.clipboard.writeText(text(d)).then(function(){toast("কপি হয়েছে, এবার পেস্ট করে শেয়ার করুন")});
    }else{
      var i=favs.indexOf(d.id);i>-1?favs.splice(i,1):favs.push(d.id);set("nn:fav",favs);
      toast(i>-1?"প্রিয় থেকে সরানো হয়েছে":"প্রিয়তে যোগ হয়েছে ❤️");render();daily();
    }
    return;
  }
  var t=e.target.closest(".tab");
  if(t){filter=t.dataset.f;Array.prototype.forEach.call(document.querySelectorAll(".tab"),function(x){x.classList.toggle("on",x===t)});render()}
});
$("q").addEventListener("input",function(){query=this.value;render()});
daily();render();
})();
</script>
</body>
</html>
