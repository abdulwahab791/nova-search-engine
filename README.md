# nova-search-engine
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NOVA Smart Search Engine | Document Intelligence System</title>
<style>
:root{--neon:#39FF14;--bg:#010501;--panel:rgba(4,18,7,.88);--line:rgba(57,255,20,.24);--text:#d6ffd0;--muted:#78a873;--glow:0 0 18px rgba(57,255,20,.35)}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:radial-gradient(ellipse at 50% -10%,#0b3010 0,transparent 55%),var(--bg);color:var(--text);font-family:Consolas,"Cascadia Mono","Courier New",monospace}
#matrix{position:fixed;inset:0;width:100%;height:100%;z-index:-1;opacity:.2;pointer-events:none}
button,input{font:inherit;color:inherit}
button{cursor:pointer;transition:.2s}
button:focus-visible,input:focus-visible{outline:2px solid var(--neon);outline-offset:2px}
.shell{max-width:1240px;margin:auto;padding:20px}
.panel{position:relative;background:var(--panel);border:1px solid var(--line);border-radius:6px;box-shadow:inset 0 0 30px rgba(57,255,20,.04)}
.panel:before,.panel:after{content:"";position:absolute;width:14px;height:14px;border:2px solid var(--neon);pointer-events:none}
.panel:before{left:-1px;top:-1px;border-right:0;border-bottom:0}
.panel:after{right:-1px;bottom:-1px;border-left:0;border-top:0}

header{display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap;padding-bottom:16px;border-bottom:1px solid var(--line)}
.brand{display:flex;align-items:center;gap:13px}
.logo{width:52px;height:52px;display:grid;place-items:center;color:var(--neon);filter:drop-shadow(0 0 7px var(--neon))}
.brand h1{margin:0;font-size:18px;letter-spacing:2px;color:var(--neon);text-shadow:var(--glow)}
.brand small{display:block;margin-top:4px;font-size:10px;letter-spacing:3px;color:var(--muted)}
.status{display:flex;align-items:center;gap:9px;border:1px solid var(--line);border-radius:30px;padding:8px 14px;font-size:11px;letter-spacing:1.5px}
.dot{width:9px;height:9px;border-radius:50%;background:var(--neon);box-shadow:0 0 12px var(--neon);animation:pulse 1.4s infinite}
@keyframes pulse{50%{opacity:.3;transform:scale(.75)}}

.hero{margin-top:20px;padding:30px}
.herotop{display:grid;grid-template-columns:1.3fr 1fr;gap:24px;align-items:center}
.hero h2{margin:0;font-size:clamp(25px,4vw,42px);line-height:1.15;color:#fff;text-shadow:0 0 22px rgba(57,255,20,.65)}
.tagline{color:var(--neon);letter-spacing:4px;font-size:13px;margin:14px 0 0}
.terminal{background:#000b02;border:1px solid var(--line);border-radius:5px;padding:14px 16px;font-size:12px;line-height:1.9;min-height:126px;color:#9dff8b;white-space:pre-wrap}
.cursor{display:inline-block;width:8px;height:14px;background:var(--neon);vertical-align:-2px;margin-left:3px;animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.searchbar{display:flex;align-items:center;gap:10px;margin-top:26px;padding:7px 7px 7px 16px;background:#000b02;border:2px solid var(--neon);border-radius:6px;box-shadow:var(--glow)}
.searchbar:focus-within{box-shadow:0 0 30px rgba(57,255,20,.6)}
.searchbar svg{flex:none;color:var(--neon)}
.searchbar input{flex:1;min-width:0;border:0;outline:0;background:transparent;padding:10px 4px;font-size:16px;caret-color:var(--neon)}
.searchbar input::placeholder{color:#557d52}
.searchbtn{border:0;border-radius:4px;background:var(--neon);color:#011500;font-weight:700;letter-spacing:2px;padding:13px 26px}
.searchbtn:hover{box-shadow:0 0 24px var(--neon);transform:translateY(-1px)}
.suggestions{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-top:14px;font-size:11px;color:var(--muted)}
.chip{background:rgba(57,255,20,.06);border:1px solid var(--line);border-radius:4px;padding:6px 10px;font-size:11px}
.chip:hover{border-color:var(--neon);box-shadow:var(--glow)}

.metrics{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin:16px 0}
.metric{display:flex;align-items:center;gap:16px;padding:18px;transition:.25s}
.metric:hover{transform:translateY(-4px);box-shadow:var(--glow)}
.metric svg{flex:none;color:var(--neon);filter:drop-shadow(0 0 6px var(--neon))}
.label{font-size:10px;letter-spacing:1.5px;color:var(--muted)}
.value{font-size:28px;font-weight:700;color:var(--neon);margin-top:3px}

.content{display:grid;grid-template-columns:minmax(0,1.6fr) minmax(0,1fr);gap:16px;align-items:start}
.section{padding:18px}
.head{display:flex;justify-content:space-between;align-items:center;gap:10px;border-bottom:1px solid var(--line);padding-bottom:11px;margin-bottom:12px}
.head h3{margin:0;font-size:13px;letter-spacing:1.5px}
.head h3:before{content:"> ";color:var(--neon)}
.hint{font-size:10px;color:var(--muted);letter-spacing:1px}
.empty{min-height:250px;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;gap:10px;font-size:12px;color:var(--muted)}
.empty strong{color:var(--text);font-size:15px}

.loader{min-height:250px;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:16px;font-size:12px;letter-spacing:2px}
.spinner{width:52px;height:52px;border-radius:50%;border:3px solid var(--line);border-top-color:var(--neon);animation:spin .7s linear infinite;box-shadow:var(--glow)}
@keyframes spin{to{transform:rotate(360deg)}}
.bar{width:min(240px,80%);height:4px;background:var(--line);overflow:hidden}
.bar i{display:block;height:100%;background:var(--neon);animation:load .65s ease forwards}
@keyframes load{from{width:0}to{width:100%}}

.result{border:1px solid var(--line);border-left:3px solid var(--neon);border-radius:4px;background:rgba(0,12,3,.9);padding:16px;margin-top:12px;animation:appear .45s ease both;transition:box-shadow .2s,transform .2s}
.result:hover{box-shadow:var(--glow);transform:translateX(3px)}
@keyframes appear{from{opacity:0;translate:0 14px}}
.resulttop{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap}
.result h4{margin:4px 0 0;font-size:15px}
.rank{font-size:11px;color:var(--neon);text-align:right}
.meter{width:120px;height:5px;background:var(--line);margin-top:6px;margin-left:auto}
.meter i{display:block;height:100%;background:var(--neon);box-shadow:0 0 8px var(--neon)}
.result p{font-size:12px;line-height:1.75;color:#b4dcae}
mark{background:rgba(57,255,20,.2);color:var(--neon);padding:0 2px}
.tags{display:flex;flex-wrap:wrap;gap:6px;align-items:center;font-size:10px;color:var(--muted)}
.tag{border:1px solid var(--line);color:var(--neon);padding:3px 8px;border-radius:3px}
.viewbtn{margin-top:13px;background:transparent;border:1px solid var(--neon);border-radius:4px;color:var(--neon);padding:8px 14px;font-size:11px;font-weight:700}
.viewbtn:hover{background:var(--neon);color:#011500;box-shadow:var(--glow)}

aside{display:grid;gap:16px}
.docrow{display:flex;align-items:center;gap:11px;width:100%;text-align:left;background:transparent;border:1px solid transparent;border-radius:4px;padding:10px;font-size:12px}
.docrow:hover,.docrow.active{border-color:var(--line);background:rgba(57,255,20,.07)}
.docrow.active{border-color:var(--neon)}
.docrow small{display:block;color:var(--muted);font-size:10px;margin-top:3px}
#documents{max-height:290px;overflow:auto}
.preview{margin-top:12px;border-top:1px dashed var(--line);padding-top:12px}
.preview p{font-size:11px;line-height:1.7;color:#b4dcae;margin:0 0 10px}
.words{display:flex;flex-wrap:wrap;gap:6px;max-height:130px;overflow:auto}
.index{max-height:200px}
.filter{width:100%;background:#000b02;border:1px solid var(--line);border-radius:4px;padding:10px;font-size:12px;margin-bottom:11px}

footer{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-top:20px;font-size:10px;letter-spacing:1px;color:var(--muted)}
.modal{display:none;position:fixed;inset:0;z-index:10;background:rgba(0,4,0,.88);padding:18px;align-items:center;justify-content:center}
.modal.show{display:flex}
.modalbox{width:min(720px,100%);max-height:85vh;overflow:auto;padding:22px;background:#031005;box-shadow:var(--glow);animation:appear .3s ease}
.modalbox h2{font-size:15px;margin:0;color:var(--neon)}
.modalbox pre{font:13px/1.9 Consolas,"Courier New",monospace;white-space:pre-wrap;overflow-wrap:anywhere}

@media(max-width:850px){.content,.herotop{grid-template-columns:1fr}}
@media(max-width:560px){
.shell{padding:12px}.hero{padding:18px}.brand h1{font-size:14px;letter-spacing:1px}.brand small{font-size:8px;letter-spacing:2px}
.searchbar{flex-wrap:wrap;padding:7px 10px}.searchbtn{width:100%}
.metrics{gap:8px}.metric{padding:12px 6px;justify-content:center;text-align:center}.metric svg{display:none}.label{font-size:8px;letter-spacing:.5px}.value{font-size:22px}
}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}#matrix{display:none}}
</style>
</head>
<body>
<canvas id="matrix" aria-hidden="true"></canvas>
<div class="shell">
<header>
  <div class="brand">
    <div class="logo">
      <svg width="50" height="50" viewBox="0 0 50 50" fill="none" stroke="currentColor" stroke-width="2.5" aria-label="NOVA logo"><path d="M25 2 45 13.5v23L25 48 5 36.5v-23z"/><path d="M17 34V16l16 18V16"/></svg>
    </div>
    <div><h1>NOVA SMART SEARCH ENGINE</h1><small>DOCUMENT INTELLIGENCE SYSTEM</small></div>
  </div>
  <div class="status"><span class="dot"></span>SYSTEM ONLINE</div>
</header>

<section class="panel hero">
  <div class="herotop">
    <div><h2>ACCESS THE<br>KNOWLEDGE NETWORK</h2><p class="tagline">Search. Discover. Analyze.</p></div>
    <div class="terminal"><span id="boot"></span><span class="cursor"></span></div>
  </div>
  <div class="searchbar">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><circle cx="10" cy="10" r="7"/><path d="m15.5 15.5 6 6"/></svg>
    <input id="query" type="text" placeholder="Enter one or more keywords..." autocomplete="off" aria-label="Search keywords">
    <button class="searchbtn" id="searchBtn">SEARCH</button>
  </div>
  <div class="suggestions"><span>TRY:</span><button class="chip" data-q="cybersecurity">cybersecurity</button><button class="chip" data-q="network">network</button><button class="chip" data-q="programming">programming</button><button class="chip" data-q="search engine">search engine</button><button class="chip" data-q="database">database</button><button class="chip" data-q="linux">linux</button><button class="chip" data-q="encryption">encryption</button></div>
</section>

<section class="metrics">
  <div class="panel metric"><svg width="34" height="34" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M6 2h9l4 4v16H6zM14 2v5h5M9 12h7M9 16h7"/></svg><div><div class="label">TOTAL DOCUMENTS</div><div class="value" id="docCount">0</div></div></div>
  <div class="panel metric"><svg width="34" height="34" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M9 3 7 21M17 3l-2 18M4 8h17M3 16h17"/></svg><div><div class="label">INDEXED KEYWORDS</div><div class="value" id="keyCount">0</div></div></div>
  <div class="panel metric"><svg width="34" height="34" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="4"/><path d="M12 1v5M12 18v5M1 12h5M18 12h5"/></svg><div><div class="label">SEARCH RESULTS</div><div class="value" id="hitCount">0</div></div></div>
</section>

<div class="content">
  <main class="panel section">
    <div class="head"><h3>SEARCH RESULTS</h3><div class="hint" id="resultLabel" aria-live="polite">AWAITING QUERY</div></div>
    <div id="results"><div class="empty"><strong>Terminal ready_</strong>Enter a keyword to scan the indexed documents.</div></div>
  </main>
  <aside>
    <section class="panel section">
      <div class="head"><h3>DOCUMENT EXPLORER</h3><div class="hint" id="fileCount"></div></div>
      <div id="documents"></div>
      <div class="preview" id="preview"></div>
    </section>
    <section class="panel section">
      <div class="head"><h3>KEYWORD INDEX</h3><div class="hint" id="indexCount"></div></div>
      <input class="filter" id="indexSearch" placeholder="Filter keywords..." aria-label="Filter keywords">
      <div class="words index" id="index"></div>
    </section>
  </aside>
</div>
<footer><span>NOVA // UNIVERSITY PROJECT</span><span>STANDALONE · OFFLINE · NO INSTALLATION</span></footer>
</div>

<div class="modal" id="modal" role="dialog" aria-modal="true">
  <div class="panel modalbox">
    <div class="head"><h2 id="modalTitle">Document preview</h2><button class="chip" id="closeModal">CLOSE ✕</button></div>
    <pre id="modalText"></pre>
  </div>
</div>

<script>
/* ===== Data and indexing (same as original) ===== */
const documents = ["Cybersecurity protects computer systems, networks, and data from digital attacks. Network security uses firewalls, encryption, and monitoring to reduce risks.", "Computer programming uses languages such as C++ and Python to build software. Data structures help organize information and algorithms solve problems efficiently.", "A smart search engine uses file indexing and keyword matching to find relevant documents. An inverted index stores each keyword with the document IDs where it appears.",
"Computer networks connect devices so they can share data and resources. Routers direct packets between networks, switches connect devices in a local network, and protocols such as TCP and IP control communication.",
"A database stores information in an organized form. MySQL and Oracle use SQL to insert, update, and retrieve data. Primary keys identify records and indexing makes database search faster.",
"An operating system manages computer hardware and software. It handles processes, memory, files, and devices. Linux and Windows are popular operating systems used on servers and personal computers.",
"Linux is an open source operating system widely used for servers and cybersecurity. The terminal lets users manage files, control permissions, and monitor network activity with commands.",
"Data structures such as arrays, linked lists, stacks, queues, trees, and hash tables store data in programs. Choosing the right structure improves search speed and memory use.",
"Encryption converts readable data into ciphertext to protect information. Symmetric encryption uses one shared key, while asymmetric encryption uses a public key and a private key.",
"Artificial intelligence allows computer systems to learn from data and make decisions. Machine learning is used in search engines, image recognition, and cybersecurity threat detection."];
const titles=["Cybersecurity Basics","Programming Fundamentals","Smart Search Engine","Computer Networks","Database Systems","Operating Systems","Linux Essentials","Data Structures","Encryption","Artificial Intelligence"];
const tokenize=s=>s.toLowerCase().match(/[a-z0-9]+/g)||[];
const index=new Map();
documents.forEach((doc,i)=>tokenize(doc).forEach(word=>{if(!index.has(word))index.set(word,new Set());index.get(word).add(i+1)}));

const $=id=>document.getElementById(id);
$("docCount").textContent=documents.length;
$("keyCount").textContent=index.size;
$("indexCount").textContent=index.size+" TERMS";
$("fileCount").textContent=documents.length+" FILES";

function esc(s){return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function highlight(text,words){return text.split(/([a-z0-9]+)/i).map(p=>words.includes(p.toLowerCase())?`<mark>${esc(p)}</mark>`:esc(p)).join("")}
/* Text around the first matching word */
function snippet(doc,words){
  const found=[...doc.matchAll(/[a-z0-9]+/gi)].find(m=>words.includes(m[0].toLowerCase()));
  let start=found?Math.max(0,found.index-60):0;
  if(start)start=doc.indexOf(" ",start)+1;
  const end=start+170;
  return (start?"…":"")+highlight(doc.slice(start,end),words)+(end<doc.length?"…":"");
}
function wordButton(word){
  const b=document.createElement("button");
  b.className="chip";b.textContent=word;
  b.onclick=()=>{$("query").value=word;search(word)};
  return b;
}

/* ===== Document explorer ===== */
documents.forEach((doc,i)=>{
  const row=document.createElement("button");
  row.className="docrow";
  row.innerHTML=`<span>▤</span><span>${titles[i]}<small>${tokenize(doc).length} words · Indexed</small></span>`;
  row.onclick=()=>selectDoc(i);
  $("documents").appendChild(row);
});
function selectDoc(i){
  document.querySelectorAll(".docrow").forEach((r,n)=>r.classList.toggle("active",n===i));
  const box=$("preview");
  box.innerHTML=`<p>${esc(documents[i].slice(0,110))}…</p><div class="label">KEYWORDS IN THIS FILE</div><div class="words" style="margin-top:8px"></div><button class="viewbtn">VIEW DOCUMENT</button>`;
  [...new Set(tokenize(documents[i]))].sort().forEach(w=>box.querySelector(".words").appendChild(wordButton(w)));
  box.querySelector(".viewbtn").onclick=()=>viewDoc(i);
}
function renderIndex(filter=""){
  const el=$("index");el.innerHTML="";
  const words=[...index.keys()].sort().filter(w=>w.includes(filter.trim().toLowerCase()));
  words.forEach(w=>el.appendChild(wordButton(w)));
  if(!words.length)el.textContent="No keyword found.";
}

/* ===== Search and ranking (same scoring as original) ===== */
let timer;
function search(raw){
  const terms=[...new Set(tokenize(raw))];
  if(!terms.length){$("query").focus();return}
  clearTimeout(timer);
  $("resultLabel").textContent="SCANNING...";
  $("hitCount").textContent="…";
  $("results").innerHTML='<div class="loader"><div class="spinner"></div>SCANNING DOCUMENT INDEX<div class="bar"><i></i></div></div>';
  timer=setTimeout(()=>showResults(terms),650); /* short delay so the loading animation is visible */
}
function showResults(terms){
  const hits=documents.map((doc,i)=>{const matched=terms.filter(t=>index.has(t)&&index.get(t).has(i+1));return{i,matched,score:matched.length}}).filter(x=>x.score).sort((a,b)=>b.score-a.score||a.i-b.i);
  $("hitCount").textContent=hits.length;
  $("resultLabel").textContent=hits.length+" MATCHING DOCUMENT"+(hits.length===1?"":"S");
  if(!hits.length){$("results").innerHTML='<div class="empty"><strong>NO MATCH FOUND</strong>Try another keyword or pick one from the keyword index.</div>';return}
  $("results").innerHTML=hits.map((x,n)=>`<article class="result" style="animation-delay:${n*.12}s">
    <div class="resulttop">
      <div><div class="label">RANK #${n+1}</div><h4>${titles[x.i]}</h4></div>
      <div class="rank">MATCH SCORE ${x.score}/${terms.length}<div class="meter"><i style="width:${x.score/terms.length*100}%"></i></div></div>
    </div>
    <p>${snippet(documents[x.i],x.matched)}</p>
    <div class="tags">MATCHED: ${x.matched.map(w=>`<span class="tag">${esc(w)}</span>`).join("")}</div>
    <button class="viewbtn" onclick="viewDoc(${x.i})">VIEW DOCUMENT</button>
  </article>`).join("");
}

/* ===== Viewer and events ===== */
function viewDoc(i){$("modalTitle").textContent=titles[i]+" · Full text";$("modalText").textContent=documents[i];$("modal").classList.add("show");$("closeModal").focus()}
const closeModal=()=>$("modal").classList.remove("show");
function runSearch(){search($("query").value)}
$("searchBtn").onclick=runSearch;
$("query").addEventListener("keydown",e=>{if(e.key==="Enter")runSearch()});
document.querySelectorAll("[data-q]").forEach(b=>b.onclick=()=>{$("query").value=b.dataset.q;runSearch()});
$("indexSearch").addEventListener("input",e=>renderIndex(e.target.value));
$("closeModal").onclick=closeModal;
$("modal").onclick=e=>{if(e.target.id==="modal")closeModal()};
document.addEventListener("keydown",e=>{if(e.key==="Escape")closeModal()});
renderIndex();
selectDoc(0);

/* ===== Boot text typing ===== */
const bootText="> Initializing Smart Search Engine...\n> Loading Document Index...\n> Connecting to Knowledge Database...\n> System Ready. ";
let pos=0;
(function type(){
  $("boot").textContent=bootText.slice(0,++pos);
  if(pos<bootText.length)setTimeout(type,bootText[pos-1]==="\n"?300:24);
})();

/* ===== Matrix rain ===== */
const canvas=$("matrix"),ctx=canvas.getContext("2d"),glyphs="01ABCDEF<>/#$%{}[]";
let drops=[],last=0;
function resize(){canvas.width=innerWidth;canvas.height=innerHeight;drops=Array.from({length:Math.ceil(innerWidth/18)},()=>Math.random()*-50)}
function rain(time){
  if(time-last>60){
    last=time;
    ctx.fillStyle="rgba(1,5,1,.12)";ctx.fillRect(0,0,canvas.width,canvas.height);
    ctx.fillStyle="#39FF14";ctx.font="15px monospace";
    drops.forEach((y,i)=>{
      ctx.fillText(glyphs[Math.random()*glyphs.length|0],i*18,y*18);
      drops[i]=y*18>canvas.height&&Math.random()>.975?0:y+1;
    });
  }
  requestAnimationFrame(rain);
}
addEventListener("resize",resize);
resize();
requestAnimationFrame(rain);
</script>
</body>
</html>
