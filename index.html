<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#07111d">
<title>ÁMBAR OS — V0.4</title>
<style>
:root{--bg:#07111d;--panel:rgba(12,29,47,.82);--line:rgba(91,190,231,.22);--cyan:#65dcff;--muted:#8da9bd;--white:#eaf7ff;--green:#68e0b0}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:radial-gradient(ellipse at 50% 35%,#12314a 0%,#091827 38%,#050b13 100%);color:var(--white);font-family:Inter,Segoe UI,Arial,sans-serif;letter-spacing:.02em}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.18;background-image:linear-gradient(rgba(101,220,255,.09) 1px,transparent 1px),linear-gradient(90deg,rgba(101,220,255,.09) 1px,transparent 1px);background-size:42px 42px;mask-image:linear-gradient(to bottom,black,transparent 90%)}
header{display:flex;justify-content:space-between;align-items:center;padding:22px 5vw;border-bottom:1px solid var(--line);position:relative;gap:12px}
.brand{font-size:19px;font-weight:700;letter-spacing:.28em}.brand span{color:var(--cyan)}.sub{font-size:10px;color:var(--muted);letter-spacing:.2em;margin-top:5px}.status{font-size:11px;color:var(--green);letter-spacing:.15em}.dot{display:inline-block;width:7px;height:7px;border-radius:50%;background:var(--green);margin-right:8px;box-shadow:0 0 12px var(--green)}
main{width:min(1180px,92vw);margin:28px auto 40px;display:grid;grid-template-columns:1fr 310px;gap:20px}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:16px;box-shadow:0 15px 55px #0003;backdrop-filter:blur(12px)}
.center{min-height:620px;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:28px;position:relative;overflow:hidden}
.eyebrow,.label{font-size:10px;color:var(--cyan);letter-spacing:.2em}.eyebrow{text-transform:uppercase;letter-spacing:.25em}
.orb-wrap{width:245px;height:245px;display:grid;place-items:center;position:relative;margin:30px 0 20px}.orb{width:145px;height:145px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#c6f7ff 0%,#53cfff 8%,#1675bc 34%,#092b50 68%,#061321 100%);box-shadow:0 0 25px #38bfff,0 0 70px #249cff73,inset 0 0 30px #a4efff;animation:pulse 4s ease-in-out infinite}
.ring{position:absolute;border:1px solid #65dcff7a;border-radius:50%;inset:4px;animation:spin 18s linear infinite}.ring:before,.ring:after{content:"";position:absolute;width:8px;height:8px;border-radius:50%;background:var(--cyan);box-shadow:0 0 14px var(--cyan);top:24px;left:37px}.ring:after{top:auto;left:auto;bottom:30px;right:18px;width:5px;height:5px}.ring.two{inset:22px;border-style:dashed;opacity:.65;animation:spin 28s linear infinite reverse}.ring.three{inset:-12px;border-color:#398cff40;animation:spin 35s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}@keyframes pulse{50%{transform:scale(1.06);filter:brightness(1.2)}}
.listening .orb{animation:pulse .8s infinite;box-shadow:0 0 35px #65dcff,0 0 100px #249cffcc,inset 0 0 35px white}.speaking .orb{animation:pulse 1.5s infinite;box-shadow:0 0 40px #68e0b0,0 0 100px #68e0b080,inset 0 0 35px white}
h1{font-size:27px;letter-spacing:.18em;margin:0;font-weight:500}.tagline{color:var(--muted);font-size:12px;margin-top:10px;text-align:center;max-width:90%}
.mic{margin-top:26px;border:1px solid #65dcffb3;background:linear-gradient(135deg,#123c5a,#0a2036);color:white;border-radius:50px;padding:15px 27px;font-weight:650;letter-spacing:.13em;cursor:pointer;box-shadow:0 0 25px #31aeff2e;transition:.2s}.mic:hover{transform:translateY(-2px)}.mic.stop{border-color:#ff8282b3;background:linear-gradient(135deg,#582b37,#291522)}
.hint{font-size:11px;color:var(--muted);margin-top:13px;text-align:center;line-height:1.6;max-width:440px}
.message-area{width:min(520px,100%);display:flex;gap:8px;margin-top:16px}.message-area input{min-width:0;flex:1;border:1px solid #65dcff59;border-radius:12px;background:#081827;color:var(--white);padding:13px;font-size:14px;outline:none}.message-area button,.small-btn{border:1px solid #65dcff8c;border-radius:12px;background:#123c5a;color:white;padding:0 16px;font-size:14px;cursor:pointer}
.response{width:min(520px,100%);margin-top:18px;padding:13px 15px;border:1px solid #65dcff30;border-radius:12px;background:#081827aa;font-size:13px;line-height:1.6;min-height:46px;white-space:pre-wrap}
.side{display:flex;flex-direction:column;gap:20px}.side .panel{padding:20px}.label{margin-bottom:15px}.clock{font-size:34px;font-weight:300;letter-spacing:.08em}.date{font-size:11px;color:var(--muted);margin-top:7px}.metric{display:flex;justify-content:space-between;padding:10px 0;border-top:1px solid #65dcff1a;font-size:12px}.metric span:last-child{color:var(--green)}
.log{height:190px;overflow:auto;font-size:12px;line-height:1.6;color:#c8ddeb}.entry{padding:8px 0;border-bottom:1px solid #65dcff17;overflow-wrap:anywhere}.entry b{color:var(--cyan);font-size:10px;letter-spacing:.12em;display:block;margin-bottom:3px}
.voice-select{width:100%;margin-top:10px;padding:11px;border:1px solid #65dcff59;border-radius:10px;background:#081827;color:var(--white);font-size:12px}.small-btn{padding:9px 12px;margin-top:10px;font-size:11px}.memory-note{font-size:10px;color:var(--muted);line-height:1.5;margin-top:8px}
footer{text-align:center;color:#607d91;font-size:10px;letter-spacing:.14em;padding:0 15px 24px}
@media(max-width:800px){main{grid-template-columns:1fr}.center{min-height:510px}.side{display:grid;grid-template-columns:1fr 1fr}.side .panel:last-child{grid-column:1/-1}}
@media(max-width:480px){header{padding:18px 4vw}.brand{font-size:15px}.side{grid-template-columns:1fr}.side .panel:last-child{grid-column:auto}.center{padding:20px 12px}.orb-wrap{transform:scale(.85);margin:10px 0}}
</style>
</head>
<body>
<header>
  <div><div class="brand">ÁM<span>BAR</span> OS</div><div class="sub">PERSONAL INTELLIGENCE SYSTEM · V0.4</div></div>
  <div class="status"><i class="dot"></i><span id="systemStatus">SISTEMA LISTO</span></div>
</header>
<main>
  <section class="panel center" id="corePanel">
    <div class="eyebrow">ÁMBAR CORE / CONVERSATIONAL SYSTEM</div>
    <div class="orb-wrap"><div class="ring three"></div><div class="ring"></div><div class="ring two"></div><div class="orb"></div></div>
    <h1 id="mainState">A TU SERVICIO</h1>
    <div class="tagline">Hola. Soy Ámbar. Estoy lista para escucharte.</div>
    <button class="mic" id="micButton">◉ HABLAR CON ÁMBAR</button>
    <div class="hint" id="hint">Pulsa una vez para iniciar una conversación. ÁMBAR intentará volver a escucharte después de responder.</div>
    <div class="message-area"><input id="messageInput" type="text" placeholder="Escribe un mensaje para ÁMBAR…" autocomplete="off"><button id="sendButton" aria-label="Enviar">➤</button></div>
    <div class="response" id="response" aria-live="polite">Aquí aparecerán las respuestas de ÁMBAR.</div>
  </section>
  <aside class="side">
    <section class="panel"><div class="label">RELOJ DEL SISTEMA</div><div class="clock" id="clock">--:--:--</div><div class="date" id="date">Cargando fecha...</div></section>
    <section class="panel">
      <div class="label">ESTADO DE MÓDULOS</div>
      <div class="metric"><span>Interfaz</span><span>ACTIVA</span></div>
      <div class="metric"><span>Memoria local</span><span id="memoryStatus">ACTIVA</span></div>
      <div class="metric"><span>Síntesis de voz</span><span id="speechStatus">CARGANDO</span></div>
      <div class="metric"><span>Reconocimiento</span><span id="recognitionStatus">EN ESPERA</span></div>
      <div class="metric"><span>Conversación</span><span id="conversationStatus">INACTIVA</span></div>
      <div class="metric"><span>Motor IA externo</span><span>NO CONECTADO</span></div>
    </section>
    <section class="panel">
      <div class="label">IDENTIDAD DE VOZ</div>
      <div class="command">Voz femenina · Español</div>
      <select class="voice-select" id="voiceSelect" aria-label="Seleccionar voz"><option>Cargando voces...</option></select>
      <div class="memory-note" id="voiceHint">Se seleccionará una voz en español cuando esté disponible.</div>
      <div class="label" style="margin-top:20px">REGISTRO DE ACTIVIDAD</div>
      <div class="log" id="log"></div>
      <button class="small-btn" id="clearButton">Borrar memoria e historial</button>
      <div class="memory-note">Los mensajes se guardan solamente en este navegador y dispositivo. No se sincronizan con otros equipos.</div>
    </section>
  </aside>
</main>
<footer>ÁMBAR OS V0.4 · LOCAL MEMORY & VOICE INTERACTION SYSTEM</footer>
<script>
(() => {
"use strict";
const $ = id => document.getElementById(id);
const STORAGE_KEY = "ambar_os_v04_history";
const mic = $("micButton"), panel = $("corePanel"), input = $("messageInput"), voiceSelect = $("voiceSelect");
let recognition = null, conversationActive = false, listening = false, speaking = false, starting = false;
let restartTimer = null, voices = [], selectedVoice = null, lastStart = 0;
const SR = window.SpeechRecognition || window.webkitSpeechRecognition;

function loadHistory() {
  try {
    const data = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
    return Array.isArray(data) ? data.slice(-100) : [];
  } catch (_) { return []; }
}
let history = loadHistory();

function saveHistory() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(history.slice(-100)));
    $("memoryStatus").textContent = "ACTIVA";
  } catch (_) {
    $("memoryStatus").textContent = "SIN ESPACIO";
    $("hint").textContent = "No se pudo guardar la memoria en este navegador.";
  }
}
function log(who, msg, persist = true) {
  const item = { who, msg: String(msg), time: new Date().toISOString() };
  const e = document.createElement("div"), b = document.createElement("b"), t = document.createElement("span");
  e.className = "entry";
  b.textContent = who + " · " + new Date(item.time).toLocaleTimeString("es-MX", {hour:"2-digit", minute:"2-digit"});
  t.textContent = item.msg;
  e.append(b, t);
  $("log").prepend(e);
  if (persist) { history.push(item); history = history.slice(-100); saveHistory(); }
}
function renderHistory() {
  $("log").replaceChildren();
  history.forEach(item => {
    const e = document.createElement("div"), b = document.createElement("b"), t = document.createElement("span");
    e.className = "entry";
    b.textContent = (item.who || "SISTEMA") + (item.time ? " · " + new Date(item.time).toLocaleTimeString("es-MX", {hour:"2-digit",minute:"2-digit"}) : "");
    t.textContent = item.msg || "";
    e.append(b,t); $("log").prepend(e);
  });
}
function updateClock() {
  const n = new Date();
  $("clock").textContent = n.toLocaleTimeString("es-MX", {hour12:false});
  $("date").textContent = n.toLocaleDateString("es-MX", {weekday:"long",day:"numeric",month:"long",year:"numeric"});
}
setInterval(updateClock, 1000); updateClock(); renderHistory();

function loadVoices() {
  if (!("speechSynthesis" in window)) return;
  voices = speechSynthesis.getVoices();
  const spanish = voices.filter(v => v.lang.toLowerCase().startsWith("es"));
  const old = voiceSelect.value;
  voiceSelect.replaceChildren();
  if (!spanish.length) {
    voiceSelect.add(new Option("No hay voces en español", ""));
    $("voiceHint").textContent = "El navegador todavía no proporciona voces en español.";
    return;
  }
  spanish.forEach(v => voiceSelect.add(new Option(v.name + " (" + v.lang + ")", v.name)));
  selectedVoice = spanish.find(v => v.name === old) || spanish.find(v => v.lang.toLowerCase() === "es-mx") || spanish[0];
  voiceSelect.value = selectedVoice.name;
  $("voiceHint").textContent = "Elige una voz y pulsa el botón de conversación para probarla.";
}
if ("speechSynthesis" in window) { loadVoices(); speechSynthesis.onvoiceschanged = loadVoices; }
else $("speechStatus").textContent = "NO DISPONIBLE";
voiceSelect.addEventListener("change", () => {
  selectedVoice = voices.find(v => v.name === voiceSelect.value) || null;
  $("voiceHint").textContent = "Voz seleccionada: " + voiceSelect.value;
});

function setStatus(state) { $("mainState").textContent = state; }
function updateConversationUI() {
  mic.textContent = conversationActive ? "■ DETENER CONVERSACIÓN" : "◉ HABLAR CON ÁMBAR";
  mic.classList.toggle("stop", conversationActive);
  $("conversationStatus").textContent = conversationActive ? "ACTIVA" : "INACTIVA";
}
function clearRestart() { if (restartTimer) { clearTimeout(restartTimer); restartTimer = null; } }
function scheduleListening(ms = 900) {
  clearRestart();
  if (!conversationActive || speaking) return;
  restartTimer = setTimeout(() => { restartTimer = null; startListening(); }, ms);
}
function startConversation() {
  if (!recognition) {
    $("hint").textContent = "Este navegador no ofrece reconocimiento de voz. Puedes escribir o usar el micrófono del teclado.";
    input.focus(); return;
  }
  conversationActive = true; updateConversationUI();
  log("SISTEMA", "Modo conversación activado.");
  $("hint").textContent = "Solicitando acceso al reconocimiento de voz...";
  startListening();
}
function stopConversation() {
  conversationActive = false; listening = false; starting = false; clearRestart();
  if (recognition) { try { recognition.abort(); } catch (_) {} }
  if ("speechSynthesis" in window) speechSynthesis.cancel();
  speaking = false; panel.classList.remove("listening","speaking");
  setStatus("A TU SERVICIO"); $("systemStatus").textContent = "SISTEMA LISTO";
  $("recognitionStatus").textContent = "EN ESPERA"; $("hint").textContent = "Conversación finalizada.";
  updateConversationUI(); log("SISTEMA", "Conversación detenida.");
}
function startListening() {
  if (!conversationActive || !recognition || listening || starting || speaking) return;
  clearRestart();
  if (Date.now() - lastStart < 700) { scheduleListening(800); return; }
  lastStart = Date.now(); starting = true;
  try { recognition.start(); }
  catch (_) { starting = false; $("hint").textContent = "Reintentando activar el micrófono…"; scheduleListening(1500); }
}
function speak(text) {
  $("response").textContent = text;
  log("ÁMBAR", text);
  if (!("speechSynthesis" in window)) { if (conversationActive) scheduleListening(); return; }
  speechSynthesis.cancel(); speaking = true; listening = false;
  panel.classList.remove("listening"); panel.classList.add("speaking");
  setStatus("RESPONDIENDO"); $("systemStatus").textContent = "ÁMBAR HABLANDO";
  $("recognitionStatus").textContent = "RESPONDIENDO";
  const utterance = new SpeechSynthesisUtterance(text);
  utterance.lang = selectedVoice?.lang || "es-MX"; utterance.rate = 1; utterance.pitch = 1.04; utterance.volume = 1;
  if (selectedVoice) utterance.voice = selectedVoice;
  utterance.onend = () => {
    speaking = false; panel.classList.remove("speaking");
    if (conversationActive) { setStatus("TE ESCUCHO"); $("systemStatus").textContent = "PREPARANDO MICRÓFONO"; scheduleListening(900); }
    else setStatus("A TU SERVICIO");
  };
  utterance.onerror = () => {
    speaking = false; panel.classList.remove("speaking");
    if (conversationActive) scheduleListening(1200);
  };
  speechSynthesis.speak(utterance);
}
function respond(raw) {
  const q = raw.toLowerCase().trim();
  if (!q) return;
  log("TÚ", raw);
  let answer;
  if (q.includes("detener conversación") || q.includes("terminar conversación")) {
    stopConversation(); speak("De acuerdo. Conversación finalizada."); return;
  } else if (q.includes("hora")) {
    answer = "Son las " + new Date().toLocaleTimeString("es-MX", {hour:"numeric",minute:"2-digit"}) + ".";
  } else if (q.includes("fecha") || q.includes("día") || q.includes("dia")) {
    answer = "Hoy es " + new Date().toLocaleDateString("es-MX", {weekday:"long",day:"numeric",month:"long",year:"numeric"}) + ".";
  } else if (q.includes("quién eres") || q.includes("quien eres") || q.includes("tu nombre") || q.includes("cómo te llamas")) {
    answer = "Soy Ámbar, tu asistente personal en desarrollo. Ya puedo guardar el historial en este navegador; mi conexión a inteligencia artificial sigue en desarrollo.";
  } else if (q.includes("ayuda") || q.includes("qué puedes hacer") || q.includes("que puedes hacer")) {
    answer = "Puedo decirte la hora y la fecha, presentarme, hablar contigo con la voz disponible y guardar el historial en este navegador. Todavía no estoy conectada a un modelo de inteligencia artificial.";
  } else if (q.includes("hola") || q.includes("buenos") || q.includes("buenas")) {
    answer = "Hola. Qué gusto escucharte. ¿En qué puedo ayudarte hoy?";
  } else if (q.includes("memoria") || q.includes("recuerdas")) {
    answer = "Puedo conservar el registro de esta conversación en este navegador. Aún no tengo memoria inteligente para comprender y recordar automáticamente todos los detalles.";
  } else {
    answer = "He recibido tu mensaje: " + raw + ". Todavía no estoy conectada a un modelo de inteligencia artificial, así que mis respuestas son limitadas.";
  }
  speak(answer);
}
function sendInput() {
  const value = input.value.trim();
  if (!value) return;
  input.value = ""; respond(value);
}
$("sendButton").addEventListener("click", sendInput);
input.addEventListener("keydown", e => { if (e.key === "Enter") sendInput(); });
mic.addEventListener("click", () => conversationActive ? stopConversation() : startConversation());
$("clearButton").addEventListener("click", () => {
  if (!confirm("¿Borrar el historial y la memoria local de ÁMBAR en este navegador?")) return;
  history = [];
  try { localStorage.removeItem(STORAGE_KEY); } catch (_) {}
  renderHistory(); $("response").textContent = "Memoria e historial borrados.";
  log("SISTEMA", "Memoria local reiniciada.");
});
if (SR) {
  recognition = new SR(); recognition.lang = "es-MX"; recognition.continuous = false;
  recognition.interimResults = false; recognition.maxAlternatives = 1;
  $("recognitionStatus").textContent = "DISPONIBLE";
  recognition.onstart = () => {
    starting = false; listening = true; panel.classList.add("listening"); panel.classList.remove("speaking");
    setStatus("TE ESCUCHO"); $("systemStatus").textContent = "MICRÓFONO ACTIVO";
    $("recognitionStatus").textContent = "ESCUCHANDO"; $("hint").textContent = "Te escucho. Habla cuando quieras.";
  };
  recognition.onresult = event => {
    let transcript = "";
    for (let i = event.resultIndex; i < event.results.length; i++) {
      if (event.results[i].isFinal) transcript += event.results[i][0].transcript;
    }
    if (transcript.trim()) respond(transcript.trim());
  };
  recognition.onerror = event => {
    starting = false; listening = false;
    if (event.error === "aborted") return;
    if (event.error === "no-speech") { $("hint").textContent = "No detecté voz. Intentaré escucharte otra vez."; return; }
    log("SISTEMA", "Reconocimiento: " + event.error);
    $("hint").textContent = "Error de micrófono: " + event.error + ". Revisa los permisos del navegador.";
    if (["not-allowed","service-not-allowed","audio-capture"].includes(event.error)) {
      conversationActive = false; updateConversationUI();
    }
  };
  recognition.onend = () => {
    starting = false; listening = false; panel.classList.remove("listening");
    if (!conversationActive || speaking) return;
    setStatus("TE ESCUCHO"); $("systemStatus").textContent = "PREPARANDO ESCUCHA";
    $("recognitionStatus").textContent = "REINICIANDO"; scheduleListening(1000);
  };
} else $("recognitionStatus").textContent = "USA DICTADO";
$("speechStatus").textContent = ("speechSynthesis" in window) ? "DISPONIBLE" : "NO DISPONIBLE";
log("SISTEMA", "ÁMBAR OS V0.4 iniciado. Memoria local preparada.", false);
})();
</script>
</body>
</html>
