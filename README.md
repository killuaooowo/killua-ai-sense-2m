
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#090711">
<title>KILLUA AI SENSE 2.0</title>
<style>
:root {
  --bg:#090711;
  --panel:#151020;
  --purple:#a855f7;
  --text:#f5edff;
  --muted:#aaa0b8;
}
* { box-sizing:border-box; }
body {
  margin:0;
  padding:20px;
  background:var(--bg);
  color:var(--text);
  font-family:Arial,sans-serif;
}
header { text-align:center; padding:22px 0; }
.logo {
  font-size:30px;
  font-weight:900;
  color:#c084fc;
  text-shadow:0 0 18px #9333ea;
}
.subtitle { color:var(--muted); font-size:13px; }
.card {
  background:var(--panel);
  border:1px solid #42205e;
  border-radius:16px;
  padding:17px;
  margin:14px 0;
}
h2 { font-size:17px; color:#d8b4fe; margin-top:0; }
button, select, input {
  accent-color:var(--purple);
}
button {
  border:0;
  border-radius:10px;
  padding:12px;
  color:white;
  background:#7e22ce;
  font-weight:bold;
  cursor:pointer;
}
button:active { transform:scale(.98); }
.buttons {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:9px;
}
.full { width:100%; margin-top:10px; }
label {
  display:block;
  margin:17px 0 7px;
  color:#e9d5ff;
  font-size:14px;
}
.value { float:right; color:#c084fc; }
input[type=range] { width:100%; }
select {
  width:100%;
  padding:12px;
  border-radius:9px;
  background:#211631;
  color:white;
  border:1px solid #633394;
}
.note { color:var(--muted); font-size:12px; line-height:1.5; }
footer { text-align:center; color:var(--muted); font-size:11px; padding:20px 0; }
</style>
</head>
<body>
<header>
  <div class="logo">KILLUA</div>
  <div><b>AI SENSE 2.0</b></div>
  <p class="subtitle">Seu painel de configurações Free Fire</p>
</header>

<section class="card">
  <h2>⚡ Perfis de sensibilidade</h2>
  <div class="buttons">
    <button onclick="applyProfile('Suave')">Suave</button>
    <button onclick="applyProfile('Precisão')">Precisão</button>
    <button onclick="applyProfile('Capa')">Capa</button>
    <button onclick="applyProfile('Controle')">Controle</button>
  </div>
  <label for="profile">Perfil atual</label>
  <select id="profile" onchange="applyProfile(this.value)">
    <option>Personalizado</option>
    <option>Suave</option>
    <option>Precisão</option>
    <option>Capa</option>
    <option>Controle</option>
  </select>
</section>

<section class="card">
  <h2>🎯 Sensibilidade</h2>
  <div id="sliders"></div>
  <button class="full" onclick="saveSettings()">Salvar configurações</button>
  <button class="full" onclick="resetSettings()">Restaurar padrão</button>
</section>

<section class="card">
  <h2>🎮 Abrir jogo</h2>
  <button class="full" onclick="openGame('com.dts.freefireth')">Abrir Free Fire</button>
  <button class="full" onclick="openGame('com.dts.freefiremax')">Abrir Free Fire MAX</button>
  <p class="note">Se o jogo não estiver instalado, o Android poderá não conseguir abri-lo.</p>
</section>

<section class="card">
  <h2>🚀 Dicas de desempenho</h2>
  <p class="note">
    • Feche aplicativos que não estiver usando.<br>
    • Evite jogar enquanto o celular carrega se ele aquecer muito.<br>
    • Reduza os gráficos se houver travamentos.<br>
    • Mantenha espaço livre no armazenamento.
  </p>
</section>

<footer>KILLUA AI SENSE 2.0 • Companion PWA</footer>

<script>
const names = [
  "Geral","Ponto vermelho","Mira 2x","Mira 4x",
  "AWM","Olhadinha","Botão de tiro"
];

const defaults = [90,85,80,75,40,70,50];

const profiles = {
  "Suave":       [75,70,65,60,35,60,45],
  "Precisão":    [85,80,75,70,40,65,48],
  "Capa":        [100,95,90,85,50,80,55],
  "Controle":    [80,75,70,65,35,60,45]
};

let values = [...defaults];

function renderSliders() {
  const container = document.getElementById("sliders");
  container.innerHTML = "";
  names.forEach((name, i) => {
    const item = document.createElement("div");
    item.innerHTML = `
      <label for="s${i}">
        ${name}
        <span class="value" id="v${i}">${values[i]}</span>
      </label>
      <input id="s${i}" type="range" min="0" max="200"
        value="${values[i]}" oninput="changeValue(${i},this.value)">
    `;
    container.appendChild(item);
  });
}

function changeValue(i, value) {
  values[i] = Number(value);
  document.getElementById("v"+i).textContent = value;
  document.getElementById("profile").value = "Personalizado";
}

function applyProfile(name) {
  if (profiles[name]) values = [...profiles[name]];
  renderSliders();
  document.getElementById("profile").value = name;
  saveSettings(false);
}

function saveSettings(showMessage = true) {
  try {
    localStorage.setItem("killuaSettings", JSON.stringify(values));
    if (showMessage) alert("Configurações salvas!");
  } catch(e) {
    alert("Não foi possível salvar neste navegador.");
  }
}

function resetSettings() {
  values = [...defaults];
  renderSliders();
  document.getElementById("profile").value = "Personalizado";
  saveSettings();
}

function openGame(packageName) {
  window.location.href =
    "intent://#Intent;scheme=killua;package=" +
    packageName + ";end";
}

try {
  const saved = JSON.parse(localStorage.getItem("killuaSettings"));
  if (Array.isArray(saved) && saved.length === names.length &&
      saved.every(v => Number.isFinite(v))) values = saved;
} catch(e) {}

renderSliders();
</script>
</body>
</html>

# killua-ai-sense-2m
 README.md
