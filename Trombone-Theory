<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Trombone practice</title>
<meta name="claude:search" content="A trombone practice app with a daily warm-up routine you can play along with, music theory drills, lessons, a metronome, a score builder and a recorder. Notes are drawn on a bass clef staff with slide positions, and the app plays them back. It resembles music theory trainer apps and a practice journal for brass players.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Figtree:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light dark;
--bg:light-dark(#fffdf8,#150a0d);--paper:light-dark(#ffffff,#1f1014);--ink:light-dark(#1d1215,#f6ece4);
--mute:light-dark(#6d5a5e,#c2aeb0);--line:light-dark(#e8dcd6,#3a2328);
--wine:light-dark(#6b1627,#3b0c16);--wine2:light-dark(#8e2236,#5c1626);
--brass:light-dark(#c98f12,#e2b03a);--brassbg:light-dark(#fbefd2,#3a2a0c);
--ok:light-dark(#1f7a4d,#5fd39a);--bad:light-dark(#b3261e,#ff8a80);--note:light-dark(#1d1215,#f6ece4)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
html,body{margin:0}
body{background:var(--bg);color:var(--ink);font:16px/1.55 Figtree,system-ui,sans-serif;overflow-x:clip}
h1,h2,h3{font-family:"DM Serif Display",Georgia,serif;font-weight:400;line-height:1.1;margin:0 0 .4em}
h1{font-size:clamp(32px,5vw,48px)}h2{font-size:clamp(26px,3.6vw,36px)}h3{font-size:22px}
p{margin:.3em 0 .8em;max-width:68ch}
a{color:inherit}
button,select,input,textarea{font:inherit;font-size:16px;color:inherit}
button{min-height:44px;padding:8px 16px;border-radius:12px;border:1px solid var(--line);background:var(--paper);cursor:pointer;font-weight:600}
button:hover{border-color:var(--brass)}
button:focus-visible,select:focus-visible,input:focus-visible,textarea:focus-visible,a:focus-visible{outline:3px solid var(--brass);outline-offset:2px}
button.pri{background:var(--wine2);border-color:var(--wine2);color:#fff}
button.on{background:var(--brassbg);border-color:var(--brass)}
button:disabled{opacity:.45;cursor:default}
select,input[type=text],input[type=number],textarea{min-height:44px;padding:8px 12px;border-radius:12px;border:1px solid var(--line);background:var(--paper)}
input[type=range]{accent-color:var(--brass);width:100%}
input[type=checkbox]{width:20px;height:20px;accent-color:var(--wine2);vertical-align:middle}
label{font-weight:600}
header{background:var(--wine);color:#fff;position:sticky;top:0;z-index:5}
.bar{display:flex;align-items:center;gap:12px;padding:10px max(4vw,16px);max-width:1240px;margin:auto}
.brand{font-family:"DM Serif Display",Georgia,serif;font-size:24px;white-space:nowrap;text-decoration:none}
nav{display:flex;gap:4px;overflow-x:auto;scrollbar-width:none;flex:1}
nav a{flex:none;color:#f3dfc4;text-decoration:none;padding:10px 12px;border-radius:10px;font-weight:600;min-height:44px;display:flex;align-items:center}
nav a.cur{background:rgba(255,255,255,.14);color:#fff;box-shadow:inset 0 -3px 0 var(--brass)}
main{max-width:1240px;margin:auto;padding:24px max(4vw,16px) 64px}
.view{display:none}.view.cur{display:block}
.row{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.card{background:var(--paper);border:1px solid var(--line);border-radius:16px;padding:18px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,280px),1fr));gap:12px}
.mute{color:var(--mute)}.small{font-size:14px}
.music{width:100%;overflow-x:auto}
.music svg{display:block;margin:0 auto}
.nt.on .hd,.nt.on .st{fill:var(--brass)!important;stroke:var(--brass)!important}
.nt.sel .hd{fill:var(--wine2)!important;stroke:var(--wine2)!important}
.hero{background:var(--wine);color:#fff;margin:-24px calc(-1*max(4vw,16px)) 24px;padding:28px max(4vw,16px) 32px;display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.2fr);gap:24px;align-items:center}
.hero p{color:#f3dfc4}.hero button:not(.pri){color:var(--ink)}
.hero svg{width:100%;height:auto}
@media(max-width:760px){.hero{grid-template-columns:minmax(0,1fr)}}
.tiles{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,220px),1fr));gap:12px}
.tile{display:block;text-decoration:none;background:var(--paper);border:1px solid var(--line);border-radius:16px;padding:16px}
.tile b{display:block;font-size:18px}
.stat{font-family:"DM Serif Display",Georgia,serif;font-size:40px;line-height:1;color:var(--brass)}
.list{border:1px solid var(--line);border-radius:16px;overflow:hidden;background:var(--paper);margin-bottom:20px}
.list button{display:flex;gap:14px;align-items:center;width:100%;text-align:left;border:0;border-bottom:1px solid var(--line);border-radius:0;padding:12px 16px;background:none;font-weight:400}
.list button:last-child{border-bottom:0}
.list button:hover{background:var(--brassbg)}
.ico{flex:none;width:40px;height:40px;border-radius:10px;display:grid;place-items:center;color:#fff;font-weight:800;font-size:15px}
.list b{display:block}.list span.d{color:var(--mute);font-size:14px}
.grp{font-size:14px;font-weight:800;color:var(--mute);margin:18px 4px 6px}
.choices{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,150px),1fr));gap:8px;margin-top:12px}
.choices button.ok{background:var(--ok);color:#fff;border-color:var(--ok)}
.choices button.no{background:var(--bad);color:#fff;border-color:var(--bad)}
.fb{min-height:28px;font-weight:700;margin-top:10px}.fb.ok{color:var(--ok)}.fb.no{color:var(--bad)}
.score{display:flex;gap:18px;font-weight:700}
.kb svg{display:block;width:100%;max-width:720px;margin:auto;touch-action:manipulation}
.slidebox svg{display:block;width:100%;max-width:760px;margin:auto}
.lesson{max-width:820px}
.fig{background:var(--paper);border:1px solid var(--line);border-radius:16px;padding:12px;margin:12px 0 20px}
.fig .cap{font-size:14px;color:var(--mute);display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.wu{display:grid;grid-template-columns:minmax(0,260px) minmax(0,1fr);gap:20px}
@media(max-width:800px){.wu{grid-template-columns:minmax(0,1fr)}.wulist{display:flex;gap:6px;overflow-x:auto;padding-bottom:6px}.wulist button{width:auto;flex:none;margin:0}}
.wulist button{width:100%;text-align:left;display:flex;gap:10px;align-items:center;margin-bottom:6px;font-weight:600}
.wulist button.cur{background:var(--brassbg);border-color:var(--brass)}
.chk{flex:none;width:22px;height:22px;border-radius:50%;border:2px solid var(--line);display:grid;place-items:center;font-size:13px}
.chk.y{background:var(--ok);border-color:var(--ok);color:#fff}
.prog{height:10px;background:var(--line);border-radius:6px;overflow:hidden}.prog i{display:block;height:100%;background:var(--brass)}
.breath{display:grid;place-items:center;height:260px}
.breath div{width:120px;height:120px;border-radius:50%;background:var(--brass);display:grid;place-items:center;color:#2b1a00;font-weight:800;transition:transform 4s linear}
.metro{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:20px}
@media(max-width:760px){.metro{grid-template-columns:minmax(0,1fr)}}
.bpm{font-family:"DM Serif Display",Georgia,serif;font-size:96px;line-height:1;text-align:center}
.beats{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin:20px 0}
.beats i{width:34px;height:34px;border-radius:50%;background:var(--line);display:block}
.beats i.a{outline:3px solid var(--brass);outline-offset:2px}
.beats i.hit{background:var(--brass)}
.pend{display:flex;justify-content:center}
.pend svg{width:220px;height:auto}
@media(max-width:600px){.bar{flex-wrap:wrap;gap:0;padding-top:6px;padding-bottom:0}.brand{font-size:20px}nav{flex-basis:100%}.tools{position:static!important}}
.tools{position:sticky;top:64px;z-index:3;background:var(--bg);padding:8px 0;border-bottom:1px solid var(--line);margin-bottom:12px}
.tools .row{gap:6px}
.tools button{padding:6px 10px;min-width:44px}
.sep{width:1px;height:32px;background:var(--line);margin:0 4px}
.part{margin-bottom:18px}
.part .ph{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-bottom:6px}
.part.act .music{outline:2px solid var(--brass);border-radius:12px}
.recbtn{width:110px;height:110px;border-radius:50%;background:var(--bad);color:#fff;border:6px solid var(--paper);box-shadow:0 0 0 3px var(--bad);font-size:18px}
.recbtn.live{animation:pulse 1.2s infinite}
@keyframes pulse{50%{box-shadow:0 0 0 12px rgba(179,38,30,.25)}}
@media(prefers-reduced-motion:reduce){.recbtn.live{animation:none}.breath div{transition:none}}
.meter{height:14px;background:var(--line);border-radius:8px;overflow:hidden}.meter i{display:block;height:100%;width:0;background:var(--ok)}
.take{display:grid;grid-template-columns:minmax(0,1fr);gap:8px;padding:14px;border-bottom:1px solid var(--line)}
.take audio{width:100%}
.note{background:var(--brassbg);border-radius:12px;padding:10px 14px;font-size:15px}
dialog{border:1px solid var(--line);border-radius:16px;background:var(--paper);color:var(--ink);max-width:min(92vw,560px)}
textarea{width:100%;min-height:140px}
.toast{position:fixed;left:50%;bottom:20px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 18px;border-radius:12px;font-weight:600;opacity:0;pointer-events:none;transition:opacity .2s;z-index:9}
.toast.show{opacity:1}
</style>
</head>
<body>
<header><div class="bar">
<a class="brand" href="#home" style="color:#fff">Trombone practice</a>
<nav id="nav">
<a href="#home">Home</a><a href="#warmups">Warm-ups</a><a href="#exercises">Exercises</a><a href="#lessons">Lessons</a><a href="#metronome">Metronome</a><a href="#score">Score</a><a href="#record">Record</a>
</nav></div></header>
<main>

<section class="view" id="v-home">
<div class="hero">
<div>
<h1>Your daily trombone room</h1>
<p>Play through a full warm-up routine, drill theory, read lessons, keep time with the metronome, write your own scores and record yourself.</p>
<div class="row"><a href="#warmups"><button class="pri">Start today's warm-up</button></a><a href="#exercises"><button>Practice exercises</button></a></div>
</div>
<div id="heroArt"></div>
</div>
<div class="tiles" id="homeStats"></div>
<h2 style="margin-top:28px">Sections</h2>
<div class="tiles">
<a class="tile" href="#warmups"><b>Warm-ups</b><span class="mute">A 15-step routine that plays along with you, with slide positions under every note.</span></a>
<a class="tile" href="#exercises"><b>Exercises</b><span class="mute">Identify and build notes, keys, intervals, scales and chords on the staff, keyboard and slide, plus ear training.</span></a>
<a class="tile" href="#lessons"><b>Lessons</b><span class="mute">22 short lessons from the staff and clefs up to seventh chord inversions.</span></a>
<a class="tile" href="#metronome"><b>Metronome</b><span class="mute">Tempo, tap tempo, meters, subdivisions and a tuning drone.</span></a>
<a class="tile" href="#score"><b>Score builder</b><span class="mute">Write music with as many parts as you like and hear it back.</span></a>
<a class="tile" href="#record"><b>Record</b><span class="mute">Record songs and takes, then listen back, rename and download them.</span></a>
</div>
</section>

<section class="view" id="v-warmups">
<h1>Warm-ups</h1>
<p class="mute">Go through the routine in order. Press Play to hear each one and follow the moving note, or turn on the click and play along. Use the shift buttons to move a pattern by half steps or through the slide positions.</p>
<div class="row" style="margin-bottom:12px"><div style="flex:1;min-width:200px"><div class="prog"><i id="wuProg"></i></div></div><span id="wuCount" class="small mute"></span><button id="wuReset">Reset today</button></div>
<div class="wu">
<div class="wulist" id="wuList"></div>
<div id="wuMain"></div>
</div>
</section>

<section class="view" id="v-exercises">
<div id="exHome">
<h1>Exercises</h1>
<p class="mute">Pick a drill. Your score for each one is saved on this device.</p>
<div id="exList"></div>
</div>
<div id="exRun" hidden></div>
</section>

<section class="view" id="v-lessons">
<div id="lsHome"><h1>Lessons</h1><p class="mute">Short lessons with examples you can hear. Examples are in bass clef unless the lesson is about other clefs.</p><div id="lsList"></div></div>
<div id="lsRun" hidden class="lesson"></div>
</section>

<section class="view" id="v-metronome">
<h1>Metronome</h1>
<div class="metro">
<div class="card">
<div class="bpm" id="mBpm">96</div>
<div class="mute" style="text-align:center" id="mName">Andante</div>
<input type="range" id="mSlider" min="30" max="260" value="96" aria-label="Tempo">
<div class="row" style="justify-content:center;margin-top:10px">
<button id="mDown5">−5</button><button id="mDown">−1</button><button id="mPlay" class="pri" style="min-width:120px">Start</button><button id="mUp">+1</button><button id="mUp5">+5</button>
</div>
<div class="beats" id="mBeats"></div>
<div class="pend"><svg viewBox="0 0 220 140" aria-hidden="true"><path d="M60 135 L110 20 L160 135 Z" fill="var(--wine2)"/><line id="mArm" x1="110" y1="125" x2="110" y2="30" stroke="var(--brass)" stroke-width="6" stroke-linecap="round"/><circle cx="110" cy="125" r="9" fill="var(--brass)"/></svg></div>
<div class="row" style="justify-content:center"><button id="mTap" style="min-width:160px">Tap tempo</button></div>
</div>
<div class="card">
<h3>Settings</h3>
<p><label for="mNum">Beats per bar</label><br><select id="mNum"></select> <select id="mDen" aria-label="Beat unit"><option value="4">quarter note beat</option><option value="8">eighth note beat</option><option value="2">half note beat</option></select></p>
<p><label for="mSub">Subdivision</label><br><select id="mSub"><option value="1">None</option><option value="2">Eighths</option><option value="3">Triplets</option><option value="4">Sixteenths</option></select></p>
<p><label><input type="checkbox" id="mAcc" checked> Accent beat one</label></p>
<p><label for="mVol">Click volume</label><input type="range" id="mVol" min="0" max="100" value="80"></p>
<p><label for="mSound">Click sound</label><br><select id="mSound"><option value="wood">Woodblock</option><option value="beep">Beep</option><option value="cow">Cowbell</option></select></p>
<h3 style="margin-top:18px">Tuning drone</h3>
<p class="mute small">Hold a steady pitch under your long tones and slurs and listen to how your note sits against it.</p>
<div class="row"><select id="dNote" aria-label="Drone note"></select><button id="dPlay">Play drone</button></div>
<p><label for="dVol">Drone volume</label><input type="range" id="dVol" min="0" max="100" value="40"></p>
</div>
</div>
</section>

<section class="view" id="v-score">
<h1>Score builder</h1>
<div class="row" style="margin-bottom:10px">
<input type="text" id="sTitle" aria-label="Score title" style="flex:1;min-width:180px" placeholder="Score title">
<label class="small" for="sTempo">♩=</label><input type="number" id="sTempo" min="30" max="260" style="width:90px">
<select id="sTime" aria-label="Time signature"><option>2/4</option><option>3/4</option><option selected>4/4</option><option>5/4</option><option>6/8</option><option>9/8</option><option>12/8</option></select>
<select id="sKey" aria-label="Key signature"></select>
</div>
<div class="row" style="margin-bottom:10px">
<button id="sAddPart">Add part</button><button id="sNew">New score</button><select id="sLoad" aria-label="Open saved score"></select><button id="sSave">Save</button><button id="sCopy">Copy as text</button><button id="sImport">Paste score</button>
</div>
<div class="tools"><div class="row">
<span id="sDurs" class="row"></span><button id="sDot" title="Dotted">·</button><div class="sep"></div>
<span id="sAccs" class="row"></span><div class="sep"></div>
<button id="sRest">Rest</button><button id="sLeft" title="Select previous">◀</button><button id="sRight" title="Select next">▶</button><button id="sUpN" title="Move note up">▲</button><button id="sDnN" title="Move note down">▼</button><button id="sDel">Delete</button><div class="sep"></div>
<button id="sPlay" class="pri">Play</button>
</div><div class="small mute" style="margin-top:4px">Tap a staff line or space to add a note after the selected one. Tap a note to select it.</div></div>
<div id="sParts"></div>
<dialog id="sDlg"><form method="dialog" id="sDlgForm"><h3 id="sDlgT">Paste score</h3><textarea id="sDlgTxt" aria-label="Score text"></textarea><div class="row" style="margin-top:10px;justify-content:flex-end"><button value="cancel">Cancel</button><button value="ok" class="pri">Load</button></div></form></dialog>
</section>

<section class="view" id="v-record">
<h1>Record</h1>
<div class="metro">
<div class="card" style="text-align:center">
<button class="recbtn" id="rBtn">Record</button>
<div class="stat" id="rTime" style="margin:14px 0 8px">0:00</div>
<div class="meter"><i id="rMeter"></i></div>
<p class="small mute" id="rMsg" style="margin:10px auto 0">Press Record and play. Use headphones if you turn on the click.</p>
<div class="row" style="justify-content:center;margin-top:10px"><label><input type="checkbox" id="rClick"> Metronome click while recording</label></div>
<div class="row" style="justify-content:center;margin-top:8px"><label for="rFile" class="small">Or add an audio file:</label><input type="file" id="rFile" accept="audio/*"></div>
</div>
<div class="card" style="padding:0"><h3 style="padding:16px 16px 0">Your recordings</h3><div id="rList"></div></div>
</div>
</section>
</main>
<div class="toast" id="toast"></div>

<script>
{
/* ============ helpers ============ */
const $=i=>document.getElementById(i);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const rnd=n=>Math.floor(Math.random()*n);
const pick=a=>a[rnd(a.length)];
const shuffle=a=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=rnd(i+1);[a[i],a[j]]=[a[j],a[i]]}return a};
const store={get(k,d){try{const v=localStorage.getItem('tb_'+k);return v==null?d:JSON.parse(v)}catch(e){return d}},set(k,v){try{localStorage.setItem('tb_'+k,JSON.stringify(v))}catch(e){}}};
const today=()=>{const d=new Date();return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0')};
let toastT;function toast(m){const t=$('toast');t.textContent=m;t.classList.add('show');clearTimeout(toastT);toastT=setTimeout(()=>t.classList.remove('show'),2200)}

/* ============ pitch model ============ */
const LET='CDEFGAB',NAT=[0,2,4,5,7,9,11];
const ACC={'-2':'♭♭','-1':'♭','0':'','1':'♯','2':'x'};
const midiOf=n=>12*(n.o+1)+NAT[n.l]+n.a;
const dOf=n=>n.o*7+n.l;
const nameOf=n=>LET[n.l]+ACC[n.a];
const fullName=n=>nameOf(n)+n.o;
function spell(r,off,semis){const L=r.l+off,l=L%7,o=r.o+Math.floor(L/7);const a=midiOf(r)+semis-(12*(o+1)+NAT[l]);return{l,o,a}}
function fromMidi(m,flat=true){const pc=((m%12)+12)%12,o=Math.floor(m/12)-1;
 const tbl=flat?[[0,0],[1,-1],[1,0],[2,-1],[2,0],[3,0],[4,-1],[4,0],[5,-1],[5,0],[6,-1],[6,0]]:[[0,0],[0,1],[1,0],[1,1],[2,0],[3,0],[3,1],[4,0],[4,1],[5,0],[5,1],[6,0]];
 const [l,a]=tbl[pc];return{l,o,a}}
function parseNote(s){const m=/^([A-G])(bb|b|#|x|n)?(-?\d)$/.exec(s);if(!m)throw Error('bad note '+s);return{l:LET.indexOf(m[1]),a:{bb:-2,b:-1,'#':1,x:2,n:0}[m[2]]||0,o:+m[3]}}
const PC=['C','C♯/D♭','D','E♭/D♯','E','F','F♯/G♭','G','A♭/G♯','A','B♭/A♯','B'];
const freq=m=>440*2**((m-69)/12);

/* key signatures */
const SH_L=[3,0,4,1,5,2,6],FL_L=[6,2,5,1,4,0,3];
const MAJ=['C♭','G♭','D♭','A♭','E♭','B♭','F','C','G','D','A','E','B','F♯','C♯'];
const MIN=['A♭','E♭','B♭','F','C','G','D','A','E','B','F♯','C♯','G♯','D♯','A♯'];
const keyName=f=>MAJ[f+7]+' major / '+MIN[f+7]+' minor';
const keyAcc=(f,l)=>f>0&&SH_L.slice(0,f).includes(l)?1:f<0&&FL_L.slice(0,-f).includes(l)?-1:0;
const CLEF={bass:{mid:22,sh:[24,21,25,22,19,23,20],fl:[20,23,19,22,18,21,17]},
 treble:{mid:34,sh:[38,35,39,36,33,37,34],fl:[34,37,33,36,32,35,31]},
 tenor:{mid:26,sh:[24,28,25,29,26,30,27],fl:[27,30,26,29,25,28,24]},
 alto:{mid:28,sh:[31,28,32,29,26,30,27],fl:[27,31,26,30,25,29,24]}};

/* theory tables */
const INTS=[[2,1,'Minor 2nd'],[2,2,'Major 2nd'],[3,3,'Minor 3rd'],[3,4,'Major 3rd'],[4,5,'Perfect 4th'],[4,6,'Augmented 4th'],[5,6,'Diminished 5th'],[5,7,'Perfect 5th'],[6,8,'Minor 6th'],[6,9,'Major 6th'],[7,10,'Minor 7th'],[7,11,'Major 7th'],[8,12,'Octave']];
const SEMI=['Unison','Minor 2nd','Major 2nd','Minor 3rd','Major 3rd','Perfect 4th','Tritone','Perfect 5th','Minor 6th','Major 6th','Minor 7th','Major 7th','Octave'];
const H=[0,1,2,3,4,5,6,7];
const SCALES=[['Major',H,[0,2,4,5,7,9,11,12]],['Natural minor',H,[0,2,3,5,7,8,10,12]],['Harmonic minor',H,[0,2,3,5,7,8,11,12]],['Melodic minor',H,[0,2,3,5,7,9,11,12]],['Dorian',H,[0,2,3,5,7,9,10,12]],['Mixolydian',H,[0,2,4,5,7,9,10,12]],['Major pentatonic',[0,1,2,4,5,7],[0,2,4,7,9,12]],['Minor pentatonic',[0,2,3,4,6,7],[0,3,5,7,10,12]]];
const CHORDS=[['Major triad',[0,4,7]],['Minor triad',[0,3,7]],['Diminished triad',[0,3,6]],['Augmented triad',[0,4,8]],['Major 7th',[0,4,7,11]],['Dominant 7th',[0,4,7,10]],['Minor 7th',[0,3,7,10]],['Half-diminished 7th',[0,3,6,10]],['Diminished 7th',[0,3,6,9]]];

/* trombone slide positions: partial -> midi in 1st position */
const PART={1:34,2:46,3:53,4:58,5:62,6:65,8:70,9:72,10:74};
function slideOpts(m){const r=[];for(const p in PART){const pos=PART[p]-m+1;if(pos>=1&&pos<=7&&!(p==1&&pos>4))r.push({pos,partial:+p})}return r}
function slidePos(m){const o=slideOpts(m);return o.length?Math.min(...o.map(x=>x.pos)):null}

/* ============ audio ============ */
let AC,master;
function ac(){if(!AC){AC=new(window.AudioContext||window.webkitAudioContext)();master=AC.createGain();master.gain.value=.8;const c=AC.createDynamicsCompressor();master.connect(c);c.connect(AC.destination)}if(AC.state==='suspended')AC.resume();return AC}
let voices=[];
function tone(m,t,dur,{vol=.5,sound='brass'}={}){const a=ac();const g=a.createGain();const f=a.createBiquadFilter();f.type='lowpass';
 const hz=freq(m);const oscs=[];
 if(sound==='piano'){const o=a.createOscillator();o.type='triangle';o.frequency.value=hz;const o2=a.createOscillator();o2.type='sine';o2.frequency.value=hz*2;const g2=a.createGain();g2.gain.value=.25;o2.connect(g2);g2.connect(f);o.connect(f);oscs.push(o,o2);
  f.frequency.value=3000;g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol*.9,t+.01);g.gain.exponentialRampToValueAtTime(vol*.25,t+.4);g.gain.exponentialRampToValueAtTime(.0005,t+Math.max(dur,.3)+.5)}
 else{const types=sound==='flute'?['sine','triangle']:sound==='strings'?['sawtooth','sawtooth']:['sawtooth','square'];
  types.forEach((ty,i)=>{const o=a.createOscillator();o.type=ty;o.frequency.value=hz;o.detune.value=i?6:-4;const gg=a.createGain();gg.gain.value=i?(sound==='brass'?.18:.5):.6;o.connect(gg);gg.connect(f);oscs.push(o)});
  const base=sound==='flute'?1800:sound==='strings'?2200:Math.min(500+hz*1.6,2600);
  f.Q.value=sound==='brass'?2:.7;f.frequency.setValueAtTime(base*.35,t);f.frequency.linearRampToValueAtTime(base*1.6,t+.06);f.frequency.linearRampToValueAtTime(base,t+.2);
  const atk=sound==='strings'?.08:.035,rel=.08;g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol,t+atk);g.gain.setValueAtTime(vol*.85,t+Math.max(atk,dur-rel));g.gain.linearRampToValueAtTime(0,t+dur+rel)}
 f.connect(g);g.connect(master);const end=t+dur+(sound==='piano'?.9:.2);oscs.forEach(o=>{o.start(t);o.stop(end)});voices.push(...oscs);return oscs}
function click(t,accent,{vol=.8,sound='wood',sub=false}={}){const a=ac();const o=a.createOscillator(),g=a.createGain();
 const hz=sound==='beep'?(accent?1760:1320):sound==='cow'?(accent?800:560):(accent?1900:1250);
 o.type=sound==='beep'?'sine':sound==='cow'?'square':'triangle';o.frequency.setValueAtTime(hz,t);if(sound==='wood')o.frequency.exponentialRampToValueAtTime(hz*.6,t+.05);
 const v=vol*(sub?.35:accent?1:.7);g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.0008,t+(sound==='cow'?.12:.06));o.connect(g);g.connect(master);o.start(t);o.stop(t+.15);voices.push(o)}
function stopAll(){voices.forEach(o=>{try{o.stop()}catch(e){}});voices=[]}

/* ============ notation ============ */
/* item: {n:[note...], tk:ticks, dur:'q', dot, rest, tup, txt} ; quarter=24 ticks */
const DT={w:96,h:48,q:24,e:12,s:6};
function parseSeq(str){let dur='q',out=[];for(const tok of str.trim().split(/\s+/)){if(tok==='|')continue;
 const m=/^(\[[^\]]+\]|r|[A-G](?:bb|b|#|x|n)?-?\d)(w|h|q|e|s)?(\.)?(t)?$/.exec(tok);if(!m)throw Error('bad token '+tok);
 if(m[2])dur=m[2];const it={dur,dot:!!m[3],tup:!!m[4]};
 if(m[1]==='r')it.rest=true;else if(m[1][0]==='[')it.n=m[1].slice(1,-1).split(',').map(parseNote);else it.n=[parseNote(m[1])];
 it.tk=DT[dur]*(it.dot?1.5:1)*(it.tup?2/3:1);out.push(it)}return out}
function itemMidis(it){return it.rest?[]:it.n.map(midiOf)}

/* clef drawings (s = staff space, y0 = top line) */
function clefSVG(clef,x,y0,s){const c='var(--note)';
 if(clef==='bass'){const F=y0+s;return`<circle cx="${x+.7*s}" cy="${F}" r="${.42*s}" fill="${c}"/><path d="M${x+.35*s} ${F} C${x+.35*s} ${F-1.5*s} ${x+2.6*s} ${F-1.6*s} ${x+2.6*s} ${F+.4*s} C${x+2.6*s} ${F+2*s} ${x+1.4*s} ${F+2.8*s} ${x+.25*s} ${F+3.3*s}" fill="none" stroke="${c}" stroke-width="${.32*s}" stroke-linecap="round"/><circle cx="${x+3.2*s}" cy="${F-.5*s}" r="${.22*s}" fill="${c}"/><circle cx="${x+3.2*s}" cy="${F+.5*s}" r="${.22*s}" fill="${c}"/>`}
 if(clef==='treble'){const P=[[.7,5.2],[1.2,5.6],[1.7,5.1],[1.55,3.5],[1.35,1],[1.3,-.8],[1.7,-1.6],[2,-.9],[1.6,.3],[.6,1.8],[.3,3],[.8,4],[1.8,4.1],[2.4,3.4],[2,2.4],[1.2,2.5],[.95,3.1],[1.25,3.6]].map(([a,b])=>[x+a*s,y0+b*s]);
  let d=`M${P[0][0]} ${P[0][1]}`;for(let i=0;i<P.length-1;i++){const p0=P[i-1]||P[i],p1=P[i],p2=P[i+1],p3=P[i+2]||p2;d+=` C${p1[0]+(p2[0]-p0[0])/6} ${p1[1]+(p2[1]-p0[1])/6} ${p2[0]-(p3[0]-p1[0])/6} ${p2[1]-(p3[1]-p1[1])/6} ${p2[0]} ${p2[1]}`}
  return`<path d="${d}" fill="none" stroke="${c}" stroke-width="${.3*s}" stroke-linecap="round"/><circle cx="${x+.75*s}" cy="${y0+5.15*s}" r="${.32*s}" fill="${c}"/>`}
 const cy=clef==='tenor'?y0+s:y0+2*s,top=cy-2*s,bot=cy+2*s;
 return`<rect x="${x+.2*s}" y="${top}" width="${.5*s}" height="${4*s}" fill="${c}"/><rect x="${x+1*s}" y="${top}" width="${.16*s}" height="${4*s}" fill="${c}"/><path d="M${x+1.2*s} ${cy-.1*s} C${x+2.9*s} ${cy-.4*s} ${x+3*s} ${top} ${x+1.7*s} ${top+.3*s}M${x+1.2*s} ${cy+.1*s} C${x+2.9*s} ${cy+.4*s} ${x+3*s} ${bot} ${x+1.7*s} ${bot-.3*s}" fill="none" stroke="${c}" stroke-width="${.38*s}" stroke-linecap="round"/>`}
function accSVG(a,x,y,s){const c='var(--note)';const fs=2.1*s;
 const g=a===-1?'♭':a===1?'♯':a===0?'♮':a===2?'x':'♭♭';const dy=a<0?-.35*s:0;
 return`<text x="${x}" y="${y+dy}" font-size="${a===2?1.6*s:fs}" text-anchor="middle" dominant-baseline="central" fill="${c}" font-family="'Segoe UI Symbol','Apple Symbols','DejaVu Sans',sans-serif" font-weight="${a===2?800:400}">${g}</text>`}
function keySVG(f,clef,x,y0,s,mid){let o='';const n=Math.abs(f),pos=f>0?CLEF[clef].sh:CLEF[clef].fl;
 for(let i=0;i<n;i++){const d=pos[i];o+=accSVG(f>0?1:-1,x+i*1.1*s+.5*s,y0+2*s-(d-mid)*s/2,s)}return o}
function restSVG(dur,x,y0,s){const c='var(--note)';const m=y0+2*s;
 if(dur==='w')return`<rect x="${x-.7*s}" y="${y0+s}" width="${1.4*s}" height="${.55*s}" fill="${c}"/>`;
 if(dur==='h')return`<rect x="${x-.7*s}" y="${m-.55*s}" width="${1.4*s}" height="${.55*s}" fill="${c}"/>`;
 if(dur==='q')return`<path d="M${x-.3*s} ${m-1.6*s} L${x+.45*s} ${m-.7*s} L${x-.2*s} ${m+.1*s} L${x+.45*s} ${m+.9*s} C${x-.3*s} ${m+.5*s} ${x-.5*s} ${m+1.2*s} ${x+.1*s} ${m+1.6*s}" fill="none" stroke="${c}" stroke-width="${.32*s}" stroke-linejoin="round"/>`;
 const fl=y=>`<circle cx="${x-.35*s}" cy="${y}" r="${.28*s}" fill="${c}"/><path d="M${x-.35*s} ${y+.2*s} Q${x+.2*s} ${y+.3*s} ${x+.55*s} ${y-.25*s}" fill="none" stroke="${c}" stroke-width="${.18*s}"/>`;
 return`<line x1="${x+.55*s}" y1="${m-.8*s}" x2="${x-.1*s}" y2="${m+1.6*s}" stroke="${c}" stroke-width="${.18*s}"/>`+fl(m-.6*s)+(dur==='s'?fl(m+.4*s):'')}

/* layout + render. opts: clef,f(fifths),num,den,width,s,pos(show slide),time,sel,part */
function render(items,o){const s=o.s||10,clef=o.clef||'bass',mid=CLEF[clef].mid,f=o.f||0,num=o.num||4,den=o.den||4;
 const W=Math.max(o.width||600,260);const meas=(o.time===false)?1e9:num*96/den;
 const beat=(den===8&&num%3===0)?36:(den===2?48:24);
 // split into measures
 const ms=[[]];let acc=0;items.forEach((it,i)=>{if(acc>=meas-0.01&&ms[ms.length-1].length){ms.push([]);acc=0}ms[ms.length-1].push(i);acc+=it.tk});
 const iw=it=>s*(2.4+2.4*Math.sqrt(it.tk/24))+(!it.rest&&it.n.some(()=>true)?s*1.3:0);
 const head=(first)=>s*4.2+Math.abs(f)*1.1*s+(first&&o.time!==false?s*2.6:0)+s;
 const lines=[];let cur={ms:[],w:0};
 ms.forEach(m=>{const mw=m.reduce((a,i)=>a+iw(items[i]),0)+s*1.2;const hw=head(!lines.length);
  if(cur.ms.length&&hw+cur.w+mw>W-4){lines.push(cur);cur={ms:[],w:0}}cur.ms.push({idx:m,w:mw});cur.w+=mw});
 if(cur.ms.length||!lines.length)lines.push(cur);
 const top=o.top??6.5*s,bot=(o.pos?8.5:6.5)*s,Ht=top+4*s+bot;
 const yOf=d=>top+2*s-(d-mid)*s/2;
 const svgs=[];
 lines.forEach((ln,li)=>{const first=li===0;const hw=head(first);let out='';
  for(let k=0;k<5;k++)out+=`<line x1="2" x2="${W-2}" y1="${top+k*s}" y2="${top+k*s}" stroke="var(--note)" stroke-width="1" opacity=".75"/>`;
  out+=clefSVG(clef,s*.4,top,s);out+=keySVG(f,clef,s*4.2,top,s,mid);
  if(first&&o.time!==false){const tx=s*4.2+Math.abs(f)*1.1*s+s*1.1;out+=`<text x="${tx}" y="${top+s}" font-size="${2.3*s}" font-weight="800" font-family="Georgia,serif" text-anchor="middle" dominant-baseline="central" fill="var(--note)">${num}</text><text x="${tx}" y="${top+3*s}" font-size="${2.3*s}" font-weight="800" font-family="Georgia,serif" text-anchor="middle" dominant-baseline="central" fill="var(--note)">${den}</text>`}
  const last=li===lines.length-1;const avail=W-hw-4;const stretch=(last&&ln.w<avail*.65)?1:avail/Math.max(ln.w,1);
  let x=hw;const pts=[];
  ln.ms.forEach((m,mi)=>{let state={};let mx=x+s*.6;let bx=0;
   const notes=m.idx.map(i=>{const it=items[i];const w=iw(it)*stretch;const nx=mx+(it.rest?w*.35:s*1.4+ (w-s*1.4)*.25);mx+=w;return{i,it,x:nx}});
   // beaming groups
   const groups=[];let g=[];let pos=0;notes.forEach(nt=>{const it=nt.it;const b=Math.floor((pos+0.01)/beat);
    if(!it.rest&&it.tk<24&&(it.dur==='e'||it.dur==='s')){if(g.length&&g.b!==b){if(g.length>1)groups.push(g);g=[]}g.b=b;g.push(nt)}else{if(g.length>1)groups.push(g);g=[]}pos+=it.tk});
   if(g.length>1)groups.push(g);
   const inG=new Map();groups.forEach(gr=>{const ds=gr.flatMap(n=>n.it.n.map(dOf));const avg=ds.reduce((a,b)=>a+b,0)/ds.length;const up=avg<mid;
    const ys=ds.map(yOf);const by=up?Math.min(...ys)-3.3*s:Math.max(...ys)+3.3*s;gr.forEach(n=>inG.set(n.i,{up,by,gr}))});
   notes.forEach(nt=>{const{i,it,x:nx}=nt;let g2=`<g class="nt${o.sel===i?' sel':''}" data-i="${i}" data-x="${nx}">`;
    if(it.rest){g2+=restSVG(it.dur,nx,top,s);if(it.dot)g2+=`<circle cx="${nx+1*s}" cy="${top+1.5*s}" r="${.2*s}" fill="var(--note)"/>`;g2+='</g>';out+=g2;pts.push({i,x:nx});return}
    const ds=it.n.map(dOf);const lo=Math.min(...ds),hi=Math.max(...ds);
    // ledger lines
    for(let d=mid+6;d<=hi;d+=2)g2+=`<line x1="${nx-1.1*s}" x2="${nx+1.1*s}" y1="${yOf(d)}" y2="${yOf(d)}" stroke="var(--note)" stroke-width="1.2"/>`;
    for(let d=mid-6;d>=lo;d-=2)g2+=`<line x1="${nx-1.1*s}" x2="${nx+1.1*s}" y1="${yOf(d)}" y2="${yOf(d)}" stroke="var(--note)" stroke-width="1.2"/>`;
    const hollow=it.dur==='w'||it.dur==='h';
    const sorted=it.n.slice().sort((a,b)=>dOf(a)-dOf(b));let prevShift=false;const shiftOf=new Map();sorted.forEach((n,k)=>{const sh=k>0&&dOf(n)-dOf(sorted[k-1])===1&&!prevShift;shiftOf.set(n,sh);prevShift=sh});
    it.n.forEach((n,k)=>{const y=yOf(dOf(n));const hx=nx+(shiftOf.get(n)?1.25*s:0);const key=n.l+'_'+n.o;const curA=key in state?state[key]:keyAcc(f,n.l);
     if(n.a!==curA||o.showAll&&n.a){g2+=accSVG(n.a,nx-1.55*s-(k%2)*.9*s*(it.n.length>2?1:0),y,s);state[key]=n.a}
     g2+=`<ellipse class="hd" cx="${hx}" cy="${y}" rx="${.64*s}" ry="${.46*s}" transform="rotate(-20 ${hx} ${y})" fill="${hollow?'var(--paper)':'var(--note)'}" stroke="var(--note)" stroke-width="${hollow?.22*s:.1*s}"/>`;
     if(it.dot){const dy=(dOf(n)-mid)%2===0?-.5*s:0;g2+=`<circle cx="${hx+1.2*s}" cy="${y+dy}" r="${.2*s}" fill="var(--note)"/>`}});
    if(it.dur!=='w'){const bg=inG.get(i);const up=bg?bg.up:((lo+hi)/2<mid);const sx=up?nx+.6*s:nx-.6*s;
     const y1=up?yOf(lo):yOf(hi);const y2=bg?bg.by:(up?yOf(hi)-3.5*s:yOf(lo)+3.5*s);
     g2+=`<line class="st" x1="${sx}" x2="${sx}" y1="${y1}" y2="${y2}" stroke="var(--note)" stroke-width="${.13*s}"/>`;
     if(!bg&&(it.dur==='e'||it.dur==='s')){const fl=(yy)=>up?`<path class="st" d="M${sx} ${yy} c${.2*s} ${1*s} ${1.4*s} ${1.3*s} ${.9*s} ${2.8*s}" fill="none" stroke="var(--note)" stroke-width="${.22*s}"/>`:`<path class="st" d="M${sx} ${yy} c${.2*s} ${-1*s} ${1.4*s} ${-1.3*s} ${.9*s} ${-2.8*s}" fill="none" stroke="var(--note)" stroke-width="${.22*s}"/>`;
      g2+=fl(y2);if(it.dur==='s')g2+=fl(up?y2+.9*s:y2-.9*s)}
     nt.sx=sx;nt.up=up}
    if(o.pos){const p=slidePos(midiOf(it.n[0]));g2+=`<text x="${nx}" y="${top+4*s+6.6*s}" text-anchor="middle" font-size="${1.25*s}" font-weight="700" fill="var(--brass)">${p??'–'}</text>`}
    if(it.txt)g2+=`<text x="${nx}" y="${top-4.6*s}" font-size="${1.3*s}" font-style="italic" fill="var(--mute)">${esc(it.txt)}</text>`;
    g2+='</g>';out+=g2;pts.push({i,x:nx})});
   groups.forEach(gr=>{const{up,by}=inG.get(gr[0].i);const x1=gr[0].sx,x2=gr[gr.length-1].sx;const th=.5*s;
    out+=`<rect x="${Math.min(x1,x2)}" y="${up?by:by-th}" width="${Math.abs(x2-x1)+.13*s}" height="${th}" fill="var(--note)"/>`;
    for(let k=0;k<gr.length;k++){if(gr[k].it.dur!=='s')continue;const yb=up?by+.85*s:by-.85*s-th;
     const nb=gr[k+1]&&gr[k+1].it.dur==='s';if(nb){out+=`<rect x="${gr[k].sx}" y="${yb}" width="${gr[k+1].sx-gr[k].sx+.13*s}" height="${th}" fill="var(--note)"/>`}
     else if(!(gr[k-1]&&gr[k-1].it.dur==='s')){const dir=k===gr.length-1?-1:1;out+=`<rect x="${dir>0?gr[k].sx:gr[k].sx-1.1*s}" y="${yb}" width="${1.1*s}" height="${th}" fill="var(--note)"/>`}}
    if(gr.every(n=>n.it.tup)&&gr.length===3){out+=`<text x="${(x1+x2)/2}" y="${up?by-.7*s:by+1.6*s}" font-size="${1.3*s}" font-style="italic" font-weight="700" text-anchor="middle" fill="var(--note)">3</text>`}});
   // lone triplets not beamed
   x+=m.w*stretch;const lastM=last&&mi===ln.ms.length-1;
   if(o.time!==false||lastM)out+=lastM&&o.final!==false?`<line x1="${x-3.5}" x2="${x-3.5}" y1="${top}" y2="${top+4*s}" stroke="var(--note)" stroke-width="1"/><line x1="${x-1}" x2="${x-1}" y1="${top}" y2="${top+4*s}" stroke="var(--note)" stroke-width="3"/>`:`<line x1="${x}" x2="${x}" y1="${top}" y2="${top+4*s}" stroke="var(--note)" stroke-width="1"/>`});
  svgs.push(`<svg width="${W}" height="${Ht}" viewBox="0 0 ${W} ${Ht}" data-top="${top}" data-s="${s}" data-mid="${mid}" data-line="${li}" role="img" aria-label="Music notation">${out}</svg>`)});
 return svgs.join('')}

/* playback of a list of tracks: [{items, el, sound}] */
let playing=null;
function playTracks(tracks,bpm,{onEnd,metro=false,count=0,num=4,den=4}={}){stopPlay();const a=ac();const spb=60/bpm;const t0=a.currentTime+.15+count*spb*(4/den);const timers=[];
 if(count||metro){const beatTk=96/den;const totTk=Math.max(...tracks.map(tr=>tr.items.reduce((x,i)=>x+i.tk,0)));const nb=Math.ceil(totTk/beatTk);
  for(let b=-count*1;b<nb;b++){if(b>=0&&!metro)break;const t=t0+b*beatTk/24*spb;click(t,((b%num)+num)%num===0,{vol:.6})}}
 let endT=t0;
 tracks.forEach(tr=>{let t=t0;tr.items.forEach((it,i)=>{const d=it.tk/24*spb;
  itemMidis(it).forEach(m=>tone(m,t,d*.92,{sound:tr.sound||'brass',vol:tr.vol??.45}));
  if(tr.el){const ms=(t-a.currentTime)*1000;timers.push(setTimeout(()=>{tr.el.querySelectorAll('.nt.on').forEach(e=>e.classList.remove('on'));tr.el.querySelectorAll(`.nt[data-i="${i}"]`).forEach(e=>{e.classList.add('on');if(tr.follow)e.scrollIntoView?.({block:'nearest',inline:'center'})})},ms))}
  t+=d});endT=Math.max(endT,t)});
 timers.push(setTimeout(()=>{tracks.forEach(tr=>tr.el&&tr.el.querySelectorAll('.nt.on').forEach(e=>e.classList.remove('on')));playing=null;onEnd&&onEnd()},(endT-a.currentTime)*1000+150));
 playing={timers,tracks,onEnd}}
function stopPlay(){if(!playing)return;playing.timers.forEach(clearTimeout);playing.tracks.forEach(tr=>tr.el&&tr.el.querySelectorAll('.nt.on').forEach(e=>e.classList.remove('on')));stopAll();const cb=playing.onEnd;playing=null;cb&&cb()}

/* ============ hero art ============ */
$('heroArt').innerHTML=`<svg viewBox="0 0 640 260" role="img" aria-label="A brass trombone with its slide extended">
<defs><linearGradient id="br" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#ffe08a"/><stop offset=".5" stop-color="#d89b1c"/><stop offset="1" stop-color="#8a5a06"/></linearGradient>
<radialGradient id="bell" cx=".3" cy=".5" r=".7"><stop offset="0" stop-color="#5a3a04"/><stop offset=".6" stop-color="#b47b12"/><stop offset="1" stop-color="#ffd76a"/></radialGradient></defs>
<ellipse cx="330" cy="236" rx="290" ry="12" fill="#000" opacity=".25"/>
<g stroke="#3a0812" stroke-width="2" opacity=".35">${[0,1,2,3,4].map(k=>`<line x1="0" x2="640" y1="${30+k*14}" y2="${30+k*14}"/>`).join('')}</g>
<path d="M120 92 L330 92 Q352 92 352 114 L352 120 Q352 142 330 142 L190 142" fill="none" stroke="url(#br)" stroke-width="11" stroke-linecap="round"/>
<path d="M190 142 L120 142" fill="none" stroke="url(#br)" stroke-width="11"/>
<path d="M120 80 C80 70 52 40 30 18 L30 214 C52 192 80 162 120 154 Z" fill="url(#bell)" stroke="#8a5a06" stroke-width="2"/>
<ellipse cx="30" cy="116" rx="14" ry="98" fill="#6a4305" stroke="#ffd76a" stroke-width="4"/>
<rect x="250" y="96" width="10" height="42" rx="4" fill="#b47b12"/>
<path d="M270 160 L585 160 Q612 160 612 186 Q612 212 585 212 L270 212" fill="none" stroke="url(#br)" stroke-width="10" stroke-linecap="round"/>
<path d="M300 160 L300 142 M300 212 L300 196" stroke="url(#br)" stroke-width="10"/>
<rect x="296" y="168" width="10" height="36" rx="4" fill="#b47b12"/>
<path d="M300 196 L270 196" stroke="url(#br)" stroke-width="10"/>
<path d="M300 92 L300 70 L262 70" fill="none" stroke="url(#br)" stroke-width="8" stroke-linecap="round"/>
<path d="M262 64 L240 62 L240 78 L262 76 Z" fill="#c9cdd2" stroke="#7b8088" stroke-width="2"/>
<g fill="#f3dfc4" font-family="Figtree,sans-serif" font-size="15" font-weight="700">${[1,2,3,4,5,6,7].map(k=>`<circle cx="${330+k*36}" cy="232" r="4" fill="#e2b03a"/><text x="${330+k*36}" y="252" text-anchor="middle">${k}</text>`).join('')}</g>
</svg>`;

/* ============ routing ============ */
const views=['home','warmups','exercises','lessons','metronome','score','record'];
let curView='home';const onShow={};
function route(){let h=location.hash.slice(1);if(!views.includes(h))h='home';curView=h;
 views.forEach(v=>$('v-'+v).classList.toggle('cur',v===h));
 document.querySelectorAll('#nav a').forEach(a=>a.classList.toggle('cur',a.getAttribute('href')==='#'+h));
 stopPlay();onShow[h]&&onShow[h]();window.scrollTo(0,0)}
addEventListener('hashchange',route);
const widthOf=el=>Math.min(el.clientWidth||600,1240);
const roMain=new ResizeObserver(()=>{clearTimeout(roMain.t);roMain.t=setTimeout(()=>{rer[curView]&&rer[curView]()},120)});
const rer={};

/* ============ HOME ============ */
onShow.home=()=>{const wd=store.get('wu_'+today(),[]);const ex=store.get('exstats',{});let c=0,t=0;Object.values(ex).forEach(v=>{c+=v.c;t+=v.t});
 const days=store.get('wudays',[]);let streak=0;{const d=new Date();for(;;){const k=d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');if(days.includes(k)){streak++;d.setDate(d.getDate()-1)}else break}}
 $('homeStats').innerHTML=[[wd.length+' / '+WU.length,'warm-ups done today'],[streak+(streak===1?' day':' days'),'warm-up streak'],[t?Math.round(c/t*100)+'%':'–','exercise accuracy ('+t+' answers)'],[store.get('lsdone',[]).length+' / '+LESSONS.length,'lessons read']]
  .map(([a,b])=>`<div class="card"><div class="stat">${a}</div><div class="mute">${b}</div></div>`).join('')};

/* ============ WARM-UPS ============ */
const chromUp=(a,b)=>{const r=[];for(let m=a;m<=b;m++)r.push(fromMidi(m,false));return r};
const chromDn=(a,b)=>{const r=[];for(let m=a;m>=b;m--)r.push(fromMidi(m,true));return r};
function seqFrom(notes,dur,extra={}){return notes.map(n=>({n:[n],dur,tk:DT[dur]*(extra.tup?2/3:1),tup:!!extra.tup}))}
function transpose(items,k){if(!k)return items;return items.map(it=>it.rest?it:{...it,n:it.n.map(n=>fromMidi(midiOf(n)+k,k>0?false:true))})}
const WU=[
 {t:'Breathing',type:'breath',d:'Stand tall and stretch before you pick up the horn. Breathe in for four counts while raising your arms over your head, hold for four, then breathe out for four while lowering them. Do four rounds and keep your shoulders loose.'},
 {t:'Mouthpiece buzz and glide',seq:'F3h@gliss. E3h Eb3h D3h | C3h Bb2h F2w',time:'4/4',bpm:60,shift:-1,steps:5,d:'On the mouthpiece alone, glide smoothly between every note with no tonguing. Keep the buzz centred and relaxed. Then move the whole pattern a half step lower.'},
 {t:'Long tones with repeats',seq:'F3h F3e F3 F3 F3 | F3w | D3h D3e D3 D3 D3 | D3w | Bb2h Bb2e Bb2 Bb2 Bb2 | Bb2w',time:'4/4',bpm:72,shift:-1,steps:6,d:'Hold the half note with a full, steady sound, then tongue the eighths lightly without changing the tone. Keep the air moving through the whole note. Continue down by half steps.'},
 {t:'Slide connections',seq:'F3q Eb3 D3 C3 | Bb2h F2h | F3q G3 A3 Bb3 | F3w',time:'4/4',bpm:70,shift:-1,steps:6,pos:true,d:'Move the slide quickly and exactly on time while the air keeps going, so each note connects with no gap or smear. The numbers under the notes are the slide positions.'},
 {t:'Lip slurs: two partials',seq:'Bb2q F3 Bb2 F3 | Bb2q F3 Bb3 F3 | Bb2w',time:'4/4',bpm:72,shift:-1,steps:6,pos:true,label:'Position',d:'Slur without the tongue, changing only the air and the lip. Each shift moves the pattern to the next slide position, from first to seventh.'},
 {t:'Lip slurs: harmonic series',seq:'Bb2e F3 Bb3 D4 Bb3 F3 | Bb2e F3 Bb3 D4 F4 D4 | Bb3e F3 Bb2 rq.',time:'6/8',bpm:66,shift:-1,steps:6,pos:true,label:'Position',d:'Keep the air fast and smooth as the notes climb, and do not pinch for the top note. Stay in the same slide position for the whole pattern, then move out one position.'},
 {t:'Flexibility in sixteenths',seq:'F3s Bb3 D4 F4 D4 Bb3 F3 Bb2 F3 Bb3 D4 F4 D4 Bb3 F3 Bb2 | Bb2w',time:'4/4',bpm:56,shift:-1,steps:6,pos:true,label:'Position',d:'Start slowly and keep every note even in time. Speed up only when each slur is clean. Shift out through the positions.'},
 {t:'Chromatic scale',gen:()=>[...seqFrom(chromUp(53,65),'e',{tup:true}),...seqFrom(chromDn(64,54),'e',{tup:true}),{n:[fromMidi(53)],dur:'h',tk:48},{rest:true,dur:'h',tk:48}],time:'4/4',bpm:60,shift:-1,steps:5,pos:true,d:'Play it tongued once and slurred once. The slide moves on every note, so keep it light and quick, and keep the triplets even.'},
 {t:'Interval study',seq:'Bb2e C3 Bb2 D3 Bb2 Eb3 Bb2 F3 | Bb2 G3 Bb2 A3 Bb2 Bb3 Bb2 A3 | Bb2 G3 Bb2 F3 Bb2 Eb3 Bb2 D3 | Bb2 C3 Bb2 rh',time:'4/4',bpm:76,shift:1,steps:5,d:'Keep coming back to the same low note while the top note climbs the scale. Aim for the same beautiful sound on both notes, and do not crack the low one.'},
 {t:'Wider intervals',seq:'Bb2e Bb3 C3 C4 D3 D4 Eb3 Eb4 | F3 F4 Eb3 Eb4 D3 D4 C3 C4 | Bb2h. rq',time:'4/4',bpm:72,shift:1,steps:5,d:'Natural slur where you can and keep the sound the same size from the bottom note to the top. Listen for the octaves to be in tune.'},
 {t:'Range builder arpeggios',seq:'Bb2e D3 F3 Bb3 D4 F4 | D4 Bb3 F3 D3 Bb2 F2 | Bb2h rq',time:'3/4',bpm:80,shift:1,steps:7,pos:true,d:'Slur the whole arpeggio. Each shift moves up a half step to the next key. When the top feels easy, try adding the next note of the arpeggio.'},
 {t:'Descending scales',seq:'F4e Eb4 D4 C4 Bb3 A3 G3 F3 | Eb3 D3 C3 Bb2 A2 G2 F2q',time:'4/4',bpm:84,shift:-1,steps:6,pos:true,d:'Play each scale in one breath, once legato and once detached. The tone should stay the same from top to bottom.'},
 {t:'Articulation',gen:()=>{const sc=['Bb2','C3','D3','Eb3','F3','G3','A3','Bb3'].map(parseNote);const r=[];
   sc.forEach(n=>r.push(...seqFrom([n],'e'),...seqFrom([n,n],'s'),...seqFrom([n],'e'),...seqFrom([n],'e')));
   r.push({n:[parseNote('Bb3')],dur:'q',tk:24},{rest:true,dur:'q',tk:24});return r},time:'2/4',bpm:80,shift:-1,steps:4,d:'Every note should start right away with a clear, ringing front. Keep the style and length the same on every repeat. Push the tempo a little each day.'},
 {t:'Glissando cool-down',seq:'F3h@gliss. Bb3h | E3h@gliss. A3h | Eb3h@gliss. Ab3h | D3w',time:'4/4',bpm:60,shift:-1,steps:4,d:'Pull the slide slowly and smoothly through each glide. This is for listening to your sound and relaxing after the hard work.'},
 {t:'Pedal to high B♭',seq:'Bb1q Bb2 F3 | Bb3 D4 F4 | Bb4h. | F4q D4 Bb3 | F3 Bb2 F2 | Bb1h.',time:'3/4',bpm:72,shift:-1,steps:5,pos:true,d:'This checks that you are warmed up and ready for the day: four B♭s across four octaves. Keep the sound open at both ends.'}
];
function wuItems(w,k){let items;if(w.gen)items=w.gen();else{
  const plain=w.seq.replace(/@\S+/g,'');const p=parseSeq(plain);const txts=w.seq.split(/\s+/).filter(t=>t!=='|').map(t=>t.split('@')[1]);p.forEach((it,i)=>{if(txts[i])it.txt=txts[i]});items=p}
 return transpose(items,(w.shift||0)*k)}
let wuCur=store.get('wucur',0),wuK=0,wuState={};
function wuDone(){return store.get('wu_'+today(),[])}
function renderWuList(){const done=wuDone();$('wuList').innerHTML=WU.map((w,i)=>`<button data-i="${i}" class="${i===wuCur?'cur':''}"><span class="chk ${done.includes(i)?'y':''}">${done.includes(i)?'✓':i+1}</span>${esc(w.t)}</button>`).join('');
 $('wuProg').style.width=(done.length/WU.length*100)+'%';$('wuCount').textContent=done.length+' of '+WU.length+' done today'}
$('wuList').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;wuCur=+b.dataset.i;wuK=0;store.set('wucur',wuCur);stopPlay();renderWu();if(innerWidth<800)$('wuMain').scrollIntoView({behavior:'smooth'})});
$('wuReset').onclick=()=>{store.set('wu_'+today(),[]);renderWuList()};
function markWu(i){const d=wuDone();if(!d.includes(i)){d.push(i);store.set('wu_'+today(),d);const days=store.get('wudays',[]);if(!days.includes(today())){days.push(today());store.set('wudays',days)}}renderWuList()}
let breathT=[];
function renderWu(){renderWuList();const w=WU[wuCur];const m=$('wuMain');const done=wuDone().includes(wuCur);
 const nav=`<div class="row" style="margin-top:14px"><button id="wuPrev" ${wuCur?'':'disabled'}>◀ Previous</button><button id="wuDoneB" class="${done?'on':''}">${done?'Done ✓':'Mark done'}</button><button id="wuNext" class="pri">${wuCur<WU.length-1?'Next ▶':'Finish'}</button></div>`;
 if(w.type==='breath'){m.innerHTML=`<div class="card"><h2>${wuCur+1}. ${esc(w.t)}</h2><p>${esc(w.d)}</p><div class="breath"><div id="brC">Ready</div></div><div class="row"><button id="brGo" class="pri">Start 4 rounds</button><button id="brStop">Stop</button></div>${nav}</div>`;
  $('brGo').onclick=()=>{breathT.forEach(clearTimeout);breathT=[];const c=$('brC');const ph=[['Breathe in',1.9],['Hold',1.9],['Breathe out',1]];let t=0;
   for(let r=0;r<4;r++)ph.forEach(([lab,sc],pi)=>{for(let k=0;k<4;k++){breathT.push(setTimeout(()=>{c.textContent=lab+' '+(k+1);if(k===0)c.style.transform=`scale(${sc})`;tone(pi===0?58:pi===1?65:53,ac().currentTime,.08,{sound:'piano',vol:.15})},t));t+=1000}});
   breathT.push(setTimeout(()=>{c.textContent='Done';c.style.transform='scale(1)';markWu(wuCur)},t))};
  $('brStop').onclick=()=>{breathT.forEach(clearTimeout);const c=$('brC');c.textContent='Ready';c.style.transform='scale(1)'}}
 else{const [num,den]=w.time.split('/').map(Number);const bpm=wuState['bpm'+wuCur]||w.bpm;const lab=w.label==='Position'?`Position ${wuK+1}`:(wuK?`${w.shift<0?'Down':'Up'} ${wuK} half step${wuK>1?'s':''}`:'Starting pattern');
  m.innerHTML=`<div class="card"><h2>${wuCur+1}. ${esc(w.t)}</h2><p>${esc(w.d)}</p>
  <div class="row" style="margin-bottom:8px"><button id="wuShD" ${wuK?'':'disabled'}>◀ Shift</button><b id="wuLab" style="min-width:150px;text-align:center">${lab}</b><button id="wuShU" ${wuK<w.steps?'':'disabled'}>Shift ▶</button>
  <span class="sep"></span><label><input type="checkbox" id="wuPos" ${wuState.pos??w.pos?'checked':''}> Slide positions</label></div>
  <div class="music" id="wuMus"></div>
  <div class="row" style="margin-top:10px"><button id="wuPlay" class="pri">Play</button><label><input type="checkbox" id="wuClick" ${wuState.click?'checked':''}> Click</label><label><input type="checkbox" id="wuMute" ${wuState.mute?'checked':''}> Click only (I play)</label><label><input type="checkbox" id="wuAll" ${wuState.all?'checked':''}> Play every shift</label>
  <label for="wuBpm" style="margin-left:auto">♩= <b id="wuBpmV">${bpm}</b></label><input type="range" id="wuBpm" min="30" max="200" value="${bpm}" style="max-width:200px"></div>${nav}</div>`;
  const draw=()=>{$('wuMus').innerHTML=render(wuItems(w,wuK),{num,den,width:widthOf($('wuMus')),s:innerWidth<600?8:10,pos:$('wuPos').checked})};draw();rer.warmups=draw;
  $('wuPos').onchange=e=>{wuState.pos=e.target.checked;draw()};
  $('wuShD').onclick=()=>{wuK--;stopPlay();renderWu()};$('wuShU').onclick=()=>{wuK++;stopPlay();renderWu()};
  $('wuBpm').oninput=e=>{wuState['bpm'+wuCur]=+e.target.value;$('wuBpmV').textContent=e.target.value};
  ['click','mute','all'].forEach(k=>$('wu'+k[0].toUpperCase()+k.slice(1)).onchange=e=>wuState[k]=e.target.checked);
  $('wuPlay').onclick=()=>{if(playing){stopPlay();return}
   const go=()=>{const items=wuItems(w,wuK);const b=+$('wuBpm').value;const mute=$('wuMute').checked;
    playTracks([{items,el:$('wuMus'),vol:mute?0:.45}],b,{metro:$('wuClick').checked||mute,count:1,num,den,onEnd:()=>{$('wuPlay').textContent='Play';if(!stopped&&$('wuAll').checked&&wuK<w.steps){wuK++;renderWu();setTimeout(()=>{$('wuAll').checked=true;wuState.all=true;$('wuPlay').click()},250)}else if(!stopped)markWu(wuCur)}});
    $('wuPlay').textContent='Stop'};let stopped=false;const orig=stopPlay;go();
   const btn=$('wuPlay');btn.onclick=()=>{stopped=true;stopPlay();btn.textContent='Play';btn.onclick=null;renderWu()}};}
 $('wuPrev').onclick=()=>{wuCur--;wuK=0;stopPlay();store.set('wucur',wuCur);renderWu()};
 $('wuNext').onclick=()=>{markWu(wuCur);if(wuCur<WU.length-1){wuCur++;wuK=0;store.set('wucur',wuCur);stopPlay();renderWu()}else toast('Warm-up finished. Nice work!')};
 $('wuDoneB').onclick=()=>{const d=wuDone();const i=d.indexOf(wuCur);if(i>=0){d.splice(i,1);store.set('wu_'+today(),d)}else markWu(wuCur);renderWu()}}
onShow.warmups=()=>{renderWu();roMain.observe($('wuMain'))};

/* ============ EXERCISES ============ */
const EX=[
 ['Staff identification','#1c3a8a',[['note','id','Note identification','Identify the displayed note.'],['key','id','Key signature identification','Identify the displayed key signature.'],['interval','id','Interval identification','Identify the displayed interval.'],['scale','id','Scale identification','Identify the displayed scale.'],['chord','id','Chord identification','Identify the displayed chord.']]],
 ['Staff construction','#8e2236',[['note','build','Note construction','Construct the requested note.'],['key','build','Key signature construction','Construct the requested key signature.'],['interval','build','Interval construction','Construct the requested interval.'],['scale','build','Scale construction','Construct the requested scale.'],['chord','build','Chord construction','Construct the requested chord.']]],
 ['Keyboard identification','#3d3d3d',[['note','kb','Keyboard note identification','Identify the highlighted piano key.'],['note','kbrev','Keyboard reverse identification','Identify the note by pressing a piano key.'],['interval','kb','Keyboard interval identification','Identify the interval of the highlighted piano keys.'],['scale','kb','Keyboard scale identification','Identify the scale of the highlighted piano keys.'],['chord','kb','Keyboard chord identification','Identify the chord of the highlighted piano keys.']]],
 ['Slide position identification','#a8630e',[['note','slide','Slide note identification','Identify the note at the marked slide position and partial.'],['note','slidepos','Slide position finder','Choose a slide position for the displayed note.'],['interval','slide','Slide interval identification','Identify the interval between the marked slide positions.'],['chord','slide','Slide chord identification','Identify the chord of the marked slide positions.']]],
 ['Ear training','#6b2a8a',[['note','earkb','Keyboard ear training','Listen and press the piano key of the played note.'],['note','ear','Note ear training','Listen and identify the played note after a B♭ reference.'],['interval','ear','Interval ear training','Listen and identify the played interval.'],['scale','ear','Scale ear training','Listen and identify the played scale.'],['chord','ear','Chord ear training','Listen and identify the played chord.']]]];
const ICO={note:'♯o',key:'♭♭',interval:'8',scale:'♪',chord:'≡'};
$('exList').innerHTML=EX.map(([g,col,xs],gi)=>`<div class="grp">${esc(g)}</div><div class="list">${xs.map(([tp,md,t,d],xi)=>`<button data-g="${gi}" data-x="${xi}"><span class="ico" style="background:${col}">${md==='kbrev'||md==='earkb'?'🎹'.replace('🎹','▥'):ICO[tp]}</span><span><b>${esc(t)}</b><span class="d">${esc(d)}</span></span><span class="small mute" style="margin-left:auto" data-st="${tp}_${md}"></span></button>`).join('')}</div>`).join('');
$('exList').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;const [tp,md,t]=EX[b.dataset.g][2][b.dataset.x];startEx(tp,md,t,EX[b.dataset.g][1])});
function exStatsUI(){const st=store.get('exstats',{});document.querySelectorAll('[data-st]').forEach(e=>{const v=st[e.dataset.st];e.textContent=v?Math.round(v.c/v.t*100)+'% of '+v.t:''})}
onShow.exercises=()=>{$('exHome').hidden=false;$('exRun').hidden=true;exStatsUI()};

let EXS={};
const exSet=store.get('exset',{clef:'bass',acc:true,harm:false});
function rangeFor(clef){const m=CLEF[clef].mid;return[m-9,m+9]}
function genNote(clef,acc){const[a,b]=rangeFor(clef);const d=a+rnd(b-a+1);return{l:d%7,o:Math.floor(d/7),a:acc?pick([-1,0,0,1]):0}}
function genRoot(clef,lo,hi){const m=CLEF[clef].mid;const d=m+lo+rnd(hi-lo+1);return{l:d%7,o:Math.floor(d/7),a:exSet.acc?pick([-1,0,0,0,1]):0}}
function genQ(tp,clef){for(let tries=0;tries<200;tries++){
 if(tp==='note'){const n=genNote(clef,exSet.acc);return{notes:[n],ans:nameOf(n),pool:LET.split('').flatMap((L,l)=>exSet.acc?[-1,0,1].map(a=>LET[l]+ACC[a]):[L])}}
 if(tp==='key'){const f=rnd(15)-7;return{f,ans:keyName(f),pool:MAJ.map((_,i)=>keyName(i-7))}}
 if(tp==='interval'){const r=genRoot(clef,-6,0);const [num,semi,name]=pick(INTS);const b=spell(r,num-1,semi);if(Math.abs(b.a)>1||Math.abs(r.a)>1)continue;return{notes:[r,b],ans:name,pool:INTS.map(x=>x[2]),semi}}
 if(tp==='scale'){const r=genRoot(clef,-6,-2);const [name,offs,semis]=pick(SCALES);const ns=offs.map((o,i)=>spell(r,o,semis[i]));if(ns.some(n=>Math.abs(n.a)>1))continue;
  return{notes:ns,ans:nameOf(r)+' '+name.toLowerCase(),type:name,root:r,poolFn:()=>{const alt=SCALES.map(s=>nameOf(r)+' '+s[0].toLowerCase());const r2=fromMidi(midiOf(r)+pick([1,2,-1,-2,5,7]));alt.push(nameOf(r2)+' '+name.toLowerCase());return alt}}}
 if(tp==='chord'){const r=genRoot(clef,-6,0);const [name,semis]=pick(CHORDS);const ns=semis.map((x,i)=>spell(r,i*2,x));if(ns.some(n=>Math.abs(n.a)>1))continue;
  return{notes:ns,ans:nameOf(r)+' '+name.toLowerCase(),type:name,root:r,poolFn:()=>{const alt=CHORDS.map(c=>nameOf(r)+' '+c[0].toLowerCase());const r2=fromMidi(midiOf(r)+pick([1,2,-1,-2]));alt.push(nameOf(r2)+' '+name.toLowerCase());return alt}}}}}
function choicesFrom(ans,pool,n=6){const others=shuffle([...new Set(pool)].filter(x=>x!==ans)).slice(0,n-1);return shuffle([ans,...others])}

function startEx(tp,md,title,col){$('exHome').hidden=true;const R=$('exRun');R.hidden=false;
 EXS={tp,md,title,c:0,t:0,streak:0,q:null};
 const staffSet=['id','build','kbrev'].includes(md);
 R.innerHTML=`<div class="row" style="margin-bottom:10px"><button id="exBack">◀ All exercises</button><h2 style="margin:0 0 0 6px;flex:1">${esc(title)}</h2></div>
 <div class="card"><div class="row" style="justify-content:space-between"><div class="score"><span>Correct <span id="exC">0</span> / <span id="exT">0</span></span><span>Streak <span id="exS">0</span></span></div>
 <div class="row">${staffSet?`<select id="exClef" aria-label="Clef"><option value="bass">Bass clef</option><option value="tenor">Tenor clef</option><option value="treble">Treble clef</option><option value="alto">Alto clef</option></select>`:''}${['note','interval','scale','chord'].includes(tp)&&!['slide','slidepos','kb','kbrev','earkb','ear'].includes(md)?`<label><input type="checkbox" id="exAcc" ${exSet.acc?'checked':''}> Accidentals</label>`:''}</div></div>
 <p id="exPrompt" style="font-size:20px;font-weight:700;margin:14px 0 6px"></p>
 <div id="exDisp"></div><div id="exCtl"></div><div class="fb" id="exFb"></div>
 <div class="row"><button id="exNext">Next question</button>${md.startsWith('ear')?'<button id="exAgain">Play again</button>':''}</div></div>`;
 if($('exClef')){$('exClef').value=exSet.clef;$('exClef').onchange=e=>{exSet.clef=e.target.value;store.set('exset',exSet);nextQ()}}
 if($('exAcc'))$('exAcc').onchange=e=>{exSet.acc=e.target.checked;store.set('exset',exSet);nextQ()};
 $('exBack').onclick=()=>{stopPlay();onShow.exercises()};$('exNext').onclick=nextQ;
 if($('exAgain'))$('exAgain').onclick=()=>playQ();
 rer.exercises=()=>{if(!$('exRun').hidden)drawQ()};roMain.observe(R);nextQ()}
function score(ok){const st=store.get('exstats',{});const k=EXS.tp+'_'+EXS.md;st[k]=st[k]||{c:0,t:0};st[k].t++;if(ok)st[k].c++;store.set('exstats',st);
 EXS.t++;if(ok){EXS.c++;EXS.streak++}else EXS.streak=0;$('exC').textContent=EXS.c;$('exT').textContent=EXS.t;$('exS').textContent=EXS.streak}
function feedback(ok,msg){const f=$('exFb');f.className='fb '+(ok?'ok':'no');f.textContent=msg;if(ok)setTimeout(()=>{if(EXS.q===curQ)nextQ()},1100)}
let curQ=null;
const ROOTPC=[0,2,4,5,7,9,11];
function nextQ(){stopPlay();const{tp,md}=EXS;const clef=exSet.clef;$('exFb').textContent='';$('exFb').className='fb';let q;
 if(md==='id'||md==='build'){q=genQ(tp,clef);q.clef=clef}
 else if(md==='kb'||md==='kbrev'||md==='earkb'){const base=48;
  if(tp==='note'){const m=base+rnd(24);q={midis:[m],ans:PC[m%12],pool:PC}}
  if(tp==='interval'){const s=1+rnd(12);const a=base+rnd(24-s);q={midis:[a,a+s],ans:SEMI[s],pool:SEMI.slice(1)}}
  if(tp==='scale'){const [name,,semis]=pick(SCALES);const a=base+rnd(10);q={midis:semis.map(x=>a+x),ans:name,pool:SCALES.map(s=>s[0])}}
  if(tp==='chord'){const [name,semis]=pick(CHORDS);const a=base+rnd(12);q={midis:semis.map(x=>a+x),ans:name,pool:CHORDS.map(s=>s[0])}}
  if(md==='kbrev'){const n=genNote(clef,true);const mm=midiOf(n);q={notes:[n],clef,target:((mm%12)+12)%12,ans:nameOf(n)}}}
 else if(md==='slide'||md==='slidepos'){const marks=[];
  if(md==='slidepos'){const ok=[];for(let m=40;m<=72;m++)if(slideOpts(m).some(x=>x.partial>1))ok.push(m);const m=pick(ok);q={notes:[fromMidi(m,pick([true,false]))],clef:'bass',valid:slideOpts(m).filter(x=>x.partial>1).map(x=>x.pos),midi:m}}
  else{const mk=()=>{const partial=pick([2,3,4,5,6,8]);const pos=1+rnd(7);return{pos,partial,m:PART[partial]-pos+1}};
   if(tp==='note'){const k=mk();q={marks:[k],ans:PC[k.m%12],pool:PC}}
   if(tp==='interval'){let a,b;do{a=mk();b=mk()}while(Math.abs(a.m-b.m)<1||Math.abs(a.m-b.m)>12);q={marks:[a,b],ans:SEMI[Math.abs(a.m-b.m)],pool:SEMI.slice(1)}}
   if(tp==='chord'){for(;;){const [name,semis]=pick(CHORDS.slice(0,4));const r=40+rnd(20);const ms=semis.map(x=>r+x);const mks=ms.map(m=>{const o=slideOpts(m).filter(x=>x.partial>1);return o.length?{...pick(o),m}:null});if(mks.every(Boolean)){q={marks:mks,ans:name,pool:CHORDS.slice(0,4).map(c=>c[0])};break}}}}}
 else if(md==='ear'){const base=46;
  if(tp==='note'){const m=base+rnd(22);q={midis:[m],ans:PC[m%12],pool:PC,ref:true}}
  if(tp==='interval'){const s=1+rnd(12);const a=base+rnd(14);q={midis:[a,a+s],ans:SEMI[s],pool:SEMI.slice(1)}}
  if(tp==='scale'){const [name,,semis]=pick(SCALES);const a=base+rnd(10);q={midis:semis.map(x=>a+x),ans:name,pool:SCALES.map(s=>s[0])}}
  if(tp==='chord'){const [name,semis]=pick(CHORDS);const a=base+rnd(12);q={midis:semis.map(x=>a+x),ans:name,pool:CHORDS.map(s=>s[0])}}}
 if(md==='earkb'){const m=48+rnd(24);q={midis:[m],target:m%12,ans:PC[m%12]}}
 q.answered=false;EXS.q=q;curQ=q;q.built=[];
 const P={note:'Name this note.',key:'Name this key signature.',interval:'Name this interval.',scale:'Name this scale.',chord:'Name this chord.'};
 let pr=P[tp];
 if(md==='build'){pr=tp==='note'?`Place ${q.ans} on the staff (any octave).`:tp==='key'?`Build the key signature for ${q.ans}.`:tp==='interval'?`Build a ${q.ans.toLowerCase()} above the given note.`:tp==='scale'?`Build the ${q.ans} scale, ascending.`:`Build ${q.ans.startsWith('A')||q.ans.startsWith('E')?'an':'a'} ${q.ans} chord in root position.`}
 if(md==='kb')pr=tp==='note'?'Name the highlighted key.':`Name the ${tp} on the highlighted keys.`;
 if(md==='kbrev')pr='Press the piano key for this note.';
 if(md==='slide')pr=tp==='note'?'Which note is played here?':`Name the ${tp} formed by the marked positions.`;
 if(md==='slidepos')pr='Which slide position plays this note?';
 if(md==='ear')pr=tp==='note'?'You hear B♭ first, then a mystery note. Name the mystery note.':`Name the ${tp} you hear.`;
 if(md==='earkb')pr='Listen, then press the matching piano key.';
 $('exPrompt').textContent=pr;drawQ();
 if(md==='ear'||md==='earkb')setTimeout(playQ,200)}
function playQ(){const q=EXS.q;if(!q||!q.midis)return;const a=ac();let t=a.currentTime+.1;
 if(q.ref){tone(58,t,.7,{sound:'piano',vol:.5});t+=1.1}
 if(EXS.tp==='chord'){q.midis.forEach((m,i)=>tone(m,t+i*.45,.4,{sound:'piano'}));t+=q.midis.length*.45+.2;q.midis.forEach(m=>tone(m,t,1.4,{sound:'piano',vol:.35}))}
 else q.midis.forEach((m,i)=>tone(m,t+i*.55,.5,{sound:'piano'}))}
function kbSVG(lo,hi,marks=[],clickable=false){const whites=[];for(let m=lo;m<=hi;m++)if(NAT.includes(m%12))whites.push(m);const ww=40,W=whites.length*ww,Hh=170;let o='';
 whites.forEach((m,i)=>{o+=`<rect data-m="${m}" x="${i*ww}" y="0" width="${ww}" height="${Hh}" rx="4" fill="${marks.includes(m)?'var(--brass)':'#fff'}" stroke="#555"/>`;if(m%12===0)o+=`<text x="${i*ww+ww/2}" y="${Hh-10}" text-anchor="middle" font-size="13" fill="#555" pointer-events="none">C${Math.floor(m/12)-1}</text>`});
 whites.forEach((m,i)=>{const b=m+1;if(b<=hi&&!NAT.includes(b%12))o+=`<rect data-m="${b}" x="${i*ww+ww*.65}" y="0" width="${ww*.7}" height="${Hh*.62}" rx="3" fill="${marks.includes(b)?'var(--brass)':'#222'}" stroke="#111"/>`});
 return`<div class="kb"><svg viewBox="-1 -1 ${W+2} ${Hh+2}" role="img" aria-label="Piano keyboard" style="${clickable?'cursor:pointer':''}">${o}</svg></div>`}
function slideSVG(marks){const W=760,Hh=180;let o=`<rect x="20" y="60" width="160" height="16" rx="8" fill="#b47b12"/><path d="M20 40 C60 50 90 60 110 64 L110 72 C90 76 60 86 20 96Z" fill="#d89b1c"/>`;
 const x0=180,step=78;o+=`<rect x="${x0}" y="58" width="${step*6+90}" height="10" rx="5" fill="#d89b1c"/><rect x="${x0}" y="78" width="${step*6+90}" height="10" rx="5" fill="#d89b1c"/>`;
 for(let p=1;p<=7;p++){const x=x0+(p-1)*step+40;o+=`<line x1="${x}" x2="${x}" y1="98" y2="112" stroke="var(--mute)" stroke-width="2"/><text x="${x}" y="130" text-anchor="middle" font-size="16" font-weight="700" fill="var(--ink)">${p}</text>`}
 marks.forEach((k,i)=>{const x=x0+(k.pos-1)*step+40;const y=150+(i%3)*0;o+=`<circle cx="${x}" cy="${36-i*0}" r="15" fill="var(--wine2)" stroke="var(--brass)" stroke-width="3" transform="translate(${(i-(marks.length-1)/2)*8} 0)"/><text x="${x+(i-(marks.length-1)/2)*8}" y="41" text-anchor="middle" font-size="14" font-weight="800" fill="#fff">${i+1}</text>`});
 return`<div class="slidebox"><svg viewBox="0 0 ${W} ${Hh}" role="img" aria-label="Trombone slide positions">${o}</svg></div><p class="small" style="text-align:center">${marks.map((k,i)=>`<b>${marks.length>1?'Mark '+(i+1)+': ':''}</b>position ${k.pos}, partial ${k.partial}`).join(' · ')}</p>`}
function drawQ(){const q=EXS.q;if(!q)return;const{tp,md}=EXS;const D=$('exDisp'),C=$('exCtl');const W=Math.min(widthOf(D),640);const s=innerWidth<600?11:13;
 const ansButtons=(pool)=>{C.innerHTML=`<div class="choices">${choicesFrom(q.ans,pool).map(c=>`<button>${esc(c)}</button>`).join('')}</div>`;
  C.querySelectorAll('button').forEach(b=>b.onclick=()=>{if(q.answered)return;const ok=b.textContent===q.ans;if(!ok){b.classList.add('no');if(!q.miss){q.miss=1;score(false)}feedback(false,'Not quite. Try again.');return}
   b.classList.add('ok');q.answered=true;if(!q.miss)score(true);feedback(true,'Correct: '+q.ans+'.')})};
 if(md==='id'){const items=tp==='key'?[]:tp==='chord'?[{n:q.notes,dur:'w',tk:96}]:q.notes.map(n=>({n:[n],dur:'w',tk:96}));
  D.innerHTML=`<div class="music">${render(items,{clef:q.clef,f:tp==='key'?q.f:0,time:false,width:Math.min(W,tp==='scale'?560:tp==='key'?300:300),s,final:false})}</div>`;ansButtons(q.pool||q.poolFn())}
 else if(md==='kb'){D.innerHTML=kbSVG(48,71,q.midis);ansButtons(q.pool)}
 else if(md==='ear'){D.innerHTML=`<div class="row" style="justify-content:center;margin:16px"><button class="pri" id="exPlayBig" style="min-width:180px">▶ Play sound</button></div>`;$('exPlayBig').onclick=playQ;ansButtons(q.pool)}
 else if(md==='slide'){D.innerHTML=slideSVG(q.marks);ansButtons(q.pool)}
 else if(md==='slidepos'){D.innerHTML=`<div class="music">${render([{n:q.notes,dur:'w',tk:96}],{clef:'bass',time:false,width:Math.min(W,300),s,final:false})}</div>`;
  C.innerHTML=`<div class="choices">${[1,2,3,4,5,6,7].map(p=>`<button data-p="${p}">Position ${p}</button>`).join('')}</div>`;
  C.querySelectorAll('button').forEach(b=>b.onclick=()=>{if(q.answered)return;const ok=q.valid.includes(+b.dataset.p);if(!ok){b.classList.add('no');if(!q.miss){q.miss=1;score(false)}feedback(false,'Not that one. Try again.');return}
   b.classList.add('ok');q.answered=true;if(!q.miss)score(true);feedback(true,`Correct. ${fullName(q.notes[0])} is in position ${q.valid.join(' or ')}.`)})}
 else if(md==='kbrev'||md==='earkb'){D.innerHTML=(md==='kbrev'?`<div class="music">${render([{n:q.notes,dur:'w',tk:96}],{clef:q.clef,time:false,width:Math.min(W,300),s,final:false})}</div>`:`<div class="row" style="justify-content:center;margin:12px"><button class="pri" id="exPlayBig">▶ Play note</button></div>`)+kbSVG(48,71,[],true);
  if($('exPlayBig'))$('exPlayBig').onclick=playQ;C.innerHTML='';
  D.querySelector('.kb svg').addEventListener('click',e=>{const r=e.target.closest('rect');if(!r||q.answered)return;const m=+r.dataset.m;tone(m,ac().currentTime,.5,{sound:'piano'});
   const tgt=md==='kbrev'?q.target:q.target;if(m%12===tgt){r.setAttribute('fill','var(--ok)');q.answered=true;if(!q.miss)score(true);feedback(true,'Correct: '+(md==='kbrev'?q.ans:PC[tgt])+'.')}
   else{r.setAttribute('fill','var(--bad)');if(!q.miss){q.miss=1;score(false)}feedback(false,'Not that key. Try again.');setTimeout(()=>r.setAttribute('fill',NAT.includes(m%12)?'#fff':'#222'),500)}})}
 else if(md==='build')drawBuild(W,s)}
/* construction */
let bAcc=0;
function drawBuild(W,s){const q=EXS.q,{tp}=EXS,D=$('exDisp'),C=$('exCtl');const fixed=(tp==='interval'||tp==='scale'||tp==='chord')?[q.notes[0]]:[];
 const all=[...fixed,...q.built];let items;
 if(tp==='key')items=q.built.map(n=>({n:[n],dur:'q',tk:24,acc:1}));
 else if(tp==='chord')items=all.length?[{n:all.slice().sort((a,b)=>dOf(a)-dOf(b)),dur:'w',tk:96}]:[];
 else items=all.map(n=>({n:[n],dur:'w',tk:96}));
 let html;
 if(tp==='key'){html=render([],{clef:q.clef,time:false,width:W,s,final:false});
  // overlay placed accidentals
  const mid=CLEF[q.clef].mid,top=6.5*s;const extra=q.built.map((n,i)=>accSVG(n.a,s*5+i*1.4*s,top+2*s-(dOf(n)-mid)*s/2,s)).join('');html=html.replace('</svg>',extra+'</svg>')}
 else html=render(items,{clef:q.clef,time:false,width:W,s,final:false,showAll:true});
 D.innerHTML=`<div class="music" id="bStaff" style="cursor:crosshair">${html}</div>`;
 C.innerHTML=`<div class="row" style="margin-top:10px">${(tp==='key'?[[1,'♯'],[-1,'♭']]:[[-1,'♭'],[0,'♮'],[1,'♯']]).map(([a,g])=>`<button data-a="${a}" class="${bAcc===a?'on':''}" style="font-size:22px;min-width:52px">${g}</button>`).join('')}<button id="bUndo">Undo</button><button id="bClear">Clear</button><button id="bCheck" class="pri">Check</button></div><p class="small mute">Tap the staff to place ${tp==='key'?'sharps or flats':'notes'}. Pick ${tp==='key'?'♯ or ♭':'♭, ♮ or ♯'} first.</p>`;
 if(tp==='key'&&bAcc===0)bAcc=1;
 C.querySelectorAll('[data-a]').forEach(b=>b.onclick=()=>{bAcc=+b.dataset.a;drawBuild(W,s)});
 $('bUndo').onclick=()=>{q.built.pop();drawBuild(W,s)};$('bClear').onclick=()=>{q.built=[];drawBuild(W,s)};
 const svg=D.querySelector('svg');svg.addEventListener('click',e=>{if(q.answered)return;const r=svg.getBoundingClientRect();const y=(e.clientY-r.top)*(svg.viewBox.baseVal.height/r.height);
  const top=+svg.dataset.top,mid=+svg.dataset.mid;const d=Math.round(mid-(y-top-2*s)/(s/2));const n={l:((d%7)+7)%7,o:Math.floor(d/7),a:tp==='key'?(bAcc||1):bAcc};
  const max={note:1,key:7,interval:1,scale:q.notes.length-1,chord:q.notes.length-1}[tp];if(q.built.length>=max){if(max===1)q.built=[];else{toast('That is enough notes. Press Check or Undo.');return}}
  q.built.push(n);if(tp!=='key')tone(midiOf(n),ac().currentTime,.4,{sound:'piano'});drawBuild(W,s)});
 $('bCheck').onclick=()=>{if(q.answered)return;let ok;
  if(tp==='note')ok=q.built.length===1&&nameOf(q.built[0])===q.ans;
  else if(tp==='key'){const want=new Set(Array.from({length:Math.abs(q.f)},(_,i)=>(q.f>0?SH_L:FL_L)[i]+'_'+(q.f>0?1:-1)));const got=new Set(q.built.map(n=>n.l+'_'+n.a));ok=want.size===got.size&&[...want].every(x=>got.has(x))&&q.built.length===want.size}
  else{const want=q.notes.slice(1).map(fullName).sort().join();const got=q.built.map(fullName).sort().join();ok=want===got}
  if(ok){q.answered=true;if(!q.miss)score(true);feedback(true,'Correct!');if(tp!=='key')playTracks([{items:tp==='chord'?[{n:q.notes,dur:'w',tk:96}]:q.notes.map(n=>({n:[n],dur:'q',tk:24}))}],110)}
  else{if(!q.miss){q.miss=1;score(false)}const sol=tp==='key'?(q.f?`${Math.abs(q.f)} ${q.f>0?'sharps':'flats'}: `+Array.from({length:Math.abs(q.f)},(_,i)=>LET[(q.f>0?SH_L:FL_L)[i]]+(q.f>0?'♯':'♭')).join(' '):'no sharps or flats'):q.notes.map(nameOf).join(' ');feedback(false,'Not yet. The answer is '+sol+'.')}}}

/* ============ LESSONS ============ */
const L=(g,t,d,body)=>({g,t,d,body});
const LESSONS=[
 L('The basics','The staff, clefs, and ledger lines','Learn about the staff, treble and bass clefs, and ledger lines.',[
  'Music is written on a <b>staff</b> of five lines and four spaces. Notes higher on the staff sound higher. The seven note names, A B C D E F G, repeat over and over as you go up.',
  'A <b>clef</b> tells you which note sits on which line. The <b>bass clef</b>, the trombone\'s main clef, has two dots around the fourth line, which makes that line F. From the bottom, the lines are G B D F A and the spaces are A C E G.',
  ['bass','G2w B2 D3 F3 A3','Bass clef lines: G B D F A'],['bass','A2w C3 E3 G3','Bass clef spaces: A C E G'],
  'The <b>treble clef</b> curls around the second line, which makes that line G. Its lines are E G B D F. Trombonists also read <b>tenor clef</b>, a C clef whose middle points to the fourth line, which is middle C.',
  ['treble','E4w G4 B4 D5 F5','Treble clef lines: E G B D F'],['tenor','C4w D4 E4 F4','Tenor clef: middle C on the fourth line'],
  '<b>Ledger lines</b> are short extra lines for notes above or below the staff. Middle C sits one ledger line above the bass staff.',
  ['bass','C2w D2 E2 C4 D4 E4','Ledger lines below and above the bass staff']]),
 L('The basics','Note duration','Learn about five types of notes and how flags affect note duration.',[
  'A note\'s shape tells you how long it lasts. A <b>whole note</b> is an open head with no stem and lasts four beats in 4/4. A <b>half note</b> adds a stem and lasts two beats. A <b>quarter note</b> is filled in and lasts one beat.',
  'Each <b>flag</b> on the stem cuts the length in half. An <b>eighth note</b> has one flag and lasts half a beat, and a <b>sixteenth note</b> has two flags and lasts a quarter of a beat. Groups of eighths and sixteenths are joined with <b>beams</b> instead of flags.',
  ['bass','F3w | F3h F3 | F3q F3 F3 F3 | F3e F3 F3 F3 F3 F3 F3 F3 | F3s F3 F3 F3 F3 F3 F3 F3 F3 F3 F3 F3 F3 F3 F3 F3','Whole, half, quarter, eighth and sixteenth notes'],
  'Stems go up on the right for notes below the middle line, and down on the left for notes on or above it.']),
 L('The basics','Measures and time signature','Learn about measures and how many notes each can contain.',[
  'Music is divided into <b>measures</b> (bars) by <b>bar lines</b>. A double bar with a thick line marks the end.',
  'The <b>time signature</b> sits at the start. The top number tells how many beats are in each measure, and the bottom number tells which note gets the beat: 4 means a quarter note, 2 a half note and 8 an eighth note.',
  ['bass','Bb2q D3 F3 D3 | Bb2h F3h | Bb2w','4/4: four quarter-note beats in each measure','4/4'],['bass','Bb2q D3 F3 | Bb3h. ','3/4: three beats in each measure','3/4'],
  'Every measure must add up to exactly what the time signature says.']),
 L('The basics','Rest duration','Learn about the different types of rest.',[
  'A <b>rest</b> is a measured silence. Each note value has a matching rest. The <b>whole rest</b> hangs from the fourth line, the <b>half rest</b> sits on the middle line, and the <b>quarter rest</b> is a zigzag. Eighth and sixteenth rests have one and two flags.',
  ['bass','rw | rh rh | rq rq rq rq | re re re re re re re re | rs rs rs rs rs rs rs rs rs rs rs rs rs rs rs rs','Whole, half, quarter, eighth and sixteenth rests'],
  'A whole rest also means a full measure of silence in any time signature. Rests are where a brass player breathes, so plan your breaths around them.']),
 L('The basics','Dots and ties','Learn how dots and ties modify the duration of notes.',[
  'A <b>dot</b> after a note adds half of its value. A dotted half note lasts 2 + 1 = 3 beats, and a dotted quarter lasts 1 + ½ = 1½ beats.',
  ['bass','F3h. Bb2q | F3q. F3e Bb3h','Dotted half and dotted quarter notes'],
  'A <b>tie</b> is a curved line joining two notes of the same pitch. You play them as one note lasting both values. Ties let a note cross a bar line, which a dot cannot do. Do not confuse ties with slurs, which join different pitches.']),
 L('The basics','Steps and accidentals','Learn about half steps, whole steps, and the different types of accidentals.',[
  'A <b>half step</b> is the smallest distance in Western music, such as E to F or B to C. On trombone, moving the slide out one position lowers the pitch by a half step. A <b>whole step</b> is two half steps.',
  '<b>Accidentals</b> change a note: a <b>sharp</b> (♯) raises it a half step, a <b>flat</b> (♭) lowers it, and a <b>natural</b> (♮) cancels earlier sharps or flats. Double sharps and double flats move a note two half steps. An accidental lasts until the end of the measure.',
  ['bass','F3q F#3 Gb3 Gn3','F, F♯, G♭ and G natural'],
  'F♯ and G♭ are the same pitch spelled two ways. These are called <b>enharmonic</b> notes.']),
 L('Rhythm and meter','Simple and compound meter','Learn how basic time signatures are classified.',[
  'In <b>simple meter</b>, each beat divides into two equal parts. 2/4, 3/4 and 4/4 are simple duple, triple and quadruple meters.',
  'In <b>compound meter</b>, each beat divides into three. 6/8 has two beats, each a dotted quarter split into three eighths. 9/8 has three beats and 12/8 has four.',
  ['bass','Bb2e D3 F3 Bb3 F3 D3 | Bb2q. F3q.','6/8: two dotted-quarter beats, each split into three','6/8'],
  'To find the number of beats in compound meter, divide the top number by three.']),
 L('Rhythm and meter','Odd meter','Learn about more complex time signatures.',[
  '<b>Odd meters</b> such as 5/8, 7/8 and 5/4 mix groups of two and three. 7/8 is often felt as 2+2+3 or 3+2+2. Count the small groups to find where the long beat falls.',
  ['bass','F3e F3 G3 G3 A3 A3 Bb3 | F3q. F3q F3q','7/8 grouped 2+2+3','7/8'],
  'Practise odd meters by counting the small notes out loud first, then by clapping only the start of each group.']),
 L('Scales and key signatures','The major scale','Learn how to construct the major scale.',[
  'A <b>major scale</b> uses all seven letter names in order, with the pattern whole, whole, half, whole, whole, whole, half. The half steps fall between notes 3–4 and 7–8.',
  ['bass','Bb2q C3 D3 Eb3 F3 G3 A3 Bb3','B♭ major: W W H W W W H'],['bass','F2q G2 A2 Bb2 C3 D3 E3 F3','F major'],
  'B♭ major is the trombone\'s home scale. Learn all twelve so your slide finds them without thinking.']),
 L('Scales and key signatures','The minor scales','Learn how to construct the three different types of minor scales.',[
  'The <b>natural minor</b> scale follows the pattern W H W W H W W. The <b>harmonic minor</b> raises the 7th note a half step, which leaves a step and a half between 6 and 7. The <b>melodic minor</b> raises both 6 and 7 going up and uses natural minor coming down.',
  ['bass','G2q A2 Bb2 C3 D3 Eb3 F3 G3','G natural minor'],['bass','G2q A2 Bb2 C3 D3 Eb3 F#3 G3','G harmonic minor'],['bass','G2q A2 Bb2 C3 D3 E3 F#3 G3 | Fn3 Eb3 D3 C3 Bb2 A2 G2h','G melodic minor, up and down']]),
 L('Scales and key signatures','Scale degrees','Learn the special names for each note of a scale.',[
  'Each note of a scale has a number and a name: 1 tonic, 2 supertonic, 3 mediant, 4 subdominant, 5 dominant, 6 submediant, 7 leading tone (subtonic when it is a whole step below the tonic), and 8 tonic again.',
  ['bass','Bb2q C3 D3 Eb3 F3 G3 A3 Bb3','B♭ major: tonic to tonic'],
  'The tonic feels like home, the dominant pulls back to it, and the leading tone pulls up to the tonic.']),
 L('Scales and key signatures','Key signatures','Learn about key signatures and the special ordering of accidentals.',[
  'A <b>key signature</b> lists the sharps or flats used throughout a piece, so they do not have to be written on every note.',
  'Sharps always appear in the order F C G D A E B. Flats appear in the reverse order: B E A D G C F.',
  ['bass','','Seven sharps (C♯ major)',null,7],['bass','','Seven flats (C♭ major)',null,-7],
  'Each key signature belongs to one major key and one <b>relative minor</b>, which starts on the 6th note of the major scale. Two flats is B♭ major or G minor.']),
 L('Scales and key signatures','Key signature calculation','Learn a method for mathematically calculating key signatures.',[
  'Give each letter a number of sharps: C=0, G=1, D=2, A=3, E=4, B=5, F=6. Adding a sharp to the key name adds 7, and adding a flat subtracts 7. A negative answer means that many flats.',
  'Examples: B♭ = 5 − 7 = −2, so two flats. E♭ = 4 − 7 = −3, three flats. F♯ = 6 + 7 = 13? Too many, so use F = −1 instead: F has one flat, and F♯ = −1 + 7 = 6 sharps.',
  'For minor keys, find the relative major first: it is three half steps above the minor tonic. C minor → E♭ major → three flats.']),
 L('Intervals','Generic intervals','Learn how two notes are measured on the staff.',[
  'An <b>interval</b> is the distance between two notes. The <b>generic interval</b> counts letter names, including both notes. C up to E is C-D-E, a 3rd. On the staff, line-to-line or space-to-space is an odd interval, and line-to-space is even.',
  ['bass','Bb2w C3 | Bb2 D3 | Bb2 Eb3 | Bb2 F3 | Bb2 G3 | Bb2 A3 | Bb2 Bb3','2nd, 3rd, 4th, 5th, 6th, 7th and octave above B♭',null,0,true]]),
 L('Intervals','Specific intervals','Learn how two notes are specifically measured.',[
  'A <b>specific interval</b> adds a quality, which depends on the number of half steps. 2nds, 3rds, 6ths and 7ths are <b>major</b> or <b>minor</b>. Unisons, 4ths, 5ths and octaves are <b>perfect</b>. Any interval can also be <b>augmented</b> (a half step bigger) or <b>diminished</b> (a half step smaller).',
  'Half steps: m2=1, M2=2, m3=3, M3=4, P4=5, A4/d5=6, P5=7, m6=8, M6=9, m7=10, M7=11, P8=12.',
  ['bass','D3h F3 | D3 F#3 | D3 G3 | D3 G#3 | D3 A3','Minor 3rd, major 3rd, perfect 4th, augmented 4th and perfect 5th',null,0,true]]),
 L('Intervals','Writing intervals','Learn how to correctly spell intervals with a three-step process.',[
  'Step 1: write the generic interval by counting letter names up from the bottom note. Step 2: count the half steps between the two notes. Step 3: add a sharp or flat to the top note until the half-step count matches.',
  'Example: a major 6th above E♭. Count six letters, E F G A B C, so the top note is some kind of C. E♭ to C is 9 half steps, which is already a major 6th. The answer is C.',
  ['bass','Eb3h C4','Major 6th above E♭',null,0,true]]),
 L('Intervals','Interval inversion','Learn how to invert intervals.',[
  'To <b>invert</b> an interval, move the bottom note up an octave. The numbers always add up to 9 (a 3rd becomes a 6th), major becomes minor, minor becomes major, perfect stays perfect, and augmented becomes diminished.',
  ['bass','F3h A3 | A3 F4','Major 3rd F–A inverts to minor 6th A–F',null,0,true]]),
 L('Chords','Introduction to chords','Learn about the four types of triads.',[
  'A <b>triad</b> is three notes stacked in 3rds: a root, a third and a fifth. A <b>major</b> triad has a major 3rd and a perfect 5th. A <b>minor</b> triad has a minor 3rd and a perfect 5th. A <b>diminished</b> triad has a minor 3rd and a diminished 5th. An <b>augmented</b> triad has a major 3rd and an augmented 5th.',
  ['bass','[Bb2,D3,F3]w | [Bb2,Db3,F3] | [Bb2,Db3,Fb3] | [Bb2,D3,F#3]','B♭ major, minor, diminished and augmented triads',null,0,true]]),
 L('Chords','Triad inversion','Learn how to invert triads.',[
  'A triad is in <b>root position</b> when the root is lowest. With the 3rd lowest it is in <b>first inversion</b>, and with the 5th lowest it is in <b>second inversion</b>. The chord keeps its name in every inversion.',
  ['bass','[F2,A2,C3]w | [A2,C3,F3] | [C3,F3,A3]','F major in root position, first inversion and second inversion',null,0,true]]),
 L('Chords','Seventh chords','Learn about the five types of seventh chords.',[
  'A <b>seventh chord</b> adds another 3rd on top of a triad. The five main types are <b>major 7th</b> (major triad + major 7th), <b>dominant 7th</b> (major triad + minor 7th), <b>minor 7th</b> (minor triad + minor 7th), <b>half-diminished 7th</b> (diminished triad + minor 7th) and <b>fully diminished 7th</b> (diminished triad + diminished 7th).',
  ['bass','[F2,A2,C3,E3]w | [F2,A2,C3,Eb3] | [F2,Ab2,C3,Eb3] | [F2,Ab2,Cb3,Eb3] | [F2,Ab2,Cb3,Ebb3]','Five seventh chords on F',null,0,true]]),
 L('Chords','More seventh chords','Learn about three additional types of seventh chords used in popular music and jazz.',[
  'Jazz bands use more colours. The <b>minor-major 7th</b> is a minor triad with a major 7th. The <b>augmented major 7th</b> is an augmented triad with a major 7th. The <b>dominant 7th flat 5</b> is a dominant 7th with a lowered fifth.',
  ['bass','[C3,Eb3,G3,B3]w | [C3,E3,G#3,B3] | [C3,E3,Gb3,Bb3]','C minor-major 7th, augmented major 7th and dominant 7th ♭5',null,0,true],
  'In jazz ensemble, these show up in chord symbols such as Cm(maj7), C+maj7 and C7♭5.']),
 L('Chords','Seventh chord inversion','Learn how to invert seventh chords.',[
  'Seventh chords have four positions: <b>root position</b>, <b>first inversion</b> (3rd in the bass), <b>second inversion</b> (5th in the bass) and <b>third inversion</b> (7th in the bass).',
  ['bass','[F2,A2,C3,Eb3]w | [A2,C3,Eb3,F3] | [C3,Eb3,F3,A3] | [Eb3,F3,A3,C4]','F dominant 7th in root position and three inversions',null,0,true]])];
const lsIdx=()=>{const g=[];LESSONS.forEach((l,i)=>{let x=g.find(y=>y[0]===l.g);if(!x)g.push(x=[l.g,[]]);x[1].push(i)});return g};
function lsListUI(){const done=store.get('lsdone',[]);$('lsList').innerHTML=lsIdx().map(([g,ix])=>`<div class="grp">${esc(g)}</div><div class="list">${ix.map(i=>`<button data-i="${i}"><span class="ico" style="background:var(--wine2)">${done.includes(i)?'✓':i+1}</span><span><b>${esc(LESSONS[i].t)}</b><span class="d">${esc(LESSONS[i].d)}</span></span></button>`).join('')}</div>`).join('')}
$('lsList').addEventListener('click',e=>{const b=e.target.closest('button');if(b)openLesson(+b.dataset.i)});
onShow.lessons=()=>{$('lsHome').hidden=false;$('lsRun').hidden=true;lsListUI()};
let lsFigs=[];
function openLesson(i){$('lsHome').hidden=true;const R=$('lsRun');R.hidden=false;const l=LESSONS[i];lsFigs=[];
 R.innerHTML=`<button id="lsBack">◀ All lessons</button><p class="mute small" style="margin-top:14px">${esc(l.g)} · Lesson ${i+1} of ${LESSONS.length}</p><h1>${esc(l.t)}</h1>`+
 l.body.map(b=>{if(typeof b==='string')return`<p>${b}</p>`;const k=lsFigs.length;lsFigs.push(b);return`<div class="fig"><div class="music" id="lf${k}"></div><div class="cap"><span>${esc(b[2])}</span>${b[1]?`<button data-f="${k}">▶ Play</button>`:''}</div></div>`}).join('')+
 `<div class="row" style="margin-top:20px"><button id="lsPrev" ${i?'':'disabled'}>◀ Previous</button><button id="lsNext" class="pri">${i<LESSONS.length-1?'Next lesson ▶':'Back to lessons'}</button></div>`;
 const draw=()=>lsFigs.forEach((b,k)=>{const el=$('lf'+k);const [clef,seq,,time,f,notime]=b;const items=seq?parseSeq(seq):[];const [num,den]=(time||'4/4').split('/').map(Number);
  el.innerHTML=render(items,{clef,num,den,f:f||0,time:notime||!seq?false:!!time||undefined,width:widthOf(el),s:innerWidth<600?8:10,final:!!seq})});
 draw();rer.lessons=draw;roMain.observe(R);
 R.querySelectorAll('[data-f]').forEach(b=>b.onclick=()=>{const k=+b.dataset.f;const [,seq]=lsFigs[k];playTracks([{items:parseSeq(seq),el:$('lf'+k),sound:'piano'}],90)});
 $('lsBack').onclick=()=>onShow.lessons();$('lsPrev').onclick=()=>openLesson(i-1);
 $('lsNext').onclick=()=>{const d=store.get('lsdone',[]);if(!d.includes(i)){d.push(i);store.set('lsdone',d)}if(i<LESSONS.length-1)openLesson(i+1);else onShow.lessons()};window.scrollTo(0,0)}

/* ============ METRONOME ============ */
const M={bpm:store.get('m_bpm',96),num:store.get('m_num',4),den:4,sub:1,on:false,next:0,beat:0,tick:0,timer:null,taps:[],drone:null};
$('mNum').innerHTML=Array.from({length:12},(_,i)=>`<option value="${i+1}">${i+1}</option>`).join('');$('mNum').value=M.num;
const tname=b=>b<40?'Grave':b<60?'Largo':b<66?'Larghetto':b<76?'Adagio':b<108?'Andante':b<120?'Moderato':b<156?'Allegro':b<176?'Vivace':b<200?'Presto':'Prestissimo';
function mUI(){$('mBpm').textContent=M.bpm;$('mSlider').value=M.bpm;$('mName').textContent=tname(M.bpm);store.set('m_bpm',M.bpm);
 $('mBeats').innerHTML=Array.from({length:M.num},(_,i)=>`<i class="${i===0&&$('mAcc').checked?'a':''}"></i>`).join('')}
const setBpm=b=>{M.bpm=Math.max(30,Math.min(260,Math.round(b)));mUI()};
$('mSlider').oninput=e=>setBpm(+e.target.value);
[['mDown5',-5],['mDown',-1],['mUp',1],['mUp5',5]].forEach(([id,d])=>$(id).onclick=()=>setBpm(M.bpm+d));
$('mNum').onchange=e=>{M.num=+e.target.value;store.set('m_num',M.num);mUI()};$('mAcc').onchange=mUI;
function mSched(){const a=ac();const sub=+$('mSub').value;const den=+$('mDen').value;const spb=60/M.bpm*(4/den)/(den===4?1:1)*(den===8?1:den===2?1:1);
 const secPerBeat=60/M.bpm;while(M.next<a.currentTime+.12){const isBeat=M.tick%sub===0;const beat=Math.floor(M.tick/sub)%M.num;
  click(M.next,isBeat&&beat===0&&$('mAcc').checked,{vol:$('mVol').value/100,sound:$('mSound').value,sub:!isBeat});
  if(isBeat){const t=M.next,b=beat;setTimeout(()=>{const is=$('mBeats').children;[...is].forEach((e,k)=>e.classList.toggle('hit',k===b));$('mArm').setAttribute('transform',`rotate(${(Math.floor(M.tick/sub)%2?1:-1)*24} 110 125)`)},Math.max(0,(t-a.currentTime)*1000))}
  M.tick++;M.next+=secPerBeat/sub}}
function mStart(){if(M.on)return;const a=ac();M.on=true;M.tick=0;M.next=a.currentTime+.08;M.timer=setInterval(mSched,25);mSched();$('mPlay').textContent='Stop'}
function mStop(){M.on=false;clearInterval(M.timer);$('mPlay').textContent='Start';[...$('mBeats').children].forEach(e=>e.classList.remove('hit'))}
$('mPlay').onclick=()=>M.on?mStop():mStart();
['mSub','mDen'].forEach(id=>$(id).onchange=()=>{if(M.on){mStop();mStart()}});
$('mTap').onclick=()=>{const t=performance.now();M.taps=M.taps.filter(x=>t-x<2500);M.taps.push(t);if(M.taps.length>1){const d=(M.taps[M.taps.length-1]-M.taps[0])/(M.taps.length-1);setBpm(60000/d)}};
$('dNote').innerHTML=[46,48,49,51,53,55,56,58,60,61,63,65].map(m=>`<option value="${m}" ${m===58?'selected':''}>${fullName(fromMidi(m))}</option>`).join('');
function droneStop(){if(M.drone){const a=ac();M.drone.g.gain.setTargetAtTime(0,a.currentTime,.1);const os=M.drone.os;setTimeout(()=>os.forEach(o=>o.stop()),400);M.drone=null}$('dPlay').textContent='Play drone'}
$('dPlay').onclick=()=>{if(M.drone){droneStop();return}const a=ac();const g=a.createGain();g.gain.value=0;g.gain.setTargetAtTime($('dVol').value/250,a.currentTime,.2);const f=a.createBiquadFilter();f.frequency.value=900;
 const m=+$('dNote').value;const os=[m,m+12,m+7].map((x,i)=>{const o=a.createOscillator();o.type=i?'sine':'sawtooth';o.frequency.value=freq(x);const gg=a.createGain();gg.gain.value=i===2?.25:i?.5:.6;o.connect(gg);gg.connect(f);o.start();return o});
 f.connect(g);g.connect(master);M.drone={g,os};$('dPlay').textContent='Stop drone'};
$('dVol').oninput=e=>{if(M.drone)M.drone.g.gain.setTargetAtTime(e.target.value/250,ac().currentTime,.05)};
$('dNote').onchange=()=>{if(M.drone){droneStop();setTimeout(()=>$('dPlay').click(),50)}};
addEventListener('keydown',e=>{if(curView==='metronome'&&e.code==='Space'&&!/INPUT|SELECT|TEXTAREA|BUTTON/.test(document.activeElement.tagName)){e.preventDefault();M.on?mStop():mStart()}});
mUI();

/* ============ SCORE BUILDER ============ */
const SOUNDS=[['brass','Trombone'],['piano','Piano'],['flute','Flute'],['strings','Strings']];
const newScore=()=>({id:Date.now().toString(36),title:'Untitled score',tempo:96,time:'4/4',f:-2,parts:[{name:'Trombone 1',clef:'bass',sound:'brass',notes:parseSeq('Bb2q D3 F3 Bb3 | A3h F3h').map(toSN)}]});
function toSN(it){return it.rest?{rest:true,dur:it.dur,dot:it.dot}:{l:it.n[0].l,o:it.n[0].o,a:it.n[0].a,dur:it.dur,dot:it.dot}}
const snItem=n=>({n:n.rest?undefined:[{l:n.l,o:n.o,a:n.a}],rest:!!n.rest,dur:n.dur,dot:n.dot,tk:DT[n.dur]*(n.dot?1.5:1)});
const hot=window.claude?.hot;
let SC=store.get('sc_cur',null)||newScore();let SP=0,SSel=SC.parts[0].notes.length-1,SDur='q',SDot=false,SAcc='key';
$('sKey').innerHTML=Array.from({length:15},(_,i)=>i-7).map(f=>`<option value="${f}">${MAJ[f+7]} major (${f===0?'no sharps or flats':Math.abs(f)+(f>0?' ♯':' ♭')})</option>`).join('');
$('sDurs').innerHTML=[['w','Whole'],['h','Half'],['q','Quarter'],['e','Eighth'],['s','16th']].map(([d,t])=>`<button data-d="${d}" title="${t} note">${t}</button>`).join('');
$('sAccs').innerHTML=[['key','Key'],['-1','♭'],['0','♮'],['1','♯']].map(([a,t])=>`<button data-acc="${a}" title="${a==='key'?'Follow key signature':'Accidental'}">${t}</button>`).join('');
function scSave(){store.set('sc_cur',SC);hot?.snapshot?.(()=>({SC}))}
function scTools(){document.querySelectorAll('#sDurs button').forEach(b=>b.classList.toggle('on',b.dataset.d===SDur));$('sDot').classList.toggle('on',SDot);document.querySelectorAll('#sAccs button').forEach(b=>b.classList.toggle('on',b.dataset.acc===String(SAcc)))}
function scLoadList(){const all=store.get('sc_all',{});$('sLoad').innerHTML=`<option value="">Open saved score…</option>`+Object.values(all).map(s=>`<option value="${esc(s.id)}">${esc(s.title)}</option>`).join('')}
function scRender(){$('sTitle').value=SC.title;$('sTempo').value=SC.tempo;$('sTime').value=SC.time;$('sKey').value=SC.f;scTools();
 const [num,den]=SC.time.split('/').map(Number);const box=$('sParts');
 box.innerHTML=SC.parts.map((p,pi)=>`<div class="part${pi===SP?' act':''}" data-p="${pi}"><div class="ph"><button data-act="sel" data-p="${pi}" class="${pi===SP?'on':''}">${pi===SP?'Editing':'Edit'}</button><input type="text" value="${esc(p.name)}" data-act="name" data-p="${pi}" aria-label="Part name" style="max-width:200px">
 <select data-act="clef" data-p="${pi}" aria-label="Clef">${['bass','tenor','treble','alto'].map(c=>`<option ${c===p.clef?'selected':''}>${c}</option>`).join('')}</select>
 <select data-act="sound" data-p="${pi}" aria-label="Sound">${SOUNDS.map(([v,t])=>`<option value="${v}" ${v===p.sound?'selected':''}>${t}</option>`).join('')}</select>
 <button data-act="del" data-p="${pi}" title="Remove part">Remove</button><span class="small mute">${p.notes.length} notes</span></div><div class="music" id="sp${pi}"></div></div>`).join('');
 const W=widthOf(box);
 SC.parts.forEach((p,pi)=>{const items=p.notes.length?p.notes.map(snItem):[];$('sp'+pi).innerHTML=render(items,{clef:p.clef,f:SC.f,num,den,width:W,s:innerWidth<600?9:11,sel:pi===SP?SSel:-1})});
 scSave()}
rer.score=scRender;
$('sParts').addEventListener('click',e=>{const t=e.target;const act=t.dataset?.act;
 if(act==='sel'){SP=+t.dataset.p;SSel=SC.parts[SP].notes.length-1;scRender();return}
 if(act==='del'){if(SC.parts.length===1){toast('A score needs at least one part.');return}const removed=SC.parts.splice(+t.dataset.p,1)[0];SP=0;SSel=SC.parts[0].notes.length-1;scRender();toast('Removed '+removed.name);return}
 const svg=t.closest('svg');if(!svg)return;const part=+svg.closest('.part').dataset.p;if(part!==SP){SP=part;SSel=SC.parts[SP].notes.length-1}
 const r=svg.getBoundingClientRect();const sx=svg.viewBox.baseVal.width/r.width;const x=(e.clientX-r.left)*sx,y=(e.clientY-r.top)*sx;
 const s=+svg.dataset.s,top=+svg.dataset.top,mid=+svg.dataset.mid;
 const hit=[...svg.querySelectorAll('.nt')].find(g=>Math.abs(+g.dataset.x-x)<s*1.1);
 if(hit&&Math.abs(y-(top+2*s))<8*s){SSel=+hit.dataset.i;const n=SC.parts[SP].notes[SSel];if(!n.rest)tone(midiOf(n),ac().currentTime,.3,{sound:SC.parts[SP].sound});scRender();return}
 const d=Math.round(mid-(y-top-2*s)/(s/2));const l=((d%7)+7)%7,o=Math.floor(d/7);const a=SAcc==='key'?keyAcc(SC.f,l):+SAcc;
 const n={l,o,a,dur:SDur,dot:SDot};SC.parts[SP].notes.splice(SSel+1,0,n);SSel++;tone(midiOf(n),ac().currentTime,.35,{sound:SC.parts[SP].sound});scRender()});
$('sParts').addEventListener('change',e=>{const t=e.target,p=SC.parts[+t.dataset.p];if(!p)return;if(t.dataset.act==='name')p.name=t.value||'Part';if(t.dataset.act==='clef')p.clef=t.value;if(t.dataset.act==='sound')p.sound=t.value;scRender()});
$('sDurs').onclick=e=>{const b=e.target.closest('button');if(b){SDur=b.dataset.d;const n=SC.parts[SP].notes[SSel];scTools()}};
$('sDot').onclick=()=>{SDot=!SDot;scTools()};
$('sAccs').onclick=e=>{const b=e.target.closest('button');if(!b)return;SAcc=b.dataset.acc==='key'?'key':+b.dataset.acc;const n=SC.parts[SP].notes[SSel];if(n&&!n.rest&&SAcc!=='key'){n.a=SAcc;scRender()}else scTools()};
$('sRest').onclick=()=>{SC.parts[SP].notes.splice(SSel+1,0,{rest:true,dur:SDur,dot:SDot});SSel++;scRender()};
$('sLeft').onclick=()=>{SSel=Math.max(-1,SSel-1);scRender()};$('sRight').onclick=()=>{SSel=Math.min(SC.parts[SP].notes.length-1,SSel+1);scRender()};
const nudge=k=>{const n=SC.parts[SP].notes[SSel];if(!n||n.rest)return;const d=dOf(n)+k;n.l=((d%7)+7)%7;n.o=Math.floor(d/7);n.a=keyAcc(SC.f,n.l);tone(midiOf(n),ac().currentTime,.3,{sound:SC.parts[SP].sound});scRender()};
$('sUpN').onclick=()=>nudge(1);$('sDnN').onclick=()=>nudge(-1);
$('sDel').onclick=()=>{const ns=SC.parts[SP].notes;if(SSel<0||!ns.length)return;ns.splice(SSel,1);SSel=Math.min(SSel,ns.length-1);if(SSel<0&&ns.length)SSel=0;scRender()};
$('sTitle').oninput=e=>{SC.title=e.target.value;scSave()};$('sTempo').onchange=e=>{SC.tempo=Math.max(30,Math.min(260,+e.target.value||96));scSave()};
$('sTime').onchange=e=>{SC.time=e.target.value;scRender()};$('sKey').onchange=e=>{SC.f=+e.target.value;scRender()};
$('sAddPart').onclick=()=>{const k=SC.parts.length+1;SC.parts.push({name:'Part '+k,clef:'bass',sound:'brass',notes:[]});SP=SC.parts.length-1;SSel=-1;scRender();toast('Added Part '+k)};
$('sNew').onclick=()=>{scSaveAll(true);SC=newScore();SC.parts[0].notes=[];SC.title='New score';SP=0;SSel=-1;scRender();scLoadList()};
function scSaveAll(quiet){const all=store.get('sc_all',{});all[SC.id]=JSON.parse(JSON.stringify(SC));store.set('sc_all',all);scLoadList();if(!quiet)toast('Saved "'+SC.title+'"')}
$('sSave').onclick=()=>scSaveAll();
$('sLoad').onchange=e=>{const all=store.get('sc_all',{});const s=all[e.target.value];if(s){scSaveAll(true);SC=JSON.parse(JSON.stringify(s));SP=0;SSel=SC.parts[0].notes.length-1;scRender()}e.target.value=''};
$('sCopy').onclick=async()=>{try{await navigator.clipboard.writeText(JSON.stringify(SC));toast('Score copied as text')}catch(err){$('sDlgT').textContent='Copy this text';$('sDlgTxt').value=JSON.stringify(SC);$('sDlg').showModal();$('sDlgTxt').select()}};
$('sImport').onclick=()=>{$('sDlgT').textContent='Paste score';$('sDlgTxt').value='';$('sDlg').showModal()};
$('sDlg').addEventListener('close',()=>{if($('sDlg').returnValue!=='ok'||$('sDlgT').textContent!=='Paste score')return;try{const s=JSON.parse($('sDlgTxt').value);if(!s.parts||!Array.isArray(s.parts))throw 0;s.id=s.id||Date.now().toString(36);SC=s;SP=0;SSel=SC.parts[0].notes.length-1;scRender();toast('Score loaded')}catch(err){toast('That text is not a score from this app.')}});
$('sPlay').onclick=()=>{if(playing){stopPlay();return}const [num,den]=SC.time.split('/').map(Number);
 playTracks(SC.parts.map((p,pi)=>({items:p.notes.map(snItem),el:$('sp'+pi),sound:p.sound,vol:.4})),SC.tempo,{num,den,onEnd:()=>$('sPlay').textContent='Play'});$('sPlay').textContent='Stop'};
addEventListener('keydown',e=>{if(curView!=='score'||/INPUT|SELECT|TEXTAREA/.test(document.activeElement.tagName))return;
 const k=e.key;if(k==='ArrowLeft')$('sLeft').click();else if(k==='ArrowRight')$('sRight').click();else if(k==='ArrowUp'){e.preventDefault();nudge(1)}else if(k==='ArrowDown'){e.preventDefault();nudge(-1)}else if(k==='Backspace'||k==='Delete')$('sDel').click();else if('12345'.includes(k)&&k.length===1){SDur='whqes'[+k-1];scTools()}else return});
onShow.score=()=>{scLoadList();scRender();roMain.observe($('sParts'))};

/* ============ RECORDER ============ */
let db;const dbOpen=()=>new Promise((res,rej)=>{if(db)return res(db);try{const r=indexedDB.open('tb_rec',1);r.onupgradeneeded=()=>r.result.createObjectStore('takes',{keyPath:'id'});r.onsuccess=()=>{db=r.result;res(db)};r.onerror=()=>rej(r.error)}catch(e){rej(e)}});
const tx=(mode)=>db.transaction('takes',mode).objectStore('takes');
const memTakes=[];
async function takesAll(){try{await dbOpen();return await new Promise(r=>{const q=tx('readonly').getAll();q.onsuccess=()=>r(q.result);q.onerror=()=>r(memTakes)})}catch(e){return memTakes}}
async function takePut(t){try{await dbOpen();tx('readwrite').put(t)}catch(e){const i=memTakes.findIndex(x=>x.id===t.id);if(i>=0)memTakes[i]=t;else memTakes.push(t)}}
async function takeDel(id){try{await dbOpen();tx('readwrite').delete(id)}catch(e){const i=memTakes.findIndex(x=>x.id===id);if(i>=0)memTakes.splice(i,1)}}
const urls=[];
const fmt=s=>Math.floor(s/60)+':'+String(Math.floor(s%60)).padStart(2,'0');
async function recList(){urls.forEach(u=>URL.revokeObjectURL(u));urls.length=0;const all=(await takesAll()).sort((a,b)=>b.id-a.id);
 $('rList').innerHTML=all.length?all.map(t=>{const u=URL.createObjectURL(t.blob);urls.push(u);const ext=(t.blob.type.includes('mp4')?'m4a':t.blob.type.includes('ogg')?'ogg':t.blob.type.includes('wav')?'wav':t.blob.type.includes('mpeg')?'mp3':'webm');
  return`<div class="take"><div class="row"><input type="text" value="${esc(t.name)}" data-id="${t.id}" aria-label="Recording name" style="flex:1"><span class="small mute">${esc(new Date(t.id).toLocaleString())} · ${fmt(t.dur||0)}</span></div><audio controls preload="metadata" src="${u}"></audio><div class="row"><a href="${u}" download="${esc(t.name.replace(/[^\w\- ]+/g,'')||'take')}.${ext}"><button>Download</button></a><button data-del="${t.id}">Delete</button></div></div>`}).join(''):'<p class="mute" style="padding:0 16px 16px">No recordings yet. Your takes are kept in this browser.</p>'}
$('rList').addEventListener('change',async e=>{const id=+e.target.dataset.id;if(!id)return;const all=await takesAll();const t=all.find(x=>x.id===id);if(t){t.name=e.target.value||'Take';await takePut(t);toast('Renamed')}});
$('rList').addEventListener('click',async e=>{const id=+e.target.dataset.del;if(!id)return;const b=e.target;if(b.dataset.sure){await takeDel(id);recList()}else{b.dataset.sure=1;b.textContent='Tap again to delete';setTimeout(()=>{b.dataset.sure='';b.textContent='Delete'},3000)}});
let rec=null;
$('rBtn').onclick=async()=>{if(rec){rec.mr.stop();return}
 if(!navigator.mediaDevices?.getUserMedia||!window.MediaRecorder){$('rMsg').textContent='This browser cannot record here. Open the app from your own site over https (for example GitHub Pages), or add an audio file below.';return}
 let stream;try{stream=await navigator.mediaDevices.getUserMedia({audio:{echoCancellation:false,noiseSuppression:false,autoGainControl:false}})}catch(err){$('rMsg').textContent='The microphone is blocked here. It works when the app is opened from your own https site such as GitHub Pages and you allow microphone access. You can still add an audio file below.';return}
 const a=ac();const src=a.createMediaStreamSource(stream);const an=a.createAnalyser();an.fftSize=1024;src.connect(an);const buf=new Uint8Array(an.fftSize);
 const mr=new MediaRecorder(stream);const chunks=[];mr.ondataavailable=e=>e.data.size&&chunks.push(e.data);const t0=Date.now();
 const tick=setInterval(()=>{$('rTime').textContent=fmt((Date.now()-t0)/1000);an.getByteTimeDomainData(buf);let pk=0;for(const v of buf)pk=Math.max(pk,Math.abs(v-128));$('rMeter').style.width=Math.min(100,pk/128*140)+'%';$('rMeter').style.background=pk>120?'var(--bad)':'var(--ok)'},60);
 mr.onstop=async()=>{clearInterval(tick);stream.getTracks().forEach(t=>t.stop());if($('rClick').checked)mStop();$('rBtn').textContent='Record';$('rBtn').classList.remove('live');$('rMeter').style.width='0';
  const blob=new Blob(chunks,{type:mr.mimeType||'audio/webm'});const n=(await takesAll()).length+1;await takePut({id:Date.now(),name:'Take '+n,blob,dur:(Date.now()-t0)/1000});rec=null;$('rMsg').textContent='Saved. Rename it below.';recList()};
 mr.start();rec={mr};$('rBtn').textContent='Stop';$('rBtn').classList.add('live');$('rMsg').textContent='Recording…';if($('rClick').checked)mStart()};
$('rFile').onchange=async e=>{const f=e.target.files[0];if(!f)return;await takePut({id:Date.now(),name:f.name.replace(/\.[^.]+$/,''),blob:f,dur:0});e.target.value='';recList();toast('Added '+f.name)};
onShow.record=()=>recList();

/* ============ boot ============ */
const start=(d)=>{if(d&&d.SC&&d.SC.parts)SC=d.SC;route()};
hot?.ready?hot.ready(start):start(hot?.data??{});
}
</script>
</body>
</html>
