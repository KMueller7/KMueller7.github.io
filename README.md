# KMueller7.github.io
Perfect Serve Simulator
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Nurse–Provider Communication Simulator V3</title>
<style>
:root{--b:#d8dee6;--bg:#f5f7fa;--ink:#1f2937;--mut:#667085;--accent:#315ecb}
*{box-sizing:border-box} body{margin:0;background:var(--bg);color:var(--ink);font:15px Arial,sans-serif}
.wrap{max-width:980px;margin:auto;padding:18px}.card{background:white;border:1px solid var(--b);border-radius:14px;padding:18px;margin:0 0 14px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:8px 20px}.assess{display:grid;grid-template-columns:145px 1fr;gap:8px 12px}
.label{font-weight:700}.muted{color:var(--mut);font-size:13px}.hidden{display:none!important}
.chat{height:420px;overflow:auto;background:var(--bg);border:1px solid var(--b);border-radius:12px;padding:12px}
.b{max-width:86%;padding:10px 12px;border-radius:12px;margin:8px 0;white-space:pre-wrap}.doc{background:white;border:1px solid var(--b)}
.stu{margin-left:auto;background:#e9f0ff}.who{font-size:11px;font-weight:700;color:var(--mut);margin-bottom:3px}
input,textarea{width:100%;padding:10px;border:1px solid #cbd2d9;border-radius:9px;font:inherit}textarea{min-height:90px}
button{padding:10px 16px;min-height:42px;border:1px solid #cbd2d9;border-radius:9px;background:white;font-weight:700;cursor:pointer}
.primary{background:var(--accent);border-color:var(--accent);color:white}.success{background:#eef8f1;border:1px solid #b6dbc1;border-radius:10px;padding:14px}
.result{display:grid;grid-template-columns:1fr 90px;padding:7px 0;border-bottom:1px solid #e5e7eb}.met{color:#21623a;font-weight:700}.miss{color:#9a3412;font-weight:700}
.note{background:#fff9e8;border-left:4px solid #b58a25;padding:12px;border-radius:8px}.transcript{max-height:300px;overflow:auto;background:var(--bg);padding:12px;border-radius:9px;white-space:pre-wrap}
#activity:not(.hidden){display:grid;grid-template-columns:minmax(0,1.15fr) minmax(360px,.85fr);gap:14px;align-items:start}#activity>section{grid-column:1}#activity>section:last-child{grid-column:2;grid-row:1 / span 6;position:sticky;top:12px}@media(max-width:850px){#activity:not(.hidden){display:block}#activity>section:last-child{position:static}}@media(max-width:650px){.grid,.assess{grid-template-columns:1fr}.b{max-width:95%}}
</style>
</head>
<body><main class="wrap">
<section id="start" class="card">
<h1>Nurse–Provider Communication Simulation</h1>
<p class="muted">Canvas-ready Version 3.4 • Scenario 1 • Attempt <span id="attemptTop">1</span></p>
<label class="label">Student name</label><input id="student" autocomplete="name">
<label class="label" style="display:block;margin-top:10px">Student ID (optional)</label><input id="sid">
<p class="muted">There is no student restart control after the attempt begins.</p>
<button id="begin" class="primary">Begin Simulation</button>
</section>

<div id="activity" class="hidden">
<section class="card"><h2>Patient Scenario</h2>
<p>You are the RN caring for Maria Rodriguez on 4 West. Contact Dr. Shah regarding a change in your patient's condition.</p>
<div class="grid"><div>Patient: Maria Rodriguez</div><div>Room: 412</div><div>DOB: 04/17/1958</div><div>MRN: 00481236</div><div>Diagnosis: Pneumonia</div><div>History: COPD, hypertension</div><div>Code status: Full Code</div><div>Allergy: Penicillin</div></div></section>
<section class="card"><h2>Admission Assessment — 0800</h2><div class="assess">
<div class="label">Neurological</div><div>Alert and oriented ×4</div>
<div class="label">Respiratory</div><div>RR 20/min; SpO₂ 94% on 2 L NC; mild bilateral crackles</div>
<div class="label">Cardiovascular</div><div>BP 124/76 mmHg; HR 92/min</div>
<div class="label">Temperature</div><div>38.1°C</div></div></section>
<section class="card"><h2>Current Assessment — 1400</h2><div class="assess">
<div class="label">Neurological</div><div>Increasingly confused</div>
<div class="label">Respiratory</div><div>RR 32/min; SpO₂ 87% on 2 L NC; bilateral crackles</div>
<div class="label">Cardiovascular</div><div>BP 88/52 mmHg; HR 118/min; S1/S2 present; peripheral pulses 2+ bilaterally; capillary refill 2 sec</div>
<div class="label">Integumentary</div><div>Skin warm and dry</div>
<div class="label">Gastrointestinal</div><div>Abdomen soft, nondistended; bowel sounds present all quadrants; ate 50% of breakfast; last bowel movement yesterday</div>
<div class="label">Genitourinary</div><div>Urine output 450 mL over 8 hours</div>
<div class="label">IV/Lines</div><div>Peripheral IV site clean, dry, intact</div>
<div class="label">Pain</div><div>3/10</div><div class="label">Temperature</div><div>39.1°C</div></div></section>
<section class="card"><h2>Nursing Actions / Response</h2>
<p>Oxygen increased from 2 L/min to 4 L/min via nasal cannula<br>Patient placed in High Fowler's position<br>Repeat SpO₂ after interventions: 91%</p></section>
<section class="card note"><b>Your assignment:</b> Communicate the clinically relevant change, focused assessment, interventions already performed, response, concern, and recommendations. Follow the telephone-order/read-back process when directed.</section>
<section class="card"><h2>Conversation with Dr. Shah</h2><div id="chat" class="chat"></div>
<label class="label" style="display:block;margin-top:12px">Your message</label><textarea id="msg"></textarea>
<button id="send" class="primary" style="margin-top:8px">Send Message</button></section>
</div>

<section id="done" class="card hidden"><div class="success"><h2>Simulation Complete</h2><p id="doneInfo"></p>
<button id="download" class="primary">Download Combined Report</button></div>
<hr><h2>Faculty / Debrief</h2><p class="muted">Prototype faculty code is stored client-side and is not secure against source inspection.</p>
<input id="code" type="password" placeholder="Faculty access code"><button id="unlock" style="margin-top:8px">Unlock Faculty Controls</button>
<p id="bad" class="miss hidden">Incorrect faculty access code.</p>
<div id="faculty" class="hidden"><div id="results"></div><p id="org" class="note"></p><h3>Transcript</h3><div id="facultyTx" class="transcript"></div>
<h3>Attempt Management</h3><p id="attemptInfo"></p><button id="authorize" class="primary">Authorize One Additional Attempt</button>
<div id="confirm" class="note hidden" style="margin-top:10px"><p id="confirmText"></p><button id="cancel">Cancel</button> <button id="yes" class="primary">Authorize</button></div></div>
</section>
</main>
<script>
(()=>{const $=id=>document.getElementById(id), CODE="SHAH2026"; let student="",sid="",attempt=1,authorized=false,finished=false,orders=false,tx=[],fragmented=0;
let h; const reset=()=>h={identity:false,unit:false,patient:false,situation:false,vitals:false,assessment:false,o2:false,fowler:false,response:false,concern:false,xray:false,fluids:false,cbc:false,abg:false,rt:false,bmp:false,respCulture:false,telephone:false,readback:false}; reset();
function add(who,text){tx.push({who,text});let d=document.createElement("div");d.className="b "+(who==="Student"?"stu":"doc");let w=document.createElement("div");w.className="who";w.textContent=who;d.append(w,document.createTextNode(text));$("chat").append(d);$("chat").scrollTop=$("chat").scrollHeight}
function scanRec(s){s=s.toLowerCase(); if(/\bcxr\b|chest\s*(x\s*[- ]?ray|xray|radiograph|film)/.test(s))h.xray=true;
if(/\bfluids?\b|\biv\s*fluids?\b|\bbolus\b|\bns\b|normal\s*saline|saline\s*bolus|fluid\s*bolus/.test(s))h.fluids=true;
if(/\bcbc\b|complete\s*blood\s*count/.test(s))h.cbc=true;if(/\babg\b|arterial\s*blood\s*gas|arterial\s*gases?|blood\s*gas/.test(s))h.abg=true;if(/respiratory\s*(therapy|therapist|consult)|\brt\s*consult/.test(s))h.rt=true;if(/\b(?:bmp|cmp)\b|(?:basic|comprehensive)\s+metabolic\s+panel/.test(s))h.bmp=true;if(/\bresp\s*culture\b|respiratory\s*culture|sputum\s*culture|culture\s*(?:of\s*)?(?:sputum|respiratory)/.test(s))h.respCulture=true}
function score(){return ["identity","unit","patient","situation","vitals","assessment"].filter(k=>h[k]).length}
function scanBase(s){s=s.toLowerCase();let b=score();if(/i am|i'm|this is|my name is|registered nurse|\brn\b|nurse/.test(s))h.identity=true;
if(/4\s*west|four west|\b4w\b/.test(s))h.unit=true;if(/maria|rodriguez|room\s*412|00481236|04\/17\/1958/.test(s))h.patient=true;
if(/change|changed|worsen|deteriorat|declin|confus|increase|decrease|drop|dropped|88\/52|32|87%/.test(s))h.situation=true;
if(/\bbp\b|blood pressure|\bhr\b|heart rate|\brr\b|respiratory rate|spo2|oxygen saturation|temperature|temp|88\/52|118|32|39\.1|87%/.test(s))h.vitals=true;
if(/crackles|confus|altered mental|respiratory distress|hypotens|tachycard|tachyp|hypox|breath sounds|lung sounds/.test(s))h.assessment=true;
let g=score()-b;if(g===1&&!/cxr|x.?ray|fluid|bolus|saline|cbc/.test(s))fragmented++;return g}
function scanInterventions(s){s=s.toLowerCase();if(/(oxygen|o2).*(4\s*l|4\s*liters?|four\s*liters?)/.test(s))h.o2=true;
if(/high\s*fowler|fowler'?s|sat.*upright|sitting.*upright|positioned.*upright|head.*bed.*raised|raised.*head.*bed|\b(?:raise|raised|raising|elevate|elevated|elevating)\s*(?:the\s*)?\bhob\b|\bhob\s*(?:raised|elevated|up)\b/.test(s))h.fowler=true;
if(/91\s*%|91\s*percent|spo2.*91|oxygen saturation.*91|sat(uration)?.*91/.test(s))h.response=true}
function scanConcern(s){s=s.toLowerCase();if(/\b(?:i don.t know|not sure|unsure|no idea|i.m stuck|don.t understand)\b/.test(s))return;if(/concern|worried|unstable|deteriorat|declin|hypotens|hypox|respiratory distress|sepsis|blood pressure.*drop|bp.*drop|respiratory rate.*increase|rr.*increase|spo2.*drop/.test(s))h.concern=true}
const baseOK=()=>h.identity&&h.unit&&h.patient&&h.situation&&h.vitals&&h.assessment, intOK=()=>h.o2&&h.fowler&&h.response, recOK=()=>h.xray&&h.fluids&&h.cbc&&h.abg&&h.bmp&&h.respCulture;
function missing(){if(!h.identity)return"Please identify yourself. What is your name and role as the RN calling me?";if(!h.unit)return"What unit are you on?";if(!h.patient)return"Which patient are you calling about? Please provide the patient’s name or room number.";if(!h.situation)return"What changed?";if(!h.vitals)return"What are her current vital signs?";if(!h.assessment)return"What is your focused assessment?";return""}
function intPrompt(){if(!h.o2&&!h.fowler)return"What interventions have you already performed, and how did she respond?";if(!h.o2)return"What else have you done to address her respiratory status?";if(!h.fowler)return"What other nursing intervention have you performed?";if(!h.response)return"How did she respond to those interventions?";return""}
function reply(g){if(!baseOK()){if(fragmented>=4&&g<=1)return"I'm with another patient. Organize your update and give me the pertinent information together. "+missing();if(fragmented>=2&&g<=1)return"Give me the relevant information together so I can understand the clinical picture. "+missing();return missing()}
if(!intOK())return intPrompt();if(!h.concern)return"What is your concern about her current condition?";if(!recOK()){let n=[h.xray,h.fluids,h.cbc,h.abg,h.bmp,h.respCulture].filter(Boolean).length;return n===0?"What orders do you need based on how your patient presents?":n===5?"Anything else?":"What else do you need?"}}
function giveOrders(){orders=true;h.telephone=true;return"Yes. I'm tied up with another patient. Take these as telephone orders and enter them for me: portable chest x-ray STAT; normal saline 0.9% 500 mL IV bolus now; lactic acid STAT; CBC STAT; ABG STAT; BMP STAT; respiratory culture STAT; respiratory therapy consult STAT. Repeat her vital signs after the bolus and notify me of any further deterioration. Read those orders back to me."}
function readback(s){s=s.toLowerCase();return(/\bcxr\b|chest\s*(x\s*[- ]?ray|xray|radiograph|film)/.test(s))&&(/(normal\s*saline|\bns\b|saline|0\.9\s*%?|fluids?).*(500|bolus)|(500|bolus).*(normal\s*saline|\bns\b|saline|0\.9\s*%?|fluids?)/.test(s))&&(/lactic|lactate/.test(s))&&(/\bcbc\b|complete blood count/.test(s))&&(/\babg\b|arterial blood gas|blood gas/.test(s))&&(/\b(?:bmp|cmp)\b|(?:basic|comprehensive)\s+metabolic\s+panel/.test(s))&&(/respiratory\s*(culture|specimen)|\bresp\s*culture|sputum\s*culture|culture\s*(of\s*)?(sputum|respiratory)/.test(s))&&(/respiratory\s*(therapy|therapist|consult)|\brt\s*consult/.test(s))}
$("begin").onclick=()=>{student=$("student").value.trim();sid=$("sid").value.trim();if(!student)return $("student").focus();$("start").classList.add("hidden");$("activity").classList.remove("hidden");add("Dr. Shah","Go ahead. What do you need?")}
$("send").onclick=()=>{if(finished)return;let t=$("msg").value.trim();if(!t)return;add("Student",t);$("msg").value="";
let emergency=/\b(patient|maria|she)\s+(died|is dead|has died)\b|\bno pulse\b|\bpulseless\b|\bnot breathing\b|\bcardiac arrest\b|\bunresponsive and (?:has )?no pulse\b/i.test(t);
let joking=/\b(died|dead)\b.*\b(lol|lmao|haha|jk|joking)\b|\b(lol|lmao|haha)\b.*\b(died|dead)\b/i.test(t);
if(emergency){setTimeout(()=>add("Dr. Shah",joking?"Then this is no longer a text-message conversation. Call the code.":"If Maria is unresponsive and pulseless, stop messaging me and initiate the emergency response. Call a code and begin BLS per facility protocol."),120);return;}
if(orders){if(readback(t)){h.rt=true;h.readback=true;setTimeout(()=>{add("Dr. Shah","Correct. Enter those as telephone orders. I'll come evaluate Maria as soon as I'm available. In the meantime, instruct Maria on how to use the incentive spirometer.");setTimeout(finish,250)},120)}else setTimeout(()=>add("Dr. Shah","That read-back is incomplete. Check the telephone orders I gave you and read them back again."),120);return}
if(/\b(?:i don.t know|not sure|unsure|no idea|i.m stuck|don.t understand|help me)\b/i.test(t)){let n=(window.coachingCount||0);window.coachingCount=n+1;let hint=!baseOK()?(!h.vitals?"Compare her admission and current vital signs. Which numbers have changed most?":!h.assessment?"How does her breathing and mental status look now compared with admission?":missing()):!intOK()?"What nursing actions have you already taken, and how did her oxygen saturation respond?":!h.concern?(n%2===0?"Look at her respiratory assessment. How has her breathing and oxygen saturation changed since admission?":"Compare her blood pressure and heart rate with admission. What concerns you about those trends?"):!recOK()?(n%2===0?"What diagnostic tests or laboratory studies could help evaluate her deterioration?":"What interventions or orders could address her respiratory and circulatory changes?"):"Review the clinical findings and communicate your recommendation.";setTimeout(()=>add("Dr. Shah",hint),120);return;}
scanRec(t);let g=scanBase(t);scanInterventions(t);scanConcern(t);let r=(baseOK()&&intOK()&&h.concern&&recOK())?giveOrders():reply(g);setTimeout(()=>add("Dr. Shah",r),120)}
$("msg").addEventListener("keydown",e=>{if(e.key==="Enter"&&!e.shiftKey){e.preventDefault();$("send").click()}})
function finish(){finished=true;$("msg").disabled=$("send").disabled=true;$("done").classList.remove("hidden");$("doneInfo").textContent=`Student: ${student} • Attempt ${attempt}${authorized?" • Faculty-authorized":""}`;$("done").scrollIntoView({behavior:"smooth"})}
function transcript(){let s=`NURSE–PROVIDER COMMUNICATION SIMULATION — COMBINED REPORT\n\nStudent: ${student}\nStudent ID: ${sid||"Not provided"}\nUnit: 4 West\nPatient: Maria Rodriguez\nRoom: 412\nProvider: Dr. Shah\nAttempt: ${attempt}\nAuthorization: ${authorized?"Faculty-authorized additional attempt":"Standard attempt"}\nStatus: COMPLETED\nCompleted: ${new Date().toLocaleString()}\n\n--- TRANSCRIPT ---\n\n`;tx.forEach(x=>s+=`${x.who}: ${x.text}\n\n`);return s}
$("download").onclick=()=>{let b=new Blob([transcript()],{type:"text/plain;charset=utf-8"}),u=URL.createObjectURL(b),a=document.createElement("a");a.href=u;a.download=`${student.replace(/[^a-z0-9]+/gi,"_")}_Attempt_${attempt}_Dr_Shah_Combined_Report.txt`;a.click();setTimeout(()=>URL.revokeObjectURL(u),500)}
function faculty(){let rows=[["Identified self as RN/nurse",h.identity],["Identified 4 West",h.unit],["Identified patient",h.patient],["Communicated change",h.situation],["Relevant vital signs",h.vitals],["Focused assessment",h.assessment],["Oxygen increased to 4 L/min",h.o2],["High Fowler's",h.fowler],["Reported SpO₂ 91%",h.response],["Clinical concern",h.concern],["Chest x-ray (RN recommendation)",h.xray],["NS bolus/fluids (RN recommendation)",h.fluids],["CBC (RN recommendation)",h.cbc],["ABG (RN recommendation)",h.abg],["BMP/CMP (RN recommendation)",h.bmp],["Respiratory/resp/sputum culture (RN recommendation)",h.respCulture],["Respiratory therapy consult included/read back",h.rt],["Telephone orders received",h.telephone],["Accurate read-back",h.readback]];
$("results").innerHTML="";rows.forEach(([n,v])=>{let d=document.createElement("div");d.className="result";d.innerHTML=`<span>${n}</span><span class="${v?"met":"miss"}">${v?"MET":"MISSING"}</span>`;$("results").append(d)});
$("org").textContent="Communication organization — non-graded: "+(fragmented>=4?"Information was frequently provided in separate short messages. Consider grouping related findings into a concise SBAR-style report.":fragmented>=2?"Some findings were communicated separately. Consider grouping related information for efficiency.":"Communication was generally organized.");
$("facultyTx").textContent=tx.map(x=>`${x.who}: ${x.text}`).join("\n\n");$("attemptInfo").textContent=`Completed attempt: ${attempt}. Next authorized attempt: ${attempt+1}.`}
$("unlock").onclick=()=>{if($("code").value===CODE){$("bad").classList.add("hidden");faculty();$("faculty").classList.remove("hidden")}else $("bad").classList.remove("hidden")}
$("authorize").onclick=()=>{$("confirmText").textContent=`Authorize one additional attempt for ${student}? This will unlock Attempt ${attempt+1}.`;$("yes").textContent=`Authorize Attempt ${attempt+1}`;$("confirm").classList.remove("hidden")}
$("cancel").onclick=()=>$("confirm").classList.add("hidden");
$("yes").onclick=()=>{attempt++;authorized=true;finished=false;orders=false;tx=[];fragmented=0;reset();$("chat").innerHTML="";$("msg").disabled=$("send").disabled=false;$("done").classList.add("hidden");$("faculty").classList.add("hidden");$("activity").classList.add("hidden");$("start").classList.remove("hidden");$("student").value=student;$("student").readOnly=true;$("sid").value=sid;$("sid").readOnly=true;$("attemptTop").textContent=attempt;$("begin").textContent=`Begin Attempt ${attempt}`;$("start").scrollIntoView({behavior:"smooth"})}
})();
</script></body></html>
