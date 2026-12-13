<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#07111d">
<title>ÁMBAR OS — V0.2</title>
<style>
:root{--bg:#07111d;--panel:rgba(12,29,47,.78);--line:rgba(91,190,231,.22);--cyan:#65dcff;--blue:#398cff;--muted:#8da9bd;--white:#eaf7ff;--green:#68e0b0}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:radial-gradient(ellipse at 50% 35%,#12314a 0%,#091827 38%,#050b13 100%);color:var(--white);font-family:Inter,Segoe UI,Arial,sans-serif;letter-spacing:.02em}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.18;background-image:linear-gradient(rgba(101,220,255,.09) 1px,transparent 1px),linear-gradient(90deg,rgba(101,220,255,.09) 1px,transparent 1px);background-size:42px 42px;mask-image:linear-gradient(to bottom,black,transparent 90%)}
header{display:flex;justify-content:space-between;align-items:center;padding:22px 5vw;border-bottom:1px solid var(--line);position:relative}
.brand{font-size:19px;font-weight:700;letter-spacing:.28em}.brand span{color:var(--cyan)}
.sub{font-size:10px;color:var(--muted);letter-spacing:.2em;margin-top:5px}
.status{font-size:11px;color:var(--green);letter-spacing:.15em}.dot{display:inline-block;width:7px;height:7px;border-radius:50%;background:var(--green);margin-right:8px;box-shadow:0 0 12px var(--green)}
main{width:min(1180px,92vw);margin:28px auto 40px;display:grid;grid-template-columns:1fr 310px;gap:20px}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:16px;box-shadow:0 15px 55px rgba(0,0,0,.22);backdrop-filter:blur(12px)}
.center{min-height:590px;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:28px;position:relative;overflow:hidden}
.eyebrow{font-size:10px;color:var(--cyan);letter-spacing:.25em;text-transform:uppercase}
.orb-wrap{width:245px;height:245px;display:grid;place-items:center;position:relative;margin:30px 0 20px}
.orb{width:145px;height:145px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#c6f7ff 0%,#53cfff 8%,#1675bc 34%,#092b50 68%,#061321 100%);box-shadow:0 0 25px #38bfff,0 0 70px rgba(36,156,255,.45),inset 0 0 30px #a4efff;animation:pulse 4s ease-in-out infinite}
.ring{position:absolute;border:1px solid rgba(101,220,255,.48);border-radius:50%;inset:4px;animation:spin 18s linear infinite}
.ring:before,.ring:after{content:"";position:absolute;width:8px;height:8px;border-radius:50%;background:var(--cyan);box-shadow:0 0 14px var(--cyan);top:24px;left:37px}
.ring:after{top:auto;left:auto;bottom:30px;right:18px;width:5px;height:5px}
.ring.two{inset:22px;border-style:dashed;opacity:.65;animation:spin 28s linear infinite reverse}
.ring.three{inset:-12px;border-color:rgba(57,140,255,.25);animation:spin 35s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}@keyframes pulse{50%{transform:scale(1.06);filter:brightness(1.2)}}
.listening .orb{animation:pulse .8s ease-in-out infinite;box-shadow:0 0 35px #65dcff,0 0 100px rgba(36,156,255,.8),inset 0 0 35px white}
h1{font-size:27px;letter-spacing:.18em;margin:0;font-weight:500}.tagline{color:var(--muted);font-size:12px;margin-top:10px;text-align:center}
.mic{margin-top:26px;border:1px solid rgba(101,220,255,.7);background:linear-gradient(135deg,#123c5a,#0a2036);color:white;border-radius:50px;padding:15px 27px;font-weight:650;letter-spacing:.13em;cursor:pointer;box-shadow:0 0 25px rgba(49,174,255,.18);transition:.2s}
.mic:hover{transform:translateY(-2px);box-shadow:0 0 30px rgba(49,174,255,.4)}.mic:disabled{opacity:.55;cursor:not-allowed}
.hint{font-size:11px;color:var(--muted);margin-top:13px;text-align:center;line-height:1.6}
.side{display:flex;flex-direction:column;gap:20px}.side .panel{padding:20px}
.label{font-size:10px;color:var(--cyan);letter-spacing:.2em;margin-bottom:15px}
.clock{font-size:34px;font-weight:300;letter-spacing:.08em}.date{font-size:11px;color:var(--muted);margin-top:7px}
.metric{display:flex;justify-content:space-between;padding:10px 0;border-top:1px solid rgba(101,220,255,.1);font-size:12px}.metric span:last-child{color:var(--green)}
.log{height:190px;overflow:auto;font-size:12px;line-height:1.6;color:#c8ddeb}.entry{padding:8px 0;border-bottom:1px solid rgba(101,220,255,.09)}.entry b{color:var(--cyan);font-size:10px;letter-spacing:.12em;display:block;margin-bottom:3px}
.command{font-size:11px;color:var(--muted);line-height:1.8}
footer{text-align:center;color:#607d91;font-size:10px;letter-spacing:.14em;padding:0 15px 24px}
@media(max-width:800px){main{grid-template-columns:1fr}.center{min-height:510px}.side{display:grid;grid-template-columns:1fr 1fr}.side .panel:last-child{grid-column:1/-1}}
@media(max-width:480px){header{padding:18px 4vw}.brand{font-size:15px}.side{grid-template-columns:1fr}.side .panel:last-child{grid-column:auto}.center{padding:20px 12px}.orb-wrap{transform:scale(.85);margin:10px 0}}
</style>
</head>
<body>
<header>
  <div><div class="brand">ÁMBAR<span> OS</span></div><div class="sub">PERSONAL INTELLIGENCE SYSTEM · V0.2</div></div>
  <div class="status"><span class="dot"></span><span id="systemStatus">SISTEMA LISTO</span></div>
</header>
<main>
  <section class="panel center" id="corePanel">
    <div class="eyebrow">ÁMBAR CORE / INTERFAZ DE VOZ</div>
    <div class="orb-wrap" id="orbWrap"><div class="ring three"></div><div class="ring"></div><div class="ring two"></div><div class="orb"></div></div>
    <h1 id="mainState">A TU SERVICIO</h1>
    <div class="tagline" id="response">Hola. Soy Ámbar. Estoy lista para escucharte.</div>
    <button class="mic" id="micButton">◉ &nbsp; HABLAR CON ÁMBAR</button>
    <div style="width:min(440px,100%);display:flex;gap:8px;margin-top:16px">
      <input id="messageInput" type="text" autocomplete="off" placeholder="Escribe o dicta tu mensaje..."
        style="min-width:0;flex:1;border:1px solid rgba(101,220,255,.35);border-radius:12px;background:#081827;color:#eaf7ff;padding:13px;font-size:14px;outline:none">
      <button id="sendButton" aria-label="Enviar mensaje"
        style="border:1px solid rgba(101,220,255,.55);border-radius:12px;background:#123c5a;color:white;padding:0 16px;font-size:18px">➤</button>
    </div>
    <div class="hint" id="hint">En iPhone, si el reconocimiento de voz no está disponible, toca el campo de texto y usa el micrófono del teclado para dictar.<br>Las respuestas de voz funcionan por separado.</div>
  </section>
  <aside class="side">
    <section class="panel">
      <div class="label">RELOJ DEL SISTEMA</div>
      <div class="clock" id="clock">--:--:--</div><div class="date" id="date">Cargando fecha...</div>
    </section>
    <section class="panel">
      <div class="label">ESTADO DE MÓDULOS</div>
      <div class="metric"><span>Interfaz</span><span>ACTIVA</span></div>
      <div class="metric"><span>Síntesis de voz</span><span id="speechStatus">DISPONIBLE</span></div>
      <div class="metric"><span>Reconocimiento</span><span id="recognitionStatus">EN ESPERA</span></div>
      <div class="metric"><span>Motor IA externo</span><span>NO CONECTADO</span></div>
    </section>
    <section class="panel">
      <div class="label">REGISTRO DE ACTIVIDAD</div>
      <div class="log" id="log"><div class="entry"><b>ÁMBAR</b>Sistema iniciado. Esperando instrucciones.</div></div>
    </section>
    <section class="panel">
      <div class="label">COMANDOS DE PRUEBA</div>
      <div class="command">«¿Qué hora es?»<br>«¿Qué día es hoy?»<br>«¿Quién eres?»<br>«Ayuda»<br>«Limpiar conversación»</div>
    </section>
  </aside>
</main>
<footer>ÁMBAR OS V0.2 · PROTOTIPO LOCAL · TU SISTEMA, TUS REGLAS</footer>
<script>
const $=id=>document.getElementById(id);
const mic=$("micButton"), panel=$("corePanel"), input=$("messageInput");
let recognition=null, listening=false;
function updateClock(){
 const now=new Date();
 $("clock").textContent=now.toLocaleTimeString("es-MX",{hour12:false});
 $("date").textContent=now.toLocaleDateString("es-MX",{weekday:"long",day:"numeric",month:"long",year:"numeric"});
}
setInterval(updateClock,1000);updateClock();
function log(who,msg){
 const el=document.createElement("div");el.className="entry";
 const b=document.createElement("b");b.textContent=who;
 const t=document.createElement("span");t.textContent=msg;
 el.append(b,t);$("log").prepend(el);
}
function speak(text){
 $("response").textContent=text;
 if(!("speechSynthesis" in window)){log("ÁMBAR",text);return}
 window.speechSynthesis.cancel();
 const u=new SpeechSynthesisUtterance(text);u.lang="es-MX";u.rate=1;u.pitch=1.02;
 const voices=window.speechSynthesis.getVoices();
 const spanish=voices.find(v=>v.lang.toLowerCase().startsWith("es-mx"))||voices.find(v=>v.lang.toLowerCase().startsWith("es"));
 if(spanish)u.voice=spanish;
 window.speechSynthesis.speak(u);log("ÁMBAR",text);
}
function respond(raw){
 const q=raw.toLowerCase().trim();
 if(!q)return;
 log("TÚ",raw);
 let answer;
 if(q.includes("hora")) answer="Son las "+new Date().toLocaleTimeString("es-MX",{hour:"numeric",minute:"2-digit"})+".";
 else if(q.includes("fecha")||q.includes("día")||q.includes("dia")) answer="Hoy es "+new Date().toLocaleDateString("es-MX",{weekday:"long",day:"numeric",month:"long",year:"numeric"})+".";
 else if(q.includes("quién eres")||q.includes("quien eres")||q.includes("tu nombre")||q.includes("cómo te llamas")) answer="Soy Ámbar, tu asistente personal en desarrollo. Esta es mi primera versión funcional.";
 else if(q.includes("ayuda")||q.includes("qué puedes hacer")||q.includes("que puedes hacer")) answer="Por ahora puedo decirte la hora, la fecha, presentarme y mostrar este panel. Todavía falta conectar el motor de inteligencia artificial.";
 else if(q.includes("limpiar")){$("log").innerHTML="";answer="Registro de actividad limpiado.";}
 else if(q.includes("hola")||q.includes("buenos")) answer="Hola. Estoy aquí y lista para ayudarte. ¿Qué hacemos hoy?";
 else answer="He recibido tu mensaje: "+raw+". Esta versión todavía no está conectada a un modelo de inteligencia artificial. Ese será nuestro siguiente módulo.";
 speak(answer);
}
function sendInput(){
 const value=input.value.trim();
 if(!value)return;
 input.value="";
 respond(value);
}
$("sendButton").addEventListener("click",sendInput);
input.addEventListener("keydown",e=>{if(e.key==="Enter")sendInput();});
const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
if(SR){
 recognition=new SR();recognition.lang="es-MX";recognition.continuous=false;recognition.interimResults=false;
 recognition.onstart=()=>{listening=true;panel.classList.add("listening");$("mainState").textContent="TE ESCUCHO";$("systemStatus").textContent="MICRÓFONO ACTIVO";$("recognitionStatus").textContent="ESCUCHANDO";mic.textContent="◉  ESCUCHANDO...";};
 recognition.onresult=e=>{const text=e.results[0][0].transcript;$("hint").textContent="Has dicho: “"+text+"”";respond(text);};
 recognition.onerror=e=>{$("hint").textContent="No se pudo iniciar el reconocimiento ("+e.error+"). Puedes dictar desde el micrófono del teclado.";log("SISTEMA","Reconocimiento: "+e.error);};
 recognition.onend=()=>{listening=false;panel.classList.remove("listening");$("mainState").textContent="A TU SERVICIO";$("systemStatus").textContent="SISTEMA LISTO";$("recognitionStatus").textContent="EN ESPERA";mic.textContent="◉  HABLAR CON ÁMBAR";};
 mic.addEventListener("click",()=>{if(listening){recognition.stop();return;}try{recognition.start();}catch(e){$("hint").textContent="El reconocimiento está ocupado. Usa el campo de texto y el dictado del teclado."; }});
}else{
 $("recognitionStatus").textContent="USA DICTADO";
 mic.addEventListener("click",()=>{
   $("hint").textContent="En este navegador de iPhone no está disponible el reconocimiento de voz web. Toca el campo de mensaje y luego el micrófono del teclado para dictar; después pulsa Enviar.";
   input.focus();
 });
}
if(!("speechSynthesis" in window))$("speechStatus").textContent="NO DISPONIBLE";
</script>
</body>
</html>
