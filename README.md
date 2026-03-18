<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>حروف مع أحمد</title>

  <style>
    * {
      box-sizing: border-box;
    }

    :root {
      --green: #09a400;
      --green-2: #14b80a;
      --green-dark: #058400;

      --orange: #f2a100;
      --orange-2: #ffb51f;
      --orange-dark: #d88d00;

      --bg-1: #f5f6f8;
      --bg-2: #eceef2;
      --bg-3: #e7e9ee;

      --panel-top: #f8f8f9;
      --panel-mid: #f1f2f4;
      --panel-bottom: #e8eaee;

      --ink: #101010;
      --purple: #9825ab;
      --purple-dark: #7f1e90;

      --hex-w: 118px;
      --hex-h: 104px;
      --hex-border: 4px;
      --row-step: 78px;
      --half-col: calc(var(--hex-w) / 2);
      --board-width: calc(var(--half-col) * 11);
    }

    html, body {
      overflow-x: hidden;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: "Tahoma", "Arial", sans-serif;
      background:
        radial-gradient(circle at 15% 18%, rgba(255,255,255,0.95), transparent 18%),
        radial-gradient(circle at 85% 14%, rgba(255,255,255,0.7), transparent 16%),
        radial-gradient(circle at 50% 100%, rgba(255,255,255,0.45), transparent 25%),
        linear-gradient(180deg, var(--bg-1) 0%, var(--bg-2) 52%, var(--bg-3) 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 28px 18px;
      color: #222;
      position: relative;
    }

    body::before,
    body::after {
      content: "";
      position: fixed;
      border-radius: 999px;
      filter: blur(10px);
      pointer-events: none;
      opacity: 0.55;
      z-index: 0;
    }

    body::before {
      width: 240px;
      height: 240px;
      left: -70px;
      top: 120px;
      background: radial-gradient(circle, rgba(17,188,28,0.16), rgba(17,188,28,0));
    }

    body::after {
      width: 270px;
      height: 270px;
      right: -90px;
      bottom: 80px;
      background: radial-gradient(circle, rgba(255,170,0,0.16), rgba(255,170,0,0));
    }

    .page {
      width: fit-content;
      max-width: 100%;
      position: relative;
      z-index: 1;
    }

    .header {
      display: flex;
      justify-content: center;
      margin-bottom: 24px;
    }

    .logo {
      position: relative;
      display: inline-flex;
      align-items: center;
      gap: 14px;
      padding: 15px 22px;
      border-radius: 24px;
      background: rgba(255,255,255,0.72);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1px solid rgba(255,255,255,0.65);
      box-shadow:
        0 14px 34px rgba(0,0,0,0.08),
        inset 0 1px 0 rgba(255,255,255,0.95);
    }

    .logo::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: inherit;
      background: linear-gradient(135deg, rgba(255,255,255,0.34), rgba(255,255,255,0));
      pointer-events: none;
    }

    .logo-mark {
      width: 24px;
      height: 24px;
      border-radius: 8px;
      overflow: hidden;
      flex-shrink: 0;
      position: relative;
      background:
        linear-gradient(to bottom, var(--green-2) 0 50%, var(--orange-2) 50% 100%);
      box-shadow:
        inset 0 0 0 1px rgba(0,0,0,0.08),
        0 4px 10px rgba(0,0,0,0.08);
    }

    .logo-mark::before,
    .logo-mark::after {
      content: "";
      position: absolute;
      top: 0;
      bottom: 0;
      width: 4px;
      background: rgba(255,166,0,0.95);
    }

    .logo-mark::before { right: 0; }
    .logo-mark::after { left: 0; }

    .logo-text {
      font-size: 32px;
      font-weight: 800;
      line-height: 1;
      letter-spacing: 0.2px;
      color: #1f1f1f;
      text-shadow: 0 1px 0 rgba(255,255,255,0.7);
    }

    .stage {
      position: relative;
      display: inline-block;
    }

    .stage::before,
    .stage::after {
      content: "";
      position: absolute;
      pointer-events: none;
      z-index: 0;
      border-radius: 50%;
      filter: blur(18px);
    }

    .stage::before {
      width: 220px;
      height: 220px;
      left: -50px;
      top: 80px;
      background: radial-gradient(circle, rgba(18,183,29,0.10), transparent 70%);
    }

    .stage::after {
      width: 260px;
      height: 260px;
      right: -60px;
      bottom: 30px;
      background: radial-gradient(circle, rgba(255,170,0,0.11), transparent 70%);
    }

    .frame {
      position: relative;
      display: inline-block;
      overflow: hidden;
      border-radius: 44px;
      padding: 28px 30px;
      background:
        linear-gradient(180deg, rgba(255,255,255,0.16), rgba(255,255,255,0)) top / 100% 100% no-repeat,
        linear-gradient(to right, transparent 0, rgba(255,255,255,0.08) 18%, transparent 36%) top / 100% 100% no-repeat,
        linear-gradient(180deg, var(--green-2) 0%, var(--green) 55%, var(--green-dark) 100%) top / 100% 30px no-repeat,
        linear-gradient(180deg, var(--green-2) 0%, var(--green) 55%, var(--green-dark) 100%) bottom / 100% 30px no-repeat,
        linear-gradient(180deg, var(--orange-2) 0%, var(--orange) 50%, var(--orange-dark) 100%) left / 28px 100% no-repeat,
        linear-gradient(180deg, var(--orange-2) 0%, var(--orange) 50%, var(--orange-dark) 100%) right / 28px 100% no-repeat,
        linear-gradient(180deg, var(--panel-top) 0%, var(--panel-mid) 45%, var(--panel-bottom) 100%);
      box-shadow:
        0 24px 50px rgba(0,0,0,0.14),
        0 8px 18px rgba(0,0,0,0.06),
        inset 0 1px 0 rgba(255,255,255,0.55);
      z-index: 1;
    }

    .frame::before {
      content: "";
      position: absolute;
      inset: 10px;
      border-radius: 32px;
      border: 1px solid rgba(0,0,0,0.05);
      box-shadow: inset 0 1px 0 rgba(255,255,255,0.38);
      pointer-events: none;
    }

    .frame::after {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: inherit;
      background:
        radial-gradient(circle at 12% 10%, rgba(255,255,255,0.26), transparent 16%),
        radial-gradient(circle at 88% 90%, rgba(255,255,255,0.10), transparent 18%);
      pointer-events: none;
    }

    .inner {
      position: relative;
      padding: 30px 30px 34px;
      border-radius: 28px;
      background: transparent;
    }

    .board-wrap {
      display: flex;
      justify-content: center;
      align-items: center;
      width: 100%;
      position: relative;
    }

    .board-wrap::before {
      content: "";
      position: absolute;
      width: min(92%, 780px);
      height: 80%;
      border-radius: 30px;
      background:
        radial-gradient(circle at center, rgba(255,255,255,0.32), rgba(255,255,255,0) 72%);
      filter: blur(14px);
      pointer-events: none;
    }

    .board {
      width: var(--board-width);
      margin-inline: auto;
      display: grid;
      grid-template-columns: repeat(11, var(--half-col));
      grid-auto-rows: var(--row-step);
      justify-content: center;
      align-content: center;
      position: relative;
      padding: 8px 0 16px;
    }

    .hex {
      --fill: #fcfcfc;
      --text: var(--purple);

      appearance: none;
      -webkit-appearance: none;
      border: 0;
      outline: none;
      background: transparent;
      padding: 0;
      margin: 0;
      font: inherit;
      color: inherit;
      width: var(--hex-w);
      height: var(--hex-h);
      position: relative;
      display: block;
      cursor: pointer;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      touch-action: manipulation;
      isolation: isolate;
      transition:
        transform 0.16s ease,
        filter 0.18s ease;
    }

    .hex-outline,
    .hex-fill,
    .hex-gloss {
      position: absolute;
      inset: 0;
      clip-path: polygon(
        50% 0%,
        100% 25%,
        100% 75%,
        50% 100%,
        0% 75%,
        0% 25%
      );
      pointer-events: none;
    }

    .hex-outline {
      background: linear-gradient(180deg, #232323 0%, #111111 100%);
      filter:
        drop-shadow(0 8px 10px rgba(0,0,0,0.08))
        drop-shadow(0 2px 2px rgba(0,0,0,0.05));
    }

    .hex-fill {
      inset: var(--hex-border);
      background-color: var(--fill);
      box-shadow:
        inset 0 1px 0 rgba(255,255,255,0.5),
        inset 0 -10px 18px rgba(0,0,0,0.02);
      transition: background-color 0.2s ease;
    }

    .hex-gloss {
      inset: calc(var(--hex-border) + 1px);
      background:
        linear-gradient(180deg, rgba(255,255,255,0.22), rgba(255,255,255,0) 38%);
      opacity: 0.9;
      z-index: 1;
    }

    .letter {
      position: absolute;
      inset: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 2;
      font-size: 29px;
      font-weight: 800;
      line-height: 1;
      color: var(--text);
      text-shadow: 0 1px 0 rgba(255,255,255,0.22);
      pointer-events: none;
      transition: color 0.2s ease;
    }

    .hex.white {
      --fill: #fbfbfc;
      --text: var(--purple);
    }

    .hex.yellow {
      --fill: #e9bf34;
      --text: #1a1a1a;
    }

    .hex.green {
      --fill: #49b26a;
      --text: #ffffff;
    }

    .hex.orange {
      --fill: #f5a300;
      --text: #ffffff;
    }

    @media (hover: hover) and (pointer: fine) {
      .hex:hover {
        transform: translateY(-3px) scale(1.015);
        filter: brightness(1.015);
      }
    }

    .hex:active {
      transform: scale(0.985);
    }

    .hex:focus-visible .hex-outline {
      filter:
        drop-shadow(0 8px 10px rgba(0,0,0,0.08))
        drop-shadow(0 0 0.5px rgba(0,0,0,0.10));
    }

    @media (max-width: 1100px) {
      :root {
        --hex-w: 98px;
        --hex-h: 86px;
        --hex-border: 3.5px;
        --row-step: 65px;
      }

      .logo-text {
        font-size: 26px;
      }

      .frame {
        padding: 22px;
      }

      .inner {
        padding: 22px 20px 26px;
      }

      .letter {
        font-size: 24px;
      }
    }

    @media (max-width: 760px) {
      :root {
        --hex-w: 74px;
        --hex-h: 65px;
        --hex-border: 3px;
        --row-step: 49px;
      }

      body {
        padding: 14px 10px;
      }

      .header {
        margin-bottom: 16px;
      }

      .logo {
        padding: 11px 14px;
        border-radius: 18px;
        gap: 10px;
      }

      .logo-text {
        font-size: 21px;
      }

      .frame {
        border-radius: 28px;
        padding: 14px;
        background:
          linear-gradient(180deg, rgba(255,255,255,0.15), rgba(255,255,255,0)) top / 100% 100% no-repeat,
          linear-gradient(180deg, var(--green-2) 0%, var(--green) 55%, var(--green-dark) 100%) top / 100% 18px no-repeat,
          linear-gradient(180deg, var(--green-2) 0%, var(--green) 55%, var(--green-dark) 100%) bottom / 100% 18px no-repeat,
          linear-gradient(180deg, var(--orange-2) 0%, var(--orange) 50%, var(--orange-dark) 100%) left / 18px 100% no-repeat,
          linear-gradient(180deg, var(--orange-2) 0%, var(--orange) 50%, var(--orange-dark) 100%) right / 18px 100% no-repeat,
          linear-gradient(180deg, var(--panel-top) 0%, var(--panel-mid) 45%, var(--panel-bottom) 100%);
      }

      .frame::before {
        inset: 8px;
        border-radius: 20px;
      }

      .inner {
        padding: 12px 10px 16px;
      }

      .letter {
        font-size: 18px;
      }
    }
  </style>
</head>
<body>

  <div class="page">
    <div class="header">
      <div class="logo">
        <div class="logo-mark"></div>
        <div class="logo-text">حروف مع أحمد</div>
      </div>
    </div>

    <div class="stage">
      <div class="frame">
        <div class="inner">
          <div class="board-wrap">
            <div class="board" id="board"></div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const letters = [
      "م","ا","ق","س","هـ",
      "ك","ط","ع","و","ل",
      "ف","ن","ص","د","ي",
      "ر","ب","ت","ث","ج",
      "ح","خ","ذ","ز","ش"
    ];

    const colors = ["white", "yellow", "green", "orange"];

    function shuffle(array) {
      const arr = [...array];
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    const shuffled = shuffle(letters);
    const rows = [
      shuffled.slice(0, 5),
      shuffled.slice(5, 10),
      shuffled.slice(10, 15),
      shuffled.slice(15, 20),
      shuffled.slice(20, 25)
    ];

    const board = document.getElementById("board");

    rows.forEach((rowLetters, rowIndex) => {
      rowLetters.forEach((letter, colIndex) => {
        const hex = document.createElement("button");
        hex.type = "button";
        hex.className = "hex white";

        const startCol = (rowIndex % 2 === 0)
          ? 1 + (colIndex * 2)
          : 2 + (colIndex * 2);

        hex.style.gridColumn = `${startCol} / span 2`;
        hex.style.gridRow = String(rowIndex + 1);

        hex.innerHTML = `
          <span class="hex-outline" aria-hidden="true"></span>
          <span class="hex-fill" aria-hidden="true"></span>
          <span class="hex-gloss" aria-hidden="true"></span>
          <span class="letter">${letter}</span>
        `;

        let colorIndex = 0;

        hex.addEventListener("click", () => {
          hex.classList.remove(colors[colorIndex]);
          colorIndex = (colorIndex + 1) % colors.length;
          hex.classList.add(colors[colorIndex]);
        });

        board.appendChild(hex);
      });
    });
  </script>

</body>
</html>
