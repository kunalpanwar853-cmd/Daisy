<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Dear Daisy</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <!-- Google Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Nunito:wght@300;400;600&display=swap" rel="stylesheet">

  <style>
    :root {
      --bg1: #ffe8f0;
      --bg2: #e6f3ff;
      --accent: #ff9fb8;
      --accent-soft: #ffd6e5;
      --text-main: #5c4b51;
      --sparkle: #fff7cc;
      --petal: #ffc6dd;
      --heart: #ff6b81;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
    }

    body {
      font-family: 'Nunito', system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      background: radial-gradient(circle at top left, #fff3fb 0%, var(--bg1) 35%, var(--bg2) 100%);
      color: var(--text-main);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      -webkit-font-smoothing: antialiased;
    }

    .app {
      position: relative;
      width: 100%;
      max-width: 640px;
      padding: 2.75rem 1.6rem 2.5rem;
    }

    .card {
      position: relative;
      border-radius: 1.8rem;
      padding: 2.4rem 1.8rem 2.4rem;
      backdrop-filter: blur(18px);
      background: radial-gradient(circle at top, rgba(255, 255, 255, 0.96), rgba(255, 244, 251, 0.92));
      box-shadow:
        0 24px 60px rgba(255, 171, 193, 0.45),
        0 0 0 1px rgba(255, 255, 255, 0.7);
      text-align: center;
      overflow: hidden;
    }

    @media (min-width: 640px) {
      .card {
        padding: 3rem 2.6rem 2.9rem;
      }
    }

    .halo {
      position: absolute;
      inset: -40%;
      background:
        radial-gradient(circle at 10% 0%, rgba(255, 206, 234, 0.7), transparent 55%),
        radial-gradient(circle at 90% 0%, rgba(212, 231, 255, 0.7), transparent 55%),
        radial-gradient(circle at 50% 110%, rgba(255, 241, 200, 0.8), transparent 60%);
      opacity: 0.9;
      mix-blend-mode: screen;
      pointer-events: none;
    }

    .card-inner {
      position: relative;
      z-index: 1;
    }

    .tag {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      font-size: 0.8rem;
      padding: 0.35rem 0.85rem;
      border-radius: 999px;
      background: linear-gradient(135deg, rgba(255, 207, 232, 0.9), rgba(213, 229, 255, 0.95));
      box-shadow: 0 8px 25px rgba(255, 171, 193, 0.5);
      color: #7b5b6c;
      margin-bottom: 1.4rem;
      position: relative;
    }

    .tag-dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: #ff9fb8;
      box-shadow: 0 0 0 6px rgba(255, 159, 184, 0.28);
    }

    .tag-label {
      letter-spacing: 0.06em;
      text-transform: uppercase;
      font-weight: 600;
    }

    .notification {
      position: absolute;
      top: 1.45rem;
      right: 1.45rem;
      width: 42px;
      height: 42px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 20%, #ffe5f0, #ffc3d9);
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow:
        0 0 0 2px rgba(255, 255, 255, 0.75),
        0 16px 35px rgba(255, 134, 163, 0.7);
      cursor: pointer;
      overflow: visible;
      transform-origin: center;
      animation: float 3.5s ease-in-out infinite;
    }

    .notification::after {
      content: '1';
      position: absolute;
      top: -4px;
      right: -4px;
      width: 19px;
      height: 19px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 20%, #fffcf0, #ffc94d);
      color: #5b3b34;
      font-size: 0.7rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 0 3px #fff4f8, 0 0 12px rgba(255, 184, 90, 0.8);
      animation: pulse 1.4s ease-out infinite;
    }

    .notification-icon {
      position: relative;
      width: 19px;
      height: 19px;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 20%, #ffeef5, var(--heart));
      box-shadow: 0 0 14px rgba(255, 107, 129, 0.7);
      transform-origin: center;
      animation: heartbeat 1.3s infinite ease-in-out;
    }

    .notification-icon::before,
    .notification-icon::after {
      content: '';
      position: absolute;
      width: 19px;
      height: 19px;
      background: radial-gradient(circle at 30% 20%, #ffeef5, var(--heart));
      border-radius: 50%;
      top: -50%;
    }

    .notification-icon::before {
      left: 0;
    }

    .notification-icon::after {
      right: 0;
    }

    .notification-icon span {
      position: absolute;
      width: 19px;
      height: 19px;
      background: radial-gradient(circle at 30% 20%, #ffeef5, var(--heart));
      transform: rotate(45deg);
      border-radius: 4px;
      top: 18%;
      left: 0;
      right: 0;
      margin: 0 auto;
    }

    .notification-glow {
      position: absolute;
      inset: -10px;
      border-radius: inherit;
      background: radial-gradient(circle, rgba(255, 141, 172, 0.55), transparent 60%);
      opacity: 0.7;
      filter: blur(10px);
      z-index: -1;
    }

    .notification:hover {
      transform: translateY(-2px) scale(1.02);
      box-shadow:
        0 0 0 2px rgba(255, 255, 255, 0.9),
        0 18px 36px rgba(255, 134, 163, 0.9);
    }

    .notification-message {
      position: absolute;
      top: 4.3rem;
      right: 1.2rem;
      background: rgba(255, 249, 252, 0.98);
      padding: 0.6rem 0.85rem;
      border-radius: 0.9rem;
      font-size: 0.72rem;
      color: #7b5b6c;
      box-shadow: 0 16px 40px rgba(152, 113, 130, 0.35);
      transform-origin: top right;
      transform: scale(0.95);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.22s ease, transform 0.2s ease;
      max-width: 180px;
      text-align: left;
      line-height: 1.3;
    }

    .notification-message::before {
      content: '';
      position: absolute;
      top: -5px;
      right: 14px;
      width: 12px;
      height: 12px;
      background: inherit;
      transform: rotate(45deg);
      z-index: -1;
    }

    .notification-message.show {
      opacity: 1;
      transform: scale(1);
      pointer-events: auto;
    }

    .title {
      font-family: 'Pacifico', cursive;
      font-size: clamp(1.5rem, 4vw, 1.9rem);
      color: #a07b92;
      margin-bottom: 1.1rem;
      text-shadow:
        0 0 12px rgba(255, 255, 255, 0.9),
        0 0 26px rgba(255, 187, 211, 0.7);
      letter-spacing: 0.03em;
    }

    .message {
      font-family: 'Pacifico', cursive;
      font-size: clamp(1.7rem, 5vw, 2.25rem);
      line-height: 1.35;
      color: #6a4a59;
      text-shadow:
        0 0 20px rgba(255, 255, 255, 0.95),
        0 0 40px rgba(250, 193, 227, 0.9);
      margin-bottom: 1.6rem;
    }

    .message span.highlight {
      background: linear-gradient(120deg, #ffbdd5 0%, #ffe8c3 50%, #cfe4ff 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      text-shadow: 0 0 18px rgba(255, 199, 223, 0.9);
      white-space: nowrap;
    }

    .subtext {
      font-size: 0.92rem;
      color: #8f7181;
      max-width: 320px;
      margin: 0 auto 1.3rem;
    }

    .tiny-note {
      font-size: 0.75rem;
      color: #b18ca0;
    }

    .tiny-note span {
      font-family: 'Pacifico', cursive;
      color: #f187a1;
      font-size: 0.85rem;
    }

    @keyframes float {
      0%, 100% {
        transform: translateY(0);
      }
      50% {
        transform: translateY(-4px);
      }
    }

    @keyframes heartbeat {
      0% {
        transform: scale(1);
      }
      30% {
        transform: scale(1.18);
      }
      45% {
        transform: scale(0.98);
      }
      60% {
        transform: scale(1.14);
      }
      100% {
        transform: scale(1);
      }
    }

    @keyframes pulse {
      0% {
        transform: scale(0.95);
        opacity: 0.75;
      }
      70% {
        transform: scale(1.15);
        opacity: 0;
      }
      100% {
        transform: scale(0.95);
        opacity: 0;
      }
    }

    .petal {
      position: fixed;
      top: -40px;
      width: 18px;
      height: 26px;
      background: radial-gradient(circle at 20% 10%, #fff7fb, var(--petal));
      border-radius: 60% 40% 70% 30%;
      box-shadow:
        0 0 10px rgba(255, 198, 221, 0.8),
        0 10px 18px rgba(255, 164, 193, 0.5);
      opacity: 0.7;
      pointer-events: none;
      filter: blur(0.1px);
      transform-origin: center center;
      z-index: 0;
      animation: fall linear forwards;
    }

    .petal::before {
      content: '';
      position: absolute;
      inset: 22% 35% 8% 15%;
      background: rgba(255, 255, 255, 0.72);
      border-radius: inherit;
      opacity: 0.8;
    }

    @keyframes fall {
      0% {
        transform: translate3d(0, 0, 0) rotateZ(0deg) rotateX(0deg);
        opacity: 0;
      }
      10% {
        opacity: 0.9;
      }
      100% {
        transform: translate3d(0, 110vh, 0) rotateZ(220deg) rotateX(20deg);
        opacity: 0;
      }
    }

    .sparkle {
      position: fixed;
      width: 6px;
      height: 6px;
      border-radius: 999px;
      background: radial-gradient(circle, #ffffff, var(--sparkle));
      box-shadow:
        0 0 14px rgba(255, 255, 255, 0.9),
        0 0 26px rgba(255, 248, 206, 0.9);
      opacity: 0.85;
      pointer-events: none;
      z-index: 0;
      animation: twinkle 2.4s ease-in-out infinite alternate;
    }

    @keyframes twinkle {
      0% {
        transform: scale(0.7) translateY(0);
        opacity: 0.3;
      }
      50% {
        transform: scale(1.1) translateY(-4px);
        opacity: 0.9;
      }
      100% {
        transform: scale(0.7) translateY(0);
        opacity: 0.35;
      }
    }

    @media (max-width: 480px) {
      .card {
        border-radius: 1.4rem;
        padding: 2.1rem 1.4rem 2.1rem;
      }
      .notification {
        width: 36px;
        height: 36px;
        top: 1.25rem;
        right: 1.2rem;
      }
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="card">
      <div class="halo"></div>
      <div class="card-inner">
        <button class="notification" id="notifyBtn" aria-label="Daisy, you have a message">
          <div class="notification-glow"></div>
          <div class="notification-icon">
            <span></span>
          </div>
        </button>

        <div class="notification-message" id="notifyBubble">
          Daisy, one (1) very respectful message is gently pending your reply. 🌼
        </div>

        <div class="tag">
          <span class="tag-dot"></span>
          <span class="tag-label">Softly pinging Daisy...</span>
        </div>

        <h2 class="title">Hey, miss daisy ma’am</h2>

        <p class="message">
          Daisy, please reply to me, ma’am <span class="highlight">🌼✨</span>
        </p>

        <p class="subtext">
          No pressure, no rush — just a tiny, slightly dramatic notification light,
          patiently waiting for your “hi”. It misses you. A lot.
        </p>

        <p class="tiny-note">
          (Scientifically proven: <span>one reply</span> = +1000% happiness.)
        </p>
      </div>
    </div>
  </div>

  <script>
    const notifyBtn = document.getElementById('notifyBtn');
    const notifyBubble = document.getElementById('notifyBubble');

    notifyBtn.addEventListener('click', () => {
      notifyBubble.classList.toggle('show');
    });

    function createPetal() {
      const petal = document.createElement('div');
      petal.className = 'petal';

      const size = 14 + Math.random() * 10;
      petal.style.width = size + 'px';
      petal.style.height = size * 1.4 + 'px';

      const startX = Math.random() * 100;
      petal.style.left = startX + 'vw';

      const duration = 9 + Math.random() * 8;
      petal.style.animationDuration = duration + 's';

      const delay = -Math.random() * duration;
      petal.style.animationDelay = delay + 's';

      const rotate = 40 + Math.random() * 160;
      const drift = (Math.random() - 0.5) * 40;

      petal.style.transform = `translate3d(${drift}px, 0, 0) rotateZ(${rotate}deg)`;

      document.body.appendChild(petal);

      setTimeout(() => {
        petal.remove();
      }, (duration + 1) * 1000);
    }

    for (let i = 0; i < 22; i++) {
      setTimeout(createPetal, i * 300);
    }
    setInterval(createPetal, 2600);

    function createSparkle() {
      const sparkle = document.createElement('div');
      sparkle.className = 'sparkle';

      const top = 10 + Math.random() * 80;
      const left = 10 + Math.random() * 80;
      sparkle.style.top = top + 'vh';
      sparkle.style.left = left + 'vw';

      const size = 4 + Math.random() * 3;
      sparkle.style.width = size + 'px';
      sparkle.style.height = size + 'px';

      const delay = Math.random() * 2.5;
      sparkle.style.animationDelay = delay + 's';

      document.body.appendChild(sparkle);
    }

    for (let i = 0; i < 26; i++) {
      createSparkle();
    }
  </script>
</body>
</html>