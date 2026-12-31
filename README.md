<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy New Year 2027, My Love | Sakan Rubendran</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: #120612;
      color: #fff5f8;
      min-height: 100vh;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
    }

    /* Hearts & Fireworks Canvas */
    canvas#sky {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
      pointer-events: none;
    }

    /* Intro Screen */
    #intro-screen {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, #4c0519 0%, #120612 75%);
      z-index: 10;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      transition: opacity 0.85s ease, visibility 0.85s ease;
    }

    #intro-screen.hidden {
      opacity: 0;
      visibility: hidden;
    }

    .heart-pulse {
      font-size: 3.4rem;
      animation: beat 1.2s infinite ease-in-out;
      margin-bottom: 10px;
    }

    .intro-title {
      font-size: 2.6rem;
      font-weight: 800;
      background: linear-gradient(90deg, #fda4af, #fde047, #f472b6);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 10px;
    }

    .intro-sub {
      color: #fbcfe8;
      font-size: 1.05rem;
      max-width: 420px;
      margin-bottom: 28px;
      line-height: 1.5;
    }

    .open-btn {
      padding: 15px 34px;
      font-size: 1.08rem;
      font-weight: 700;
      color: #2a0410;
      background: linear-gradient(135deg, #fda4af, #fb7185, #fde047);
      border: none;
      border-radius: 999px;
      cursor: pointer;
      box-shadow: 0 0 28px rgba(251, 113, 133, 0.55);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .open-btn:hover {
      transform: scale(1.06);
      box-shadow: 0 0 38px rgba(253, 224, 71, 0.65);
    }

    /* Romantic Card */
    .card {
      position: relative;
      z-index: 2;
      width: 92%;
      max-width: 560px;
      background: rgba(36, 9, 25, 0.82);
      backdrop-filter: blur(14px);
      border: 1px solid rgba(253, 164, 175, 0.4);
      border-radius: 26px;
      overflow: hidden;
      box-shadow: 0 24px 65px rgba(0, 0, 0, 0.7);
      text-align: center;
      transform: scale(0.92) translateY(16px);
      opacity: 0;
      transition: all 0.9s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .card.show {
      transform: scale(1) translateY(0);
      opacity: 1;
    }

    /* Slideshow */
    .slideshow {
      position: relative;
      width: 100%;
      height: 245px;
      overflow: hidden;
      background: #2a0410;
    }

    .slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      opacity: 0;
      transform: scale(1.08);
      transition: opacity 1.3s ease, transform 4.5s ease;
    }

    .slide.active {
      opacity: 1;
      transform: scale(1);
    }

    .slideshow-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(36, 9, 25, 0.95) 0%, rgba(36, 9, 25, 0.15) 65%, transparent 100%);
      display: flex;
      align-items: flex-end;
      justify-content: center;
      padding-bottom: 14px;
    }

    .badge {
      background: rgba(251, 113, 133, 0.22);
      border: 1px solid #fda4af;
      color: #ffe4e6;
      font-size: 0.78rem;
      font-weight: 600;
      padding: 5px 14px;
      border-radius: 20px;
      letter-spacing: 1.4px;
      text-transform: uppercase;
    }

    /* Letter Content */
    .content {
      padding: 22px 26px 26px;
    }

    h1 {
      font-size: 1.95rem;
      margin-bottom: 10px;
      background: linear-gradient(90deg, #ffe4e6, #fda4af, #fde047);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .note {
      font-size: 0.98rem;
      line-height: 1.7;
      color: #fce7f3;
      margin-bottom: 16px;
    }

    .promise {
      background: rgba(251, 113, 133, 0.12);
      border-left: 3px solid #fb7185;
      padding: 10px 14px;
      border-radius: 10px;
      font-size: 0.9rem;
      color: #fde68a;
      margin-bottom: 18px;
      text-align: left;
    }

    .music-bar {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: rgba(255, 255, 255, 0.08);
      padding: 8px 16px;
      border-radius: 30px;
      margin-bottom: 18px;
      font-size: 0.84rem;
      color: #fda4af;
    }

    .music-btn {
      background: #fb7185;
      color: #120612;
      border: none;
      border-radius: 50%;
      width: 28px;
      height: 28px;
      font-weight: bold;
      cursor: pointer;
    }

    /* Signature */
    .signature {
      border-top: 1px solid rgba(253, 164, 175, 0.2);
      padding-top: 14px;
    }

    .sig-name {
      font-size: 1.1rem;
      font-weight: 700;
      color: #ffffff;
      margin-bottom: 8px;
    }

    .contact-links {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
    }

    .contact-links a {
      text-decoration: none;
      color: #fbcfe8;
      font-size: 0.82rem;
      background: rgba(255, 255, 255, 0.07);
      padding: 6px 12px;
      border-radius: 10px;
      border: 1px solid rgba(253, 164, 175, 0.2);
      transition: background 0.2s, color 0.2s;
    }

    .contact-links a:hover {
      background: #fb7185;
      color: #120612;
    }

    @keyframes beat {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.18); }
    }
  </style>
