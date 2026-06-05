# Car-game
requires a esp-32, a phone/ipad and a joystick
/*
  ============================================================
  🚗 Top-Down Car Dodge Game
  ESP32 + Joystick → iPad via WiFi
  ============================================================
  Joystick VRx  → GPIO 34
  Joystick VRy  → GPIO 35
  Joystick SW   → GPIO 14  (restart)
  VCC → 3.3V, GND → GND

  On iPad: connect to WiFi "CarGame" (pass: race1234)
  Open Safari → http://192.168.4.1
  ============================================================
*/

#include <WiFi.h>
#include <WebServer.h>

const char* AP_SSID = "CarGame";
const char* AP_PASS = "race1234";

#define JOY_X  34
#define JOY_Y  35
#define JOY_SW 14

WebServer server(80);

// Game state sent to browser
struct GameState {
  float playerX;   // 0.0 to 1.0
  float playerY;   // 0.0 to 1.0
  int   score;
  bool  dead;
  bool  btnPressed;
} state;

void setup() {
  Serial.begin(115200);
  pinMode(JOY_SW, INPUT_PULLUP);

  state.playerX   = 0.5;
  state.playerY   = 0.8;
  state.score     = 0;
  state.dead      = false;
  state.btnPressed = false;

  WiFi.softAP(AP_SSID, AP_PASS);
  Serial.println("AP IP: " + WiFi.softAPIP().toString());

  server.on("/",      handleRoot);
  server.on("/state", handleState);
  server.begin();
}

void loop() {
  server.handleClient();

  int x = analogRead(JOY_X);
  int y = analogRead(JOY_Y);
  bool btn = (digitalRead(JOY_SW) == LOW);

  // Map joystick to 0.0-1.0
  state.playerX   = constrain(map(x, 0, 4095, 0, 1000) / 1000.0, 0.05, 0.95);
  state.playerY   = constrain(map(y, 0, 4095, 0, 1000) / 1000.0, 0.05, 0.95);
  state.btnPressed = btn;
}

void handleState() {
  String json = "{";
  json += "\"px\":" + String(state.playerX, 3) + ",";
  json += "\"py\":" + String(state.playerY, 3) + ",";
  json += "\"btn\":" + String(state.btnPressed ? "true" : "false");
  json += "}";
  server.send(200, "application/json", json);
}

void handleRoot() {
  String html = R"rawhtml(<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<title>Car Game</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { background: #0a0a0a; display: flex; flex-direction: column;
         align-items: center; justify-content: center;
         height: 100vh; overflow: hidden; font-family: monospace; }
  canvas { display: block; border: 2px solid #333; border-radius: 8px; }
  #ui { color: #fff; margin-top: 10px; font-size: 16px; letter-spacing: 2px; }
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="ui">SCORE: <span id="sc">0</span></div>
<script>
const canvas = document.getElementById('c');
const ctx    = canvas.getContext('2d');

// Canvas size — fill most of iPad screen
const W = Math.min(window.innerWidth  * 0.92, 500);
const H = Math.min(window.innerHeight * 0.80, 750);
canvas.width  = W;
canvas.height = H;

const LANES    = 3;
const LANE_W   = W / LANES;
const CAR_W    = LANE_W * 0.52;
const CAR_H    = CAR_W  * 1.8;
const ROAD_CLR = '#1a1a2e';
const LINE_CLR = '#ffffff22';

// Player
let player = { x: W/2, y: H*0.78, w: CAR_W, h: CAR_H };

// Enemies
let enemies  = [];
let score    = 0;
let dead     = false;
let speed    = 3;
let frame    = 0;
let lastBtn  = false;
let roadOff  = 0;

// Particle system for crash
let particles = [];

function laneCenter(l) { return LANE_W * l + LANE_W / 2; }

function spawnEnemy() {
  const lane = Math.floor(Math.random() * LANES);
  enemies.push({
    x: laneCenter(lane),
    y: -CAR_H,
    w: CAR_W,
    h: CAR_H,
    color: ['#e74c3c','#e67e22','#9b59b6','#1abc9c'][Math.floor(Math.random()*4)]
  });
}

function drawRoad() {
  ctx.fillStyle = ROAD_CLR;
  ctx.fillRect(0, 0, W, H);

  // Moving road lines
  roadOff = (roadOff + speed) % 60;
  ctx.strokeStyle = LINE_CLR;
  ctx.lineWidth   = 2;
  ctx.setLineDash([30, 30]);
  for (let l = 1; l < LANES; l++) {
    ctx.beginPath();
    ctx.moveTo(l * LANE_W, -60 + roadOff);
    ctx.lineTo(l * LANE_W, H + 60);
    ctx.stroke();
  }
  ctx.setLineDash([]);

  // Edge lines
  ctx.strokeStyle = '#ffffff55';
  ctx.lineWidth   = 3;
  ctx.beginPath(); ctx.moveTo(2, 0); ctx.lineTo(2, H); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(W-2, 0); ctx.lineTo(W-2, H); ctx.stroke();
}

function drawCar(x, y, w, h, color, isPlayer) {
  const r = 8;
  ctx.save();
  ctx.translate(x, y);

  // Body
  ctx.fillStyle = color;
  ctx.beginPath();
  ctx.roundRect(-w/2, -h/2, w, h, r);
  ctx.fill();

  // Windscreen
  ctx.fillStyle = isPlayer ? '#aef' : '#333';
  ctx.beginPath();
  ctx.roundRect(-w*0.3, -h*0.35, w*0.6, h*0.22, 4);
  ctx.fill();

  // Rear window
  ctx.fillStyle = isPlayer ? '#aef' : '#333';
  ctx.beginPath();
  ctx.roundRect(-w*0.3, h*0.15, w*0.6, h*0.18, 4);
  ctx.fill();

  // Wheels
  ctx.fillStyle = '#111';
  [[-w*0.48, -h*0.32],[w*0.48, -h*0.32],[-w*0.48, h*0.25],[w*0.48, h*0.25]].forEach(([wx,wy]) => {
    ctx.beginPath();
    ctx.ellipse(wx, wy, w*0.14, h*0.1, 0, 0, Math.PI*2);
    ctx.fill();
  });

  // Headlights/taillights
  if (isPlayer) {
    ctx.fillStyle = '#ff4444';
    [[-w*0.3, -h*0.48],[w*0.3, -h*0.48]].forEach(([lx,ly]) => {
      ctx.beginPath(); ctx.ellipse(lx, ly, 5, 4, 0, 0, Math.PI*2); ctx.fill();
    });
  } else {
    ctx.fillStyle = '#ffff88';
    [[-w*0.3, h*0.46],[w*0.3, h*0.46]].forEach(([lx,ly]) => {
      ctx.beginPath(); ctx.ellipse(lx, ly, 5, 4, 0, 0, Math.PI*2); ctx.fill();
    });
  }

  ctx.restore();
}

function spawnParticles(x, y) {
  for (let i = 0; i < 30; i++) {
    particles.push({
      x, y,
      vx: (Math.random()-0.5) * 8,
      vy: (Math.random()-0.5) * 8,
      life: 1.0,
      color: ['#e74c3c','#f39c12','#fff','#e67e22'][Math.floor(Math.random()*4)],
      size: Math.random()*8+2
    });
  }
}

function updateParticles() {
  particles = particles.filter(p => p.life > 0);
  particles.forEach(p => {
    p.x    += p.vx;
    p.y    += p.vy;
    p.life -= 0.03;
    p.vy   += 0.2;
  });
}

function drawParticles() {
  particles.forEach(p => {
    ctx.globalAlpha = p.life;
    ctx.fillStyle   = p.color;
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.size, 0, Math.PI*2);
    ctx.fill();
  });
  ctx.globalAlpha = 1;
}

