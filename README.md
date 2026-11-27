<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ผจญภัยเดินป่า พิชิตยอดเขาการหาร | คณิตศาสตร์ ป.2 บทที่ 6</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@400;500;600;700&family=Mali:wght@500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --sky-top: #cbeeff;
      --sky-bottom: #eaf9e7;
      --forest-dark: #1f4d36;
      --forest-mid: #2f6f4e;
      --leaf-green: #4fa663;
      --leaf-light: #8fd18b;
      --moss: #d9f0d3;
      --sun-amber: #f59e0b;
      --sun-light: #fef3c7;
      --wood-dark: #6b4423;
      --wood-mid: #9c6638;
      --wood-light: #f6e7d4;
      --cream: #fffdf7;
      --coral: #e75a4d;
      --coral-light: #fde8e6;
      --text-main: #23382c;
      --text-muted: #556b5e;
      --shadow-soft: 0 10px 25px rgba(31, 77, 54, 0.14);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: 'Kanit', 'Tahoma', sans-serif;
      color: var(--text-main);
      background: linear-gradient(180deg, var(--sky-top) 0%, var(--sky-bottom) 48%, #c7e8c0 100%);
      overflow-x: hidden;
      position: relative;
    }

    h1, h2, h3, .fun-font {
      font-family: 'Mali', 'Kanit', sans-serif;
    }

    /* =========================================
       ANIMATED NATURE SCENERY BACKGROUND
       ========================================= */
    .scenery-bg {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .sun-glow {
      position: absolute;
      top: 22px;
      right: 8%;
      width: 94px;
      height: 94px;
      border-radius: 50%;
      background: radial-gradient(circle, #fff7c2 0%, #fde047 55%, rgba(253, 224, 71, 0) 72%);
      animation: pulseSun 5s ease-in-out infinite;
    }

    .cloud {
      position: absolute;
      background: rgba(255, 255, 255, 0.88);
      border-radius: 999px;
      filter: drop-shadow(0 4px 8px rgba(0,0,0,0.04));
    }
    .cloud::before, .cloud::after {
      content: '';
      position: absolute;
      background: inherit;
      border-radius: 50%;
    }
    .cloud-1 {
      width: 110px; height: 36px; top: 50px; left: -130px;
      animation: driftCloud 42s linear infinite;
    }
    .cloud-1::before { width: 46px; height: 46px; top: -20px; left: 18px; }
    .cloud-1::after { width: 34px; height: 34px; top: -14px; right: 20px; }

    .cloud-2 {
      width: 86px; height: 28px; top: 112px; left: -110px;
      animation: driftCloud 56s linear infinite 14s;
      opacity: 0.78;
    }
    .cloud-2::before { width: 36px; height: 36px; top: -16px; left: 14px; }
    .cloud-2::after { width: 28px; height: 28px; top: -10px; right: 14px; }

    /* Animated Butterflies */
    .butterfly-wrap {
      position: absolute;
      top: 18%;
      left: -60px;
      animation: flyAcross 26s linear infinite;
    }
    .butterfly-wrap.b2 {
      top: 32%;
      animation: flyAcross 34s linear infinite 11s;
    }
    .butterfly-svg {
      width: 38px;
      height: 38px;
      animation: bobFlight 2.2s ease-in-out infinite;
    }
    .bf-wing-l {
      transform-origin: 20px 20px;
      animation: flapL 0.28s ease-in-out infinite alternate;
    }
    .bf-wing-r {
      transform-origin: 20px 20px;
      animation: flapR 0.28s ease-in-out infinite alternate;
    }

    .mountains-svg {
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 250px;
    }
    .pine-sway {
      transform-box: fill-box;
      transform-origin: bottom center;
      animation: treeSway 4.5s ease-in-out infinite alternate;
    }
    .pine-sway.delay { animation-delay: -2.2s; }

    @keyframes driftCloud {
      from { transform: translateX(0); }
      to { transform: translateX(calc(100vw + 280px)); }
    }
    @keyframes flyAcross {
      0% { transform: translate(0, 0); }
      25% { transform: translate(30vw, -35px); }
      50% { transform: translate(60vw, 18px); }
      75% { transform: translate(88vw, -25px); }
      100% { transform: translate(calc(100vw + 120px), 10px); }
    }
    @keyframes bobFlight {
      0%, 100% { transform: translateY(0) rotate(-6deg); }
      50% { transform: translateY(-10px) rotate(6deg); }
    }
    @keyframes flapL {
      from { transform: scaleX(1); }
      to { transform: scaleX(0.35); }
    }
    @keyframes flapR {
      from { transform: scaleX(1); }
      to { transform: scaleX(0.35); }
    }
    @keyframes treeSway {
      from { transform: rotate(-2deg); }
      to { transform: rotate(2.5deg); }
    }
    @keyframes pulseSun {
      0%, 100% { transform: scale(1); opacity: 0.95; }
      50% { transform: scale(1.08); opacity: 1; }
    }
    @keyframes popIn {
      0% { transform: scale(0.86); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-7px); }
      75% { transform: translateX(7px); }
    }

    /* =========================================
       CARTOON SVG CHARACTER ANIMATIONS
       ========================================= */
    .char-svg {
      display: block;
      width: 100%;
      height: 100%;
      overflow: visible;
      filter: drop-shadow(0 5px 6px rgba(31, 77, 54, 0.16));
    }

    .char-whole {
      transform-box: fill-box;
      transform-origin: center bottom;
      animation: charIdleBob 2.2s ease-in-out infinite;
    }
    .char-head {
      transform-box: fill-box;
      transform-origin: center bottom;
      animation: charHeadTilt 4s ease-in-out infinite;
    }
    .char-ear-l {
      transform-box: fill-box;
      transform-origin: bottom right;
      animation: earWiggleL 3.2s ease-in-out infinite;
    }
    .char-ear-r {
      transform-box: fill-box;
      transform-origin: bottom left;
      animation: earWiggleR 3.2s ease-in-out infinite 0.4s;
    }
    .char-tail {
      transform-box: fill-box;
      transform-origin: left center;
      animation: tailWag 1.3s ease-in-out infinite alternate;
    }
    .char-eye-group {
      transform-box: fill-box;
      transform-origin: center center;
      animation: eyeBlink 3.8s infinite;
    }
    .char-arm-l {
      transform-box: fill-box;
      transform-origin: top right;
      animation: armWaveL 2.2s ease-in-out infinite;
    }
    .char-arm-r {
      transform-box: fill-box;
      transform-origin: top left;
      animation: armWaveR 2.2s ease-in-out infinite;
    }
    .char-leg-l, .char-leg-r {
      transform-box: fill-box;
      transform-origin: top center;
    }
    .char-sparkles {
      opacity: 0;
    }

    /* Walking State (Trail & Map) */
    .char-svg.is-walking .char-whole {
      animation: charWalkBounce 0.48s ease-in-out infinite;
    }
    .char-svg.is-walking .char-leg-l {
      animation: legWalkL 0.48s ease-in-out infinite;
    }
    .char-svg.is-walking .char-leg-r {
      animation: legWalkR 0.48s ease-in-out infinite;
    }
    .char-svg.is-walking .char-arm-l {
      animation: legWalkR 0.48s ease-in-out infinite;
    }
    .char-svg.is-walking .char-arm-r {
      animation: legWalkL 0.48s ease-in-out infinite;
    }

    /* Happy / Celebrate Mood */
    .char-svg.mood-happy .char-whole {
      animation: charHappyJump 0.65s ease-in-out infinite;
    }
    .char-svg.mood-happy .char-arm-l {
      animation: armCheerL 0.45s ease-in-out infinite alternate;
    }
    .char-svg.mood-happy .char-arm-r {
      animation: armCheerR 0.45s ease-in-out infinite alternate;
    }
    .char-svg.mood-happy .char-sparkles {
      opacity: 1;
      animation: sparklePop 0.9s ease-in-out infinite;
    }

    /* Oops / Thinking Mood */
    .char-svg.mood-oops .char-head {
      animation: headScratchTilt 0.9s ease-in-out infinite alternate;
    }
    .char-svg.mood-oops .char-arm-r {
      animation: armThinkR 0.9s ease-in-out infinite alternate;
    }

    @keyframes charIdleBob {
      0%, 100% { transform: translateY(0) scaleY(1); }
      50% { transform: translateY(-3px) scaleY(1.02); }
    }
    @keyframes charHeadTilt {
      0%, 100% { transform: rotate(0deg); }
      35% { transform: rotate(-2.5deg); }
      70% { transform: rotate(2.5deg); }
    }
    @keyframes earWiggleL {
      0%, 80%, 100% { transform: rotate(0deg); }
      86% { transform: rotate(-9deg); }
      93% { transform: rotate(4deg); }
    }
    @keyframes earWiggleR {
      0%, 75%, 100% { transform: rotate(0deg); }
      82% { transform: rotate(9deg); }
      90% { transform: rotate(-4deg); }
    }
    @keyframes tailWag {
      from { transform: rotate(-10deg); }
      to { transform: rotate(16deg); }
    }
    @keyframes eyeBlink {
      0%, 92%, 100% { transform: scaleY(1); }
      95% { transform: scaleY(0.1); }
    }
    @keyframes armWaveL {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(10deg); }
    }
    @keyframes armWaveR {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(-18deg); }
    }
    @keyframes charWalkBounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-6px); }
    }
    @keyframes legWalkL {
      0%, 100% { transform: rotate(-22deg); }
      50% { transform: rotate(22deg); }
    }
    @keyframes legWalkR {
      0%, 100% { transform: rotate(22deg); }
      50% { transform: rotate(-22deg); }
    }
    @keyframes charHappyJump {
      0%, 100% { transform: translateY(0) scale(1); }
      45% { transform: translateY(-13px) scale(1.05); }
    }
    @keyframes armCheerL {
      from { transform: rotate(125deg); }
      to { transform: rotate(150deg); }
    }
    @keyframes armCheerR {
      from { transform: rotate(-125deg); }
      to { transform: rotate(-150deg); }
    }
    @keyframes headScratchTilt {
      from { transform: rotate(-8deg); }
      to { transform: rotate(8deg); }
    }
    @keyframes armThinkR {
      from { transform: rotate(-80deg); }
      to { transform: rotate(-98deg); }
    }
    @keyframes sparklePop {
      0%, 100% { transform: scale(0.92); opacity: 0.7; }
      50% { transform: scale(1.12); opacity: 1; }
    }

    /* =========================================
       LAYOUT & UI COMPONENTS
       ========================================= */
    .app-shell {
      position: relative;
      z-index: 1;
      max-width: 960px;
      margin: 0 auto;
      padding: 16px 16px 40px;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    .screen {
      display: none;
      animation: popIn 0.32s ease-out;
    }
    .screen.active { display: block; }

    .card {
      background: var(--cream);
      border: 4px solid #d5e8d0;
      border-radius: 28px;
      box-shadow: var(--shadow-soft);
      padding: 24px;
    }

    .wood-banner {
      background: linear-gradient(180deg, #a76f3f 0%, #82522b 100%);
      color: #fffaf0;
      border: 3px solid #5c381b;
      border-radius: 20px;
      padding: 12px 22px;
      box-shadow: 0 6px 0 #4d2e15, 0 10px 20px rgba(0,0,0,0.18);
      display: inline-block;
    }

    .btn {
      font-family: 'Kanit', sans-serif;
      font-weight: 600;
      font-size: 1.05rem;
      border: none;
      border-radius: 18px;
      padding: 12px 22px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.15s ease;
      user-select: none;
    }
    .btn:active {
      transform: translateY(3px);
      box-shadow: 0 2px 0 rgba(0, 0, 0, 0.2) !important;
    }
    .btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
      transform: none;
    }

    .btn-primary {
      background: linear-gradient(180deg, #58b96d 0%, #378b4b 100%);
      color: white;
      box-shadow: 0 5px 0 #246333;
    }
    .btn-primary:hover:not(:disabled) { filter: brightness(1.05); }

    .btn-amber {
      background: linear-gradient(180deg, #fbbf24 0%, #d97706 100%);
      color: #3f2204;
      box-shadow: 0 5px 0 #92400e;
    }

    .btn-wood {
      background: linear-gradient(180deg, #f3e2cc 0%, #e4c7a1 100%);
      color: var(--wood-dark);
      border: 2px solid #c59b6d;
      box-shadow: 0 4px 0 #a87d50;
    }

    .btn-ghost {
      background: rgba(255, 255, 255, 0.88);
      color: var(--forest-dark);
      border: 2px solid #c8e0c4;
      box-shadow: 0 3px 0 #b1d1ac;
      padding: 8px 14px;
      font-size: 0.95rem;
      border-radius: 14px;
    }

    /* Welcome Screen */
    .welcome-card {
      text-align: center;
      margin-top: 10px;
      background: linear-gradient(180deg, #ffffff 0%, #f5fbf2 100%);
    }
    .hero-badge {
      display: inline-block;
      background: var(--sun-light);
      color: #9a5806;
      border: 2px solid #fcd34d;
      padding: 5px 14px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.92rem;
      margin-bottom: 8px;
    }
    .welcome-title {
      font-size: clamp(1.7rem, 4vw, 2.45rem);
      color: var(--forest-dark);
      margin: 4px 0;
      line-height: 1.25;
    }
    .welcome-sub {
      color: var(--text-muted);
      margin-bottom: 18px;
      font-size: 1.02rem;
    }

    .input-group {
      max-width: 360px;
      margin: 0 auto 20px;
      text-align: left;
    }
    .input-group label {
      display: block;
      font-weight: 600;
      margin-bottom: 6px;
      color: var(--forest-dark);
    }
    .text-input {
      width: 100%;
      padding: 12px 16px;
      border-radius: 16px;
      border: 3px solid #c5dfc0;
      font-family: 'Kanit', sans-serif;
      font-size: 1.08rem;
      outline: none;
      transition: border-color 0.2s;
      background: white;
    }
    .text-input:focus { border-color: var(--leaf-green); }

    .avatar-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px;
      max-width: 600px;
      margin: 10px auto 24px;
    }
    .avatar-option {
      background: white;
      border: 3px solid #d7ead3;
      border-radius: 22px;
      padding: 12px 8px 10px;
      cursor: pointer;
      transition: all 0.18s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .avatar-option:hover { transform: translateY(-4px); }
    .avatar-option.selected {
      border-color: var(--sun-amber);
      background: #fffbeb;
      box-shadow: 0 8px 18px rgba(245, 158, 11, 0.25);
      transform: scale(1.04);
    }
    .avatar-svg-box {
      width: 88px;
      height: 88px;
    }
    .avatar-name {
      font-size: 0.95rem;
      font-weight: 700;
      margin-top: 4px;
      color: var(--forest-dark);
    }

    /* Top HUD */
    .hud-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: rgba(255, 253, 247, 0.92);
      backdrop-filter: blur(6px);
      border: 3px solid #cde4c7;
      border-radius: 22px;
      padding: 8px 16px;
      margin-bottom: 18px;
      box-shadow: 0 6px 16px rgba(31, 77, 54, 0.08);
    }
    .player-pill {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .player-avatar-badge {
      width: 52px;
      height: 52px;
      border-radius: 50%;
      background: var(--moss);
      border: 2px solid var(--leaf-green);
      display: grid;
      place-items: center;
      padding: 4px;
    }
    .hud-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }
    .star-pill {
      background: var(--sun-light);
      border: 2px solid #f6c453;
      color: #92400e;
      font-weight: 700;
      padding: 6px 14px;
      border-radius: 999px;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    /* Map Screen */
    .map-container {
      background: linear-gradient(180deg, #ddf4d8 0%, #b7e3ad 100%);
      border: 4px solid #96cc8a;
      border-radius: 30px;
      padding: 22px 18px 26px;
      box-shadow: var(--shadow-soft);
      position: relative;
      overflow: hidden;
    }
    .map-header {
      text-align: center;
      margin-bottom: 18px;
    }
    .map-header h2 { margin: 0 0 4px; color: var(--forest-dark); font-size: 1.65rem; }
    .map-header p { margin: 0; color: #365c45; font-size: 0.98rem; }

    .trail-list {
      display: flex;
      flex-direction: column-reverse;
      gap: 16px;
      position: relative;
      max-width: 740px;
      margin: 0 auto;
    }

    .stage-node {
      display: flex;
      align-items: center;
      gap: 16px;
      background: var(--cream);
      border: 3px solid #b8dbb0;
      border-radius: 24px;
      padding: 14px 18px;
      position: relative;
      transition: transform 0.16s ease, box-shadow 0.16s ease;
      box-shadow: 0 6px 0 #a3ce9a;
    }
    .stage-node.unlocked:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 0 #8ec283;
    }
    .stage-node.current {
      border-color: var(--sun-amber);
      background: linear-gradient(90deg, #fffdf4 0%, #fff8dc 100%);
      box-shadow: 0 6px 0 #d99321;
    }
    .stage-node.locked {
      background: #edf3ec;
      border-color: #cbd8c9;
      box-shadow: 0 4px 0 #b8c7b6;
      opacity: 0.8;
    }

    .stage-icon-circle {
      width: 64px;
      height: 64px;
      flex-shrink: 0;
      border-radius: 20px;
      background: var(--moss);
      border: 3px solid var(--leaf-green);
      display: grid;
      place-items: center;
      font-size: 1.9rem;
      position: relative;
    }
    .stage-node.locked .stage-icon-circle {
      background: #dde5dc;
      border-color: #b4c2b3;
      filter: grayscale(0.7);
    }
    .stage-num-tag {
      position: absolute;
      top: -8px;
      left: -8px;
      background: var(--forest-dark);
      color: white;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 999px;
    }

    .stage-info { flex: 1; min-width: 0; }
    .stage-title {
      font-family: 'Mali', 'Kanit', sans-serif;
      font-weight: 700;
      font-size: 1.15rem;
      color: var(--forest-dark);
      margin: 0 0 2px;
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 6px;
    }
    .stage-desc { margin: 0 0 6px; font-size: 0.92rem; color: var(--text-muted); }
    .stage-stars { font-size: 1.1rem; letter-spacing: 2px; }

    .hiker-here-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #fde68a;
      color: #92400e;
      font-size: 0.82rem;
      font-weight: 700;
      padding: 3px 10px 3px 6px;
      border-radius: 999px;
    }
    .hiker-mini-svg {
      width: 28px;
      height: 28px;
      display: inline-block;
    }

    /* Game Screen */
    .game-topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }
    .stage-badge-top {
      background: var(--forest-dark);
      color: white;
      padding: 7px 16px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.98rem;
    }

    /* Mini Hiking Trail Progress */
    .hike-progress-box {
      background: rgba(255, 255, 255, 0.92);
      border: 3px solid #c5e2bf;
      border-radius: 22px;
      padding: 18px 20px 12px;
      margin-bottom: 16px;
    }
    .hike-track {
      position: relative;
      height: 50px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 10px;
    }
    .hike-track-line {
      position: absolute;
      left: 24px;
      right: 24px;
      height: 8px;
      background: #dcead7;
      border-radius: 999px;
      z-index: 0;
    }
    .hike-track-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #65c479, #f59e0b);
      border-radius: 999px;
      transition: width 0.55s cubic-bezier(.22,1,.36,1);
    }
    .hike-step-dot {
      width: 26px;
      height: 26px;
      border-radius: 50%;
      background: #eef6eb;
      border: 3px solid #bdd9b6;
      z-index: 1;
      display: grid;
      place-items: center;
      font-size: 0.74rem;
      font-weight: 700;
      color: var(--text-muted);
      transition: all 0.25s;
    }
    .hike-step-dot.done {
      background: var(--leaf-green);
      border-color: var(--forest-mid);
      color: white;
    }
    .hike-step-dot.active {
      background: var(--sun-amber);
      border-color: #b45309;
      color: white;
      transform: scale(1.18);
    }
    .hike-walker {
      position: absolute;
      top: -18px;
      width: 52px;
      height: 52px;
      z-index: 3;
      transform: translateX(-50%);
      transition: left 0.55s cubic-bezier(.22,1,.36,1);
    }

    /* Question Card + Reacting Mascot */
    .question-card {
      padding: 22px;
      position: relative;
    }
    .q-header-row {
      display: flex;
      align-items: center;
      gap: 16px;
      margin-bottom: 12px;
    }
    .mascot-buddy-stage {
      width: 96px;
      height: 96px;
      flex-shrink: 0;
      background: radial-gradient(circle, #eef9ea 0%, #d4eed0 100%);
      border: 3px solid #b3dcae;
      border-radius: 24px;
      padding: 6px;
      position: relative;
    }
    .mascot-speech-tag {
      position: absolute;
      bottom: -8px;
      left: 50%;
      transform: translateX(-50%);
      background: var(--forest-dark);
      color: white;
      font-size: 0.72rem;
      font-weight: 600;
      padding: 1px 8px;
      border-radius: 999px;
      white-space: nowrap;
    }
    .q-prompt-wrap {
      flex: 1;
      min-width: 0;
    }
    .q-type-chip {
      display: inline-block;
      background: var(--moss);
      color: var(--forest-dark);
      font-weight: 600;
      font-size: 0.86rem;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 6px;
    }
    .q-prompt {
      font-family: 'Mali', 'Kanit', sans-serif;
      font-size: clamp(1.15rem, 2.7vw, 1.5rem);
      font-weight: 700;
      color: var(--forest-dark);
      margin: 2px 0 0;
      line-height: 1.45;
    }

    .math-equation-box {
      background: #f4faf1;
      border: 3px dashed #9fd098;
      border-radius: 20px;
      padding: 14px 20px;
      text-align: center;
      font-size: clamp(1.5rem, 3.8vw, 2.2rem);
      font-weight: 700;
      color: var(--forest-dark);
      margin: 10px auto 18px;
      max-width: 560px;
      letter-spacing: 1px;
    }
    .blank-slot {
      display: inline-block;
      min-width: 52px;
      padding: 0 10px;
      background: #fff3c4;
      border: 3px solid var(--sun-amber);
      border-radius: 12px;
      color: #b45309;
    }

    /* Visual Groups Area */
    .visual-stage {
      background: #f8fcf6;
      border: 2px solid #d9ecd5;
      border-radius: 20px;
      padding: 14px;
      margin: 10px 0 18px;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
    }
    .visual-group-basket {
      background: var(--wood-light);
      border: 2px solid #cfa87c;
      border-radius: 16px;
      padding: 8px 12px;
      min-width: 78px;
      text-align: center;
      box-shadow: inset 0 -3px 0 rgba(156, 102, 56, 0.2);
    }
    .visual-group-items { font-size: 1.5rem; line-height: 1.35; letter-spacing: 2px; }
    .visual-group-label { font-size: 0.76rem; font-weight: 600; color: var(--wood-dark); margin-top: 3px; }
    .visual-leftover-basket { background: #fff1ed; border: 2px dashed #e77b6f; }

    /* Choices Grid */
    .choices-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
      margin-top: 12px;
    }
    .choices-grid.cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    .choice-btn {
      background: white;
      border: 3px solid #cbe3c6;
      border-radius: 20px;
      padding: 15px 14px;
      font-family: 'Kanit', sans-serif;
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--forest-dark);
      cursor: pointer;
      box-shadow: 0 5px 0 #b8d8b2;
      transition: all 0.14s ease;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      min-height: 62px;
    }
    .choice-btn:hover:not(:disabled) {
      background: #f3fbf0;
      transform: translateY(-2px);
      border-color: var(--leaf-green);
    }
    .choice-btn:active:not(:disabled) {
      transform: translateY(3px);
      box-shadow: 0 2px 0 #b8d8b2;
    }
    .choice-btn.correct {
      background: #dcfce7;
      border-color: #22c55e;
      color: #14532d;
      box-shadow: 0 5px 0 #16a34a;
    }
    .choice-btn.wrong {
      background: var(--coral-light);
      border-color: var(--coral);
      color: #7f1d1d;
      box-shadow: 0 5px 0 #c53030;
      animation: shake 0.32s ease;
    }

    /* Dual Picker for Remainder Stage */
    .remainder-builder {
      background: #f5faf2;
      border: 3px solid #cde5c8;
      border-radius: 22px;
      padding: 16px;
      margin-top: 10px;
    }
    .picker-row { margin-bottom: 14px; }
    .picker-label { font-weight: 700; color: var(--forest-dark); margin-bottom: 8px; display: block; }
    .num-pills { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; }
    .num-pill {
      min-width: 46px;
      height: 46px;
      border-radius: 14px;
      border: 2px solid #bedab8;
      background: white;
      font-family: 'Kanit', sans-serif;
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--forest-dark);
      cursor: pointer;
      box-shadow: 0 3px 0 #b3d1ad;
      transition: all 0.12s;
    }
    .num-pill.selected {
      background: var(--sun-amber);
      border-color: #b45309;
      color: white;
      box-shadow: 0 3px 0 #92400e;
      transform: translateY(-2px);
    }

    /* Helper Box */
    .helper-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 16px;
    }
    .helper-panel {
      margin-top: 14px;
      background: #fffbeb;
      border: 2px solid #fcd34d;
      border-radius: 18px;
      padding: 14px;
      display: none;
      animation: popIn 0.25s ease;
    }
    .helper-panel.visible { display: block; }
    .helper-dots-row { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-top: 8px; }
    .helper-row-box {
      background: white;
      border: 2px solid #fde68a;
      border-radius: 12px;
      padding: 6px 10px;
      font-size: 1.25rem;
      letter-spacing: 2px;
    }

    /* Feedback Banner */
    .feedback-box {
      margin-top: 16px;
      border-radius: 20px;
      padding: 16px 18px;
      display: none;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
      animation: popIn 0.25s ease;
    }
    .feedback-box.visible { display: flex; }
    .feedback-box.ok { background: #dcfce7; border: 3px solid #4ade80; color: #14532d; }
    .feedback-box.err { background: #fff1f0; border: 3px solid #fca5a5; color: #7f1d1d; }
    .feedback-text { flex: 1; min-width: 220px; }
    .feedback-title { font-weight: 700; font-size: 1.12rem; margin-bottom: 3px; }
    .feedback-explain { font-size: 0.98rem; line-height: 1.45; }

    /* Result Screen */
    .result-card { text-align: center; padding: 28px 22px; }
    .result-mascot-box {
      width: 126px;
      height: 126px;
      margin: 14px auto 4px;
    }
    .stars-big { font-size: 2.9rem; margin: 4px 0 8px; letter-spacing: 8px; }
    .badge-unlock-box {
      background: linear-gradient(135deg, #fffbeb 0%, #fef3c7 100%);
      border: 3px solid #f59e0b;
      border-radius: 22px;
      padding: 16px;
      max-width: 380px;
      margin: 16px auto 22px;
    }
    .badge-unlock-icon {
      font-size: 3rem;
      display: block;
      animation: charIdleBob 1.8s ease-in-out infinite;
    }
    .stats-row {
      display: flex;
      justify-content: center;
      gap: 14px;
      flex-wrap: wrap;
      margin-bottom: 22px;
    }
    .stat-pill {
      background: #f1f9ef;
      border: 2px solid #c5e1be;
      border-radius: 16px;
      padding: 10px 18px;
      font-weight: 600;
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(20, 48, 33, 0.55);
      backdrop-filter: blur(3px);
      z-index: 50;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal-card {
      background: var(--cream);
      border: 4px solid #b8dbb0;
      border-radius: 26px;
      max-width: 640px;
      width: 100%;
      max-height: 88vh;
      overflow-y: auto;
      padding: 22px;
      box-shadow: 0 20px 45px rgba(0,0,0,0.25);
      animation: popIn 0.25s ease;
    }
    .badges-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 12px;
      margin: 14px 0 18px;
    }
    .badge-tile {
      border: 2px solid #d4e7d0;
      border-radius: 18px;
      padding: 12px;
      text-align: center;
      background: white;
    }
    .badge-tile.locked { background: #f1f5f0; opacity: 0.6; filter: grayscale(0.8); }

    .summary-cheat-sheet {
      background: #f3faf1;
      border: 2px solid #c6e2c0;
      border-radius: 18px;
      padding: 14px 16px;
      font-size: 0.95rem;
      line-height: 1.6;
    }
    .summary-cheat-sheet ul { margin: 6px 0 0; padding-left: 20px; }

    @media (max-width: 600px) {
      .avatar-grid { grid-template-columns: repeat(2, 1fr); }
      .choices-grid { grid-template-columns: 1fr; }
      .choices-grid.cols-3 { grid-template-columns: repeat(3, 1fr); }
      .stage-node { flex-wrap: wrap; }
      .stage-node .btn { width: 100%; }
      .q-header-row { flex-direction: column; text-align: center; }
    }
  </style>
</head>
<body>

  <!-- Animated Scenery Background -->
  <div class="scenery-bg" aria-hidden="true">
    <div class="sun-glow"></div>
    <div class="cloud cloud-1"></div>
    <div class="cloud cloud-2"></div>

    <!-- Animated Butterflies -->
    <div class="butterfly-wrap">
      <svg class="butterfly-svg" viewBox="0 0 40 40">
        <g class="bf-wing-l">
          <ellipse cx="13" cy="15" rx="8" ry="6" fill="#fbbf24" transform="rotate(-25 13 15)"/>
          <ellipse cx="14" cy="24" rx="6" ry="5" fill="#f59e0b" transform="rotate(20 14 24)"/>
        </g>
        <g class="bf-wing-r">
          <ellipse cx="27" cy="15" rx="8" ry="6" fill="#fbbf24" transform="rotate(25 27 15)"/>
          <ellipse cx="26" cy="24" rx="6" ry="5" fill="#f59e0b" transform="rotate(-20 26 24)"/>
        </g>
        <rect x="19" y="11" width="2.4" height="16" rx="1.2" fill="#4b3621"/>
      </svg>
    </div>
    <div class="butterfly-wrap b2">
      <svg class="butterfly-svg" viewBox="0 0 40 40">
        <g class="bf-wing-l">
          <ellipse cx="13" cy="15" rx="8" ry="6" fill="#a78bfa" transform="rotate(-25 13 15)"/>
          <ellipse cx="14" cy="24" rx="6" ry="5" fill="#8b5cf6" transform="rotate(20 14 24)"/>
        </g>
        <g class="bf-wing-r">
          <ellipse cx="27" cy="15" rx="8" ry="6" fill="#a78bfa" transform="rotate(25 27 15)"/>
          <ellipse cx="26" cy="24" rx="6" ry="5" fill="#8b5cf6" transform="rotate(-20 26 24)"/>
        </g>
        <rect x="19" y="11" width="2.4" height="16" rx="1.2" fill="#4b3621"/>
      </svg>
    </div>

    <svg class="mountains-svg" viewBox="0 0 1440 250" preserveAspectRatio="none">
      <path d="M0,250 L0,165 L180,85 L370,155 L580,55 L820,150 L1060,70 L1290,145 L1440,95 L1440,250 Z" fill="#a8d89f" opacity="0.7"/>
      <path d="M0,250 L0,190 L240,125 L480,195 L740,115 L1010,185 L1250,120 L1440,175 L1440,250 Z" fill="#7ec278" opacity="0.75"/>
      <!-- Swaying Pine Trees -->
      <g class="pine-sway">
        <rect x="92" y="185" width="10" height="32" fill="#6b4423"/>
        <polygon points="97,130 68,190 126,190" fill="#2f6f4e"/>
        <polygon points="97,108 74,158 120,158" fill="#3c875f"/>
      </g>
      <g class="pine-sway delay">
        <rect x="1320" y="178" width="10" height="34" fill="#6b4423"/>
        <polygon points="1325,120 1294,185 1356,185" fill="#2f6f4e"/>
        <polygon points="1325,96 1300,150 1350,150" fill="#3c875f"/>
      </g>
      <path d="M0,250 L0,215 Q360,185 720,212 T1440,202 L1440,250 Z" fill="#59a65d"/>
    </svg>
  </div>

  <div class="app-shell">

    <!-- SCREEN 1: WELCOME -->
    <section id="screen-welcome" class="screen active">
      <div class="card welcome-card">
        <div class="hero-badge">🌿 คณิตศาสตร์ ป.2 • บทที่ 6 การหาร</div>
        <h1 class="welcome-title">ผจญภัยเดินป่า<br>พิชิตยอดเขาการหาร ⛰️</h1>
        <p class="welcome-sub">ออกเดินทางเก็บดาวและตราธรรมชาติผ่าน 5 ด่านสนุก พร้อมเพื่อนนักสำรวจแสนซน!</p>

        <div class="input-group">
          <label for="player-name-input">ชื่อนักสำรวจน้อย</label>
          <input id="player-name-input" class="text-input" type="text" maxlength="18" placeholder="เช่น น้องต้นกล้า" />
        </div>

        <div style="font-weight: 600; color: var(--forest-dark); margin-bottom: 6px;">เลือกเพื่อนร่วมเดินป่าของคุณ</div>
        <div class="avatar-grid" id="avatar-grid">
          <button type="button" class="avatar-option selected" data-char="fox">
            <div class="avatar-svg-box" data-char-preview="fox"></div>
            <span class="avatar-name">น้องจิ้งจอก</span>
          </button>
          <button type="button" class="avatar-option" data-char="rabbit">
            <div class="avatar-svg-box" data-char-preview="rabbit"></div>
            <span class="avatar-name">น้องกระต่าย</span>
          </button>
          <button type="button" class="avatar-option" data-char="bear">
            <div class="avatar-svg-box" data-char-preview="bear"></div>
            <span class="avatar-name">น้องหมี</span>
          </button>
          <button type="button" class="avatar-option" data-char="deer">
            <div class="avatar-svg-box" data-char-preview="deer"></div>
            <span class="avatar-name">น้องกวาง</span>
          </button>
        </div>

        <div style="display:flex; gap:12px; justify-content:center; flex-wrap:wrap;">
          <button id="btn-start-adventure" class="btn btn-primary" style="font-size:1.2rem; padding:14px 32px;">
            🥾 เริ่มเดินป่ากันเลย!
          </button>
        </div>

        <div style="margin-top: 18px; font-size: 0.88rem; color: var(--text-muted);">
          มี 5 ด่านฝึกคิด: ความหมายการหาร • คูณ-หารสัมพันธ์ • หารมีเศษ • ตัวไม่ทราบค่า • โจทย์ปัญหา
        </div>
      </div>
    </section>

    <!-- SCREEN 2: TRAIL MAP -->
    <section id="screen-map" class="screen">
      <div class="hud-bar">
        <div class="player-pill">
          <div class="player-avatar-badge" id="hud-avatar"></div>
          <div>
            <div style="font-weight:700; color:var(--forest-dark);" id="hud-name">นักสำรวจ</div>
            <div style="font-size:0.82rem; color:var(--text-muted);">เส้นทางยอดเขาการหาร</div>
          </div>
        </div>
        <div class="hud-actions">
          <div class="star-pill">⭐ <span id="hud-stars">0</span> / 15</div>
          <button id="btn-open-badges" class="btn btn-ghost">🎒 กระเป๋าตรา & สรุป</button>
          <button id="btn-sound-toggle" class="btn btn-ghost" title="เปิด/ปิดเสียง">🔊 เสียงเปิด</button>
          <button id="btn-change-player" class="btn btn-ghost" title="เปลี่ยนตัวละคร">👤</button>
        </div>
      </div>

      <div class="map-container">
        <div class="map-header">
          <h2>🗺️ แผนที่เส้นทางเดินป่า</h2>
          <p>พิชิตทีละด่านจากด้านล่างขึ้นสู่ยอดเขาตะวันฉาย (กดเล่นซ้ำได้ โจทย์เปลี่ยนใหม่ทุกครั้ง!)</p>
        </div>

        <div class="trail-list" id="trail-list"></div>

        <div style="text-align:center; margin-top: 18px; display:flex; justify-content:center; gap:10px; flex-wrap:wrap;">
          <button id="btn-unlock-all" class="btn btn-wood" style="font-size:0.9rem; padding:8px 14px;">
            🔓 ปลดล็อกทุกด่าน (สำหรับครู/ฝึกอิสระ)
          </button>
          <button id="btn-reset-save" class="btn btn-ghost" style="font-size:0.88rem;">
            🔄 เริ่มบันทึกใหม่
          </button>
        </div>
      </div>
    </section>

    <!-- SCREEN 3: GAMEPLAY -->
    <section id="screen-game" class="screen">
      <div class="game-topbar">
        <button id="btn-back-map" class="btn btn-ghost">⬅️ กลับแผนที่</button>
        <div class="stage-badge-top" id="game-stage-title">ด่านที่ 1</div>
        <div class="star-pill" id="game-score-pill">ข้อที่ 1 / 5</div>
      </div>

      <div class="hike-progress-box">
        <div class="hike-track" id="hike-track">
          <div class="hike-track-line"><div class="hike-track-fill" id="hike-track-fill"></div></div>
          <div class="hike-walker" id="hike-walker" style="left: 6%;"></div>
          <div class="hike-step-dot active" data-step="0">1</div>
          <div class="hike-step-dot" data-step="1">2</div>
          <div class="hike-step-dot" data-step="2">3</div>
          <div class="hike-step-dot" data-step="3">4</div>
          <div class="hike-step-dot" data-step="4">5</div>
          <div class="hike-step-dot" style="background:#fef3c7; border-color:#f59e0b;">⛺</div>
        </div>
      </div>

      <div class="card question-card">
        <div class="q-header-row">
          <div class="mascot-buddy-stage">
            <div id="mascot-buddy-slot" style="width:100%; height:100%;"></div>
            <span class="mascot-speech-tag" id="mascot-speech-tag">สู้ๆ นะ!</span>
          </div>
          <div class="q-prompt-wrap">
            <span class="q-type-chip" id="q-type-chip">ความหมายของการหาร</span>
            <div class="q-prompt" id="q-prompt">...</div>
          </div>
        </div>

        <div id="q-visual-area"></div>
        <div id="q-equation-area"></div>
        <div id="q-interactive-area"></div>

        <div class="helper-bar">
          <button id="btn-toggle-helper" class="btn btn-wood" style="padding:8px 16px; font-size:0.95rem;">
            💡 ดูตัวช่วยจัดกลุ่มภาพ
          </button>
          <div style="font-size:0.9rem; color:var(--text-muted);" id="q-attempts-info"></div>
        </div>

        <div id="helper-panel" class="helper-panel"></div>

        <div id="feedback-box" class="feedback-box">
          <div class="feedback-text">
            <div class="feedback-title" id="feedback-title"></div>
            <div class="feedback-explain" id="feedback-explain"></div>
          </div>
          <button id="btn-next-question" class="btn btn-primary">ข้อถัดไป ➜</button>
        </div>
      </div>
    </section>

    <!-- SCREEN 4: STAGE RESULT -->
    <section id="screen-result" class="screen">
      <div class="card result-card">
        <div class="wood-banner" id="result-banner">🎉 ถึงจุดตั้งแคมป์แล้ว!</div>
        <div class="result-mascot-box" id="result-mascot-box"></div>
        <div class="stars-big" id="result-stars">⭐⭐⭐</div>
        <h2 id="result-heading" style="color:var(--forest-dark); margin: 4px 0;">ยอดเยี่ยมมาก!</h2>
        <p id="result-sub" style="color:var(--text-muted); margin-bottom: 18px;"></p>

        <div class="stats-row">
          <div class="stat-pill">✅ ตอบถูกทันที: <span id="res-first-try">5</span> / 5 ข้อ</div>
          <div class="stat-pill">⭐ ดาวที่ได้: <span id="res-stars-num">3</span> ดวง</div>
        </div>

        <div class="badge-unlock-box" id="result-badge-box">
          <span class="badge-unlock-icon" id="res-badge-icon">🌱</span>
          <div style="font-weight:700; color:#92400e; margin-top:4px;">ปลดล็อกตราธรรมชาติ!</div>
          <div id="res-badge-name" style="font-size:1.1rem; font-weight:700; color:var(--forest-dark);"></div>
        </div>

        <div style="display:flex; justify-content:center; gap:12px; flex-wrap:wrap;">
          <button id="btn-replay-stage" class="btn btn-wood">🔄 เล่นด่านนี้อีกครั้ง</button>
          <button id="btn-result-map" class="btn btn-primary">🗺️ กลับไปแผนที่</button>
        </div>
      </div>
    </section>

  </div>

  <!-- MODAL: BADGES & CHEAT SHEET -->
  <div id="modal-badges" class="modal-backdrop">
    <div class="modal-card">
      <div style="display:flex; justify-content:space-between; align-items:center; gap:10px;">
        <h2 style="margin:0; color:var(--forest-dark);">🎒 กระเป๋าตราธรรมชาติ & คู่มือการหาร</h2>
        <button id="btn-close-badges" class="btn btn-ghost">✖ ปิด</button>
      </div>

      <div class="badges-grid" id="modal-badges-grid"></div>

      <div class="summary-cheat-sheet">
        <strong style="color:var(--forest-dark);">📖 สรุปเรื่องการหาร ป.2 จำง่ายนิดเดียว:</strong>
        <ul>
          <li><strong>ความหมายการหาร:</strong> แบ่งสิ่งของเป็นกลุ่ม กลุ่มละเท่าๆ กัน เช่น มีลูกโอ๊ก 12 ลูก แบ่งใส่ 3 ตะกร้า ได้ตะกร้าละ 4 ลูก เขียนเป็น <code>12 ÷ 3 = 4</code></li>
          <li><strong>ใช้สูตรคูณช่วยหาร:</strong> อยากรู้ <code>20 ÷ 4 = ?</code> ให้คิดว่า <em>“4 คูณอะไรได้ 20”</em> (4 × 5 = 20 ดังนั้นตอบ 5)</li>
          <li><strong>การหารไม่ลงตัว (มีเศษ):</strong> หาจำนวนที่คูณแล้วใกล้เคียงแต่ไม่เกินตัวตั้ง เช่น <code>14 ÷ 4</code> → 4 × 3 = 12 เหลืออีก 2 จึงตอบ <strong>3 เศษ 2</strong> (เศษต้องน้อยกว่าตัวหารเสมอ!)</li>
          <li><strong>เปรียบเทียบผลหาร:</strong> ถ้าตัวตั้งเท่ากัน ตัวหารยิ่งมาก ผลหารยิ่งน้อย เช่น <code>24 ÷ 3 &gt; 24 ÷ 6</code></li>
        </ul>
      </div>
    </div>
  </div>

  <script>
    // =========================================================
    // 1. ANIMATED SVG CARTOON CHARACTER FACTORY
    // =========================================================
    const CHAR_PALETTES = {
      fox: {
        fur: '#f97316', furDark: '#ea580c', belly: '#fff7ed',
        snout: '#fff7ed', earInner: '#fed7aa', gear: '#2f6f4e', pack: '#854d0e'
      },
      rabbit: {
        fur: '#fdf8f6', furDark: '#e7dcd8', belly: '#ffffff',
        snout: '#ffffff', earInner: '#fda4af', gear: '#e11d48', pack: '#15803d'
      },
      bear: {
        fur: '#a16207', furDark: '#854d0e', belly: '#fef3c7',
        snout: '#fde68a', earInner: '#fde68a', gear: '#dc2626', pack: '#166534'
      },
      deer: {
        fur: '#d97706', furDark: '#b45309', belly: '#fef3c7',
        snout: '#fef3c7', earInner: '#fcd34d', gear: '#15803d', pack: '#9a3412'
      }
    };

    function createCharacterSVG(charId = 'fox', mood = 'idle', isWalking = false) {
      const id = CHAR_PALETTES[charId] ? charId : 'fox';
      const p = CHAR_PALETTES[id];
      const classes = [
        'char-svg',
        mood === 'happy' ? 'mood-happy' : '',
        mood === 'oops' ? 'mood-oops' : '',
        isWalking ? 'is-walking' : ''
      ].filter(Boolean).join(' ');

      // Ears / Antlers by character
      let earsMarkup = '';
      if (id === 'fox') {
        earsMarkup = `
          <g class="char-ear-l">
            <polygon points="34,42 22,12 50,30" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.5" stroke-linejoin="round"/>
            <polygon points="34,37 26,18 45,30" fill="${p.earInner}"/>
          </g>
          <g class="char-ear-r">
            <polygon points="86,42 98,12 70,30" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.5" stroke-linejoin="round"/>
            <polygon points="86,37 94,18 75,30" fill="${p.earInner}"/>
          </g>`;
      } else if (id === 'rabbit') {
        earsMarkup = `
          <g class="char-ear-l">
            <ellipse cx="42" cy="18" rx="9" ry="22" transform="rotate(-14 42 18)" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.5"/>
            <ellipse cx="42" cy="19" rx="4.5" ry="15" transform="rotate(-14 42 19)" fill="${p.earInner}"/>
          </g>
          <g class="char-ear-r">
            <ellipse cx="78" cy="18" rx="9" ry="22" transform="rotate(14 78 18)" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.5"/>
            <ellipse cx="78" cy="19" rx="4.5" ry="15" transform="rotate(14 78 19)" fill="${p.earInner}"/>
          </g>`;
      } else if (id === 'bear') {
        earsMarkup = `
          <g class="char-ear-l">
            <circle cx="34" cy="30" r="12" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.5"/>
            <circle cx="34" cy="30" r="6" fill="${p.earInner}"/>
          </g>
          <g class="char-ear-r">
            <circle cx="86" cy="30" r="12" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.5"/>
            <circle cx="86" cy="30" r="6" fill="${p.earInner}"/>
          </g>`;
      } else if (id === 'deer') {
        earsMarkup = `
          <g class="char-ear-l">
            <path d="M44,26 Q38,10 29,8 M39,17 L45,10" fill="none" stroke="#f59e0b" stroke-width="4" stroke-linecap="round"/>
            <ellipse cx="32" cy="35" rx="11" ry="6" transform="rotate(-25 32 35)" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.2"/>
          </g>
          <g class="char-ear-r">
            <path d="M76,26 Q82,10 91,8 M81,17 L75,10" fill="none" stroke="#f59e0b" stroke-width="4" stroke-linecap="round"/>
            <ellipse cx="88" cy="35" rx="11" ry="6" transform="rotate(25 88 35)" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.2"/>
          </g>`;
      }

      // Tail by character
      let tailMarkup = '';
      if (id === 'fox') {
        tailMarkup = `
          <g class="char-tail">
            <path d="M78,92 Q108,82 104,64 Q95,58 84,74" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.5" stroke-linejoin="round"/>
            <circle cx="101" cy="67" r="6.5" fill="#fff7ed"/>
          </g>`;
      } else if (id === 'rabbit' || id === 'bear' || id === 'deer') {
        tailMarkup = `
          <g class="char-tail">
            <circle cx="84" cy="92" r="8" fill="#ffffff" stroke="#4b2e19" stroke-width="2.2"/>
          </g>`;
      }

      // Eyes & Mouth by mood
      let eyesMarkup = '';
      let mouthMarkup = '';
      if (mood === 'happy') {
        eyesMarkup = `
          <path d="M44,53 Q49,47 54,53" fill="none" stroke="#2d1b0e" stroke-width="3" stroke-linecap="round"/>
          <path d="M66,53 Q71,47 76,53" fill="none" stroke="#2d1b0e" stroke-width="3" stroke-linecap="round"/>`;
        mouthMarkup = `<path d="M54,64 Q60,72 66,64 Z" fill="#ef4444" stroke="#4b2e19" stroke-width="2"/>`;
      } else if (mood === 'oops') {
        eyesMarkup = `
          <g class="char-eye-group">
            <circle cx="49" cy="52" r="4.5" fill="#2d1b0e"/><circle cx="47.5" cy="50.5" r="1.5" fill="#fff"/>
            <circle cx="71" cy="52" r="4.5" fill="#2d1b0e"/><circle cx="69.5" cy="50.5" r="1.5" fill="#fff"/>
          </g>`;
        mouthMarkup = `<circle cx="60" cy="66" r="3.5" fill="#4b2e19"/>`;
      } else {
        eyesMarkup = `
          <g class="char-eye-group">
            <circle cx="49" cy="52" r="4.6" fill="#2d1b0e"/><circle cx="47.5" cy="50.3" r="1.7" fill="#fff"/>
            <circle cx="71" cy="52" r="4.6" fill="#2d1b0e"/><circle cx="69.5" cy="50.3" r="1.7" fill="#fff"/>
          </g>`;
        mouthMarkup = `<path d="M55,63 Q60,68 65,63" fill="none" stroke="#4b2e19" stroke-width="2.4" stroke-linecap="round"/>`;
      }

      // Cute spots for deer or cheek markings for fox
      const faceDetail = id === 'fox'
        ? `<path d="M35,55 Q46,56 54,67 L37,68 Z" fill="#fff7ed" opacity="0.9"/>
           <path d="M85,55 Q74,56 66,67 L83,68 Z" fill="#fff7ed" opacity="0.9"/>`
        : id === 'deer'
        ? `<circle cx="43" cy="40" r="2.2" fill="#fef3c7" opacity="0.85"/>
           <circle cx="77" cy="40" r="2.2" fill="#fef3c7" opacity="0.85"/>`
        : '';

      return `
        <svg class="${classes}" viewBox="0 0 120 124" aria-hidden="true">
          <!-- Sparkles when happy -->
          <g class="char-sparkles">
            <path d="M16,24 L19,17 L22,24 L29,27 L22,30 L19,37 L16,30 L9,27 Z" fill="#fbbf24"/>
            <path d="M98,18 L100,13 L102,18 L107,20 L102,22 L100,27 L98,22 L93,20 Z" fill="#f59e0b"/>
          </g>

          <!-- Shadow on ground -->
          <ellipse cx="60" cy="116" rx="26" ry="5.5" fill="rgba(31,77,54,0.18)"/>

          <g class="char-whole">
            ${tailMarkup}

            <!-- Backpack peeking behind -->
            <rect x="33" y="72" width="54" height="28" rx="10" fill="${p.pack}" stroke="#4b2e19" stroke-width="2.3"/>

            <!-- Legs & Boots -->
            <g class="char-leg-l">
              <rect x="44" y="96" width="12" height="16" rx="6" fill="${p.furDark}" stroke="#4b2e19" stroke-width="2.3"/>
              <ellipse cx="49" cy="112" rx="8" ry="4.5" fill="#5c381b"/>
            </g>
            <g class="char-leg-r">
              <rect x="64" y="96" width="12" height="16" rx="6" fill="${p.furDark}" stroke="#4b2e19" stroke-width="2.3"/>
              <ellipse cx="71" cy="112" rx="8" ry="4.5" fill="#5c381b"/>
            </g>

            <!-- Arms -->
            <g class="char-arm-l">
              <rect x="27" y="73" width="12" height="22" rx="6" transform="rotate(18 33 75)" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.3"/>
            </g>
            <g class="char-arm-r">
              <rect x="81" y="73" width="12" height="22" rx="6" transform="rotate(-18 87 75)" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.3"/>
            </g>

            <!-- Body -->
            <ellipse cx="60" cy="87" rx="22" ry="19" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.5"/>
            <ellipse cx="60" cy="89" rx="13" ry="13" fill="${p.belly}"/>

            <!-- Explorer Scarf -->
            <path d="M40,71 Q60,80 80,71 L76,79 Q60,86 44,79 Z" fill="${p.gear}" stroke="#4b2e19" stroke-width="2"/>

            <!-- Head Group -->
            <g class="char-head">
              ${earsMarkup}
              <ellipse cx="60" cy="51" rx="27" ry="23" fill="${p.fur}" stroke="#4b2e19" stroke-width="2.5"/>
              ${faceDetail}
              <!-- Explorer Cap -->
              <path d="M43,31 Q60,21 77,31 Z" fill="${p.gear}" stroke="#4b2e19" stroke-width="2"/>
              <rect x="40" y="29" width="40" height="5" rx="2.5" fill="#fbbf24" stroke="#4b2e19" stroke-width="1.8"/>

              <!-- Snout & Cheeks -->
              <ellipse cx="60" cy="61" rx="12" ry="9" fill="${p.snout}"/>
              <ellipse cx="41" cy="59" rx="4.5" ry="2.8" fill="#fb7185" opacity="0.5"/>
              <ellipse cx="79" cy="59" rx="4.5" ry="2.8" fill="#fb7185" opacity="0.5"/>
              ${eyesMarkup}
              <ellipse cx="60" cy="57" rx="4.2" ry="3" fill="#2d1b0e"/>
              ${mouthMarkup}
            </g>
          </g>
        </svg>
      `;
    }

    // Render welcome character previews immediately
    document.querySelectorAll('[data-char-preview]').forEach(el => {
      el.innerHTML = createCharacterSVG(el.dataset.charPreview, 'idle', false);
    });

    // =========================================================
    // 2. AUDIO SYNTHESIZER (Web Audio API)
    // =========================================================
    const SoundFX = {
      enabled: true,
      ctx: null,
      ensureCtx() {
        if (!this.enabled) return null;
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === 'suspended') {
          this.ctx.resume().catch(() => {});
        }
        return this.ctx;
      },
      tone(freq, duration, type = 'sine', delay = 0, vol = 0.14) {
        const ctx = this.ensureCtx();
        if (!ctx) return;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, ctx.currentTime + delay);
        gain.gain.setValueAtTime(0.001, ctx.currentTime + delay);
        gain.gain.exponentialRampToValueAtTime(vol, ctx.currentTime + delay + 0.02);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + delay + duration);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(ctx.currentTime + delay);
        osc.stop(ctx.currentTime + delay + duration + 0.02);
      },
      click() { this.tone(520, 0.07, 'triangle', 0, 0.08); },
      correct() {
        this.tone(523.25, 0.14, 'triangle', 0, 0.14);
        this.tone(659.25, 0.14, 'triangle', 0.09, 0.14);
        this.tone(783.99, 0.22, 'triangle', 0.18, 0.15);
      },
      wrong() {
        this.tone(240, 0.16, 'sawtooth', 0, 0.07);
        this.tone(195, 0.22, 'sawtooth', 0.12, 0.07);
      },
      win() {
        [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => {
          this.tone(f, 0.25, 'triangle', i * 0.11, 0.15);
        });
      }
    };

    // =========================================================
    // 3. CURRICULUM STAGES METADATA (ป.2 บทที่ 6 การหาร)
    // =========================================================
    const STAGES = [
      {
        id: 1,
        title: 'ด่าน 1: ทุ่งหญ้าแบ่งปัน',
        topic: 'ความหมายของการหาร (แบ่งเป็นกลุ่มเท่าๆ กัน)',
        icon: '🌾',
        badgeIcon: '🍀',
        badgeName: 'ใบโคลเวอร์แห่งการแบ่งปัน'
      },
      {
        id: 2,
        title: 'ด่าน 2: สะพานไม้สายสัมพันธ์',
        topic: 'ความสัมพันธ์ของการคูณและการหาร (หารลงตัว)',
        icon: '🌉',
        badgeIcon: '🍄',
        badgeName: 'เห็ดวิเศษสายสัมพันธ์'
      },
      {
        id: 3,
        title: 'ด่าน 3: ลำธารเจ้ากบ',
        topic: 'การหารไม่ลงตัว (หาผลหารและเศษ)',
        icon: '🏞️',
        badgeIcon: '🐟',
        badgeName: 'ปลาสายรุ้งแห่งลำธาร'
      },
      {
        id: 4,
        title: 'ด่าน 4: ถ้ำนักสำรวจ',
        topic: 'หาตัวไม่ทราบค่า & เปรียบเทียบผลหาร',
        icon: '🪨',
        badgeIcon: '🧭',
        badgeName: 'เข็มทิศนักคณิตศาสตร์'
      },
      {
        id: 5,
        title: 'ด่าน 5: ยอดเขาพิชิตโจทย์',
        topic: 'โจทย์ปัญหาการหารในป่าธรรมชาติ',
        icon: '⛰️',
        badgeIcon: '🏆',
        badgeName: 'มงกุฎผู้พิชิตยอดเขา'
      }
    ];

    const NATURE_ITEMS = [
      { emoji: '🌰', name: 'ลูกโอ๊ก', unit: 'ลูก', container: 'ตะกร้า', cUnit: 'ใบ' },
      { emoji: '🍓', name: 'สตรอว์เบอร์รีป่า', unit: 'ผล', container: 'จานใบไม้', cUnit: 'ใบ' },
      { emoji: '🍄', name: 'เห็ดหอม', unit: 'ดอก', container: 'กระเช้า', cUnit: 'ใบ' },
      { emoji: '🍎', name: 'แอปเปิลป่า', unit: 'ผล', container: 'ถุงผ้า', cUnit: 'ใบ' },
      { emoji: '🌸', name: 'ดอกไม้ป่า', unit: 'ดอก', container: 'แจกัน', cUnit: 'ใบ' },
      { emoji: '🐟', name: 'ปลาลำธาร', unit: 'ตัว', container: 'ถังไม้', cUnit: 'ใบ' }
    ];

    // =========================================================
    // 4. RANDOM QUESTION GENERATORS
    // =========================================================
    const randInt = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;
    const pick = (arr) => arr[Math.floor(Math.random() * arr.length)];
    const shuffle = (arr) => {
      const a = [...arr];
      for (let i = a.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [a[i], a[j]] = [a[j], a[i]];
      }
      return a;
    };

    function makeNumericChoices(correct, minVal = 1, maxVal = 81) {
      const set = new Set([correct]);
      const offsets = [-3, -2, -1, 1, 2, 3, 4, -4];
      while (set.size < 4) {
        const cand = correct + pick(offsets);
        if (cand >= minVal && cand <= maxVal) set.add(cand);
        else set.add(randInt(minVal, Math.min(maxVal, correct + 6)));
      }
      return shuffle([...set]);
    }

    function buildQuestionSet(stageId) {
      const qs = [];
      const usedKeys = new Set();

      while (qs.length < 5) {
        let q = null;
        if (stageId === 1) q = genStage1(qs.length);
        else if (stageId === 2) q = genStage2(qs.length);
        else if (stageId === 3) q = genStage3();
        else if (stageId === 4) q = genStage4(qs.length);
        else q = genStage5(qs.length);

        if (!usedKeys.has(q.key)) {
          usedKeys.add(q.key);
          qs.push(q);
        }
      }
      return qs;
    }

    function genStage1(idx) {
      const item = pick(NATURE_ITEMS);
      const groups = randInt(2, 5);
      const perGroup = randInt(2, 6);
      const total = groups * perGroup;
      const mode = idx % 2;

      if (mode === 0) {
        const choices = makeNumericChoices(perGroup, 1, 10);
        return {
          key: `s1-m0-${total}-${groups}`,
          chip: 'ความหมายของการหาร (แบ่งเท่าๆ กัน)',
          type: 'choice',
          prompt: `มี${item.name} ${total} ${item.unit} แบ่งใส่${item.container} ${groups} ${item.cUnit} ใบละเท่าๆ กัน จะได้${item.container}ละกี่${item.unit}?`,
          visual: { mode: 'groups', emoji: item.emoji, groups, perGroup, label: item.container },
          equation: `${total} ÷ ${groups} = <span class="blank-slot">?</span>`,
          choices: choices.map(v => ({ label: `${v} ${item.unit}`, value: v })),
          correct: perGroup,
          helper: { total, divisor: groups, emoji: item.emoji, text: `ลองนับ${item.name}ในแต่ละ${item.container}ด้านบนดูนะ` },
          explain: `แบ่ง ${total} เป็น ${groups} กลุ่มเท่าๆ กัน ได้กลุ่มละ ${perGroup} ${item.unit} (${total} ÷ ${groups} = ${perGroup})`
        };
      } else {
        const correctExpr = `${total} ÷ ${perGroup} = ${groups}`;
        const distractors = new Set([correctExpr]);
        distractors.add(`${total} × ${perGroup} = ${total * perGroup}`);
        distractors.add(`${total} − ${perGroup} = ${total - perGroup}`);
        distractors.add(`${groups} ÷ ${perGroup} = ${Math.max(1, Math.floor(groups / perGroup))}`);
        while (distractors.size < 4) {
          distractors.add(`${total} ÷ ${perGroup + 1} = ${groups}`);
        }
        return {
          key: `s1-m1-${total}-${perGroup}`,
          chip: 'เขียนประโยคสัญลักษณ์การหาร',
          type: 'choice',
          prompt: `มี${item.name} ${total} ${item.unit} จัดเป็นกลุ่ม กลุ่มละ ${perGroup} ${item.unit} ได้ ${groups} กลุ่ม เขียนเป็นประโยคสัญลักษณ์การหารได้อย่างไร?`,
          visual: { mode: 'groups', emoji: item.emoji, groups, perGroup, label: 'กลุ่ม' },
          equation: '',
          choices: shuffle([...distractors]).map(s => ({ label: s, value: s })),
          correct: correctExpr,
          helper: { total, divisor: perGroup, emoji: item.emoji, text: `การหารเขียนเป็น “จำนวนทั้งหมด ÷ จำนวนในแต่ละกลุ่ม = จำนวนกลุ่ม”` },
          explain: `มีทั้งหมด ${total} จัดกลุ่มละ ${perGroup} ได้ ${groups} กลุ่ม เขียนเป็นประโยคสัญลักษณ์ได้ว่า ${correctExpr}`
        };
      }
    }

    function genStage2(idx) {
      const divisor = randInt(2, 9);
      const quotient = randInt(2, 9);
      const dividend = divisor * quotient;
      const item = pick(NATURE_ITEMS);
      const choices = makeNumericChoices(quotient, 1, 10);

      if (idx % 2 === 0) {
        return {
          key: `s2-rel-${dividend}-${divisor}`,
          chip: 'ความสัมพันธ์ของการคูณและการหาร',
          type: 'choice',
          prompt: `ใช้สูตรคูณช่วยหาคำตอบ: ถ้า ${divisor} × ${quotient} = ${dividend} แล้ว ${dividend} ÷ ${divisor} เท่ากับเท่าไร?`,
          equation: `${dividend} ÷ ${divisor} = <span class="blank-slot">?</span>`,
          choices: choices.map(v => ({ label: `${v}`, value: v })),
          correct: quotient,
          helper: { total: dividend, divisor, emoji: item.emoji, text: `คิดย้อนกลับ: ${divisor} คูณกับจำนวนใดได้ ${dividend}?` },
          explain: `เพราะ ${divisor} × ${quotient} = ${dividend} ดังนั้น ${dividend} ÷ ${divisor} = ${quotient}`
        };
      } else {
        return {
          key: `s2-div-${dividend}-${divisor}`,
          chip: 'การหารลงตัว (สูตรคูณแม่ ' + divisor + ')',
          type: 'choice',
          prompt: `หาผลหารให้ถูกต้องเพื่อข้ามสะพานไม้!`,
          equation: `${dividend} ÷ ${divisor} = <span class="blank-slot">?</span>`,
          choices: choices.map(v => ({ label: `${v}`, value: v })),
          correct: quotient,
          helper: { total: dividend, divisor, emoji: item.emoji, text: `ท่องสูตรคูณแม่ ${divisor}: ${divisor} คูณอะไรได้ ${dividend}` },
          explain: `${divisor} × ${quotient} = ${dividend} ดังนั้น ${dividend} ÷ ${divisor} = ${quotient}`
        };
      }
    }

    function genStage3() {
      const divisor = randInt(3, 8);
      const quotient = randInt(2, 7);
      const rem = randInt(1, divisor - 1);
      const dividend = divisor * quotient + rem;
      const item = pick(NATURE_ITEMS);

      return {
        key: `s3-rem-${dividend}-${divisor}`,
        chip: 'การหารไม่ลงตัว (มีเศษ)',
        type: 'remainder',
        prompt: `มี${item.name} ${dividend} ${item.unit} จัดใส่${item.container} ใบละ ${divisor} ${item.unit} จะได้กี่${item.container} และเหลือเศษกี่${item.unit}?`,
        visual: { mode: 'remainder', emoji: item.emoji, groups: quotient, perGroup: divisor, rem, label: item.container },
        equation: `${dividend} ÷ ${divisor} = <span class="blank-slot" id="slot-q">?</span> เศษ <span class="blank-slot" id="slot-r">?</span>`,
        divisor,
        correctQ: quotient,
        correctR: rem,
        helper: { total: dividend, divisor, emoji: item.emoji, text: `หาผลคูณแม่ ${divisor} ที่ใกล้ ${dividend} แต่ไม่เกิน ${dividend}: ${divisor} × ${quotient} = ${divisor * quotient}` },
        explain: `จัดได้ ${quotient} กลุ่ม (${divisor} × ${quotient} = ${divisor * quotient}) เหลืออีก ${dividend} − ${divisor * quotient} = ${rem} จึงตอบ ${quotient} เศษ ${rem}`
      };
    }

    function genStage4(idx) {
      if (idx % 2 === 0) {
        const a = randInt(2, 9);
        const b = randInt(2, 9);
        const total = a * b;
        const askDividend = idx === 0;

        if (askDividend) {
          const choices = makeNumericChoices(total, 4, 81);
          return {
            key: `s4-unk-div-${total}-${a}`,
            chip: 'หาค่าของตัวไม่ทราบค่า',
            type: 'choice',
            prompt: `จำนวนใดเอ่ย? หารด้วย ${a} แล้วได้เท่ากับ ${b}`,
            equation: `<span class="blank-slot">□</span> ÷ ${a} = ${b}`,
            choices: choices.map(v => ({ label: `${v}`, value: v })),
            correct: total,
            helper: { total, divisor: a, emoji: '💎', text: `คิดย้อนกลับด้วยการคูณ: ${a} × ${b} = □` },
            explain: `หาตัวตั้งโดยนำผลหารมาคูณกับตัวหาร: ${a} × ${b} = ${total} (ตรวจคำตอบ: ${total} ÷ ${a} = ${b})`
          };
        } else {
          const choices = makeNumericChoices(a, 2, 9);
          return {
            key: `s4-unk-dvs-${total}-${a}`,
            chip: 'หาค่าของตัวไม่ทราบค่า',
            type: 'choice',
            prompt: `${total} หารด้วยจำนวนใด จึงจะได้ผลหารเท่ากับ ${b}?`,
            equation: `${total} ÷ <span class="blank-slot">□</span> = ${b}`,
            choices: choices.map(v => ({ label: `${v}`, value: v })),
            correct: a,
            helper: { total, divisor: b, emoji: '💎', text: `คิดว่า ${b} คูณกับอะไรได้ ${total}` },
            explain: `เพราะ ${b} × ${a} = ${total} ดังนั้น ${total} ÷ ${a} = ${b} (คำตอบคือ ${a})`
          };
        }
      } else {
        const mode = randInt(0, 2);
        let leftStr, rightStr, leftVal, rightVal, explainText;

        if (mode === 0) {
          const d1 = pick([2, 3, 4]);
          const d2 = d1 * 2;
          const mult = randInt(2, 4);
          const total = d2 * mult;
          const flip = Math.random() > 0.5;
          leftStr = flip ? `${total} ÷ ${d2}` : `${total} ÷ ${d1}`;
          rightStr = flip ? `${total} ÷ ${d1}` : `${total} ÷ ${d2}`;
          leftVal = flip ? total / d2 : total / d1;
          rightVal = flip ? total / d1 : total / d2;
          explainText = `ตัวตั้งเท่ากัน (${total}) ตัวหารยิ่งมาก ผลหารยิ่งน้อย: ${leftStr} = ${leftVal} และ ${rightStr} = ${rightVal}`;
        } else if (mode === 1) {
          const ans = randInt(3, 8);
          const d1 = randInt(2, 5);
          let d2 = randInt(2, 6);
          if (d2 === d1) d2++;
          leftStr = `${ans * d1} ÷ ${d1}`;
          rightStr = `${ans * d2} ÷ ${d2}`;
          leftVal = ans;
          rightVal = ans;
          explainText = `ทั้งสองข้างมีผลหารเท่ากันคือ ${ans} (${leftStr} = ${ans} และ ${rightStr} = ${ans})`;
        } else {
          const div = randInt(3, 6);
          const q1 = randInt(2, 5);
          const q2 = q1 + randInt(1, 3);
          const flip = Math.random() > 0.5;
          leftStr = flip ? `${q2 * div} ÷ ${div}` : `${q1 * div} ÷ ${div}`;
          rightStr = flip ? `${q1 * div} ÷ ${div}` : `${q2 * div} ÷ ${div}`;
          leftVal = flip ? q2 : q1;
          rightVal = flip ? q1 : q2;
          explainText = `${leftStr} = ${leftVal} ส่วน ${rightStr} = ${rightVal}`;
        }

        const sym = leftVal > rightVal ? '>' : leftVal < rightVal ? '<' : '=';
        return {
          key: `s4-cmp-${leftStr}-${rightStr}`,
          chip: 'ความรู้สึกเชิงจำนวน (เปรียบเทียบผลหาร)',
          type: 'compare',
          prompt: `เลือกเครื่องหมายที่ถูกต้องเติมลงในช่องว่าง`,
          equation: `${leftStr} <span class="blank-slot">?</span> ${rightStr}`,
          choices: [
            { label: '> (มากกว่า)', value: '>' },
            { label: '= (เท่ากับ)', value: '=' },
            { label: '< (น้อยกว่า)', value: '<' }
          ],
          correct: sym,
          helper: { total: 0, divisor: 1, emoji: '⚖️', text: `ลองหาผลหารของฝั่งซ้ายและฝั่งขวาเทียบกันดูนะ` },
          explain: explainText
        };
      }
    }

    function genStage5(idx) {
      const scenariosExact = [
        () => {
          const d = randInt(3, 7), q = randInt(3, 8), t = d * q;
          return {
            key: `s5-w1-${t}-${d}`,
            prompt: `เจ้าหน้าที่ป่าไม้เก็บกล้าไม้ได้ ${t} ต้น นำไปปลูกเป็นแถว แถวละ ${d} ต้น จะปลูกได้ทั้งหมดกี่แถว?`,
            emoji: '🌱', unit: 'แถว', total: t, divisor: d, ans: q,
            explain: `ประโยคสัญลักษณ์ ${t} ÷ ${d} = ${q} ดังนั้นจะปลูกได้ ${q} แถว`
          };
        },
        () => {
          const d = randInt(2, 6), q = randInt(4, 9), t = d * q;
          return {
            key: `s5-w2-${t}-${d}`,
            prompt: `พี่หมีเก็บน้ำผึ้งได้ ${t} ขวด ต้องการแบ่งให้น้องกระต่าย ${d} ตัว ตัวละเท่าๆ กัน น้องกระต่ายจะได้คนละกี่ขวด?`,
            emoji: '🍯', unit: 'ขวด', total: t, divisor: d, ans: q,
            explain: `ประโยคสัญลักษณ์ ${t} ÷ ${d} = ${q} น้องกระต่ายจะได้คนละ ${q} ขวด`
          };
        },
        () => {
          const d = randInt(4, 8), q = randInt(2, 7), t = d * q;
          return {
            key: `s5-w3-${t}-${d}`,
            prompt: `นักเดินป่า ${d} คน ช่วยกันแบ่งขนมปัง ${t} ชิ้น ให้ทุกคนได้เท่ากัน จะได้คนละกี่ชิ้น?`,
            emoji: '🥐', unit: 'ชิ้น', total: t, divisor: d, ans: q,
            explain: `ประโยคสัญลักษณ์ ${t} ÷ ${d} = ${q} จะได้คนละ ${q} ชิ้น`
          };
        }
      ];

      if (idx < 3) {
        const s = scenariosExact[idx % scenariosExact.length]();
        const choices = makeNumericChoices(s.ans, 1, 12);
        return {
          key: s.key,
          chip: 'โจทย์ปัญหาการหาร (ลงตัว)',
          type: 'choice',
          prompt: s.prompt,
          equation: `${s.total} ÷ ${s.divisor} = <span class="blank-slot">?</span>`,
          choices: choices.map(v => ({ label: `${v} ${s.unit}`, value: v })),
          correct: s.ans,
          helper: { total: s.total, divisor: s.divisor, emoji: s.emoji, text: `นำ ${s.total} หารด้วย ${s.divisor} (ท่องสูตรคูณแม่ ${s.divisor})` },
          explain: s.explain
        };
      } else {
        const d = randInt(3, 6);
        const q = randInt(2, 6);
        const r = randInt(1, d - 1);
        const t = d * q + r;
        const item = pick(NATURE_ITEMS);
        return {
          key: `s5-rem-${t}-${d}`,
          chip: 'โจทย์ปัญหาการหาร (มีเศษ)',
          type: 'remainder',
          prompt: `นักสำรวจเก็บ${item.name}ได้ ${t} ${item.unit} จัดใส่${item.container} ใบละ ${d} ${item.unit} จะจัดได้กี่${item.container} และเหลือเศษกี่${item.unit}?`,
          visual: null,
          equation: `${t} ÷ ${d} = <span class="blank-slot" id="slot-q">?</span> เศษ <span class="blank-slot" id="slot-r">?</span>`,
          divisor: d,
          correctQ: q,
          correctR: r,
          helper: { total: t, divisor: d, emoji: item.emoji, text: `จัดกลุ่มละ ${d} ดูว่าจัดได้กี่กลุ่มเต็ม และเหลือกี่ชิ้น` },
          explain: `${d} × ${q} = ${d * q} เหลือเศษ ${t} − ${d * q} = ${r} ดังนั้นจัดได้ ${q} ${item.container} เหลือเศษ ${r} ${item.unit}`
        };
      }
    }

    // =========================================================
    // 5. GAME STATE & PERSISTENCE
    // =========================================================
    const SAVE_KEY = 'forestMathP2_save_v1';
    const EMOJI_TO_CHAR = { '🦊': 'fox', '🐰': 'rabbit', '🐻': 'bear', '🦌': 'deer' };
    const defaultState = {
      name: 'นักสำรวจน้อย',
      avatar: 'fox',
      unlockedStage: 1,
      stars: { 1: 0, 2: 0, 3: 0, 4: 0, 5: 0 },
      badges: []
    };

    let saveState = loadSave();
    let currentSession = null;

    function loadSave() {
      try {
        const raw = localStorage.getItem(SAVE_KEY);
        if (!raw) return structuredClone(defaultState);
        const parsed = { ...structuredClone(defaultState), ...JSON.parse(raw) };
        if (EMOJI_TO_CHAR[parsed.avatar]) parsed.avatar = EMOJI_TO_CHAR[parsed.avatar];
        if (!CHAR_PALETTES[parsed.avatar]) parsed.avatar = 'fox';
        return parsed;
      } catch {
        return structuredClone(defaultState);
      }
    }
    function persistSave() {
      try {
        localStorage.setItem(SAVE_KEY, JSON.stringify(saveState));
      } catch {}
    }

    // =========================================================
    // 6. NAVIGATION & UI RENDERERS
    // =========================================================
    function showScreen(id) {
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      document.getElementById(id).classList.add('active');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    document.querySelectorAll('.avatar-option').forEach(btn => {
      btn.addEventListener('click', () => {
        SoundFX.click();
        document.querySelectorAll('.avatar-option').forEach(b => b.classList.remove('selected'));
        btn.classList.add('selected');
        saveState.avatar = btn.dataset.char;
      });
    });

    if (saveState.name && saveState.name !== defaultState.name) {
      document.getElementById('player-name-input').value = saveState.name;
    }
    document.querySelectorAll('.avatar-option').forEach(b => {
      b.classList.toggle('selected', b.dataset.char === saveState.avatar);
    });

    document.getElementById('btn-start-adventure').addEventListener('click', () => {
      SoundFX.click();
      const inputName = document.getElementById('player-name-input').value.trim();
      saveState.name = inputName || 'นักสำรวจน้อย';
      persistSave();
      renderMap();
      showScreen('screen-map');
    });

    document.getElementById('btn-change-player').addEventListener('click', () => {
      SoundFX.click();
      showScreen('screen-welcome');
    });

    document.getElementById('btn-sound-toggle').addEventListener('click', (e) => {
      SoundFX.enabled = !SoundFX.enabled;
      e.target.textContent = SoundFX.enabled ? '🔊 เสียงเปิด' : '🔇 เสียงปิด';
      if (SoundFX.enabled) SoundFX.click();
    });

    document.getElementById('btn-unlock-all').addEventListener('click', () => {
      SoundFX.click();
      saveState.unlockedStage = 5;
      persistSave();
      renderMap();
    });

    document.getElementById('btn-reset-save').addEventListener('click', () => {
      if (confirm('ต้องการล้างดาวและตราทั้งหมดเพื่อเริ่มเล่นใหม่ใช่ไหม?')) {
        saveState = structuredClone(defaultState);
        persistSave();
        renderMap();
      }
    });

    function renderMap() {
      document.getElementById('hud-avatar').innerHTML = createCharacterSVG(saveState.avatar, 'idle', false);
      document.getElementById('hud-name').textContent = saveState.name;
      const totalStars = Object.values(saveState.stars).reduce((a, b) => a + b, 0);
      document.getElementById('hud-stars').textContent = totalStars;

      const list = document.getElementById('trail-list');
      list.innerHTML = '';

      STAGES.forEach(st => {
        const unlocked = st.id <= saveState.unlockedStage;
        const isCurrent = st.id === saveState.unlockedStage;
        const starsCount = saveState.stars[st.id] || 0;
        const starText = '⭐'.repeat(starsCount) + '☆'.repeat(3 - starsCount);

        const node = document.createElement('div');
        node.className = `stage-node ${unlocked ? 'unlocked' : 'locked'} ${isCurrent ? 'current' : ''}`;
        node.innerHTML = `
          <div class="stage-icon-circle">
            <span class="stage-num-tag">ด่าน ${st.id}</span>
            ${unlocked ? st.icon : '🔒'}
          </div>
          <div class="stage-info">
            <div class="stage-title">
              ${st.title}
              ${isCurrent ? `<span class="hiker-here-pill"><span class="hiker-mini-svg">${createCharacterSVG(saveState.avatar, 'idle', true)}</span> อยู่ตรงนี้</span>` : ''}
            </div>
            <div class="stage-desc">${st.topic}</div>
            <div class="stage-stars">${starText}</div>
          </div>
          <button class="btn ${unlocked ? 'btn-primary' : 'btn-ghost'}" ${unlocked ? '' : 'disabled'}>
            ${unlocked ? (starsCount > 0 ? 'เล่นซ้ำ 🥾' : 'ลุยเลย! 🥾') : 'ล็อกอยู่'}
          </button>
        `;
        if (unlocked) {
          node.querySelector('button').addEventListener('click', () => {
            SoundFX.click();
            startStage(st.id);
          });
        }
        list.appendChild(node);
      });
    }

    document.getElementById('btn-open-badges').addEventListener('click', () => {
      SoundFX.click();
      const grid = document.getElementById('modal-badges-grid');
      grid.innerHTML = '';
      STAGES.forEach(st => {
        const has = saveState.badges.includes(st.id);
        const tile = document.createElement('div');
        tile.className = `badge-tile ${has ? '' : 'locked'}`;
        tile.innerHTML = `
          <div style="font-size:2.4rem;">${has ? st.badgeIcon : '❓'}</div>
          <div style="font-weight:700; font-size:0.95rem; margin-top:4px; color:var(--forest-dark);">${st.badgeName}</div>
          <div style="font-size:0.8rem; color:var(--text-muted);">${has ? 'เก็บได้แล้ว!' : `ผ่านด่าน ${st.id} เพื่อปลดล็อก`}</div>
        `;
        grid.appendChild(tile);
      });
      document.getElementById('modal-badges').classList.add('open');
    });
    document.getElementById('btn-close-badges').addEventListener('click', () => {
      SoundFX.click();
      document.getElementById('modal-badges').classList.remove('open');
    });
    document.getElementById('modal-badges').addEventListener('click', (e) => {
      if (e.target.id === 'modal-badges') e.target.classList.remove('open');
    });

    // =========================================================
    // 7. GAMEPLAY ENGINE
    // =========================================================
    function setMascotMood(mood, speech) {
      const slot = document.getElementById('mascot-buddy-slot');
      slot.innerHTML = createCharacterSVG(saveState.avatar, mood, false);
      document.getElementById('mascot-speech-tag').textContent = speech;
    }

    function startStage(stageId) {
      const stageMeta = STAGES.find(s => s.id === stageId);
      currentSession = {
        stageId,
        stageMeta,
        questions: buildQuestionSet(stageId),
        index: 0,
        firstTryCorrect: 0,
        mistakesOnCurrent: 0,
        answeredCorrectly: false,
        selQ: null,
        selR: null
      };

      document.getElementById('game-stage-title').textContent = stageMeta.title;
      document.getElementById('hike-walker').innerHTML = createCharacterSVG(saveState.avatar, 'idle', true);
      showScreen('screen-game');
      renderCurrentQuestion();
    }

    document.getElementById('btn-back-map').addEventListener('click', () => {
      SoundFX.click();
      renderMap();
      showScreen('screen-map');
    });

    function updateHikeTrack() {
      const idx = currentSession.index;
      const done = currentSession.answeredCorrectly;
      const dots = document.querySelectorAll('#hike-track .hike-step-dot[data-step]');
      dots.forEach((dot, i) => {
        dot.classList.remove('done', 'active');
        if (i < idx || (i === idx && done)) dot.classList.add('done');
        else if (i === idx) dot.classList.add('active');
      });
      const stepPos = done ? idx + 1 : idx;
      const pct = Math.min(95, 6 + stepPos * 18);
      document.getElementById('hike-walker').style.left = pct + '%';
      document.getElementById('hike-walker').innerHTML = createCharacterSVG(
        saveState.avatar,
        done ? 'happy' : 'idle',
        true
      );
      document.getElementById('hike-track-fill').style.width = Math.min(100, stepPos * 20) + '%';
      document.getElementById('game-score-pill').textContent = `ข้อที่ ${idx + 1} / 5`;
    }

    function renderCurrentQuestion() {
      const q = currentSession.questions[currentSession.index];
      currentSession.mistakesOnCurrent = 0;
      currentSession.answeredCorrectly = false;
      currentSession.selQ = null;
      currentSession.selR = null;

      updateHikeTrack();
      setMascotMood('idle', 'ลุยกันเลย!');

      document.getElementById('q-type-chip').textContent = q.chip;
      document.getElementById('q-prompt').textContent = q.prompt;
      document.getElementById('q-attempts-info').textContent = '';

      const visArea = document.getElementById('q-visual-area');
      visArea.innerHTML = '';
      if (q.visual) {
        const stageDiv = document.createElement('div');
        stageDiv.className = 'visual-stage';
        for (let g = 0; g < q.visual.groups; g++) {
          const box = document.createElement('div');
          box.className = 'visual-group-basket';
          box.innerHTML = `
            <div class="visual-group-items">${q.visual.emoji.repeat(q.visual.perGroup)}</div>
            <div class="visual-group-label">${q.visual.label}ที่ ${g + 1}</div>
          `;
          stageDiv.appendChild(box);
        }
        if (q.visual.mode === 'remainder' && q.visual.rem > 0) {
          const remBox = document.createElement('div');
          remBox.className = 'visual-group-basket visual-leftover-basket';
          remBox.innerHTML = `
            <div class="visual-group-items">${q.visual.emoji.repeat(q.visual.rem)}</div>
            <div class="visual-group-label">เหลืออยู่ (เศษ)</div>
          `;
          stageDiv.appendChild(remBox);
        }
        visArea.appendChild(stageDiv);
      }

      const eqArea = document.getElementById('q-equation-area');
      eqArea.innerHTML = q.equation ? `<div class="math-equation-box">${q.equation}</div>` : '';

      const helperPanel = document.getElementById('helper-panel');
      helperPanel.classList.remove('visible');
      helperPanel.innerHTML = '';
      document.getElementById('feedback-box').classList.remove('visible', 'ok', 'err');

      const interArea = document.getElementById('q-interactive-area');
      interArea.innerHTML = '';

      if (q.type === 'choice' || q.type === 'compare') {
        const grid = document.createElement('div');
        grid.className = `choices-grid ${q.type === 'compare' ? 'cols-3' : ''}`;
        q.choices.forEach(ch => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'choice-btn';
          btn.textContent = ch.label;
          btn.addEventListener('click', () => handleChoiceAnswer(btn, ch.value, q));
          grid.appendChild(btn);
        });
        interArea.appendChild(grid);
      } else if (q.type === 'remainder') {
        const builder = document.createElement('div');
        builder.className = 'remainder-builder';

        let qPills = '';
        for (let i = 1; i <= 9; i++) {
          qPills += `<button type="button" class="num-pill" data-q="${i}">${i}</button>`;
        }
        let rPills = '';
        for (let i = 1; i < q.divisor; i++) {
          rPills += `<button type="button" class="num-pill" data-r="${i}">${i}</button>`;
        }

        builder.innerHTML = `
          <div class="picker-row">
            <span class="picker-label">1) เลือกผลหาร (จัดได้กี่กลุ่ม):</span>
            <div class="num-pills" id="q-pills">${qPills}</div>
          </div>
          <div class="picker-row">
            <span class="picker-label">2) เลือกเศษ (เหลือกี่ชิ้น):</span>
            <div class="num-pills" id="r-pills">${rPills}</div>
          </div>
          <div style="text-align:center; margin-top:10px;">
            <button type="button" id="btn-submit-rem" class="btn btn-amber" disabled>✅ ตรวจคำตอบ</button>
          </div>
        `;
        interArea.appendChild(builder);

        const submitBtn = builder.querySelector('#btn-submit-rem');
        builder.querySelectorAll('[data-q]').forEach(p => {
          p.addEventListener('click', () => {
            SoundFX.click();
            builder.querySelectorAll('[data-q]').forEach(x => x.classList.remove('selected'));
            p.classList.add('selected');
            currentSession.selQ = Number(p.dataset.q);
            const slotQ = document.getElementById('slot-q');
            if (slotQ) slotQ.textContent = currentSession.selQ;
            submitBtn.disabled = !(currentSession.selQ !== null && currentSession.selR !== null);
          });
        });
        builder.querySelectorAll('[data-r]').forEach(p => {
          p.addEventListener('click', () => {
            SoundFX.click();
            builder.querySelectorAll('[data-r]').forEach(x => x.classList.remove('selected'));
            p.classList.add('selected');
            currentSession.selR = Number(p.dataset.r);
            const slotR = document.getElementById('slot-r');
            if (slotR) slotR.textContent = currentSession.selR;
            submitBtn.disabled = !(currentSession.selQ !== null && currentSession.selR !== null);
          });
        });

        submitBtn.addEventListener('click', () => handleRemainderAnswer(q));
      }
    }

    function handleChoiceAnswer(btnEl, val, q) {
      if (currentSession.answeredCorrectly) return;

      if (val === q.correct) {
        SoundFX.correct();
        btnEl.classList.add('correct');
        document.querySelectorAll('.choice-btn').forEach(b => b.disabled = true);
        if (currentSession.mistakesOnCurrent === 0) currentSession.firstTryCorrect++;
        currentSession.answeredCorrectly = true;
        updateHikeTrack();
        setMascotMood('happy', 'เย้! เก่งจัง!');
        showFeedback(true, 'เก่งมาก! ถูกต้องแล้ว 🌟', q.explain);
      } else {
        SoundFX.wrong();
        btnEl.classList.add('wrong');
        btnEl.disabled = true;
        currentSession.mistakesOnCurrent++;
        setMascotMood('oops', 'เอ๊ะ ลองใหม่นะ');
        document.getElementById('q-attempts-info').textContent = 'ลองเลือกใหม่อีกครั้งนะ หรือกดดูตัวช่วยได้!';
        showFeedback(false, 'เอ๊ะ ยังไม่ใช่นะ ลองคิดดูใหม่อีกนิด 🌿', q.helper.text, false);
      }
    }

    function handleRemainderAnswer(q) {
      if (currentSession.answeredCorrectly) return;
      const isOk = currentSession.selQ === q.correctQ && currentSession.selR === q.correctR;

      if (isOk) {
        SoundFX.correct();
        if (currentSession.mistakesOnCurrent === 0) currentSession.firstTryCorrect++;
        currentSession.answeredCorrectly = true;
        document.querySelectorAll('.num-pill').forEach(p => p.disabled = true);
        document.getElementById('btn-submit-rem').disabled = true;
        updateHikeTrack();
        setMascotMood('happy', 'เก่งสุดๆ!');
        showFeedback(true, 'ถูกต้องเป๊ะเลย! 🌟', q.explain);
      } else {
        SoundFX.wrong();
        currentSession.mistakesOnCurrent++;
        setMascotMood('oops', 'ลองนับอีกทีนะ');
        let hintMsg = q.helper.text;
        if (currentSession.selQ === q.correctQ) {
          hintMsg = `ผลหาร ${q.correctQ} ถูกแล้ว! ลองนับเศษที่เหลือดูใหม่อีกทีนะ`;
        }
        showFeedback(false, 'ยังไม่ตรง ลองปรับตัวเลขดูใหม่นะ 🌿', hintMsg, false);
      }
    }

    function showFeedback(isSuccess, title, explain, showNext = true) {
      const box = document.getElementById('feedback-box');
      box.className = `feedback-box visible ${isSuccess ? 'ok' : 'err'}`;
      document.getElementById('feedback-title').textContent = title;
      document.getElementById('feedback-explain').textContent = explain;
      document.getElementById('btn-next-question').style.display = showNext ? 'inline-flex' : 'none';
      document.getElementById('btn-next-question').textContent =
        currentSession.index === 4 ? 'ดูผลสรุปด่าน 🏆' : 'ข้อถัดไป ➜';
    }

    document.getElementById('btn-toggle-helper').addEventListener('click', () => {
      SoundFX.click();
      const q = currentSession.questions[currentSession.index];
      const panel = document.getElementById('helper-panel');
      if (panel.classList.contains('visible')) {
        panel.classList.remove('visible');
        return;
      }

      let rowsHtml = '';
      if (q.helper.total > 0 && q.helper.divisor > 1 && q.helper.total <= 81) {
        const full = Math.floor(q.helper.total / q.helper.divisor);
        const rem = q.helper.total % q.helper.divisor;
        for (let i = 0; i < full; i++) {
          rowsHtml += `<div class="helper-row-box">${q.helper.emoji.repeat(q.helper.divisor)}</div>`;
        }
        if (rem > 0) {
          rowsHtml += `<div class="helper-row-box" style="border-color:#fca5a5;">${q.helper.emoji.repeat(rem)} (เศษ)</div>`;
        }
      }

      panel.innerHTML = `
        <div style="font-weight:700; color:#92400e;">💡 ตัวช่วยคิด: ${q.helper.text}</div>
        ${rowsHtml ? `<div class="helper-dots-row">${rowsHtml}</div>` : ''}
      `;
      panel.classList.add('visible');
    });

    document.getElementById('btn-next-question').addEventListener('click', () => {
      SoundFX.click();
      if (currentSession.index < 4) {
        currentSession.index++;
        renderCurrentQuestion();
      } else {
        finishStage();
      }
    });

    // =========================================================
    // 8. STAGE COMPLETION & RESULTS
    // =========================================================
    function finishStage() {
      SoundFX.win();
      const ft = currentSession.firstTryCorrect;
      let earnedStars = 1;
      if (ft === 5) earnedStars = 3;
      else if (ft >= 3) earnedStars = 2;

      const sid = currentSession.stageId;
      if (earnedStars > (saveState.stars[sid] || 0)) {
        saveState.stars[sid] = earnedStars;
      }
      if (sid >= saveState.unlockedStage && sid < 5) {
        saveState.unlockedStage = sid + 1;
      }
      if (!saveState.badges.includes(sid)) {
        saveState.badges.push(sid);
      }
      persistSave();

      const meta = currentSession.stageMeta;
      document.getElementById('result-banner').textContent = `⛺ พิชิต${meta.title} สำเร็จ!`;
      document.getElementById('result-mascot-box').innerHTML = createCharacterSVG(saveState.avatar, 'happy', false);
      document.getElementById('result-stars').textContent = '⭐'.repeat(earnedStars) + '☆'.repeat(3 - earnedStars);
      document.getElementById('result-heading').textContent =
        earnedStars === 3 ? `สุดยอดมาก ${saveState.name}!` :
        earnedStars === 2 ? `เก่งมากเลย ${saveState.name}!` : `พยายามได้ดีมาก ${saveState.name}!`;
      document.getElementById('result-sub').textContent =
        sid < 5 ? `ด่านที่ ${sid + 1} เปิดทางให้เดินต่อแล้ว!` : 'คุณพิชิตยอดเขาการหารครบทั้ง 5 ด่านแล้ว! 🎉';

      document.getElementById('res-first-try').textContent = ft;
      document.getElementById('res-stars-num').textContent = earnedStars;
      document.getElementById('res-badge-icon').textContent = meta.badgeIcon;
      document.getElementById('res-badge-name').textContent = meta.badgeName;

      showScreen('screen-result');
    }

    document.getElementById('btn-replay-stage').addEventListener('click', () => {
      SoundFX.click();
      startStage(currentSession.stageId);
    });
    document.getElementById('btn-result-map').addEventListener('click', () => {
      SoundFX.click();
      renderMap();
      showScreen('screen-map');
    });
  </script>
</body>
</html>
