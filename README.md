<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<style>
  html, body { margin: 0; padding: 0; background: #02030a; overflow: hidden; height: 100%; touch-action: manipulation; }
  canvas { display: block; margin: 0 auto; }
</style>
</head>
<body>
<canvas id="g"></canvas>
<script>
const canvas = document.getElementById('g');
const ctx = canvas.getContext('2d');

let stars = [];

function resize() {
  canvas.height = window.innerHeight;
  canvas.width = Math.min(window.innerWidth, canvas.height * 0.6);
  if (typeof initStars === 'function') initStars();
}
resize();
window.addEventListener('resize', resize);

// ---------- सेव डेटा ----------
let save = { diamonds: 0, owned: [0], selected: 0, best: 0 };
try {
  const s = JSON.parse(localStorage.getItem('jetSave'));
  if (s) save = Object.assign(save, s);
} catch (e) {}
function persist() {
  try { localStorage.setItem('jetSave', JSON.stringify(save)); } catch (e) {}
}

// ---------- जेट्स ----------
const JETS = [
  { name: 'Starter',   price: 0,   speed: 1.0,  shields: 0, body: '#eef2f7', body2: '#9fb0c3', accent: '#e4572e' },
  { name: 'Falcon',    price: 8,  speed: 1.2,  shields: 1, body: '#ffe08a', body2: '#d49a1f', accent: '#7a3e00' },
  { name: 'Viper',     price: 20,  speed: 1.4,  shields: 2, body: '#9be39f', body2: '#2f9e44', accent: '#0b3d1a' },
  { name: 'Phantom',   price: 45,  speed: 1.65, shields: 3, body: '#c9b6ff', body2: '#6741d9', accent: '#2b1a6b' },
  { name: 'Inferno',   price: 90, speed: 1.9,  shields: 5, body: '#ff9a8a', body2: '#c92a2a', accent: '#ffd43b' }
];

let jet, pillars, particles, diamonds, score, speed, gap, state, frame, runDiamonds, shieldsLeft, ghost, best;
best = save.best || 0;
let shopMsg = '';
let shopMsgT = 0;

function curJet() { return JETS[save.selected]; }

function reset() {
  jet = { x: canvas.width * 0.22, y: canvas.height / 2, vy: 0, size: 22 };
  pillars = [];
  particles = [];
  diamonds = [];
  score = 0;
  runDiamonds = 0;
  speed = 2 * curJet().speed;
  gap = canvas.height * 0.38;
  frame = 0;
  shieldsLeft = curJet().shields;
  ghost = 0;
  state = 'menu';
}
reset();

// बटन
const playBtn = { x: 0, y: 0, w: 180, h: 56 };
const shopBtn = { x: 0, y: 0, w: 180, h: 56 };
const backBtn = { x: 12, y: 12, w: 90, h: 40 };
let shopCards = [];

function startGame() {
  reset();
  state = 'play';
  jet.vy = -6.5;
}

function pointerPos(e) {
  const rect = canvas.getBoundingClientRect();
  const t = (e.touches && e.touches[0]) ? e.touches[0] : e;
  return {
    x: (t.clientX - rect.left) * (canvas.width / rect.width),
    y: (t.clientY - rect.top) * (canvas.height / rect.height)
  };
}
function inRect(pt, r) {
  return pt.x > r.x && pt.x < r.x + r.w && pt.y > r.y && pt.y < r.y + r.h;
}

function onPress(e) {
  const pt = pointerPos(e);
  if (state === 'menu') {
    if (inRect(pt, playBtn)) startGame();
    else if (inRect(pt, shopBtn)) { state = 'shop'; shopMsg = ''; }
    return;
  }
  if (state === 'shop') {
    if (inRect(pt, backBtn)) { state = 'menu'; return; }
    for (const c of shopCards) {
      if (inRect(pt, c)) { buyOrSelect(c.i); return; }
    }
    return;
  }
  if (state === 'over') {
    if (inRect(pt, playBtn)) startGame();
    else if (inRect(pt, shopBtn)) { reset(); state = 'shop'; shopMsg = ''; }
    return;
  }
  flap();
}

function buyOrSelect(i) {
  const j = JETS[i];
  if (save.owned.includes(i)) {
    save.selected = i;
    shopMsg = j.name + ' selected';
  } else if (save.diamonds >= j.price) {
    save.diamonds -= j.price;
    save.owned.push(i);
    save.selected = i;
    shopMsg = j.name + ' bought!';
  } else {
    shopMsg = 'Not enough diamonds';
  }
  shopMsgT = 120;
  persist();
}

function flap() {
  if (state !== 'play') return;
  jet.vy = -6.5;
}

canvas.addEventListener('touchstart', e => { e.preventDefault(); onPress(e); }, { passive: false });
canvas.addEventListener('mousedown', onPress);
window.addEventListener('keydown', e => {
  if (e.code === 'Space') {
    if (state === 'menu') startGame(); else flap();
  }
});

// ---------- पिलर्स और हीरे ----------
function addPillar() {
  const margin = 60;
  const topH = margin + Math.random() * (canvas.height - gap - margin * 2);
  const p = { x: canvas.width, w: 60, topH: topH, passed: false };
  pillars.push(p);
  // हीरा कोने पर: पिलर के ठीक बगल में, ऊपर या नीचे की दीवार से सटा हुआ
  if (Math.random() < 0.7) {
    const nearTop = Math.random() < 0.5;
    const dy = nearTop ? topH + gap * 0.28 : topH + gap * 0.72;
    diamonds.push({ x: p.x + p.w / 2, y: dy, r: 11, t: Math.random() * 6 });
  }
}

function emitFire() {
  const angle = Math.max(-0.5, Math.min(0.6, jet.vy * 0.06));
  const bx = jet.x - Math.cos(angle) * 22;
  const by = jet.y - Math.sin(angle) * 22;
  for (let i = 0; i < 3; i++) {
    particles.push({
      x: bx,
      y: by + (Math.random() - 0.5) * 6,
      vx: -(2 + Math.random() * 2) - speed * 0.5,
      vy: (Math.random() - 0.5) * 1.2,
      life: 1,
      r: 4 + Math.random() * 4,
      c: 0
    });
  }
}

function burst(x, y, n, kind) {
  for (let i = 0; i < n; i++) {
    const a = Math.random() * 6.28;
    const v = 1 + Math.random() * 3;
    particles.push({
      x: x, y: y, vx: Math.cos(a) * v, vy: Math.sin(a) * v,
      life: 1, r: 3 + Math.random() * 3, c: kind
    });
  }
}

function updateParticles() {
  for (const p of particles) {
    p.x += p.vx;
    p.y += p.vy;
    p.life -= 0.045;
    p.r *= 0.96;
  }
  particles = particles.filter(p => p.life > 0);
}

function update() {
  if (shopMsgT > 0) shopMsgT--;
  if (state === 'shop') return;
  if (state === 'menu') {
    jet.x = canvas.width / 2 - 40;
    jet.y = canvas.height * 0.36 + Math.sin(Date.now() / 300) * 8;
    emitFire();
    updateParticles();
    return;
  }
  if (state === 'over') { updateParticles(); return; }

  frame++;
  jet.vy = Math.min(jet.vy + 0.26, 7);
  jet.y += jet.vy;
  emitFire();
  updateParticles();
  if (ghost > 0) ghost--;

  if (frame % Math.floor(300 / (speed / 2)) === 0 || pillars.length === 0) addPillar();

  for (const p of pillars) {
    p.x -= speed;
    if (!p.passed && p.x + p.w < jet.x) {
      p.passed = true;
      score++;
      if (score % 2 === 0) {
        speed += 0.5;
        gap = Math.max(canvas.height * 0.17, gap - 10);
      }
    }
    const hitX = jet.x + jet.size > p.x && jet.x - jet.size < p.x + p.w;
    const hitY = jet.y - jet.size / 2 < p.topH || jet.y + jet.size / 2 > p.topH + gap;
    if (hitX && hitY && ghost === 0) {
      if (shieldsLeft > 0) {
        shieldsLeft--;
        ghost = Math.ceil((p.w + jet.size * 2 + 20) / speed);
        burst(jet.x, jet.y, 22, 2);
      } else {
        die();
      }
    }
  }
  pillars = pillars.filter(p => p.x + p.w > 0);

  for (const d of diamonds) {
    d.x -= speed;
    d.t += 0.1;
    const dx = d.x - jet.x, dy = d.y - jet.y;
    if (!d.got && Math.sqrt(dx * dx + dy * dy) < d.r + jet.size * 1.3) {
      d.got = true;
      runDiamonds++;
      save.diamonds++;
      persist();
      burst(d.x, d.y, 10, 1);
    }
  }
  diamonds = diamonds.filter(d => !d.got && d.x > -20);

  if (jet.y < 0 || jet.y > canvas.height) die();
}

function die() {
  state = 'over';
  if (score > best) { best = score; save.best = best; }
  persist();
  burst(jet.x, jet.y, 30, 0);
}

// ---------- ड्रॉइंग ----------
function initStars() {
  stars = [];
  for (let i = 0; i < 90; i++) {
    stars.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height,
      r: 0.5 + Math.random() * 1.8,
      v: 0.2 + Math.random() * 0.9,
      t: Math.random() * 6.28
    });
  }
}
initStars();

