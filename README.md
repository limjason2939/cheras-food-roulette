# cheras-food-roulette
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#101826">
<title>Cheras Food Roulette</title>
<style>
  :root {
    --bg1:#0f1724; --bg2:#182235; --card:#111926; --text:#f5f7fb; --muted:#a9b4c4;
    --accent:#ffb703; --accent2:#fb8500; --border:#2a3446; --good:#1f2a3b;
  }
  * { box-sizing:border-box; -webkit-tap-highlight-color: transparent; }
  html, body { margin:0; padding:0; min-height:100%; }
  body {
    font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Arial,sans-serif;
    color:var(--text);
    background: radial-gradient(circle at top, var(--bg2), var(--bg1) 55%);
    padding: max(14px, env(safe-area-inset-top)) 14px max(18px, env(safe-area-inset-bottom));
  }
  .app {
    max-width: 560px;
    margin: 0 auto;
  }
  .card {
    background: rgba(17,25,38,.96);
    border:1px solid var(--border);
    border-radius:22px;
    box-shadow:0 18px 50px rgba(0,0,0,.35);
  }
  h1 {
    margin: 10px 0 6px;
    font-size: clamp(30px, 8vw, 42px);
    text-align:center;
  }
  .sub {
    margin:0 auto 14px;
    text-align:center;
    color:var(--muted);
    font-size:15px;
    line-height:1.45;
    max-width: 480px;
  }
  .top {
    padding: 16px;
    text-align:center;
    margin-bottom:14px;
  }
  .eyebrow {
    color:var(--muted);
    font-size:12px;
    text-transform:uppercase;
    letter-spacing:.12em;
  }
  .result {
    margin-top:6px;
    font-size: clamp(28px, 8vw, 40px);
    font-weight:900;
    line-height:1.08;
    min-height: 90px;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
  }
  .ideas {
    color:#d6dce5;
    font-size:15px;
    line-height:1.45;
    min-height: 44px;
  }
  .wheel-box {
    position:relative;
    width:min(92vw, 460px);
    margin: 8px auto 16px;
  }
  .pointer {
    position:absolute;
    left:50%;
    top:-4px;
    transform:translateX(-50%);
    width:0;height:0;
    border-left:18px solid transparent;
    border-right:18px solid transparent;
    border-top:34px solid var(--accent);
    z-index:3;
    filter: drop-shadow(0 4px 4px rgba(0,0,0,.35));
  }
  #wheel {
    display:block;
    width:100%;
    height:auto;
    border-radius:50%;
    transition: transform 4.6s cubic-bezier(.12,.74,.08,1);
    touch-action: manipulation;
    user-select:none;
    -webkit-user-select:none;
  }
  .actions {
    display:grid;
    grid-template-columns: 1fr;
    gap:10px;
    margin: 0 0 14px;
  }
  button, a.btn {
    appearance:none;
    display:flex;
    align-items:center;
    justify-content:center;
    min-height:60px;
    width:100%;
    border-radius:18px;
    font-weight:900;
    font-size:19px;
    text-decoration:none;
    border:1px solid transparent;
    touch-action: manipulation;
    user-select:none;
    -webkit-user-select:none;
  }
  button {
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    color:#151515;
    box-shadow:0 10px 26px rgba(251,133,0,.28);
  }
  button:disabled { opacity:.62; }
  .secondary {
    background: #1a2332;
    color: var(--text);
    border-color: var(--border);
  }
  .tip {
    margin-top:8px;
    color:var(--muted);
    text-align:center;
    font-size:13px;
    line-height:1.45;
  }
  details {
    margin-top:14px;
    padding:14px;
  }
  summary {
    cursor:pointer;
    font-weight:800;
  }
  .chips {
    display:flex;
    flex-wrap:wrap;
    gap:8px;
    margin-top:12px;
  }
  .chip {
    font-size:12px;
    border:1px solid var(--border);
    border-radius:999px;
    padding:7px 10px;
    background: var(--good);
    color:#dce3ee;
  }