function checkCollision(a, b) {
  return Math.abs(a.x - b.x) < (a.w + b.w)*0.38 &&
         Math.abs(a.y - b.y) < (a.h + b.h)*0.38;
}

function drawHUD() {
  // Score
  ctx.fillStyle = '#fff';
  ctx.font      = 'bold 20px monospace';
  ctx.fillText('SCORE ' + score, 12, 28);

  // Speed indicator
  const bars = Math.min(Math.floor((speed-3)/0.5), 8);
  ctx.fillStyle = '#ffffff33';
  ctx.fillRect(W-70, 10, 60, 14);
  ctx.fillStyle = speed < 5 ? '#2ecc71' : speed < 7 ? '#f39c12' : '#e74c3c';
  ctx.fillRect(W-70, 10, bars * 7.5, 14);
  ctx.fillStyle = '#fff';
  ctx.font = '10px monospace';
  ctx.fillText('SPD', W-68, 32);
}

function drawGameOver() {
  ctx.fillStyle = 'rgba(0,0,0,0.65)';
  ctx.fillRect(0, 0, W, H);

  ctx.fillStyle = '#e74c3c';
  ctx.font      = 'bold 42px monospace';
  ctx.textAlign = 'center';
  ctx.fillText('GAME OVER', W/2, H/2 - 40);

  ctx.fillStyle = '#fff';
  ctx.font      = '22px monospace';
  ctx.fillText('SCORE: ' + score, W/2, H/2 + 5);

  ctx.fillStyle = '#aaa';
  ctx.font      = '16px monospace';
  ctx.fillText('Press joystick to restart', W/2, H/2 + 45);
  ctx.textAlign = 'left';
}

function reset() {
  player    = { x: W/2, y: H*0.78, w: CAR_W, h: CAR_H };
  enemies   = [];
  particles = [];
  score     = 0;
  speed     = 3;
  frame     = 0;
  dead      = false;
}

// Poll ESP32 for joystick state
async function pollJoystick() {
  try {
    const r = await fetch('/state');
    const d = await r.json();

    if (!dead) {
      player.x = d.px * W;
      player.y = d.py * H;
    }

    if (d.btn && !lastBtn && dead) reset();
    lastBtn = d.btn;
  } catch(e) {}
  setTimeout(pollJoystick, 50);
}

function gameLoop() {
  requestAnimationFrame(gameLoop);
  drawRoad();

  if (!dead) {
    frame++;
    score = Math.floor(frame / 10);
    document.getElementById('sc').textContent = score;

    // Increase speed over time
    speed = 3 + Math.floor(frame / 300) * 0.5;

    // Spawn enemies
    if (frame % Math.max(60 - Math.floor(frame/100)*5, 25) === 0) spawnEnemy();

    // Move enemies
    enemies.forEach(e => e.y += speed);
    enemies = enemies.filter(e => e.y < H + CAR_H);

    // Collision
    enemies.forEach(e => {
      if (checkCollision(player, e)) {
        spawnParticles(player.x, player.y);
        dead = true;
      }
    });
  }

  // Draw enemies
  enemies.forEach(e => drawCar(e.x, e.y, e.w, e.h, e.color, false));

  // Draw player
  if (!dead) drawCar(player.x, player.y, player.w, player.h, '#3498db', true);

  updateParticles();
  drawParticles();
  drawHUD();
  if (dead) drawGameOver();
}

pollJoystick();
gameLoop();
</script>
</body>
</html>)rawhtml";

  server.send(200, "text/html", html);
}