function drawSpace() {
  const sky = ctx.createLinearGradient(0, 0, 0, canvas.height);
  sky.addColorStop(0, '#02030a');
  sky.addColorStop(0.55, '#0a0f2e');
  sky.addColorStop(1, '#1a1040');
  ctx.fillStyle = sky;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  const n1 = ctx.createRadialGradient(canvas.width * 0.8, canvas.height * 0.25, 0, canvas.width * 0.8, canvas.height * 0.25, canvas.width * 0.7);
  n1.addColorStop(0, 'rgba(140,60,200,0.35)');
  n1.addColorStop(1, 'rgba(140,60,200,0)');
  ctx.fillStyle = n1;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  const n2 = ctx.createRadialGradient(canvas.width * 0.15, canvas.height * 0.75, 0, canvas.width * 0.15, canvas.height * 0.75, canvas.width * 0.8);
  n2.addColorStop(0, 'rgba(30,120,200,0.30)');
  n2.addColorStop(1, 'rgba(30,120,200,0)');
  ctx.fillStyle = n2;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  const px = canvas.width * 0.78, py = canvas.height * 0.18, pr = canvas.width * 0.09;
  const planet = ctx.createRadialGradient(px - pr * 0.4, py - pr * 0.4, pr * 0.1, px, py, pr);
  planet.addColorStop(0, '#f2c58b');
  planet.addColorStop(0.6, '#b8693a');
  planet.addColorStop(1, '#3b1a14');
  ctx.fillStyle = planet;
  ctx.beginPath();
  ctx.arc(px, py, pr, 0, Math.PI * 2);
  ctx.fill();
  ctx.strokeStyle = 'rgba(240,210,170,0.45)';
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.ellipse(px, py, pr * 1.7, pr * 0.4, -0.35, 0, Math.PI * 2);
  ctx.stroke();

  for (const s of stars) {
    if (state === 'play') s.x -= s.v * (speed / 2);
    else s.x -= s.v * 0.3;
    if (s.x < 0) { s.x = canvas.width; s.y = Math.random() * canvas.height; }
    s.t += 0.05;
    ctx.fillStyle = 'rgba(255,255,255,' + (0.55 + 0.45 * Math.sin(s.t)) + ')';
    ctx.beginPath();
    ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
    ctx.fill();
  }
}

