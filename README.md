<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Red Vending Machine Portfolio</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Share Tech Mono (100% English Typography) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Share+Tech+Mono&display=swap" rel="stylesheet">

  <style>
    :root {
      --vm-red: #dc2626;
      --vm-red-dark: #991b1b;
      --highlight-yellow: #ffe600;
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    .selectable-text,
    .selectable-text * {
      user-select: text;
    }

    /* ==========================================
       100dvh SINGLE-SCREEN LOCK (ZERO PAGE SCROLL)
       ========================================== */
    html, body {
      margin: 0;
      padding: 0;
      width: 100vw;
      height: 100vh;
      height: 100dvh;
      overflow: hidden;
      font-family: 'Inter', sans-serif;
      background: #100e23;
      color: #f8fafc;
    }

    .font-led {
      font-family: 'Share Tech Mono', monospace;
      letter-spacing: 0.05em;
    }

    /* ==========================================
       VIEWPORT-AWARE VENDING MACHINE DIMENSIONS
       (Fits 100% onscreen from Canopy to Feet)
       ========================================== */
    .vm-unit-wrapper {
      width: min(90vw, 480px);
      height: min(92vh, 820px);
      height: min(92dvh, 820px);
      display: flex;
      flex-direction: column;
      position: relative;
      z-index: 20;
    }

    @media (max-width: 640px) {
      .vm-unit-wrapper {
        width: min(95vw, 420px);
        height: min(93vh, 760px);
        height: min(93dvh, 760px);
      }
    }

    @media (max-height: 520px) {
      .vm-unit-wrapper {
        height: 94vh;
        height: 94dvh;
        width: min(92vw, calc(94dvh * 0.68));
      }
    }

    /* ==========================================
       ILLUSTRATED JAPANESE DUSK STREET SCENE
       ========================================== */
    .dusk-sky {
      background: linear-gradient(
        180deg,
        #0b0d20 0%,
        #1b1844 30%,
        #3a1d5d 56%,
        #782c59 76%,
        #c35750 91%,
        #e0895c 100%
      );
    }

    @keyframes twinkle {
      0%, 100% { opacity: 0.25; transform: scale(0.9); }
      50% { opacity: 0.95; transform: scale(1.15); }
    }
    .star {
      animation: twinkle 4s ease-in-out infinite;
    }

    @keyframes lanternSway {
      0%, 100% { transform: rotate(-2.2deg); }
      50% { transform: rotate(2.2deg); }
    }
    .street-lantern {
      transform-origin: top center;
      animation: lanternSway 5.6s ease-in-out infinite;
    }

    @keyframes blossomFall {
      0% {
        transform: translate3d(0, -8vh, 0) rotate(0deg) rotateX(0deg);
        opacity: 0;
      }
      12% { opacity: 0.85; }
      88% { opacity: 0.85; }
      100% {
        transform: translate3d(var(--drift-x, -100px), 104vh, 0) rotate(360deg) rotateX(180deg);
        opacity: 0;
      }
    }
    .blossom-petal {
      position: fixed;
      top: -16px;
      pointer-events: none;
      z-index: 12;
      width: 9px;
      height: 6.5px;
      background: linear-gradient(135deg, #ffd6e7 0%, #ff9ec4 100%);
      border-radius: 100% 0 100% 0;
      box-shadow: 0 0 6px rgba(255, 182, 213, 0.4);
      animation: blossomFall linear infinite;
    }

    /* ==========================================
       RED VENDING MACHINE CABINET
       ========================================== */
    .vm-chassis {
      flex: 1 1 0%;
      min-height: 0;
      display: flex;
      flex-direction: column;
      background: linear-gradient(135deg, #ef3333 0%, #d31d1d 48%, #a11111 100%);
      box-shadow:
        0 24px 55px -10px rgba(0, 0, 0, 0.9),
        inset 0 2px 3px rgba(255, 255, 255, 0.38),
        inset -3px 0 8px rgba(70, 0, 0, 0.55),
        inset 3px 0 6px rgba(255, 130, 130, 0.18);
      border: 2px solid #7c0f0f;
      transition: box-shadow 0.6s ease;
    }

    .vm-chassis.powered-on {
      box-shadow:
        0 26px 68px -5px rgba(0, 0, 0, 0.92),
        0 0 75px 6px rgba(255, 198, 112, 0.25),
        inset 0 2px 4px rgba(255, 255, 255, 0.45),
        inset -3px 0 8px rgba(70, 0, 0, 0.55);
    }

    /* Side-by-Side Showcase (~72% Left, ~28% Right on BOTH Mobile & Desktop) */
    .vm-middle-body {
      flex: 1 1 0%;
      min-height: 0;
      display: grid;
      grid-template-columns: minmax(0, 72fr) minmax(0, 28fr);
      gap: clamp(5px, 1.4vw, 10px);
    }

    /* Interior Showcase Window */
    .vm-window {
      min-height: 0;
      height: 100%;
      display: flex;
      flex-direction: column;
      background: linear-gradient(180deg, #191b24 0%, #232635 55%, #161821 100%);
      box-shadow:
        inset 0 6px 20px rgba(0, 0, 0, 0.88),
        inset 0 0 2px rgba(255, 255, 255, 0.2);
      transition: background 0.65s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.65s ease;
      position: relative;
      overflow: hidden;
    }

    .vm-window.lit {
      background: linear-gradient(180deg, #fffef7 0%, #fef5db 54%, #f7e6bc 100%);
      box-shadow:
        inset 0 6px 24px rgba(255, 180, 70, 0.32),
        inset 0 2px 10px rgba(255, 255, 255, 0.92),
        0 0 22px rgba(255, 228, 158, 0.36);
    }

    @keyframes tubeFlicker {
      0% { opacity: 0.12; }
      18% { opacity: 0.88; }
      30% { opacity: 0.28; }
      52% { opacity: 0.96; }
      70% { opacity: 0.65; }
      100% { opacity: 1; }
    }
    .vm-window.lit .window-contents {
      animation: tubeFlicker 0.5s ease-out forwards;
    }

    .glass-sheen {
      background: linear-gradient(
        118deg,
        rgba(255, 255, 255, 0.13) 0%,
        rgba(255, 255, 255, 0.03) 30%,
        transparent 30.5%,
        transparent 68%,
        rgba(255, 255, 255, 0.05) 68.5%,
        transparent 82%
      );
      pointer-events: none;
    }

    /* 3 Equal Non-Overflowing Shelf Rows */
    .shelves-grid {
      flex: 1 1 0%;
      min-height: 0;
      display: grid;
      grid-template-rows: repeat(3, minmax(0, 1fr));
      gap: clamp(3px, 0.8dvh, 8px);
    }

    /* ==========================================
       PULSING BRIGHT YELLOW OUTLINE (#FFE600)
       ========================================== */
    @keyframes yenZonePulse {
      0%, 100% {
        border-color: #ffe600;
        box-shadow:
          0 0 0 2px rgba(255, 230, 0, 0.92),
          0 0 18px 4px rgba(255, 230, 0, 0.72),
          inset 0 0 10px rgba(255, 230, 0, 0.26);
      }
      50% {
        border-color: #ffe600;
        box-shadow:
          0 0 0 5px rgba(255, 230, 0, 1),
          0 0 30px 9px rgba(255, 230, 0, 0.96),
          inset 0 0 16px rgba(255, 230, 0, 0.42);
      }
    }

    .yen-zone-highlighted {
      border: 2.5px solid #ffe600 !important;
      animation: yenZonePulse 1.45s ease-in-out infinite;
    }

    @keyframes yenZoneUrgentShake {
      0%, 100% { transform: translateX(0) scale(1); }
      20% { transform: translateX(-4px) scale(1.04); }
      40% { transform: translateX(4px) scale(1.05); }
      60% { transform: translateX(-3px) scale(1.04); }
      80% { transform: translateX(3px) scale(1.02); }
    }

    .yen-zone-urgent {
      animation: yenZoneUrgentShake 0.44s ease-in-out 2, yenZonePulse 0.55s ease-in-out 3 !important;
    }

    @keyframes coinYellowHalo {
      0%, 100% {
        transform: scale(1) translateY(0);
        filter: drop-shadow(0 0 5px #ffe600) drop-shadow(0 4px 8px rgba(0, 0, 0, 0.55));
      }
      50% {
        transform: scale(1.08) translateY(-2px);
        filter: drop-shadow(0 0 12px #ffe600) drop-shadow(0 8px 12px rgba(0, 0, 0, 0.65));
      }
    }
    .coin-yellow-glow {
      animation: coinYellowHalo 1.55s ease-in-out infinite;
    }

    .coin-slot-drop-active {
      box-shadow: 0 0 0 3px #ffe600, 0 0 22px #ffe600 !important;
    }

    @keyframes coinInsertAnim {
      0% {
        transform: translate(0, 0) scale(1) rotateY(0deg);
        opacity: 1;
      }
      55% {
        transform: translate(var(--slot-dx, 0px), var(--slot-dy, -26px)) scale(0.82) rotateY(65deg);
        opacity: 1;
      }
      85% {
        transform: translate(var(--slot-dx, 0px), var(--slot-dy, -26px)) scaleX(0.18) scaleY(0.68);
        opacity: 0.9;
      }
      100% {
        transform: translate(var(--slot-dx, 0px), calc(var(--slot-dy, -26px) + 5px)) scaleX(0.08) scaleY(0.2);
        opacity: 0;
      }
    }
    .coin-inserting {
      animation: coinInsertAnim 0.52s cubic-bezier(0.4, 0, 0.2, 1) forwards !important;
      pointer-events: none;
    }

    @keyframes coinEjectAnim {
      0% {
        transform: translate(var(--slot-dx, 0px), var(--slot-dy, -22px)) scale(0.25);
        opacity: 0;
      }
      65% {
        transform: translate(0, 4px) scale(1.08);
        opacity: 1;
      }
      100% {
        transform: translate(0, 0) scale(1);
        opacity: 1;
      }
    }
    .coin-ejecting {
      animation: coinEjectAnim 0.42s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* ==========================================
       DRINKS, GLASS TAP & PHYSICAL PUSH BUTTONS
       ========================================== */
    .drink-svg-wrap {
      transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1), filter 0.45s ease;
      filter: brightness(0.44) saturate(0.68);
    }
    .vm-window.lit .drink-svg-wrap {
      filter: brightness(1) saturate(1.06) drop-shadow(0 3px 4px rgba(65, 35, 10, 0.22));
    }

    @keyframes glassTapWobble {
      0%, 100% { transform: translateX(0) rotate(0deg); }
      25% { transform: translateY(-2px) rotate(-3deg); }
      65% { transform: translateY(-1px) rotate(3deg); }
    }
    .glass-tap-anim {
      animation: glassTapWobble 0.32s ease-in-out;
    }

    @keyframes glassRipple {
      0% { transform: scale(0.25); opacity: 0.95; }
      100% { transform: scale(1.7); opacity: 0; }
    }
    .glass-ripple-ring {
      position: absolute;
      width: 30px;
      height: 30px;
      border: 2px solid rgba(56, 189, 248, 0.92);
      border-radius: 9999px;
      pointer-events: none;
      animation: glassRipple 0.46s ease-out forwards;
    }

    /* Full-slot-width PUSH buttons scaled cleanly (22px - 28px) */
    .vm-push-btn {
      height: clamp(22px, 3.2dvh, 28px);
      min-height: 22px;
      background: linear-gradient(180deg, #334155 0%, #1e293b 100%);
      border: 1.5px solid #0f172a;
      box-shadow: 0 2px 0 #090d16, inset 0 1px 1px rgba(255, 255, 255, 0.15);
      color: #94a3b8;
      transition: all 0.16s ease;
    }

    .vm-push-btn.unlocked {
      background: linear-gradient(180deg, #34d399 0%, #059669 100%);
      border-color: #064e3b;
      color: #ecfdf5;
      box-shadow:
        0 2px 0 #064e3b,
        0 0 10px rgba(52, 211, 153, 0.72),
        inset 0 1px 2px rgba(255, 255, 255, 0.65);
    }

    .vm-push-btn.unlocked:hover {
      filter: brightness(1.08);
    }

    @keyframes pushBtnCallout {
      0%, 100% {
        transform: scale(1);
        box-shadow: 0 0 0 0 rgba(255, 230, 0, 0);
      }
      50% {
        transform: scale(1.07);
        box-shadow: 0 0 0 3px #ffe600, 0 0 14px #ffe600;
      }
    }
    .push-btn-highlight {
      animation: pushBtnCallout 0.42s ease-in-out 2 !important;
      z-index: 25;
    }

    .vm-push-btn:active,
    .vm-push-btn.pressed {
      transform: translateY(1.5px) !important;
      box-shadow: 0 0 0 #064e3b, inset 0 2px 3px rgba(0, 0, 0, 0.45) !important;
    }

    /* ==========================================
       LED DISPLAY & PICKUP BAY
       ========================================== */
    .led-screen {
      background: #060a07;
      border: 1.5px solid #27272a;
      box-shadow: inset 0 2px 7px rgba(0, 0, 0, 0.95);
    }
    .led-text-red {
      color: #ff453a;
      text-shadow: 0 0 7px rgba(255, 69, 58, 0.85);
    }
    .led-text-green {
      color: #4ade80;
      text-shadow: 0 0 7px rgba(74, 222, 128, 0.85);
    }
    .led-text-yellow {
      color: #ffe600;
      text-shadow: 0 0 7px rgba(255, 230, 0, 0.88);
    }

    @keyframes ledFlash {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.2; }
    }
    .led-flash {
      animation: ledFlash 0.25s ease-in-out 3;
    }

    .coin-slot-plate {
      background: linear-gradient(145deg, #e2e8f0 0%, #94a3b8 52%, #cbd5e1 100%);
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.45), inset 0 1px 1px rgba(255, 255, 255, 0.85);
      border: 1px solid #475569;
    }

    .pickup-flap {
      background: linear-gradient(180deg, #18181b 0%, #27272a 45%, #09090b 100%);
      box-shadow: inset 0 5px 14px rgba(0, 0, 0, 0.95), 0 1px 0 rgba(255, 255, 255, 0.2);
      perspective: 400px;
      transition: box-shadow 0.3s ease;
    }
    .pickup-flap.dispensing {
      box-shadow:
        inset 0 0 24px rgba(254, 215, 102, 0.72),
        0 0 14px rgba(254, 215, 102, 0.35);
    }
    .flap-door {
      background: linear-gradient(180deg, rgba(39, 39, 42, 0.9) 0%, rgba(24, 24, 27, 0.95) 100%);
      transform-origin: top center;
      transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    }
    .pickup-flap.dispensing .flap-door {
      transform: rotateX(56deg);
    }

    @keyframes canDropThud {
      0% {
        transform: translateY(-52px) rotate(-18deg) scale(0.82);
        opacity: 0;
      }
      58% {
        transform: translateY(3px) rotate(82deg) scale(0.92);
        opacity: 1;
      }
      78% {
        transform: translateY(-3px) rotate(76deg) scale(0.92);
      }
      100% {
        transform: translateY(0px) rotate(80deg) scale(0.92);
        opacity: 1;
      }
    }
    .dispensed-can-anim {
      animation: canDropThud 0.48s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes machineThudShake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateY(2px) translateX(-1.5px); }
      50% { transform: translateY(-1px) translateX(1.5px); }
      75% { transform: translateY(1px) translateX(-1px); }
    }
    .vm-shake {
      animation: machineThudShake 0.25s ease-in-out;
    }

    .pavement-glow {
      background: radial-gradient(ellipse at center, rgba(255, 214, 138, 0.48) 0%, rgba(239, 68, 68, 0.18) 48%, transparent 74%);
      opacity: 0.18;
      transition: opacity 0.8s ease, transform 0.8s ease;
    }
    .pavement-glow.lit {
      opacity: 1;
      transform: scaleX(1.12);
    }

    .modal-scroll::-webkit-scrollbar {
      width: 6px;
    }
    .modal-scroll::-webkit-scrollbar-track {
      background: #f1f5f9;
      border-radius: 6px;
    }
    .modal-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 6px;
    }
  </style>
</head>
<body class="dusk-sky relative flex flex-col items-center justify-end pb-[2.5dvh]">

  <!-- =====================================================================
       ILLUSTRATED JAPANESE TWILIGHT STREET SCENE (100% ENGLISH SIGNAGE)
       ===================================================================== -->
  <div class="fixed inset-0 pointer-events-none z-0 overflow-hidden" aria-hidden="true">
    <!-- Twinkling Stars -->
    <div class="star absolute top-[6%] left-[12%] w-1 h-1 rounded-full bg-amber-100"></div>
    <div class="star absolute top-[13%] left-[28%] w-1.5 h-1.5 rounded-full bg-white" style="animation-delay: 1.2s"></div>
    <div class="star absolute top-[8%] right-[22%] w-1 h-1 rounded-full bg-pink-100" style="animation-delay: 2.3s"></div>
    <div class="star absolute top-[18%] right-[10%] w-1.5 h-1.5 rounded-full bg-amber-50" style="animation-delay: 0.7s"></div>
    <div class="star absolute top-[5%] left-[54%] w-1 h-1 rounded-full bg-white" style="animation-delay: 1.9s"></div>

    <!-- Crescent Moon -->
    <svg class="absolute top-4 right-[8%] sm:right-[13%] w-8 h-8 sm:w-11 sm:h-11 text-amber-100/80 drop-shadow-[0_0_14px_rgba(254,243,199,0.5)]" viewBox="0 0 48 48" fill="none">
      <path d="M32.5 35.5C23.94 35.5 17 28.56 17 20C17 14.35 20.02 9.41 24.53 6.7C15.92 7.51 9.17 14.75 9.17 23.58C9.17 32.94 16.76 40.53 26.12 40.53C32.39 40.53 37.86 37.13 40.79 32.07C38.28 34.22 35.53 35.5 32.5 35.5Z" fill="currentColor"/>
    </svg>

    <!-- Distant Mountain & Neighborhood Shop Silhouettes -->
    <svg class="absolute bottom-[6.5dvh] left-0 w-full h-[40dvh]" preserveAspectRatio="none" viewBox="0 0 1440 400" fill="none">
      <path d="M-60 400 L210 195 L258 195 L290 212 L322 195 L365 195 L660 400 Z" fill="#2b1947" opacity="0.55"/>
      <path d="M210 195 L258 195 L290 212 L322 195 L365 195 L388 228 L345 222 L318 236 L288 220 L256 235 L228 220 L186 228 Z" fill="#f8fafc" opacity="0.22"/>
      <path d="M0 400 V285 H95 V252 H185 V305 H265 V240 L330 212 L395 240 V318 H495 V272 H570 V400 Z" fill="#161129" opacity="0.9"/>
      <path d="M850 400 V298 H950 V238 H1065 V284 H1145 V218 L1245 194 L1340 218 V288 H1440 V400 Z" fill="#161129" opacity="0.9"/>
      <rect x="112" y="274" width="16" height="20" rx="1" fill="#fbbf24" opacity="0.65"/>
      <rect x="140" y="274" width="16" height="20" rx="1" fill="#fbbf24" opacity="0.4"/>
      <rect x="975" y="260" width="20" height="15" rx="1" fill="#fb923c" opacity="0.65"/>
      <rect x="1008" y="260" width="20" height="15" rx="1" fill="#fde68a" opacity="0.75"/>
      <rect x="1215" y="244" width="22" height="28" rx="2" fill="#fef08a" opacity="0.5"/>
      <rect x="1252" y="244" width="22" height="28" rx="2" fill="#fb923c" opacity="0.65"/>
    </svg>

    <!-- Utility Pole & Overhead Power Lines -->
    <svg class="absolute inset-0 w-full h-full" preserveAspectRatio="none" viewBox="0 0 1440 900" fill="none">
      <path d="M0 95 Q 520 195 1190 120" stroke="#0d0a1a" stroke-width="2.2" fill="none" opacity="0.82"/>
      <path d="M0 130 Q 530 230 1190 152" stroke="#0d0a1a" stroke-width="1.8" fill="none" opacity="0.75"/>
      <path d="M1190 125 Q 1315 170 1440 148" stroke="#0d0a1a" stroke-width="2" fill="none" opacity="0.8"/>
      <g class="opacity-55 sm:opacity-100">
        <rect x="1240" y="45" width="15" height="830" fill="#131022"/>
        <rect x="1202" y="116" width="92" height="7" rx="2" fill="#131022"/>
        <rect x="1210" y="148" width="76" height="6" rx="2" fill="#131022"/>
        <rect x="1216" y="196" width="20" height="44" rx="4" fill="#1b1730"/>
        <path d="M1240 272 Q 1196 262 1176 280" stroke="#1e1b38" stroke-width="5" stroke-linecap="round"/>
        <ellipse cx="1173" cy="283" rx="13" ry="4.5" fill="#fef3c7"/>
        <path d="M1173 286 L1085 830 L1255 830 Z" fill="url(#streetLampGlow)" opacity="0.18"/>
      </g>
      <defs>
        <linearGradient id="streetLampGlow" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#fde68a" stop-opacity="0.9"/>
          <stop offset="100%" stop-color="#fde68a" stop-opacity="0"/>
        </linearGradient>
      </defs>
    </svg>

    <!-- Gently Swaying English Street Lanterns (OPEN 24H & COLD DRINKS) -->
    <div class="absolute top-2 left-0 z-10 scale-[0.58] sm:scale-90 lg:scale-100 origin-top-left">
      <div class="w-60 h-5 bg-[#161124] border-b-2 border-[#2a1f3d] rounded-r-md shadow-lg relative">
        <div class="street-lantern absolute left-8 top-4 flex flex-col items-center">
          <div class="w-1 h-4 bg-zinc-800"></div>
          <div class="w-9 h-2 bg-zinc-900 rounded-t-sm"></div>
          <div class="w-18 px-3 py-3.5 rounded-[42%] bg-gradient-to-b from-red-500 via-red-600 to-red-700 border border-red-400/50 shadow-[0_0_40px_10px_rgba(239,68,68,0.55)] flex flex-col items-center justify-center relative overflow-hidden">
            <div class="absolute inset-2 rounded-full bg-amber-300/25 blur-sm"></div>
            <span class="relative font-black text-zinc-950 text-[10px] tracking-widest uppercase leading-none">OPEN</span>
            <span class="relative font-extrabold text-amber-100 text-[9px] tracking-wider uppercase mt-0.5 leading-none">24H</span>
          </div>
          <div class="w-9 h-2 bg-zinc-900 rounded-b-sm"></div>
          <div class="w-1.5 h-3 bg-amber-500/80 rounded-b"></div>
        </div>

        <div class="street-lantern hidden sm:flex absolute left-36 top-4 flex-col items-center" style="animation-delay: -2.2s">
          <div class="w-1 h-3.5 bg-zinc-800"></div>
          <div class="w-8 h-2 bg-zinc-900 rounded-t-sm"></div>
          <div class="px-2.5 py-3 rounded-[42%] bg-gradient-to-b from-amber-400 via-orange-500 to-red-600 border border-amber-300/60 shadow-[0_0_30px_8px_rgba(251,146,60,0.45)] flex flex-col items-center justify-center relative overflow-hidden">
            <span class="relative font-black text-zinc-950 text-[8.5px] tracking-wider uppercase leading-tight text-center">COLD<br/>DRINKS</span>
          </div>
          <div class="w-8 h-2 bg-zinc-900 rounded-b-sm"></div>
        </div>
      </div>
    </div>

    <!-- Ground Street Pavement & Curb Line -->
    <div class="absolute bottom-0 inset-x-0 h-[7.5dvh] min-h-[38px] bg-gradient-to-b from-[#19172b] via-[#121020] to-[#0a0913] border-t border-white/15">
      <div class="w-full h-1 bg-white/5 mt-2"></div>
    </div>
  </div>

  <!-- Subtle Drifting Sakura Petals -->
  <div id="blossomContainer" class="fixed inset-0 pointer-events-none z-10 overflow-hidden" aria-hidden="true"></div>

  <!-- =====================================================================
       COMPLETE VENDING MACHINE UNIT (100% VISIBLE ON MOBILE & DESKTOP)
       ===================================================================== -->
  <main class="vm-unit-wrapper mx-auto">

    <!-- Warm Pavement Light Spill Beneath Machine -->
    <div id="pavementGlow" class="pavement-glow absolute -bottom-2 left-[-7%] w-[114%] h-9 rounded-full pointer-events-none"></div>

    <!-- Red Vending Machine Cabinet -->
    <div id="vmChassis" class="vm-chassis w-full rounded-t-2xl rounded-b-xl p-[clamp(6px,1.5vw,12px)] relative">

      <!-- 1. TOP ILLUMINATED RED/CREAM CANOPY -->
      <div class="shrink-0 bg-gradient-to-r from-amber-50 via-white to-amber-50 rounded-lg px-2.5 py-[clamp(4px,0.8dvh,8px)] mb-[clamp(5px,1dvh,10px)] flex items-center justify-between gap-1.5 border-2 border-red-900/45 shadow-inner">
        <div class="flex items-center gap-1.5 min-w-0">
          <span class="bg-red-600 text-white font-black text-[9px] sm:text-[10px] px-1.5 py-0.5 rounded tracking-wider uppercase shrink-0">24H</span>
          <span id="vmCanopyTitle" class="font-black text-[11px] sm:text-sm tracking-tight text-red-700 uppercase truncate">KENJI SATO · PORTFOLIO</span>
        </div>
        <span id="vmCanopyRole" class="font-extrabold text-[8.5px] sm:text-[10px] text-slate-600 uppercase tracking-wider shrink-0">COLD &amp; HOT</span>
      </div>

      <!-- 2. AUTHENTIC SIDE-BY-SIDE MIDDLE CABINET (Left ~72% Showcase | Right ~28% Controls) -->
      <div class="vm-middle-body">

        <!-- LEFT (~72%): 3x3 GLASS BEVERAGE SHOWCASE -->
        <div id="vmWindow" class="vm-window rounded-xl p-[clamp(5px,1.2vw,10px)] border-2 border-zinc-900/85">
          <!-- Diagonal Glass Sheen -->
          <div class="glass-sheen absolute inset-0 z-20 rounded-xl"></div>

          <!-- 3 Equal Shelf Rows -->
          <div id="shelvesContainer" class="window-contents shelves-grid relative z-10">
            <!-- Dynamically populated from PORTFOLIO_DATA -->
          </div>
        </div>

        <!-- RIGHT (~28%): CONTROL COLUMN (SFX, LED, YELLOW-OUTLINED ¥100 COIN & SLOT, RETURN LEVER) -->
        <div class="min-height-0 h-full bg-gradient-to-b from-zinc-900 via-zinc-800 to-zinc-900 rounded-xl p-[clamp(5px,1.1vw,10px)] border border-zinc-950 shadow-inner flex flex-col justify-between gap-[clamp(4px,0.9dvh,10px)] overflow-hidden">

          <!-- Top: SFX ON/OFF Toggle + Digital Status LED -->
          <div class="flex flex-col gap-[clamp(3px,0.7dvh,6px)] shrink-0">
            <button
              id="muteToggleBtn"
              type="button"
              aria-label="Toggle Sound Effects"
              class="w-full flex items-center justify-center gap-1 bg-zinc-950 hover:bg-zinc-800 border border-zinc-700 py-1 px-1 rounded text-[8px] sm:text-[9px] font-extrabold text-amber-300 transition cursor-pointer"
            >
              <span id="soundStatusDot" class="w-1.5 h-1.5 rounded-full bg-emerald-400 shrink-0"></span>
              <span id="soundStatusLabel" class="truncate">SFX ON</span>
            </button>

            <div id="ledScreen" class="led-screen rounded-lg px-1 py-[clamp(4px,0.9dvh,8px)] text-center">
              <div id="ledMainText" class="font-led text-[9.5px] sm:text-xs font-bold led-text-red leading-tight truncate">
                INSERT ¥100
              </div>
              <div id="ledSubText" class="font-led text-[8.5px] sm:text-[10px] text-zinc-500 mt-0.5 leading-none truncate">
                ¥0
              </div>
            </div>
          </div>

          <!-- Middle: BRIGHT YELLOW OUTLINED (#FFE600) YEN COIN + SLOT HOUSING -->
          <div
            id="yenHighlightZone"
            class="yen-zone-highlighted flex-1 min-h-0 rounded-xl bg-zinc-950/95 p-[clamp(4px,0.9vw,8px)] transition-all duration-300 flex flex-col items-center justify-evenly gap-[clamp(3px,0.7dvh,8px)] relative cursor-pointer"
            title="Tap or drag ¥100 coin into slot"
          >
            <!-- Metallic Coin Slot Housing -->
            <div
              id="coinSlotDropZone"
              class="coin-slot-plate w-full rounded-lg py-[clamp(3px,0.7dvh,7px)] px-1 flex flex-col items-center justify-center transition-all"
            >
              <span class="text-[7.5px] sm:text-[8.5px] font-black text-slate-800 tracking-wider uppercase leading-none mb-1">COIN SLOT</span>
              <div id="coinSlitTarget" class="w-2 h-[clamp(18px,3dvh,28px)] rounded-full bg-zinc-950 border border-slate-500 shadow-inner"></div>
            </div>

            <!-- Interactive Draggable & Tap-to-Insert Silver ¥100 Coin -->
            <div class="flex flex-col items-center justify-center">
              <div class="relative flex items-center justify-center">
                <button
                  id="yenCoin"
                  type="button"
                  aria-label="Insert 100 Yen Coin"
                  class="coin-yellow-glow w-[clamp(40px,10.5vw,52px)] h-[clamp(40px,10.5vw,52px)] max-h-[8.5dvh] max-w-[8.5dvh] rounded-full cursor-grab active:cursor-grabbing focus:outline-none touch-none relative z-30 flex items-center justify-center"
                >
                  <svg class="w-full h-full" viewBox="0 0 64 64">
                    <defs>
                      <linearGradient id="cupronickel" x1="0%" y1="0%" x2="100%" y2="100%">
                        <stop offset="0%" stop-color="#ffffff"/>
                        <stop offset="30%" stop-color="#e2e8f0"/>
                        <stop offset="55%" stop-color="#94a3b8"/>
                        <stop offset="80%" stop-color="#f8fafc"/>
                        <stop offset="100%" stop-color="#64748b"/>
                      </linearGradient>
                      <radialGradient id="coinInner" cx="35%" cy="30%" r="70%">
                        <stop offset="0%" stop-color="#ffffff"/>
                        <stop offset="55%" stop-color="#cbd5e1"/>
                        <stop offset="100%" stop-color="#94a3b8"/>
                      </radialGradient>
                    </defs>
                    <circle cx="32" cy="32" r="30" fill="url(#cupronickel)" stroke="#475569" stroke-width="1.6"/>
                    <circle cx="32" cy="32" r="27.5" fill="none" stroke="#64748b" stroke-width="1" stroke-dasharray="2 2"/>
                    <circle cx="32" cy="32" r="25" fill="url(#coinInner)" stroke="#94a3b8" stroke-width="0.8"/>
                    <text x="32" y="17" text-anchor="middle" font-size="6" font-weight="800" fill="#475569" letter-spacing="0.8" font-family="Inter, sans-serif">INSERT</text>
                    <text x="32" y="38" text-anchor="middle" font-size="16.5" font-weight="900" fill="#0f172a" letter-spacing="-0.5" font-family="Inter, sans-serif">¥100</text>
                    <text x="32" y="49" text-anchor="middle" font-size="5.8" font-weight="800" fill="#475569" letter-spacing="0.7" font-family="Inter, sans-serif">YEN</text>
                  </svg>
                </button>
              </div>
              <span id="coinBadgeLabel" class="text-[7.5px] sm:text-[8.5px] font-black tracking-wider uppercase text-[#ffe600] mt-0.5 text-center leading-tight">
                TAP ¥100
              </span>
            </div>
          </div>

          <!-- Bottom of Right Column: Clickable Coin Return Lever + Bill Acceptor -->
          <div class="flex flex-col gap-[clamp(3px,0.6dvh,6px)] shrink-0">
            <button
              id="coinReturnLever"
              type="button"
              title="Eject ¥100 Coin & Lock Machine"
              class="group w-full bg-zinc-950 hover:bg-zinc-900 border border-zinc-700 rounded-lg py-[clamp(4px,0.7dvh,7px)] px-1.5 flex items-center justify-center gap-1.5 cursor-pointer transition active:translate-y-0.5"
            >
              <span class="w-4 h-4 rounded-full bg-gradient-to-b from-slate-100 to-slate-400 border border-slate-600 shadow flex items-center justify-center shrink-0">
                <span class="w-2.5 h-0.5 bg-slate-800 rounded-full rotate-12 group-active:rotate-45 transition"></span>
              </span>
              <span class="text-[8px] sm:text-[9px] font-black text-slate-200 uppercase tracking-wider truncate">RETURN</span>
            </button>

            <div class="hidden sm:flex bg-zinc-950 rounded-md py-1 px-1.5 border border-zinc-800 flex-col items-center">
              <div class="w-full h-1 bg-zinc-800 rounded-sm border border-zinc-600 mb-0.5"></div>
              <span class="text-[7px] text-emerald-400/80 font-mono tracking-wider uppercase">¥1000 BILL</span>
            </div>
          </div>

        </div>

      </div>

      <!-- 3. BOTTOM RECESSED DISPENSE BAY ("PICKUP" FLAP DOOR + RETURN POCKET) -->
      <div class="shrink-0 mt-[clamp(5px,1dvh,10px)] pt-[clamp(4px,0.8dvh,8px)] border-t border-red-950/45 flex items-center justify-between gap-2">
        <div
          id="pickupFlap"
          class="pickup-flap flex-1 h-[clamp(38px,6.2dvh,56px)] rounded-xl border-2 border-zinc-950 relative overflow-hidden flex items-center justify-center"
          title="Drink Pickup Bay"
        >
          <!-- Dropped Mini SVG Drink Visual -->
          <div id="dispensedCanHolder" class="absolute inset-0 flex items-center justify-center z-10 pointer-events-none"></div>

          <!-- Swinging Pickup Flap Door -->
          <div class="flap-door absolute inset-0 z-20 flex flex-col items-center justify-center pointer-events-none">
            <span class="text-[10px] sm:text-xs font-black tracking-[0.26em] text-zinc-300 uppercase leading-none">PICKUP</span>
            <span class="text-[7px] sm:text-[8px] text-zinc-500 font-bold tracking-widest uppercase mt-0.5 leading-none">DISPENSE BAY</span>
          </div>
        </div>

        <!-- Coin Return Pocket -->
        <div class="w-10 sm:w-12 h-[clamp(38px,6.2dvh,56px)] bg-zinc-900 rounded-xl border-2 border-zinc-950 shadow-inner flex flex-col items-center justify-end pb-1 shrink-0">
          <div class="w-6 h-3.5 bg-zinc-950 rounded-b-md border-t border-zinc-700"></div>
          <span class="text-[6.5px] font-bold text-zinc-400 uppercase tracking-wider mt-0.5 leading-none">COIN</span>
        </div>
      </div>

    </div>

    <!-- 4. STURDY DARK VENDING MACHINE FEET ON THE PAVEMENT -->
    <div class="shrink-0 w-[90%] mx-auto flex justify-between px-3">
      <div class="w-9 sm:w-11 h-[clamp(6px,1dvh,10px)] bg-zinc-950 rounded-b-md border-x border-b border-zinc-700 shadow"></div>
      <div class="w-9 sm:w-11 h-[clamp(6px,1dvh,10px)] bg-zinc-950 rounded-b-md border-x border-b border-zinc-700 shadow"></div>
    </div>

  </main>

  <!-- =====================================================================
       BEVERAGE PORTFOLIO MODAL (EXIT-TO-MACHINE ONLY · NO NEXT/PREV LINKS)
       ===================================================================== -->
  <div
    id="portfolioModal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="modalTitle"
    class="fixed inset-0 z-50 hidden items-center justify-center p-2.5 sm:p-5 bg-slate-950/80 backdrop-blur-md"
  >
    <div
      id="modalCard"
      class="selectable-text bg-amber-50 text-slate-900 w-full max-w-3xl max-h-[88dvh] rounded-2xl shadow-2xl border-2 border-slate-900 overflow-hidden flex flex-col transform transition-all duration-200 scale-95 opacity-0"
    >
      <!-- Top Beverage Brand Banner -->
      <div id="modalHeaderBanner" class="px-4 sm:px-5 py-3 text-white flex items-center justify-between gap-3 shrink-0">
        <div class="flex items-center gap-3 min-w-0">
          <div id="modalDrinkThumb" class="w-10 h-13 bg-white/95 rounded-xl p-1 shadow-md flex items-center justify-center shrink-0"></div>
          <div class="min-w-0">
            <div class="flex items-center gap-1.5 flex-wrap">
              <span id="modalDrinkBadge" class="text-[11px] font-bold bg-black/25 px-2 py-0.5 rounded-full">A1 · Matcha Latte</span>
              <span id="modalTempBadge" class="text-[10px] font-extrabold uppercase tracking-wider bg-white/20 px-2 py-0.5 rounded-full">COLD</span>
            </div>
            <h2 id="modalTitle" class="text-base sm:text-2xl font-extrabold tracking-tight mt-0.5 truncate">About Me</h2>
          </div>
        </div>

        <!-- Top-Right × Exit Button -->
        <button
          id="closeModalTopBtn"
          type="button"
          aria-label="Close Modal and Return to Machine"
          class="w-9 h-9 rounded-full bg-black/25 hover:bg-black/45 text-white text-xl font-bold flex items-center justify-center transition cursor-pointer shrink-0 leading-none"
        >
          &times;
        </button>
      </div>

      <!-- Internally Scrollable Modal Body -->
      <div class="modal-scroll overflow-y-auto p-4 sm:p-6 grid grid-cols-1 md:grid-cols-12 gap-5 bg-[#fffdf9] flex-1">
        <!-- Main Portfolio Details (8 columns) -->
        <div id="modalMainBody" class="md:col-span-8 space-y-4 text-slate-700 leading-relaxed"></div>

        <!-- Beverage Nutrition Facts / Specs Sidebar (4 columns) -->
        <div class="md:col-span-4">
          <div class="bg-white border-2 border-slate-900 rounded-xl p-3.5 shadow-sm">
            <div class="border-b-4 border-slate-900 pb-1 mb-2">
              <div class="flex items-baseline justify-between">
                <h3 class="text-sm font-black tracking-tight text-slate-900 uppercase">Nutrition Facts</h3>
                <span class="text-[9px] font-extrabold text-slate-500 uppercase">SPECS</span>
              </div>
              <p id="nutritionServing" class="text-[11px] text-slate-600 font-medium">Serving: 1 Bottle (280ml)</p>
            </div>

            <div class="border-b-2 border-slate-900 pb-1.5 mb-2 flex items-baseline justify-between">
              <div>
                <div class="text-[10px] font-bold uppercase text-slate-500">Craft Grade</div>
                <div class="text-base font-black text-slate-900">100% Pure</div>
              </div>
              <span id="nutritionPrice" class="font-mono text-sm font-bold bg-slate-900 text-white px-2 py-0.5 rounded">¥120</span>
            </div>

            <div id="nutritionRows" class="divide-y divide-slate-200 text-xs"></div>

            <div class="mt-3 pt-2.5 border-t-2 border-slate-900">
              <div class="text-[10px] font-bold uppercase text-slate-700 mb-1">Ingredients &amp; Stack:</div>
              <p id="nutritionIngredients" class="text-[11px] text-slate-600 leading-snug"></p>
            </div>
          </div>
        </div>
      </div>

      <!-- Modal Footer: Single Prominent Return Button ONLY -->
      <div class="bg-slate-100 border-t border-slate-200 px-4 sm:px-5 py-3 flex items-center justify-end shrink-0">
        <button
          id="closeModalBottomBtn"
          type="button"
          class="w-full sm:w-auto px-5 py-2.5 rounded-xl bg-red-600 hover:bg-red-700 text-white text-xs sm:text-sm font-extrabold transition shadow cursor-pointer"
        >
          Close &amp; Return to Machine
        </button>
      </div>
    </div>
  </div>

  <!-- Non-blocking Toast Notification (Zero alert() calls) -->
  <div id="toastBanner" class="fixed bottom-4 right-4 left-4 sm:left-auto z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-300 bg-slate-900 text-amber-100 border border-amber-400/40 px-4 py-2.5 rounded-xl shadow-2xl text-xs font-semibold flex items-center justify-center sm:justify-start gap-2">
    <span class="w-2 h-2 rounded-full bg-emerald-400 shrink-0"></span>
    <span id="toastText">Copied to clipboard!</span>
  </div>

  <script>
    /* =========================================================================
       1. PORTFOLIO_DATA — EDIT THIS OBJECT TO CUSTOMIZE YOUR PORTFOLIO
       =========================================================================
       - 3x3 Beverage Showcase Grid (3 shelves × 3 drinks = 9 items)
       - 100% English labels + Yen (¥) currency
    */
    const PORTFOLIO_DATA = {
      owner: {
        name: "Kenji Sato",
        canopyBrand: "KENJI SATO · PORTFOLIO",
        canopyRole: "COLD & HOT",
        headline: "Full-Stack Software Engineer & Interactive UI Builder",
        location: "Remote / Tokyo",
        email: "kenji.sato.dev@example.com",
        availability: "Open to Software Engineering Roles & Select Builds"
      },

      shelves: [
        // ---------------------------------------------------------------------
        // SHELF 1 (PROFILE):
        // 1. Matcha Latte Bottle (¥120 - About Me)
        // 2. Classic Marble Soda (¥120 - Tech Stack & Skills)
        // 3. Craft Canned Coffee (¥130 - Experience & Resume)
        // ---------------------------------------------------------------------
        {
          shelfId: "shelf-1",
          items: [
            {
              id: "about",
              code: "A1",
              drinkName: "Matcha Latte Bottle",
              shortLabel: "About Me",
              sectionTitle: "About Me",
              price: 120,
              temp: "cold",
              artType: "matchaBottle",
              bannerColor: "linear-gradient(135deg, #15803d 0%, #14532d 100%)",
              serving: "1 Bottle (280ml · COLD)",
              nutrition: [
                { label: "Frontend Craft", value: "100%" },
                { label: "System Design", value: "95%" },
                { label: "Accessibility", value: "98%" },
                { label: "Curiosity", value: "110%" }
              ],
              ingredients: "Stone-milled green tea, velvety oat milk, semantic HTML, clean architecture, tactile UI polish.",
              content: {
                type: "about",
                greeting: "Hey, I'm Kenji — I build fast, tactile software for the web.",
                paragraphs: [
                  "I'm a Full-Stack Engineer with 5+ years of experience crafting scalable cloud applications, design systems, and playful interactive interfaces that feel effortless on both mobile and desktop.",
                  "From resilient Node.js and PostgreSQL backends to crisp 60fps browser motion, I love turning complex ideas into intuitive products."
                ],
                highlights: [
                  { metric: "5+ Yrs", label: "Shipping Code" },
                  { metric: "30+", label: "Launched Apps" },
                  { metric: "99.95%", label: "API Uptime" }
                ],
                note: "When I'm away from the editor, I solder custom split mechanical keyboards and photograph twilight city streets."
              }
            },
            {
              id: "skills",
              code: "A2",
              drinkName: "Classic Marble Soda",
              shortLabel: "Skills",
              sectionTitle: "Tech Stack & Skills",
              price: 120,
              temp: "cold",
              artType: "marbleSoda",
              bannerColor: "linear-gradient(135deg, #0284c7 0%, #075985 100%)",
              serving: "1 Glass Bottle (200ml · COLD)",
              nutrition: [
                { label: "TypeScript / JS", value: "99%" },
                { label: "React & Next.js", value: "97%" },
                { label: "Node & SQL", value: "94%" },
                { label: "Cloud & CI/CD", value: "92%" }
              ],
              ingredients: "Carbonated spring water, TypeScript, React, Tailwind CSS, Node.js, Go, PostgreSQL, Docker.",
              content: {
                type: "skills",
                intro: "A balanced full-stack toolkit built for responsive interfaces, low-latency APIs, and automated cloud deployments.",
                categories: [
                  {
                    name: "Frontend & Interactive UI",
                    skills: ["TypeScript", "React", "Next.js", "Tailwind CSS", "SVG & HTML5 Canvas", "Three.js", "Web Audio API"]
                  },
                  {
                    name: "Backend & Data",
                    skills: ["Node.js", "Go", "PostgreSQL", "Redis", "REST & GraphQL", "WebSockets", "Prisma"]
                  },
                  {
                    name: "Infrastructure & Quality",
                    skills: ["Docker", "GitHub Actions", "AWS", "Cloudflare Workers", "Playwright", "Vite", "Figma"]
                  }
                ]
              }
            },
            {
              id: "experience",
              code: "A3",
              drinkName: "Craft Canned Coffee",
              shortLabel: "Resume",
              sectionTitle: "Experience & Resume",
              price: 130,
              temp: "hot",
              artType: "craftCoffeeCan",
              bannerColor: "linear-gradient(135deg, #78350f 0%, #27272a 100%)",
              serving: "1 Hot Steel Can (185g · HOT)",
              nutrition: [
                { label: "Roast Profile", value: "Bold Black" },
                { label: "Leadership", value: "100%" },
                { label: "PRs Reviewed", value: "900+" },
                { label: "Caffeine", value: "145mg" }
              ],
              ingredients: "Single-origin dark roast Arabica, technical mentorship, performance tuning, zero sugar.",
              content: {
                type: "experience",
                roles: [
                  {
                    period: "2024 — Present",
                    role: "Senior Frontend Engineer",
                    company: "Horizon Cloud Systems",
                    summary: "Led a multi-product component library adopted by 6 teams, shrinking JS bundle weight by 38% and doubling release velocity."
                  },
                  {
                    period: "2022 — 2024",
                    role: "Full-Stack Software Engineer",
                    company: "Northstar Commerce",
                    summary: "Engineered real-time inventory dashboards, multi-currency checkout flows, and Stripe webhook pipelines for 200k+ monthly buyers."
                  },
                  {
                    period: "2020 — 2022",
                    role: "Frontend Developer",
                    company: "Lantern Digital Studio",
                    summary: "Delivered mobile-first web apps, interactive SVG data visualizations, and WCAG AA accessible design tokens."
                  }
                ]
              }
            }
          ]
        },

        // ---------------------------------------------------------------------
        // SHELF 2 (FEATURED PROJECTS):
        // 4. Strawberry Milk Carton (¥140 - Project 1)
        // 5. Melon Cream Soda Can (¥140 - Project 2)
        // 6. Yuzu Sparkle Can (¥150 - Project 3)
        // ---------------------------------------------------------------------
        {
          shelfId: "shelf-2",
          items: [
            {
              id: "proj-pulse",
              code: "B1",
              drinkName: "Strawberry Milk Carton",
              shortLabel: "Project 01",
              sectionTitle: "Project 01: Pulse Commerce",
              price: 140,
              temp: "cold",
              artType: "strawberryCarton",
              bannerColor: "linear-gradient(135deg, #db2777 0%, #9d174d 100%)",
              serving: "1 Gable Carton (500ml · COLD)",
              nutrition: [
                { label: "Next.js + TS", value: "45%" },
                { label: "Postgres + Redis", value: "35%" },
                { label: "Stripe Connect", value: "20%" },
                { label: "Checkout Time", value: "0.9s" }
              ],
              ingredients: "Crushed sweet strawberries, edge-cached storefronts, atomic cart locks, instant global payouts.",
              content: {
                type: "project",
                tagline: "Headless multi-vendor storefront and sub-second checkout engine with live inventory sync.",
                description: "Pulse Commerce enables independent brands to run high-traffic product drops with real-time stock reservations, queue protection, and multi-currency payouts.",
                highlights: [
                  "Edge-rendered storefronts scoring 99/100 Lighthouse mobile performance",
                  "Redis atomic stock locks preventing overselling during flash launches",
                  "Live merchant revenue & cohort retention analytics with instant CSV export"
                ],
                tags: ["Next.js", "TypeScript", "PostgreSQL", "Redis", "Stripe API", "Tailwind CSS"],
                liveUrl: "https://example.com/pulse-commerce",
                repoUrl: "https://github.com/example/pulse-commerce"
              }
            },
            {
              id: "proj-studyflow",
              code: "B2",
              drinkName: "Melon Cream Soda Can",
              shortLabel: "Project 02",
              sectionTitle: "Project 02: StudyFlow AI",
              price: 140,
              temp: "cold",
              artType: "melonSodaCan",
              bannerColor: "linear-gradient(135deg, #059669 0%, #065f46 100%)",
              serving: "1 Fizzy Can (350ml · COLD)",
              nutrition: [
                { label: "React + Vite", value: "40%" },
                { label: "Spaced Recall", value: "35%" },
                { label: "Offline Sync", value: "25%" },
                { label: "Active Users", value: "14k+" }
              ],
              ingredients: "Sparkling emerald melon, vanilla cream float, FSRS spaced-repetition engine, offline IndexedDB sync.",
              content: {
                type: "project",
                tagline: "Adaptive spaced-repetition workspace turning lecture notes into interactive recall decks.",
                description: "StudyFlow AI converts markdown notes and PDFs into concept maps and smart flashcard schedules so students and engineers retain complex material faster.",
                highlights: [
                  "Keyboard-driven review mode with instant grading shortcuts and mastery heatmaps",
                  "Local-first IndexedDB persistence for seamless offline study on commutes",
                  "One-click deck sharing with public community study templates"
                ],
                tags: ["React", "TypeScript", "Node.js", "IndexedDB", "Tailwind CSS"],
                liveUrl: "https://example.com/studyflow-ai",
                repoUrl: "https://github.com/example/studyflow-ai"
              }
            },
            {
              id: "proj-relay",
              code: "B3",
              drinkName: "Yuzu Sparkle Can",
              shortLabel: "Project 03",
              sectionTitle: "Project 03: Relay Realtime",
              price: 150,
              temp: "cold",
              artType: "yuzuSparkleCan",
              bannerColor: "linear-gradient(135deg, #ca8a04 0%, #854d0e 100%)",
              serving: "1 Sparkling Can (350ml · COLD)",
              nutrition: [
                { label: "WebSockets / CRDT", value: "50%" },
                { label: "Canvas Engine", value: "30%" },
                { label: "Go Edge Rooms", value: "20%" },
                { label: "Sync Latency", value: "<24ms" }
              ],
              ingredients: "Pressed golden citrus zest, sparkling water, Yjs conflict-free state sync, live multiplayer cursors.",
              content: {
                type: "project",
                tagline: "Multiplayer architecture diagramming canvas and live sprint retro board with sub-25ms sync.",
                description: "Relay Realtime brings distributed engineering teams onto an infinite 60fps HTML5 canvas with live cursors, connectors, sticky notes, and silent dot-voting timers.",
                highlights: [
                  "Conflict-free multiplayer state powered by Yjs CRDTs over lightweight Go WebSocket servers",
                  "Custom pan/zoom vector renderer handling 2,000+ shapes smoothly on mobile touchscreens",
                  "Instant export to crisp SVG, PNG, and structured Markdown action lists"
                ],
                tags: ["TypeScript", "HTML5 Canvas", "Go", "WebSockets", "Yjs CRDT"],
                liveUrl: "https://example.com/relay-realtime",
                repoUrl: "https://github.com/example/relay-realtime"
              }
            }
          ]
        },

        // ---------------------------------------------------------------------
        // SHELF 3 (MORE & CONNECT):
        // 7. Peach Tea Bottle (¥140 - Project 4)
        // 8. Crisp White Soda (¥110 - Contact Me)
        // 9. Golden Mystery Can (¥100 - Fun Facts / Easter Egg)
        // ---------------------------------------------------------------------
        {
          shelfId: "shelf-3",
          items: [
            {
              id: "proj-metroradar",
              code: "C1",
              drinkName: "Peach Tea Bottle",
              shortLabel: "Project 04",
              sectionTitle: "Project 04: MetroRadar",
              price: 140,
              temp: "cold",
              artType: "peachTeaBottle",
              bannerColor: "linear-gradient(135deg, #e11d48 0%, #9f1239 100%)",
              serving: "1 Craft Bottle (330ml · COLD)",
              nutrition: [
                { label: "MapLibre WebGL", value: "45%" },
                { label: "GTFS Realtime", value: "35%" },
                { label: "PWA Offline", value: "20%" },
                { label: "Frame Rate", value: "60 FPS" }
              ],
              ingredients: "Cold-brewed white peach tea, live GTFS transit telemetry, smooth vector map interpolation.",
              content: {
                type: "project",
                tagline: "Live 3D city rail tracker visualizing real-time train positions, headway gaps, and arrivals.",
                description: "MetroRadar streams live GTFS-Realtime feeds across major metro lines, smoothly interpolating train motion on a high-contrast dark vector map.",
                highlights: [
                  "Real-time vehicle interpolation with delay heatmaps and platform transfer tips",
                  "Installable mobile PWA with pinned station arrival countdowns",
                  "Designed for effortless one-thumb navigation while commuting"
                ],
                tags: ["TypeScript", "MapLibre GL", "Node.js", "GTFS-RT", "PWA"],
                liveUrl: "https://example.com/metroradar",
                repoUrl: "https://github.com/example/metroradar"
              }
            },
            {
              id: "contact",
              code: "C2",
              drinkName: "Crisp White Soda",
              shortLabel: "Contact",
              sectionTitle: "Contact Me & Socials",
              price: 110,
              temp: "cold",
              artType: "crispWhiteSoda",
              bannerColor: "linear-gradient(135deg, #2563eb 0%, #1e3a8a 100%)",
              serving: "1 Chilled Can (350ml · COLD)",
              nutrition: [
                { label: "Reply Speed", value: "<24 hrs" },
                { label: "Timezone", value: "Flexible" },
                { label: "Open Source", value: "45+ Repos" },
                { label: "Collaboration", value: "100%" }
              ],
              ingredients: "Crisp cultured milk fizz, fast email replies, GitHub & LinkedIn links, clear communication.",
              content: {
                type: "contact",
                heading: "Let's build something memorable together.",
                subtext: "Hiring for your engineering team, planning an ambitious web product, or just want to say hello? Copy my email, connect on GitHub/LinkedIn, or drop a message right below.",
                socials: [
                  { name: "GitHub", url: "https://github.com" },
                  { name: "LinkedIn", url: "https://linkedin.com" },
                  { name: "X / Twitter", url: "https://x.com" }
                ]
              }
            },
            {
              id: "mystery",
              code: "C3",
              drinkName: "Golden Mystery Can",
              shortLabel: "Mystery ★",
              sectionTitle: "Golden Mystery Can: Fun Facts!",
              price: 100,
              temp: "hot",
              artType: "goldenMysteryCan",
              bannerColor: "linear-gradient(135deg, #d97706 0%, #78350f 100%)",
              serving: "1 Lucky Can (190ml · HOT)",
              nutrition: [
                { label: "Drop Rarity", value: "1 / 777" },
                { label: "WPM Typing", value: "132 WPM" },
                { label: "Keyboards Built", value: "7 Split" },
                { label: "Good Vibes", value: "999%" }
              ],
              ingredients: "Spiced golden honey ginger, secret developer trivia, mechanical switches, late-night synthwave.",
              content: {
                type: "mystery",
                badge: "JACKPOT! RARE GOLDEN CAN DISPENSED",
                heading: "You pulled the Lucky Golden Can! Here are 4 quick fun facts:",
                facts: [
                  { title: "Custom Split Keyboards", detail: "I daily-drive a 42-key wireless split ergonomic keyboard flashed with custom QMK/ZMK firmware." },
                  { title: "Zero External Audio Files", detail: "Every clink, glass tap, whir, and drop thud in this vending machine is synthesized live in your browser using the Web Audio API!" },
                  { title: "Street Vending Inspiration", detail: "In Japan, rare lucky cans occasionally dispense bonus prizes — I wanted my portfolio to capture that exact tactile surprise." },
                  { title: "Favorite Dusk Drink", detail: "Hot canned corn soup or honey ginger tea on a chilly evening walk." }
                ]
              }
            }
          ]
        }
      ]
    };

    /* =========================================================================
       2. CUSTOM SVG ILLUSTRATIONS FOR ALL 9 BEVERAGES (100% ENGLISH LABELS)
       ========================================================================= */
    function getDrinkSVG(artType) {
      switch (artType) {
        case "matchaBottle":
          return `
            <svg viewBox="0 0 60 100" class="w-full h-full">
              <rect x="21" y="5" width="18" height="8" rx="2" fill="#14532d"/>
              <path d="M22 13 L15 27 V89 C15 93 18 95 22 95 H38 C42 95 45 93 45 89 V27 L38 13 Z" fill="#16a34a"/>
              <rect x="15" y="38" width="30" height="36" fill="#fefce8"/>
              <circle cx="30" cy="52" r="9.5" fill="#15803d"/>
              <text x="30" y="54.5" text-anchor="middle" font-size="5.3" font-weight="900" fill="#fefce8" font-family="Inter, sans-serif">LATTE</text>
              <text x="30" y="69" text-anchor="middle" font-size="5.2" font-weight="900" fill="#14532d" font-family="Inter, sans-serif">MATCHA</text>
              <rect x="18" y="28" width="3.5" height="61" rx="1.5" fill="#ffffff" opacity="0.34"/>
            </svg>`;

        case "marbleSoda":
          return `
            <svg viewBox="0 0 60 100" class="w-full h-full">
              <rect x="21" y="6" width="18" height="9" rx="3" fill="#0284c7"/>
              <path d="M22 15 L20 26 C20 31 24 33 24 37 C24 41 16 44 16 51 V89 C16 93 19 95 23 95 H37 C41 95 44 93 44 89 V51 C44 44 36 41 36 37 C36 33 40 31 40 26 L38 15 Z" fill="#bae6fd" stroke="#38bdf8" stroke-width="1.2"/>
              <circle cx="30" cy="28" r="4.2" fill="#0ea5e9"/>
              <circle cx="28.7" cy="26.8" r="1.4" fill="#ffffff"/>
              <rect x="16" y="54" width="28" height="26" fill="#0284c7"/>
              <circle cx="30" cy="67" r="9.5" fill="#ffffff"/>
              <text x="30" y="69.5" text-anchor="middle" font-size="5.3" font-weight="900" fill="#0284c7" font-family="Inter, sans-serif">SODA</text>
              <rect x="19" y="50" width="3" height="39" rx="1.5" fill="#ffffff" opacity="0.45"/>
            </svg>`;

        case "craftCoffeeCan":
          return `
            <svg viewBox="0 0 60 100" class="w-full h-full">
              <ellipse cx="30" cy="20" rx="16" ry="3" fill="#d4d4d8"/>
              <rect x="14" y="20" width="32" height="73" rx="4" fill="#27272a"/>
              <rect x="14" y="20" width="32" height="9" fill="#d97706"/>
              <circle cx="30" cy="53" r="11" fill="#fef3c7" stroke="#d97706" stroke-width="1.5"/>
              <text x="30" y="55.5" text-anchor="middle" font-size="5.8" font-weight="900" fill="#27272a" font-family="Inter, sans-serif">CRAFT</text>
              <text x="30" y="79" text-anchor="middle" font-size="5.6" font-weight="800" fill="#fde68a" font-family="Inter, sans-serif">COFFEE</text>
              <rect x="17" y="22" width="3.5" height="68" rx="1.5" fill="#ffffff" opacity="0.24"/>
              <ellipse cx="30" cy="93" rx="16" ry="2.5" fill="#a1a1aa"/>
            </svg>`;

        case "strawberryCarton":
          return `
            <svg viewBox="0 0 60 100" class="w-full h-full">
              <polygon points="18,11 42,11 42,17 18,17" fill="#fbcfe8"/>
              <polygon points="18,17 42,17 47,28 13,28" fill="#f472b6"/>
              <rect x="13" y="28" width="34" height="66" rx="2" fill="#fdf2f8"/>
              <path d="M13 56 Q 22 50 30 56 T 47 56 V92 H13 Z" fill="#ec4899"/>
              <path d="M30 36 C24 36 23 43 30 49 C37 43 36 36 30 36 Z" fill="#e11d48"/>
              <path d="M27 36 L30 33 L33 36 Z" fill="#16a34a"/>
              <text x="30" y="74" text-anchor="middle" font-size="5.8" font-weight="900" fill="#ffffff" font-family="Inter, sans-serif">BERRY</text>
              <text x="30" y="83" text-anchor="middle" font-size="5.4" font-weight="800" fill="#ffe4e6" font-family="Inter, sans-serif">MILK</text>
              <rect x="15" y="29" width="3" height="63" fill="#ffffff" opacity="0.45"/>
            </svg>`;

        case "melonSodaCan":
          return `
            <svg viewBox="0 0 60 100" class="w-full h-full">
              <ellipse cx="30" cy="16" rx="16" ry="3" fill="#e4e4e7"/>
              <rect x="14" y="16" width="32" height="77" rx="5" fill="#10b981"/>
              <circle cx="30" cy="48" r="11" fill="#fefce8"/>
              <circle cx="35" cy="41" r="3.5" fill="#e11d48"/>
              <path d="M19 52 H41 L37 64 H23 Z" fill="#047857"/>
              <text x="30" y="79" text-anchor="middle" font-size="6" font-weight="900" fill="#ecfdf5" font-family="Inter, sans-serif">MELON</text>
              <rect x="17" y="18" width="3.5" height="72" rx="1.5" fill="#ffffff" opacity="0.32"/>
              <ellipse cx="30" cy="93" rx="16" ry="2.5" fill="#a1a1aa"/>
            </svg>`;

        case "yuzuSparkleCan":
          return `
            <svg viewBox="0 0 60 100" class="w-full h-full">
              <ellipse cx="30" cy="16" rx="16" ry="3" fill="#e4e4e7"/>
              <rect x="14" y="16" width="32" height="77" rx="5" fill="#facc15"/>
              <rect x="14" y="38" width="32" height="32" fill="#fefce8"/>
              <circle cx="30" cy="52" r="9.5" fill="#eab308"/>
              <path d="M30 41 C33 38 37 39 36 42 Z" fill="#16a34a"/>
              <text x="30" y="54.5" text-anchor="middle" font-size="5.8" font-weight="900" fill="#713f12" font-family="Inter, sans-serif">YUZU</text>
              <text x="30" y="82" text-anchor="middle" font-size="5.2" font-weight="900" fill="#713f12" font-family="Inter, sans-serif">FIZZ</text>
              <rect x="17" y="18" width="3.5" height="72" rx="1.5" fill="#ffffff" opacity="0.38"/>
              <ellipse cx="30" cy="93" rx="16" ry="2.5" fill="#a1a1aa"/>
            </svg>`;

        case "peachTeaBottle":
          return `
            <svg viewBox="0 0 60 100" class="w-full h-full">
              <rect x="21" y="6" width="18" height="8" rx="2" fill="#e11d48"/>
              <path d="M22 14 L15 28 V89 C15 93 18 95 22 95 H38 C42 95 45 93 45 89 V28 L38 14 Z" fill="#fda4af"/>
              <rect x="15" y="42" width="30" height="34" fill="#fff1f2"/>
              <circle cx="28" cy="54" r="6.5" fill="#fb7185"/>
              <circle cx="33" cy="54" r="6.5" fill="#f43f5e"/>
              <path d="M30 46 C33 43 37 44 36 47 Z" fill="#16a34a"/>
              <text x="30" y="71" text-anchor="middle" font-size="5.5" font-weight="900" fill="#be123c" font-family="Inter, sans-serif">PEACH</text>
              <rect x="18" y="29" width="3.5" height="60" rx="1.5" fill="#ffffff" opacity="0.4"/>
            </svg>`;

        case "crispWhiteSoda":
          return `
            <svg viewBox="0 0 60 100" class="w-full h-full">
              <ellipse cx="30" cy="17" rx="16" ry="3" fill="#e4e4e7"/>
              <rect x="14" y="17" width="32" height="76" rx="5" fill="#ffffff"/>
              <circle cx="21" cy="28" r="3" fill="#3b82f6"/>
              <circle cx="38" cy="26" r="2.6" fill="#2563eb"/>
              <circle cx="33" cy="36" r="3.4" fill="#1d4ed8"/>
              <circle cx="21" cy="77" r="3" fill="#2563eb"/>
              <circle cx="39" cy="81" r="3.4" fill="#3b82f6"/>
              <rect x="14" y="47" width="32" height="20" fill="#1d4ed8"/>
              <text x="30" y="59.5" text-anchor="middle" font-size="5.8" font-weight="900" fill="#ffffff" font-family="Inter, sans-serif">WHITE</text>
              <rect x="17" y="19" width="3.5" height="71" rx="1.5" fill="#93c5fd" opacity="0.28"/>
              <ellipse cx="30" cy="93" rx="16" ry="2.5" fill="#a1a1aa"/>
            </svg>`;

        case "goldenMysteryCan":
        default:
          return `
            <svg viewBox="0 0 60 100" class="w-full h-full">
              <defs>
                <linearGradient id="goldCanGrad" x1="0" y1="0" x2="1" y2="1">
                  <stop offset="0%" stop-color="#fef08a"/>
                  <stop offset="45%" stop-color="#f59e0b"/>
                  <stop offset="100%" stop-color="#b45309"/>
                </linearGradient>
              </defs>
              <ellipse cx="30" cy="18" rx="16" ry="3" fill="#fef3c7"/>
              <rect x="14" y="18" width="32" height="75" rx="5" fill="url(#goldCanGrad)"/>
              <circle cx="30" cy="50" r="11.5" fill="#78350f"/>
              <text x="30" y="56" text-anchor="middle" font-size="16" font-weight="900" fill="#fde047" font-family="Inter, sans-serif">?</text>
              <text x="30" y="79" text-anchor="middle" font-size="5.5" font-weight="900" fill="#451a03" font-family="Inter, sans-serif">LUCKY</text>
              <rect x="17" y="20" width="4" height="70" rx="2" fill="#ffffff" opacity="0.45"/>
              <ellipse cx="30" cy="93" rx="16" ry="2.5" fill="#d97706"/>
            </svg>`;
      }
    }

    /* =========================================================================
       3. SYNTHESIZED WEB AUDIO API SOUND ENGINE
       ========================================================================= */
    class VendingAudioEngine {
      constructor() {
        this.ctx = null;
        this.muted = false;
      }

      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === "suspended") {
          this.ctx.resume();
        }
      }

      toggleMute() {
        this.muted = !this.muted;
        return this.muted;
      }

      playCoinInsertAndPowerUp() {
        if (this.muted) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        [2400, 3650, 5100].forEach((freq, idx) => {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "triangle";
          osc.frequency.setValueAtTime(freq, now + idx * 0.045);
          osc.frequency.exponentialRampToValueAtTime(freq * 1.08, now + idx * 0.045 + 0.07);
          gain.gain.setValueAtTime(0.14, now + idx * 0.045);
          gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.045 + 0.14);
          osc.connect(gain).connect(this.ctx.destination);
          osc.start(now + idx * 0.045);
          osc.stop(now + idx * 0.045 + 0.15);
        });

        [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
          const start = now + 0.25 + i * 0.075;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "sine";
          osc.frequency.setValueAtTime(freq, start);
          gain.gain.setValueAtTime(0.11, start);
          gain.gain.exponentialRampToValueAtTime(0.001, start + 0.24);
          osc.connect(gain).connect(this.ctx.destination);
          osc.start(start);
          osc.stop(start + 0.26);
        });
      }

      playGlassTap() {
        if (this.muted) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(960, now);
        osc.frequency.exponentialRampToValueAtTime(340, now + 0.065);
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.075);
        osc.connect(gain).connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.08);
      }

      playLockedBuzz() {
        if (this.muted) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        [0, 0.11].forEach((offset) => {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "sawtooth";
          osc.frequency.setValueAtTime(165, now + offset);
          gain.gain.setValueAtTime(0.08, now + offset);
          gain.gain.exponentialRampToValueAtTime(0.001, now + offset + 0.085);
          osc.connect(gain).connect(this.ctx.destination);
          osc.start(now + offset);
          osc.stop(now + offset + 0.095);
        });
      }

      playDispenseSequence() {
        if (this.muted) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        const beep = this.ctx.createOscillator();
        const beepGain = this.ctx.createGain();
        beep.type = "sine";
        beep.frequency.setValueAtTime(1180, now);
        beepGain.gain.setValueAtTime(0.11, now);
        beepGain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);
        beep.connect(beepGain).connect(this.ctx.destination);
        beep.start(now);
        beep.stop(now + 0.1);

        const whir = this.ctx.createOscillator();
        const whirGain = this.ctx.createGain();
        whir.type = "triangle";
        whir.frequency.setValueAtTime(125, now + 0.08);
        whir.frequency.linearRampToValueAtTime(155, now + 0.31);
        whirGain.gain.setValueAtTime(0.06, now + 0.08);
        whirGain.gain.exponentialRampToValueAtTime(0.001, now + 0.33);
        whir.connect(whirGain).connect(this.ctx.destination);
        whir.start(now + 0.08);
        whir.stop(now + 0.35);

        const thud = this.ctx.createOscillator();
        const thudGain = this.ctx.createGain();
        thud.type = "sine";
        thud.frequency.setValueAtTime(145, now + 0.35);
        thud.frequency.exponentialRampToValueAtTime(38, now + 0.52);
        thudGain.gain.setValueAtTime(0.26, now + 0.35);
        thudGain.gain.exponentialRampToValueAtTime(0.001, now + 0.54);
        thud.connect(thudGain).connect(this.ctx.destination);
        thud.start(now + 0.35);
        thud.stop(now + 0.56);
      }

      playCoinReturn() {
        if (this.muted) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        [2900, 2200, 3400].forEach((f, i) => {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "triangle";
          osc.frequency.setValueAtTime(f, now + i * 0.055);
          gain.gain.setValueAtTime(0.09, now + i * 0.055);
          gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.055 + 0.11);
          osc.connect(gain).connect(this.ctx.destination);
          osc.start(now + i * 0.055);
          osc.stop(now + i * 0.055 + 0.12);
        });
      }
    }

    const soundFX = new VendingAudioEngine();

    /* =========================================================================
       4. APPLICATION STATE & VIEWPORT-FITTED 3x3 SHELF RENDERING
       ========================================================================= */
    const ALL_DRINKS = PORTFOLIO_DATA.shelves.flatMap((s) => s.items);

    const state = {
      unlocked: false,
      isDispensing: false,
      isInsertingCoin: false,
      ledResetTimer: null
    };

    function initBranding() {
      document.getElementById("vmCanopyTitle").textContent = PORTFOLIO_DATA.owner.canopyBrand;
      document.getElementById("vmCanopyRole").textContent = PORTFOLIO_DATA.owner.canopyRole;
    }

    function renderShelves() {
      const container = document.getElementById("shelvesContainer");
      container.innerHTML = "";

      PORTFOLIO_DATA.shelves.forEach((shelf) => {
        const shelfEl = document.createElement("div");
        shelfEl.className = "min-h-0 h-full flex flex-col justify-end";

        const itemsHtml = shelf.items
          .map((item) => {
            const isCold = item.temp === "cold";
            const tempStripClass = isCold ? "bg-sky-600 text-white" : "bg-red-600 text-white";
            const tempLabel = isCold ? "COLD" : "HOT";

            return `
              <div class="drink-slot min-h-0 h-full flex flex-col items-center justify-end relative">
                <!-- Drink Artwork Behind Glass (Clicking ONLY taps glass & pulses PUSH button) -->
                <div
                  role="button"
                  tabindex="0"
                  data-glass-drink-id="${item.id}"
                  aria-label="${item.drinkName} behind glass"
                  class="drink-glass-body flex-1 min-h-0 w-full flex flex-col items-center justify-end cursor-pointer relative focus:outline-none"
                >
                  <div class="drink-svg-wrap flex-1 min-h-0 w-full max-w-[44px] flex items-end justify-center pointer-events-none">
                    ${getDrinkSVG(item.artType)}
                  </div>
                  <span class="shrink-0 max-w-full truncate px-1 py-[1px] rounded bg-slate-900/90 text-[7.5px] sm:text-[9px] font-bold text-white leading-tight shadow pointer-events-none">
                    ${item.shortLabel}
                  </span>
                </div>

                <!-- COLD / HOT Bar + Yen Price Strip -->
                <div class="shrink-0 w-full mt-[2px] rounded overflow-hidden border border-slate-400/50 shadow-sm pointer-events-none">
                  <div class="${tempStripClass} text-[7px] sm:text-[8px] font-black tracking-wider text-center leading-none py-[1.5px]">
                    ${tempLabel}
                  </div>
                  <div class="bg-zinc-900 text-amber-300 font-mono text-[8px] sm:text-[9.5px] font-bold text-center leading-none py-[1.5px] flex items-center justify-center gap-0.5">
                    <span class="text-zinc-400 text-[7px] hidden sm:inline">${item.code}</span>
                    <span>¥${item.price}</span>
                  </div>
                </div>

                <!-- Full-Slot-Width Physical PUSH Button (ONLY Element That Dispenses) -->
                <button
                  type="button"
                  id="push-btn-${item.id}"
                  data-push-drink-id="${item.id}"
                  aria-label="Press PUSH to dispense ${item.sectionTitle} (¥${item.price})"
                  class="vm-push-btn shrink-0 w-full mt-[2px] px-1 rounded-md text-[8.5px] sm:text-[10px] font-black tracking-wider uppercase flex items-center justify-center gap-1 cursor-pointer"
                >
                  <span class="btn-led-dot w-1.5 h-1.5 rounded-full bg-slate-500 shrink-0"></span>
                  <span>PUSH</span>
                </button>
              </div>
            `;
          })
          .join("");

        shelfEl.innerHTML = `
          <div class="flex-1 min-h-0 grid grid-cols-3 gap-[clamp(4px,1.1vw,8px)] items-end">
            ${itemsHtml}
          </div>
          <div class="shrink-0 h-[4px] w-full bg-gradient-to-b from-slate-300 via-slate-400 to-slate-600 rounded-sm mt-[2px] shadow"></div>
        `;

        container.appendChild(shelfEl);
      });

      // Bind Glass-Tap Handler (NEVER dispenses)
      document.querySelectorAll("[data-glass-drink-id]").forEach((glassEl) => {
        const onTapGlass = () => {
          const id = glassEl.getAttribute("data-glass-drink-id");
          handleDrinkGlassTap(id, glassEl);
        };
        glassEl.addEventListener("click", onTapGlass);
        glassEl.addEventListener("keydown", (e) => {
          if (e.key === "Enter" || e.key === " ") {
            e.preventDefault();
            onTapGlass();
          }
        });
      });

      // Bind Physical PUSH Button Handler (ONLY trigger that dispenses)
      document.querySelectorAll("[data-push-drink-id]").forEach((pushBtn) => {
        pushBtn.addEventListener("click", () => {
          const id = pushBtn.getAttribute("data-push-drink-id");
          handlePushButtonPress(id, pushBtn);
        });
      });
    }

    function spawnBlossomPetals() {
      const container = document.getElementById("blossomContainer");
      for (let i = 0; i < 14; i++) {
        const petal = document.createElement("div");
        petal.className = "blossom-petal";
        petal.style.left = `${Math.random() * 104}vw`;
        petal.style.animationDuration = `${9 + Math.random() * 8}s`;
        petal.style.animationDelay = `${Math.random() * -15}s`;
        petal.style.setProperty("--drift-x", `${-70 - Math.random() * 120}px`);
        container.appendChild(petal);
      }
    }

    /* =========================================================================
       5. COIN INSERTION, #FFE600 YELLOW HIGHLIGHT & COIN RETURN EJECT
       ========================================================================= */
    const yenHighlightZone = document.getElementById("yenHighlightZone");
    const yenCoin = document.getElementById("yenCoin");
    const coinSlotDropZone = document.getElementById("coinSlotDropZone");
    const coinSlitTarget = document.getElementById("coinSlitTarget");
    const ledMainText = document.getElementById("ledMainText");
    const ledSubText = document.getElementById("ledSubText");

    function setLedDisplay(mainMsg, subMsg, colorMode = "green", flash = false) {
      ledMainText.textContent = mainMsg;
      if (subMsg !== null && subMsg !== undefined) {
        ledSubText.textContent = subMsg;
      }
      ledMainText.classList.remove("led-text-red", "led-text-green", "led-text-yellow", "led-flash");
      if (colorMode === "red") ledMainText.classList.add("led-text-red");
      else if (colorMode === "yellow") ledMainText.classList.add("led-text-yellow");
      else ledMainText.classList.add("led-text-green");

      if (flash) {
        void ledMainText.offsetWidth;
        ledMainText.classList.add("led-flash");
      }
    }

    function insertCoinIntoMachine() {
      if (state.isInsertingCoin || state.unlocked) return;
      state.isInsertingCoin = true;

      const coinRect = yenCoin.getBoundingClientRect();
      const slitRect = coinSlitTarget.getBoundingClientRect();
      const dx = slitRect.left + slitRect.width / 2 - (coinRect.left + coinRect.width / 2);
      const dy = slitRect.top + slitRect.height / 2 - (coinRect.top + coinRect.height / 2);

      yenCoin.style.setProperty("--slot-dx", `${dx}px`);
      yenCoin.style.setProperty("--slot-dy", `${dy}px`);
      yenCoin.classList.remove("coin-yellow-glow", "coin-ejecting");
      yenCoin.classList.add("coin-inserting");

      soundFX.playCoinInsertAndPowerUp();

      setTimeout(() => {
        state.unlocked = true;
        updateMachineVisualState();
        yenCoin.classList.remove("coin-inserting");
        yenCoin.style.transform = "";
        state.isInsertingCoin = false;
      }, 520);
    }

    function ejectCoinFromMachine() {
      if (state.isInsertingCoin) return;
      soundFX.playCoinReturn();

      if (state.unlocked) {
        state.unlocked = false;
        updateMachineVisualState();

        // Animate ¥100 coin popping back out of the slot
        yenCoin.classList.remove("coin-yellow-glow");
        void yenCoin.offsetWidth;
        yenCoin.classList.add("coin-ejecting");
        setTimeout(() => {
          yenCoin.classList.remove("coin-ejecting");
          if (!state.unlocked) yenCoin.classList.add("coin-yellow-glow");
        }, 440);

        showToast("¥100 coin returned — machine locked.");
      } else {
        triggerLockedCoinAlert();
      }
    }

    function updateMachineVisualState() {
      const vmChassis = document.getElementById("vmChassis");
      const vmWindow = document.getElementById("vmWindow");
      const pavementGlow = document.getElementById("pavementGlow");
      const coinBadgeLabel = document.getElementById("coinBadgeLabel");

      if (state.unlocked) {
        vmChassis.classList.add("powered-on");
        vmWindow.classList.add("lit");
        pavementGlow.classList.add("lit");

        // Remove yellow outline & hide inserted ¥100 coin until RETURN is pressed
        yenHighlightZone.classList.remove("yen-zone-highlighted", "yen-zone-urgent", "cursor-pointer");
        yenHighlightZone.classList.add("border", "border-zinc-700/80");
        yenCoin.classList.remove("coin-yellow-glow");
        yenCoin.classList.add("opacity-25", "pointer-events-none");

        coinBadgeLabel.textContent = "INSERTED";
        coinBadgeLabel.className = "text-[7.5px] sm:text-[8.5px] font-bold tracking-wider uppercase text-emerald-400 mt-0.5 text-center leading-tight";

        // Update LED to SELECT / ¥100
        setLedDisplay("SELECT", "¥100", "green", false);
        ledSubText.className = "font-led text-[8.5px] sm:text-[10px] text-emerald-400 mt-0.5 leading-none truncate";

        // Illuminate all 9 PUSH buttons in glowing green
        document.querySelectorAll(".vm-push-btn").forEach((btn) => {
          btn.classList.add("unlocked");
          const dot = btn.querySelector(".btn-led-dot");
          if (dot) dot.className = "btn-led-dot w-1.5 h-1.5 rounded-full bg-white shadow-[0_0_5px_#ffffff] shrink-0";
        });
      } else {
        vmChassis.classList.remove("powered-on");
        vmWindow.classList.remove("lit");
        pavementGlow.classList.remove("lit");

        // Restore unmistakable pulsing bright yellow (#FFE600) outline & ¥100 coin
        yenHighlightZone.classList.remove("border", "border-zinc-700/80");
        yenHighlightZone.classList.add("yen-zone-highlighted", "cursor-pointer");
        yenCoin.classList.remove("opacity-25", "pointer-events-none");
        yenCoin.classList.add("coin-yellow-glow");

        coinBadgeLabel.textContent = "TAP ¥100";
        coinBadgeLabel.className = "text-[7.5px] sm:text-[8.5px] font-black tracking-wider uppercase text-[#ffe600] mt-0.5 text-center leading-tight";

        setLedDisplay("INSERT ¥100", "¥0", "red", false);
        ledSubText.className = "font-led text-[8.5px] sm:text-[10px] text-zinc-500 mt-0.5 leading-none truncate";

        document.querySelectorAll(".vm-push-btn").forEach((btn) => {
          btn.classList.remove("unlocked");
          const dot = btn.querySelector(".btn-led-dot");
          if (dot) dot.className = "btn-led-dot w-1.5 h-1.5 rounded-full bg-slate-500 shrink-0";
        });
      }
    }

    function setupCoinInteractions() {
      let dragging = false;
      let moved = false;
      let startX = 0;
      let startY = 0;

      yenCoin.addEventListener("pointerdown", (e) => {
        if (state.isInsertingCoin || state.unlocked) return;
        e.stopPropagation();
        dragging = true;
        moved = false;
        startX = e.clientX;
        startY = e.clientY;
        yenCoin.setPointerCapture(e.pointerId);
        yenCoin.classList.remove("coin-yellow-glow");
        yenCoin.style.transition = "none";
      });

      yenCoin.addEventListener("pointermove", (e) => {
        if (!dragging) return;
        const dx = e.clientX - startX;
        const dy = e.clientY - startY;
        if (Math.hypot(dx, dy) > 6) moved = true;

        yenCoin.style.transform = `translate(${dx}px, ${dy}px) scale(1.08)`;

        const slotRect = coinSlotDropZone.getBoundingClientRect();
        const nearSlot =
          e.clientX >= slotRect.left - 24 &&
          e.clientX <= slotRect.right + 24 &&
          e.clientY >= slotRect.top - 24 &&
          e.clientY <= slotRect.bottom + 24;

        coinSlotDropZone.classList.toggle("coin-slot-drop-active", nearSlot);
      });

      const endDrag = (e) => {
        if (!dragging) return;
        dragging = false;
        coinSlotDropZone.classList.remove("coin-slot-drop-active");
        yenCoin.style.transition = "transform 0.22s ease";

        const slotRect = coinSlotDropZone.getBoundingClientRect();
        const droppedInSlot =
          e.clientX >= slotRect.left - 28 &&
          e.clientX <= slotRect.right + 28 &&
          e.clientY >= slotRect.top - 28 &&
          e.clientY <= slotRect.bottom + 28;

        if (!moved || droppedInSlot) {
          yenCoin.style.transform = "";
          insertCoinIntoMachine();
        } else {
          yenCoin.style.transform = "";
          if (!state.unlocked) yenCoin.classList.add("coin-yellow-glow");
        }
      };

      yenCoin.addEventListener("pointerup", endDrag);
      yenCoin.addEventListener("pointercancel", endDrag);

      // Tapping anywhere inside the yellow-highlighted coin zone also inserts the ¥100 coin
      yenHighlightZone.addEventListener("click", () => {
        if (!state.unlocked) insertCoinIntoMachine();
      });

      // RETURN Lever ejects the ¥100 coin and re-locks the machine
      document.getElementById("coinReturnLever").addEventListener("click", (e) => {
        e.stopPropagation();
        ejectCoinFromMachine();
      });
    }

    /* =========================================================================
       6. STRICT PUSH-BUTTON-ONLY DISPENSING & GLASS TAP FEEDBACK
       ========================================================================= */
    function triggerLockedCoinAlert() {
      soundFX.playLockedBuzz();

      clearTimeout(state.ledResetTimer);
      setLedDisplay("INSERT ¥100", "LOCKED", "red", true);

      yenHighlightZone.classList.remove("yen-zone-urgent");
      void yenHighlightZone.offsetWidth;
      yenHighlightZone.classList.add("yen-zone-urgent");

      state.ledResetTimer = setTimeout(() => {
        yenHighlightZone.classList.remove("yen-zone-urgent");
        if (!state.unlocked) {
          setLedDisplay("INSERT ¥100", "¥0", "red", false);
        }
      }, 1100);
    }

    // Clicking/tapping a drink behind the glass NEVER opens its modal!
    function handleDrinkGlassTap(drinkId, glassEl) {
      if (state.isDispensing) return;

      // Locked state: low lock beep + flash INSERT ¥100 + intensify yellow coin outline
      if (!state.unlocked) {
        triggerLockedCoinAlert();
        return;
      }

      // Unlocked state: subtle glass tap SFX + glass ripple + flash PRESS PUSH + pulse PUSH button below
      soundFX.playGlassTap();

      const svgWrap = glassEl.querySelector(".drink-svg-wrap");
      if (svgWrap) {
        svgWrap.classList.remove("glass-tap-anim");
        void svgWrap.offsetWidth;
        svgWrap.classList.add("glass-tap-anim");
      }

      const ripple = document.createElement("span");
      ripple.className = "glass-ripple-ring top-1/3";
      glassEl.appendChild(ripple);
      setTimeout(() => ripple.remove(), 480);

      clearTimeout(state.ledResetTimer);
      setLedDisplay("PRESS PUSH", "BELOW DRINK", "yellow", true);

      const targetPushBtn = document.getElementById(`push-btn-${drinkId}`);
      if (targetPushBtn) {
        targetPushBtn.classList.remove("push-btn-highlight");
        void targetPushBtn.offsetWidth;
        targetPushBtn.classList.add("push-btn-highlight");
        setTimeout(() => targetPushBtn.classList.remove("push-btn-highlight"), 900);
      }

      state.ledResetTimer = setTimeout(() => {
        if (state.unlocked) {
          setLedDisplay("SELECT", "¥100", "green", false);
        }
      }, 1300);
    }

    // ONLY pressing a physical PUSH button dispenses the drink & opens its modal
    function handlePushButtonPress(drinkId, pushBtnEl) {
      if (state.isDispensing) return;

      if (!state.unlocked) {
        triggerLockedCoinAlert();
        return;
      }

      const drinkIndex = ALL_DRINKS.findIndex((d) => d.id === drinkId);
      if (drinkIndex === -1) return;
      const drink = ALL_DRINKS[drinkIndex];

      state.isDispensing = true;
      clearTimeout(state.ledResetTimer);

      pushBtnEl.classList.add("pressed");
      setTimeout(() => pushBtnEl.classList.remove("pressed"), 260);

      setLedDisplay("DISPENSING", `${drink.code} · ¥${drink.price}`, "green", false);
      soundFX.playDispenseSequence();

      const pickupFlap = document.getElementById("pickupFlap");
      const dispensedCanHolder = document.getElementById("dispensedCanHolder");
      const vmChassis = document.getElementById("vmChassis");

      dispensedCanHolder.innerHTML = `
        <div class="dispensed-can-anim w-8 h-12">
          ${getDrinkSVG(drink.artType)}
        </div>
      `;

      setTimeout(() => {
        pickupFlap.classList.add("dispensing");
        vmChassis.classList.add("vm-shake");
      }, 290);

      setTimeout(() => {
        pickupFlap.classList.remove("dispensing");
        vmChassis.classList.remove("vm-shake");
        setLedDisplay("PICKUP", drink.code, "green", false);
        state.isDispensing = false;
        openPortfolioModal(drinkIndex);
      }, 740);
    }

    /* =========================================================================
       7. PORTFOLIO MODAL RENDERER (RETURN-TO-MACHINE FLOW ONLY)
       ========================================================================= */
    const portfolioModal = document.getElementById("portfolioModal");
    const modalCard = document.getElementById("modalCard");

    function openPortfolioModal(index) {
      const drink = ALL_DRINKS[index];

      document.getElementById("modalHeaderBanner").style.background = drink.bannerColor;
      document.getElementById("modalDrinkThumb").innerHTML = getDrinkSVG(drink.artType);
      document.getElementById("modalDrinkBadge").textContent = `${drink.code} · ${drink.drinkName}`;
      document.getElementById("modalTempBadge").textContent = drink.temp === "cold" ? "COLD" : "HOT";
      document.getElementById("modalTitle").textContent = drink.sectionTitle;

      document.getElementById("nutritionServing").textContent = `Serving: ${drink.serving}`;
      document.getElementById("nutritionPrice").textContent = `¥${drink.price}`;
      document.getElementById("nutritionIngredients").textContent = drink.ingredients;

      document.getElementById("nutritionRows").innerHTML = drink.nutrition
        .map(
          (row) => `
          <div class="py-1.5 flex items-center justify-between">
            <span class="font-semibold text-slate-700">${row.label}</span>
            <span class="font-extrabold text-slate-900">${row.value}</span>
          </div>
        `
        )
        .join("");

      document.getElementById("modalMainBody").innerHTML = buildModalBodyHTML(drink);
      bindModalActions();

      portfolioModal.classList.remove("hidden");
      portfolioModal.classList.add("flex");
      requestAnimationFrame(() => {
        modalCard.classList.remove("scale-95", "opacity-0");
        modalCard.classList.add("scale-100", "opacity-100");
      });
    }

    function buildModalBodyHTML(drink) {
      const c = drink.content;

      if (c.type === "about") {
        return `
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-100 text-emerald-900 text-xs font-bold flex-wrap">
            <span>${PORTFOLIO_DATA.owner.location}</span>
            <span>•</span>
            <span>${PORTFOLIO_DATA.owner.availability}</span>
          </div>
          <h3 class="text-lg sm:text-xl font-extrabold text-slate-900">${c.greeting}</h3>
          ${c.paragraphs.map((p) => `<p class="text-sm sm:text-base text-slate-700">${p}</p>`).join("")}
          <div class="grid grid-cols-3 gap-2.5 pt-1">
            ${c.highlights
              .map(
                (h) => `
                <div class="bg-white border border-slate-200 rounded-xl p-2.5 sm:p-3 text-center shadow-sm">
                  <div class="text-base sm:text-xl font-black text-emerald-700">${h.metric}</div>
                  <div class="text-[11px] font-semibold text-slate-500 mt-0.5">${h.label}</div>
                </div>
              `
              )
              .join("")}
          </div>
          <div class="bg-amber-100/75 border border-amber-300 rounded-xl p-3.5 text-xs sm:text-sm text-amber-950">
            <strong>Tasting Note:</strong> ${c.note}
          </div>
        `;
      }

      if (c.type === "skills") {
        return `
          <p class="text-sm sm:text-base text-slate-700 font-medium">${c.intro}</p>
          <div class="space-y-3.5">
            ${c.categories
              .map(
                (cat) => `
                <div class="bg-white border border-slate-200 rounded-xl p-3.5 sm:p-4 shadow-sm">
                  <h4 class="text-xs font-extrabold uppercase tracking-wider text-sky-700 mb-2">${cat.name}</h4>
                  <div class="flex flex-wrap gap-1.5">
                    ${cat.skills
                      .map(
                        (s) => `<span class="px-2.5 py-1 rounded-lg bg-sky-50 border border-sky-200 text-sky-950 text-xs font-bold">${s}</span>`
                      )
                      .join("")}
                  </div>
                </div>
              `
              )
              .join("")}
          </div>
        `;
      }

      if (c.type === "experience") {
        return `
          <div class="space-y-3.5 relative before:absolute before:left-3 before:top-2 before:bottom-2 before:w-0.5 before:bg-amber-300">
            ${c.roles
              .map(
                (r) => `
                <div class="relative pl-8">
                  <span class="absolute left-1.5 top-1.5 w-3.5 h-3.5 rounded-full bg-amber-800 border-2 border-amber-100"></span>
                  <div class="bg-white border border-slate-200 rounded-xl p-3.5 sm:p-4 shadow-sm">
                    <div class="flex flex-wrap items-center justify-between gap-1">
                      <h4 class="text-sm sm:text-base font-extrabold text-slate-900">${r.role}</h4>
                      <span class="font-mono text-xs font-bold text-amber-900 bg-amber-100 px-2 py-0.5 rounded">${r.period}</span>
                    </div>
                    <div class="text-xs font-bold text-slate-500 mt-0.5">${r.company}</div>
                    <p class="text-xs sm:text-sm text-slate-700 mt-2">${r.summary}</p>
                  </div>
                </div>
              `
              )
              .join("")}
          </div>
          <div class="pt-1">
            <button id="copyResumeSummaryBtn" type="button" class="px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs sm:text-sm font-bold shadow transition cursor-pointer">
              Copy Resume Contact Summary
            </button>
          </div>
        `;
      }

      if (c.type === "project") {
        return `
          <div class="bg-slate-900 text-white rounded-xl p-3.5 sm:p-4 shadow-inner">
            <div class="text-[11px] font-mono uppercase tracking-widest text-amber-300">${drink.drinkName} · ¥${drink.price}</div>
            <p class="text-sm sm:text-base font-bold text-slate-100 mt-1">${c.tagline}</p>
          </div>
          <p class="text-sm sm:text-base text-slate-700">${c.description}</p>
          <div>
            <h4 class="text-xs font-extrabold uppercase tracking-wider text-slate-500 mb-2">Architecture Highlights</h4>
            <ul class="space-y-1.5 text-xs sm:text-sm text-slate-700">
              ${c.highlights
                .map(
                  (item) => `
                  <li class="flex items-start gap-2">
                    <span class="text-emerald-600 font-bold mt-0.5">✓</span>
                    <span>${item}</span>
                  </li>
                `
                )
                .join("")}
            </ul>
          </div>
          <div>
            <h4 class="text-xs font-extrabold uppercase tracking-wider text-slate-500 mb-2">Tech Stack</h4>
            <div class="flex flex-wrap gap-1.5">
              ${c.tags
                .map(
                  (t) => `<span class="px-2.5 py-1 rounded-md bg-slate-100 border border-slate-300 text-slate-800 text-xs font-semibold">${t}</span>`
                )
                .join("")}
            </div>
          </div>
          <div class="flex flex-wrap items-center gap-3 pt-2">
            <a href="${c.liveUrl}" target="_blank" rel="noopener noreferrer" class="px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs sm:text-sm font-bold transition shadow">
              Live Demo ↗
            </a>
            <a href="${c.repoUrl}" target="_blank" rel="noopener noreferrer" class="px-4 py-2.5 rounded-xl bg-white hover:bg-slate-100 border-2 border-slate-900 text-slate-900 text-xs sm:text-sm font-bold transition">
              Source Code ↗
            </a>
          </div>
        `;
      }

      if (c.type === "contact") {
        return `
          <h3 class="text-lg sm:text-xl font-extrabold text-slate-900">${c.heading}</h3>
          <p class="text-sm text-slate-700">${c.subtext}</p>
          <div class="flex flex-wrap gap-2">
            ${c.socials
              .map(
                (s) => `
                <a href="${s.url}" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-xl bg-blue-50 hover:bg-blue-100 border border-blue-200 text-blue-900 text-xs font-extrabold transition">
                  ${s.name} ↗
                </a>
              `
              )
              .join("")}
          </div>
          <div class="bg-white border-2 border-blue-300 rounded-xl p-3.5 flex flex-wrap items-center justify-between gap-2">
            <div class="min-w-0">
              <div class="text-[10px] font-bold uppercase text-blue-700">Direct Email</div>
              <div class="font-mono text-xs sm:text-sm font-bold text-slate-900 break-all">${PORTFOLIO_DATA.owner.email}</div>
            </div>
            <button id="copyEmailBtn" type="button" class="px-3.5 py-2 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold transition cursor-pointer shrink-0">
              Copy Email
            </button>
          </div>
          <form id="contactDirectForm" class="bg-white border border-slate-200 rounded-xl p-4 space-y-3 shadow-sm">
            <div class="text-xs font-extrabold uppercase tracking-wider text-slate-500">Send a Quick Note</div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <input required type="text" placeholder="Your Name" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-blue-600"/>
              <input required type="email" placeholder="your@email.com" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-blue-600"/>
            </div>
            <textarea required rows="2" placeholder="Tell me about your role or project..." class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm focus:outline-none focus:border-blue-600"></textarea>
            <button type="submit" class="w-full sm:w-auto px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs sm:text-sm font-bold transition cursor-pointer">
              Send Message
            </button>
          </form>
        `;
      }

      if (c.type === "mystery") {
        return `
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-200 text-amber-950 text-xs font-black tracking-wide">
            <span>★</span>
            <span>${c.badge}</span>
          </div>
          <h3 class="text-lg sm:text-xl font-extrabold text-slate-900">${c.heading}</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            ${c.facts
              .map(
                (f) => `
                <div class="bg-white border border-amber-200 rounded-xl p-3.5 shadow-sm">
                  <div class="text-xs font-extrabold text-amber-800 uppercase tracking-wide">${f.title}</div>
                  <p class="text-xs sm:text-sm text-slate-700 mt-1.5">${f.detail}</p>
                </div>
              `
              )
              .join("")}
          </div>
        `;
      }

      return "";
    }

    function bindModalActions() {
      const copyEmailBtn = document.getElementById("copyEmailBtn");
      if (copyEmailBtn) {
        copyEmailBtn.addEventListener("click", () => {
          copyToClipboardSafe(PORTFOLIO_DATA.owner.email);
          showToast(`Copied ${PORTFOLIO_DATA.owner.email} to clipboard!`);
        });
      }

      const contactForm = document.getElementById("contactDirectForm");
      if (contactForm) {
        contactForm.addEventListener("submit", (e) => {
          e.preventDefault();
          contactForm.reset();
          showToast("Message sent! Thanks for reaching out.");
        });
      }

      const copyResumeBtn = document.getElementById("copyResumeSummaryBtn");
      if (copyResumeBtn) {
        copyResumeBtn.addEventListener("click", () => {
          copyToClipboardSafe(`${PORTFOLIO_DATA.owner.name} — ${PORTFOLIO_DATA.owner.headline} (${PORTFOLIO_DATA.owner.email})`);
          showToast("Resume contact summary copied!");
        });
      }
    }

    function closePortfolioModal() {
      modalCard.classList.remove("scale-100", "opacity-100");
      modalCard.classList.add("scale-95", "opacity-0");
      setTimeout(() => {
        portfolioModal.classList.add("hidden");
        portfolioModal.classList.remove("flex");
        document.getElementById("dispensedCanHolder").innerHTML = "";
        if (state.unlocked) {
          setLedDisplay("SELECT", "¥100", "green", false);
        }
      }, 180);
    }

    /* =========================================================================
       8. CLIPBOARD & TOAST UTILITIES
       ========================================================================= */
    function copyToClipboardSafe(text) {
      const textarea = document.createElement("textarea");
      textarea.value = text;
      textarea.style.position = "fixed";
      textarea.style.opacity = "0";
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand("copy");
      } catch (err) {
        // Safe fallback
      }
      document.body.removeChild(textarea);
    }

    let toastTimer = null;
    function showToast(message) {
      const toast = document.getElementById("toastBanner");
      document.getElementById("toastText").textContent = message;
      toast.classList.remove("opacity-0", "translate-y-3");
      toast.classList.add("opacity-100", "translate-y-0");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.remove("opacity-100", "translate-y-0");
        toast.classList.add("opacity-0", "translate-y-3");
      }, 2600);
    }

    /* =========================================================================
       9. BOOTSTRAP
       ========================================================================= */
    window.addEventListener("DOMContentLoaded", () => {
      initBranding();
      renderShelves();
      spawnBlossomPetals();
      setupCoinInteractions();

      document.getElementById("muteToggleBtn").addEventListener("click", () => {
        const isMuted = soundFX.toggleMute();
        document.getElementById("soundStatusLabel").textContent = isMuted ? "SFX OFF" : "SFX ON";
        document.getElementById("soundStatusDot").className = isMuted
          ? "w-1.5 h-1.5 rounded-full bg-zinc-500 shrink-0"
          : "w-1.5 h-1.5 rounded-full bg-emerald-400 shrink-0";
      });

      document.getElementById("closeModalTopBtn").addEventListener("click", closePortfolioModal);
      document.getElementById("closeModalBottomBtn").addEventListener("click", closePortfolioModal);
      portfolioModal.addEventListener("click", (e) => {
        if (e.target === portfolioModal) closePortfolioModal();
      });

      window.addEventListener("keydown", (e) => {
        if (e.key === "Escape" && !portfolioModal.classList.contains("hidden")) {
          closePortfolioModal();
        }
      });
    });
  </script>
</body>
</html>
