<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>🎤 Classroom Voice Monitor</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;700;900&family=Baloo+2:wght@700;800&display=swap" rel="stylesheet"/>
<style>
  :root {
    --sky: #e0f7fa;
    --green: #69d35c;
    --yellow: #ffd94a;
    --orange: #ff9a3c;
    --red: #ff4f6a;
    --cloud: #ffffff;
    --text: #2d3561;
  }

- { box-sizing: border-box; margin: 0; padding: 0; }

body {
font-family: ‘Nunito’, sans-serif;
background: var(–sky);
min-height: 100vh;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
overflow: hidden;
position: relative;
}

/* Floating clouds background */
.cloud {
position: absolute;
background: white;
border-radius: 50px;
opacity: 0.6;
animation: floatCloud linear infinite;
}
.cloud::before, .cloud::after {
content: ‘’;
position: absolute;
background: white;
border-radius: 50%;
}
.cloud:nth-child(1) { width: 120px; height: 40px; top: 10%; left: -150px; animation-duration: 22s; animation-delay: 0s; }
.cloud:nth-child(1)::before { width: 60px; height: 60px; top: -30px; left: 15px; }
.cloud:nth-child(1)::after { width: 40px; height: 40px; top: -20px; left: 55px; }
.cloud:nth-child(2) { width: 90px; height: 30px; top: 20%; left: -120px; animation-duration: 18s; animation-delay: 5s; }
.cloud:nth-child(2)::before { width: 45px; height: 45px; top: -22px; left: 12px; }
.cloud:nth-child(2)::after { width: 30px; height: 30px; top: -14px; left: 42px; }
.cloud:nth-child(3) { width: 140px; height: 45px; top: 70%; left: -180px; animation-duration: 26s; animation-delay: 2s; }
.cloud:nth-child(3)::before { width: 70px; height: 70px; top: -35px; left: 18px; }
.cloud:nth-child(3)::after { width: 50px; height: 50px; top: -25px; left: 65px; }

@keyframes floatCloud {
from { left: -200px; }
to { left: 110%; }
}

/* Stars in background */
.star {
position: absolute;
font-size: 1.4rem;
animation: twinkle 2s ease-in-out infinite alternate;
opacity: 0.3;
}
@keyframes twinkle {
from { opacity: 0.2; transform: scale(0.9); }
to { opacity: 0.7; transform: scale(1.1); }
}

/* Main card */
.card {
background: white;
border-radius: 36px;
padding: 36px 40px 32px;
width: min(520px, 92vw);
box-shadow: 0 12px 48px rgba(45,53,97,0.13), 0 2px 8px rgba(45,53,97,0.07);
display: flex;
flex-direction: column;
align-items: center;
gap: 22px;
position: relative;
z-index: 10;
}

h1 {
font-family: ‘Baloo 2’, cursive;
font-size: 2rem;
color: var(–text);
text-align: center;
line-height: 1.2;
}

/* Emoji face */
.emoji-face {
font-size: 6rem;
line-height: 1;
transition: transform 0.3s ease;
filter: drop-shadow(0 4px 10px rgba(0,0,0,0.12));
animation: bob 3s ease-in-out infinite;
}
@keyframes bob {
0%, 100% { transform: translateY(0); }
50% { transform: translateY(-8px); }
}
.emoji-face.alert-anim {
animation: shake 0.5s ease-in-out;
}
@keyframes shake {
0%, 100% { transform: translateX(0) rotate(0deg); }
20% { transform: translateX(-10px) rotate(-5deg); }
40% { transform: translateX(10px) rotate(5deg); }
60% { transform: translateX(-8px) rotate(-3deg); }
80% { transform: translateX(8px) rotate(3deg); }
}

/* Status message */
.status-msg {
font-family: ‘Baloo 2’, cursive;
font-size: 1.35rem;
font-weight: 700;
color: var(–text);
text-align: center;
min-height: 2.4rem;
transition: color 0.4s;
}

/* Meter bar */
.meter-wrap {
width: 100%;
background: #f0f0f0;
border-radius: 30px;
height: 36px;
overflow: hidden;
box-shadow: inset 0 2px 6px rgba(0,0,0,0.08);
position: relative;
}
.meter-fill {
height: 100%;
border-radius: 30px;
width: 0%;
transition: width 0.15s ease, background 0.3s ease;
position: relative;
overflow: hidden;
}
.meter-fill::after {
content: ‘’;
position: absolute;
top: 4px; left: 8px; right: 8px;
height: 10px;
background: rgba(255,255,255,0.35);
border-radius: 10px;
}
.meter-label {
position: absolute;
right: 12px;
top: 50%;
transform: translateY(-50%);
font-weight: 900;
font-size: 0.85rem;
color: rgba(45,53,97,0.5);
letter-spacing: 0.05em;
}

