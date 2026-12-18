<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>EV3 BIOGLOW Studio [V.1] — Offline Block & Python Simulator</title>
  <meta name="description" content="Free offline EV3 block and Python coding simulator for the 2026-2027 FIRST LEGO League BIOGLOW Robot Game with direct Chromebook USB EV3 sync." />
  <style>
    :root {
      --bg: #071318;
      --panel: #0c1f27;
      --border: #17414f;
      --teal: #14b8a6;
      --cyan: #22d3ee;
      --text: #e6f4f1;
      --muted: #8ab4b8;
      --danger: #ef4444;
      --success: #10b981;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); display: flex; flex-direction: column; height: 100vh; overflow: hidden; }
    header { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 8px; padding: 8px 14px; background: #091920; border-bottom: 1px solid var(--border); }
    .brand { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 16px; color: var(--cyan); }
    .badge { background: rgba(20,184,166,0.2); border: 1px solid var(--teal); color: var(--teal); padding: 2px 7px; border-radius: 999px; font-size: 11px; }
    .toolbar { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
    button, select, input { background: #102a35; color: var(--text); border: 1px solid var(--border); border-radius: 6px; padding: 5px 10px; font-size: 12px; cursor: pointer; }
    button:hover { border-color: var(--teal); }
    .btn-run { background: #059669; border-color: #10b981; font-weight: 700; }
    .btn-stop { background: #b91c1c; border-color: #ef4444; font-weight: 700; }
    .btn-accent { background: #0d9488; border-color: #2dd4bf; font-weight: 600; }
    main { display: grid; grid-template-columns: 270px 300px 1fr; gap: 8px; padding: 8px; flex: 1; min-height: 0; }
    @media (max-width: 980px) { main { grid-template-columns: 1fr; overflow-y: auto; } body { height: auto; overflow: auto; } }
    .col { background: var(--panel); border: 1px solid var(--border); border-radius: 10px; display: flex; flex-direction: column; min-height: 0; overflow: hidden; }
    .col-head { padding: 8px 10px; font-weight: 700; font-size: 13px; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; background: rgba(0,0,0,0.2); }
    .palette { display: flex; flex-wrap: wrap; gap: 4px; padding: 8px; border-bottom: 1px solid var(--border); }
    .palette button { font-size: 11px; padding: 4px 7px; background: #133542; }
    .stack { flex: 1; overflow-y: auto; padding: 8px; display: flex; flex-direction: column; gap: 6px; }
    .block { background: #123846; border-left: 4px solid var(--teal); padding: 6px 8px; border-radius: 6px; display: flex; align-items: center; justify-content: space-between; gap: 4px; font-size: 12px; }
    .block input, .block select { width: 64px; padding: 2px 4px; font-size: 12px; background: #08181f; }
    textarea { flex: 1; background: #061015; color: #5eead4; border: none; padding: 10px; font-family: monospace; font-size: 12px; resize: none; outline: none; }
    .console { height: 110px; background: #040b0e; border-top: 1px solid var(--border); padding: 6px 10px; font-family: monospace; font-size: 11px; overflow-y: auto; color: #a7f3d0; }
    .board-bar { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 6px; padding: 6px 10px; border-bottom: 1px solid var(--border); font-size: 12px; }
    .canvas-wrap { flex: 1; display: flex; align-items: center; justify-content: center; padding: 8px; position: relative; min-height: 320px; }
    canvas { max-width: 100%; max-height: 100%; border-radius: 6px; box-shadow: 0 10px 25px rgba(0,0,0,0.6); cursor: crosshair; }
    footer { padding: 4px 12px; font-size: 11px; color: var(--muted); border-top: 1px solid var(--border); display: flex; justify-content: space-between; background: #091920; }
    dialog { background: var(--panel); color: var(--text); border: 1px solid var(--teal); border-radius: 10px; max-width: 560px; width: 92%; padding: 16px; }
    dialog::backdrop { background: rgba(0,0,0,0.7); }
    pre { background: #050d11; padding: 10px; border-radius: 6px; overflow-x: auto; font-size: 11px; color: #67e8f9; }
  </style>
</head>
<body>
  <header>
    <div class="brand">🤖 EV3 BIOGLOW Studio <span class="badge">V.1</span></div>
    <div class="toolbar">
      <button class="btn-run" onclick="runProgram()">▶ Run</button>
      <button class="btn-stop" onclick="stopProgram()">⏹ Stop</button>
      <button onclick="resetRobot(true)">🎯 Reset to Home</button>
      <label style="display:flex;align-items:center;gap:4px;font-size:12px;">
        📷 Robot Photo <input type="file" accept="image/*" style="width:155px;padding:2px;" onchange="loadRobotPhoto(event)" />
      </label>
      <select id="connMode">
        <option value="serial">🔌 Direct USB Cable (Chromebook)</option>
        <option value="ws">🌐 Network IP (WebSocket)</option>
      </select>
      <button class="btn-accent" id="connBtn" onclick="connectEV3()">Connect EV3</button>
      <button onclick="document.getElementById('scriptModal').showModal()">📜 EV3 USB Script</button>
    </div>
  </header>

  <main>
    <section class="col">
      <div class="col-head"><span>Studio Blocks</span><button onclick="clearBlocks()">Clear</button></div>
      <div class="palette">
        <button onclick="addBlock('drive', 300)">+ Drive (mm)</button>
        <button onclick="addBlock('turn', 45)">+ Turn (deg)</button>
        <button onclick="addBlock('arm', 90)">+ Lift Arm (deg)</button>
        <button onclick="addBlock('wait', 1)">+ Wait (sec)</button>
        <button onclick="addBlock('beep', 440)">+ Beep</button>
      </div>
      <div class="stack" id="blockStack"></div>
    </section>

    <section class="col">
      <div class="col-head"><span>Live EV3 Python</span><span id="twinStatus" style="font-size:11px;color:#8ab4b8;">Twin Sync: Standby</span></div>
      <textarea id="pythonCode" spellcheck="false"></textarea>
      <div class="console" id="consoleLog">EV3 BIOGLOW Studio V.1 ready. Plug in USB cable and click Connect EV3!</div>
    </section>

    <section class="col">
      <div class="board-bar">
        <div>
          <button onclick="setHome('left')" id="btnLeftHome" style="border-color:#ef4444;">🔴 Left Home</button>
          <button onclick="setHome('right')" id="btnRightHome" style="border-color:#3b82f6;">🔵 Right Home</button>
          <button onclick="toggleTimer()" id="timerBtn">⏱️ 02:30 Timer: OFF</button>
        </div>
        <div>
          <span>Speed:</span>
          <select id="simSpeed">
            <option value="0.5">0.5x Slow</option>
            <option value="1" selected>1x Normal</option>
            <option value="2">2x Fast</option>
          </select>
          <span style="margin-left:8px;font-weight:700;color:#2dd4bf;">Score: <span id="scoreDisplay">50</span> pts</span>
        </div>
      </div>
      <div class="canvas-wrap">
        <canvas id="board" width="880" height="440"></canvas>
      </div>
    </section>
  </main>

  <footer>
    <span>V.1 • ✨ Co-Built with Google AI • Fan-made educational tool (not affiliated with LEGO or FIRST)</span>
    <span>Tip: Drag a dotted path from Home to auto-write code &amp; drive!</span>
  </footer>

  <dialog id="scriptModal">
    <h3 style="margin-top:0;color:#2dd4bf;">🔌 Direct Chromebook USB Script (ev3_usb_serial.py)</h3>
    <p style="font-size:12px;">On your EV3 (running <b>ev3dev</b>), run <code>sudo modprobe g_serial</code> then <code>python3 ev3_usb_serial.py</code>, then click <b>Connect EV3</b> in Chrome:</p>
    <pre id="bridgeCode">#!/usr/bin/env python3
from ev3dev2.motor import MediumMotor, OUTPUT_A, OUTPUT_B, OUTPUT_C, MoveTank

tank = MoveTank(OUTPUT_B, OUTPUT_C)
arm = MediumMotor(OUTPUT_A)

with open('/dev/ttyGS0', 'r+', buffering=1) as port:
    port.write("EV3 Direct USB Connected!\n")
    for line in port:
        cmd = line.strip()
        if cmd == "###STOP###":
            tank.off(); arm.off()
        elif cmd.startswith("DRIVE:"):
            mm = float(cmd.split(":")[1])
            tank.on_for_rotations(35, 35, mm / 176.0)
        elif cmd.startswith("TURN:"):
            deg = float(cmd.split(":")[1])
            tank.on_for_degrees(25, -25, deg * 2.1)
        elif cmd.startswith("ARM:"):
            deg = float(cmd.split(":")[1])
            arm.on_for_degrees(40, deg)</pre>
    <div style="display:flex;justify-content:flex-end;gap:8px;margin-top:10px;">
      <button onclick="navigator.clipboard.writeText(document.getElementById('bridgeCode').innerText);log('Copied USB Serial script!')">📋 Copy Script</button>
      <button onclick="document.getElementById('scriptModal').close()">Close</button>
    </div>
  </dialog>

  <script>
    const canvas = document.getElementById('board');
    const ctx = canvas.getContext('2d');
    let activeHome = 'left';
    let redChips = 6;
    let running = false;
    let ws = null;
    let serialWriter = null;
    let robotImg = null;
    let timerActive = false, timeLeft = 150, timerInterval = null;
    let dragPoints = [];
    let isDragging = false;
    let draggedMission = null;

    const robot = { x: 115, y: 365, angle: -45, w: 34, h: 40, armAngle: 0 };

    const missions = [
      { id: 'M01', name: 'Drone Survey', x: 120, y: 175, pts: 30, color: '#eab308', done: false },
      { id: 'M02', name: 'Exploding Seeds', x: 205, y: 80, pts: 20, color: '#84cc16', done: false },
      { id: 'M03', name: 'Flip the Rock', x: 300, y: 80, pts: 30, color: '#94a3b8', done: false },
      { id: 'M04', name: 'Lucky Leaves', x: 265, y: 165, pts: 30, color: '#22c55e', done: false },
      { id: 'M05', name: 'Reaching Roots', x: 340, y: 210, pts: 20, color: '#a16207', done: false },
      { id: 'M06', name: 'Leafcutter Frenzy', x: 255, y: 275, pts: 20, color: '#ea580c', done: false },
      { id: 'M07', name: 'Humongous Fungus', x: 350, y: 315, pts: 20, color: '#06b6d4', done: false },
      { id: 'M08', name: 'Tangled Vine', x: 445, y: 195, pts: 30, color: '#16a34a', done: false },
      { id: 'M09', name: 'Research Platform', x: 465, y: 290, pts: 30, color: '#facc15', done: false },
      { id: 'M10', name: 'Microhabitats', x: 575, y: 85, pts: 20, color: '#38bdf8', done: false },
      { id: 'M11', name: 'Window to Past', x: 665, y: 85, pts: 20, color: '#b45309', done: false },
      { id: 'M12', name: 'Forest Elder', x: 765, y: 105, pts: 30, color: '#15803d', done: false },
      { id: 'M13', name: 'Mine: Keystone', x: 745, y: 185, pts: 30, color: '#a855f7', done: false, movable: true },
      { id: 'M14', name: 'Farm: Seeds', x: 745, y: 245, pts: 40, color: '#4ade80', done: false, movable: true },
      { id: 'M15', name: 'City: Architecture', x: 745, y: 305, pts: 40, color: '#2dd4bf', done: false, movable: true }
    ];

    let blocks = [
      { type: 'drive', val: 280 },
      { type: 'turn', val: 45 },
      { type: 'arm', val: 90 }
    ];

    function log(msg) {
      const el = document.getElementById('consoleLog');
      el.innerHTML += `<div>&gt; ${msg}</div>`;
      el.scrollTop = el.scrollHeight;
    }

    function isInsideHome(x, y) {
      const halfW = robot.w / 2, halfH = robot.h / 2;
      const corners = [
        [x - halfW, y - halfH], [x + halfW, y - halfH],
        [x - halfW, y + halfH], [x + halfW, y + halfH], [x, y]
      ];
      return corners.every(([cx, cy]) => {
        const dLeft = Math.hypot(cx - 55, cy - 415);
        const dRight = Math.hypot(cx - 825, cy - 415);
        return (dLeft <= 125 && cx >= 55 && cy <= 415) || (dRight <= 125 && cx <= 825 && cy <= 415);
      });
    }

    function updateScore() {
      const mPts = missions.reduce((s, m) => s + (m.done ? m.pts : 0), 0);
      const chipBonus = [0, 10, 15, 25, 35, 50, 50][redChips] || 0;
      document.getElementById('scoreDisplay').innerText = mPts + chipBonus;
    }

    function applyTouchPenalty(reason) {
      if (redChips > 0) redChips--;
      updateScore();
      log(`✋ TOUCH PENALTY (${reason})! -1 Red Chip (${redChips}/6 left)`);
      sendToEV3('###STOP###');
      running = false;
      snapToHome();
    }

    function snapToHome() {
      if (activeHome === 'left') { robot.x = 115; robot.y = 365; robot.angle = -45; }
      else { robot.x = 765; robot.y = 365; robot.angle = -135; }
    }

    function setHome(side) {
      activeHome = side;
      snapToHome();
      log(`Switched to ${side.toUpperCase()} Home.`);
    }

    function resetRobot(checkPenalty) {
      if (checkPenalty && !isInsideHome(robot.x, robot.y)) {
        applyTouchPenalty('Robot outside Home');
      } else {
        running = false;
        sendToEV3('###STOP###');
        snapToHome();
        log('Robot parked inside Home (No penalty).');
      }
    }

    function renderBlocks() {
      const stack = document.getElementById('blockStack');
      stack.innerHTML = '';
      blocks.forEach((b, i) => {
        const div = document.createElement('div');
        div.className = 'block';
        const labels = { drive: 'Drive Straight (mm)', turn: 'Turn (deg)', arm: 'Lift Arm (deg)', wait: 'Wait (sec)', beep: 'Beep (Hz)' };
        div.innerHTML = `<span>${labels[b.type]}</span>
          <div><input type="number" value="${b.val}" onchange="blocks[${i}].val=Number(this.value);syncPython()" />
          <button onclick="blocks.splice(${i},1);renderBlocks();syncPython()">✕</button></div>`;
        stack.appendChild(div);
      });
      syncPython();
    }

    function addBlock(type, val) { blocks.push({ type, val }); renderBlocks(); }
    function clearBlocks() { blocks = []; renderBlocks(); }

    function syncPython() {
      const lines = [
        '# EV3 BIOGLOW Studio [V.1]',
        'from ev3dev2.motor import MoveTank, MediumMotor, OUTPUT_A, OUTPUT_B, OUTPUT_C',
        'from ev3dev2.sound import Sound',
        'import time',
        '',
        'tank = MoveTank(OUTPUT_B, OUTPUT_C)',
        'arm = MediumMotor(OUTPUT_A)',
        ''
      ];
      blocks.forEach(b => {
        if (b.type === 'drive') lines.push(`tank.on_for_rotations(35, 35, ${b.val} / 176.0)`);
        if (b.type === 'turn') lines.push(`tank.on_for_degrees(25, -25, ${b.val} * 2.1)`);
        if (b.type === 'arm') lines.push(`arm.on_for_degrees(40, ${b.val})`);
        if (b.type === 'wait') lines.push(`time.sleep(${b.val})`);
        if (b.type === 'beep') lines.push(`Sound().tone(${b.val}, 200)`);
      });
      document.getElementById('pythonCode').value = lines.join('\n');
    }

    async function sendToEV3(cmd) {
      if (serialWriter) {
        await serialWriter.write(new TextEncoder().encode(cmd + '\n'));
      }
      if (ws && ws.readyState === WebSocket.OPEN) {
        ws.send(cmd);
      }
    }

    async function connectEV3() {
      const mode = document.getElementById('connMode').value;
      if (mode === 'serial') {
        if (!('serial' in navigator)) {
          log('Direct USB Serial requires Chrome on Chromebook/PC.');
          return;
        }
        try {
          const port = await navigator.serial.requestPort();
          await port.open({ baudRate: 115200 });
          serialWriter = port.writable.getWriter();
          document.getElementById('connBtn').innerText = '✅ USB Connected';
          document.getElementById('twinStatus').innerText = 'USB Twin Sync: LIVE';
          document.getElementById('twinStatus').style.color = '#10b981';
          log('Connected directly to EV3 over USB Cable! Live Twin Sync active.');
        } catch (err) {
          log('USB selection canceled or busy: ' + err.message);
        }
      } else {
        const ip = prompt('Enter EV3 Network IP address:', '10.42.0.3');
        if (!ip) return;
        ws = new WebSocket(`ws://${ip}:8765`);
        ws.onopen = () => {
          document.getElementById('connBtn').innerText = '✅ EV3 Connected';
          document.getElementById('twinStatus').innerText = 'Twin Sync: LIVE';
          document.getElementById('twinStatus').style.color = '#10b981';
          log(`Connected to EV3 at ${ip}!`);
        };
      }
    }

    function loadRobotPhoto(e) {
      const file = e.target.files[0];
      if (!file) return;
      const img = new Image();
      img.onload = () => { robotImg = img; log('Custom robot photo loaded onto board!'); };
      img.src = URL.createObjectURL(file);
    }

    function toggleTimer() {
      timerActive = !timerActive;
      timeLeft = 150;
      clearInterval(timerInterval);
      document.getElementById('timerBtn').innerText = timerActive ? '⏱️ 02:30 READY' : '⏱️ 02:30 Timer: OFF';
    }

    function startTimerIfEnabled() {
      if (!timerActive || timerInterval) return;
      timerInterval = setInterval(() => {
        timeLeft--;
        const m = String(Math.floor(timeLeft / 60)).padStart(2, '0');
        const s = String(timeLeft % 60).padStart(2, '0');
        document.getElementById('timerBtn').innerText = `⏱️ ${m}:${s}`;
        if (timeLeft <= 0) {
          clearInterval(timerInterval); timerInterval = null;
          stopProgram();
          log(`⏰ 02:30 Time Up! Final Score: ${document.getElementById('scoreDisplay').innerText} pts. Resetting board...`);
          missions.forEach(m => m.done = false);
          redChips = 6; snapToHome(); updateScore();
          document.getElementById('timerBtn').innerText = '⏱️ 02:30 READY';
        }
      }, 1000);
    }

    async function runProgram() {
      if (running) return;
      running = true;
      startTimerIfEnabled();
      log('Running program...');
      const speedMult = Number(document.getElementById('simSpeed').value);

      for (const b of blocks) {
        if (!running) break;
        if (b.type === 'drive') {
          sendToEV3(`DRIVE:${b.val}`);
          const px = b.val * 0.38;
          const steps = Math.max(10, Math.abs(Math.round(px / (2.2 * speedMult))));
          const dx = Math.cos(robot.angle * Math.PI / 180) * (px / steps);
          const dy = Math.sin(robot.angle * Math.PI / 180) * (px / steps);
          for (let s = 0; s < steps && running; s++) {
            robot.x = Math.max(72, Math.min(808, robot.x + dx));
            robot.y = Math.max(42, Math.min(398, robot.y + dy));
            checkMissions();
            await new Promise(r => setTimeout(r, 16));
          }
        } else if (b.type === 'turn') {
          sendToEV3(`TURN:${b.val}`);
          const steps = Math.max(8, Math.abs(Math.round(b.val / (3 * speedMult))));
          for (let s = 0; s < steps && running; s++) {
            robot.angle += b.val / steps;
            await new Promise(r => setTimeout(r, 16));
          }
        } else if (b.type === 'arm') {
          sendToEV3(`ARM:${b.val}`);
          robot.armAngle = b.val;
          checkMissions();
          await new Promise(r => setTimeout(r, 300 / speedMult));
          robot.armAngle = 0;
        } else if (b.type === 'wait') {
          await new Promise(r => setTimeout(r, (b.val * 1000) / speedMult));
        }
      }

      if (running) {
        running = false;
        sendToEV3('###STOP###');
        if (isInsideHome(robot.x, robot.y)) {
          log('🏠 Returned completely inside Home! 0 Touch Penalties.');
        } else {
          applyTouchPenalty('Ended outside Home');
        }
      }
    }

    function stopProgram() {
      running = false;
      sendToEV3('###STOP###');
      log('Motors stopped.');
    }

    function checkMissions() {
      missions.forEach(m => {
        if (!m.done && Math.hypot(robot.x - m.x, robot.y - m.y) < 34) {
          m.done = true;
          updateScore();
          log(`✅ Scored ${m.id} ${m.name} (+${m.pts} pts)!`);
        }
      });
    }

    canvas.addEventListener('pointerdown', e => {
      const rect = canvas.getBoundingClientRect();
      const mx = (e.clientX - rect.left) * (canvas.width / rect.width);
      const my = (e.clientY - rect.top) * (canvas.height / rect.height);

      const hitMovable = missions.find(m => m.movable && Math.hypot(mx - m.x, my - m.y) < 22);
      if (hitMovable) { draggedMission = hitMovable; return; }

      if (Math.hypot(mx - robot.x, my - robot.y) < 30) {
        if (!isInsideHome(robot.x, robot.y)) {
          applyTouchPenalty('Touched robot outside Home');
          return;
        }
        isDragging = true;
        dragPoints = [{ x: robot.x, y: robot.y }];
      }
    });

    canvas.addEventListener('pointermove', e => {
      const rect = canvas.getBoundingClientRect();
      const mx = (e.clientX - rect.left) * (canvas.width / rect.width);
      const my = (e.clientY - rect.top) * (canvas.height / rect.height);
      if (draggedMission) { draggedMission.x = mx; draggedMission.y = my; return; }
      if (!isDragging) return;
      const last = dragPoints[dragPoints.length - 1];
      if (Math.hypot(mx - last.x, my - last.y) > 35) dragPoints.push({ x: mx, y: my });
    });

    canvas.addEventListener('pointerup', () => {
      if (draggedMission) { log(`Moved ${draggedMission.name}.`); draggedMission = null; return; }
      if (!isDragging) return;
      isDragging = false;
      if (dragPoints.length > 1) {
        blocks = [];
        let curAngle = robot.angle;
        for (let i = 1; i < dragPoints.length; i++) {
          const dx = dragPoints[i].x - dragPoints[i - 1].x;
          const dy = dragPoints[i].y - dragPoints[i - 1].y;
          const targetAngle = Math.atan2(dy, dx) * 180 / Math.PI;
          let turn = Math.round(((targetAngle - curAngle + 540) % 360) - 180);
          const distMm = Math.round(Math.hypot(dx, dy) / 0.38);
          if (Math.abs(turn) > 3) blocks.push({ type: 'turn', val: turn });
          if (distMm > 10) blocks.push({ type: 'drive', val: distMm });
          curAngle = targetAngle;
        }
        renderBlocks();
        dragPoints = [];
        runProgram();
      }
    });

    function drawBoard() {
      ctx.fillStyle = '#111317';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.fillStyle = '#172536';
      ctx.fillRect(55, 25, 770, 390);

      ctx.fillStyle = '#0f3d4c';
      ctx.beginPath(); ctx.ellipse(440, 220, 310, 145, 0, 0, Math.PI * 2); ctx.fill();

      ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 10;
      ctx.beginPath(); ctx.moveTo(180, 330); ctx.lineTo(700, 330); ctx.moveTo(440, 330); ctx.lineTo(440, 115); ctx.stroke();
      ctx.strokeStyle = '#090d16'; ctx.lineWidth = 5;
      ctx.beginPath(); ctx.moveTo(180, 330); ctx.lineTo(700, 330); ctx.moveTo(440, 330); ctx.lineTo(440, 115); ctx.stroke();

      ctx.fillStyle = '#ffffff';
      ctx.beginPath(); ctx.moveTo(55, 415); ctx.arc(55, 415, 125, -Math.PI / 2, 0); ctx.closePath(); ctx.fill();
      ctx.strokeStyle = '#ef4444'; ctx.lineWidth = 5;
      ctx.beginPath(); ctx.arc(55, 415, 125, -Math.PI / 2, 0); ctx.stroke();
      ctx.fillStyle = '#1e293b'; ctx.font = 'bold 10px sans-serif'; ctx.fillText('LEFT HOME', 68, 404);

      ctx.fillStyle = '#ffffff';
      ctx.beginPath(); ctx.moveTo(825, 415); ctx.arc(825, 415, 125, Math.PI, Math.PI * 1.5); ctx.closePath(); ctx.fill();
      ctx.strokeStyle = '#3b82f6'; ctx.lineWidth = 5;
      ctx.beginPath(); ctx.arc(825, 415, 125, Math.PI, Math.PI * 1.5); ctx.stroke();
      ctx.fillStyle = '#1e293b'; ctx.fillText('RIGHT HOME', 745, 404);

      for (let i = 0; i < redChips; i++) {
        const cx = 18 + (i % 2) * 18;
        const cy = 365 + Math.floor(i / 2) * 18;
        ctx.fillStyle = '#ef4444';
        ctx.beginPath(); ctx.arc(cx, cy, 7, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = '#fca5a5'; ctx.lineWidth = 1.5; ctx.stroke();
      }
      ctx.fillStyle = '#fca5a5'; ctx.font = 'bold 9px sans-serif';
      ctx.fillText(`+${[0,10,15,25,35,50,50][redChips]} PTS`, 6, 350);

      missions.forEach(m => {
        ctx.save();
        ctx.translate(m.x, m.y);
        ctx.fillStyle = 'rgba(0,0,0,0.4)'; ctx.fillRect(-15, -11, 34, 26);
        ctx.fillStyle = m.done ? '#10b981' : m.color;
        ctx.fillRect(-17, -13, 34, 26);
        ctx.fillStyle = 'rgba(255,255,255,0.35)';
        [-10, 0, 10].forEach(sx => [-6, 6].forEach(sy => {
          ctx.beginPath(); ctx.arc(sx, sy, 2.5, 0, Math.PI * 2); ctx.fill();
        }));
        ctx.fillStyle = '#ffffff'; ctx.font = 'bold 9px sans-serif';
        ctx.fillText(m.id, -12, -16);
        ctx.restore();
      });

      if (isDragging && dragPoints.length > 1) {
        ctx.strokeStyle = '#22d3ee'; ctx.lineWidth = 3; ctx.setLineDash([6, 6]);
        ctx.beginPath(); ctx.moveTo(dragPoints[0].x, dragPoints[0].y);
        dragPoints.forEach(p => ctx.lineTo(p.x, p.y));
        ctx.stroke(); ctx.setLineDash([]);
      }

      ctx.save();
      ctx.translate(robot.x, robot.y);
      ctx.rotate(robot.angle * Math.PI / 180);
      if (robotImg) {
        ctx.drawImage(robotImg, -robot.w / 2, -robot.h / 2, robot.w, robot.h);
      } else {
        ctx.fillStyle = '#1e293b';
        ctx.fillRect(-14, -21, 14, 5); ctx.fillRect(-14, 16, 14, 5);
        ctx.fillStyle = '#f8fafc'; ctx.fillRect(-16, -15, 24, 30);
        ctx.fillStyle = '#334155'; ctx.fillRect(-12, -10, 10, 20);
        const ext = robot.armAngle ? 18 : 13;
        ctx.strokeStyle = '#ef4444'; ctx.lineWidth = 3;
        ctx.beginPath(); ctx.moveTo(8, -10); ctx.lineTo(8 + ext, -10); ctx.moveTo(8, 10); ctx.lineTo(8 + ext, 10); ctx.stroke();
        ctx.strokeStyle = '#0f172a'; ctx.lineWidth = 3;
        ctx.beginPath(); ctx.moveTo(8 + ext, -11); ctx.lineTo(8 + ext, 11); ctx.stroke();
      }
      ctx.restore();

      requestAnimationFrame(drawBoard);
    }

    renderBlocks();
    updateScore();
    drawBoard();
  </script>
</body>
</html>
