<!doctype html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>HausChef</title>
<meta name="claude:search" content="HausChef ist eine Haus-App im Probemodus. Man prüft den Heizungsdruck und testet Warnungen für Haus, Wäsche, Kinderzimmer und Sicherheit.">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--bg:#eef2f4;--card:#fff;--ink:#172a36;--mut:#566a77;--ok:#1d7a4f;--low:#1e66c1;--high:#c03a2b;color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#101a21;--card:#1a2832;--ink:#e8eef2;--mut:#9db0bc;--ok:#5ccf95;--low:#74aef5;--high:#ff8574;color-scheme:dark}}
:root[data-theme=dark]{--bg:#101a21;--card:#1a2832;--ink:#e8eef2;--mut:#9db0bc;--ok:#5ccf95;--low:#74aef5;--high:#ff8574;color-scheme:dark}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,sans-serif}
main{max-width:26rem;margin:auto;padding:1rem}
h1{font-size:1.4rem;margin:.2rem 0 1rem}h2{font-size:1rem;margin:0 0 .4rem}
section,details{background:var(--card);border-radius:14px;padding:1rem;margin-bottom:.8rem}
#val{font-size:3.6rem;font-weight:700;text-align:center;font-variant-numeric:tabular-nums}
#msg{text-align:center;font-weight:700;font-size:1.25rem}
input[type=range]{width:100%;height:2.5rem;accent-color:currentColor}
input[type=number]{width:4.5rem;font:inherit;color:inherit;background:var(--bg);border:1px solid var(--mut);border-radius:8px;padding:.3rem}
button{font:inherit;font-weight:700;width:100%;padding:.7rem;border:0;border-radius:10px;background:var(--ink);color:var(--card)}
nav{position:fixed;left:0;right:0;bottom:0;display:flex;gap:4px;padding:6px 6px calc(6px + env(safe-area-inset-bottom,0px));background:var(--card)}nav button{font-size:.85rem;padding:.6rem 0}nav button[aria-pressed=false]{background:var(--bg);color:var(--ink)}main{padding-bottom:5rem!important}[hidden]{display:none}
ol,ul{padding-left:1.2rem;margin:.3rem 0}summary{font-weight:700}small{color:var(--mut)}
h1{background:linear-gradient(135deg,#5b4bd6,#c2417a);color:#fff;padding:1.2rem;border-radius:18px;text-align:center;font-size:1.8rem}h2{color:var(--low)}section,details{border-radius:18px;box-shadow:0 4px 14px #0002}button{background:linear-gradient(135deg,#5b4bd6,#c2417a);color:#fff}nav{box-shadow:0 -4px 14px #0002}nav button{font-size:.68rem;min-width:0}#extra label{display:block;padding:.55rem 0;border-bottom:1px solid #8884}#extra input{width:1.2rem;height:1.2rem;vertical-align:middle;margin-right:.5rem}
nav{flex-wrap:wrap}nav button{flex:1 0 23%}main{padding-bottom:8rem!important}#beruf,#was,#wann{width:100%;box-sizing:border-box;font:inherit;color:inherit;background:var(--bg);border:1px solid var(--mut);border-radius:8px;padding:.5rem;margin-bottom:.5rem}#termine li{margin:.6rem 0}#termine button{width:auto;padding:.2rem .6rem;margin-right:.4rem}#termine a{color:var(--low)}
</style>
</head>
<body>
<main>
<div id="alarm" role="alert" hidden style="position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:#b3261e;color:#fff;font-weight:700;padding:.8rem;border-radius:10px;white-space:pre-line"></div>
<h1>HausChef</h1>
<section id="typbox"><h2>Meine Heizung</h2><select id="typ" aria-label="Art der Heizung" style="width:100%;font:inherit;padding:.5rem"><option>Öl</option><option>Gas</option><option value="Wasser">Wasser (Fernwärme oder Wärmepumpe)</option><option value="Elektro">Elektrisch, ohne Wasser</option></select><p id="typt"></p></section>
<section id="oel"><h2>Öltank</h2><p>Noch drin: <input type="number" id="liter" min="0" value="1500"> Liter<br>Tankgrösse: <input type="number" id="tank" min="1" value="3000"> Liter</p><meter id="stand" min="0" max="1" low="0.15" high="0.3" optimum="1" style="width:100%;height:1.5rem"></meter><p id="oelt" role="status"></p><label><input type="checkbox" id="luft"> Luft in der Ölleitung</label></section>
<section id="box">
<div id="val"></div>
<div id="msg" role="status"></div>
<input type="range" id="p" min="0" max="4" step="0.1" value="1.5" aria-label="Druck in bar laut Manometer">
<small>Stelle den Wert ein, den das Manometer bei kalter Heizung zeigt.</small>
</section>
<section><h2>Mein Haus (Probemodus)</h2><button id="li"></button><p></p><button id="he"></button><p></p><button id="away">Ich gehe weg (Licht aus)</button><small>Diese Knöpfe schalten noch keine echten Geräte.</small></section>
<section><h2>Überwachung (Probewerte)</h2>
<p><label><input type="checkbox" id="wet"> Wasser am Boden</label><br><label><input type="checkbox" id="win"> Fenster offen</label><br><label><input type="checkbox" id="smoke"> Rauchmelder löst aus</label></p>
<p>Raumtemperatur <input type="number" id="temp" value="20"> °C<br>Stromverbrauch Gerät <input type="number" id="watt" value="0"> W<br>Stromverbrauch Heizung <input type="number" id="heizw" value="0"> W</p>
<p>Nachtabsenkung von <input type="time" id="von" value="22:00"> bis <input type="time" id="bis" value="06:00"></p>
<ul id="warn" role="status"></ul></section>
<section><h2>Waschmaschine (Probemodus)</h2><p>Dauer <input type="number" id="dauer" value="90" min="1"> Minuten</p><button id="wm">Waschgang gestartet</button><p></p><button id="leer">Wäsche ist ausgeräumt</button><p id="wms" role="status">Kein Waschgang aktiv.</p></section>
<section><h2>Luftfeuchtigkeit (Probewert)</h2><p><input type="number" id="hum" value="50" min="0" max="100"> %</p><p id="humt" role="status"></p></section>
<section><h2>Kinderzimmer (Probemodus)</h2><p><label><input type="checkbox" id="kind"> Kind bewegt sich oder ruft</label></p><p id="kindt" role="status">Alles ruhig.</p></section>
<section><h2>Sicherheit (Probemodus)</h2><p><label><input type="checkbox" id="herd"> Herd ist an</label><br><label><input type="checkbox" id="ofen"> Backofen ist an</label><br><label><input type="checkbox" id="tuer"> Haustür ist offen</label><br><label><input type="checkbox" id="weg"> Ich bin weg</label><br><label><input type="checkbox" id="rein"> Jemand kommt rein</label></p></section>
<section><h2>30 Extras (Probemodus)</h2><div id="extra"></div></section>
<section><h2>Berufe und Termine</h2><select id="beruf" aria-label="Beruf"><option>Klempner</option><option>Tischler</option><option>Elektriker</option><option>Maler</option><option>Maurer</option><option>Gärtner</option><option>Bäcker</option><option>Koch</option><option>Metzger</option><option>Coiffeur</option><option>Mechaniker</option><option>Schreiner</option><option>Dachdecker</option><option>Plattenleger</option><option>Kaminfeger</option><option>Heizungsmonteur</option><option>Landwirt</option><option>Förster</option><option>Florist</option><option>Schneider</option><option>Lehrperson</option><option>Pflegefachperson</option><option>Arzt</option><option>Tierpfleger</option><option>Chauffeur</option><option>Reinigungskraft</option><option>Trainer</option></select><input id="was" placeholder="z. B. Holz muss trocknen" aria-label="Was"><input type="datetime-local" id="wann" aria-label="Termin oder fertig am"><button id="neu">Speichern</button><ul id="termine"></ul><small>«In Kalender» öffnet Google Kalender mit dem ausgefüllten Termin. Dort speicherst du ihn.</small></section>
<section><h2>Diese Woche</h2><input id="todo" placeholder="Was muss noch gemacht werden?" aria-label="Neue Aufgabe" style="width:100%;box-sizing:border-box;font:inherit;padding:.5rem;margin-bottom:.5rem"><button id="add">Hinzufügen</button><ul id="liste" style="list-style:none;padding:0"></ul></section>
<section><h2>Mein Konto</h2><img id="bild" alt="Profilbild" hidden style="width:96px;height:96px;border-radius:50%;object-fit:cover"><p><label>Profilbild <input type="file" id="foto" accept="image/*" style="max-width:100%"></label></p><p><label>Name <input id="name" placeholder="Peter Hansen"></label></p><p><label>Ort <select id="ort"><option>Haus</option><option>Halle</option><option>Betrieb</option></select></label></p><h2>Mein Abo</h2><select id="abo" aria-label="Abo" style="width:100%;font:inherit;padding:.5rem"><option value="1">Brokey, 5 € im Monat</option><option value="2">Normal, 10 € im Monat</option><option value="3">Rich, 20 € im Monat</option></select><p id="abot"></p><small>Probemodus: Es wird nichts abgebucht.</small></section>
<section><h2>Was tun?</h2><ol id="steps"></ol></section>
<section><button id="save">Messung speichern</button><ul id="log"></ul></section>
<details><summary>Grenzwerte anpassen</summary>
<p>Minimum <input type="number" id="min" step="0.1" value="1.0"> bar<br>
Maximum <input type="number" id="max" step="0.1" value="2.0"> bar</p>
<small>Richtwerte für ein Einfamilienhaus. Massgebend sind die Angaben deiner Anlage.</small></details>
</main>
<script>
const $=id=>document.getElementById(id);
const load=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d}catch(e){return d}};
const store=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
let log=load('hz-log',[]);
const lim=load('hz-lim',null);if(lim){$('min').value=lim[0];$('max').value=lim[1]}
const fmt=n=>n.toFixed(1).replace('.',',');
function show(){
const p=+$('p').value,lo=+$('min').value,hi=+$('max').value;
let c,t,s;
if(!(lo<hi)){c='high';t='Grenzwerte prüfen';s=['Das Minimum muss kleiner als das Maximum sein.']}
else if(p<lo){c='low';t='Wasser nachfüllen';s=['Heizung ausschalten und abkühlen lassen.','Füllschlauch mit Wasser füllen (ohne Luft) und am Füllhahn anschliessen.','Langsam öffnen, bis etwa '+fmt((lo+hi)/2)+' bar erreicht sind.','Alle Hähne schliessen und Schlauch entfernen.','Sinkt der Druck oft, den Fachbetrieb rufen.']}
else if(p>hi){c='high';t='Druck ablassen';s=['Heizung ausschalten und abkühlen lassen.','Am Heizkörper das Entlüftungsventil oder den Ablasshahn vorsichtig öffnen, Gefäss darunter halten.','Schliessen, sobald etwa '+fmt((lo+hi)/2)+' bar erreicht sind.','Steigt der Druck wieder oder tropft das Sicherheitsventil, den Fachbetrieb rufen.']}
else{c='ok';t='Alles in Ordnung';s=['Nichts zu tun.','Einmal im Monat wieder kontrollieren.']}
$('val').textContent=fmt(p)+' bar';$('msg').textContent=t;
$('box').style.color='var(--'+c+')';
const art=$('typ').value;if(c!=='ok'&&lo<hi){if(art==='Wasser')s=['Nicht selbst nachfüllen oder ablassen.','Bei Fernwärme den Vermieter oder das Werk anrufen.','Bei einer Wärmepumpe den Kundendienst rufen: Manche Kreisläufe enthalten Frostschutzmittel.'];else if(art==='Gas')s=['Riechst du Gas: nichts schalten, raus und den Gas-Notruf anrufen.',...s];else if(art==='Öl')s=['Riechst du Öl oder siehst du ein Leck: Heizung ausschalten und den Fachbetrieb rufen.',...s]}
$('steps').replaceChildren(...s.map(x=>Object.assign(document.createElement('li'),{textContent:x})));
}
function list(){$('log').replaceChildren(...log.map(x=>Object.assign(document.createElement('li'),{textContent:x})))}
$('p').oninput=show;
$('min').oninput=$('max').oninput=()=>{store('hz-lim',[$('min').value,$('max').value]);show()};
$('save').onclick=()=>{log=[new Date().toLocaleDateString('de-CH')+': '+$('val').textContent+', '+$('msg').textContent,...log].slice(0,10);store('hz-log',log);list()};
let licht=false,heiz=true;
function haus(){$('li').textContent=licht?'Licht ist an: ausschalten':'Licht ist aus: einschalten';$('he').textContent=heiz?'Heizung ist an: ausschalten':'Heizung ist aus: einschalten'}
$('li').onclick=()=>{licht=!licht;haus()};
$('he').onclick=()=>{heiz=!heiz;haus()};
$('away').onclick=()=>{licht=false;haus();$('weg').checked=true;alarm()};
function wache(){
const w=[],t=+$('temp').value,v=$('von').value,b=$('bis').value,n=new Date().toTimeString().slice(0,5);
if($('smoke').checked)w.push('Rauchalarm! Alle raus und die Feuerwehr rufen.');
if($('wet').checked)w.push('Wasser am Boden: Wasserzufuhr prüfen.');
if(t<8)w.push('Frostgefahr: Heizung einschalten.');
if($('win').checked)w.push('Ein Fenster ist offen.');
if(+$('watt').value>5)w.push('Das Gerät läuft noch.');
const nacht=v>b?(n>=v||n<b):(n>=v&&n<b);
w.push(nacht?'Zeitplan: Jetzt wäre die Heizung abgesenkt.':'Zeitplan: Jetzt wäre normaler Heizbetrieb.');
$('warn').replaceChildren(...w.map(x=>Object.assign(document.createElement('li'),{textContent:x})))}
['wet','win','smoke','temp','watt','von','bis'].forEach(i=>$(i).oninput=wache);
let ende=0,uhr,fertig=false;
function wasch(){const r=Math.ceil((ende-Date.now())/60000);if(r>0)$('wms').textContent='Noch etwa '+r+' Minuten.';else{$('wms').textContent='Wäsche ist fertig: bitte ausräumen.';clearInterval(uhr);fertig=true;alarm()}}
$('wm').onclick=()=>{const d=+$('dauer').value;if(!(d>0))return;ende=Date.now()+d*60000;fertig=false;alarm();clearInterval(uhr);uhr=setInterval(wasch,1000);wasch()};
function feucht(){const h=+$('hum').value;$('humt').textContent=h>60?'Zu feucht: kurz und kräftig lüften.':h<40?'Zu trocken: weniger heizen oder befeuchten.':'Luftfeuchtigkeit ist gut.'}
$('hum').oninput=feucht;
show();list();haus();wache();feucht();
const teile=[...document.querySelectorAll('main>section,main>details')];
const gruppe=e=>e.querySelector('#li')?'Haus':e.querySelector('#wm')?'Wäsche':e.querySelector('#kind')?'Kind':e.querySelector('#herd')?'Sicher':e.querySelector('#extra')?'Extras':e.querySelector('#beruf')?'Berufe':e.querySelector('#liste')?'Woche':e.querySelector('#bild')?'Konto':e.querySelector('#wet,#hum')?'Wächter':'Heizung';
$('kind').onchange=()=>{$('kindt').textContent=$('kind').checked?'Das Kind ist wach: bitte nachschauen.':'Alles ruhig.'};
function alarm(){const m=[];const grad=+$('temp').value;if(grad>28)m.push('Viel zu heiss: Heizung prüfen!');if(+$('heizw').value>2000&&grad<18)m.push('Heizung braucht viel Strom, wird aber nicht warm: Fachbetrieb rufen!');if($('typ').value==='Öl'){if(+$('liter').value<=0.15*+$('tank').value)m.push('Öltank fast leer: Öl bestellen!');if($('luft').checked)m.push('Luft in der Ölleitung: Fachbetrieb rufen!')}if($('typ').value!=='Elektro'){const p=+$('p').value;if(p<+$('min').value)m.push('Heizungsdruck zu tief: Wasser nachfüllen!');if(p>+$('max').value)m.push('Heizungsdruck zu hoch: Druck ablassen!')}if(fertig)m.push('Die Wäsche ist fertig!');if($('smoke').checked)m.push('Rauchalarm!');if($('wet').checked)m.push('Wasser am Boden!');if($('kind').checked)m.push('Das Kind ist wach!');const fort=$('weg').checked;if(fort&&$('rein').checked)m.push('Achtung: Jemand ist ins Haus gekommen!');if(fort&&$('herd').checked)m.push('Du bist weg und der Herd ist an!');if(fort&&$('ofen').checked)m.push('Du bist weg und der Backofen ist an!');if($('tuer').checked)m.push('Die Haustür ist offen.');document.querySelectorAll('#extra input:checked').forEach(x=>m.push(x.value));$('alarm').textContent=m.join('\n');$('alarm').hidden=!m.length;try{if(m.length){navigator.vibrate?.([400,200,400]);piep()}}catch(e){}}
let ton;function piep(){ton=ton||new (window.AudioContext||window.webkitAudioContext)();ton.resume();[0,.4,.8].forEach(t=>{const o=ton.createOscillator();o.frequency.value=880;o.connect(ton.destination);o.start(ton.currentTime+t);o.stop(ton.currentTime+t+.25)})}
['smoke','wet','kind','herd','ofen','tuer','weg','rein'].forEach(i=>$(i).addEventListener('change',alarm));
[['🐶','Hund läuft herum'],['🐱','Katze will rein'],['🍖','Hund hat Hunger'],['🐠','Fische füttern'],['🪴','Pflanzen giessen'],['📬','Post ist da'],['📦','Paket liegt vor der Tür'],['🔔','Es klingelt'],['🚗','Garage ist offen'],['🚲','Velo wird bewegt'],['🧊','Kühlschrank ist offen'],['🚿','Wasserhahn läuft'],['🛁','Badewanne ist voll'],['🗑️','Müll rausstellen'],['💊','Medikamente nicht vergessen'],['🕯️','Kerze brennt noch'],['🔌','Bügeleisen ist an'],['☔','Regen: Fenster schliessen'],['🔋','Batterie ist fast leer'],['🤖','Saugroboter steckt fest'],['🛒','Einkaufen gehen'],['🎂','Geburtstag heute'],['📚','Hausaufgaben machen'],['🚼','Kind von der Schule abholen'],['🐕','Mit dem Hund Gassi gehen'],['🧺','Wäsche aufhängen'],['🍽️','Geschirrspüler ist fertig'],['❄️','Gefrierfach zu warm'],['🌪️','Sturm: Storen einfahren'],['🔑','Schlüssel nicht vergessen']].forEach(([i,t])=>{const l=document.createElement('label'),c=document.createElement('input');c.type='checkbox';c.value=i+' '+t;l.append(c,i+' '+t);$('extra').append(l)});
$('extra').onchange=()=>alarm();
const lokal=d=>new Date(d-d.getTimezoneOffset()*60000).toISOString().slice(0,16);
const heute=new Date();heute.setHours(18,0,0,0);
let jobs=load('hz-jobs',[{b:'Klempner',w:'Termin bei Kunde',z:lokal(heute)},{b:'Tischler',w:'Holz muss trocknen',z:lokal(new Date(Date.now()+30*864e5))}]);
function termine(){$('termine').replaceChildren(...jobs.filter(j=>j.b===$('beruf').value).sort((a,b)=>a.z.localeCompare(b.z)).map(j=>{const li=document.createElement('li'),d=new Date(j.z),tage=Math.ceil((d-Date.now())/864e5),x=document.createElement('button'),a=document.createElement('a');
li.append(j.b+': '+j.w+', '+d.toLocaleString('de-CH',{dateStyle:'short',timeStyle:'short'})+(d<Date.now()?' (fällig)':tage>1?' (noch '+tage+' Tage)':' (bald)'),document.createElement('br'));
x.textContent='Löschen';x.onclick=()=>{jobs=jobs.filter(k=>k!==j);store('hz-jobs',jobs);termine()};
const f=t=>lokal(t).replace(/[-:]/g,'')+'00';
a.textContent='In Kalender';a.target='_blank';a.rel='noopener';a.href='https://calendar.google.com/calendar/render?action=TEMPLATE&text='+encodeURIComponent(j.b+': '+j.w)+'&dates='+f(d)+'/'+f(new Date(+d+36e5));
const e=document.createElement('button');e.textContent='Ändern';e.onclick=()=>{alt=j;$('was').value=j.w;$('wann').value=j.z;$('was').focus()};
li.append(e,x,a);return li}))}
let alt=null;
$('neu').onclick=()=>{const w=$('was').value.trim(),z=$('wann').value;if(!w||!z)return;jobs=jobs.filter(k=>k!==alt);alt=null;jobs.push({b:$('beruf').value,w,z});store('hz-jobs',jobs);$('was').value=$('wann').value='';termine()};
$('beruf').onchange=()=>{alt=null;$('was').value=$('wann').value='';termine()};
const bsp='Bäcker:Teig ansetzen|Koch:Gemüse bestellen|Metzger:Fleisch abholen|Coiffeur:Kundin Haare schneiden|Mechaniker:Auto prüfen|Schreiner:Leim trocknet|Dachdecker:Dach kontrollieren|Plattenleger:Platten verfugen|Kaminfeger:Kamin reinigen|Heizungsmonteur:Heizung warten|Landwirt:Kühe melken|Förster:Wald kontrollieren|Florist:Blumen liefern|Schneider:Anprobe|Lehrperson:Elterngespräch|Pflegefachperson:Spätdienst|Arzt:Sprechstunde|Tierpfleger:Tiere füttern|Chauffeur:Jonas abholen|Reinigungskraft:Büro putzen|Trainer:Training|Elektriker:Sicherungen prüfen|Maler:Farbe trocknet|Maurer:Beton giessen|Gärtner:Hecke schneiden';
if(!load('hz-seed',false)){const h=new Date();h.setHours(15,0,0,0);bsp.split('|').forEach(s=>{const [b,w]=s.split(':');if(!jobs.some(j=>j.b===b))jobs.push({b,w,z:lokal(h)})});store('hz-jobs',jobs);store('hz-seed',true)}
termine();
$('leer').onclick=()=>{if(!fertig)return;fertig=false;$('wms').textContent='Wäsche ausgeräumt. Kein Waschgang aktiv.';alarm()};
let todos=load('hz-todo',[]);
function woche(){store('hz-todo',todos);$('liste').replaceChildren(...todos.map(t=>{const li=document.createElement('li'),l=document.createElement('label'),c=document.createElement('input'),x=document.createElement('button');c.type='checkbox';c.checked=t.ok;c.onchange=()=>{t.ok=c.checked;woche()};const s=document.createElement('span');s.textContent=' '+t.text+' ';s.style.textDecoration=t.ok?'line-through':'none';l.append(c,s);x.textContent='✕';x.setAttribute('aria-label','Löschen');x.style.cssText='width:auto;padding:.1rem .5rem';x.onclick=()=>{todos=todos.filter(k=>k!==t);woche()};li.style.margin='.6rem 0';li.append(l,x);return li}))}
$('add').onclick=()=>{const v=$('todo').value.trim();if(!v)return;todos.push({text:v,ok:false});$('todo').value='';woche()};
woche();
function oel(){const l=+$('liter').value,g=+$('tank').value;$('stand').value=g>0?l/g:0;$('oelt').textContent=l<=0?'Tank leer: Öl nachfüllen lassen.':l<=.15*g?'Fast leer: bald Öl bestellen.':'Noch '+l+' Liter im Tank.'}
$('liter').value=load('hz-liter',1500);$('tank').value=load('hz-tank',3000);oel();
['liter','tank'].forEach(i=>$(i).oninput=()=>{store('hz-'+i,+$(i).value);oel()});
['liter','tank','luft'].forEach(i=>$(i).addEventListener('change',()=>alarm()));
function typ(){$('oel').style.display=$('typ').value==='Öl'?'':'none';show();const t=$('typ').value,e=t==='Elektro';store('hz-typ',t);$('box').style.display=e?'none':'';$('steps').parentElement.style.display=e?'none':'';$('typt').textContent=e?'Eine Elektroheizung ohne Wasser hat keinen Wasserdruck.':t==='Gas'?'Riechst du Gas: Fenster auf, nichts schalten, raus und den Gas-Notruf anrufen.':''}
$('typ').value=load('hz-typ','Öl');typ();
$('typ').onchange=()=>{typ();alarm()};
['p','min','max'].forEach(i=>$(i).addEventListener('change',()=>alarm()));
['temp','heizw'].forEach(i=>$(i).addEventListener('change',()=>alarm()));
const nav=document.createElement('nav');
function wahl(g){teile.forEach(e=>e.hidden=gruppe(e)!==g);[...nav.children].forEach(k=>k.setAttribute('aria-pressed',k.textContent===g));scrollTo(0,0)}
['Heizung','Haus','Wächter','Wäsche','Kind','Sicher','Extras','Berufe','Woche','Konto'].forEach(g=>{const k=document.createElement('button');k.textContent=g;k.onclick=()=>wahl(g);nav.append(k)});
document.body.append(nav);wahl('Heizung');
function abo(){const a=+$('abo').value;store('hz-abo',a);
const frei=['Heizung','Sicher','Konto'];if(a>1)frei.push('Haus','Wächter','Wäsche','Kind');if(a>2)frei.push('Extras','Berufe','Woche');
[...nav.children].forEach(k=>k.hidden=!frei.includes(k.textContent));
teile.forEach(e=>{if(!frei.includes(gruppe(e)))e.querySelectorAll('input[type=checkbox]:not(#liste input)').forEach(c=>c.checked=false)});
$('typ').disabled=a===1;if(a===1){$('typ').value='Wasser';typ()}
$('abot').textContent=['Herd, Haustür und Heizungsdruck (nur Wasserheizung).','Alle Heizungen und mehr Sensoren.','Alle Funktionen.'][a-1];alarm()}
$('abo').value=load('hz-abo',3);$('abo').onchange=abo;abo();
function zeig(src){if(src){$('bild').src=src;$('bild').hidden=false}}
zeig(load('hz-bild',''));
$('foto').onchange=()=>{const f=$('foto').files[0];if(!f)return;const r=new FileReader();r.onload=()=>{const i=new Image();i.onload=()=>{const c=document.createElement('canvas'),s=Math.min(i.width,i.height);c.width=c.height=192;c.getContext('2d').drawImage(i,(i.width-s)/2,(i.height-s)/2,s,s,0,0,192,192);const d=c.toDataURL('image/jpeg',.8);zeig(d);store('hz-bild',d)};i.src=r.result};r.readAsDataURL(f)};
['name','ort'].forEach(n=>{$(n).value=load('hz-'+n,n==='ort'?'Haus':'');$(n).onchange=()=>store('hz-'+n,$(n).value)});
</script>
</body>
</html>