function drawParticles() {
  for (const p of particles) {
    let col;
    if (p.c === 1) col = 'rgba(120,230,255,' + p.life + ')';
    else if (p.c === 2) col = 'rgba(100,180,255,' + p.life + ')';
    else col = 'rgba(255,' + Math.floor(200 * p.life) + ',40,' + (p.life * 0.9) + ')';
    ctx.fillStyle = col;
    ctx.beginPath();
    ctx.arc(p.x, p.y, Math.max(p.r, 0.5), 0, Math.PI * 2);
    ctx.fill();
  }
}

function drawJetShape(j, x, y, rot, flame) {
  ctx.save();
  ctx.translate(x, y);
  ctx.rotate(rot);

  ctx.fillStyle = '#7d8a99';
  ctx.beginPath();
  ctx.moveTo(-2, -4); ctx.lineTo(-16, -20); ctx.lineTo(-8, -20); ctx.lineTo(8, -4);
  ctx.closePath(); ctx.fill();

  ctx.fillStyle = '#9aa7b5';
  ctx.beginPath();
  ctx.moveTo(-14, 0); ctx.lineTo(-24, -10); ctx.lineTo(-18, -10); ctx.lineTo(-8, 0);
  ctx.closePath(); ctx.fill();
  ctx.beginPath();
  ctx.moveTo(-14, 0); ctx.lineTo(-24, 10); ctx.lineTo(-18, 10); ctx.lineTo(-8, 0);
  ctx.closePath(); ctx.fill();

  const body = ctx.createLinearGradient(0, -8, 0, 8);
  body.addColorStop(0, j.body);
  body.addColorStop(1, j.body2);
  ctx.fillStyle = body;
  ctx.beginPath();
  ctx.moveTo(30, 0);
  ctx.quadraticCurveTo(14, -9, -6, -8);
  ctx.lineTo(-20, -6); ctx.lineTo(-20, 6); ctx.lineTo(-6, 8);
  ctx.quadraticCurveTo(14, 9, 30, 0);
  ctx.closePath(); ctx.fill();

  ctx.fillStyle = j.body2;
  ctx.beginPath();
  ctx.moveTo(6, 4); ctx.lineTo(-12, 22); ctx.lineTo(-4, 22); ctx.lineTo(14, 4);
  ctx.closePath(); ctx.fill();

  ctx.fillStyle = '#3aa9e0';
  ctx.beginPath();
  ctx.ellipse(10, -3, 8, 3.5, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = 'rgba(255,255,255,0.6)';
  ctx.beginPath();
  ctx.ellipse(12, -4, 3, 1.2, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = j.accent;
  ctx.fillRect(-6, -1, 10, 2);

  if (flame) {
    const flicker = 6 + Math.random() * 8;
    const glow = ctx.createLinearGradient(-20, 0, -20 - flicker - 10, 0);
    glow.addColorStop(0, 'rgba(255,240,150,1)');
    glow.addColorStop(0.5, 'rgba(255,140,30,0.8)');
    glow.addColorStop(1, 'rgba(255,60,0,0)');
    ctx.fillStyle = glow;
    ctx.beginPath();
    ctx.moveTo(-20, -4); ctx.lineTo(-20 - flicker - 10, 0); ctx.lineTo(-20, 4);
    ctx.closePath(); ctx.fill();
  }
  ctx.restore();
}

function drawJet() {
  const rot = Math.max(-0.5, Math.min(0.6, jet.vy * 0.06));
  if (state === 'over') return;
  if (ghost > 0 && Math.floor(ghost / 4) % 2 === 0) ctx.globalAlpha = 0.35;
  drawJetShape(curJet(), jet.x, jet.y, rot, true);
  ctx.globalAlpha = 1;
  if (shieldsLeft > 0 && state !== 'shop') {
    ctx.strokeStyle = 'rgba(120,200,255,' + (0.5 + 0.3 * Math.sin(Date.now() / 150)) + ')';
    ctx.lineWidth = 2 + shieldsLeft * 0.4;
    ctx.beginPath();
    ctx.arc(jet.x, jet.y, 34, 0, Math.PI * 2);
    ctx.stroke();
  }
}

function drawPillars() {
  for (const p of pillars) {
    const g = ctx.createLinearGradient(p.x, 0, p.x + p.w, 0);
    g.addColorStop(0, '#2b8a64');
    g.addColorStop(0.5, '#4fd1a0');
    g.addColorStop(1, '#1f6b4d');
    ctx.fillStyle = g;
    ctx.fillRect(p.x, 0, p.w, p.topH);
    ctx.fillRect(p.x, p.topH + gap, p.w, canvas.height - p.topH - gap);
    ctx.fillStyle = '#7ef0c2';
    ctx.fillRect(p.x - 4, p.topH - 12, p.w + 8, 12);
    ctx.fillRect(p.x - 4, p.topH + gap, p.w + 8, 12);
  }
}

function diamondPath(x, y, r) {
  ctx.beginPath();
  ctx.moveTo(x, y - r);
  ctx.lineTo(x + r * 0.85, y);
  ctx.lineTo(x, y + r);
  ctx.lineTo(x - r * 0.85, y);
  ctx.closePath();
}

function drawDiamond(x, y, r, t) {
  const pulse = 1 + 0.12 * Math.sin(t);
  const rr = r * pulse;
  ctx.save();
  ctx.shadowColor = '#55e6ff';
  ctx.shadowBlur = 14;
  const g = ctx.createLinearGradient(x - rr, y - rr, x + rr, y + rr);
  g.addColorStop(0, '#d6fbff');
  g.addColorStop(1, '#19a8d8');
  ctx.fillStyle = g;
  diamondPath(x, y, rr);
  ctx.fill();
  ctx.restore();
  ctx.strokeStyle = 'rgba(255,255,255,0.8)';
  ctx.lineWidth = 1;
  diamondPath(x, y, rr);
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(x - rr * 0.85, y); ctx.lineTo(x + rr * 0.85, y);
  ctx.stroke();
}

function drawText(t, size, y, color, align, x) {
  ctx.fillStyle = color || '#fff';
  ctx.font = 'bold ' + size + 'px sans-serif';
  ctx.textAlign = align || 'center';
  ctx.fillText(t, x === undefined ? canvas.width / 2 : x, y);
}

function drawButton(b, label, color) {
  ctx.fillStyle = color;
  ctx.fillRect(b.x, b.y, b.w, b.h);
  ctx.strokeStyle = '#fff';
  ctx.lineWidth = 3;
  ctx.strokeRect(b.x, b.y, b.w, b.h);
  drawText(label, 26, b.y + b.h * 0.67);
}

function drawDiamondCounter() {
  drawDiamond(24, 30, 11, Date.now() / 200);
  drawText(String(save.diamonds), 26, 39, '#aef3ff', 'left', 42);
}

function drawShields() {
  const total = curJet().shields;
  if (!total) return;
  for (let i = 0; i < total; i++) {
    ctx.fillStyle = i < shieldsLeft ? '#6cc3ff' : 'rgba(255,255,255,0.15)';
    ctx.beginPath();
    ctx.arc(canvas.width - 20 - i * 22, 30, 8, 0, Math.PI * 2);
    ctx.fill();
  }
}

function drawShop() {
  drawText('SHOP', 34, 52);
  backBtn.x = 12; backBtn.y = 70;
  drawButton(backBtn, 'Back', '#444a66');
  drawDiamondCounter();
  shopCards = [];
  const top = 140;
  const ch = Math.min(88, (canvas.height - top - 70) / JETS.length - 8);
  for (let i = 0; i < JETS.length; i++) {
    const j = JETS[i];
    const c = { x: 14, y: top + i * (ch + 8), w: canvas.width - 28, h: ch, i: i };
    shopCards.push(c);
    const owned = save.owned.includes(i);
    const sel = save.selected === i;
    ctx.fillStyle = sel ? 'rgba(80,200,140,0.35)' : 'rgba(255,255,255,0.10)';
    ctx.fillRect(c.x, c.y, c.w, c.h);
    ctx.strokeStyle = sel ? '#6df0b0' : 'rgba(255,255,255,0.3)';
    ctx.lineWidth = 2;
    ctx.strokeRect(c.x, c.y, c.w, c.h);
    drawJetShape(j, c.x + 50, c.y + c.h / 2, 0, false);
    drawText(j.name, 20, c.y + 26, '#fff', 'left', c.x + 96);
    drawText('Speed x' + j.speed.toFixed(2) + '   Shields ' + j.shields, 14, c.y + 48, '#cfd8ff', 'left', c.x + 96);
    let label, col;
    if (sel) { label = 'SELECTED'; col = '#6df0b0'; }
    else if (owned) { label = 'TAP TO USE'; col = '#ffe08a'; }
    else { label = j.price + ' diamonds'; col = save.diamonds >= j.price ? '#aef3ff' : '#ff8a8a'; }
    drawText(label, 14, c.y + 70, col, 'left', c.x + 96);
  }
  if (shopMsgT > 0) drawText(shopMsg, 20, canvas.height - 30, '#ffe08a');
}

function draw() {
  drawSpace();
  if (state === 'shop') { drawShop(); return; }
  drawPillars();
  for (const d of diamonds) drawDiamond(d.x, d.y, d.r, d.t);
  drawParticles();
  drawJet();

  if (state === 'menu') {
    drawText('FIGHTER JET', 38, canvas.height * 0.22);
    playBtn.x = canvas.width / 2 - playBtn.w / 2;
    playBtn.y = canvas.height * 0.55;
    shopBtn.x = playBtn.x;
    shopBtn.y = playBtn.y + 72;
    drawButton(playBtn, 'PLAY', '#e4572e');
    drawButton(shopBtn, 'SHOP', '#2f7de1');
    if (best > 0) drawText('Best: ' + best, 20, shopBtn.y + 100);
    drawDiamondCounter();
    return;
  }

  drawDiamondCounter();
  drawShields();
  drawText(score, 40, 80);

  if (state === 'over') {
    ctx.fillStyle = 'rgba(0,0,0,0.45)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    drawText('Game Over', 36, canvas.height * 0.28);
    drawText('Score: ' + score + '   Best: ' + best, 22, canvas.height * 0.28 + 40);
    drawText('Diamonds this run: ' + runDiamonds, 20, canvas.height * 0.28 + 72, '#aef3ff');
    playBtn.x = canvas.width / 2 - playBtn.w / 2;
    playBtn.y = canvas.height * 0.55;
    shopBtn.x = playBtn.x;
    shopBtn.y = playBtn.y + 72;
    drawButton(playBtn, 'RETRY', '#e4572e');
    drawButton(shopBtn, 'SHOP', '#2f7de1');
  }
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
FIGHPER JET
