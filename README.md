<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday My Love 🌙</title>

  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital@1&family=Great+Vibes&display=swap" rel="stylesheet">

  <style>
    body {
      margin: 0;
      min-height: 100vh;
      background: linear-gradient(180deg, #1a1028, #3b1f47, #f7c6d9);
      font-family: 'Playfair Display', serif;
      color: #fff;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
    }

    .star {
      position: fixed;
      background: white;
      border-radius: 50%;
      opacity: 0.8;
      animation: twinkle 3s infinite ease-in-out;
    }

    @keyframes twinkle {
      0%, 100% { opacity: 0.3; }
      50% { opacity: 1; }
    }

    .container {
      max-width: 400px;
      max-height: 85vh;
      background: rgba(255, 230, 240, 0.92);
      color: #5a1a1a;
      padding: 25px;
      border-radius: 22px;
      box-shadow: 0 0 30px rgba(255,182,193,0.6);
      display: none;
      overflow-y: auto;
      animation: fadeIn 2s ease;
    }

    h1 {
      font-family: 'Great Vibes', cursive;
      font-size: 34px;
      text-align: center;
      color: #b11226;
    }

    h2 {
      text-align: center;
      font-size: 15px;
      margin-bottom: 18px;
    }

    p {
      font-size: 16px;
      line-height: 1.8;
      margin-bottom: 14px;
    }

    .signature {
      text-align: right;
      margin-top: 22px;
      font-weight: bold;
    }

    .btn {
      width: 100%;
      padding: 12px;
      margin-top: 12px;
      border: none;
      border-radius: 30px;
      background: #f3a1c4;
      color: #4a0d24;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
    }

    .btn:hover {
      background: #e88bb5;
    }

    .surprise {
      display: none;
      margin-top: 18px;
      text-align: center;
      font-size: 17px;
      font-weight: bold;
      color: #b11226;
    }

    .lock {
      text-align: center;
      font-size: 18px;
      color: #ffd6e8;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>

<body>

  <div class="lock" id="lockScreen">
    🌙✨ This love is written under the stars<br><br>
    <button class="btn" onclick="unlock()">Enter Password 💖</button>
  </div>

  <div class="container" id="content">
    <h1>Happy Birthday, My Lovely Gorgeous Begam 💖</h1>
    <h2>16th January</h2>

    <p>My sweet gorgeous <strong>Hiba</strong>,</p>

    <p>
      On this special day, I just want you to know how important you are to me.
      Even though distance keeps us apart, my heart feels close to you every single day,
      my love for you keeps increasing through every moment that passes by.
    </p>

    <p>
      You are my peace, my happiness, and my favorite thought, my cutie baby,
      my lovely gorgeous begam, my sweet gorgeous wife, my everything.
      The way you smile, the way you care — it all means more to me than I can explain.
    </p>

    <p>
      You are not just my love, you are <strong>my lovely gorgeous wife</strong>,
      and calling you my lovely gorgeous begam comes straight from my heart.
    </p>

    <p>
      Today, I celebrate <strong>you</strong> — your kindness, your beauty, and your soul.
      May your birthday be as soft, warm, and lovely as you are.
    </p>

    <p>Happy Birthday, my love. I’m always yours إن شاء الله.</p>

    <div class="signature">— Qasim ❤️</div>

    <button class="btn" onclick="toggleMusic()">🎶 Play / Pause Music</button>
    <button class="btn" onclick="showSurprise()">🎁 Final Surprise</button>

    <div class="surprise" id="surpriseText">
      From <strong>18th January 2025</strong><br>
      To forever together <em>إن شاء الله</em> 🤍
    </div>
  </div>

  <!-- 🎵 Music -->
  <audio id="bgMusic" preload="auto">
    <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_2e8b3d3c9b.mp3" type="audio/mpeg">
  </audio>

  <script>
    const PASSWORD = "10-9-2008";
    const music = document.getElementById("bgMusic");

    function unlock() {
      const input = prompt("Enter password ❤️");
      if (input === PASSWORD) {
        document.getElementById("lockScreen").style.display = "none";
        document.getElementById("content").style.display = "block";

        // ✅ force play after user interaction
        music.currentTime = 0;
        music.play().catch(() => {});
      } else {
        alert("Wrong password 💔");
      }
    }

    function toggleMusic() {
      if (music.paused) {
        music.play();
      } else {
        music.pause();
      }
    }

    function showSurprise() {
      document.getElementById("surpriseText").style.display = "block";
    }

    for (let i = 0; i < 60; i++) {
      const star = document.createElement("div");
      star.className = "star";
      star.style.width = star.style.height = (Math.random() * 2 + 1) + "px";
      star.style.left = Math.random() * 100 + "vw";
      star.style.top = Math.random() * 100 + "vh";
      star.style.animationDuration = (Math.random() * 3 + 2) + "s";
      document.body.appendChild(star);
    }
  </script>

</body>
</html>