</style>
</head>
<body>
  <div class="app">
    <h1>🍜 Cheras Food Roulette</h1>
    <p class="sub">Mobile-friendly roulette for cuisines commonly available in Cheras and nearby KL. Big tap button, simple design, and easy to share as a webpage link.</p>

    <div class="card top">
      <div class="eyebrow">Tonight's meal</div>
      <div id="result" class="result">Tap SPIN 🎲</div>
      <div id="ideas" class="ideas">24 practical choices around Cheras</div>
    </div>

    <div class="wheel-box">
      <div class="pointer"></div>
      <canvas id="wheel" width="900" height="900" aria-label="Food roulette wheel"></canvas>
    </div>

    <div class="actions">
      <button id="spinBtn" type="button">🎰 SPIN</button>
      <a id="findBtn" class="btn secondary" href="#" target="_blank" rel="noopener" style="display:none;">📍 Find Nearby</a>
      <button id="copyBtn" type="button" class="secondary">📋 Copy Result</button>
    </div>

    <div class="tip">If you want to send this on WhatsApp, the best way is to share the webpage link after hosting it on GitHub Pages or Netlify.</div>

    <details class="card">
      <summary>See all cuisine options</summary>
      <div class="chips" id="chips"></div>
    </details>
  </div>

<script>
const cuisines = [
{name:'Malaysian', dishes:'nasi lemak, chicken rice, curry mee', query:'Malaysian restaurant Cheras Kuala Lumpur'},
{name:'Malay', dishes:'nasi campur, grilled fish, ayam penyet', query:'Malay restaurant Cheras Kuala Lumpur'},
{name:'Chinese', dishes:'fried rice, stir-fry, noodles', query:'Chinese restaurant Cheras Kuala Lumpur'},
{name:'Cantonese', dishes:'roast meats, dim sum, seafood', query:'Cantonese restaurant Cheras Kuala Lumpur'},
{name:'Hong Kong', dishes:'chee cheong fun, baked rice, HK milk tea', query:'Hong Kong restaurant Cheras Kuala Lumpur'},
{name:'Japanese', dishes:'sushi, donburi, tempura', query:'Japanese restaurant Cheras Kuala Lumpur'},
{name:'Japanese Ramen', dishes:'ramen, gyoza, karaage', query:'Japanese Ramen restaurant Cheras Kuala Lumpur'},
{name:'Korean', dishes:'bibimbap, tteokbokki, jjigae', query:'Korean restaurant Cheras Kuala Lumpur'},
{name:'Korean BBQ', dishes:'BBQ meats, banchan, soup', query:'Korean BBQ restaurant Cheras Kuala Lumpur'},
{name:'Thai', dishes:'tom yum, pad thai, green curry', query:'Thai restaurant Cheras Kuala Lumpur'},
{name:'Indian', dishes:'banana leaf rice, biryani, curry', query:'Indian restaurant Cheras Kuala Lumpur'},
{name:'Mamak / Indian Muslim', dishes:'roti canai, mee goreng, nasi kandar', query:'Mamak / Indian Muslim restaurant Cheras Kuala Lumpur'},
{name:'Vietnamese', dishes:'pho, banh mi, bun cha', query:'Vietnamese restaurant Cheras Kuala Lumpur'},
{name:'Indonesian', dishes:'ayam gepuk, nasi goreng, rendang', query:'Indonesian restaurant Cheras Kuala Lumpur'},
{name:'Taiwanese', dishes:'beef noodles, fried chicken, lu rou fan', query:'Taiwanese restaurant Cheras Kuala Lumpur'},
{name:'Nyonya / Peranakan', dishes:'nyonya curry, ayam pongteh, kuih', query:'Nyonya / Peranakan restaurant Cheras Kuala Lumpur'},
{name:'Middle Eastern', dishes:'mandi rice, kebab, hummus', query:'Middle Eastern restaurant Cheras Kuala Lumpur'},
{name:'Arabic / Shawarma', dishes:'shawarma, wraps, grilled chicken', query:'Arabic / Shawarma restaurant Cheras Kuala Lumpur'},
{name:'Italian', dishes:'pizza, pasta, risotto', query:'Italian restaurant Cheras Kuala Lumpur'},
{name:'Western', dishes:'burgers, steak, grilled chicken', query:'Western restaurant Cheras Kuala Lumpur'},
{name:'European / French Fusion', dishes:'brunch, pasta, fusion mains', query:'European / French Fusion restaurant Cheras Kuala Lumpur'},
{name:'Hotpot / Steamboat', dishes:'broth, sliced meats, seafood', query:'Hotpot / Steamboat restaurant Cheras Kuala Lumpur'},
{name:'Chinese Seafood', dishes:'fish, prawns, clams, stir-fries', query:'Chinese Seafood restaurant Cheras Kuala Lumpur'},
{name:'Vegetarian Asian', dishes:'veg rice, noodles, tofu dishes', query:'Vegetarian Asian restaurant Cheras Kuala Lumpur'}
];

