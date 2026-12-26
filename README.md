# spelmaker
een voetbal trainingsapp voor middenvelders, train verdien punten ga levels omhoog en word beter.
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Spelmaker</title>
<style>
*{box-sizing:border-box}
body{font-family:Arial;background:linear-gradient(180deg,#052e16,#0f172a);color:white;text-align:center;padding:16px;margin:0}
h1{color:#22c55e;font-size:42px;margin:10px}
h2{color:#facc15;margin-top:35px}
.card{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.15);padding:16px;margin:12px auto;border-radius:18px;max-width:520px}
button{background:#22c55e;color:white;border:none;padding:11px 18px;border-radius:12px;font-weight:bold;margin:5px}
button:disabled{background:#475569}
select,input{padding:10px;border-radius:10px;border:none;margin:6px;max-width:90%}
#punten{font-size:36px;font-weight:bold;color:#facc15}
#foto{width:110px;height:110px;border-radius:50%;object-fit:cover;border:4px solid #22c55e;background:#334155}
.fifa{background:linear-gradient(145deg,#facc15,#b45309);color:#111;width:270px;margin:20px auto;padding:20px;border-radius:22px;box-shadow:0 10px 30px black}
.fifa img{width:100px;height:100px;border-radius:50%;object-fit:cover;border:3px solid white}
.stats{display:grid;grid-template-columns:1fr 1fr;font-weight:bold;font-size:20px;text-align:left;padding:10px 25px}
.timer{font-size:24px;font-weight:bold;color:#38bdf8}
.reset{background:#ef4444}
.quiz button{display:block;width:90%;margin:8px auto;background:#1d4ed8}
</style>
</head>
<body>
<h1>⚽ Spelmaker</h1>
<img id="foto" alt="Profielfoto"><br>
<input type="file" accept="image/*" onchange="kiesFoto(event)"><br>
<label>Waar sta jij op het middenveld?</label><br>
<select id="positie" onchange="savePositie()">
<option>6 - Verdedigende middenvelder</option>
<option>8 - Box-to-Box middenvelder</option>
<option>10 - Aanvallende middenvelder</option>
<option>Linker middenvelder</option>
<option>Rechter middenvelder</option>
</select>
<p>🔥 Trainingsreeks: <b id="streak">0</b> dagen</p>
<p>Level: <b id="level">1</b> | Volgende level bij <span id="next">1000</span> punten</p>
<div id="punten">0 punten</div>

<div class="fifa">
<div style="font-size:34px;font-weight:bold"><span id="overall">62</span> CM</div>
<img id="fifaFoto" alt="">
<h3 id="fifaPositie">8 - Box-to-Box</h3>
<div class="stats">
<div id="sPAC">PAC 60</div><div id="sDRI">DRI 62</div>
<div id="sSHO">SHO 58</div><div id="sDEF">DEF 55</div>
<div id="sPAS">PAS 64</div><div id="sPHY">PHY 57</div>
</div>
</div>

<div class="card quiz">
<h2>🧠 Tactische Vragen</h2>
<p id="vraag"></p>
<div id="antwoorden"></div>
<p id="quizInfo"></p>
</div>

<div id="app"></div>
<button class="reset" onclick="reset()">Reset alles</button>

<script>
let punten=Number(localStorage.getItem('punten')||0);
let stats=JSON.parse(localStorage.getItem('stats')||'{"PAC":60,"SHO":58,"PAS":64,"DRI":62,"DEF":55,"PHY":57}');
let streak=Number(localStorage.getItem('streak')||0);

const data={
"🎯 Passing":["Two-Touch Wall Passing|30x rechts en 30x links|50|PAS|120","One-Touch Wall Passing|Tel je record|60|PAS|90","Alternating Feet|Elke pass andere voet|60|PAS|90","Weak Foot Only|Alleen slechte voet|70|PAS|120","Pass Across Body|Aanname over lichaam, pass andere voet|60|PAS|90","Outside Foot Passing|Alleen buitenkant|60|PAS|90","Gate Passing|Door poortje van flesjes|50|PAS|90","Target Passing|Raak tape punt op muur 20x|50|PAS|90","Pass and Move|Pass en zijwaarts bewegen|60|PAS|90","Half-Turn Passing|Verste voet aanname en doorpassen|70|PAS|90","Scan and Pass|Kijk over schouder voor aanname|70|PAS|90","Driven Long Pass|Lange lage pass 25 meter|60|PAS|90","Lofted Long Pass|Hoge pass in vierkant landen|60|PAS|90","Steekpass|Tussen 2 flesjes door 15 meter|70|PAS|90"],
"🌀 Dribbelen":["Cone Weave|Slalom door 6 flesjes|50|DRI|60","Inside-Outside Weave|1 voet binnen buiten|60|DRI|60","Figure 8|8 om 2 flesjes|50|DRI|60","Gate Dribble|Door zoveel mogelijk poortjes|60|DRI|60","Speed Dribble|20 meter zo snel mogelijk|60|PAC|60","Stop and Go|Stop dood en explodeer|50|DRI|60","Step-Over and Burst|Schaar en sprint|50|DRI|60","Body Feint and Burst|Schouder fake en sprint|50|DRI|60","Elastico|Elastico langs flesje|70|DRI|90","La Croqueta|Croqueta en versnellen|60|DRI|60","Roulette|Zidane turn|60|DRI|60","Drag-Back Turn|Terugtrekken draaien sprinten|50|DRI|60","1v1 Move at Speed|Truc bij flesje en sprint erlangs|70|DRI|90"],
"💥 Schieten in beweging":["Dribble and Shoot|Dribbel hard en schiet zonder stoppen|60|SHO|90","Slalom and Shoot|Slalom en meteen schieten|60|SHO|90","Cut Inside and Shoot|Naar binnen kappen krul verre hoek|70|SHO|90","Fake and Shoot|Fake en schiet korte hoek|60|SHO|90","Lay-Off and Strike|Pass muur ren door schiet in 1x|70|SHO|90","Wall Pass and Finish|1-2 met muur finish in 1x|70|SHO|90","Turn and Shoot|Rug naar goal draai en schiet|60|SHO|90","Bergkamp Turn to Shoot|Om verdediger heen en schiet|80|SHO|120","Lampard Turn to Shoot|Fake schot draai en schiet|70|SHO|90","No Touch Turn to Shoot|Bal langs laten rollen en schiet|70|SHO|90","Back Foot to Shoot|Verste voet aanname en schiet|70|SHO|90","Cut-Back Finish|Terugleggen en laat aankomen schiet in 1x|70|SHO|90"],
"⚽ Balcontrole":["Opvangen binnenkant|Bal in lucht vang binnenkant voet|50|DRI|60","Opvangen bovenbeen|Vang met bovenbeen hou stil|50|DRI|60","Links binnenkant opvangen|Alleen links binnenkant|60|DRI|60","Links buitenkant opvangen|Alleen links buitenkant|70|DRI|60","Rechts binnenkant opvangen|Alleen rechts binnenkant|50|DRI|60","Rechts buitenkant opvangen|Alleen rechts buitenkant|60|DRI|60","Links wreef opvangen|Vang met wreef links|60|DRI|60","Rechts wreef opvangen|Vang met wreef rechts|50|DRI|60","Beide voeten wreef|Om en om hooghouden wreef|60|DRI|60","Hooghouden 50x|Zonder dat hij valt|70|DRI|90","Tick Tocks|Snel tussen binnenkanten|50|DRI|60","Toe Taps|Zool op bal tikken|40|DRI|30","V-Move|Terugtrekken schuin wegduwen|50|DRI|60","L-Move|Achter standbeen langs|60|DRI|60"],
"🧠 Middenveld":["Xavi Scan|2x over schouder kijken|60|PAS|90","Look Open Decide|Kijken open beslissen|60|PAS|90","Half-Turn Diamond|Verste voet aanname vooruit|70|PAS|90","Pressure Turn Box|Draai weg van verdediger|60|DRI|90","Turn and Drive|Draaien en 15m dribbelen|60|PAC|60","Switch Play|Lange pass links naar rechts|70|PAS|90","Break The Line|Pass tussen verdedigers door|70|PAS|90","Box-to-Box Circuit|Sprint voren schiet sprint terug|80|PHY|180","Late Run|Laat de 16 in schiet in 1x|60|SHO|90","Recovery Run|Na pass 15m terug sprinten|50|DEF|60","Counter-Press|5 sec jagen na balverlies|60|DEF|60","Rondo|3v1 of 4v1 max 2x raken|70|PAS|180"],
"🏃 Conditie":["15-15 Intervals|15 sec hard 15 sec joggen|70|PAC|300","30-30 Intervals|30 sec hard 30 sec joggen 10x|80|PHY|600","10-20-30 Shuttle|Sprint heen en terug|80|PAC|180","Box-to-Box Run|16 naar 16 jog terug 6x|80|PHY|300","Shuttle met bal|Dribbel heen en terug|70|PAC|180","Sprint Intervals|Sprint 20 sec wandel 60 sec 8x|70|PAC|300","Diagonal Runs|Sprint diagonaal jog terug|70|PHY|300","Touwtje Springen|1 min springen 30 sec rust 8x|60|PHY|300","HIIT Circuit|High knees mountain climbers squat jumps|80|PHY|300","Trap Sprint|Trap op wandel omlaag 8x|70|PHY|300"],
"💪 Fitness":["Plank|Recht als plank|40|PHY|45","Side Plank|Links en rechts|40|PHY|60","Mountain Climbers|Knieen naar borst|40|PHY|30","Dead Bug|Arm en tegenovergesteld been 20x|40|PHY|60","Russian Twist|Draaien met bal 30x|40|PHY|60","Squats|20x stoel zitten|40|PHY|60","Lunges|10x links 10x rechts|40|PHY|60","Split Squat|10x per been|50|PHY|60","Glute Bridge|Heupen omhoog 20x|40|PHY|60","Single Leg Balance|1 been passen tegen muur|60|PHY|90","Calf Raises|Op tenen 25x|40|PHY|60","Single Leg Calf Raise|15x per been|50|PHY|60","Pogo Jumps|Snelle sprongen voorvoet|40|PAC|30","Push-ups|15x mag op knieen|40|PHY|60","Diamond Push-ups|Handen diamant 10x|50|PHY|60","Chair Dips|Op stoel zakken omhoog 15x|40|PHY|60","Plank Shoulder Taps|Schouders tikken 30x|40|PHY|60","Bear Crawl|Kruipen als beer|40|PHY|30"]
};

let html="",id=0;
for(let cat in data){
let moetOpnemen=cat.includes("Fitness")||cat.includes("Conditie")||cat.includes("Dribbelen");
html+=`<h2>${cat}</h2>`;
if(moetOpnemen)html+=`<p>📹 Bij deze categorie moet je een video opnemen/uploaden, anders geen punten!</p>`;
data[cat].forEach(x=>{
let p=x.split("|");id++;
html+=`<div class="card"><h3>${p[0]}</h3><p>${p[1]}</p>
<p class="timer" id="timer${id}">${Math.floor(p[4]/60)}:${String(p[4]%60).padStart(2,'0')}</p>
<button onclick="startTimer(${id},${p[4]})">▶ Start timer</button><br>
${moetOpnemen?`<input type="file" accept="video/*" capture="environment" id="video${id}"><br>`:""}
<button id="claim${id}" disabled onclick="claim(${id},${p[2]},'${p[3]}',${moetOpnemen})">Gedaan! +${p[2]} punten</button></div>`;
});
}
document.getElementById('app').innerHTML=html;

function startTimer(i,sec){
let left=sec;
let el=document.getElementById('timer'+i);
let btn=document.getElementById('claim'+i);
let t=setInterval(()=>{
left--;el.innerText=Math.floor(left/60)+":"+String(left%60).padStart(2,'0');
if(left<=0){clearInterval(t);el.innerText="KLAAR 🔥";btn.disabled=false;}
},1000);
}
function claim(i,p,stat,moet){
if(moet && !document.getElementById('video'+i).files.length){alert("Je moet eerst een video opnemen/uploaden 📹");return;}
punten+=p;
if(stats[stat]<99)stats[stat]+=1;
updateStreak();save();update();
alert("+"+p+" punten en +1 "+stat+" op je FIFA kaart 🔥");
document.getElementById('claim'+i).disabled=true;
}
function updateStreak(){
let vandaag=new Date().toDateString();
let laatste=localStorage.getItem('laatsteDag');
if(laatste!==vandaag){
let gisteren=new Date(Date.now()-86400000).toDateString();
streak=(laatste===gisteren)?streak+1:1;
localStorage.setItem('laatsteDag',vandaag);
localStorage.setItem('streak',streak);
}
}
function kiesFoto(e){
let r=new FileReader();
r.onload=()=>{localStorage.setItem('foto',r.result);toonFoto();};
r.readAsDataURL(e.target.files[0]);
}
function toonFoto(){
let f=localStorage.getItem('foto');
if(f){document.getElementById('foto').src=f;document.getElementById('fifaFoto').src=f;}
}
function savePositie(){
localStorage.setItem('positie',document.getElementById('positie').value);update();
}
const quiz=[
["Je krijgt de bal en er staat iemand in je rug. Wat doe je eerst?",["Meteen schieten","Over je schouder scannen","Bal stil leggen"],1],
["Waarom sta je zijwaarts als middenvelder?",["Ziet er stoer uit","Dan kan je meteen vooruit draaien","Dan rust je uit"],1],
["Teamgenoot staat vrij aan andere kant, iedereen staat links. Wat doe je?",["Switch play lange pass","Terug naar keeper","Dribbelen door iedereen"],0],
["Je verliest de bal. Wat doe je meteen?",["Stilstaan","Klagen","Counter-press 5 seconden jagen"],2],
["Wanneer ren je de 16 in als middenvelder?",["Meteen vooraan staan","Laat aankomen voor cut-back","Nooit"],1]
];
let qi=Number(localStorage.getItem('quiz')||0);
function toonQuiz(){
let q=quiz[qi%quiz.length];
document.getElementById('vraag').innerText=q[0];
document.getElementById('antwoorden').innerHTML=q[1].map((a,i)=>`<button onclick="antwoord(${i})">${a}</button>`).join("");
}
function antwoord(i){
let q=quiz[qi%quiz.length];
if(i===q[2]){punten+=30;stats.PAS=Math.min(99,stats.PAS+1);alert("GOED! +30 punten 🧠🔥");}
else alert("Fout 😭 goede antwoord was: "+q[1][q[2]]);
qi++;localStorage.setItem('quiz',qi);save();update();toonQuiz();
}
function save(){localStorage.setItem('punten',punten);localStorage.setItem('stats',JSON.stringify(stats));}
function update(){
document.getElementById('punten').innerText=punten+" punten";
let level=Math.floor(punten/1000)+1;
document.getElementById('level').innerText=level;
document.getElementById('next').innerText=level*1000;
document.getElementById('streak').innerText=streak;
for(let s in stats)document.getElementById('s'+s).innerText=s+" "+stats[s];
document.getElementById('overall').innerText=Math.round(Object.values(stats).reduce((a,b)=>a+b)/6);
let pos=localStorage.getItem('positie');
if(pos){document.getElementById('positie').value=pos;document.getElementById('fifaPositie').innerText=pos;}
}
function reset(){localStorage.clear();location.reload();}
toonFoto();update();toonQuiz();
</script>
</body>
</html>