</head>
<body>

  <canvas id="sky"></canvas>

  <!-- Step 1: Romantic Intro -->
  <div id="intro-screen">
    <div class="heart-pulse">💖</div>
    <div class="intro-title">For My Forever, 2027</div>
    <p class="intro-sub">
      Every year is better because of you. Tap below to open your midnight surprise ✨
    </p>
    <button class="open-btn" onclick="openLoveCard()">
      🌹 Open My Heart for 2027
    </button>
  </div>

  <!-- Step 2: Love Greeting Card -->
  <div class="card" id="love-card">
    <div class="slideshow">
      <!-- Replace these URLs with your favorite photos together -->
      <img class="slide active" src="https://images.unsplash.com/photo-1518199266791-5375a83190b7?auto=format&fit=crop&w=900&q=80" alt="Romantic Lights" />
      <img class="slide" src="https://images.unsplash.com/photo-1522673607200-164d1b6ce486?auto=format&fit=crop&w=900&q=80" alt="Couple Silhouette" />
      <img class="slide" src="https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2?auto=format&fit=crop&w=900&q=80" alt="Warm Glow" />
      <div class="slideshow-overlay">
        <span class="badge">💕 My Favorite Chapter: 2027 💕</span>
      </div>
    </div>

    <div class="content">
      <h1>Happy New Year 2027, Thangamee!</h1>
      <p class="note">
        My love, another year passed, and my favorite memory is still choosing you every single day.
        Thank you for your warmth, patience, and endless care. May 2027 bring us deeper peace,
        louder laughs, and every dream we’ve whispered about.
      </p>

      <div class="promise">
        <strong>2027 Promise:</strong> More late-night talks, more hand-holding walks, and always standing right beside you.
      </div>

      <div class="music-bar">
        <button class="music-btn" id="toggle-music" onclick="toggleLoveMusic()">❚❚</button>
        <span id="music-status">Now Playing: Soft Piano Romance 🎹</span>
      </div>

      <div class="signature">
        <div class="sig-name">Forever yours, Sakan Rubendran</div>
        <div class="contact-links">
          <a href="mailto:sakaansakaan864@gmail.com">📧 sakaansakaan864@gmail.com</a>
          <a href="tel:0761952288">📞 0761952288</a>
        </div>
      </div>
    </div>
  </div>

  <!-- Optional: Add your own romantic MP3 in the same folder and uncomment -->
  <!-- <audio id="love-song" src="our-song.mp3" loop></audio> -->

  <script>
    // Slideshow
    const slides = document.querySelectorAll('.slide');
    let idx = 0;
    function startSlideshow() {
      setInterval(() => {
        slides[idx].classList.remove('active');
        idx = (idx + 1) % slides.length;
        slides[idx].classList.add('active');
      }, 3600);
    }

    // Soft Piano Melody (Web Audio API)
    let audioCtx, isPlaying = false, loopTimer;
    const notes = [
      [392.00, 0.7], [440.00, 0.7], [523.25, 1.0], [493.88, 0.8],
      [440.00, 0.7], [392.00, 0.7], [329.63, 1.1], [392.00, 0.8],
      [440.00, 0.7], [523.25, 0.7], [659.25, 1.1], [587.33, 0.9],
      [523.25, 1.4]
    ];

    function playPianoLoop() {
      if (!isPlaying) return;
      let t = audioCtx.currentTime;
      let total = 0;
      notes.forEach(([freq, dur]) => {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(freq, t);
        gain.gain.setValueAtTime(0.001, t);
        gain.gain.exponentialRampToValueAtTime(0.16, t + 0.08);
        gain.gain.exponentialRampToValueAtTime(0.0008, t + dur * 0.95);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(t);
        osc.stop(t + dur);
        t += dur * 0.85;
        total += dur * 850;
      });
      loopTimer = setTimeout(playPianoLoop, total + 400);
    }

    function startLoveMusic() {
      const custom = document.getElementById('love-song');
      if (custom) {
        custom.play();
        isPlaying = true;
        return;
      }
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      isPlaying = true;
      playPianoLoop();
    }

    function toggleLoveMusic() {
      const btn = document.getElementById('toggle-music');
      const status = document.getElementById('music-status');
      const custom = document.getElementById('love-song');
      if (isPlaying) {
        isPlaying = false;
        clearTimeout(loopTimer);
        if (custom) custom.pause();
        btn.textContent = '▶';
        status.textContent = 'Music Paused';
      } else {
        if (custom) {
          custom.play();
          isPlaying = true;
        } else {
          if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
          isPlaying = true;
          playPianoLoop();
        }
        btn.textContent = '❚❚';
        status.textContent = 'Now Playing: Soft Piano Romance 🎹';
      }
    }

    // Floating Hearts + Fireworks
    const canvas = document.getElementById('sky');
    const ctx = canvas.getContext('2d');
    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    resize();
    window.addEventListener('resize', resize);

    const hearts = [];
    const sparks = [];
    const palette = ['#fb7185', '#fda4af', '#fde047', '#f472b6', '#ffffff'];

    function spawnHeart() {
      hearts.push({
        x: Math.random() * canvas.width,
        y: canvas.height + 20,
        size: Math.random() * 12 + 10,
        speed: Math.random() * 1.2 + 0.7,
        drift: (Math.random() - 0.5) * 0.8,
        alpha: Math.random() * 0.5 + 0.35
      });
    }

    function burst(x, y) {
      const col = palette[Math.floor(Math.random() * palette.length)];
      for (let i = 0; i < 36; i++) {
        const a = (Math.PI * 2 * i) / 36;
        const sp = Math.random() * 3.5 + 1.2;
        sparks.push({ x, y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp, alpha: 1, col });
      }
    }

    function drawHeart(x, y, s, alpha) {
      ctx.save();
      ctx.globalAlpha = alpha;
      ctx.fillStyle = '#fb7185';
      ctx.beginPath();
      ctx.moveTo(x, y + s / 4);
      ctx.bezierCurveTo(x, y, x - s / 2, y, x - s / 2, y + s / 4);
      ctx.bezierCurveTo(x - s / 2, y + s * 0.65, x, y + s * 0.9, x, y + s * 1.1);
      ctx.bezierCurveTo(x, y + s * 0.9, x + s / 2, y + s * 0.65, x + s / 2, y + s / 4);
      ctx.bezierCurveTo(x + s / 2, y, x, y, x, y + s / 4);
      ctx.fill();
      ctx.restore();
    }

    function loop() {
      ctx.fillStyle = 'rgba(18, 6, 18, 0.22)';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      if (Math.random() < 0.14) spawnHeart();

      for (let i = hearts.length - 1; i >= 0; i--) {
        const h = hearts[i];
        h.y -= h.speed;
        h.x += h.drift;
        drawHeart(h.x, h.y, h.size, h.alpha);
        if (h.y < -40) hearts.splice(i, 1);
      }

      for (let i = sparks.length - 1; i >= 0; i--) {
        const p = sparks[i];
        p.x += p.vx;
        p.y += p.vy;
        p.vy += 0.03;
        p.alpha -= 0.016;
        if (p.alpha <= 0) sparks.splice(i, 1);
        else {
          ctx.globalAlpha = p.alpha;
          ctx.fillStyle = p.col;
          ctx.beginPath();
          ctx.arc(p.x, p.y, 2.3, 0, Math.PI * 2);
          ctx.fill();
        }
      }
      ctx.globalAlpha = 1;
      requestAnimationFrame(loop);
    }
    loop();

    function openLoveCard() {
      document.getElementById('intro-screen').classList.add('hidden');
      document.getElementById('love-card').classList.add('show');
      startLoveMusic();
      startSlideshow();
      setInterval(() => burst(Math.random() * canvas.width, Math.random() * canvas.height * 0.55), 1200);
    }
  </script>
</body>
</html>