const canvas = document.getElementById('wheel');
const ctx = canvas.getContext('2d');
const spinBtn = document.getElementById('spinBtn');
const copyBtn = document.getElementById('copyBtn');
const findBtn = document.getElementById('findBtn');
const resultEl = document.getElementById('result');
const ideasEl = document.getElementById('ideas');
const chipsEl = document.getElementById('chips');

let rotation = 0;
let spinning = false;
let currentPick = null;

function drawWheel() {
  const n = cuisines.length;
  const cx = 450, cy = 450, r = 420;
  const slice = (Math.PI * 2) / n;
  ctx.clearRect(0,0,900,900);

  for (let i=0; i<n; i++) {
    const start = i*slice - Math.PI/2;
    const end = (i+1)*slice - Math.PI/2;
    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.arc(cx, cy, r, start, end);
    ctx.closePath();
    ctx.fillStyle = `hsl(${(i*360/n + 10)%360} 74% ${i%2 ? 45 : 54}%)`;
    ctx.fill();
    ctx.strokeStyle = "rgba(255,255,255,.25)";
    ctx.lineWidth = 1.5;
    ctx.stroke();

    ctx.save();
    ctx.translate(cx, cy);
    ctx.rotate(start + slice/2);
    ctx.textAlign = "right";
    ctx.fillStyle = "#fff";
    ctx.font = "800 16px Arial";
    let text = cuisines[i].name;
    if (text.length > 16) text = text.slice(0, 15) + "…";
    ctx.fillText(text, r - 20, 5);
    ctx.restore();
  }

  ctx.beginPath();
  ctx.arc(cx, cy, 92, 0, Math.PI*2);
  ctx.fillStyle = "#111926";
  ctx.fill();
  ctx.strokeStyle = "rgba(255,255,255,.25)";
  ctx.lineWidth = 5;
  ctx.stroke();

  ctx.fillStyle = "#fff";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.font = "900 32px Arial";
  ctx.fillText("SPIN", cx, cy);
}

function setChoice(item) {
  currentPick = item;
  resultEl.textContent = "🍽️ " + item.name;
  ideasEl.textContent = "Try: " + item.dishes;
  findBtn.href = "https://www.google.com/maps/search/?api=1&query=" + encodeURIComponent(item.query);
  findBtn.textContent = "📍 Find " + item.name + " Nearby";
  findBtn.style.display = "flex";
}

function doSpin() {
  if (spinning) return;
  spinning = true;
  spinBtn.disabled = true;
  findBtn.style.display = "none";
  resultEl.textContent = "Spinning… 🌏";
  ideasEl.textContent = "Let the wheel decide.";

  const pick = Math.floor(Math.random() * cuisines.length);
  const sliceDeg = 360 / cuisines.length;
  const targetDeg = 360 - (pick * sliceDeg + sliceDeg / 2);
  const currentDeg = ((rotation % 360) + 360) % 360;
  rotation += 360 * (7 + Math.floor(Math.random() * 3)) + ((targetDeg - currentDeg + 360) % 360);

  canvas.style.transform = "rotate(" + rotation + "deg)";

  setTimeout(() => {
    setChoice(cuisines[pick]);
    spinning = false;
    spinBtn.disabled = false;
  }, 4600);
}

async function copyResult() {
  let text = "Tonight's meal: " + (currentPick ? currentPick.name + " — " + currentPick.dishes : "No result yet. Spin first!");
  try {
    await navigator.clipboard.writeText(text);
    copyBtn.textContent = "✅ Copied";
    setTimeout(() => copyBtn.textContent = "📋 Copy Result", 1200);
  } catch (e) {
    alert(text);
  }
}

function bindTap(el, fn) {
  el.addEventListener('click', fn, {passive:true});
  el.addEventListener('touchend', function(e) {
    e.preventDefault();
    fn();
  }, {passive:false});
}

chipsEl.innerHTML = cuisines.map(x => `<span class="chip">${x.name}</span>`).join('');
drawWheel();
bindTap(spinBtn, doSpin);
bindTap(copyBtn, copyResult);
bindTap(canvas, doSpin);
</script>
</body>
</html>