/* Level labels */
.level-labels {
display: flex;
width: 100%;
justify-content: space-between;
font-size: 0.78rem;
font-weight: 700;
color: #aaa;
padding: 0 4px;
}
.level-labels span { text-align: center; flex: 1; }

/* Alert overlay */
.alert-overlay {
position: fixed;
inset: 0;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
z-index: 100;
pointer-events: none;
opacity: 0;
transition: opacity 0.3s;
}
.alert-overlay.show {
pointer-events: all;
opacity: 1;
}
.alert-bg {
position: absolute;
inset: 0;
background: rgba(255, 79, 106, 0.18);
backdrop-filter: blur(4px);
animation: flashBg 0.5s ease-in-out;
}
@keyframes flashBg {
0%, 100% { opacity: 1; }
50% { opacity: 0.5; }
}
.alert-box {
position: relative;
background: white;
border-radius: 32px;
padding: 40px 48px;
text-align: center;
box-shadow: 0 16px 64px rgba(255,79,106,0.25);
border: 4px solid #ff4f6a;
animation: popIn 0.4s cubic-bezier(0.34,1.56,0.64,1);
max-width: 380px;
width: 88vw;
}
@keyframes popIn {
from { transform: scale(0.5); opacity: 0; }
to { transform: scale(1); opacity: 1; }
}
.alert-emoji { font-size: 4.5rem; display: block; margin-bottom: 12px; }
.alert-title {
font-family: ‘Baloo 2’, cursive;
font-size: 1.8rem;
color: #ff4f6a;
margin-bottom: 8px;
}
.alert-sub {
font-size: 1.05rem;
color: #666;
margin-bottom: 24px;
font-weight: 700;
}
.alert-btn {
background: linear-gradient(135deg, #69d35c, #3dba6f);
color: white;
border: none;
border-radius: 50px;
padding: 14px 36px;
font-family: ‘Baloo 2’, cursive;
font-size: 1.2rem;
font-weight: 700;
cursor: pointer;
box-shadow: 0 4px 16px rgba(105,211,92,0.4);
transition: transform 0.15s, box-shadow 0.15s;
pointer-events: all;
}
.alert-btn:hover { transform: scale(1.06); box-shadow: 0 6px 24px rgba(105,211,92,0.5); }
.alert-btn:active { transform: scale(0.97); }

/* Start/Stop button */
.start-btn {
background: linear-gradient(135deg, #4fc3f7, #0288d1);
color: white;
border: none;
border-radius: 50px;
padding: 16px 48px;
font-family: ‘Baloo 2’, cursive;
font-size: 1.3rem;
font-weight: 800;
cursor: pointer;
box-shadow: 0 6px 20px rgba(4,136,209,0.35);
transition: transform 0.15s, box-shadow 0.15s;
letter-spacing: 0.02em;
}
.start-btn:hover { transform: scale(1.05); box-shadow: 0 8px 28px rgba(4,136,209,0.45); }
.start-btn:active { transform: scale(0.97); }
.start-btn.stop {
background: linear-gradient(135deg, #ffb74d, #f57c00);
box-shadow: 0 6px 20px rgba(245,124,0,0.35);
}

/* Sensitivity control */
.sensitivity-wrap {
width: 100%;
display: flex;
flex-direction: column;
gap: 6px;
}
.sensitivity-wrap label {
font-size: 0.9rem;
font-weight: 700;
color: #888;
display: flex;
justify-content: space-between;
}
.sensitivity-wrap input[type=range] {
width: 100%;
accent-color: #4fc3f7;
cursor: pointer;
}

/* Permission note */
.note {
font-size: 0.8rem;
color: #bbb;
text-align: center;
}

/* Confetti pieces */
.confetti-piece {
position: fixed;
width: 12px; height: 12px;
border-radius: 3px;
top: -20px;
animation: confettiFall linear forwards;
z-index: 200;
pointer-events: none;
}
@keyframes confettiFall {
0% { transform: translateY(0) rotate(0deg); opacity: 1; }
80% { opacity: 1; }
100% { transform: translateY(110vh) rotate(720deg); opacity: 0; }
}

/* Mic pulse when active */
.mic-pulse {
display: inline-block;
width: 14px; height: 14px;
border-radius: 50%;
background: #69d35c;
margin-right: 8px;
vertical-align: middle;
animation: pulse 1.2s ease-in-out infinite;
}
.mic-pulse.off { background: #ccc; animation: none; }
@keyframes pulse {
0%, 100% { transform: scale(1); opacity: 1; }
50% { transform: scale(1.5); opacity: 0.6; }
}

/* Flash border on loud */
.card.loud-flash {
animation: borderFlash 0.4s ease-in-out;
}
@keyframes borderFlash {
0%, 100% { box-shadow: 0 12px 48px rgba(45,53,97,0.13); }
50% { box-shadow: 0 0 0 6px #ff4f6a44, 0 12px 48px rgba(255,79,106,0.3); }
}
</style>

</head>
<body>

<!-- Background decorations -->

<div class="cloud"></div>
<div class="cloud"></div>
<div class="cloud"></div>
<div class="star" style="top:8%;left:10%;animation-delay:0s">⭐</div>
<div class="star" style="top:15%;right:12%;animation-delay:0.6s">🌟</div>
<div class="star" style="bottom:12%;left:8%;animation-delay:1.2s">✨</div>
<div class="star" style="bottom:18%;right:9%;animation-delay:0.3s">⭐</div>

<div class="card" id="mainCard">
  <h1>🎤 Classroom Voice Monitor</h1>

  <div class="emoji-face" id="emojiFace">😊</div>

  <div class="status-msg" id="statusMsg">Press Start to begin!</div>

  <div class="meter-wrap">
    <div class="meter-fill" id="meterFill"></div>
    <span class="meter-label">VOICE LEVEL</span>
  </div>
  <div class="level-labels">
    <span>🤫 Quiet</span>
    <span>😊 Good</span>
    <span>😬 Loud</span>
    <span>🔴 TOO LOUD!</span>
  </div>

  <div class="sensitivity-wrap">
    <label>
      Sensitivity
      <span id="sensVal">Medium</span>
    </label>
    <input type="range" id="sensitivity" min="1" max="5" value="3" />
  </div>

<button class="start-btn" id="startBtn" onclick="toggleMonitor()">▶ Start Monitoring</button>

  <p class="note" id="noteText">Microphone access required</p>
</div>

<!-- Alert Overlay -->

<div class="alert-overlay" id="alertOverlay">
  <div class="alert-bg"></div>
  <div class="alert-box">
    <span class="alert-emoji" id="alertEmoji">🔊</span>
    <div class="alert-title" id="alertTitle">Too Loud!</div>
    <div class="alert-sub" id="alertSub">Let's use our inside voices 🤫</div>
    <button class="alert-btn" onclick="dismissAlert()">✅ Got it!</button>
  </div>
</div>

<script>
  let audioCtx, analyser, source, stream;
  let isMonitoring = false;
  let animFrame;
  let alertShowing = false;
  let cooldown = false;
  let alertTimeout;

  const ALERT_MESSAGES = [
    { emoji: "🤫", title: "Shhh!", sub: "Let's use our inside voices!" },
    { emoji: "🐭", title: "Mouse Voices!", sub: "Can you speak as quietly as a mouse?" },
    { emoji: "🌙", title: "Too Loud!", sub: "Whisper like it's nap time!" },
    { emoji: "🎙️", title: "Volume Down!", sub: "Let's turn it down a notch, friends!" },
    { emoji: "🦊", title: "Quiet Foxes!", sub: "Be sly and sneaky — speak softly!" },
  ];

  const sensitivityLabels = ["Very Low", "Low", "Medium", "High", "Very High"];
  const sensInput = document.getElementById('sensitivity');
  const sensVal = document.getElementById('sensVal');

  sensInput.addEventListener('input', () => {
    sensVal.textContent = sensitivityLabels[sensInput.value - 1];
  });

  function getThreshold() {
    // Map sensitivity 1-5 to threshold 220-80 (higher sensitivity = lower threshold)
    return 240 - (sensInput.value - 1) * 40;
  }

  async function toggleMonitor() {
    if (isMonitoring) {
      stopMonitor();
    } else {
      await startMonitor();
    }
  }

  async function startMonitor() {
    try {
      stream = await navigator.mediaDevices.getUserMedia({ audio: true });
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      analyser = audioCtx.createAnalyser();
      analyser.fftSize = 256;
      source = audioCtx.createMediaStreamSource(stream);
      source.connect(analyser);

      isMonitoring = true;
      document.getElementById('startBtn').textContent = '⏹ Stop Monitoring';
      document.getElementById('startBtn').classList.add('stop');
      document.getElementById('noteText').innerHTML = '<span class="mic-pulse"></span> Listening...';
      document.getElementById('statusMsg').textContent = "All good! Keep it up! 😊";

      loop();
    } catch(e) {
      document.getElementById('noteText').textContent = '⚠️ Microphone access denied. Please allow mic access.';
    }
  }

  function stopMonitor() {
    isMonitoring = false;
    cancelAnimationFrame(animFrame);
    if (stream) stream.getTracks().forEach(t => t.stop());
    if (audioCtx) audioCtx.close();

    document.getElementById('startBtn').textContent = '▶ Start Monitoring';
    document.getElementById('startBtn').classList.remove('stop');
    document.getElementById('noteText').innerHTML = 'Microphone access required';
    document.getElementById('meterFill').style.width = '0%';
    document.getElementById('meterFill').style.background = '#69d35c';
    document.getElementById('emojiFace').textContent = '😊';
    document.getElementById('statusMsg').textContent = 'Press Start to begin!';
    document.querySelector('.mic-pulse')?.classList.add('off');
  }

  function loop() {
    animFrame = requestAnimationFrame(loop);
    const data = new Uint8Array(analyser.frequencyBinCount);
    analyser.getByteFrequencyData(data);
    const avg = data.reduce((a, b) => a + b, 0) / data.length;

    updateMeter(avg);

    const threshold = getThreshold();
    if (avg > threshold && !alertShowing && !cooldown) {
      triggerAlert();
    }
  }

  function updateMeter(avg) {
    // avg typically 0-120 when speaking
    const pct = Math.min(100, (avg / 120) * 100);
    const fill = document.getElementById('meterFill');
    const face = document.getElementById('emojiFace');
    const msg = document.getElementById('statusMsg');

    fill.style.width = pct + '%';

    if (pct < 20) {
      fill.style.background = 'linear-gradient(90deg, #69d35c, #a8e063)';
      face.textContent = '😌';
      msg.textContent = 'Super quiet! 🌟';
      msg.style.color = '#2d7a2d';
    } else if (pct < 45) {
      fill.style.background = 'linear-gradient(90deg, #69d35c, #ffd94a)';
      face.textContent = '😊';
      msg.textContent = 'Perfect voice level! Keep it up!';
      msg.style.color = '#2d7a2d';
    } else if (pct < 65) {
      fill.style.background = 'linear-gradient(90deg, #ffd94a, #ff9a3c)';
      face.textContent = '😬';
      msg.textContent = 'Getting a little loud... 🤫';
      msg.style.color = '#c47a00';
    } else if (pct < 82) {
      fill.style.background = 'linear-gradient(90deg, #ff9a3c, #ff4f6a)';
      face.textContent = '😮';
      msg.textContent = 'Too loud! Shhhh! 🔊';
      msg.style.color = '#cc2244';
    } else {
      fill.style.background = 'linear-gradient(90deg, #ff4f6a, #c0392b)';
      face.textContent = '😱';
      msg.textContent = '🚨 Way too loud!';
      msg.style.color = '#cc2244';
    }
  }

  function triggerAlert() {
    alertShowing = true;
    cooldown = true;

    // Pick random message
    const msg = ALERT_MESSAGES[Math.floor(Math.random() * ALERT_MESSAGES.length)];
    document.getElementById('alertEmoji').textContent = msg.emoji;
    document.getElementById('alertTitle').textContent = msg.title;
    document.getElementById('alertSub').textContent = msg.sub;

    document.getElementById('alertOverlay').classList.add('show');

    // Shake emoji
    const face = document.getElementById('emojiFace');
    face.classList.add('alert-anim');
    setTimeout(() => face.classList.remove('alert-anim'), 500);

    // Flash card border
    const card = document.getElementById('mainCard');
    card.classList.add('loud-flash');
    setTimeout(() => card.classList.remove('loud-flash'), 400);

    // Play gentle alert sound
    playAlertSound();

    // Auto-dismiss after 6 seconds
    alertTimeout = setTimeout(() => dismissAlert(), 6000);
  }

  function dismissAlert() {
    clearTimeout(alertTimeout);
    document.getElementById('alertOverlay').classList.remove('show');
    alertShowing = false;

    // Cooldown before next alert (3 seconds)
    setTimeout(() => { cooldown = false; }, 3000);
  }

  function playAlertSound() {
    try {
      const ctx = new (window.AudioContext || window.webkitAudioContext)();

      // Friendly 3-note chime (C-E-G) — not scary at all
      const notes = [523.25, 659.25, 783.99]; // C5, E5, G5
      notes.forEach((freq, i) => {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain);
        gain.connect(ctx.destination);

        osc.type = 'sine';
        osc.frequency.setValueAtTime(freq, ctx.currentTime + i * 0.18);

        gain.gain.setValueAtTime(0, ctx.currentTime + i * 0.18);
        gain.gain.linearRampToValueAtTime(0.18, ctx.currentTime + i * 0.18 + 0.05);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + i * 0.18 + 0.5);

        osc.start(ctx.currentTime + i * 0.18);
        osc.stop(ctx.currentTime + i * 0.18 + 0.5);
      });

      setTimeout(() => ctx.close(), 1500);
    } catch(e) {}
  }
</script>

</body>
</html>
