(https://github.com/user-attachments/files/36618460/index.html)[Up<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Скважина с УЭЦН + АФК Э6-80х80х21 ХЛ — 3D (АО «ВЧНГ»)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #050608;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
    }
    canvas {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: none;
    }
    .oled-scroll::-webkit-scrollbar {
      width: 5px;
    }
    .oled-scroll::-webkit-scrollbar-track {
      background: rgba(255, 255, 255, 0.03);
    }
    .oled-scroll::-webkit-scrollbar-thumb {
      background: rgba(225, 29, 72, 0.45);
      border-radius: 9999px;
    }
    input[type="range"].oled-slider {
      -webkit-appearance: none;
      appearance: none;
      height: 5px;
      border-radius: 9999px;
      background: #1c2028;
      outline: none;
    }
    input[type="range"].oled-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 15px;
      height: 15px;
      border-radius: 9999px;
      background: #e11d48;
      border: 2px solid #fecdd3;
      cursor: pointer;
      box-shadow: 0 0 8px rgba(225, 29, 72, 0.6);
      transition: transform 0.12s ease;
    }
    input[type="range"].oled-slider::-webkit-slider-thumb:hover {
      transform: scale(1.15);
    }
    input[type="range"].oled-slider::-moz-range-thumb {
      width: 15px;
      height: 15px;
      border-radius: 9999px;
      background: #e11d48;
      border: 2px solid #fecdd3;
      cursor: pointer;
    }
    /* Industrial Control Station (СУ) Cabinet Shell */
    .su-cabinet-shell {
      position: relative;
      background: linear-gradient(158deg, #525d69 0%, #313a45 48%, #1e252e 100%);
      border: 2px solid #6b7785;
      border-radius: 20px;
      box-shadow:
        0 28px 70px rgba(0, 0, 0, 0.72),
        0 6px 18px rgba(0, 0, 0, 0.45),
        inset 0 1px 0 rgba(255, 255, 255, 0.22),
        inset 0 -3px 8px rgba(0, 0, 0, 0.45);
      padding: 10px;
    }
    .su-gasket {
      background: #14191f;
      border-radius: 13px;
      padding: 3px;
      box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.75);
    }
    .su-faceplate {
      position: relative;
      background:
        repeating-linear-gradient(
          90deg,
          rgba(255, 255, 255, 0.04) 0px,
          rgba(255, 255, 255, 0.04) 1px,
          transparent 1px,
          transparent 3px
        ),
        linear-gradient(180deg, #e3e8e4 0%, #d4dbd6 48%, #c7d0ca 100%);
      border: 1px solid #8f9b93;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.75), inset 0 -2px 5px rgba(0, 0, 0, 0.14);
    }
    .su-screw {
      position: absolute;
      width: 11px;
      height: 11px;
      border-radius: 9999px;
      background: radial-gradient(circle at 35% 35%, #d6dde3 0%, #86919c 55%, #3d4650 100%);
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.75), inset 0 0 0 1px rgba(0, 0, 0, 0.4);
      pointer-events: none;
      z-index: 3;
    }
    .su-screw::after {
      content: '';
      position: absolute;
      top: 50%;
      left: 2px;
      right: 2px;
      height: 1.5px;
      background: rgba(20, 26, 32, 0.75);
      transform: translateY(-50%) rotate(-32deg);
      border-radius: 1px;
    }
    .su-led-bezel {
      width: 30px;
      height: 30px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at 30% 28%, #eef2f5 0%, #8a959f 48%, #343d47 100%);
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.35), inset 0 2px 3px rgba(0, 0, 0, 0.55);
    }
    .su-lcd-bezel {
      position: relative;
      background: linear-gradient(180deg, #272f36 0%, #171c21 100%);
      border-radius: 11px;
      padding: 6px;
      border: 1px solid #4c5660;
      box-shadow:
        inset 0 2px 7px rgba(0, 0, 0, 0.8),
        0 1px 0 rgba(255, 255, 255, 0.65);
    }
    .su-lcd-screen {
      position: relative;
      background: linear-gradient(160deg, #c1cec0 0%, #b4c2b2 55%, #a7b6a6 100%);
      border: 1.5px solid #59675c;
      border-radius: 6px;
      box-shadow: inset 0 3px 12px rgba(0, 0, 0, 0.28);
      overflow: hidden;
    }
    .su-lcd-screen::before {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(128deg, rgba(255, 255, 255, 0.24) 0%, rgba(255, 255, 255, 0.05) 34%, transparent 50%);
      pointer-events: none;
    }
    .su-key {
      box-shadow:
        inset 0 1px 0 rgba(255, 255, 255, 0.26),
        inset 0 -2px 0 rgba(0, 0, 0, 0.28),
        0 2px 3px rgba(0, 0, 0, 0.26);
      border: 1px solid rgba(5, 46, 22, 0.45);
      transition: transform 0.08s ease, box-shadow 0.08s ease, background-color 0.12s ease;
    }
    .su-key:active {
      transform: translateY(1px) scale(0.97);
      box-shadow: inset 0 2px 3px rgba(0, 0, 0, 0.35);
    }
    .su-vent-slot {
      width: 14px;
      height: 3px;
      border-radius: 999px;
      background: #14191f;
      box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.8), 0 1px 0 rgba(255, 255, 255, 0.1);
    }
  </style>
</head>
<body class="bg-[#050608] text-slate-100 select-none">
  <div id="canvas-wrap" class="relative w-full h-full">
    <!-- Left Collapsible Compact Toolbar (Hidden by default so viewport is clean on mobile) -->
    <div id="left-wrap" class="fixed top-3 left-3 z-20 flex flex-col gap-1.5 items-start">
      <button
        id="btnToggleLeftMenu"
        type="button"
        class="px-3 py-2 rounded-xl bg-[#050608]/90 border border-white/15 text-xs font-semibold tracking-wide text-slate-100 backdrop-blur-md shadow-xl hover:border-rose-500/40 transition active:scale-95"
      >
        ☰ Вид
      </button>

      <div id="left-toolbar" class="hidden flex flex-col gap-1.5 max-w-[162px]">
        <button
          id="btnMode3D"
          type="button"
          class="flex items-center justify-between gap-2 px-2.5 py-2 rounded-xl bg-[#050608]/90 border border-white/10 text-[11px] font-medium text-white backdrop-blur-xl shadow-xl hover:border-rose-500/40 transition active:scale-95"
        >
          <span class="flex items-center gap-1.5">
            <span id="modeDot" class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span id="modeText">3D режим</span>
          </span>
          <span id="modePill" class="w-7 h-4 rounded-full bg-rose-600 relative transition">
            <span id="modeKnob" class="absolute top-0.5 right-0.5 w-3 h-3 rounded-full bg-white transition-all"></span>
          </span>
        </button>

        <div class="grid grid-cols-1 gap-1 pt-0.5">
          <button id="camAll" type="button" class="px-2.5 py-1.5 rounded-xl bg-[#050608]/90 border border-white/10 text-[10.5px] font-medium text-amber-200 hover:bg-white/10 backdrop-blur-xl shadow-lg text-left transition active:scale-95">
            Общий вид
          </button>
          <button id="camTree" type="button" class="px-2.5 py-1.5 rounded-xl bg-[#050608]/90 border border-white/10 text-[10.5px] font-medium text-slate-200 hover:bg-white/10 backdrop-blur-xl shadow-lg text-left transition active:scale-95">
            Устье (АФК)
          </button>
          <button id="camSU" type="button" class="px-2.5 py-1.5 rounded-xl bg-[#050608]/90 border border-white/10 text-[10.5px] font-medium text-slate-200 hover:bg-white/10 backdrop-blur-xl shadow-lg text-left transition active:scale-95">
            СУ и ТМПН
          </button>
          <button id="camESP" type="button" class="px-2.5 py-1.5 rounded-xl bg-[#050608]/90 border border-white/10 text-[10.5px] font-medium text-cyan-200 hover:bg-white/10 backdrop-blur-xl shadow-lg text-left transition active:scale-95">
            УЭЦН / Забой
          </button>
          <button id="camCasing" type="button" class="px-2.5 py-1.5 rounded-xl bg-[#050608]/90 border border-white/10 text-[10.5px] font-medium text-slate-200 hover:bg-white/10 backdrop-blur-xl shadow-lg text-left transition active:scale-95">
            Обсадные колонны
          </button>
        </div>

        <div class="grid grid-cols-2 gap-1 pt-0.5">
          <button id="btnZoomIn" type="button" class="px-2 py-1.5 rounded-xl bg-[#050608]/90 border border-white/10 text-[11px] font-medium text-slate-200 hover:bg-white/10 backdrop-blur-xl shadow-lg text-center transition active:scale-95">
            +
          </button>
          <button id="btnZoomOut" type="button" class="px-2 py-1.5 rounded-xl bg-[#050608]/90 border border-white/10 text-[11px] font-medium text-slate-200 hover:bg-white/10 backdrop-blur-xl shadow-lg text-center transition active:scale-95">
            −
          </button>
        </div>

        <button
          id="btnToggleCallouts"
          type="button"
          class="px-2.5 py-1.5 rounded-xl bg-rose-600/90 border border-rose-400/30 text-[10.5px] font-medium text-white hover:bg-rose-500 backdrop-blur-xl shadow-lg text-left transition active:scale-95"
        >
          Выноски (АФК / УЭЦН)
        </button>

        <button
          id="btnToggleXray"
          type="button"
          class="px-2.5 py-1.5 rounded-xl bg-sky-600/90 border border-sky-400/30 text-[10.5px] font-medium text-white hover:bg-sky-500 backdrop-blur-xl shadow-lg text-left transition active:scale-95"
        >
          Разрез труб / колонн
        </button>

        <div id="flow-legend" class="mt-0.5 px-2.5 py-2 rounded-xl bg-[#050608]/85 border border-white/10 backdrop-blur-xl shadow-lg text-[10px] space-y-1">
          <div class="flex items-center gap-2 text-amber-200">
            <span class="w-2.5 h-2.5 rounded-full bg-amber-600 ring-1 ring-amber-300/70 inline-block"></span>
            <span>Нефть (подача ЭЦН)</span>
          </div>
          <div class="flex items-center gap-2 text-sky-200">
            <span class="w-2.5 h-2.5 rounded-full bg-cyan-400 ring-1 ring-cyan-200/80 inline-block"></span>
            <span>Газ (сепарация / верх)</span>
          </div>
          <div class="flex items-center gap-2 text-orange-200">
            <span class="w-2.5 h-2.5 rounded-sm bg-orange-500 ring-1 ring-orange-200/70 inline-block"></span>
            <span>Кабель УЭЦН (КВ −Z)</span>
          </div>
        </div>

        <button
          id="btnToggleEdgeScroll"
          type="button"
          class="hidden md:block px-2.5 py-1.5 rounded-xl bg-emerald-600/80 border border-emerald-400/30 text-[10.5px] font-medium text-white hover:bg-emerald-500 backdrop-blur-xl shadow-lg text-left transition active:scale-95"
        >
          Край экрана: ВКЛ
        </button>

        <div class="hidden md:block px-2.5 py-2 rounded-xl bg-[#050608]/85 border border-white/10 backdrop-blur-xl shadow-lg text-[9.5px] text-slate-300 space-y-0.5 leading-snug">
          <div class="font-semibold text-amber-200 mb-0.5">ПК (Northgard)</div>
          <div><b class="text-white">WASD / ↑↓←→</b> — сдвиг</div>
          <div><b class="text-white">Shift</b> — быстрее</div>
          <div><b class="text-white">Q / E</b> — поворот</div>
          <div><b class="text-white">СКМ</b> — тащить карту</div>
          <div><b class="text-white">ПКМ</b> — вращать 3D</div>
          <div><b class="text-white">Колесо</b> — масштаб</div>
          <div><b class="text-white">ЛКМ</b> — клик по узлам</div>
          <div><b class="text-white">1–5 / R</b> — виды / сброс</div>
        </div>
      </div>
    </div>

    <!-- Subtle desktop Northgard controls bar -->
    <div id="ng-controls-hint" class="hidden lg:flex fixed bottom-3 left-3 z-10 items-center gap-2.5 px-3 py-1.5 rounded-xl bg-[#050608]/75 border border-white/10 text-[10px] text-slate-300 backdrop-blur-md shadow-lg pointer-events-none">
      <span><b class="text-slate-100">WASD/↑↓←→</b> сдвиг</span>
      <span class="text-white/20">·</span>
      <span><b class="text-slate-100">СКМ</b> панорама</span>
      <span class="text-white/20">·</span>
      <span><b class="text-slate-100">ПКМ/Q,E</b> поворот</span>
      <span class="text-white/20">·</span>
      <span><b class="text-slate-100">Колесо</b> зум</span>
      <span class="text-white/20">·</span>
      <span><b class="text-slate-100">ЛКМ</b> выбор</span>
      <span class="text-white/20">·</span>
      <span><b class="text-slate-100">1–5</b> виды</span>
    </div>

    <!-- Right Toggle Button for Mobile / Drawer -->
    <button
      id="hud-toggle"
      type="button"
      class="fixed top-3 right-3 z-30 px-3.5 py-2 rounded-xl bg-[#050608]/90 border border-white/15 text-xs font-semibold tracking-wide text-rose-400 backdrop-blur-md shadow-xl hover:border-rose-500/40 transition active:scale-95"
    >
      Управление
    </button>

    <!-- Floating Hover Tooltip -->
    <div
      id="callout-tooltip"
      class="pointer-events-none fixed z-40 hidden max-w-[265px] rounded-xl bg-black/92 border border-rose-500/40 px-3 py-2 text-[11px] leading-snug text-slate-100 shadow-2xl backdrop-blur-md"
    >
      <div class="font-semibold text-rose-400" id="tt-title"></div>
      <div class="text-slate-300 mt-0.5" id="tt-desc"></div>
    </div>

    <!-- Pitch-Black OLED Control Panel -->
    <aside
      id="hud"
      class="oled-scroll fixed top-14 right-3 z-20 w-[calc(100vw-1.5rem)] max-w-[340px] max-h-[calc(100vh-4.5rem)] overflow-y-auto rounded-2xl bg-[#050608]/92 border border-white/10 p-3.5 backdrop-blur-xl shadow-2xl transition-transform duration-200 translate-x-[115%]"
    >
      <!-- Header -->
      <div class="flex items-start justify-between border-b border-white/10 pb-2.5 mb-2.5">
        <div>
          <h1 class="text-[13px] font-semibold tracking-tight text-white">Скважина с УЭЦН · АФК Э6-80х80х21</h1>
          <p class="text-[10px] text-slate-400">АО «ВЧНГ» · Наземное оборудование, НКТ и 5 колонн</p>
        </div>
        <span id="espBadge" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-[9.5px] font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">
          <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
          УЭЦН
        </span>
      </div>

      <!-- Tab Switcher -->
      <div class="grid grid-cols-4 gap-1 p-0.5 rounded-xl bg-white/[0.04] border border-white/10 mb-3 text-[9.5px]">
        <button id="tab-ctrl" type="button" class="py-1.5 rounded-lg font-medium bg-rose-600 text-white transition">
          Управл.
        </button>
        <button id="tab-spec" type="button" class="py-1.5 rounded-lg font-medium text-slate-400 hover:text-white transition">
          АФК 1–17
        </button>
        <button id="tab-esp" type="button" class="py-1.5 rounded-lg font-medium text-slate-400 hover:text-white transition">
          УЭЦН
        </button>
        <button id="tab-krs" type="button" class="py-1.5 rounded-lg font-medium text-slate-400 hover:text-white transition">
          Бур/КРС
        </button>
      </div>

      <!-- Controls View -->
      <div id="view-ctrl" class="space-y-2.5 text-[11px]">
        <!-- ESP Surface Control Station (СУ + ТМПН) -->
        <div class="rounded-xl bg-emerald-950/30 border border-emerald-500/30 p-2.5 space-y-2">
          <div class="flex items-center justify-between">
            <span class="text-[10px] uppercase tracking-wider font-semibold text-emerald-300">Станция управления (СУ)</span>
            <button
              id="btnEspToggle"
              type="button"
              class="px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-[10px] transition active:scale-95"
            >
              РАБОТА (СТОП)
            </button>
          </div>

          <div>
            <div class="flex justify-between mb-1">
              <label for="espFreq" class="text-slate-200">Частота ЧРП (35–55 Гц)</label>
              <span id="lblFreq" class="tabular-nums text-emerald-300 font-semibold">46.5 Гц</span>
            </div>
            <input id="espFreq" type="range" min="35" max="55" step="0.5" value="46.5" class="oled-slider w-full" />
            <div class="grid grid-cols-4 gap-1 mt-1.5">
              <button type="button" data-hz="40" class="hz-btn py-1 rounded-md bg-white/[0.06] border border-white/10 text-[9.5px] font-semibold text-slate-200 hover:border-emerald-400/50 transition">40 Гц</button>
              <button type="button" data-hz="46.5" class="hz-btn py-1 rounded-md bg-emerald-500/25 border border-emerald-400/60 text-[9.5px] font-semibold text-emerald-200 transition">46.5</button>
              <button type="button" data-hz="50" class="hz-btn py-1 rounded-md bg-white/[0.06] border border-white/10 text-[9.5px] font-semibold text-slate-200 hover:border-emerald-400/50 transition">50 Гц</button>
              <button type="button" data-hz="55" class="hz-btn py-1 rounded-md bg-white/[0.06] border border-white/10 text-[9.5px] font-semibold text-slate-200 hover:border-emerald-400/50 transition">55 Гц</button>
            </div>
          </div>

          <div class="grid grid-cols-3 gap-1.5 text-center">
            <div class="rounded-lg bg-[#050608]/80 border border-white/10 py-1.5 px-1">
              <div class="text-[9px] text-slate-400">Ток ПЭД</div>
              <div class="text-[11px] font-semibold tabular-nums text-amber-300"><span id="rAmp">42.5</span> А</div>
            </div>
            <div class="rounded-lg bg-[#050608]/80 border border-white/10 py-1.5 px-1">
              <div class="text-[9px] text-slate-400">Напряж.</div>
              <div class="text-[11px] font-semibold tabular-nums text-sky-300"><span id="rVolt">1.85</span> кВ</div>
            </div>
            <div class="rounded-lg bg-[#050608]/80 border border-white/10 py-1.5 px-1">
              <div class="text-[9px] text-slate-400">Подача Q</div>
              <div class="text-[11px] font-semibold tabular-nums text-emerald-300"><span id="rQ">145</span> м³</div>
            </div>
          </div>
          <button
            id="btnOpenSuModal"
            type="button"
            class="w-full py-1.5 px-2.5 rounded-lg bg-[#c5d4c2]/15 hover:bg-[#c5d4c2]/25 border border-[#8fb391]/40 text-[#d5e8d4] font-semibold text-[10.5px] transition active:scale-95"
          >
            Открыть панель СУ (экран оператора)
          </button>
          <div class="text-[9.5px] text-slate-400">
            Также можно нажать прямо на 3D-шкаф станции управления, чтобы открыть экран.
          </div>
        </div>

        <!-- Телеметрия ТМС (погружная термоманометрическая система) -->
        <div class="rounded-xl bg-cyan-950/25 border border-cyan-500/30 p-2.5 space-y-1.5">
          <div class="flex items-center justify-between">
            <span class="text-[10px] uppercase tracking-wider font-semibold text-cyan-300">Телеметрия ТМС</span>
            <span id="tmsStatus" class="text-[9px] font-semibold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300">ОНЛАЙН</span>
          </div>
          <div class="grid grid-cols-3 gap-1.5 text-center">
            <div class="rounded-lg bg-[#050608]/80 border border-white/10 py-1.5 px-1">
              <div class="text-[8.5px] text-slate-400">P приёма</div>
              <div class="text-[10.5px] font-semibold tabular-nums text-cyan-200"><span id="tmsP">72.6</span> <span class="text-[8.5px]">ат</span></div>
            </div>
            <div class="rounded-lg bg-[#050608]/80 border border-white/10 py-1.5 px-1">
              <div class="text-[8.5px] text-slate-400">T обмотки</div>
              <div class="text-[10.5px] font-semibold tabular-nums text-amber-200"><span id="tmsT">26.2</span> <span class="text-[8.5px]">°C</span></div>
            </div>
            <div class="rounded-lg bg-[#050608]/80 border border-white/10 py-1.5 px-1">
              <div class="text-[8.5px] text-slate-400">R изол.</div>
              <div class="text-[10.5px] font-semibold tabular-nums text-emerald-300"><span id="tmsR">9999</span> <span class="text-[8.5px]">кОм</span></div>
            </div>
            <div class="rounded-lg bg-[#050608]/80 border border-white/10 py-1.5 px-1">
              <div class="text-[8.5px] text-slate-400">Вибр. X/Y</div>
              <div class="text-[10.5px] font-semibold tabular-nums text-slate-100"><span id="tmsVxy">1.15</span></div>
            </div>
            <div class="rounded-lg bg-[#050608]/80 border border-white/10 py-1.5 px-1">
              <div class="text-[8.5px] text-slate-400">Вибр. Z</div>
              <div class="text-[10.5px] font-semibold tabular-nums text-slate-100"><span id="tmsVz">0.19</span></div>
            </div>
            <div class="rounded-lg bg-[#050608]/80 border border-white/10 py-1.5 px-1">
              <div class="text-[8.5px] text-slate-400">T жидк.</div>
              <div class="text-[10.5px] font-semibold tabular-nums text-sky-200"><span id="tmsTf">21.4</span> <span class="text-[8.5px]">°C</span></div>
            </div>
          </div>
        </div>

        <!-- Условия / Имитация проблем (для обучения мастера, механика и нач. участка) -->
        <div class="rounded-xl bg-amber-950/25 border border-amber-500/30 p-2.5 space-y-1.5">
          <div class="flex items-center justify-between">
            <span class="text-[10px] uppercase tracking-wider font-semibold text-amber-300">Условия · Имитация проблем</span>
            <span id="faultBadge" class="text-[9.5px] font-semibold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300">Норма</span>
          </div>
          <select id="selFault" class="w-full rounded-lg bg-[#0b0e13] border border-amber-500/35 px-2 py-1.5 text-[11px] text-amber-200 outline-none focus:border-amber-400">
            <option value="normal" selected>Нормальная работа скважины</option>
            <option value="aspo">АСПО (запарафинивание НКТ и ШДФ)</option>
            <option value="gaslock">Газовая пробка (срыв подачи ЭЦН)</option>
            <option value="jam">Мехпримеси / клин вала ЭЦН</option>
            <option value="insulation">Снижение R изоляции кабеля/ПЭД</option>
            <option value="hydrate">Гидраты (перемерзание штуцера ШДФ)</option>
            <option value="highann">Высокое Pзат (зажат затруб, поз. 4)</option>
            <option value="mkp">Межколонное давление (МКТ / негерм. колонны)</option>
          </select>
          <div id="faultHint" class="text-[9.5px] leading-snug text-slate-300 bg-black/35 rounded-lg px-2 py-1.5 border border-white/5">
            Штатный режим: параметры ПЭД, затрубья и устья в норме.
          </div>
          <button
            id="btnFixFault"
            type="button"
            class="hidden w-full py-1.5 px-2.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white font-semibold text-[10.5px] transition shadow"
          >
            Устранить проблему
          </button>
        </div>

        <div class="text-[10px] text-slate-400 bg-white/[0.03] border border-white/5 rounded-lg px-2.5 py-1.5">
          Нажмите в 3D на красный маховик, БРС-пробку (16) или кран пробоотборника (13).
        </div>

        <div>
          <div class="flex justify-between mb-1">
            <label for="vLub" class="text-slate-300">Поз. 6 — Лубрикаторная задвижка</label>
            <span id="lblLub" class="tabular-nums text-rose-300 font-semibold">0%</span>
          </div>
          <input id="vLub" type="range" min="0" max="1" step="0.01" value="0" class="oled-slider w-full" />
        </div>

        <div>
          <div class="flex justify-between mb-1">
            <label for="lubLen" class="text-slate-300">Поз. 10 — Высота лубрикатора (1,5–12 м)</label>
            <span id="lblLubLen" class="tabular-nums text-amber-300 font-semibold">6.0 м</span>
          </div>
          <input id="lubLen" type="range" min="1.5" max="12" step="0.5" value="6.0" class="oled-slider w-full" />
        </div>

        <button id="btnLubPlug" type="button" class="w-full py-1.5 px-2.5 rounded-lg bg-white/[0.05] border border-white/10 text-[10.5px] text-slate-200 hover:border-rose-500/40 transition">
          Пробка лубрикатора (10): Закрыта ✓
        </button>

        <div>
          <div class="flex justify-between mb-1">
            <label for="vCenter" class="text-slate-300">Поз. 7 — Центральная задвижка</label>
            <span id="lblCenter" class="tabular-nums text-rose-300 font-semibold">100%</span>
          </div>
          <input id="vCenter" type="range" min="0" max="1" step="0.01" value="1" class="oled-slider w-full" />
        </div>

        <!-- Technological Gate Valves -->
        <div class="pt-1 border-t border-white/10 space-y-2">
          <div class="text-[10px] uppercase tracking-wider text-slate-400">Технологические задвижки (перекрыты)</div>

          <div>
            <div class="flex justify-between mb-1">
              <label for="vTopR1" class="text-slate-300">Поз. 1.1 — Буферная (ближняя)</label>
              <span id="lblTopR1" class="tabular-nums text-rose-300 font-semibold">0%</span>
            </div>
            <input id="vTopR1" type="range" min="0" max="1" step="0.01" value="0" class="oled-slider w-full" />
          </div>

          <div>
            <div class="flex justify-between mb-1">
              <label for="vTopR2" class="text-slate-300">Поз. 1.2 — Техн. буферная (дальняя)</label>
              <span id="lblTopR2" class="tabular-nums text-rose-300 font-semibold">0%</span>
            </div>
            <input id="vTopR2" type="range" min="0" max="1" step="0.01" value="0" class="oled-slider w-full" />
          </div>

          <div>
            <div class="flex justify-between mb-1">
              <label for="vMidR1" class="text-slate-300">Поз. 2.1 — Затрубная (ближняя)</label>
              <span id="lblMidR1" class="tabular-nums text-rose-300 font-semibold">0%</span>
            </div>
            <input id="vMidR1" type="range" min="0" max="1" step="0.01" value="0" class="oled-slider w-full" />
          </div>

          <div>
            <div class="flex justify-between mb-1">
              <label for="vMidR2" class="text-slate-300">Поз. 2.2 — Техн. затрубная (дальняя)</label>
              <span id="lblMidR2" class="tabular-nums text-rose-300 font-semibold">0%</span>
            </div>
            <input id="vMidR2" type="range" min="0" max="1" step="0.01" value="0" class="oled-slider w-full" />
          </div>
        </div>

        <div class="pt-1 border-t border-white/10 space-y-2">
          <div>
            <div class="flex justify-between mb-1">
              <label for="vLin" class="text-slate-300">Поз. 3 — Линейная задвижка</label>
              <span id="lblLin" class="tabular-nums text-rose-300 font-semibold">85%</span>
            </div>
            <input id="vLin" type="range" min="0" max="1" step="0.01" value="0.85" class="oled-slider w-full" />
          </div>

          <div>
            <div class="flex justify-between mb-1">
              <label for="selChoke" class="text-slate-300">Поз. 14 — Штуцер (ШДФ)</label>
              <span id="lblChoke" class="tabular-nums text-amber-300 font-semibold">12 мм</span>
            </div>
            <input id="selChoke" type="hidden" value="12" />
            <div id="chokeBtns" class="grid grid-cols-5 gap-1">
              <button type="button" data-mm="0" class="choke-btn py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-300 hover:border-amber-400/50 transition">0</button>
              <button type="button" data-mm="3" class="choke-btn py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-200 hover:border-amber-400/50 transition">3</button>
              <button type="button" data-mm="4" class="choke-btn py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-200 hover:border-amber-400/50 transition">4</button>
              <button type="button" data-mm="5" class="choke-btn py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-200 hover:border-amber-400/50 transition">5</button>
              <button type="button" data-mm="6" class="choke-btn py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-200 hover:border-amber-400/50 transition">6</button>
              <button type="button" data-mm="8" class="choke-btn py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-200 hover:border-amber-400/50 transition">8</button>
              <button type="button" data-mm="10" class="choke-btn py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-200 hover:border-amber-400/50 transition">10</button>
              <button type="button" data-mm="12" class="choke-btn py-1.5 rounded-lg bg-amber-500/30 border border-amber-400 text-[10.5px] font-semibold text-amber-200 transition">12</button>
              <button type="button" data-mm="18" class="choke-btn col-span-2 py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-200 hover:border-amber-400/50 transition">18 мм</button>
            </div>
          </div>

          <div>
            <div class="flex justify-between mb-1">
              <label for="vAnnLine" class="text-slate-300">Поз. 4 — Затрубная в линию (сброс газа)</label>
              <span id="lblAnnLine" class="tabular-nums text-rose-300 font-semibold">70%</span>
            </div>
            <input id="vAnnLine" type="range" min="0" max="1" step="0.01" value="0.7" class="oled-slider w-full" />
          </div>

          <div>
            <div class="flex justify-between mb-1">
              <label for="vLowR" class="text-slate-300">Поз. 5 — Колонная головка (15)</label>
              <span id="lblLowR" class="tabular-nums text-rose-300 font-semibold">0%</span>
            </div>
            <input id="vLowR" type="range" min="0" max="1" step="0.01" value="0" class="oled-slider w-full" />
          </div>
        </div>

        <!-- Working Sampler Control (Поз. 13) -->
        <div class="pt-1 border-t border-white/10 space-y-1.5">
          <div class="flex items-center justify-between">
            <span class="text-[10px] uppercase tracking-wider text-slate-400">Поз. 13 — Пробоотборник</span>
            <span id="lblSampleFill" class="tabular-nums text-[10px] text-amber-300 font-semibold">Колба: 0%</span>
          </div>
          <div class="grid grid-cols-2 gap-1.5">
            <button id="btnSampler" type="button" class="py-1.5 px-2 rounded-lg bg-white/[0.05] border border-white/10 text-[10.5px] text-slate-200 hover:border-amber-400/50 transition">
              Открыть кран
            </button>
            <button id="btnEmptyBottle" type="button" class="py-1.5 px-2 rounded-lg bg-white/[0.05] border border-white/10 text-[10.5px] text-slate-300 hover:bg-white/10 transition">
              Слить колбу
            </button>
          </div>
        </div>

        <div class="pt-1 border-t border-white/10 space-y-1.5">
          <div class="text-[10px] uppercase tracking-wider text-slate-400">Поз. 16 — БРС пробки (открутить)</div>
          <div class="grid grid-cols-3 gap-1">
            <button id="btnBrsTop" type="button" class="py-1.5 px-1.5 rounded-lg bg-white/[0.05] border border-white/10 text-[10px] text-slate-200 hover:border-rose-500/40 transition">
              Буфер. ✓
            </button>
            <button id="btnBrsMid" type="button" class="py-1.5 px-1.5 rounded-lg bg-white/[0.05] border border-white/10 text-[10px] text-slate-200 hover:border-rose-500/40 transition">
              Затруб. ✓
            </button>
            <button id="btnBrsLow" type="button" class="py-1.5 px-1.5 rounded-lg bg-white/[0.05] border border-white/10 text-[10px] text-slate-200 hover:border-rose-500/40 transition">
              Кол.гол. ✓
            </button>
          </div>
        </div>

        <div class="pt-1 border-t border-white/10 space-y-2">
          <div>
            <div class="flex justify-between mb-1">
              <label for="gasRatio" class="text-slate-200 font-medium">Газовый фактор (доля газа)</label>
              <span id="lblGasRatio" class="tabular-nums text-cyan-300 font-semibold">45%</span>
            </div>
            <input id="gasRatio" type="range" min="0" max="1" step="0.01" value="0.45" class="oled-slider w-full" />
          </div>
        </div>

        <div class="space-y-1.5 pt-1">
          <label class="flex items-center justify-between px-2.5 py-2 rounded-xl bg-white/[0.03] border border-white/10 cursor-pointer hover:bg-white/[0.06] transition">
            <span class="text-slate-200">Поток нефти и газа</span>
            <input id="chkFlow" type="checkbox" checked class="w-4 h-4 accent-cyan-400 rounded cursor-pointer" />
          </label>
          <label class="flex items-center justify-between px-2.5 py-2 rounded-xl bg-white/[0.03] border border-white/10 cursor-pointer hover:bg-white/[0.06] transition">
            <span class="text-slate-200">Разрез труб и колонн</span>
            <input id="chkXray" type="checkbox" checked class="w-4 h-4 accent-sky-500 rounded cursor-pointer" />
          </label>
          <label class="flex items-center justify-between px-2.5 py-2 rounded-xl bg-white/[0.03] border border-white/10 cursor-pointer hover:bg-white/[0.06] transition">
            <span class="text-slate-200">Поз. 8 — Ввертной шариковый клапан</span>
            <input id="chkValve" type="checkbox" checked class="w-4 h-4 accent-rose-500 rounded cursor-pointer" />
          </label>
          <label class="flex items-center justify-between px-2.5 py-2 rounded-xl bg-white/[0.03] border border-white/10 cursor-pointer hover:bg-white/[0.06] transition">
            <span class="text-slate-200">3D-выноски</span>
            <input id="chkLabels" type="checkbox" checked class="w-4 h-4 accent-rose-500 rounded cursor-pointer" />
          </label>
        </div>

        <!-- Real-time Pressure & Flow Readouts -->
        <div class="grid grid-cols-2 gap-1.5 pt-1">
          <div class="rounded-xl bg-[#0b0e13] border border-white/10 p-2">
            <div class="text-[9.5px] uppercase tracking-wider text-slate-400">Pбуф (Поз. 12)</div>
            <div class="mt-0.5 text-xs font-semibold tabular-nums text-white"><span id="rTop">0.0</span> <span class="text-[10px] text-slate-400">МПа</span></div>
          </div>
          <div class="rounded-xl bg-[#0b0e13] border border-white/10 p-2">
            <div class="text-[9.5px] uppercase tracking-wider text-slate-400">Pзат (Поз. 12)</div>
            <div class="mt-0.5 text-xs font-semibold tabular-nums text-white"><span id="rMid">0.0</span> <span class="text-[10px] text-slate-400">МПа</span></div>
          </div>
          <div class="rounded-xl bg-[#0b0e13] border border-white/10 p-2">
            <div class="text-[9.5px] uppercase tracking-wider text-slate-400">Pлин (ГЗУ)</div>
            <div class="mt-0.5 text-xs font-semibold tabular-nums text-white"><span id="rLow">0.0</span> <span class="text-[10px] text-slate-400">МПа</span></div>
          </div>
          <div class="rounded-xl bg-[#0b0e13] border border-white/10 p-2">
            <div class="text-[9.5px] uppercase tracking-wider text-slate-400">Напор ЭЦН</div>
            <div class="mt-0.5 text-xs font-semibold tabular-nums text-emerald-400"><span id="rFlow">0</span> <span class="text-[10px] text-slate-400">м</span></div>
          </div>
        </div>

        <div id="valveStatus" class="text-[10px] text-center py-1 px-2 rounded-lg bg-emerald-500/10 border border-emerald-500/25 text-emerald-300">
          ШОК (погруж.) и клапан (8): ОТКРЫТЫ
        </div>

        <div class="grid grid-cols-2 gap-1.5 pt-1">
          <button id="btnResetView" type="button" class="py-2 px-2 rounded-xl bg-white/10 hover:bg-white/15 text-[11px] font-medium text-slate-200 transition active:scale-95">
            Сброс камеры
          </button>
          <button id="btnExportGLB" type="button" class="py-2 px-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-[11px] font-medium text-white transition shadow-lg shadow-rose-950/40 active:scale-95">
            Экспорт .GLB
          </button>
          <button id="btnShareApp" type="button" class="col-span-2 py-2 px-2.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-[11px] font-semibold text-white transition shadow-lg shadow-sky-950/40 active:scale-95">
            Сохранить / отправить друзьям (.html)
          </button>
        </div>
        <div id="exportStatus" class="hidden text-[10.5px] text-emerald-400 text-center"></div>
      </div>

      <!-- Specification List View (AFK 1–17) -->
      <div id="view-spec" class="hidden space-y-1.5 text-[11px]"></div>

      <!-- ESP, Casing Strings & Drilling View -->
      <div id="view-esp" class="hidden space-y-1.5 text-[11px]"></div>

      <!-- Drilling & Workover (Бурение и КРС) View -->
      <div id="view-krs" class="hidden space-y-2.5 text-[11px]">
        <!-- Surface Mode Switcher -->
        <div class="rounded-xl bg-amber-950/25 border border-amber-500/30 p-2.5 space-y-2">
          <div class="flex items-center justify-between">
            <span class="text-[10px] uppercase tracking-wider font-semibold text-amber-300">3D Режим устья</span>
            <span id="krsModeBadge" class="text-[9.5px] font-semibold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/30">Эксплуатация</span>
          </div>
          <div class="grid grid-cols-3 gap-1">
            <button type="button" data-wellmode="esp" class="wm-btn py-1.5 px-1 rounded-lg bg-rose-600 text-white font-semibold text-[9.5px] border border-rose-400/50 transition">АФК (УЭЦН)</button>
            <button type="button" data-wellmode="drill" class="wm-btn py-1.5 px-1 rounded-lg bg-white/[0.06] text-slate-200 font-semibold text-[9.5px] border border-white/10 hover:border-amber-400/50 transition">Бурение + ПВО</button>
            <button type="button" data-wellmode="krs" class="wm-btn py-1.5 px-1 rounded-lg bg-white/[0.06] text-slate-200 font-semibold text-[9.5px] border border-white/10 hover:border-sky-400/50 transition">КРС (АПРС)</button>
          </div>
          <div id="krsModeNote" class="text-[9.5px] leading-snug text-slate-300">
            На устье смонтирована фонтанная арматура АФК Э6-80х80х21 ХЛ. Переключите режим, чтобы заменить её на буровую вышку или подъёмник АПРС с превентором ПВО.
          </div>
        </div>

        <!-- Downhole Workover Operation Simulator -->
        <div class="rounded-xl bg-sky-950/25 border border-sky-500/30 p-2.5 space-y-2">
          <div class="flex items-center justify-between">
            <span class="text-[10px] uppercase tracking-wider font-semibold text-sky-300">Операция в скважине (3D)</span>
            <span id="krsOpLabel" class="text-[9.5px] text-sky-200 font-medium">Штатный</span>
          </div>
          <div class="grid grid-cols-2 gap-1">
            <button type="button" data-krsop="none" class="krsop-btn py-1.5 px-2 rounded-lg bg-sky-600 text-white font-semibold text-[9.5px] border border-sky-400/50 text-left transition">Обычный режим</button>
            <button type="button" data-krsop="kill" class="krsop-btn py-1.5 px-2 rounded-lg bg-white/[0.06] text-slate-200 font-medium text-[9.5px] border border-white/10 text-left hover:border-cyan-400/50 transition">Глушение (отстой)</button>
            <button type="button" data-krsop="rir" class="krsop-btn py-1.5 px-2 rounded-lg bg-white/[0.06] text-slate-200 font-medium text-[9.5px] border border-white/10 text-left hover:border-slate-300/50 transition">РИР (цем. мост)</button>
            <button type="button" data-krsop="fish" class="krsop-btn py-1.5 px-2 rounded-lg bg-white/[0.06] text-slate-200 font-medium text-[9.5px] border border-white/10 text-left hover:border-yellow-400/50 transition">Ловильные работы</button>
            <button type="button" data-krsop="clean" class="krsop-btn py-1.5 px-2 rounded-lg bg-white/[0.06] text-slate-200 font-medium text-[9.5px] border border-white/10 text-left hover:border-orange-400/50 transition">Норм. забоя</button>
            <button type="button" data-krsop="frac" class="krsop-btn py-1.5 px-2 rounded-lg bg-white/[0.06] text-slate-200 font-medium text-[9.5px] border border-white/10 text-left hover:border-amber-400/50 transition">ГРП / СКО (трещины)</button>
            <button type="button" data-krsop="perf" class="krsop-btn py-1.5 px-2 rounded-lg bg-white/[0.06] text-slate-200 font-medium text-[9.5px] border border-white/10 text-left hover:border-rose-400/50 transition col-span-2">Вторичное вскрытие (перфорация)</button>
          </div>
          <div id="krsOpDesc" class="text-[9.5px] leading-snug text-slate-300 bg-black/35 rounded-lg p-2 border border-white/5">
            Выберите операцию КРС, чтобы визуализировать технологию в разрезе скважины (цементный мост, ловильный овершот, промывку пробки, жидкость глушения, крылья ГРП или кумулятивную перфорацию).
          </div>
        </div>

        <!-- Well Control & Kill Fluid Calculator (Глушение и ГНВП) -->
        <div class="rounded-xl bg-rose-950/25 border border-rose-500/30 p-2.5 space-y-2">
          <div class="flex items-center justify-between">
            <span class="text-[10px] uppercase tracking-wider font-semibold text-rose-300">Калькулятор глушения и ГНВП</span>
            <span id="gnvpStatus" class="text-[9px] font-bold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/30">РЕПРЕССИЯ</span>
          </div>
          <div class="grid grid-cols-2 gap-2 text-[9.5px]">
            <label class="space-y-0.5">
              <span class="text-slate-300 flex justify-between"><span>Глубина H, м</span><b id="lblCalcH" class="text-white tabular-nums">2400</b></span>
              <input id="calcH" type="range" min="500" max="4500" step="50" value="2400" class="oled-slider w-full" />
            </label>
            <label class="space-y-0.5">
              <span class="text-slate-300 flex justify-between"><span>Pпл, МПа</span><b id="lblCalcPpl" class="text-white tabular-nums">24.0</b></span>
              <input id="calcPpl" type="range" min="5" max="55" step="0.5" value="24.0" class="oled-slider w-full" />
            </label>
            <label class="space-y-0.5">
              <span class="text-slate-300 flex justify-between"><span>ρ тек., кг/м³</span><b id="lblCalcRho" class="text-white tabular-nums">1080</b></span>
              <input id="calcRho" type="range" min="800" max="1650" step="10" value="1080" class="oled-slider w-full" />
            </label>
            <label class="space-y-0.5">
              <span class="text-slate-300 flex justify-between"><span>Запас k, %</span><b id="lblCalcK" class="text-white tabular-nums">5%</b></span>
              <input id="calcK" type="range" min="0" max="20" step="1" value="5" class="oled-slider w-full" />
            </label>
          </div>
          <div class="grid grid-cols-3 gap-1.5 text-center">
            <div class="rounded-lg bg-black/50 border border-white/10 py-1.5 px-1">
              <div class="text-[8.5px] text-slate-400">Pг (ρ·g·H)</div>
              <div id="outPg" class="text-[11px] font-bold text-cyan-300 tabular-nums">25.4 МПа</div>
            </div>
            <div class="rounded-lg bg-black/50 border border-white/10 py-1.5 px-1">
              <div class="text-[8.5px] text-slate-400">ΔP (Pг−Pпл)</div>
              <div id="outDp" class="text-[11px] font-bold text-emerald-300 tabular-nums">+1.4 МПа</div>
            </div>
            <div class="rounded-lg bg-black/50 border border-white/10 py-1.5 px-1">
              <div class="text-[8.5px] text-slate-400">ρ глушения</div>
              <div id="outRhoKill" class="text-[11px] font-bold text-amber-300 tabular-nums">1070 кг/м³</div>
            </div>
          </div>
          <div id="gnvpAdvice" class="text-[9px] leading-snug text-slate-300">
            Формула: ρгл = (Pпл · (1 + k)) / (0,00981 · H). Для нефтяных скважин &gt;1200 м обычно берут запас 5%, для газовых / &lt;1200 м — 10%.
          </div>
        </div>

        <!-- Compact Reference Cards -->
        <div class="rounded-xl bg-white/[0.03] border border-white/10 p-2.5 space-y-2 text-[9.5px] leading-snug text-slate-300">
          <div class="text-[10px] uppercase tracking-wider font-semibold text-white">База: бурение · КРС · ГНВП</div>
          <div><b class="text-amber-300">8 этапов бурения:</b> монтаж и ЦС → направление → кондуктор (+ ПВО) → промежуточная колонна → ЭК/хвостовик → ГИС (каротаж) → цементирование, ОЗЦ и АКЦ → перфорация и освоение.</div>
          <div><b class="text-cyan-300">3 параметра раствора:</b> плотность ρ (удержание пласта от ГНВП без разрыва породы), вязкость/СНС (вынос шлама), водоотдача (тонкая глинистая корка).</div>
          <div><b class="text-sky-300">КРС vs ТРС:</b> ТРС — замена УЭЦН/ШГН, АСПО, обрыв штанг. КРС — РИР, ловля, разбуривание мостов, ГРП/СКО, ликвидация МКП и ЗБС.</div>
          <div><b class="text-rose-300">ГНВП (правило):</b> при переливе / росте объёма в ЦС — <b>герметизировать устье ПВО</b>, замерить Pтруб и Pзат, затем глушить по методу бурильщика или методу ожидания и утяжеления.</div>
        </div>
      </div>
    </aside>
  </div>

  
    <!-- Quick Action Feedback Toast -->
    <div id="action-toast" class="pointer-events-none fixed bottom-16 left-1/2 -translate-x-1/2 z-40 hidden rounded-full bg-black/88 border border-emerald-400/50 px-3.5 py-1.5 text-[11px] font-semibold text-emerald-200 shadow-2xl backdrop-blur-md whitespace-nowrap"></div>

    <!-- Right-Edge Collapsible Vertical Depth Scrubber (closed by default) -->
    <div id="depth-scrubber-wrap" class="fixed right-2.5 top-1/2 -translate-y-1/2 z-20 flex items-center gap-1.5 select-none">
      <div id="depth-scrubber" class="hidden flex-col items-center gap-1.5 px-1.5 py-2.5 rounded-2xl bg-[#050608]/85 border border-white/15 backdrop-blur-xl shadow-2xl">
        <span class="text-[9px] font-bold tracking-tight text-amber-300 leading-none">Устье</span>
        <div class="relative w-6 h-40 flex items-center justify-center">
          <input id="depthSlider" type="range" min="0" max="100" value="28" step="1"
                 aria-label="Глубина камеры"
                 style="writing-mode: vertical-lr; direction: ltr; width: 24px; height: 152px; accent-color: #38bdf8; cursor: pointer;" />
        </div>
        <span id="depthReadout" class="text-[9px] font-mono font-bold text-sky-300 leading-none whitespace-nowrap">0 м</span>
      </div>
      <button
        id="btnToggleDepthScrubber"
        type="button"
        title="Открыть / скрыть ползунок глубины"
        class="flex flex-col items-center justify-center gap-0.5 px-1.5 py-2 rounded-xl bg-[#050608]/85 border border-white/15 text-[9px] font-bold text-amber-300 backdrop-blur-xl shadow-xl hover:border-amber-400/50 transition active:scale-95"
      >
        <span id="depthScrubberArrow" class="text-[10px] leading-none text-slate-300">‹</span>
        <span class="leading-tight" style="writing-mode: vertical-rl;">Устье</span>
      </button>
    </div>

    <!-- Upgraded Floating Bottom Quick-Bar (Camera presets + Pump toggle + SU + Zoom) -->
    <div id="quick-bar" class="fixed bottom-3 left-1/2 -translate-x-1/2 z-20 flex items-center gap-0.5 px-1.5 py-1.5 rounded-2xl bg-[#050608]/90 border border-white/15 backdrop-blur-xl shadow-2xl max-w-[calc(100vw-0.75rem)] overflow-x-auto">
      <button id="qCamAll" type="button" class="px-2 py-1.5 rounded-xl text-[11px] font-semibold text-amber-200 hover:bg-white/10 active:scale-95 transition whitespace-nowrap">Общий</button>
      <button id="qCamTree" type="button" class="px-2 py-1.5 rounded-xl text-[11px] font-semibold text-slate-100 hover:bg-white/10 active:scale-95 transition whitespace-nowrap">Устье</button>
      <button id="qCamEsp" type="button" class="px-2 py-1.5 rounded-xl text-[11px] font-semibold text-cyan-200 hover:bg-white/10 active:scale-95 transition whitespace-nowrap">УЭЦН</button>
      <button id="qCamHoriz" type="button" class="px-2 py-1.5 rounded-xl text-[11px] font-semibold text-sky-300 hover:bg-white/10 active:scale-95 transition whitespace-nowrap">ГС</button>
      <span class="w-px h-5 bg-white/15 mx-0.5 shrink-0"></span>
      <button id="qPumpToggle" type="button" title="Пуск / Стоп УЭЦН" class="px-2 py-1.5 rounded-xl text-[11px] font-bold bg-rose-600/85 hover:bg-rose-500 text-white active:scale-95 transition whitespace-nowrap">■</button>
      <button id="qOpenSu" type="button" class="px-2 py-1.5 rounded-xl text-[11px] font-semibold bg-emerald-600/85 hover:bg-emerald-500 text-white active:scale-95 transition whitespace-nowrap">СУ</button>
      <span class="w-px h-5 bg-white/15 mx-0.5 shrink-0"></span>
      <button id="qZoomIn" type="button" title="Приблизить" class="w-7 h-7 rounded-xl text-sm font-bold text-slate-100 hover:bg-white/10 active:scale-95 transition shrink-0">+</button>
      <button id="qZoomOut" type="button" title="Отдалить" class="w-7 h-7 rounded-xl text-sm font-bold text-slate-100 hover:bg-white/10 active:scale-95 transition shrink-0">−</button>
    </div>

  <!-- Interactive Control Station (СУ) LCD Modal — Industrial Cabinet Shell -->
  <div id="su-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/78 backdrop-blur-sm p-3">
    <div class="su-cabinet-shell w-full max-w-[446px] text-[#14291b]">
      <!-- 4 Corner Hex/Slotted Mounting Screws -->
      <span class="su-screw top-2.5 left-2.5"></span>
      <span class="su-screw top-2.5 right-2.5"></span>
      <span class="su-screw bottom-2.5 left-2.5"></span>
      <span class="su-screw bottom-2.5 right-2.5"></span>

      <!-- Top Anodized Cabinet Header Bar -->
      <div class="flex items-center justify-between px-4 pt-0.5 pb-2 text-slate-200">
        <div class="flex items-center gap-2">
          <span class="inline-block w-1.5 h-3.5 rounded-sm bg-emerald-500 shadow-[0_0_8px_rgba(16,185,129,0.8)]"></span>
          <div class="leading-tight">
            <div class="text-[11px] font-bold tracking-[0.1em] text-slate-100 uppercase">СУ УЭЦН · ШЧП</div>
            <div class="text-[8.5px] font-medium tracking-wider text-slate-400">АО «ВЧНГ» · IP54 · УХЛ1 (−60/+40 °C)</div>
          </div>
        </div>
        <button id="btnCloseSuModalTop" type="button" title="Закрыть панель СУ" class="px-2 py-1 rounded-md bg-slate-800/85 hover:bg-slate-700 border border-slate-500/60 text-slate-200 text-xs font-bold leading-none shadow active:scale-95 transition">✕</button>
      </div>

      <!-- Sealed Rubber Gasket & Brushed Metal Faceplate -->
      <div class="su-gasket">
        <div class="su-faceplate">
          <!-- Recessed Top LED Status Row -->
          <div class="px-6 py-2 flex items-center justify-around border-b border-[#98a49c] bg-gradient-to-b from-[#d8dfda] to-[#cbd3cd]">
            <div class="flex flex-col items-center gap-1">
              <div class="su-led-bezel">
                <span id="suLedStop" class="w-5 h-5 rounded-full bg-[#2a1616] border-2 border-[#475569] shadow-inner transition"></span>
              </div>
              <span class="text-[9.5px] font-bold tracking-[0.14em] text-[#16512c]">STOP</span>
            </div>
            <div class="flex flex-col items-center gap-1">
              <div class="su-led-bezel">
                <span id="suLedWait" class="w-5 h-5 rounded-full bg-[#262317] border-2 border-[#475569] shadow-inner transition"></span>
              </div>
              <span class="text-[9.5px] font-bold tracking-[0.14em] text-[#16512c]">WAIT</span>
            </div>
            <div class="flex flex-col items-center gap-1">
              <div class="su-led-bezel">
                <span id="suLedRun" class="w-5 h-5 rounded-full bg-[#22c55e] border-2 border-[#475569] shadow-[0_0_12px_rgba(34,197,94,0.95)] transition"></span>
              </div>
              <span class="text-[9.5px] font-bold tracking-[0.14em] text-[#16512c]">RUN</span>
            </div>
          </div>

          <!-- Deep Recessed Monochrome LCD Display -->
          <div class="p-2.5">
            <div class="su-lcd-bezel">
              <div class="su-lcd-screen p-2.5 font-mono text-[11px] sm:text-[12px] leading-[1.35] text-[#111d14] select-text">
                <!-- Main Status Screen -->
                <div id="suScreenStatus" class="relative z-[1]">
                  <div class="flex justify-between items-center font-bold border-b border-[#7f8f7f] pb-0.5 mb-1">
                    <span>СОСТОЯНИЕ СТАНЦИИ</span>
                    <span class="text-[9px] font-normal opacity-80">[ВВОД/ENTER]</span>
                  </div>
                  <div class="flex flex-wrap justify-between font-bold text-[10.5px] sm:text-[11.5px] mb-2">
                    <span id="suLcdPed">ПЭД: ВКЛ</span>
                    <span id="suLcdMode">АВТОМАТ</span>
                    <span>ПОДДЕРЖАНИЕ ЧАСТОТЫ</span>
                  </div>
                  <div class="space-y-0.5 text-[10.5px] sm:text-[11px]">
                    <div class="flex justify-between"><span>ПОСЛЕДНИЙ ОСТАНОВ:</span><span id="suLcdLastStop">01/04/26 12:43:24</span></div>
                    <div class="flex justify-between"><span>ПРИЧИНА:</span><span id="suLcdReason">НЕДОГРУЗ</span></div>
                    <div class="flex justify-between mb-1.5"><span>ВРЕМЯ РАБОТЫ:</span><span id="suLcdUptime">0д00ч13м00с</span></div>

                    <div class="border-t border-[#7f8f7f]/70 pt-1.5 space-y-0.5 font-semibold">
                      <div class="grid grid-cols-[1.55fr_1fr] gap-1">
                        <span>I ПЭД (А) A/B/C</span>
                        <span class="text-right tabular-nums" id="suLcdI">9.4 &nbsp;9.4 &nbsp;9.4</span>
                      </div>
                      <div class="grid grid-cols-[1.55fr_1fr] gap-1">
                        <span>U СЕТИ (В) AB/BC/CA</span>
                        <span class="text-right tabular-nums" id="suLcdU">401 &nbsp;400 &nbsp;401</span>
                      </div>
                      <div class="grid grid-cols-[1.55fr_1fr] gap-1">
                        <span>COS / ЗАГРУЗКА (%)</span>
                        <span class="text-right tabular-nums" id="suLcdCos">0.69 &nbsp; 59</span>
                      </div>
                      <div class="grid grid-cols-[1.55fr_1fr] gap-1">
                        <span>F ЗАДАН. (ГЦ / ОБ/С)</span>
                        <span class="text-right tabular-nums" id="suLcdFSet">46.5 / 46.5</span>
                      </div>
                      <div class="grid grid-cols-[1.55fr_1fr] gap-1">
                        <span>F ВЫХОД. (ГЦ / ОБ/С)</span>
                        <span class="text-right tabular-nums" id="suLcdFOut">46.5 / 46.5</span>
                      </div>
                      <div class="grid grid-cols-[1.55fr_1fr] gap-1">
                        <span>R ИЗОЛЯЦИИ (КОм)</span>
                        <span class="text-right tabular-nums" id="suLcdR">9999</span>
                      </div>
                      <div class="grid grid-cols-[1.55fr_1fr] gap-1">
                        <span>P ВХ(Ат )/T ПЭД(°C)</span>
                        <span class="text-right tabular-nums" id="suLcdPT">72.58 &nbsp;26.22</span>
                      </div>
                    </div>

                    <div class="border-t border-[#7f8f7f] mt-1.5 pt-1 flex justify-between text-[10px] font-bold">
                      <span id="suLcdClock">ВРЕМЯ: 01/04/26 15:06:22</span>
                      <span id="suLcdHeat">ПОДОГРЕВ: ОТКЛ</span>
                    </div>
                  </div>
                </div>

                <!-- Menu & Submenu Screens -->
                <div id="suScreenMenu" class="relative z-[1] hidden min-h-[252px] flex flex-col justify-between">
                  <div>
                    <div class="flex justify-between items-center font-bold border-b border-[#7f8f7f] pb-0.5 mb-1.5">
                      <span id="suMenuTitle">ГЛАВНОЕ МЕНЮ СУ</span>
                      <span id="suMenuBreadcrumb" class="text-[9.5px] font-normal opacity-80">▲▼ ОК ESC</span>
                    </div>
                    <div id="suMenuBody" class="space-y-0.5 text-[10.5px] leading-[1.32] max-h-[212px] overflow-y-auto pr-0.5"></div>
                  </div>
                  <div class="border-t border-[#7f8f7f] mt-1.5 pt-1 flex justify-between text-[9.5px] font-bold">
                    <span id="suMenuHint">ВЫБОР: ▲▼ / ОК / НАЖАТИЕ</span>
                    <span>ESC: НАЗАД</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Compact & Harmonious Membrane Keypad Zone -->
          <div class="px-2.5 pb-2.5 pt-0.5">
            <div class="rounded-lg bg-[#cbd3cd]/90 border border-[#8e9b93] shadow-[inset_0_1px_0_rgba(255,255,255,0.6)] p-2">
              <div class="grid grid-cols-[0.85fr_1.05fr_1.35fr] gap-2 items-center text-center">
                <!-- Left: ЧАСТОТА -->
                <div class="flex flex-col items-center gap-1 pr-1 border-r border-[#9ba79f]/80">
                  <span class="text-[8.5px] font-bold text-[#16512c] tracking-wide leading-none">ЧАСТОТА</span>
                  <button id="suFreqUp" type="button" title="Увеличить частоту" class="su-key w-10 h-7 rounded bg-[#0e6b43] hover:bg-[#0b5837] text-white text-xs font-bold">▲</button>
                  <button id="suFreqDn" type="button" title="Уменьшить частоту" class="su-key w-10 h-7 rounded bg-[#0e6b43] hover:bg-[#0b5837] text-white text-xs font-bold">▼</button>
                  <span class="text-[7px] font-bold text-[#16512c]/75 tracking-widest leading-none">FREQ</span>
                </div>

                <!-- Center: МЕНЮ + ESC + РЕЖИМ + USB -->
                <div class="flex flex-col items-center gap-1">
                  <div class="grid grid-cols-2 gap-1 w-full">
                    <button id="suMenuBtn" type="button" class="su-key h-7 rounded bg-[#0b5837] hover:bg-[#08452a] text-white text-[9px] font-bold border-[#34d399]/35">
                      МЕНЮ
                    </button>
                    <button id="suEscBtn" type="button" class="su-key h-7 rounded bg-[#0e6b43] hover:bg-[#0b5837] text-white text-[9px] font-bold">
                      ESC
                    </button>
                  </div>
                  <button id="suModeToggle" type="button" class="su-key w-full h-7 rounded bg-[#0e6b43] hover:bg-[#0b5837] text-white text-[9px] font-bold">
                    РЕЖИМ: РУЧ/АВТ
                  </button>
                  <div class="flex items-center justify-center gap-1.5 pt-0.5 px-2 py-0.5 rounded-full bg-[#b7c1ba] border border-[#8f9b93] shadow-inner">
                    <span class="text-[7px] font-bold text-[#16512c] tracking-wider leading-none">USB</span>
                    <div class="w-6 h-3.5 rounded-full bg-[#1b2026] border border-[#4f5963] flex items-center justify-center shadow-[inset_0_1px_3px_rgba(0,0,0,0.85)]">
                      <div class="w-3.5 h-1 bg-[#0b0f14] border border-slate-400/75 rounded-[1px]"></div>
                    </div>
                  </div>
                </div>

                <!-- Right: Full 4-way D-Pad (▲ / ◀ ВВОД ▶ / ▼) -->
                <div class="flex flex-col items-center justify-center pl-1 border-l border-[#9ba79f]/80">
                  <div class="grid grid-cols-[1.85rem_2.9rem_1.85rem] gap-1 items-center">
                    <div></div>
                    <button id="suNavUp" type="button" title="Вверх / +" class="su-key h-6 rounded bg-[#0e6b43] hover:bg-[#0b5837] text-white text-[11px] font-bold">▲</button>
                    <div></div>

                    <button id="suNavLeft" type="button" title="Влево / − / Назад" class="su-key h-7 rounded bg-[#0e6b43] hover:bg-[#0b5837] text-white text-[11px] font-bold">◀</button>
                    <button id="suOkBtn" type="button" title="Ввод / Открыть / Сохранить" class="su-key h-7 rounded bg-[#0b5837] hover:bg-[#08452a] text-white text-[8.5px] font-bold border-[#34d399]/40">
                      ВВОД
                    </button>
                    <button id="suNavRight" type="button" title="Вправо / + / Открыть" class="su-key h-7 rounded bg-[#0e6b43] hover:bg-[#0b5837] text-white text-[11px] font-bold">▶</button>

                    <div></div>
                    <button id="suNavDn" type="button" title="Вниз / −" class="su-key h-6 rounded bg-[#0e6b43] hover:bg-[#0b5837] text-white text-[11px] font-bold">▼</button>
                    <div></div>
                  </div>
                  <span id="suArrowsLabel" class="sr-only">МЕНЮ</span>
                </div>
              </div>
            </div>

            <!-- Heavy-Duty Lower Power Control Bay -->
            <div class="mt-2 rounded-lg bg-[#232b34] border border-[#444f5c] p-1.5 shadow-[inset_0_2px_5px_rgba(0,0,0,0.55)] flex items-center justify-between gap-2">
              <button id="suStartBtn" type="button" class="su-key flex-1 py-2 rounded-md bg-gradient-to-b from-[#22c55e] to-[#15803d] hover:from-[#16a34a] hover:to-[#166534] text-white font-bold text-xs tracking-wider border-[#86efac]/40">
                ПУСК
              </button>
              <button id="suStopBtn" type="button" class="su-key flex-1 py-2 rounded-md bg-gradient-to-b from-[#ef4444] to-[#b91c1c] hover:from-[#dc2626] hover:to-[#991b1b] text-white font-bold text-xs tracking-wider border-[#fca5a5]/35">
                СТОП
              </button>
              <button id="suHeatBtn" type="button" class="su-key px-3 py-2 rounded-md bg-gradient-to-b from-[#475569] to-[#334155] hover:from-[#3f4c5e] hover:to-[#1e293b] text-white font-bold text-[10px] tracking-wide border-slate-400/35">
                ПОДОГР.
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Bottom Cabinet Louvers & Serial Plate -->
      <div class="flex items-center justify-between px-4 pt-2 pb-0.5">
        <div class="flex items-center gap-1">
          <span class="su-vent-slot"></span>
          <span class="su-vent-slot"></span>
          <span class="su-vent-slot"></span>
          <span class="su-vent-slot"></span>
          <span class="su-vent-slot"></span>
        </div>
        <span class="text-[8px] font-mono tracking-widest text-slate-400/90">ЗАВ. № 0426-ВЧНГ · 380 / 2000 В</span>
      </div>
    </div>
  </div>

  <script type="importmap">
  {
    "imports": {
      "three": "https://unpkg.com/three@0.169.0/build/three.module.js",
      "three/addons/": "https://unpkg.com/three@0.169.0/examples/jsm/"
    }
  }
  </script>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
    import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
    import { GLTFExporter } from 'three/addons/exporters/GLTFExporter.js';
    import { RoundedBoxGeometry } from 'three/addons/geometries/RoundedBoxGeometry.js';

    // -------------------------------------------------------------------------
    // 1. Specification Data (Exact per AO VCHNG 2018 Drawing + User Notes)
    // -------------------------------------------------------------------------
    const SPEC_ITEMS = [
      { n: 1,  title: 'Технологическая буферная задвижка (2 шт.)', desc: 'Правая верхняя ветвь; перекрывают поток шибером.', pos: [1.82, 4.10, 0.55] },
      { n: 2,  title: 'Технологическая затрубная задвижка (2 шт.)', desc: 'Правая средняя ветвь; перекрывают поток шибером.', pos: [1.82, 1.72, 0.55] },
      { n: 3,  title: 'Линейная задвижка (1 шт.)', desc: 'Левая верхняя ветвь; перекрытие потока в сборный коллектор (на ГЗУ).', pos: [-1.15, 5.20, 0.40] },
      { n: 4,  title: 'Затрубная задвижка в линию (1 шт.)', desc: 'Левая средняя ветвь; отвод отделённого газа из затрубья в линию.', pos: [-1.38, 2.92, 0.40] },
      { n: 5,  title: 'Задвижка на колонной головке (1 шт.)', desc: 'Правый нижний отвод на ОКК1-35-146х219ХЛ.', pos: [1.08, 0.30, 0.50] },
      { n: 6,  title: 'Лубрикаторная задвижка (1 шт.)', desc: 'Верхняя стволовая задвижка под лубрикатор (10).', pos: [-0.66, 5.64, 0.45] },
      { n: 7,  title: 'Центральная задвижка (1 шт.)', desc: 'Нижняя стволовая задвижка над катушкой (17).', pos: [-0.66, 3.82, 0.45] },
      { n: 8,  title: 'Клапан обратный ввертной (шариковый)', desc: 'Цельноточеный резьбовой штуцер с длинной наружной резьбой, седлом, шариком и пружиной. Нажмите для переключения.', pos: [-3.40, 2.32, 0.30] },
      { n: 9,  title: 'КВД (Pmax 21,0 / 35,0 МПа)', desc: 'Под всеми 3 манометрами (12) и у основания лубрикатора (10).', pos: [0.58, 6.02, 0.35] },
      { n: 10, title: 'Лубрикатор', desc: 'Высота без единого стандарта (по требованию заказчика): обычно 1,5–6 м, иногда до 10–12 м и более для длинных перфораторов/приборов.', pos: [0.58, 6.72, 0.25] },
      { n: 11, title: 'Крестовина фонтанной ёлки', desc: 'Кованый квадратный блок с фасками.', pos: [0.58, 5.05, 0.45] },
      { n: 12, title: 'Манометр (4,0–25,0 МПа)', desc: 'Pбуф, Pзат и давление на колонной головке.', pos: [2.22, 5.32, 0.35] },
      { n: 13, title: 'Пробоотборник', desc: 'Интерактивный кран с колбой на левом вертикальном манифольде.', pos: [-3.55, 3.55, 0.30] },
      { n: 14, title: 'Устройство для штуцирования потока', desc: 'Устьевой штуцер между двумя оребрёнными красными фланцами.', pos: [-1.86, 5.22, 0.40] },
      { n: 15, title: 'Колонная головка (ОКК1-35-146х219ХЛ)', desc: 'Несущее основание обвязки обсадных колонн.', pos: [-1.18, 0.65, 0.40] },
      { n: 16, title: 'БРС (пробка)', desc: 'Быстроразборное соединение с заглушкой на правых торцах.', pos: [3.22, 4.65, 0.25] },
      { n: 17, title: 'Катушка переходная (КП-280х21/280х35)', desc: 'Красный ступенчатый переходный узел; внутри трубной головки — подвеска НКТ и крестовина, разделяющие нефть (вверх в буфер) и газ (в затрубье).', pos: [-1.45, 1.50, 0.40] }
    ];

    const ARM_TYPES = [
      ['АФК Э6-80х80х21 ХЛ', '«Сибнефтегазмаш», г. Тюмень'],
      ['АФ5-65х21 ХЛ', '«Корвет», г. Курган'],
      ['АФ5-80х21 ХЛ', '«Корвет», г. Курган'],
      ['АФЭ5-65х21 ХЛ', '«Техновек», г. Воткинск'],
      ['АФ5-80х21 ХЛ', '«Техновек», г. Воткинск'],
      ['АФК-3А-65х21 ХЛ', '«Сибнефтегазмаш», г. Тюмень'],
      ['АФК 6-65х21 ХЛ', '«Сибнефтегазмаш», г. Тюмень'],
      ['АФЭ 5-65х21 ХЛ', '«Уралнефтемаш», г. Челябинск']
    ];

    const ESP_ITEMS = [
      { tag: 'КВ',  title: 'Кабельный ввод (ТУ п. 3)', desc: 'Установлен в планшайбе трубной головки на стороне −Z (перпендикулярно оси боковых задвижек, напротив штурвалов). Кабель вертикально входит в затрубье и идёт вдоль НКТ к ПЭД.', pos: [0, 3.40, -0.82], cam: [1.8, 3.6, -3.8] },
      { tag: 'СУ',  title: 'Станция управления (ЧРП)', desc: 'Подаёт и регулирует частоту (35–55 Гц), контролирует ток ПЭД (А), защищает установку. Нажмите кнопку на шкафу.', pos: [3.65, 1.45, -2.55], cam: [4.2, 2.1, 2.6] },
      { tag: 'ТМ',  title: 'Трансформатор (ТМПН)', desc: 'Повышающий трансформатор с 3 керамическими изоляторами и радиаторами; согласует напряжение сети с ПЭД.', pos: [5.55, 1.30, -2.55], cam: [6.0, 2.2, 2.6] },
      { tag: 'СК',  title: 'Сбивной (сливной) клапан НКТ', desc: 'Позволяет слить жидкость из НКТ в затрубье перед подъёмом насоса при КРС.', pos: [0, -2.25, 0.25], cam: [1.9, -2.0, 2.8] },
      { tag: 'ШУ',  title: 'Шламоуловитель (ШУ)', desc: 'В нём скапливаются механические примеси и песок, оседая при остановке насоса и не попадая в ступени.', pos: [0, -3.40, 0.25], cam: [2.0, -3.2, 2.9] },
      { tag: 'ШОК', title: 'Шаровой обратный клапан (ШОК)', desc: 'Открывается напором при пуске УЭЦН и герметично садится на седло при останове, удерживая столб жидкости в НКТ.', pos: [0, -4.50, 0.25], cam: [2.0, -4.3, 2.8] },
      { tag: 'ТК',  title: 'Тарельчатый клапан', desc: 'Дополнительный запорный элемент между нижними новыми трубами НКТ (1–4) и секцией НКТ (5).', pos: [0, -5.58, 0.25], cam: [2.0, -5.4, 2.8] },
      { tag: 'ЛГ',  title: 'Ловильная головка', desc: 'Крепление колонны новых труб НКТ (1–4) с верхним узлом насоса ЭЦН.', pos: [0, -7.45, 0.25], cam: [2.1, -7.3, 3.0] },
      { tag: 'ЭЦН', title: 'Многосекционный насос ЭЦН (ступени)', desc: 'Рабочее колесо + направляющий аппарат; число ступеней зависит от напора (H), подача (Q) — от геометрии и частоты ЧРП.', pos: [0, -8.42, 0.25], cam: [2.4, -8.3, 3.5] },
      { tag: 'ГС',  title: 'Газосепаратор', desc: 'Вращающиеся лопасти отбрасывают тяжёлую жидкость на приём насоса и сбрасывают свободный газ в затрубное пространство.', pos: [0, -9.55, 0.25], cam: [2.2, -9.5, 3.0] },
      { tag: 'ПС',  title: 'Приёмная сетка', desc: 'Вход пластовой жидкости в насос; грубая фильтрация от крупных частиц и окалины.', pos: [0, -10.05, 0.25], cam: [2.1, -10.0, 2.9] },
      { tag: 'ГЗ',  title: 'Гидрозащита (протектор) + кабельный ввод', desc: 'Защищает масло ПЭД от попадания пластовой жидкости и выравнивает давление.', pos: [0, -10.52, 0.25], cam: [2.2, -10.5, 3.0] },
      { tag: 'ПЭД', title: 'Погружной электродвигатель + компенсатор', desc: 'Статор и ротор передают вращающий момент через вал на газосепаратор и секции насоса.', pos: [0, -11.25, 0.25], cam: [2.4, -11.2, 3.3] },
      { tag: 'ТМС', title: 'ТМС (термоманометрическая система)', desc: 'Контролирует температуру обмоток ПЭД, давление и температуру на приёме насоса в реальном времени.', pos: [0, -11.92, 0.25], cam: [2.1, -11.8, 3.0] }
    ];

    const CASING_ITEMS = [
      { tag: 'К1', title: 'Направление', desc: 'Самая широкая и короткая колонна (0…−1,6 м в масштабе). Укрепляет верхний неустойчивый слой и защищает от размыва.', pos: [1.35, -0.9, 0.2], cam: [3.2, -1.2, 6.2] },
      { tag: 'К2', title: 'Кондуктор', desc: 'Перекрывает верхние водоносные горизонты и слабые породы, служит основанием для противовыбросового оборудования и КГ.', pos: [1.05, -2.5, 0.2], cam: [3.4, -2.8, 6.8] },
      { tag: 'К3', title: 'Промежуточная колонна', desc: 'Изолирует зоны поглощений, обвалов и аномального давления на средней глубине бурения.', pos: [0.82, -5.0, 0.2], cam: [3.6, -5.0, 7.6] },
      { tag: 'К4', title: 'Потайная колонна (летучка)', desc: 'Не выводится на устье — подвешивается внутри промежуточной колонны для экономии металла и прохождения сложных интервалов.', pos: [0.64, -7.6, 0.2], cam: [3.4, -7.6, 7.2] },
      { tag: 'К5', title: 'Эксплуатационная колонна', desc: 'Спускается до продуктивного пласта, цементируется и перфорируется для притока нефти и газа к УЭЦН.', pos: [0.46, -11.4, 0.2], cam: [3.3, -10.8, 6.6] }
    ];

    // -------------------------------------------------------------------------
    // 2. Scene, Backdrop, Lighting & Camera
    // -------------------------------------------------------------------------
    const isMobile = window.innerWidth < 768;

    function createStudioBackdropTexture() {
      const c = document.createElement('canvas');
      c.width = 1024;
      c.height = 1024;
      const ctx = c.getContext('2d');
      const g = ctx.createLinearGradient(0, 0, 0, 1024);
      g.addColorStop(0, '#5a82b0');
      g.addColorStop(0.22, '#8cb1d4');
      g.addColorStop(0.39, '#cfdde8');
      g.addColorStop(0.425, '#e8eef2');
      g.addColorStop(0.455, '#2d241c');
      g.addColorStop(0.68, '#1a1511');
      g.addColorStop(1, '#090807');
      ctx.fillStyle = g;
      ctx.fillRect(0, 0, 1024, 1024);

      // Soft warm daylight horizon bloom behind the Christmas tree
      const glow = ctx.createRadialGradient(540, 395, 20, 540, 395, 420);
      glow.addColorStop(0, 'rgba(255, 248, 232, 0.38)');
      glow.addColorStop(0.45, 'rgba(255, 236, 204, 0.14)');
      glow.addColorStop(1, 'rgba(255, 255, 255, 0)');
      ctx.fillStyle = glow;
      ctx.fillRect(0, 0, 1024, 480);

      // Subtle atmospheric subsurface vignette
      const vig = ctx.createRadialGradient(512, 740, 140, 512, 740, 620);
      vig.addColorStop(0, 'rgba(56, 189, 248, 0.05)');
      vig.addColorStop(1, 'rgba(0, 0, 0, 0.28)');
      ctx.fillStyle = vig;
      ctx.fillRect(0, 440, 1024, 584);

      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    const container = document.getElementById('canvas-wrap');
    const scene = new THREE.Scene();
    scene.background = createStudioBackdropTexture();

    const camera = new THREE.PerspectiveCamera(36, window.innerWidth / window.innerHeight, 0.1, 140);
    const defaultCamPos = new THREE.Vector3(6.8, 3.8, 17.5);
    const defaultTarget = new THREE.Vector3(0.4, -1.5, -0.4);
    camera.position.copy(defaultCamPos);

    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance', stencil: false });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2.5));
    renderer.outputColorSpace = THREE.SRGBColorSpace;
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.12;
    container.appendChild(renderer.domElement);

    const pmrem = new THREE.PMREMGenerator(renderer);
    scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.035).texture;
    scene.environmentIntensity = 1.25;
    pmrem.dispose();
    const maxAniso = Math.min(renderer.capabilities.getMaxAnisotropy(), 16);

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.target.copy(defaultTarget);
    controls.enableDamping = true;
    controls.dampingFactor = 0.11;
    controls.enablePan = true;
    controls.screenSpacePanning = true;
    controls.minDistance = 0.85;
    controls.maxDistance = 42;
    controls.maxPolarAngle = Math.PI * 0.92;
    controls.rotateSpeed = 1.05;
    controls.zoomSpeed = 1.15;
    controls.panSpeed = 1.1;
    controls.mouseButtons = {
      LEFT: null,
      MIDDLE: THREE.MOUSE.PAN,
      RIGHT: THREE.MOUSE.ROTATE
    };
    controls.touches = {
      ONE: THREE.TOUCH.ROTATE,
      TWO: THREE.TOUCH.DOLLY_PAN
    };
    renderer.domElement.addEventListener('contextmenu', (e) => e.preventDefault());
    controls.update();

    scene.add(new THREE.HemisphereLight(0xeff6ff, 0x3b3026, 1.05));

    const keyLight = new THREE.DirectionalLight(0xfff6e8, 2.55);
    keyLight.position.set(11, 15, 13);
    keyLight.castShadow = true;
    const shadowSize = isMobile ? 2048 : 4096;
    keyLight.shadow.mapSize.set(shadowSize, shadowSize);
    const shD = 11.5;
    keyLight.shadow.camera.left = -shD;
    keyLight.shadow.camera.right = shD;
    keyLight.shadow.camera.top = shD;
    keyLight.shadow.camera.bottom = -shD;
    keyLight.shadow.camera.near = 1;
    keyLight.shadow.camera.far = 44;
    keyLight.shadow.bias = -0.00025;
    keyLight.shadow.normalBias = 0.02;
    scene.add(keyLight);

    const rimLight = new THREE.DirectionalLight(0xc7e0ff, 1.45);
    rimLight.position.set(-10, 9, -10);
    scene.add(rimLight);

    const fillWarmLight = new THREE.DirectionalLight(0xffdfb8, 0.85);
    fillWarmLight.position.set(-8, 4, 9);
    scene.add(fillWarmLight);

    // Dedicated crisp highlight for the Christmas tree (АФК)
    const treeSpotLight = new THREE.PointLight(0xfff7ed, 1.5, 22, 1.2);
    treeSpotLight.position.set(2.5, 5.8, 5.5);
    scene.add(treeSpotLight);

    // Underground illumination light so ESP & casing details shine clearly
    const boreLight = new THREE.PointLight(0xe0f2fe, 3.6, 36, 0.95);
    boreLight.position.set(2.0, -7.8, 5.4);
    scene.add(boreLight);

    // -------------------------------------------------------------------------
    // 3. Procedural CanvasTextures & Materials
    // -------------------------------------------------------------------------
    function createCastSteelTextures() {
      const size = 512;
      const diffC = document.createElement('canvas');
      const bumpC = document.createElement('canvas');
      diffC.width = bumpC.width = size;
      diffC.height = bumpC.height = size;
      const dCtx = diffC.getContext('2d');
      const bCtx = bumpC.getContext('2d');
      const dImg = dCtx.createImageData(size, size);
      const bImg = bCtx.createImageData(size, size);

      for (let i = 0; i < dImg.data.length; i += 4) {
        const n = (Math.random() - 0.5) * 34;
        const base = 152 + n;
        dImg.data[i] = Math.max(0, Math.min(255, base + 4));
        dImg.data[i + 1] = Math.max(0, Math.min(255, base + 2));
        dImg.data[i + 2] = Math.max(0, Math.min(255, base - 3));
        dImg.data[i + 3] = 255;

        const bv = Math.max(0, Math.min(255, 128 + n * 1.4));
        bImg.data[i] = bImg.data[i + 1] = bImg.data[i + 2] = bv;
        bImg.data[i + 3] = 255;
      }
      dCtx.putImageData(dImg, 0, 0);
      bCtx.putImageData(bImg, 0, 0);

      const map = new THREE.CanvasTexture(diffC);
      const bumpMap = new THREE.CanvasTexture(bumpC);
      map.colorSpace = THREE.SRGBColorSpace;
      [map, bumpMap].forEach((t) => {
        t.wrapS = THREE.RepeatWrapping;
        t.wrapT = THREE.RepeatWrapping;
        t.repeat.set(2, 2);
      });
      return { map, bumpMap };
    }

    function createShagreenRedTextures() {
      const size = 256;
      const diffC = document.createElement('canvas');
      const bumpC = document.createElement('canvas');
      diffC.width = bumpC.width = size;
      diffC.height = bumpC.height = size;
      const dCtx = diffC.getContext('2d');
      const bCtx = bumpC.getContext('2d');
      const dImg = dCtx.createImageData(size, size);
      const bImg = bCtx.createImageData(size, size);
      for (let i = 0; i < dImg.data.length; i += 4) {
        const n = (Math.random() - 0.5) * 26;
        dImg.data[i] = Math.max(0, Math.min(255, 194 + n));
        dImg.data[i + 1] = Math.max(0, Math.min(255, 38 + n * 0.4));
        dImg.data[i + 2] = Math.max(0, Math.min(255, 34 + n * 0.3));
        dImg.data[i + 3] = 255;

        const bv = Math.max(0, Math.min(255, 128 + n * 2.0));
        bImg.data[i] = bImg.data[i + 1] = bImg.data[i + 2] = bv;
        bImg.data[i + 3] = 255;
      }
      dCtx.putImageData(dImg, 0, 0);
      bCtx.putImageData(bImg, 0, 0);

      const map = new THREE.CanvasTexture(diffC);
      const bumpMap = new THREE.CanvasTexture(bumpC);
      map.colorSpace = THREE.SRGBColorSpace;
      [map, bumpMap].forEach((t) => {
        t.wrapS = THREE.RepeatWrapping;
        t.wrapT = THREE.RepeatWrapping;
        t.repeat.set(3, 3);
      });
      return { map, bumpMap };
    }

    function createGaugeDialTexture(label = 'МПа') {
      const size = 512;
      const c = document.createElement('canvas');
      c.width = c.height = size;
      const ctx = c.getContext('2d');
      const cx = size / 2;
      const cy = size / 2;

      ctx.fillStyle = '#f6f5f0';
      ctx.beginPath();
      ctx.arc(cx, cy, cx - 4, 0, Math.PI * 2);
      ctx.fill();

      ctx.strokeStyle = '#18181b';
      ctx.lineWidth = 6;
      ctx.beginPath();
      ctx.arc(cx, cy, cx - 18, 0, Math.PI * 2);
      ctx.stroke();

      const startA = Math.PI * 0.75;
      const sweep = Math.PI * 1.5;

      ctx.strokeStyle = '#dc2626';
      ctx.lineWidth = 22;
      ctx.beginPath();
      ctx.arc(cx, cy, cx - 44, startA + sweep * 0.8, startA + sweep);
      ctx.stroke();

      for (let i = 0; i <= 25; i++) {
        const a = startA + (i / 25) * sweep;
        const isMajor = i % 5 === 0;
        const rOut = cx - 32;
        const rIn = isMajor ? cx - 72 : cx - 54;
        ctx.strokeStyle = i >= 20 ? '#b91c1c' : '#18181b';
        ctx.lineWidth = isMajor ? 7 : 3.5;
        ctx.beginPath();
        ctx.moveTo(cx + Math.cos(a) * rIn, cy + Math.sin(a) * rIn);
        ctx.lineTo(cx + Math.cos(a) * rOut, cy + Math.sin(a) * rOut);
        ctx.stroke();

        if (isMajor) {
          const rTxt = cx - 108;
          ctx.fillStyle = '#111827';
          ctx.font = 'bold 38px Inter, Arial, sans-serif';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText(String(i), cx + Math.cos(a) * rTxt, cy + Math.sin(a) * rTxt);
        }
      }

      ctx.fillStyle = '#27272a';
      ctx.font = 'bold 34px Inter, Arial, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(label, cx, cy + 108);

      ctx.fillStyle = '#71717a';
      ctx.font = '600 20px Inter, Arial, sans-serif';
      ctx.fillText('Кл. 1.0 · ВЧНГ', cx, cy + 142);

      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    function createAmmeterTexture() {
      const c = document.createElement('canvas');
      c.width = 256;
      c.height = 256;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#f8fafc';
      ctx.fillRect(0, 0, 256, 256);
      ctx.strokeStyle = '#0f172a';
      ctx.lineWidth = 10;
      ctx.strokeRect(8, 8, 240, 240);

      const cx = 128, cy = 195, r = 135;
      ctx.strokeStyle = '#334155';
      ctx.lineWidth = 5;
      ctx.beginPath();
      ctx.arc(cx, cy, r, Math.PI * 1.18, Math.PI * 1.82);
      ctx.stroke();

      for (let i = 0; i <= 6; i++) {
        const a = Math.PI * (1.18 + (i / 6) * 0.64);
        ctx.strokeStyle = i >= 5 ? '#dc2626' : '#0f172a';
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.moveTo(cx + Math.cos(a) * (r - 18), cy + Math.sin(a) * (r - 18));
        ctx.lineTo(cx + Math.cos(a) * (r + 4), cy + Math.sin(a) * (r + 4));
        ctx.stroke();
        ctx.fillStyle = '#0f172a';
        ctx.font = 'bold 20px Inter, Arial, sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText(String(i * 15), cx + Math.cos(a) * (r - 36), cy + Math.sin(a) * (r - 36) + 6);
      }

      ctx.fillStyle = '#0f172a';
      ctx.font = 'bold 54px Inter, Arial, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('A', 128, 165);

      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    function createHVSignTexture() {
      const c = document.createElement('canvas');
      c.width = 256;
      c.height = 256;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#facc15';
      ctx.beginPath();
      ctx.moveTo(128, 18);
      ctx.lineTo(238, 224);
      ctx.lineTo(18, 224);
      ctx.closePath();
      ctx.fill();
      ctx.strokeStyle = '#111827';
      ctx.lineWidth = 14;
      ctx.stroke();

      ctx.fillStyle = '#111827';
      ctx.beginPath();
      ctx.moveTo(138, 72);
      ctx.lineTo(100, 146);
      ctx.lineTo(132, 146);
      ctx.lineTo(116, 206);
      ctx.lineTo(164, 126);
      ctx.lineTo(130, 126);
      ctx.closePath();
      ctx.fill();

      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    function createNameplateTexture(line1, line2, bg = '#d4d8dd', fg = '#111827') {
      const c = document.createElement('canvas');
      c.width = 256;
      c.height = 96;
      const ctx = c.getContext('2d');
      ctx.fillStyle = bg;
      ctx.fillRect(0, 0, 256, 96);
      ctx.strokeStyle = '#27272a';
      ctx.lineWidth = 6;
      ctx.strokeRect(4, 4, 248, 88);
      ctx.fillStyle = fg;
      ctx.font = 'bold 23px Inter, Arial, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(line1, 128, 40);
      ctx.font = '600 17px Inter, Arial, sans-serif';
      ctx.fillText(line2, 128, 68);
      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    const steelTex = createCastSteelTextures();
    const redTex = createShagreenRedTextures();
    [steelTex.map, steelTex.bumpMap, redTex.map, redTex.bumpMap].forEach((t) => { t.anisotropy = maxAniso; });

    const matSteel = new THREE.MeshStandardMaterial({
      color: 0xc0c7ce, map: steelTex.map, bumpMap: steelTex.bumpMap, bumpScale: 0.022, metalness: 0.90, roughness: 0.26
    });

    const matPipeShell = new THREE.MeshStandardMaterial({
      color: 0xb8c0c8, map: steelTex.map, bumpMap: steelTex.bumpMap, bumpScale: 0.020, metalness: 0.86, roughness: 0.24,
      transparent: true, opacity: 0.55, depthWrite: false
    });

    const matRed = new THREE.MeshPhysicalMaterial({
      map: redTex.map, bumpMap: redTex.bumpMap, bumpScale: 0.015, metalness: 0.26, roughness: 0.32,
      clearcoat: 0.55, clearcoatRoughness: 0.22
    });

    const matDark = new THREE.MeshStandardMaterial({
      color: 0x232830, metalness: 0.84, roughness: 0.34
    });

    const matCabinet = new THREE.MeshPhysicalMaterial({
      color: 0x737b88, metalness: 0.48, roughness: 0.38, clearcoat: 0.3, clearcoatRoughness: 0.35
    });

    const matTransformer = new THREE.MeshPhysicalMaterial({
      color: 0x4e5866, metalness: 0.62, roughness: 0.34, clearcoat: 0.28, clearcoatRoughness: 0.35
    });

    const matCeramic = new THREE.MeshPhysicalMaterial({
      color: 0x853114, metalness: 0.1, roughness: 0.14, clearcoat: 0.9, clearcoatRoughness: 0.12
    });

    const matCable = new THREE.MeshStandardMaterial({
      color: 0xfb7d1f, emissive: 0x9a3412, emissiveIntensity: 0.22, metalness: 0.32, roughness: 0.42
    });

    const matGate = new THREE.MeshStandardMaterial({
      color: 0x151920, emissive: 0x991b1b, emissiveIntensity: 0.28, metalness: 0.72, roughness: 0.26
    });

    const matBrass = new THREE.MeshStandardMaterial({
      color: 0xe0b55c, metalness: 0.94, roughness: 0.18
    });

    const matGlass = new THREE.MeshPhysicalMaterial({
      color: 0xe0f2fe, transparent: true, opacity: 0.24, roughness: 0.04, metalness: 0.06,
      clearcoat: 1.0, clearcoatRoughness: 0.04, reflectivity: 0.95, depthWrite: false
    });

    const matOil = new THREE.MeshPhysicalMaterial({
      color: 0x2b1d12, emissive: 0x1a0e07, emissiveIntensity: 0.42, roughness: 0.10, metalness: 0.48,
      clearcoat: 0.9, clearcoatRoughness: 0.08, transparent: true, opacity: 0.95
    });

    const matGas = new THREE.MeshStandardMaterial({
      color: 0x38bdf8, emissive: 0x06b6d4, emissiveIntensity: 0.95, roughness: 0.08, metalness: 0.08, transparent: true, opacity: 0.86
    });

    const matDial = new THREE.MeshBasicMaterial({ map: createGaugeDialTexture('МПа') });
    const matNeedle = new THREE.MeshBasicMaterial({ color: 0x111111 });

    // -------------------------------------------------------------------------
    // 4. Geometry Helpers
    // -------------------------------------------------------------------------
    const wheels = [];
    const gates = {};
    const gauges = {};
    const brsPlugs = {};
    const brsMeshes = [];
    const interactiveSamplerMeshes = [];
    const interactiveSuButtons = [];
    const interactiveLubCapMeshes = [];
    const interactiveCheckValveMeshes = [];
    const interactiveKvdMeshes = [];
    const kvdState = { top: true, mid: true, low: true, line: true };
    const kvdHandles = {};
    const kvdRingMats = {};
    const interactiveGaugeMeshes = [];
    const gaugeRemoved = { top: false, mid: false, low: false, line: false };
    const gaugeAssemblies = {};
    const gaugeJets = {};
    const casingShellMaterials = [];

    function addPipe(parent, p1, p2, r = 0.2, material = matPipeShell) {
      const v1 = new THREE.Vector3(...p1);
      const v2 = new THREE.Vector3(...p2);
      const dir = new THREE.Vector3().subVectors(v2, v1);
      const len = dir.length();
      const m = new THREE.Mesh(new THREE.CylinderGeometry(r, r, len, 24), material);
      m.position.copy(v1).addScaledVector(dir, 0.5);
      m.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), dir.normalize());
      m.castShadow = true;
      m.receiveShadow = true;
      parent.add(m);
      return m;
    }

    function addElbow(parent, center, pipeR, bendR, startAngle, material = matPipeShell) {
      const elbow = new THREE.Mesh(new THREE.TorusGeometry(bendR, pipeR, 20, 32, Math.PI / 2), material);
      elbow.position.set(...center);
      elbow.rotation.z = startAngle;
      elbow.castShadow = true;
      elbow.receiveShadow = true;
      parent.add(elbow);
      return elbow;
    }

    // Shared metallic materials for realistic high-pressure fasteners & seals (ГОСТ 13846 / API 6A)
    const matFlangeBolt = new THREE.MeshStandardMaterial({ color: 0x9aa4ae, metalness: 0.88, roughness: 0.24 });
    const matFlangeRingGasket = new THREE.MeshStandardMaterial({ color: 0xc29b48, metalness: 0.82, roughness: 0.28 });
    const matValveBody = new THREE.MeshStandardMaterial({ color: 0x8f1d28, metalness: 0.58, roughness: 0.36, side: THREE.DoubleSide });

    function addFlangedJoint(parent, pos, axis = 'y', r = 0.41, bolts = 8, thickness = 0.16) {
      const g = new THREE.Group();
      g.position.set(...pos);
      if (axis === 'x') g.rotation.z = Math.PI / 2;
      if (axis === 'z') g.rotation.x = Math.PI / 2;

      const discH = thickness * 0.56;
      const neckH = thickness * 0.46;

      // Helper: hollow bored ring (реальное сквозное отверстие под поток, чтобы пузыри не шли сквозь стенку!)
      const boreR = r * 0.44;
      function makeHollowRing(rOutTop, rOutBot, rIn, h, segs = 32) {
        const pts = [
          new THREE.Vector2(rIn, -h * 0.5),
          new THREE.Vector2(rOutBot, -h * 0.5),
          new THREE.Vector2(rOutTop, h * 0.5),
          new THREE.Vector2(rIn, h * 0.5),
          new THREE.Vector2(rIn, -h * 0.5)
        ];
        return new THREE.LatheGeometry(pts, segs);
      }

      // Upper & lower weld-neck flanges with real hollow bore (воротниковые фланцы со сквозным отверстием)
      [1, -1].forEach((dir) => {
        const disc = new THREE.Mesh(makeHollowRing(r, r, boreR, discH, 32), matRed);
        disc.position.y = dir * (thickness * 0.37);
        disc.castShadow = true;
        disc.receiveShadow = true;
        g.add(disc);

        // Raised face shoulder with bore (зеркало фланца)
        const face = new THREE.Mesh(makeHollowRing(r * 0.72, r * 0.72, boreR, thickness * 0.09, 28), matSteel);
        face.position.y = dir * (thickness * 0.085);
        g.add(face);

        // Tapered weld-neck collar with bore (воротник к трубе, с зазором под ключ от гаек)
        const neck = new THREE.Mesh(
          makeHollowRing(dir > 0 ? r * 0.52 : r * 0.62, dir > 0 ? r * 0.62 : r * 0.52, boreR, neckH, 24),
          matRed
        );
        neck.position.y = dir * (thickness * 0.78);
        neck.castShadow = true;
        g.add(neck);
      });

      // Hollow metallic RX/BX ring-joint gasket (уплотнительное кольцо со сквозным проходом)
      const gasket = new THREE.Mesh(makeHollowRing(r * 0.64, r * 0.64, boreR, thickness * 0.16, 28), matFlangeRingGasket);
      g.add(gasket);

      // Beefy double-ended threaded studs + washers + hex nuts (массивные шпильки, шайбы, гайки)
      const ringR = r * 0.82;
      const studR = Math.max(0.026, Math.min(0.056, r * 0.070));
      for (let i = 0; i < bolts; i++) {
        const a = (i / bolts) * Math.PI * 2;
        const bx = Math.cos(a) * ringR;
        const bz = Math.sin(a) * ringR;

        const stud = new THREE.Mesh(new THREE.CylinderGeometry(studR, studR, thickness * 1.98, 10), matDark);
        stud.position.set(bx, 0, bz);
        g.add(stud);

        [1, -1].forEach((dir) => {
          const washer = new THREE.Mesh(new THREE.CylinderGeometry(studR * 1.85, studR * 1.85, 0.018, 12), matFlangeBolt);
          washer.position.set(bx, dir * (thickness * 0.67), bz);
          g.add(washer);

          const nut = new THREE.Mesh(new THREE.CylinderGeometry(studR * 1.70, studR * 1.70, 0.062, 6), matFlangeBolt);
          nut.position.set(bx, dir * (thickness * 0.84), bz);
          nut.rotation.y = a;
          nut.castShadow = true;
          g.add(nut);
        });
      }

      parent.add(g);
      return g;
    }

    function addHandwheel(parent, pos, groupKey, radius = 0.27) {
      const mount = new THREE.Group();
      mount.position.set(...pos);

      // Rising stem sleeve & brass bushing
      const stem = new THREE.Mesh(new THREE.CylinderGeometry(0.036, 0.036, 0.28, 14), matFlangeBolt);
      stem.rotation.x = Math.PI / 2;
      stem.position.z = -0.14;
      mount.add(stem);

      const spinner = new THREE.Group();
      spinner.userData.groupKey = groupKey;

      const rim = new THREE.Mesh(new THREE.TorusGeometry(radius, 0.034, 14, 32), matRed);
      rim.castShadow = true;
      spinner.add(rim);

      const hub = new THREE.Mesh(new THREE.CylinderGeometry(0.072, 0.080, 0.08, 16), matRed);
      hub.rotation.x = Math.PI / 2;
      spinner.add(hub);

      const capNut = new THREE.Mesh(new THREE.CylinderGeometry(0.038, 0.038, 0.10, 6), matBrass);
      capNut.rotation.x = Math.PI / 2;
      capNut.position.z = 0.018;
      spinner.add(capNut);

      for (let i = 0; i < 5; i++) {
        const a = (i / 5) * Math.PI * 2;
        const spoke = new THREE.Mesh(new THREE.CylinderGeometry(0.020, 0.024, radius * 0.96, 10), matRed);
        spoke.position.set(Math.cos(a) * radius * 0.48, Math.sin(a) * radius * 0.48, 0);
        spoke.rotation.z = a - Math.PI / 2;
        spinner.add(spoke);
      }

      mount.add(spinner);
      parent.add(mount);
      wheels.push({ spinner, group: groupKey });
    }

    function addValve(parent, pos, axis, groupKey) {
      const vg = new THREE.Group();
      vg.position.set(...pos);

      // Clean circular hollow gate valve body (exact silhouette from official ВЧНГ blueprint)
      const bLen = axis === 'x' ? 0.42 : 0.38;
      const bodyPts = [
        new THREE.Vector2(0.142, -bLen * 0.5),
        new THREE.Vector2(0.245, -bLen * 0.5),
        new THREE.Vector2(0.265, -bLen * 0.25),
        new THREE.Vector2(0.265,  bLen * 0.25),
        new THREE.Vector2(0.245,  bLen * 0.5),
        new THREE.Vector2(0.142,  bLen * 0.5),
        new THREE.Vector2(0.142, -bLen * 0.5)
      ];
      const bodyCore = new THREE.Mesh(new THREE.LatheGeometry(bodyPts, 28), matValveBody);
      if (axis === 'x') bodyCore.rotation.z = Math.PI / 2;
      bodyCore.castShadow = true;
      bodyCore.receiveShadow = true;
      vg.add(bodyCore);

      // Hollow open-ended bore liner sleeve connecting cleanly to adjacent flanges (no solid end caps!)
      const bore = new THREE.Mesh(new THREE.CylinderGeometry(0.165, 0.165, 0.50, 24, 1, true), matPipeShell);
      if (axis === 'x') bore.rotation.z = Math.PI / 2;
      vg.add(bore);

      // Matching side mounting flange collars on both ends of the valve body (hollow rings)
      [-1, 1].forEach((endDir) => {
        const collarPts = [
          new THREE.Vector2(0.148, -0.025),
          new THREE.Vector2(0.245, -0.025),
          new THREE.Vector2(0.245, 0.025),
          new THREE.Vector2(0.148, 0.025),
          new THREE.Vector2(0.148, -0.025)
        ];
        const endCollar = new THREE.Mesh(new THREE.LatheGeometry(collarPts, 24), matRed);
        if (axis === 'x') {
          endCollar.rotation.z = Math.PI / 2;
          endCollar.position.x = endDir * (bLen * 0.5 + 0.015);
        } else {
          endCollar.position.y = endDir * (bLen * 0.5 + 0.015);
        }
        vg.add(endCollar);
      });

      // Raised bonnet neck extending cleanly OUTSIDE the pipe bore (r=0.22)
      const bonnetNeck = new THREE.Mesh(new THREE.CylinderGeometry(0.145, 0.165, 0.14, 24), matValveBody);
      bonnetNeck.rotation.x = Math.PI / 2;
      bonnetNeck.position.z = 0.19;
      bonnetNeck.castShadow = true;
      vg.add(bonnetNeck);

      // Bolted bonnet plate on front (+Z), completely clear of bore & body
      const bonnet = new THREE.Mesh(new THREE.CylinderGeometry(0.195, 0.205, 0.08, 24), matRed);
      bonnet.rotation.x = Math.PI / 2;
      bonnet.position.z = 0.27;
      bonnet.castShadow = true;
      vg.add(bonnet);

      // 6 bonnet bolts securing the high-pressure cover
      for (let i = 0; i < 6; i++) {
        const a = (i / 6) * Math.PI * 2;
        const b = new THREE.Mesh(new THREE.CylinderGeometry(0.024, 0.024, 0.05, 6), matFlangeBolt);
        b.rotation.x = Math.PI / 2;
        b.position.set(Math.cos(a) * 0.155, Math.sin(a) * 0.155, 0.315);
        vg.add(b);
      }

      // Packing gland / stuffing box + brass grease fitting (сальниковый узел + пресс-маслёнка)
      const gland = new THREE.Mesh(new THREE.CylinderGeometry(0.095, 0.115, 0.12, 18), matSteel);
      gland.rotation.x = Math.PI / 2;
      gland.position.z = 0.35;
      vg.add(gland);

      const greasePort = new THREE.Mesh(new THREE.CylinderGeometry(0.022, 0.026, 0.09, 10), matBrass);
      greasePort.position.set(0.13, 0.13, 0.25);
      greasePort.rotation.z = -Math.PI / 4;
      vg.add(greasePort);

      parent.add(vg);

      // Internal animated sliding slab gate (шибер) — kept strictly inside valve body so it never pierces out
      const gatePlate = new THREE.Mesh(
        axis === 'x' ? new THREE.BoxGeometry(0.045, 0.22, 0.22) : new THREE.BoxGeometry(0.22, 0.045, 0.22),
        matGate.clone()
      );
      gatePlate.position.set(...pos);
      parent.add(gatePlate);

      gates[groupKey] = { mesh: gatePlate, axis, baseX: pos[0], baseY: pos[1] };
      addHandwheel(parent, [pos[0], pos[1], pos[2] + 0.56], groupKey, 0.27);
    }

    function addGaugeWithKVD(parent, pos, key) {
      const g = new THREE.Group();
      g.position.set(...pos);

      // Realistic forged KVD (клапан высокого давления под манометром)
      const kvdBase = new THREE.Mesh(new THREE.CylinderGeometry(0.055, 0.062, 0.06, 6), matDark);
      kvdBase.position.y = 0.03;
      g.add(kvdBase);

      const kvd = new THREE.Mesh(new THREE.CylinderGeometry(0.078, 0.078, 0.14, 6), matBrass);
      kvd.position.y = 0.11;
      kvd.castShadow = true;
      kvd.userData.kvdKey = key;
      g.add(kvd);

      // Side bleed/test port cap (боковой спускник КВД)
      const kvdBleed = new THREE.Mesh(new THREE.CylinderGeometry(0.024, 0.024, 0.09, 10), matSteel);
      kvdBleed.rotation.z = Math.PI / 2;
      kvdBleed.position.set(0.09, 0.11, 0);
      g.add(kvdBleed);
      const kvdBleedCap = new THREE.Mesh(new THREE.CylinderGeometry(0.032, 0.032, 0.03, 6), matDark);
      kvdBleedCap.rotation.z = Math.PI / 2;
      kvdBleedCap.position.set(0.14, 0.11, 0);
      g.add(kvdBleedCap);

      // Animated T-handle on front (+Z) — click to open/close KVD!
      const kvdStem = new THREE.Mesh(new THREE.CylinderGeometry(0.024, 0.024, 0.08, 10), matSteel);
      kvdStem.rotation.x = Math.PI / 2;
      kvdStem.position.set(0, 0.11, 0.08);
      g.add(kvdStem);

      const kvdHandlePivot = new THREE.Group();
      kvdHandlePivot.position.set(0, 0.11, 0.125);
      kvdHandlePivot.userData.kvdKey = key;
      const kvdBar = new THREE.Mesh(new THREE.BoxGeometry(0.19, 0.034, 0.034), matRed);
      kvdBar.userData.kvdKey = key;
      kvdBar.castShadow = true;
      kvdHandlePivot.add(kvdBar);
      const kvdHub = new THREE.Mesh(new THREE.CylinderGeometry(0.032, 0.032, 0.044, 12), matDark);
      kvdHub.rotation.x = Math.PI / 2;
      kvdHub.userData.kvdKey = key;
      kvdHandlePivot.add(kvdHub);
      g.add(kvdHandlePivot);
      kvdHandles[key] = kvdHandlePivot;

      // Tiny glowing open/closed indicator ring on KVD neck
      const kRingMat = new THREE.MeshStandardMaterial({ color: 0x10b981, emissive: 0x10b981, emissiveIntensity: 0.9, roughness: 0.25 });
      const kRing = new THREE.Mesh(new THREE.TorusGeometry(0.068, 0.012, 8, 18), kRingMat);
      kRing.rotation.x = Math.PI / 2;
      kRing.position.y = 0.19;
      g.add(kRing);
      kvdRingMats[key] = kRingMat;

      interactiveKvdMeshes.push(kvd, kvdHandlePivot, kvdBar, kvdHub);

      // Exposed vertical threaded brass socket inside KVD (visible when gauge is unscrewed)
      const kvdThread = new THREE.Mesh(new THREE.CylinderGeometry(0.044, 0.044, 0.05, 16), matBrass);
      kvdThread.position.y = 0.20;
      kvdThread.userData.gaugeKey = key;
      g.add(kvdThread);

      // Spray jet visible only when gauge is unscrewed while KVD is OPEN under pressure!
      const jet = new THREE.Mesh(
        new THREE.ConeGeometry(0.11, 0.72, 16, 1, true),
        new THREE.MeshBasicMaterial({ color: key === 'top' || key === 'line' ? 0xf59e0b : 0x38bdf8, transparent: true, opacity: 0.55, side: THREE.DoubleSide })
      );
      jet.position.y = 0.56;
      jet.rotation.x = Math.PI;
      jet.visible = false;
      g.add(jet);
      gaugeJets[key] = jet;

      // Removable manometer assembly (unscrews cleanly upward when clicked!)
      const gAsm = new THREE.Group();
      gAsm.userData.gaugeKey = key;

      const stem = new THREE.Mesh(new THREE.CylinderGeometry(0.038, 0.038, 0.18, 12), matSteel);
      stem.position.y = 0.26;
      stem.userData.gaugeKey = key;
      gAsm.add(stem);

      const bezel = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.26, 0.12, 32), matDark);
      bezel.rotation.x = Math.PI / 2;
      bezel.position.y = 0.44;
      bezel.castShadow = true;
      bezel.userData.gaugeKey = key;
      gAsm.add(bezel);

      const face = new THREE.Mesh(new THREE.CircleGeometry(0.225, 32), matDial);
      face.position.set(0, 0.44, 0.064);
      face.userData.gaugeKey = key;
      gAsm.add(face);

      const needlePivot = new THREE.Group();
      needlePivot.position.set(0, 0.44, 0.072);
      const needle = new THREE.Mesh(new THREE.BoxGeometry(0.014, 0.175, 0.008), matNeedle);
      needle.position.y = 0.068;
      needlePivot.add(needle);
      const cap = new THREE.Mesh(new THREE.CylinderGeometry(0.022, 0.022, 0.014, 12), matRed);
      cap.rotation.x = Math.PI / 2;
      needlePivot.add(cap);
      gAsm.add(needlePivot);

      const glass = new THREE.Mesh(
        new THREE.CircleGeometry(0.23, 32),
        new THREE.MeshPhysicalMaterial({ color: 0xffffff, transparent: true, opacity: 0.16, roughness: 0.08, metalness: 0.1 })
      );
      glass.position.set(0, 0.44, 0.082);
      glass.userData.gaugeKey = key;
      gAsm.add(glass);

      g.add(gAsm);
      gaugeAssemblies[key] = gAsm;
      interactiveGaugeMeshes.push(kvdThread, stem, bezel, face, glass);

      parent.add(g);
      gauges[key] = needlePivot;
      return g;
    }

    function addSideKVD(parent, pos) {
      const g = new THREE.Group();
      g.position.set(...pos);
      const pipe = new THREE.Mesh(new THREE.CylinderGeometry(0.036, 0.036, 0.28, 12), matSteel);
      pipe.rotation.z = Math.PI / 2;
      pipe.position.x = 0.14;
      g.add(pipe);
      const body = new THREE.Mesh(new THREE.CylinderGeometry(0.068, 0.068, 0.14, 12), matBrass);
      body.rotation.z = Math.PI / 2;
      body.position.x = 0.24;
      g.add(body);
      const cap = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.08, 12), matDark);
      cap.position.set(0.24, 0.09, 0);
      g.add(cap);
      const handle = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.026, 0.03), matRed);
      handle.position.set(0.24, 0.14, 0);
      g.add(handle);
      const tip = new THREE.Mesh(new THREE.CylinderGeometry(0.026, 0.026, 0.08, 10), matDark);
      tip.rotation.z = Math.PI / 2;
      tip.position.x = 0.34;
      g.add(tip);
      parent.add(g);
    }

    function addBRSPlug(parent, pos, key) {
      const g = new THREE.Group();
      g.position.set(...pos);
      const collar = new THREE.Mesh(new THREE.CylinderGeometry(0.21, 0.21, 0.12, 20), matSteel);
      collar.rotation.z = Math.PI / 2;
      g.add(collar);

      const plugGroup = new THREE.Group();
      plugGroup.userData.brsKey = key;
      const plug = new THREE.Mesh(new THREE.CylinderGeometry(0.16, 0.16, 0.24, 20), matRed);
      plug.rotation.z = Math.PI / 2;
      plug.position.x = 0.14;
      plug.castShadow = true;
      plug.userData.brsKey = key;
      plugGroup.add(plug);

      const hex = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.08, 0.08, 6), matDark);
      hex.rotation.z = Math.PI / 2;
      hex.position.x = 0.28;
      hex.userData.brsKey = key;
      plugGroup.add(hex);

      g.add(plugGroup);
      parent.add(g);

      brsPlugs[key] = { group: plugGroup, baseX: 0, open: false };
      brsMeshes.push(plugGroup);
    }

    function addChoke(parent, pos) {
      const g = new THREE.Group();
      g.position.set(...pos);
      [-0.28, 0.28].forEach((fx) => {
        for (let r = -1; r <= 1; r++) {
          const redDisc = new THREE.Mesh(new THREE.CylinderGeometry(0.35, 0.35, 0.045, 24), matRed);
          redDisc.rotation.z = Math.PI / 2;
          redDisc.position.x = fx + r * 0.058;
          redDisc.castShadow = true;
          g.add(redDisc);
        }
      });
      const body = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.24, 0.34, 24), matPipeShell);
      body.rotation.z = Math.PI / 2;
      body.castShadow = true;
      g.add(body);
      const frame = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.22, 0.04), matDark);
      frame.position.set(0, 0, 0.23);
      g.add(frame);
      const screw = new THREE.Mesh(new THREE.CylinderGeometry(0.055, 0.055, 0.16, 12), matBrass);
      screw.rotation.x = Math.PI / 2;
      screw.position.set(0, 0, 0.30);
      g.add(screw);
      const knob = new THREE.Mesh(new THREE.CylinderGeometry(0.095, 0.095, 0.055, 16), matRed);
      knob.rotation.x = Math.PI / 2;
      knob.position.set(0, 0, 0.39);
      knob.userData.isChokeKnob = true;
      g.add(knob);
      parent.add(g);
      return knob;
    }

    function addNameplate(parent, pos, l1, l2, w = 0.42, h = 0.14, rotY = 0) {
      const m = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, 0.02),
        new THREE.MeshStandardMaterial({ map: createNameplateTexture(l1, l2), metalness: 0.4, roughness: 0.35 })
      );
      m.position.set(...pos);
      m.rotation.y = rotY;
      parent.add(m);
      return m;
    }

    function createHelicalSpringGeometry(radius = 0.09, length = 0.28, turns = 5, tube = 0.016) {
      const pts = [];
      const steps = 80;
      for (let i = 0; i <= steps; i++) {
        const t = i / steps;
        const angle = t * turns * Math.PI * 2;
        pts.push(new THREE.Vector3(t * length, Math.cos(angle) * radius, Math.sin(angle) * radius));
      }
      return new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts), 96, tube, 8, false);
    }

    // Half-cylinder cutaway shell (open towards +Z)
    function addCutawayCylinder(parent, rOut, rIn, height, yCenter, color, opacity = 0.92, matOverride = null) {
      const mat = matOverride || new THREE.MeshStandardMaterial({
        color, roughness: 0.52, metalness: 0.65, side: THREE.DoubleSide,
        transparent: opacity < 1, opacity
      });
      const outer = new THREE.Mesh(
        new THREE.CylinderGeometry(rOut, rOut, height, 36, 1, true, Math.PI * 0.5, Math.PI),
        mat
      );
      outer.position.y = yCenter;
      parent.add(outer);

      const inner = new THREE.Mesh(
        new THREE.CylinderGeometry(rIn, rIn, height, 36, 1, true, Math.PI * 0.5, Math.PI),
        mat
      );
      inner.position.y = yCenter;
      parent.add(inner);

      // Front cutaway edge strips so wall thickness reads cleanly
      const wallW = rOut - rIn;
      const stripGeo = new THREE.BoxGeometry(wallW, height, 0.02);
      const edgeMat = new THREE.MeshStandardMaterial({ color, roughness: 0.35, metalness: 0.5 });
      const leftEdge = new THREE.Mesh(stripGeo, edgeMat);
      leftEdge.position.set(-(rIn + wallW * 0.5), yCenter, 0);
      parent.add(leftEdge);
      const rightEdge = new THREE.Mesh(stripGeo, edgeMat);
      rightEdge.position.set(rIn + wallW * 0.5, yCenter, 0);
      parent.add(rightEdge);

      casingShellMaterials.push(mat);
      return { outer, inner, leftEdge, rightEdge, mat };
    }

    // -------------------------------------------------------------------------
    // 5. Realistic Ground Pad (ПГС + ПАГ-14) & Labeled Geological Cutaway
    // -------------------------------------------------------------------------
    const geoGroup = new THREE.Group();
    scene.add(geoGroup);

    // Deterministic pseudo-random helper so textures stay crisp & consistent
    function seededRand(seed) {
      let s = seed >>> 0;
      return () => {
        s = (s * 1664525 + 1013904223) >>> 0;
        return s / 4294967296;
      };
    }

    function createGravelGroundTexture() {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 512;
      const ctx = c.getContext('2d');
      const rng = seededRand(4021);
      // Warm compacted sand-gravel base (ПГС / щебень), NOT a flat white sheet
      ctx.fillStyle = '#6c6254';
      ctx.fillRect(0, 0, 512, 512);
      // Broad soil/damp patches
      for (let i = 0; i < 65; i++) {
        const x = rng() * 512;
        const y = rng() * 512;
        const r = 18 + rng() * 55;
        const g = ctx.createRadialGradient(x, y, 2, x, y, r);
        const dark = rng() > 0.45;
        g.addColorStop(0, dark ? 'rgba(62,53,42,0.34)' : 'rgba(138,125,107,0.28)');
        g.addColorStop(1, 'rgba(0,0,0,0)');
        ctx.fillStyle = g;
        ctx.beginPath();
        ctx.arc(x, y, r, 0, Math.PI * 2);
        ctx.fill();
      }
      // Crushed gravel stones & sand grains
      const palette = ['#8f8678', '#52493e', '#9c9284', '#403830', '#7c7163', '#a69a87', '#352f28'];
      for (let i = 0; i < 3600; i++) {
        ctx.fillStyle = palette[Math.floor(rng() * palette.length)];
        const sx = rng() * 512;
        const sy = rng() * 512;
        const sw = 1.5 + rng() * 4.5;
        const sh = 1.2 + rng() * 3.8;
        ctx.globalAlpha = 0.45 + rng() * 0.5;
        ctx.fillRect(sx, sy, sw, sh);
      }
      ctx.globalAlpha = 1;
      // Subtle moss/turf specks near edges
      for (let i = 0; i < 240; i++) {
        ctx.fillStyle = rng() > 0.5 ? 'rgba(78,92,52,0.32)' : 'rgba(98,107,62,0.26)';
        ctx.beginPath();
        ctx.arc(rng() * 512, rng() * 512, 2 + rng() * 6, 0, Math.PI * 2);
        ctx.fill();
      }
      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(3.5, 1.8);
      return tex;
    }

    function createConcreteSlabTexture() {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 256;
      const ctx = c.getContext('2d');
      const rng = seededRand(8877);
      ctx.fillStyle = '#5e6366';
      ctx.fillRect(0, 0, 512, 256);
      // Weathered concrete mottling
      for (let i = 0; i < 120; i++) {
        const x = rng() * 512;
        const y = rng() * 256;
        const r = 10 + rng() * 42;
        const g = ctx.createRadialGradient(x, y, 2, x, y, r);
        g.addColorStop(0, rng() > 0.5 ? 'rgba(55,58,60,0.28)' : 'rgba(130,136,140,0.22)');
        g.addColorStop(1, 'rgba(0,0,0,0)');
        ctx.fillStyle = g;
        ctx.beginPath();
        ctx.arc(x, y, r, 0, Math.PI * 2);
        ctx.fill();
      }
      // Fine concrete aggregate speckle
      for (let i = 0; i < 2000; i++) {
        ctx.fillStyle = rng() > 0.5 ? 'rgba(40,42,45,0.25)' : 'rgba(165,170,173,0.18)';
        ctx.fillRect(rng() * 512, rng() * 256, 2, 2);
      }
      // Expansion joints between ПАГ-14 concrete slabs
      ctx.strokeStyle = 'rgba(26,28,30,0.72)';
      ctx.lineWidth = 3;
      for (let x = 128; x < 512; x += 128) {
        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, 256);
        ctx.stroke();
      }
      ctx.beginPath();
      ctx.moveTo(0, 128);
      ctx.lineTo(512, 128);
      ctx.stroke();
      // Light dusty tire/oil weathering around center
      const stain = ctx.createRadialGradient(200, 195, 10, 200, 195, 90);
      stain.addColorStop(0, 'rgba(28,24,20,0.34)');
      stain.addColorStop(1, 'rgba(0,0,0,0)');
      ctx.fillStyle = stain;
      ctx.beginPath();
      ctx.arc(200, 195, 90, 0, Math.PI * 2);
      ctx.fill();
      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    function createStratumTexture(kind, baseHex, seed) {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 192;
      const ctx = c.getContext('2d');
      const rng = seededRand(seed);
      ctx.fillStyle = baseHex;
      ctx.fillRect(0, 0, 512, 192);

      // Horizontal sedimentary bedding bands
      const bandCount = kind === 'shale' ? 42 : kind === 'clay' ? 28 : 20;
      for (let i = 0; i < bandCount; i++) {
        const y = (i / bandCount) * 192;
        const bh = 2 + rng() * (kind === 'shale' ? 5 : 10);
        const shade = rng() > 0.5 ? 'rgba(255,245,230,0.09)' : 'rgba(15,12,10,0.18)';
        ctx.fillStyle = shade;
        ctx.beginPath();
        ctx.moveTo(0, y);
        for (let x = 0; x <= 512; x += 64) {
          ctx.lineTo(x, y + (rng() - 0.5) * (kind === 'soil' ? 8 : 4));
        }
        ctx.lineTo(512, y + bh);
        ctx.lineTo(0, y + bh);
        ctx.closePath();
        ctx.fill();
      }

      if (kind === 'soil') {
        // Dark fertile top humus layer + grass root zone
        const hum = ctx.createLinearGradient(0, 0, 0, 34);
        hum.addColorStop(0, '#3a2e1f');
        hum.addColorStop(1, 'rgba(58,46,31,0)');
        ctx.fillStyle = hum;
        ctx.fillRect(0, 0, 512, 34);
        // Subtle green-brown turf strip on very top edge
        ctx.fillStyle = '#4e5d34';
        ctx.fillRect(0, 0, 512, 6);
        // Pebbles & roots
        for (let i = 0; i < 600; i++) {
          ctx.fillStyle = rng() > 0.5 ? 'rgba(145,120,92,0.42)' : 'rgba(42,30,20,0.45)';
          ctx.beginPath();
          ctx.arc(rng() * 512, 12 + rng() * 176, 1.2 + rng() * 3.8, 0, Math.PI * 2);
          ctx.fill();
        }
      } else if (kind === 'aquifer') {
        // Shimmering wet blue-grey sandy seams
        for (let i = 0; i < 22; i++) {
          const y = 10 + rng() * 170;
          ctx.fillStyle = rng() > 0.4 ? 'rgba(96,165,208,0.28)' : 'rgba(56,120,162,0.25)';
          ctx.fillRect(0, y, 512, 2 + rng() * 4);
        }
        for (let i = 0; i < 1200; i++) {
          ctx.fillStyle = rng() > 0.5 ? 'rgba(190,220,240,0.20)' : 'rgba(30,48,62,0.26)';
          ctx.fillRect(rng() * 512, rng() * 192, 2.5, 2);
        }
      } else if (kind === 'sandstone') {
        // Warm gritty sandstone grain + cross-bedding
        for (let i = 0; i < 2200; i++) {
          ctx.fillStyle = rng() > 0.45 ? 'rgba(195,168,128,0.24)' : 'rgba(65,52,38,0.25)';
          ctx.fillRect(rng() * 512, rng() * 192, 2, 2);
        }
      } else if (kind === 'reservoir') {
        // Oil-saturated dark porous sandstone with amber hydrocarbon veins
        for (let i = 0; i < 32; i++) {
          const y = 8 + rng() * 174;
          ctx.fillStyle = rng() > 0.35 ? 'rgba(180,96,24,0.34)' : 'rgba(18,12,8,0.52)';
          ctx.fillRect(rng() * 60, y, 360 + rng() * 160, 2 + rng() * 5);
        }
        for (let i = 0; i < 1600; i++) {
          ctx.fillStyle = rng() > 0.65 ? 'rgba(217,119,6,0.26)' : 'rgba(10,8,6,0.46)';
          ctx.fillRect(rng() * 512, rng() * 192, 2.5, 2.5);
        }
      } else if (kind === 'shale' || kind === 'clay' || kind === 'basement') {
        // Fine rock cleavage & mineral specks
        for (let i = 0; i < 1400; i++) {
          ctx.fillStyle = rng() > 0.5 ? 'rgba(170,160,150,0.12)' : 'rgba(12,10,8,0.28)';
          ctx.fillRect(rng() * 512, rng() * 192, 3 + rng() * 8, 1.2);
        }
      }

      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    function createStratumLabelMesh(title, subtitle, depthText, accentHex, width = 3.05, height = 0.62) {
      const c = document.createElement('canvas');
      c.width = 640;
      c.height = 132;
      const ctx = c.getContext('2d');
      ctx.fillStyle = 'rgba(11, 14, 18, 0.84)';
      ctx.beginPath();
      ctx.roundRect(4, 4, 632, 124, 14);
      ctx.fill();
      ctx.strokeStyle = accentHex;
      ctx.lineWidth = 4;
      ctx.stroke();

      // Left color swatch bar
      ctx.fillStyle = accentHex;
      ctx.fillRect(18, 22, 10, 88);

      // Layer name
      ctx.fillStyle = '#f8fafc';
      ctx.font = 'bold 31px Inter, sans-serif';
      ctx.fillText(title, 42, 56);

      // Geological description
      ctx.fillStyle = '#cbd5e1';
      ctx.font = '21px Inter, sans-serif';
      ctx.fillText(subtitle, 42, 92);

      // Depth badge on right
      ctx.fillStyle = 'rgba(255,255,255,0.08)';
      ctx.beginPath();
      ctx.roundRect(496, 36, 122, 56, 10);
      ctx.fill();
      ctx.fillStyle = '#fde68a';
      ctx.font = 'bold 24px monospace';
      ctx.textAlign = 'center';
      ctx.fillText(depthText, 557, 73);
      ctx.textAlign = 'left';

      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      const mat = new THREE.MeshBasicMaterial({ map: tex, transparent: true, side: THREE.DoubleSide });
      return new THREE.Mesh(new THREE.PlaneGeometry(width, height), mat);
    }

    // Main Oilfield Pad Embankment — compacted sand-gravel (ПГС / щебень), replacing the flat white slab
    const gravelTex = createGravelGroundTexture();
    const padEmbankment = new THREE.Mesh(
      new THREE.BoxGeometry(15.2, 0.22, 5.6),
      new THREE.MeshStandardMaterial({
        map: gravelTex,
        color: 0xffffff,
        roughness: 0.96,
        metalness: 0.02
      })
    );
    padEmbankment.position.set(1.2, -0.11, -2.85);
    padEmbankment.receiveShadow = true;
    geoGroup.add(padEmbankment);

    // Concrete Wellhead & Equipment Slab Deck (дорожные плиты ПАГ-14)
    const concreteTex = createConcreteSlabTexture();
    const concreteDeck = new THREE.Mesh(
      new THREE.BoxGeometry(9.6, 0.06, 4.1),
      new THREE.MeshStandardMaterial({
        map: concreteTex,
        color: 0xffffff,
        roughness: 0.90,
        metalness: 0.06
      })
    );
    concreteDeck.position.set(1.5, 0.02, -2.25);
    concreteDeck.receiveShadow = true;
    geoGroup.add(concreteDeck);

    // Subtle dark curb / steel edge angle along front of concrete pad
    const frontCurb = new THREE.Mesh(
      new THREE.BoxGeometry(9.66, 0.09, 0.10),
      new THREE.MeshStandardMaterial({ color: 0x333940, roughness: 0.72, metalness: 0.45 })
    );
    frontCurb.position.set(1.5, 0.03, -0.18);
    geoGroup.add(frontCurb);

    // Subtle Siberian taiga turf/shrub clumps & loose gravel stones along back edge
    const shrubMat1 = new THREE.MeshStandardMaterial({ color: 0x3d4d2c, roughness: 0.96 });
    const shrubMat2 = new THREE.MeshStandardMaterial({ color: 0x4e5b34, roughness: 0.95 });
    const stoneMat = new THREE.MeshStandardMaterial({ color: 0x6b655c, roughness: 0.92 });
    const envRng = seededRand(1357);
    for (let i = 0; i < 18; i++) {
      const px = -5.6 + envRng() * 13.6;
      const pz = -4.7 - envRng() * 0.7;
      const bush = new THREE.Mesh(
        new THREE.DodecahedronGeometry(0.14 + envRng() * 0.16, 0),
        envRng() > 0.5 ? shrubMat1 : shrubMat2
      );
      bush.position.set(px, 0.06, pz);
      bush.scale.set(1.3, 0.65, 1.1);
      geoGroup.add(bush);
    }
    for (let i = 0; i < 24; i++) {
      const sx = -5.8 + envRng() * 14.0;
      const sz = -0.35 - envRng() * 4.8;
      if (sx > -3.2 && sx < 6.2 && sz > -4.2) continue; // keep concrete slab clean
      const rock = new THREE.Mesh(
        new THREE.DodecahedronGeometry(0.05 + envRng() * 0.07, 0),
        stoneMat
      );
      rock.position.set(sx, 0.02, sz);
      rock.scale.set(1.2, 0.6, 1.0);
      geoGroup.add(rock);
    }

    // Small surface plaque identifying the well pad material
    const padLabel = createStratumLabelMesh(
      'КУСТОВАЯ ПЛОЩАДКА (УСТЬЕ)',
      'Отсыпка ПГС / щебень · плиты ПАГ-14',
      '0.0 м',
      '#a8a29e',
      3.1,
      0.56
    );
    padLabel.position.set(-4.35, 0.36, -0.18);
    geoGroup.add(padLabel);

    // Geological strata behind the borehole (z = -0.35 to -4.15) with procedural textures & labels
    const STRATA = [
      { yTop: -0.22, h: 1.51, kind: 'soil',      hex: '#6d513b', accent: '#b47c50', name: 'Суглинок / грунт',     desc: 'Почвенно-растит. слой, глина', depth: '0–15 м' },
      { yTop: -1.73, h: 2.05, kind: 'aquifer',   hex: '#465e73', accent: '#60a5fa', name: 'Водоносный горизонт',  desc: 'Пески водоносные, супесь',     depth: '15–120 м' },
      { yTop: -3.78, h: 2.75, kind: 'shale',     hex: '#574e44', accent: '#a8a29e', name: 'Глинистый сланец',     desc: 'Аргиллиты слоистые, плотные',  depth: '120–680 м' },
      { yTop: -6.53, h: 3.10, kind: 'sandstone', hex: '#78624a', accent: '#eab308', name: 'Плотный песчаник',     desc: 'Терригенный песчаник, алевр.', depth: '680–1250 м' },
      { yTop: -9.63, h: 1.45, kind: 'clay',      hex: '#3f3a36', accent: '#94a3b8', name: 'Покрышка (глины)',     desc: 'Флюидоупор, непрониц. глина',  depth: '1250–1420 м' },
      { yTop: -11.08, h: 1.65, kind: 'reservoir', hex: '#2a1d14', accent: '#f97316', name: 'Продуктивный пласт',   desc: 'Нефтенасыщенный коллектор (ГС)', depth: '1420–1700 м' },
      { yTop: -12.73, h: 0.85, kind: 'basement',  hex: '#1c1917', accent: '#78716c', name: 'Подошва пласта',       desc: 'Плотные подстилающие породы',  depth: '>1700 м' }
    ];

    const incRng = seededRand(9001);
    const matPebbleSoil = new THREE.MeshStandardMaterial({ color: 0x7c6a56, roughness: 0.96, metalness: 0.02 });
    const matQuartz = new THREE.MeshStandardMaterial({ color: 0x93c5fd, roughness: 0.35, metalness: 0.15, transparent: true, opacity: 0.72 });
    const matShaleLedge = new THREE.MeshStandardMaterial({ color: 0x453d35, roughness: 0.92, metalness: 0.04 });
    const matReservoirOil = new THREE.MeshStandardMaterial({ color: 0x1c140e, emissive: 0x2a1808, emissiveIntensity: 0.25, roughness: 0.28, metalness: 0.32 });

    STRATA.forEach((st, idx) => {
      const tex = createStratumTexture(st.kind, st.hex, 2100 + idx * 97);
      const m = new THREE.Mesh(
        new THREE.BoxGeometry(11.6, st.h, 3.8),
        new THREE.MeshStandardMaterial({
          map: tex,
          bumpMap: tex,
          bumpScale: st.kind === 'shale' ? 0.065 : (st.kind === 'reservoir' ? 0.075 : 0.05),
          color: 0xffffff,
          roughness: st.kind === 'aquifer' ? 0.65 : (st.kind === 'reservoir' ? 0.78 : 0.94),
          metalness: st.kind === 'reservoir' ? 0.16 : 0.02
        })
      );
      m.position.set(0, st.yTop - st.h * 0.5, -2.25);
      m.receiveShadow = true;
      geoGroup.add(m);

      // Organic wavy geological bedding contact seam (волнистая граница пластов вместо ровной полосы)
      const seamPts = [];
      for (let sx = -5.8; sx <= 5.8; sx += 0.6) {
        const wave = Math.sin(sx * 0.75 + idx * 1.4) * 0.035 + Math.cos(sx * 1.6 - idx) * 0.015;
        seamPts.push(new THREE.Vector3(sx, st.yTop + wave, -0.34));
      }
      const seamCurve = new THREE.CatmullRomCurve3(seamPts);
      const seamMesh = new THREE.Mesh(
        new THREE.TubeGeometry(seamCurve, 32, 0.018, 6, false),
        new THREE.MeshBasicMaterial({ color: st.accent, transparent: true, opacity: 0.58 })
      );
      geoGroup.add(seamMesh);

      // Multi-horizon 3D rock relief & mineral inclusions
      if (st.kind === 'soil') {
        for (let i = 0; i < 20; i++) {
          const rx = -5.2 + incRng() * 10.4;
          const ry = st.yTop - 0.18 - incRng() * (st.h - 0.34);
          const p = new THREE.Mesh(new THREE.DodecahedronGeometry(0.06 + incRng() * 0.06, 0), matPebbleSoil);
          p.position.set(rx, ry, -0.33);
          p.scale.set(1.2, 0.8, 0.7);
          geoGroup.add(p);
        }
      } else if (st.kind === 'aquifer') {
        for (let i = 0; i < 18; i++) {
          const rx = -5.2 + incRng() * 10.4;
          const ry = st.yTop - 0.22 - incRng() * (st.h - 0.44);
          const q = new THREE.Mesh(new THREE.OctahedronGeometry(0.045 + incRng() * 0.04, 0), matQuartz);
          q.position.set(rx, ry, -0.33);
          geoGroup.add(q);
        }
      } else if (st.kind === 'shale' || st.kind === 'sandstone') {
        for (let i = 0; i < 10; i++) {
          const rx = -5.0 + incRng() * 10.0;
          const ry = st.yTop - 0.35 - incRng() * (st.h - 0.7);
          const ledge = new THREE.Mesh(
            new THREE.BoxGeometry(0.55 + incRng() * 0.85, 0.09 + incRng() * 0.08, 0.09),
            matShaleLedge
          );
          ledge.position.set(rx, ry, -0.32);
          geoGroup.add(ledge);
        }
      } else if (st.kind === 'reservoir') {
        // Subtle glowing oil-water contact (ВНК) horizontal line near bottom of pay zone
        const vnk = new THREE.Mesh(
          new THREE.BoxGeometry(11.4, 0.025, 0.03),
          new THREE.MeshBasicMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.65 })
        );
        vnk.position.set(0, st.yTop - st.h * 0.78, -0.33);
        geoGroup.add(vnk);
        // Dark glistening oil-saturated nodules & sand inclusions
        for (let i = 0; i < 32; i++) {
          const rx = -5.2 + incRng() * 10.4;
          const ry = st.yTop - 0.14 - incRng() * (st.h - 0.28);
          const pebble = new THREE.Mesh(new THREE.DodecahedronGeometry(0.075 + incRng() * 0.07, 0), matReservoirOil);
          pebble.position.set(rx, ry, -0.32);
          pebble.scale.set(1.3, 0.75, 0.8);
          geoGroup.add(pebble);
        }
      }

      // Crisp 3D label plaque on left side of cutaway face (clear of borehole)
      const label = createStratumLabelMesh(st.name, st.desc, st.depth, st.accent, 3.15, 0.62);
      label.position.set(-4.05, st.yTop - st.h * 0.5, -0.24);
      geoGroup.add(label);

      // Matching subtle depth marker on right side of cutaway face (skip reservoir — occupied by horizontal wellbore label)
      if (st.kind !== 'reservoir') {
        const rightLabel = createStratumLabelMesh(st.name, st.desc, st.depth, st.accent, 2.55, 0.50);
        rightLabel.position.set(4.35, st.yTop - st.h * 0.5, -0.24);
        geoGroup.add(rightLabel);
      }
    });

    // -------------------------------------------------------------------------
    // 6. Casing Strings (5 Types — exact per poster 1000017194.jpg)
    // -------------------------------------------------------------------------
    const casingGroup = new THREE.Group();
    scene.add(casingGroup);

    // 1. Направление (0 to -1.6)
    addCutawayCylinder(casingGroup, 1.38, 1.24, 1.60, -0.80, 0x94a3b8, 0.9);
    // 2. Кондуктор (0 to -3.6)
    addCutawayCylinder(casingGroup, 1.08, 0.95, 3.60, -1.80, 0xcbd5e1, 0.9);
    // 3. Промежуточная колонна (0 to -6.4)
    addCutawayCylinder(casingGroup, 0.84, 0.72, 6.40, -3.20, 0x64748b, 0.9);
    // 4. Потайная колонна / летучка (-5.3 to -9.3, hung inside intermediate!)
    addCutawayCylinder(casingGroup, 0.65, 0.56, 4.00, -7.30, 0x818cf8, 0.88);
    // 5. Эксплуатационная колонна (0 to -12.6, goes down to pay zone)
    addCutawayCylinder(casingGroup, 0.49, 0.41, 12.60, -6.30, 0x38bdf8, 0.78);

    // Bottom casing shoe / plug at y = -12.6
    const bottomPlug = new THREE.Mesh(new THREE.CylinderGeometry(0.50, 0.42, 0.18, 28), matDark);
    bottomPlug.position.y = -12.62;
    casingGroup.add(bottomPlug);

    // Horizontal wellbore section (кривой участок набора угла ниже ПЭД/ТМС + горизонтальный хвостовик на TVD 1700 м)
    const horizCurve = new THREE.CatmullRomCurve3([
      new THREE.Vector3(0.0, -12.16, -0.02),
      new THREE.Vector3(0.45, -12.22, -0.02),
      new THREE.Vector3(1.15, -12.24, -0.02),
      new THREE.Vector3(2.45, -12.24, -0.02),
      new THREE.Vector3(4.15, -12.24, -0.02),
      new THREE.Vector3(5.45, -12.24, -0.02)
    ]);
    const horizShell = new THREE.Mesh(
      new THREE.TubeGeometry(horizCurve, 44, 0.24, 16, false),
      new THREE.MeshStandardMaterial({ color: 0x38bdf8, roughness: 0.45, metalness: 0.7, transparent: true, opacity: 0.42, side: THREE.DoubleSide })
    );
    casingGroup.add(horizShell);

    // Perforation rings / slotted liner couplings along the horizontal leg
    for (let px = 1.35; px <= 5.25; px += 0.65) {
      const collar = new THREE.Mesh(new THREE.TorusGeometry(0.255, 0.022, 8, 20), matSteel);
      collar.rotation.y = Math.PI / 2;
      collar.position.set(px, -12.24, -0.02);
      casingGroup.add(collar);
      // Small radial inflow perforation ports top & bottom
      [-1, 1].forEach((dir) => {
        const port = new THREE.Mesh(new THREE.CylinderGeometry(0.022, 0.036, 0.24, 8), new THREE.MeshBasicMaterial({ color: 0xf59e0b, transparent: true, opacity: 0.72 }));
        port.position.set(px + 0.25, -12.24 + dir * 0.30, -0.02);
        casingGroup.add(port);
      });
    }

    // End shoe of horizontal liner (башмак хвостовика)
    const horizShoe = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.16, 0.22, 20), matDark);
    horizShoe.rotation.z = -Math.PI / 2;
    horizShoe.position.set(5.52, -12.24, -0.02);
    casingGroup.add(horizShoe);

    // Label plaque for horizontal section (TVD 1700 м) — clear of all strata labels
    const horizLabel = createStratumLabelMesh(
      'ГОРИЗОНТАЛЬНЫЙ СТВОЛ',
      'Перфор. хвостовик ниже ПЭД/ТМС',
      '1700 м',
      '#38bdf8',
      3.25,
      0.56
    );
    horizLabel.position.set(3.25, -11.45, 0.18);
    casingGroup.add(horizLabel);

    // Full cement sheath rings behind all 5 casings (крепится цементным камнем)
    const cementMat = new THREE.MeshStandardMaterial({ color: 0x78716c, roughness: 0.96, metalness: 0.0, side: THREE.DoubleSide, transparent: true, opacity: 0.36 });
    [
      [1.48, 1.55, -0.80],   // за направлением
      [1.18, 3.55, -1.80],   // за кондуктором
      [0.93, 6.35, -3.20],   // за промежуточной колонной
      [0.72, 3.95, -7.30],   // за потайной (летучкой)
      [0.54, 12.5, -6.30]    // за эксплуатационной колонной
    ].forEach(([r, h, y]) => {
      const cem = new THREE.Mesh(new THREE.CylinderGeometry(r, r, h, 24, 1, true, Math.PI * 0.5, Math.PI), cementMat);
      cem.position.y = y;
      casingGroup.add(cem);
    });

    // Башмаки обсадных колонн (casing shoes)
    const shoeMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, metalness: 0.85, roughness: 0.3, side: THREE.DoubleSide });
    [
      [1.38, -1.60], [1.08, -3.60], [0.84, -6.40], [0.65, -9.30], [0.49, -12.56]
    ].forEach(([r, y]) => {
      const shoe = new THREE.Mesh(new THREE.TorusGeometry(r, 0.036, 10, 28, Math.PI), shoeMat);
      shoe.rotation.x = Math.PI / 2;
      shoe.rotation.z = Math.PI;
      shoe.position.y = y;
      casingGroup.add(shoe);
    });

    // Подвеска потайной колонны (летучки) внутри промежуточной колонны (y = -5.32)
    const linerHanger = new THREE.Mesh(new THREE.TorusGeometry(0.68, 0.048, 12, 28, Math.PI), new THREE.MeshStandardMaterial({ color: 0xf59e0b, metalness: 0.78, roughness: 0.28 }));
    linerHanger.rotation.x = Math.PI / 2;
    linerHanger.rotation.z = Math.PI;
    linerHanger.position.y = -5.32;
    casingGroup.add(linerHanger);

    // Динамический уровень нефти (H дин) в затрубном пространстве (охлаждает ПЭД и ЭЦН!)
    const annFluidMat = new THREE.MeshStandardMaterial({
      color: 0x451a03, emissive: 0x78350f, emissiveIntensity: 0.22,
      transparent: true, opacity: 0.26, depthWrite: false, side: THREE.DoubleSide
    });
    const annFluid = new THREE.Mesh(new THREE.CylinderGeometry(0.39, 0.39, 6.45, 24, 1, true, Math.PI * 0.5, Math.PI), annFluidMat);
    annFluid.position.y = -9.32; // от забоя (-12.55) до H дин (-6.10)
    casingGroup.add(annFluid);
    const hDinRing = new THREE.Mesh(new THREE.TorusGeometry(0.39, 0.018, 8, 28), new THREE.MeshBasicMaterial({ color: 0xf59e0b }));
    hDinRing.rotation.x = Math.PI / 2;
    hDinRing.position.y = -6.10;
    casingGroup.add(hDinRing);
    const hDinPlate = addNameplate(casingGroup, [-1.22, -6.10, 0.28], 'H дин', 'уровень нефти', 0.68, 0.19);
    hDinPlate.material = new THREE.MeshBasicMaterial({ map: createNameplateTexture('H дин', 'уровень нефти', '#451a03', '#fde68a') });

    // Муфты эксплуатационной колонны (К5)
    const k5CouplingMat = new THREE.MeshStandardMaterial({ color: 0x0284c7, metalness: 0.72, roughness: 0.34, side: THREE.DoubleSide });
    [-1.5, -3.0, -4.5, -6.0, -7.5, -9.0, -10.5, -12.0].forEach((ky) => {
      const muf = new THREE.Mesh(new THREE.TorusGeometry(0.495, 0.024, 8, 28, Math.PI), k5CouplingMat);
      muf.rotation.x = Math.PI / 2;
      muf.rotation.z = Math.PI;
      muf.position.y = ky;
      casingGroup.add(muf);
    });

    // Пружинные центраторы эксплуатационной колонны
    const centMat = new THREE.MeshStandardMaterial({ color: 0xfacc15, metalness: 0.65, roughness: 0.35 });
    [-8.4, -10.2, -12.0].forEach((cy) => {
      const cRingTop = new THREE.Mesh(new THREE.TorusGeometry(0.51, 0.014, 6, 24, Math.PI), centMat);
      cRingTop.rotation.x = Math.PI / 2; cRingTop.rotation.z = Math.PI; cRingTop.position.y = cy + 0.16;
      casingGroup.add(cRingTop);
      const cRingBot = new THREE.Mesh(new THREE.TorusGeometry(0.51, 0.014, 6, 24, Math.PI), centMat);
      cRingBot.rotation.x = Math.PI / 2; cRingBot.rotation.z = Math.PI; cRingBot.position.y = cy - 0.16;
      casingGroup.add(cRingBot);
      [-0.53, 0.53].forEach((cx) => {
        const bow = new THREE.Mesh(new THREE.BoxGeometry(0.022, 0.34, 0.04), centMat);
        bow.position.set(cx, cy, -0.02);
        casingGroup.add(bow);
      });
    });

    // Стоп-кольцо (уровень цементного стакана) и обратный клапан ЦКОД над башмаком
    const stopRing = new THREE.Mesh(new THREE.TorusGeometry(0.42, 0.032, 10, 24, Math.PI), new THREE.MeshStandardMaterial({ color: 0xf59e0b, metalness: 0.7 }));
    stopRing.rotation.x = Math.PI / 2; stopRing.rotation.z = Math.PI; stopRing.position.y = -12.34;
    casingGroup.add(stopRing);

    // Кумулятивные перфорационные каналы, уходящие в продуктивный пласт (-11.2 to -12.25)
    const perfMat = new THREE.MeshStandardMaterial({ color: 0xf59e0b, emissive: 0xd97706, emissiveIntensity: 0.85, roughness: 0.3 });
    const perfGlowMat = new THREE.MeshBasicMaterial({ color: 0xfef08a, transparent: true, opacity: 0.55 });
    for (let y = -11.22; y >= -12.20; y -= 0.24) {
      [-1, 1].forEach((side) => {
        const ch = new THREE.Mesh(new THREE.CylinderGeometry(0.024, 0.048, 0.42, 10), perfMat);
        ch.rotation.z = side * (Math.PI / 2);
        ch.position.set(side * 0.68, y, -0.06);
        casingGroup.add(ch);
        const entry = new THREE.Mesh(new THREE.TorusGeometry(0.052, 0.012, 6, 14), perfGlowMat);
        entry.rotation.y = Math.PI / 2;
        entry.position.set(side * 0.49, y, -0.06);
        casingGroup.add(entry);
      });
    }

    // -------------------------------------------------------------------------
    // 7. Wellhead Christmas Tree (АФК Э6-80х80х21 ХЛ)
    // -------------------------------------------------------------------------
    const tree = new THREE.Group();
    scene.add(tree);

    // Устьевое основание и видимый выход обсадной трубы над землёй (как на чертеже)
    // Clean circular wellhead collar at ground line (matches official ВЧНГ blueprint & keeps cutaway open)
    const groundCollar = new THREE.Mesh(
      new THREE.CylinderGeometry(1.12, 1.18, 0.06, 36),
      new THREE.MeshStandardMaterial({ color: 0x646b72, roughness: 0.58, metalness: 0.55 })
    );
    groundCollar.position.y = 0.03;
    groundCollar.receiveShadow = true;
    tree.add(groundCollar);
    const riserPipe = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.44, 0.38, 32), matPipeShell);
    riserPipe.position.y = 0.21;
    tree.add(riserPipe);
    const riserStep = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.42, 0.24, 24), matPipeShell);
    riserStep.position.y = 0.50;
    tree.add(riserStep);

    // Поз. 15: Колонная головка ОКК1-35-146х219ХЛ (сужается ВНИЗ к трубе, расширяется ВВЕРХ к фланцу поз. 17!)
    const casingHead = new THREE.Mesh(new THREE.CylinderGeometry(0.70, 0.43, 0.68, 32), matPipeShell);
    casingHead.position.y = 0.92;
    casingHead.castShadow = true;
    tree.add(casingHead);
    // Левая малая заглушка/отвод на колонной головке (напротив поз. 5)
    const chLeftStub = new THREE.Mesh(new THREE.CylinderGeometry(0.085, 0.085, 0.22, 16), matSteel);
    chLeftStub.rotation.z = Math.PI / 2;
    chLeftStub.position.set(-0.52, 0.74, 0);
    tree.add(chLeftStub);
    const chLeftCap = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.06, 16), matDark);
    chLeftCap.rotation.z = Math.PI / 2;
    chLeftCap.position.set(-0.63, 0.74, 0);
    tree.add(chLeftCap);

    // Поз. 5: Задвижка на колонной головке
    addPipe(tree, [0.44, 0.74, 0], [1.85, 0.74, 0], 0.16);
    addFlangedJoint(tree, [0.76, 0.74, 0], 'x', 0.30, 8, 0.13);
    addValve(tree, [1.08, 0.74, 0], 'x', 'lowR');
    addFlangedJoint(tree, [1.40, 0.74, 0], 'x', 0.30, 8, 0.13);
    addGaugeWithKVD(tree, [1.76, 0.86, 0], 'low');
    addBRSPlug(tree, [1.82, 0.74, 0], 'low');

    // Поз. 17: Нижняя планшайба КП-280х21/280х35 — точная посадка без щелей и пересечений с гайками
    const chTopRing = new THREE.Mesh(new THREE.CylinderGeometry(0.70, 0.68, 0.10, 32), matSteel);
    chTopRing.position.y = 1.21;
    tree.add(chTopRing);
    addFlangedJoint(tree, [0, 1.30, 0], 'y', 1.00, 16, 0.22);
    const kpHood = new THREE.Mesh(new THREE.CylinderGeometry(0.49, 0.62, 0.24, 32), matRed);
    kpHood.position.y = 1.56;
    kpHood.castShadow = true;
    kpHood.receiveShadow = true;
    tree.add(kpHood);
    const kpStepRing = new THREE.Mesh(new THREE.CylinderGeometry(0.48, 0.49, 0.06, 32), matRed);
    kpStepRing.position.y = 1.71;
    kpStepRing.castShadow = true;
    tree.add(kpStepRing);
    // Центральный фланец на стыке катушки (17) и трубной головки (16 шпилек)
    addFlangedJoint(tree, [0, 1.86, 0], 'y', 0.78, 16, 0.16);
    // Накладная табличка на передней грани нижней планшайбы
    const kpPlateBg = new THREE.Mesh(new THREE.BoxGeometry(0.50, 0.17, 0.03), matDark);
    kpPlateBg.position.set(0, 1.30, 1.00);
    tree.add(kpPlateBg);
    addNameplate(tree, [0, 1.30, 1.02], 'КП-280х21/280х35', 'АО «ВЧНГ» · Поз. 17', 0.46, 0.14);

    // Кабельный ввод (КВ) — СТРОГО по ТУ п. 3: на планшайбе трубной головки (y=2.98),
    // перпендикулярно оси боковых задвижек, на стороне −Z (противоположной штурвалам!)
    const cableEntryGroup = new THREE.Group();
    cableEntryGroup.position.set(0, 2.98, -0.58);
    // Вертикальный корпус сальника кабельного ввода через фланец планшайбы
    const ceGland = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.13, 0.42, 16), matBrass);
    ceGland.position.set(0, 0.08, -0.02);
    cableEntryGroup.add(ceGland);
    const ceNut = new THREE.Mesh(new THREE.CylinderGeometry(0.145, 0.145, 0.08, 6), matDark);
    ceNut.position.set(0, 0.28, -0.02);
    cableEntryGroup.add(ceNut);
    const ceSideElbow = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.08, 0.24, 14), matDark);
    ceSideElbow.rotation.x = Math.PI / 2;
    ceSideElbow.position.set(0, 0.18, -0.14);
    cableEntryGroup.add(ceSideElbow);
    tree.add(cableEntryGroup);

    const midBody = new THREE.Mesh(new THREE.CylinderGeometry(0.49, 0.49, 1.12, 32), matPipeShell);
    midBody.position.y = 2.34;
    midBody.castShadow = true;
    tree.add(midBody);

    // Внутренняя крестовина трубной головки (разделяет нефть в НКТ и газ в затрубье!)
    const innerNktSleeve = new THREE.Mesh(
      new THREE.CylinderGeometry(0.20, 0.20, 2.75, 24),
      new THREE.MeshStandardMaterial({ color: 0xf59e0b, metalness: 0.6, roughness: 0.35, transparent: true, opacity: 0.26, depthWrite: false })
    );
    innerNktSleeve.position.y = 1.62;
    tree.add(innerNktSleeve);

    // Нижний герметичный пакер/уплотнение между НКТ и затрубьем (устье трубной головки)
    const hangerRingTop = new THREE.Mesh(new THREE.TorusGeometry(0.35, 0.065, 14, 28), matBrass);
    hangerRingTop.rotation.x = Math.PI / 2;
    hangerRingTop.position.y = 2.74;
    tree.add(hangerRingTop);
    const hangerDiscTop = new THREE.Mesh(new THREE.CylinderGeometry(0.47, 0.47, 0.07, 28), matDark);
    hangerDiscTop.position.y = 2.74;
    tree.add(hangerDiscTop);

    // Внутренние кольца жёсткости/направляющие крестовины (оставляют затрубье открытым к боковым отводам!)
    const hangerCollar = new THREE.Mesh(new THREE.CylinderGeometry(0.255, 0.255, 0.38, 24), matSteel);
    hangerCollar.position.y = 2.32;
    tree.add(hangerCollar);
    [-1, 1].forEach((side) => {
      // Hollow open-ended side-port nozzle collar (сквозное отверстие для выхода газа и нефти)
      const portPts = [
        new THREE.Vector2(0.165, -0.08),
        new THREE.Vector2(0.22, -0.08),
        new THREE.Vector2(0.195, 0.08),
        new THREE.Vector2(0.165, 0.08),
        new THREE.Vector2(0.165, -0.08)
      ];
      const portCollar = new THREE.Mesh(new THREE.LatheGeometry(portPts, 24), matSteel);
      portCollar.rotation.z = -side * (Math.PI / 2);
      portCollar.position.set(side * 0.47, 2.32, 0);
      tree.add(portCollar);
      const portRing = new THREE.Mesh(new THREE.TorusGeometry(0.185, 0.022, 10, 24), matDark);
      portRing.rotation.y = Math.PI / 2;
      portRing.position.set(side * 0.54, 2.32, 0);
      tree.add(portRing);
    });

    // Верхняя массивная планшайба (двойной фланцевый пакет по чертежу, 16 шпилек)
    const midBotRing = new THREE.Mesh(new THREE.CylinderGeometry(0.495, 0.505, 0.08, 32), matSteel);
    midBotRing.position.y = 2.02;
    tree.add(midBotRing);
    const midTopRing = new THREE.Mesh(new THREE.CylinderGeometry(0.55, 0.50, 0.08, 32), matSteel);
    midTopRing.position.y = 2.82;
    tree.add(midTopRing);
    addFlangedJoint(tree, [0, 2.99, 0], 'y', 0.88, 16, 0.15);
    const planMidRing = new THREE.Mesh(new THREE.CylinderGeometry(0.54, 0.54, 0.06, 32), matFlangeRingGasket);
    planMidRing.position.y = 3.14;
    tree.add(planMidRing);
    addFlangedJoint(tree, [0, 3.28, 0], 'y', 0.80, 16, 0.13);
    const upPlateBg = new THREE.Mesh(new THREE.BoxGeometry(0.48, 0.16, 0.03), matDark);
    upPlateBg.position.set(0, 2.99, 0.88);
    tree.add(upPlateBg);
    addNameplate(tree, [0, 2.99, 0.90], 'АФК Э6-80х80х21', 'АО «ВЧНГ» · УЭЦН', 0.44, 0.13);
    const planDome = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.52, 0.24, 32), matPipeShell);
    planDome.position.y = 3.51;
    planDome.castShadow = true;
    tree.add(planDome);
    const planNeck = new THREE.Mesh(new THREE.CylinderGeometry(0.23, 0.25, 0.08, 24), matSteel);
    planNeck.position.y = 3.64;
    tree.add(planNeck);

    // Правая средняя ветвь: Поз. 2.1 и 2.2
    addPipe(tree, [0.46, 2.32, 0], [2.88, 2.32, 0], 0.20);
    addFlangedJoint(tree, [0.92, 2.32, 0], 'x', 0.40, 8, 0.16);
    addValve(tree, [1.28, 2.32, 0], 'x', 'midR1');
    addGaugeWithKVD(tree, [1.72, 2.46, 0], 'mid');
    addFlangedJoint(tree, [2.06, 2.32, 0], 'x', 0.40, 8, 0.16);
    addValve(tree, [2.36, 2.32, 0], 'x', 'midR2');
    addFlangedJoint(tree, [2.68, 2.32, 0], 'x', 0.40, 8, 0.16);
    addBRSPlug(tree, [2.90, 2.32, 0], 'mid');

    // Вертикальный ствол
    addPipe(tree, [0, 3.28, 0], [0, 6.08, 0], 0.23);
    addFlangedJoint(tree, [0, 3.60, 0], 'y', 0.36, 8, 0.14);
    addValve(tree, [0, 3.84, 0], 'y', 'center');
    // Центральный верхний фланец (между задвижкой поз. 7 и крестовиной поз. 11)
    addFlangedJoint(tree, [0, 4.18, 0], 'y', 0.36, 8, 0.15);

    // Поз. 11: Крестовина
    const cross = new THREE.Group();
    cross.position.y = 4.65;
    const crossBlock = new THREE.Mesh(new RoundedBoxGeometry(0.62, 0.68, 0.62, 3, 0.045), matPipeShell);
    crossBlock.castShadow = true;
    cross.add(crossBlock);
    const stubH = new THREE.Mesh(new THREE.CylinderGeometry(0.23, 0.23, 0.78, 22), matPipeShell);
    stubH.rotation.z = Math.PI / 2;
    cross.add(stubH);
    const stubV = new THREE.Mesh(new THREE.CylinderGeometry(0.23, 0.23, 0.84, 22), matPipeShell);
    cross.add(stubV);
    tree.add(cross);
    // 4-сторонняя фланцевая обвязка крестовины (поз. 11) как на чертеже
    addFlangedJoint(tree, [0.42, 4.65, 0], 'x', 0.36, 8, 0.14);
    addFlangedJoint(tree, [-0.42, 4.65, 0], 'x', 0.36, 8, 0.14);

    addFlangedJoint(tree, [0, 5.18, 0], 'y', 0.36, 8, 0.14);
    addValve(tree, [0, 5.56, 0], 'y', 'lub');
    addFlangedJoint(tree, [0, 5.96, 0], 'y', 0.35, 8, 0.14);
    addSideKVD(tree, [0.22, 6.00, 0]);

    // Поз. 10: Лубрикатор
    const lub = new THREE.Mesh(new THREE.CylinderGeometry(0.105, 0.105, 0.94, 20), matPipeShell);
    lub.position.y = 6.52;
    tree.add(lub);
    const lubCap = new THREE.Group();
    lubCap.position.y = 7.00;
    const lubCapCyl = new THREE.Mesh(new THREE.CylinderGeometry(0.135, 0.135, 0.28, 20), matRed);
    lubCapCyl.castShadow = true;
    lubCapCyl.userData.isLubCap = true;
    lubCap.add(lubCapCyl);
    const lubCapHex = new THREE.Mesh(new THREE.CylinderGeometry(0.085, 0.085, 0.10, 6), matDark);
    lubCapHex.position.y = 0.18;
    lubCapHex.userData.isLubCap = true;
    lubCap.add(lubCapHex);
    tree.add(lubCap);
    interactiveLubCapMeshes.push(lubCapCyl, lubCapHex);

    // Правая верхняя (буферная) ветвь: Поз. 1.1 и 1.2
    addPipe(tree, [0.36, 4.65, 0], [2.88, 4.65, 0], 0.20);
    addFlangedJoint(tree, [0.90, 4.65, 0], 'x', 0.36, 8, 0.15);
    addValve(tree, [1.28, 4.65, 0], 'x', 'topR1');
    addGaugeWithKVD(tree, [1.72, 4.79, 0], 'top');
    addFlangedJoint(tree, [2.06, 4.65, 0], 'x', 0.36, 8, 0.15);
    addValve(tree, [2.36, 4.65, 0], 'x', 'topR2');
    addFlangedJoint(tree, [2.68, 4.65, 0], 'x', 0.36, 8, 0.15);
    addBRSPlug(tree, [2.90, 4.65, 0], 'top');

    // Левая верхняя (линейная) ветвь: Поз. 3 + Поз. 14
    addPipe(tree, [-0.36, 4.65, 0], [-2.20, 4.65, 0], 0.20);
    addFlangedJoint(tree, [-0.84, 4.65, 0], 'x', 0.36, 8, 0.15);
    addValve(tree, [-1.15, 4.65, 0], 'x', 'lin');
    addFlangedJoint(tree, [-1.46, 4.65, 0], 'x', 0.36, 8, 0.15);
    const chokeKnob = addChoke(tree, [-1.86, 4.65, 0]);
    addElbow(tree, [-2.20, 4.30, 0], 0.20, 0.35, Math.PI / 2, matPipeShell);
    addPipe(tree, [-2.55, 4.30, 0], [-2.55, 1.47, 0], 0.20);

    // Поз. 4: Затрубная задвижка (в линию)
    addPipe(tree, [-0.46, 2.32, 0], [-2.55, 2.32, 0], 0.20);
    addFlangedJoint(tree, [-1.06, 2.32, 0], 'x', 0.40, 8, 0.16);
    addValve(tree, [-1.38, 2.32, 0], 'x', 'annLine');
    addFlangedJoint(tree, [-1.70, 2.32, 0], 'x', 0.40, 8, 0.16);

    const teeMid = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.25, 0.56, 24), matPipeShell);
    teeMid.position.set(-2.55, 2.32, 0);
    teeMid.castShadow = true;
    tree.add(teeMid);

    // 7a. Пробоотборник (Поз. 13)
    const samplerGroup = new THREE.Group();
    samplerGroup.position.set(-2.55, 3.55, 0);
    tree.add(samplerGroup);
    const sampNeck = new THREE.Mesh(new THREE.CylinderGeometry(0.055, 0.055, 0.58, 16), matSteel);
    sampNeck.rotation.z = Math.PI / 2;
    sampNeck.position.set(-0.34, 0, 0);
    samplerGroup.add(sampNeck);
    const sampBody = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.09, 0.18, 18), matBrass);
    sampBody.position.set(-0.66, 0, 0);
    sampBody.userData.isSampler = true;
    samplerGroup.add(sampBody);
    interactiveSamplerMeshes.push(sampBody);
    const sampHandle = new THREE.Group();
    sampHandle.position.set(-0.66, 0.11, 0);
    const sampStem = new THREE.Mesh(new THREE.CylinderGeometry(0.02, 0.02, 0.12, 10), matDark);
    sampStem.position.y = 0.04;
    sampHandle.add(sampStem);
    const sampLever = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.032, 0.05), matRed);
    sampLever.position.set(-0.08, 0.10, 0);
    sampLever.userData.isSampler = true;
    sampHandle.add(sampLever);
    samplerGroup.add(sampHandle);
    interactiveSamplerMeshes.push(sampLever);
    const sampSpout = new THREE.Mesh(new THREE.CylinderGeometry(0.032, 0.028, 0.24, 12), matDark);
    sampSpout.position.set(-0.66, -0.17, 0);
    samplerGroup.add(sampSpout);
    const bottleGlass = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.42, 24), matGlass);
    bottleGlass.position.set(-0.66, -0.64, 0);
    samplerGroup.add(bottleGlass);
    const bottleRim = new THREE.Mesh(new THREE.TorusGeometry(0.14, 0.014, 10, 24), matDark);
    bottleRim.rotation.x = Math.PI / 2;
    bottleRim.position.set(-0.66, -0.43, 0);
    samplerGroup.add(bottleRim);
    const bottleBase = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.15, 0.03, 24), matDark);
    bottleBase.position.set(-0.66, -0.86, 0);
    samplerGroup.add(bottleBase);
    const bottleFluid = new THREE.Mesh(new THREE.CylinderGeometry(0.125, 0.125, 1.0, 20), matOil);
    bottleFluid.position.set(-0.66, -0.84, 0);
    bottleFluid.scale.set(1, 0.001, 1);
    samplerGroup.add(bottleFluid);
    const shelf = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.025, 0.30), matDark);
    shelf.position.set(-0.56, -0.88, 0);
    samplerGroup.add(shelf);
    const bracket = new THREE.Mesh(new THREE.BoxGeometry(0.03, 0.40, 0.08), matDark);
    bracket.position.set(-0.39, -0.68, 0);
    samplerGroup.add(bracket);

    // 7b. Ввертной (резьбовой) шариковый обратный клапан (Поз. 8) — корпус внутри манифольда, снаружи только пружина и вороток
    const checkValveGroup = new THREE.Group();
    checkValveGroup.position.set(-2.55, 2.32, 0);
    tree.add(checkValveGroup);

    // Threaded socket flush with the manifold tee wall
    const cvBoss = new THREE.Mesh(new THREE.CylinderGeometry(0.175, 0.185, 0.12, 24), matDark);
    cvBoss.rotation.z = Math.PI / 2;
    cvBoss.position.set(-0.14, 0, 0);
    checkValveGroup.add(cvBoss);

    // Long external threaded body seated INSIDE the manifold bore (visible in cutaway)
    const cvChamber = new THREE.Mesh(new THREE.CylinderGeometry(0.128, 0.128, 0.42, 24), matGlass);
    cvChamber.rotation.z = Math.PI / 2;
    cvChamber.position.set(-0.02, 0, 0);
    checkValveGroup.add(cvChamber);

    // Internal machined threads inside manifold bore
    const matThreadDark = new THREE.MeshStandardMaterial({ color: 0x4b5563, metalness: 0.85, roughness: 0.34 });
    const matThreadLight = new THREE.MeshStandardMaterial({ color: 0x9ca3af, metalness: 0.88, roughness: 0.26 });
    for (let ti = 0; ti < 7; ti++) {
      const tx = 0.10 - ti * 0.044;
      const ridge = new THREE.Mesh(
        new THREE.TorusGeometry(0.129, 0.010, 8, 18, Math.PI * 1.15),
        ti % 2 === 0 ? matThreadLight : matThreadDark
      );
      ridge.rotation.set(0, Math.PI / 2, Math.PI * 0.42);
      ridge.position.set(tx, 0, 0);
      checkValveGroup.add(ridge);
    }

    // Status LED ring right at manifold collar edge
    const cvStatusMat = new THREE.MeshStandardMaterial({ color: 0x10b981, emissive: 0x10b981, emissiveIntensity: 0.9, roughness: 0.25 });
    const cvStatusRing = new THREE.Mesh(new THREE.TorusGeometry(0.148, 0.016, 10, 24), cvStatusMat);
    cvStatusRing.rotation.y = Math.PI / 2;
    cvStatusRing.position.set(-0.21, 0, 0);
    checkValveGroup.add(cvStatusRing);

    // Machined conical ball seat INSIDE manifold
    const cvSeat = new THREE.Mesh(new THREE.TorusGeometry(0.088, 0.022, 12, 24), matDark);
    cvSeat.rotation.y = Math.PI / 2;
    cvSeat.position.set(0.08, 0, 0);
    checkValveGroup.add(cvSeat);

    // Compact protruding spring sleeve (только пружина и вороток торчат снаружи)
    const cvNeckGlass = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.36, 20), matGlass);
    cvNeckGlass.rotation.z = Math.PI / 2;
    cvNeckGlass.position.set(-0.38, 0, 0);
    checkValveGroup.add(cvNeckGlass);

    // External helical spring visible right outside the manifold port
    const springMesh = new THREE.Mesh(createHelicalSpringGeometry(0.072, 0.48, 6, 0.016), matSteel);
    springMesh.position.set(-0.56, 0, 0);
    checkValveGroup.add(springMesh);

    // Outer hex wrench collar & T-handle / knob (вороток)
    const cvHexNut = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.15, 0.09, 6), matSteel);
    cvHexNut.rotation.z = Math.PI / 2;
    cvHexNut.position.set(-0.58, 0, 0);
    checkValveGroup.add(cvHexNut);

    const cvCap = new THREE.Mesh(new THREE.CylinderGeometry(0.085, 0.105, 0.07, 18), matDark);
    cvCap.rotation.z = Math.PI / 2;
    cvCap.position.set(-0.65, 0, 0);
    checkValveGroup.add(cvCap);

    // Crossbar handle (вороток)
    const cvHandle = new THREE.Mesh(new THREE.CylinderGeometry(0.018, 0.018, 0.32, 12), matRed);
    cvHandle.position.set(-0.69, 0, 0);
    checkValveGroup.add(cvHandle);

    // Animated ball assembly seated INSIDE the manifold
    const poppetGroup = new THREE.Group();
    poppetGroup.position.set(0.04, 0, 0);
    const checkBall = new THREE.Mesh(
      new THREE.SphereGeometry(0.094, 24, 20),
      new THREE.MeshStandardMaterial({ color: 0xd9a441, metalness: 0.9, roughness: 0.16 })
    );
    checkBall.position.x = -0.02;
    poppetGroup.add(checkBall);
    const ballGuide = new THREE.Mesh(new THREE.CylinderGeometry(0.070, 0.058, 0.032, 18), matSteel);
    ballGuide.rotation.z = Math.PI / 2;
    ballGuide.position.x = -0.10;
    poppetGroup.add(ballGuide);
    checkValveGroup.add(poppetGroup);

    // Register clickable meshes so user can toggle Pos. 8 directly in 3D
    [cvBoss, cvChamber, cvNeckGlass, cvHexNut, cvCap, cvHandle, cvStatusRing, checkBall, ballGuide].forEach((m) => {
      m.userData.isCheckValve = true;
      interactiveCheckValveMeshes.push(m);
    });

    addFlangedJoint(tree, [-2.55, 1.72, 0], 'y', 0.38, 8, 0.15);
    addElbow(tree, [-2.90, 1.47, 0], 0.20, 0.35, -Math.PI / 2, matPipeShell);
    addPipe(tree, [-2.90, 1.12, 0], [-4.25, 1.12, 0], 0.20);
    // Манометр Pлин (с КВД) на выкидной линии НА ГЗУ (по схеме УЭЦН)
    addGaugeWithKVD(tree, [-3.58, 1.24, 0], 'line');
    addNameplate(tree, [-4.32, 1.56, 0.15], 'НА ГЗУ', 'Выкидная линия', 0.36, 0.12);

    // Визуальные отложения для имитации АСПО (тёмный парафин) и гидратов (лёд в ШДФ)
    const aspoGroup = new THREE.Group();
    aspoGroup.visible = false;
    const matAspo = new THREE.MeshStandardMaterial({ color: 0x2b1d12, roughness: 0.92, metalness: 0.05 });
    const aspoChoke = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.18, 0.32, 16), matAspo);
    aspoChoke.rotation.z = Math.PI / 2;
    aspoChoke.position.set(-1.86, 4.65, 0);
    aspoGroup.add(aspoChoke);
    [4.42, 4.88, -0.8, -1.6, -2.6].forEach((ay) => {
      const ring = new THREE.Mesh(new THREE.TorusGeometry(ay > 0 ? 0.16 : 0.12, 0.048, 8, 18), matAspo);
      ring.rotation.x = Math.PI / 2;
      ring.position.y = ay;
      aspoGroup.add(ring);
    });
    scene.add(aspoGroup);

    const hydrateGroup = new THREE.Group();
    hydrateGroup.visible = false;
    const matIce = new THREE.MeshPhysicalMaterial({ color: 0xbae6fd, emissive: 0x38bdf8, emissiveIntensity: 0.35, transparent: true, opacity: 0.85, roughness: 0.15 });
    const icePlug = new THREE.Mesh(new THREE.CylinderGeometry(0.21, 0.21, 0.38, 16), matIce);
    icePlug.rotation.z = Math.PI / 2;
    icePlug.position.set(-1.86, 4.65, 0);
    hydrateGroup.add(icePlug);
    scene.add(hydrateGroup);

    // -------------------------------------------------------------------------
    // 8. Surface Equipment: Станция управления (СУ) + Трансформатор (ТМПН)
    // -------------------------------------------------------------------------
    const surfaceGroup = new THREE.Group();
    scene.add(surfaceGroup);

    // Станция управления (СУ) at x = 3.65, z = -2.55
    const suGroup = new THREE.Group();
    suGroup.position.set(3.65, 0, -2.55);
    surfaceGroup.add(suGroup);

    const suBase = new THREE.Mesh(new THREE.BoxGeometry(1.45, 0.22, 1.05), matDark);
    suBase.position.y = 0.11;
    suGroup.add(suBase);
    const suCab = new THREE.Mesh(new THREE.BoxGeometry(1.32, 2.25, 0.90), matCabinet);
    suCab.position.y = 1.34;
    suCab.castShadow = true;
    suCab.userData.openSuModal = true;
    suGroup.add(suCab);
    interactiveSuButtons.push(suCab);
    const suRoof = new THREE.Mesh(new THREE.BoxGeometry(1.44, 0.10, 1.04), matDark);
    suRoof.position.y = 2.50;
    suGroup.add(suRoof);

    // Status beacons on top of SU
    const beaconRunMat = new THREE.MeshStandardMaterial({ color: 0x10b981, emissive: 0x10b981, emissiveIntensity: 1.4 });
    const beaconRun = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, 0.12, 14), beaconRunMat);
    beaconRun.position.set(-0.32, 2.61, 0.22);
    suGroup.add(beaconRun);

    const beaconStopMat = new THREE.MeshStandardMaterial({ color: 0xef4444, emissive: 0x7f1d1d, emissiveIntensity: 0.2 });
    const beaconStop = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, 0.12, 14), beaconStopMat);
    beaconStop.position.set(0.32, 2.61, 0.22);
    suGroup.add(beaconStop);

    // Ammeter screen on cabinet door
    const ammFrame = new THREE.Mesh(new THREE.BoxGeometry(0.58, 0.58, 0.05), matDark);
    ammFrame.position.set(0.24, 1.72, 0.46);
    suGroup.add(ammFrame);
    const ammFace = new THREE.Mesh(new THREE.PlaneGeometry(0.50, 0.50), new THREE.MeshBasicMaterial({ map: createAmmeterTexture() }));
    ammFace.position.set(0.24, 1.72, 0.49);
    suGroup.add(ammFace);
    const ammNeedlePivot = new THREE.Group();
    ammNeedlePivot.position.set(0.24, 1.59, 0.50);
    const ammNeedle = new THREE.Mesh(new THREE.BoxGeometry(0.016, 0.24, 0.01), new THREE.MeshBasicMaterial({ color: 0xdc2626 }));
    ammNeedle.position.y = 0.11;
    ammNeedlePivot.add(ammNeedle);
    suGroup.add(ammNeedlePivot);

    // Clickable Start / Stop buttons on SU door
    const btnStartMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.075, 0.075, 0.06, 16), new THREE.MeshStandardMaterial({ color: 0x16a34a, emissive: 0x15803d, emissiveIntensity: 0.6 }));
    btnStartMesh.rotation.x = Math.PI / 2;
    btnStartMesh.position.set(-0.34, 1.82, 0.47);
    btnStartMesh.userData.suAction = 'start';
    suGroup.add(btnStartMesh);
    interactiveSuButtons.push(btnStartMesh);

    const btnStopMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.075, 0.075, 0.06, 16), new THREE.MeshStandardMaterial({ color: 0xdc2626, emissive: 0x991b1b, emissiveIntensity: 0.4 }));
    btnStopMesh.rotation.x = Math.PI / 2;
    btnStopMesh.position.set(-0.34, 1.58, 0.47);
    btnStopMesh.userData.suAction = 'stop';
    suGroup.add(btnStopMesh);
    interactiveSuButtons.push(btnStopMesh);

    // High-voltage warning triangle on SU
    const hvSignMat = new THREE.MeshBasicMaterial({ map: createHVSignTexture(), transparent: true });
    const hvSu = new THREE.Mesh(new THREE.PlaneGeometry(0.32, 0.32), hvSignMat);
    hvSu.position.set(-0.30, 1.02, 0.46);
    suGroup.add(hvSu);
    addNameplate(suGroup, [0, 2.26, 0.46], 'СУ УЭЦН (ЧРП)', 'АО «ВЧНГ» · 380В/2кВ', 0.86, 0.22);

    // Трансформатор ТМПН at x = 5.65, z = -2.55
    const trGroup = new THREE.Group();
    trGroup.position.set(5.65, 0, -2.55);
    surfaceGroup.add(trGroup);

    const trBase = new THREE.Mesh(new THREE.BoxGeometry(1.75, 0.22, 1.25), matDark);
    trBase.position.y = 0.11;
    trGroup.add(trBase);
    const trTank = new THREE.Mesh(new THREE.BoxGeometry(1.48, 1.72, 1.02), matTransformer);
    trTank.position.y = 1.08;
    trTank.castShadow = true;
    trGroup.add(trTank);
    const trLid = new THREE.Mesh(new THREE.BoxGeometry(1.62, 0.12, 1.16), matDark);
    trLid.position.y = 1.98;
    trGroup.add(trLid);

    // Radiator cooling fins
    for (let i = -3; i <= 3; i++) {
      const finF = new THREE.Mesh(new THREE.BoxGeometry(0.05, 1.25, 0.16), matDark);
      finF.position.set(i * 0.19, 1.12, 0.56);
      trGroup.add(finF);
      const finB = new THREE.Mesh(new THREE.BoxGeometry(0.05, 1.25, 0.16), matDark);
      finB.position.set(i * 0.19, 1.12, -0.56);
      trGroup.add(finB);
    }

    // 3 Ceramic HV Insulators on top of transformer
    [-0.44, 0, 0.44].forEach((ix) => {
      const insBase = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.11, 0.10, 14), matDark);
      insBase.position.set(ix, 2.09, 0);
      trGroup.add(insBase);
      for (let d = 0; d < 4; d++) {
        const disc = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.08, 0.08, 16), matCeramic);
        disc.position.set(ix, 2.18 + d * 0.095, 0);
        trGroup.add(disc);
      }
      const cap = new THREE.Mesh(new THREE.CylinderGeometry(0.035, 0.035, 0.14, 10), matBrass);
      cap.position.set(ix, 2.58, 0);
      trGroup.add(cap);
    });

    const hvTr = new THREE.Mesh(new THREE.PlaneGeometry(0.42, 0.42), hvSignMat);
    hvTr.position.set(0, 1.25, 0.66);
    trGroup.add(hvTr);
    addNameplate(trGroup, [0, 0.66, 0.66], 'ТМПН-250/3', 'Повыш. трансформатор', 0.90, 0.22);

    // Armored orange power cable: ТМПН -> СУ -> Кабельный ввод (-Z) -> Вниз вдоль НКТ до ПЭД!
    const cableCurveTrToSu = new THREE.CatmullRomCurve3([
      new THREE.Vector3(4.92, 1.65, -2.55),
      new THREE.Vector3(4.62, 1.22, -2.55),
      new THREE.Vector3(4.32, 1.48, -2.55)
    ]);
    surfaceGroup.add(new THREE.Mesh(new THREE.TubeGeometry(cableCurveTrToSu, 24, 0.032, 10, false), matCable));

    const cableCurveSuToWell = new THREE.CatmullRomCurve3([
      new THREE.Vector3(2.98, 0.92, -2.55),
      new THREE.Vector3(2.35, 0.14, -2.55),
      new THREE.Vector3(0.35, 0.14, -1.95),
      new THREE.Vector3(0.0, 0.65, -1.35),
      new THREE.Vector3(0.0, 2.35, -1.20),
      new THREE.Vector3(0.0, 3.16, -0.98),
      new THREE.Vector3(0.0, 3.16, -0.60)
    ]);
    surfaceGroup.add(new THREE.Mesh(new THREE.TubeGeometry(cableCurveSuToWell, 64, 0.036, 10, false), matCable));

    // Downhole flat power cable strapped along the tubing (НКТ) down to ПЭД
    const downCableCurve = new THREE.CatmullRomCurve3([
      new THREE.Vector3(0.0, 3.16, -0.60),
      new THREE.Vector3(0.0, 2.75, -0.58),
      new THREE.Vector3(-0.08, 2.25, -0.34),
      new THREE.Vector3(-0.18, 1.30, -0.26),
      new THREE.Vector3(-0.20, 0.0, -0.18),
      new THREE.Vector3(-0.20, -2.5, -0.16),
      new THREE.Vector3(-0.20, -6.5, -0.16),
      new THREE.Vector3(-0.20, -9.9, -0.16),
      new THREE.Vector3(-0.23, -10.52, -0.12),
      new THREE.Vector3(-0.21, -10.82, -0.10)
    ]);
    const downCableMesh = new THREE.Mesh(new THREE.TubeGeometry(downCableCurve, 64, 0.028, 8, false), matCable);
    scene.add(downCableMesh);

    // -------------------------------------------------------------------------
    // 9. Downhole ESP Assembly (УЭЦН) — detailed cutaway per notes 1000042621.jpg
    // -------------------------------------------------------------------------
    const espGroup = new THREE.Group();
    scene.add(espGroup);

    function addEspLabel(y, side, line1, line2) {
      const xDir = side === 'left' ? -1 : 1;
      // Thin horizontal leader tick
      const tick = new THREE.Mesh(
        new THREE.CylinderGeometry(0.012, 0.012, 0.56, 8),
        new THREE.MeshBasicMaterial({ color: 0x38bdf8 })
      );
      tick.rotation.z = Math.PI / 2;
      tick.position.set(xDir * 0.54, y, 0.28);
      espGroup.add(tick);

      const plate = addNameplate(espGroup, [xDir * 1.22, y, 0.30], line1, line2, 0.84, 0.22);
      plate.material = new THREE.MeshBasicMaterial({
        map: createNameplateTexture(line1, line2, '#0b1220', '#f8fafc')
      });
      return plate;
    }

    const nktMat = new THREE.MeshStandardMaterial({ color: 0xcbd5e1, metalness: 0.72, roughness: 0.34, transparent: true, opacity: 0.30, depthWrite: false });
    casingShellMaterials.push(nktMat);

    // Main tubing string (НКТ) from wellhead down to catching head (ловильная головка)
    addPipe(espGroup, [0, 0.25, 0], [0, -7.28, 0], 0.145, nktMat);

    // Cable clamps (клямсы/пояса крепления плоского кабеля вдоль НКТ и УЭЦН)
    const clampMat = new THREE.MeshStandardMaterial({ color: 0x475569, metalness: 0.85, roughness: 0.3 });
    [-0.9, -1.7, -2.8, -3.9, -5.0, -6.2, -6.9, -7.8, -8.8, -9.8].forEach((cy) => {
      const clamp = new THREE.Mesh(new THREE.TorusGeometry(cy < -7.4 ? 0.235 : 0.162, 0.016, 8, 22), clampMat);
      clamp.rotation.x = Math.PI / 2;
      clamp.position.y = cy;
      espGroup.add(clamp);
    });

    // Сбивной (сливной) клапан (y = -2.25)
    const drainValve = new THREE.Mesh(new THREE.CylinderGeometry(0.185, 0.185, 0.32, 20), matRed);
    drainValve.position.y = -2.25;
    espGroup.add(drainValve);
    addEspLabel(-2.25, 'right', 'Сбивной клап.', 'сливной в НКТ');

    // ШУ — Шламоуловитель (y = -3.40) with visible sand/impurities pocket inside cutaway
    const sandTrapGlass = new THREE.Mesh(new THREE.CylinderGeometry(0.20, 0.20, 0.48, 22), matGlass);
    sandTrapGlass.position.y = -3.40;
    espGroup.add(sandTrapGlass);
    const sandCapTop = new THREE.Mesh(new THREE.CylinderGeometry(0.21, 0.21, 0.07, 22), matRed);
    sandCapTop.position.y = -3.16;
    espGroup.add(sandCapTop);
    const sandCapBot = new THREE.Mesh(new THREE.CylinderGeometry(0.21, 0.21, 0.07, 22), matRed);
    sandCapBot.position.y = -3.64;
    espGroup.add(sandCapBot);
    const sandRing = new THREE.Mesh(new THREE.CylinderGeometry(0.175, 0.175, 0.20, 20), new THREE.MeshStandardMaterial({ color: 0xb45309, roughness: 0.9 }));
    sandRing.position.y = -3.48;
    espGroup.add(sandRing);
    addEspLabel(-3.40, 'left', 'ШУ (шламоулов.)', 'мех. примеси');

    // ШОК — Шаровой обратный клапан (y = -4.50) with animated brass ball
    const shokBody = new THREE.Mesh(new THREE.CylinderGeometry(0.195, 0.195, 0.46, 22), matGlass);
    shokBody.position.y = -4.50;
    espGroup.add(shokBody);
    const shokTopRing = new THREE.Mesh(new THREE.TorusGeometry(0.195, 0.025, 10, 22), matRed);
    shokTopRing.rotation.x = Math.PI / 2;
    shokTopRing.position.y = -4.28;
    espGroup.add(shokTopRing);
    const shokSeat = new THREE.Mesh(new THREE.TorusGeometry(0.12, 0.028, 10, 22), matDark);
    shokSeat.rotation.x = Math.PI / 2;
    shokSeat.position.y = -4.64;
    espGroup.add(shokSeat);
    const shokBall = new THREE.Mesh(new THREE.SphereGeometry(0.112, 20, 16), matBrass);
    shokBall.position.y = -4.46;
    espGroup.add(shokBall);
    addEspLabel(-4.50, 'right', 'ШОК', 'шаровой обр. клап.');

    // Тарельчатый клапан (y = -5.58)
    const discValve = new THREE.Mesh(new THREE.CylinderGeometry(0.19, 0.19, 0.26, 20), matRed);
    discValve.position.y = -5.58;
    espGroup.add(discValve);
    addEspLabel(-5.58, 'left', 'Тарельчатый', 'клапан НКТ');

    // Ловильная головка (y = -7.45)
    const fishHead = new THREE.Mesh(new THREE.CylinderGeometry(0.20, 0.23, 0.30, 20), matRed);
    fishHead.position.y = -7.45;
    espGroup.add(fishHead);
    addEspLabel(-7.45, 'right', 'Ловильная гол.', 'крепление к НКТ');

    // Многосекционный насос ЭЦН (2 секции + осевая опора + фланцевые стыки + защитные рёбра)
    const pumpShellUpper = new THREE.Mesh(new THREE.CylinderGeometry(0.23, 0.23, 0.72, 24), matGlass);
    pumpShellUpper.position.y = -8.02;
    espGroup.add(pumpShellUpper);
    const pumpHeadFlange = new THREE.Mesh(new THREE.CylinderGeometry(0.255, 0.255, 0.08, 24), matDark);
    pumpHeadFlange.position.y = -7.64;
    espGroup.add(pumpHeadFlange);
    const pumpFlangeMid = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.26, 0.11, 24), matDark);
    pumpFlangeMid.position.y = -8.42;
    espGroup.add(pumpFlangeMid);
    for (let b = 0; b < 6; b++) {
      const ba = (b / 6) * Math.PI * 2;
      const bolt = new THREE.Mesh(new THREE.CylinderGeometry(0.014, 0.014, 0.15, 6), matSteel);
      bolt.position.set(Math.cos(ba) * 0.235, -8.42, Math.sin(ba) * 0.235);
      espGroup.add(bolt);
    }
    const pumpShellLower = new THREE.Mesh(new THREE.CylinderGeometry(0.23, 0.23, 0.72, 24), matGlass);
    pumpShellLower.position.y = -8.82;
    espGroup.add(pumpShellLower);
    // Осевая опора (подпятник) под нижней секцией ЭЦН
    const thrustBearing = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.25, 0.10, 22), matBrass);
    thrustBearing.position.y = -9.22;
    espGroup.add(thrustBearing);
    // Боковые рёбра/направляющие корпуса (не перекрывают вид на вращающиеся ступени!)
    [-0.225, 0.225].forEach((rx) => {
      const rib = new THREE.Mesh(new THREE.BoxGeometry(0.022, 1.54, 0.045), matDark);
      rib.position.set(rx, -8.42, -0.04);
      espGroup.add(rib);
    });
    // Защитный протектор кабельного удлинителя вдоль насоса (левый бок)
    const cableGuard = new THREE.Mesh(new THREE.BoxGeometry(0.06, 2.25, 0.08), matDark);
    cableGuard.position.set(-0.245, -8.65, -0.14);
    espGroup.add(cableGuard);

    const espRotorGroup = new THREE.Group();
    espGroup.add(espRotorGroup);

    const pumpShaft = new THREE.Mesh(new THREE.CylinderGeometry(0.038, 0.038, 3.85, 14), matSteel);
    pumpShaft.position.y = -9.45;
    espRotorGroup.add(pumpShaft);

    for (let i = 0; i < 10; i++) {
      const sy = -7.76 - i * 0.145;
      if (Math.abs(sy + 8.42) < 0.06) continue;
      // Рабочее колесо (латунь)
      const imp = new THREE.Mesh(new THREE.CylinderGeometry(0.185, 0.145, 0.055, 16), matBrass);
      imp.position.y = sy;
      espRotorGroup.add(imp);
      const blade1 = new THREE.Mesh(new THREE.BoxGeometry(0.35, 0.032, 0.048), matSteel);
      blade1.position.y = sy;
      blade1.rotation.y = i * 0.55;
      espRotorGroup.add(blade1);
      const blade2 = new THREE.Mesh(new THREE.BoxGeometry(0.35, 0.032, 0.048), matBrass);
      blade2.position.y = sy;
      blade2.rotation.y = i * 0.55 + Math.PI / 2;
      espRotorGroup.add(blade2);
      // Направляющий аппарат (стальное кольцо)
      const diffRing = new THREE.Mesh(new THREE.TorusGeometry(0.205, 0.014, 8, 22), matSteel);
      diffRing.rotation.x = Math.PI / 2;
      diffRing.position.y = sy - 0.05;
      espGroup.add(diffRing);
    }
    addEspLabel(-8.42, 'left', 'Насос ЭЦН', 'ступени / секции');

    // Газосепаратор (y = -9.25 to -9.85) with spinning cyan helical blades + side gas vents
    const gasSepShell = new THREE.Mesh(new THREE.CylinderGeometry(0.23, 0.23, 0.58, 22), matGlass);
    gasSepShell.position.y = -9.55;
    espGroup.add(gasSepShell);
    [-0.23, 0.23].forEach((gx) => {
      const vent = new THREE.Mesh(new THREE.CylinderGeometry(0.035, 0.035, 0.08, 10), new THREE.MeshBasicMaterial({ color: 0x22d3ee }));
      vent.rotation.z = Math.PI / 2;
      vent.position.set(gx, -9.38, 0.05);
      espGroup.add(vent);
    });
    for (let k = 0; k < 4; k++) {
      const sepFin = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.042, 0.075), new THREE.MeshStandardMaterial({ color: 0x06b6d4, emissive: 0x0891b2, emissiveIntensity: 0.65 }));
      sepFin.position.y = -9.36 - k * 0.12;
      sepFin.rotation.y = k * 0.8;
      espRotorGroup.add(sepFin);
    }
    addEspLabel(-9.55, 'right', 'Газосепаратор', 'лопасти + сброс газа');

    // Приёмная сетка (y = -9.90 to -10.22)
    const intakeScreen = new THREE.Mesh(new THREE.CylinderGeometry(0.22, 0.22, 0.30, 18), new THREE.MeshStandardMaterial({ color: 0x64748b, wireframe: true }));
    intakeScreen.position.y = -10.05;
    espGroup.add(intakeScreen);
    const intakeCore = new THREE.Mesh(new THREE.CylinderGeometry(0.135, 0.135, 0.30, 18), matDark);
    intakeCore.position.y = -10.05;
    espGroup.add(intakeCore);
    addEspLabel(-10.05, 'left', 'Приёмная сетка', 'вход пласт. жидк.');

    // Гидрозащита / протектор (y = -10.24 to -10.80) — cutaway chambers + cable box
    const protGlass = new THREE.Mesh(new THREE.CylinderGeometry(0.215, 0.215, 0.54, 22), new THREE.MeshStandardMaterial({ color: 0x475569, metalness: 0.72, roughness: 0.3, transparent: true, opacity: 0.45 }));
    protGlass.position.y = -10.52;
    espGroup.add(protGlass);
    [-10.35, -10.52, -10.69].forEach((py) => {
      const sealRing = new THREE.Mesh(new THREE.CylinderGeometry(0.19, 0.19, 0.05, 18), matBrass);
      sealRing.position.y = py;
      espGroup.add(sealRing);
    });
    const pedCableBox = new THREE.Mesh(new THREE.BoxGeometry(0.13, 0.24, 0.13), matBrass);
    pedCableBox.position.set(-0.22, -10.52, -0.08);
    espGroup.add(pedCableBox);
    addEspLabel(-10.52, 'right', 'Гидрозащита', 'протектор + КВ ПЭД');

    // ПЭД (погружной электродвигатель + разрез статор/ротор) (y = -10.84 to -11.68)
    const pedOuter = new THREE.Mesh(new THREE.CylinderGeometry(0.225, 0.225, 0.84, 24), new THREE.MeshStandardMaterial({ color: 0x2563eb, metalness: 0.65, roughness: 0.3, transparent: true, opacity: 0.48 }));
    pedOuter.position.y = -11.26;
    espGroup.add(pedOuter);
    // Видимый ротор (вращается внутри ПЭД!)
    const pedRotor = new THREE.Mesh(new THREE.CylinderGeometry(0.135, 0.135, 0.72, 18), new THREE.MeshStandardMaterial({ color: 0xf59e0b, metalness: 0.82, roughness: 0.28 }));
    pedRotor.position.y = -11.26;
    espRotorGroup.add(pedRotor);
    const pedStripe = new THREE.Mesh(new THREE.CylinderGeometry(0.23, 0.23, 0.07, 24), matBrass);
    pedStripe.position.y = -11.26;
    espGroup.add(pedStripe);
    addEspLabel(-11.26, 'left', 'ПЭД (мотор)', 'статор + ротор');

    // Компенсатор масла ПЭД (y = -11.68 to -11.78, по схеме УЭЦН)
    const compBody = new THREE.Mesh(new THREE.CylinderGeometry(0.195, 0.195, 0.16, 20), matSteel);
    compBody.position.y = -11.73;
    espGroup.add(compBody);

    // Муфты труб НКТ (соединения секций 1–7 по конспекту)
    const couplingMat = new THREE.MeshStandardMaterial({ color: 0x475569, metalness: 0.85, roughness: 0.32 });
    [-0.95, -1.65, -2.75, -3.95, -5.05, -6.05, -6.65, -7.05].forEach((my) => {
      const muf = new THREE.Mesh(new THREE.CylinderGeometry(0.172, 0.172, 0.12, 18), couplingMat);
      muf.position.y = my;
      espGroup.add(muf);
    });

    // ТМС (телеметрическая термоманометрическая система) (y = -11.74 to -12.06)
    const tmsBody = new THREE.Mesh(new THREE.CylinderGeometry(0.175, 0.155, 0.34, 20), new THREE.MeshStandardMaterial({ color: 0x10b981, emissive: 0x059669, emissiveIntensity: 0.65, metalness: 0.6, roughness: 0.28 }));
    tmsBody.position.y = -11.98;
    espGroup.add(tmsBody);
    addEspLabel(-11.98, 'right', 'ТМС', 'термоманометрия');

    // -------------------------------------------------------------------------
    // 10. Multiphase Flow System (Reservoir -> ESP -> NKT -> AFK -> ГЗУ)
    // -------------------------------------------------------------------------
    const flowGroup = new THREE.Group();
    scene.add(flowGroup);

    // Underground flow curves
    const curveResInL = new THREE.CatmullRomCurve3([new THREE.Vector3(-1.3, -11.8, -0.04), new THREE.Vector3(-0.36, -11.6, 0), new THREE.Vector3(-0.35, -10.9, 0), new THREE.Vector3(-0.31, -10.05, 0)]);
    const curveResInR = new THREE.CatmullRomCurve3([new THREE.Vector3(1.3, -11.8, -0.04), new THREE.Vector3(0.36, -11.6, 0), new THREE.Vector3(0.35, -10.9, 0), new THREE.Vector3(0.31, -10.05, 0)]);
    const curveEspUp = new THREE.LineCurve3(new THREE.Vector3(0, -10.05, 0), new THREE.Vector3(0, -7.28, 0));
    const curveNktUp = new THREE.LineCurve3(new THREE.Vector3(0, -7.28, 0), new THREE.Vector3(0, 0.25, 0));
    const curveAnnulusGasL = new THREE.LineCurve3(new THREE.Vector3(-0.29, -9.45, 0.02), new THREE.Vector3(-0.29, -0.04, 0.02));
    const curveAnnulusGasR = new THREE.LineCurve3(new THREE.Vector3(0.29, -9.45, 0.02), new THREE.Vector3(0.29, -0.04, 0.02));

    // Surface / Wellhead flow curves
    const curveStemLower = new THREE.LineCurve3(new THREE.Vector3(0, 0.22, 0), new THREE.Vector3(0, 3.66, 0));
    const curveStemUpper = new THREE.LineCurve3(new THREE.Vector3(0, 3.98, 0), new THREE.Vector3(0, 4.65, 0));
    const curveLubPre = new THREE.LineCurve3(new THREE.Vector3(0, 4.65, 0), new THREE.Vector3(0, 5.40, 0));
    const curveLubPost = new THREE.LineCurve3(new THREE.Vector3(0, 5.72, 0), new THREE.Vector3(0, 6.86, 0));
    const curveLubJet = new THREE.LineCurve3(new THREE.Vector3(0, 6.95, 0), new THREE.Vector3(0, 8.95, 0));
    const curveLinPreGate = new THREE.LineCurve3(new THREE.Vector3(0, 4.65, 0), new THREE.Vector3(-0.98, 4.65, 0));
    const curveLinMid = new THREE.LineCurve3(new THREE.Vector3(-1.32, 4.65, 0), new THREE.Vector3(-1.86, 4.65, 0));
    const curveLinPostChoke = new THREE.CatmullRomCurve3([
      new THREE.Vector3(-1.86, 4.65, 0), new THREE.Vector3(-2.20, 4.65, 0),
      new THREE.Vector3(-2.447, 4.547, 0), new THREE.Vector3(-2.55, 4.30, 0), new THREE.Vector3(-2.55, 2.32, 0)
    ]);
    const curveAnnPreGate = new THREE.LineCurve3(new THREE.Vector3(-0.33, 2.32, 0), new THREE.Vector3(-1.38, 2.32, 0));
    const curveAnnPostGate = new THREE.LineCurve3(new THREE.Vector3(-1.38, 2.32, 0), new THREE.Vector3(-2.55, 2.32, 0));
    const curveOutflow = new THREE.CatmullRomCurve3([
      new THREE.Vector3(-2.55, 2.32, 0), new THREE.Vector3(-2.55, 1.47, 0),
      new THREE.Vector3(-2.653, 1.223, 0), new THREE.Vector3(-2.90, 1.12, 0),
      new THREE.Vector3(-4.25, 1.12, 0), new THREE.Vector3(-5.25, 1.12, 0)
    ]);
    const curveSampler = new THREE.CatmullRomCurve3([
      new THREE.Vector3(-2.55, 3.55, 0), new THREE.Vector3(-3.21, 3.55, 0), new THREE.Vector3(-3.21, 2.75, 0)
    ]);
    const curveTopPre = new THREE.LineCurve3(new THREE.Vector3(0, 4.65, 0), new THREE.Vector3(1.10, 4.65, 0));
    const curveTopMid = new THREE.LineCurve3(new THREE.Vector3(1.44, 4.65, 0), new THREE.Vector3(2.20, 4.65, 0));
    const curveTopJet = new THREE.LineCurve3(new THREE.Vector3(2.52, 4.65, 0), new THREE.Vector3(4.15, 4.65, 0));
    const curveMidPre = new THREE.LineCurve3(new THREE.Vector3(0.33, 2.32, 0), new THREE.Vector3(1.10, 2.32, 0));
    const curveMidMid = new THREE.LineCurve3(new THREE.Vector3(1.44, 2.32, 0), new THREE.Vector3(2.20, 2.32, 0));
    const curveMidJet = new THREE.LineCurve3(new THREE.Vector3(2.52, 2.32, 0), new THREE.Vector3(4.15, 2.32, 0));
    const curveLowPre = new THREE.LineCurve3(new THREE.Vector3(0.33, 0.74, 0), new THREE.Vector3(0.92, 0.74, 0));
    const curveLowJet = new THREE.LineCurve3(new THREE.Vector3(1.24, 0.74, 0), new THREE.Vector3(3.15, 0.74, 0));

    const curveHorizIn = new THREE.CatmullRomCurve3([
      new THREE.Vector3(5.38, -12.24, -0.02),
      new THREE.Vector3(4.15, -12.24, -0.02),
      new THREE.Vector3(2.45, -12.24, -0.02),
      new THREE.Vector3(1.15, -12.24, -0.02),
      new THREE.Vector3(0.45, -12.22, -0.02),
      new THREE.Vector3(0.0,  -12.16, -0.02),
      new THREE.Vector3(0.0,  -11.96, -0.02)
    ]);

    const FLOW_SEGMENTS = [
      { id: 'horizIn',     curve: curveHorizIn,      countOil: 46, countGas: 28, radius: 0.085, horizontal: true,  speed: 0.55 },
      { id: 'resInL',      curve: curveResInL,       countOil: 18, countGas: 12, radius: 0.05, horizontal: false, speed: 0.65 },
      { id: 'resInR',      curve: curveResInR,       countOil: 18, countGas: 12, radius: 0.05, horizontal: false, speed: 0.65 },
      { id: 'espUp',       curve: curveEspUp,        countOil: 28, countGas: 16, radius: 0.12, horizontal: false, speed: 0.88 },
      { id: 'nktUp',       curve: curveNktUp,        countOil: 56, countGas: 24, radius: 0.09, horizontal: false, speed: 0.48 },
      { id: 'annGasL',     curve: curveAnnulusGasL,  countOil: 0,  countGas: 30, radius: 0.04, horizontal: false, speed: 0.34 },
      { id: 'annGasR',     curve: curveAnnulusGasR,  countOil: 0,  countGas: 30, radius: 0.04, horizontal: false, speed: 0.34 },
      { id: 'stemLower',   curve: curveStemLower,    countOil: 48, countGas: 12, radius: 0.10, horizontal: false, speed: 0.55 },
      { id: 'stemUpper',   curve: curveStemUpper,    countOil: 16, countGas: 12, radius: 0.11, horizontal: false, speed: 1.35 },
      { id: 'lubPre',      curve: curveLubPre,       countOil: 5,  countGas: 10, radius: 0.07, horizontal: false, speed: 0.35 },
      { id: 'lubPost',     curve: curveLubPost,      countOil: 5,  countGas: 16, radius: 0.06, horizontal: false, speed: 0.35 },
      { id: 'lubJet',      curve: curveLubJet,       countOil: 16, countGas: 24, radius: 0.07, horizontal: false, speed: 1.35 },
      { id: 'linPre',      curve: curveLinPreGate,   countOil: 16, countGas: 12, radius: 0.10, horizontal: true,  speed: 0.85 },
      { id: 'linMid',      curve: curveLinMid,       countOil: 12, countGas: 10, radius: 0.10, horizontal: true,  speed: 0.90 },
      { id: 'linPost',     curve: curveLinPostChoke, countOil: 36, countGas: 30, radius: 0.06, horizontal: true,  speed: 0.68 },
      { id: 'annPre',      curve: curveAnnPreGate,   countOil: 0,  countGas: 24, radius: 0.08, horizontal: true,  speed: 0.78 },
      { id: 'annPost',     curve: curveAnnPostGate,  countOil: 0,  countGas: 24, radius: 0.08, horizontal: true,  speed: 0.78 },
      { id: 'outflow',     curve: curveOutflow,      countOil: 40, countGas: 32, radius: 0.06, horizontal: true,  speed: 0.65 },
      { id: 'sampler',     curve: curveSampler,      countOil: 20, countGas: 10, radius: 0.02, horizontal: false, speed: 1.15 },
      { id: 'topPre',      curve: curveTopPre,       countOil: 10, countGas: 8,  radius: 0.09, horizontal: true,  speed: 0.38 },
      { id: 'topMid',      curve: curveTopMid,       countOil: 10, countGas: 8,  radius: 0.09, horizontal: true,  speed: 0.55 },
      { id: 'topJet',      curve: curveTopJet,       countOil: 18, countGas: 22, radius: 0.09, horizontal: true,  speed: 1.20 },
      { id: 'midPre',      curve: curveMidPre,       countOil: 0,  countGas: 18, radius: 0.08, horizontal: true,  speed: 0.42 },
      { id: 'midMid',      curve: curveMidMid,       countOil: 0,  countGas: 18, radius: 0.08, horizontal: true,  speed: 0.58 },
      { id: 'midJet',      curve: curveMidJet,       countOil: 0,  countGas: 30, radius: 0.09, horizontal: true,  speed: 1.25 },
      { id: 'lowPre',      curve: curveLowPre,       countOil: 0,  countGas: 16, radius: 0.07, horizontal: true,  speed: 0.42 },
      { id: 'lowJet',      curve: curveLowJet,       countOil: 0,  countGas: 26, radius: 0.08, horizontal: true,  speed: 1.20 }
    ];

    const oilParticles = [];
    const gasParticles = [];
    FLOW_SEGMENTS.forEach((seg) => {
      for (let i = 0; i < seg.countOil; i++) {
        oilParticles.push({ seg, t: Math.random(), phase: Math.random() * Math.PI * 2, rOff: Math.random() * seg.radius, aOff: Math.random() * Math.PI * 2, size: seg.id === 'sampler' ? 0.022 : 0.044 + Math.random() * 0.028, speedMul: 0.78 + Math.random() * 0.45 });
      }
      for (let i = 0; i < seg.countGas; i++) {
        gasParticles.push({ seg, t: Math.random(), phase: Math.random() * Math.PI * 2, rOff: Math.random() * seg.radius, aOff: Math.random() * Math.PI * 2, size: seg.id === 'sampler' ? 0.018 : 0.032 + Math.random() * 0.024, speedMul: 0.95 + Math.random() * 0.65 });
      }
    });

    // Procedural flowing crude-oil stream texture (непрерывный поток нефти вместо капель!)
    function createOilStreamTexture() {
      const c = document.createElement('canvas');
      c.width = 256;
      c.height = 64;
      const ctx = c.getContext('2d');
      const bg = ctx.createLinearGradient(0, 0, 256, 0);
      bg.addColorStop(0.0, '#0f0b08');
      bg.addColorStop(0.25, '#261b12');
      bg.addColorStop(0.5, '#0b0806');
      bg.addColorStop(0.75, '#362618');
      bg.addColorStop(1.0, '#0f0b08');
      ctx.fillStyle = bg;
      ctx.fillRect(0, 0, 256, 64);
      for (let i = 0; i < 28; i++) {
        const y = (i / 28) * 64;
        const x = (i * 53) % 256;
        const w = 36 + (i % 5) * 18;
        ctx.fillStyle = i % 3 === 0 ? 'rgba(110,82,52,0.48)' : 'rgba(8,6,5,0.62)';
        ctx.fillRect(x, y, w, 3 + (i % 3));
        if (x + w > 256) ctx.fillRect(0, y, x + w - 256, 3 + (i % 3));
      }
      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      return tex;
    }

    const oilStreamBaseTex = createOilStreamTexture();
    const oilStreamTubes = [];
    FLOW_SEGMENTS.forEach((seg) => {
      if (seg.countOil <= 0) return;
      const tex = oilStreamBaseTex.clone();
      tex.needsUpdate = true;
      tex.repeat.set(Math.max(1.5, seg.curve.getLength() * 0.9), 1);
      const tRadius = seg.id === 'sampler' ? 0.026 : (seg.id.startsWith('resIn') ? 0.068 : 0.092);
      const mat = new THREE.MeshStandardMaterial({
        map: tex,
        color: 0x261c14,
        emissive: 0x0d0907,
        emissiveIntensity: 0.25,
        roughness: 0.14,
        metalness: 0.45,
        transparent: true,
        opacity: 0.94
      });
      const mesh = new THREE.Mesh(new THREE.TubeGeometry(seg.curve, 36, tRadius, 12, false), mat);
      mesh.visible = false;
      flowGroup.add(mesh);
      oilStreamTubes.push({ seg, mesh, tex });
    });

    const sphereGeo = new THREE.SphereGeometry(1, 10, 8);
    const oilInst = new THREE.InstancedMesh(sphereGeo, matOil, oilParticles.length);
    const gasInst = new THREE.InstancedMesh(sphereGeo, matGas, gasParticles.length);
    oilInst.visible = true; // Glossy dark crude-oil bubbles
    oilInst.instanceMatrix.setUsage(THREE.DynamicDrawUsage);
    gasInst.instanceMatrix.setUsage(THREE.DynamicDrawUsage);
    flowGroup.add(oilInst);
    flowGroup.add(gasInst);

    const _dummy = new THREE.Object3D();
    const _pt = new THREE.Vector3();
    const _tan = new THREE.Vector3();

    // -------------------------------------------------------------------------
    // 11. 3D Callout Sprites + Specification & ESP/Casing Tabs
    // -------------------------------------------------------------------------
    const calloutsGroup = new THREE.Group();
    scene.add(calloutsGroup);
    const calloutSprites = [];

    function createCalloutSprite(item, label, strokeColor = '#f43f5e', scale = 0.40) {
      const c = document.createElement('canvas');
      c.width = 128;
      c.height = 88;
      const ctx = c.getContext('2d');
      ctx.fillStyle = 'rgba(5, 6, 8, 0.92)';
      ctx.beginPath();
      ctx.roundRect(8, 8, 112, 72, 22);
      ctx.fill();
      ctx.strokeStyle = strokeColor;
      ctx.lineWidth = 6;
      ctx.stroke();
      ctx.fillStyle = '#ffffff';
      ctx.font = 'bold 34px Inter, Arial, sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText(label, 64, 46);
      const tex = new THREE.CanvasTexture(c);
      tex.colorSpace = THREE.SRGBColorSpace;
      const sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: tex, depthTest: false }));
      sp.scale.set(scale * 1.4, scale * 0.96, 1);
      sp.position.set(...item.pos);
      sp.userData = { ...item, badgeLabel: label };
      calloutsGroup.add(sp);
      calloutSprites.push(sp);
    }

    const specContainer = document.getElementById('view-spec');
    SPEC_ITEMS.forEach((item) => {
      createCalloutSprite(item, String(item.n), '#f43f5e', 0.36);
      const row = document.createElement('div');
      row.className = 'p-2 rounded-xl bg-white/[0.03] border border-white/10 hover:border-rose-500/40 cursor-pointer transition';
      row.innerHTML = `<div class="font-semibold text-rose-300">Поз. ${item.n} — ${item.title}</div><div class="text-[10px] text-slate-400 mt-0.5">${item.desc}</div>`;
      row.addEventListener('click', () => {
        controls.target.set(...item.pos);
        camera.position.set(item.pos[0] + 2.2, item.pos[1] + 0.8, 6.2);
        controls.update();
      });
      specContainer.appendChild(row);
    });

    const extraInfo = document.createElement('div');
    extraInfo.className = 'mt-2 pt-2 border-t border-white/10 space-y-2 text-[10px]';
    extraInfo.innerHTML = `
      <div class="rounded-xl bg-white/[0.03] border border-white/10 p-2">
        <div class="font-semibold text-amber-300 mb-1">Типы фонтанной арматуры</div>
        <div class="text-[9.5px] text-slate-400 mb-1.5 leading-snug">
          ФА ООО «Уралнефтемаш» выпускается по <span class="text-slate-200 font-semibold">ГОСТ 13846-89</span> (<span class="text-slate-200">ТУ 3665-001-74208584-2007</span>) — серии <span class="text-white font-semibold">АФ, АФК, АФЭ, АФКЭ</span>.
        </div>
        <div class="space-y-0.5 text-slate-300">
          ${ARM_TYPES.map(([m, p]) => `<div class="flex justify-between gap-2"><span class="text-white">${m}</span><span class="text-slate-400 text-right">${p}</span></div>`).join('')}
        </div>
      </div>
      <div class="rounded-xl bg-white/[0.03] border border-white/10 p-2">
        <div class="font-semibold text-sky-300 mb-1">Колонные головки</div>
        <div class="text-slate-300">ОКК1-35-146х219ХЛ — Баку</div>
        <div class="text-slate-300">ОКК1-35-146х219ХЛ — СТАНОКМАШ</div>
      </div>
      <div class="rounded-xl bg-white/[0.03] border border-white/10 p-2 text-slate-300 space-y-1">
        <div class="font-semibold text-emerald-300">Технические условия</div>
        <div>1. Монтаж в соответствии с проектной документацией и инструкциями.</div>
        <div>2. Полная герметичность по отношению к окружающей среде.</div>
        <div>3. Кабельный ввод устанавливать перпендикулярно оси боковых задвижек, в сторону, противоположную плоскости штурвалов (−Z).</div>
      </div>
    `;
    specContainer.appendChild(extraInfo);

    // Populate ESP & Casing Tab
    const espContainer = document.getElementById('view-esp');
    const espHeader = document.createElement('div');
    espHeader.className = 'text-[10px] uppercase tracking-wider font-semibold text-emerald-300 pb-0.5';
    espHeader.textContent = 'Компоновка УЭЦН и наземное оборудование';
    espContainer.appendChild(espHeader);

    ESP_ITEMS.forEach((item) => {
      createCalloutSprite(item, item.tag, '#10b981', 0.34);
      const row = document.createElement('div');
      row.className = 'p-2 rounded-xl bg-white/[0.03] border border-white/10 hover:border-emerald-500/40 cursor-pointer transition';
      row.innerHTML = `<div class="font-semibold text-emerald-300">${item.tag} — ${item.title}</div><div class="text-[10px] text-slate-400 mt-0.5">${item.desc}</div>`;
      row.addEventListener('click', () => {
        controls.target.set(...item.pos);
        camera.position.set(...item.cam);
        controls.update();
      });
      espContainer.appendChild(row);
    });

    const casingHeader = document.createElement('div');
    casingHeader.className = 'text-[10px] uppercase tracking-wider font-semibold text-sky-300 pt-2 border-t border-white/10 pb-0.5';
    casingHeader.textContent = 'Типы обсадных колонн (бурение и крепление)';
    espContainer.appendChild(casingHeader);

    CASING_ITEMS.forEach((item) => {
      createCalloutSprite(item, item.tag, '#38bdf8', 0.34);
      const row = document.createElement('div');
      row.className = 'p-2 rounded-xl bg-white/[0.03] border border-white/10 hover:border-sky-500/40 cursor-pointer transition';
      row.innerHTML = `<div class="font-semibold text-sky-300">${item.title}</div><div class="text-[10px] text-slate-400 mt-0.5">${item.desc}</div>`;
      row.addEventListener('click', () => {
        controls.target.set(...item.pos);
        camera.position.set(...item.cam);
        controls.update();
      });
      espContainer.appendChild(row);
    });

    // -------------------------------------------------------------------------
    // 12. HUD Wiring, ESP Control State & Raycaster
    // -------------------------------------------------------------------------
    const ui = {
      btnEspToggle: document.getElementById('btnEspToggle'),
      espBadge: document.getElementById('espBadge'),
      espFreq: document.getElementById('espFreq'),
      lblFreq: document.getElementById('lblFreq'),
      rAmp: document.getElementById('rAmp'),
      rVolt: document.getElementById('rVolt'),
      rQ: document.getElementById('rQ'),
      vLub: document.getElementById('vLub'),
      lubLen: document.getElementById('lubLen'),
      lblLubLen: document.getElementById('lblLubLen'),
      btnLubPlug: document.getElementById('btnLubPlug'),
      vCenter: document.getElementById('vCenter'),
      vTopR1: document.getElementById('vTopR1'),
      vTopR2: document.getElementById('vTopR2'),
      vMidR1: document.getElementById('vMidR1'),
      vMidR2: document.getElementById('vMidR2'),
      vLin: document.getElementById('vLin'),
      selChoke: document.getElementById('selChoke'),
      vAnnLine: document.getElementById('vAnnLine'),
      vLowR: document.getElementById('vLowR'),
      btnSampler: document.getElementById('btnSampler'),
      btnEmptyBottle: document.getElementById('btnEmptyBottle'),
      lblSampleFill: document.getElementById('lblSampleFill'),
      btnBrsTop: document.getElementById('btnBrsTop'),
      btnBrsMid: document.getElementById('btnBrsMid'),
      btnBrsLow: document.getElementById('btnBrsLow'),
      gasRatio: document.getElementById('gasRatio'),
      chkFlow: document.getElementById('chkFlow'),
      chkXray: document.getElementById('chkXray'),
      chkValve: document.getElementById('chkValve'),
      chkLabels: document.getElementById('chkLabels'),
      lblLub: document.getElementById('lblLub'),
      lblCenter: document.getElementById('lblCenter'),
      lblTopR1: document.getElementById('lblTopR1'),
      lblTopR2: document.getElementById('lblTopR2'),
      lblMidR1: document.getElementById('lblMidR1'),
      lblMidR2: document.getElementById('lblMidR2'),
      lblLin: document.getElementById('lblLin'),
      lblChoke: document.getElementById('lblChoke'),
      lblAnnLine: document.getElementById('lblAnnLine'),
      lblLowR: document.getElementById('lblLowR'),
      lblGasRatio: document.getElementById('lblGasRatio'),
      rTop: document.getElementById('rTop'),
      rMid: document.getElementById('rMid'),
      rLow: document.getElementById('rLow'),
      rFlow: document.getElementById('rFlow'),
      valveStatus: document.getElementById('valveStatus'),
      btnResetView: document.getElementById('btnResetView'),
      btnExportGLB: document.getElementById('btnExportGLB'),
      btnShareApp: document.getElementById('btnShareApp'),
      exportStatus: document.getElementById('exportStatus'),
      hud: document.getElementById('hud'),
      hudToggle: document.getElementById('hud-toggle'),
      tabCtrl: document.getElementById('tab-ctrl'),
      tabSpec: document.getElementById('tab-spec'),
      tabEsp: document.getElementById('tab-esp'),
      tabKrs: document.getElementById('tab-krs'),
      viewCtrl: document.getElementById('view-ctrl'),
      viewSpec: document.getElementById('view-spec'),
      viewEsp: document.getElementById('view-esp'),
      viewKrs: document.getElementById('view-krs'),
      btnMode3D: document.getElementById('btnMode3D'),
      modeText: document.getElementById('modeText'),
      modeDot: document.getElementById('modeDot'),
      modePill: document.getElementById('modePill'),
      modeKnob: document.getElementById('modeKnob'),
      btnZoomIn: document.getElementById('btnZoomIn'),
      btnZoomOut: document.getElementById('btnZoomOut'),
      btnToggleCallouts: document.getElementById('btnToggleCallouts'),
      btnToggleXray: document.getElementById('btnToggleXray'),
      flowLegend: document.getElementById('flow-legend'),
      camAll: document.getElementById('camAll'),
      camTree: document.getElementById('camTree'),
      camSU: document.getElementById('camSU'),
      camESP: document.getElementById('camESP'),
      camCasing: document.getElementById('camCasing'),
      btnToggleLeftMenu: document.getElementById('btnToggleLeftMenu'),
      leftToolbar: document.getElementById('left-toolbar'),
      btnOpenSuModal: document.getElementById('btnOpenSuModal'),
      suModal: document.getElementById('su-modal'),
      btnCloseSuModalTop: document.getElementById('btnCloseSuModalTop'),
      suEscBtn: document.getElementById('suEscBtn'),
      suMenuBtn: document.getElementById('suMenuBtn'),
      suOkBtn: document.getElementById('suOkBtn'),
      suNavUp: document.getElementById('suNavUp'),
      suNavDn: document.getElementById('suNavDn'),
      suNavLeft: document.getElementById('suNavLeft'),
      suNavRight: document.getElementById('suNavRight'),
      suScreenStatus: document.getElementById('suScreenStatus'),
      suScreenMenu: document.getElementById('suScreenMenu'),
      suMenuTitle: document.getElementById('suMenuTitle'),
      suMenuBreadcrumb: document.getElementById('suMenuBreadcrumb'),
      suMenuBody: document.getElementById('suMenuBody'),
      suMenuHint: document.getElementById('suMenuHint'),
      suArrowsLabel: document.getElementById('suArrowsLabel'),
      suStartBtn: document.getElementById('suStartBtn'),
      suStopBtn: document.getElementById('suStopBtn'),
      suFreqUp: document.getElementById('suFreqUp'),
      suFreqDn: document.getElementById('suFreqDn'),
      suModeToggle: document.getElementById('suModeToggle'),
      suHeatBtn: document.getElementById('suHeatBtn'),
      suLedStop: document.getElementById('suLedStop'),
      suLedWait: document.getElementById('suLedWait'),
      suLedRun: document.getElementById('suLedRun'),
      suLcdPed: document.getElementById('suLcdPed'),
      suLcdMode: document.getElementById('suLcdMode'),
      suLcdLastStop: document.getElementById('suLcdLastStop'),
      suLcdUptime: document.getElementById('suLcdUptime'),
      suLcdI: document.getElementById('suLcdI'),
      suLcdU: document.getElementById('suLcdU'),
      suLcdCos: document.getElementById('suLcdCos'),
      suLcdFSet: document.getElementById('suLcdFSet'),
      suLcdFOut: document.getElementById('suLcdFOut'),
      suLcdPT: document.getElementById('suLcdPT'),
      suLcdClock: document.getElementById('suLcdClock'),
      suLcdHeat: document.getElementById('suLcdHeat'),
      suLcdR: document.getElementById('suLcdR'),
      selFault: document.getElementById('selFault'),
      faultBadge: document.getElementById('faultBadge'),
      faultHint: document.getElementById('faultHint'),
      btnFixFault: document.getElementById('btnFixFault'),
      tmsP: document.getElementById('tmsP'),
      tmsT: document.getElementById('tmsT'),
      tmsR: document.getElementById('tmsR'),
      tmsVxy: document.getElementById('tmsVxy'),
      tmsVz: document.getElementById('tmsVz'),
      tmsTf: document.getElementById('tmsTf'),
      tmsStatus: document.getElementById('tmsStatus')
    };

    const sliderMap = { lub: ui.vLub, center: ui.vCenter, topR1: ui.vTopR1, topR2: ui.vTopR2, midR1: ui.vMidR1, midR2: ui.vMidR2, lin: ui.vLin, annLine: ui.vAnnLine, lowR: ui.vLowR };

    let espRunning = true;
    let lubPlugOpen = false;
    let lubCapLift = 0;
    function syncLubPlugUI() {
      ui.btnLubPlug.textContent = lubPlugOpen ? 'Пробка лубрикатора (10): ОТКРЫТА!' : 'Пробка лубрикатора (10): Закрыта ✓';
      ui.btnLubPlug.className = lubPlugOpen
        ? 'w-full py-1.5 px-2.5 rounded-lg bg-rose-600/35 border border-rose-500/60 text-[10.5px] text-rose-200 font-semibold transition'
        : 'w-full py-1.5 px-2.5 rounded-lg bg-white/[0.05] border border-white/10 text-[10.5px] text-slate-200 hover:border-rose-500/40 transition';
    }
    ui.btnLubPlug.addEventListener('click', () => { lubPlugOpen = !lubPlugOpen; syncLubPlugUI(); });

    let samplerOpen = false;
    let sampleFill = 0;


    const CHOKE_SIZES = [0, 3, 4, 5, 6, 8, 10, 12, 18];
    const chokeBtns = Array.from(document.querySelectorAll('.choke-btn'));
    function setChokeSize(mm) {
      ui.selChoke.value = String(mm);
      chokeBtns.forEach((btn) => {
        const active = Number(btn.dataset.mm) === Number(mm);
        btn.className = btn.dataset.mm === '18'
          ? (active
              ? 'choke-btn col-span-2 py-1.5 rounded-lg bg-amber-500/30 border border-amber-400 text-[10.5px] font-semibold text-amber-200 transition'
              : 'choke-btn col-span-2 py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-200 hover:border-amber-400/50 transition')
          : (active
              ? 'choke-btn py-1.5 rounded-lg bg-amber-500/30 border border-amber-400 text-[10.5px] font-semibold text-amber-200 transition'
              : 'choke-btn py-1.5 rounded-lg bg-white/[0.06] border border-white/10 text-[10.5px] font-semibold text-slate-200 hover:border-amber-400/50 transition');
      });
    }
    chokeBtns.forEach((btn) => btn.addEventListener('click', () => setChokeSize(Number(btn.dataset.mm))));

    const FAULT_FIX_LABELS = {
      aspo:       'Скребкование / горячая нефть (снять АСПО)',
      gaslock:    'Открыть поз. 4 и снизить f ЧРП до 42 Гц',
      jam:        'Расклинивание / реверс вала ПЭД',
      insulation: 'Замена участка кабеля / ремонт КВ (R → 9999)',
      hydrate:    'Подать метанол / прогреть ШДФ',
      highann:    'Открыть задвижку поз. 4 (сбросить Pзат)',
      mkp:        'Остановить скважину / ликвидация МКТ (КРС)'
    };

    const FAULT_INFO = {
      normal:     { badge: 'Норма',     cls: 'bg-emerald-500/20 text-emerald-300', hint: 'Штатный режим: параметры ПЭД, затрубья и устья в норме.' },
      aspo:       { badge: 'АСПО',      cls: 'bg-amber-500/25 text-amber-200',     hint: 'Выпадение парафина в НКТ и ШДФ (поз. 14): растёт Pбуф, падают Pлин и подача Q. Действие: скребкование через лубрикатор (поз. 10), горячая нефть / ингибитор.' },
      gaslock:    { badge: 'Газ',       cls: 'bg-cyan-500/25 text-cyan-200',       hint: 'Срыв подачи газовой пробкой: резко падают ток I ПЭД, COS и загрузка %. Действие: открыть затруб (поз. 4), снизить частоту ЧРП или переждать вывод газа.' },
      jam:        { badge: 'Клин!',     cls: 'bg-rose-500/30 text-rose-200',       hint: 'Заклинивание вала ЭЦН мехпримесями: вал стоит (0 об/мин), ток скачет, защита отключает ПЭД. Действие: расклинивание / реверс / подготовка к КРС.' },
      insulation: { badge: 'R изол.↓',  cls: 'bg-rose-500/30 text-rose-200',       hint: 'Упало сопротивление изоляции (9999 → 180 кОм) — дефект кабеля, КВ или гидрозащиты. Действие: замер мегомметром, поиск участка пробоя, останов ПЭД.' },
      hydrate:    { badge: 'Гидраты',   cls: 'bg-sky-500/25 text-sky-200',         hint: 'Перемерзание штуцера ШДФ (поз. 14) гидратной пробкой: Pлин → 0, растёт Pбуф. Действие: обогрев, подача метанола/ингибитора гидратов, сброс давления.' },
      highann:    { badge: 'Pзат↑',     cls: 'bg-orange-500/25 text-orange-200',   hint: 'Перекрыт отвод газа из затрубья (поз. 4): растёт Pзат, снижается уровень жидкости и Pвх. Действие: проверить поз. 4 и обратный клапан (поз. 8).' },
      mkp:        { badge: 'МКТ!',      cls: 'bg-rose-500/30 text-rose-200',       hint: 'Авария: газ прорвался в межколонное пространство (МКП, поз. 5) из-за негерметичности цемента/резьбы колонны. Действие: контроль МКП, остановка, КРС / тампонирование.' }
    };

    ui.selFault.addEventListener('change', () => {
      const f = ui.selFault.value;
      const info = FAULT_INFO[f] || FAULT_INFO.normal;
      ui.faultBadge.textContent = info.badge;
      ui.faultBadge.className = `text-[9.5px] font-semibold px-1.5 py-0.5 rounded ${info.cls}`;
      ui.faultHint.textContent = info.hint;

      aspoGroup.visible = (f === 'aspo');
      hydrateGroup.visible = (f === 'hydrate');
      if (f === 'highann') {
        ui.vAnnLine.value = '0';
        ui.vAnnLine.dispatchEvent(new Event('input'));
      } else if (f === 'normal' && +ui.vAnnLine.value < 0.1) {
        ui.vAnnLine.value = '0.7';
        ui.vAnnLine.dispatchEvent(new Event('input'));
      }
      if (f === 'gaslock' && +ui.gasRatio.value < 0.75) {
        ui.gasRatio.value = '0.88';
      }
      if (f === 'insulation') {
        matCable.emissive.setHex(0xdc2626);
        matCable.emissiveIntensity = 0.95;
      } else {
        matCable.emissive.setHex(0x7c2d12);
        matCable.emissiveIntensity = 0.18;
      }
      if (f !== 'normal' && FAULT_FIX_LABELS[f]) {
        ui.btnFixFault.textContent = FAULT_FIX_LABELS[f];
        ui.btnFixFault.classList.remove('hidden');
      } else {
        ui.btnFixFault.classList.add('hidden');
      }
      if (typeof suLogEvent === 'function') {
        suLogEvent(f === 'normal' ? 'АВАРИЯ СНЯТА (НОРМА)' : `ТРЕВОГА: ${info.badge}`);
      }
    });

    ui.btnFixFault.addEventListener('click', () => {
      const f = ui.selFault.value;
      if (f === 'gaslock') {
        ui.vAnnLine.value = '0.8';
        ui.espFreq.value = '42';
        ui.gasRatio.value = '0.45';
      } else if (f === 'highann') {
        ui.vAnnLine.value = '0.75';
      } else if (f === 'jam') {
        espRunning = true;
        syncEspUI();
      }
      ui.selFault.value = 'normal';
      ui.selFault.dispatchEvent(new Event('change'));
    });


    const hzBtns = Array.from(document.querySelectorAll('.hz-btn'));
    function setEspHz(hz) {
      ui.espFreq.value = String(hz);
      hzBtns.forEach((b) => {
        const active = Math.abs(Number(b.dataset.hz) - Number(hz)) < 0.25;
        b.className = active
          ? 'hz-btn py-1 rounded-md bg-emerald-500/25 border border-emerald-400/60 text-[9.5px] font-semibold text-emerald-200 transition'
          : 'hz-btn py-1 rounded-md bg-white/[0.06] border border-white/10 text-[9.5px] font-semibold text-slate-200 hover:border-emerald-400/50 transition';
      });
    }
    hzBtns.forEach((b) => b.addEventListener('click', () => setEspHz(Number(b.dataset.hz))));
    ui.espFreq.addEventListener('input', () => setEspHz(Number(ui.espFreq.value)));

    function syncEspUI() {
      if (espRunning) {
        ui.btnEspToggle.textContent = 'РАБОТА (СТОП)';
        ui.btnEspToggle.className = 'px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-[10px] transition active:scale-95';
        ui.espBadge.className = 'inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-[9.5px] font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30';
        ui.espBadge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>УЭЦН';
        beaconRunMat.emissiveIntensity = 1.6;
        beaconStopMat.emissiveIntensity = 0.12;
      } else {
        ui.btnEspToggle.textContent = 'СТОП (ПУСК)';
        ui.btnEspToggle.className = 'px-2.5 py-1 rounded-lg bg-rose-600 hover:bg-rose-500 text-white font-semibold text-[10px] transition active:scale-95';
        ui.espBadge.className = 'inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-[9.5px] font-semibold bg-rose-500/15 text-rose-300 border border-rose-500/30';
        ui.espBadge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-rose-400"></span>СТОП';
        beaconRunMat.emissiveIntensity = 0.12;
        beaconStopMat.emissiveIntensity = 1.6;
      }
    }
    let suAutoMode = true;
    let suHeatOn = false;
    let espOutFreq = 46.5;
    let runSeconds = 13 * 60;

    function openSuModal() {
      ui.suModal.classList.remove('hidden');
      ui.suModal.classList.add('flex');
    }
    function closeSuModal() {
      ui.suModal.classList.add('hidden');
      ui.suModal.classList.remove('flex');
    }

    ui.btnToggleLeftMenu.addEventListener('click', () => {
      const hidden = ui.leftToolbar.classList.contains('hidden');
      ui.leftToolbar.classList.toggle('hidden', !hidden);
      ui.btnToggleLeftMenu.textContent = hidden ? '✕ Вид' : '☰ Вид';
    });

    // --- Control Station (СУ) Menu System & Event Log ---
    let suView = 'status'; // 'status' | 'menu' | 'prot' | 'apv' | 'tms' | 'tmpn' | 'log' | 'hw' | 'check'
    let suMenuIdx = 0;
    let suParamIdx = 0;
    let suEditing = false;

    // Editable technologist setpoints (wired into live protection checks & LCD display)
    const suSettings = {
      overloadPct: 115,   // % Iном (100..150)
      overloadSec: 5,     // с
      underloadPct: 60,   // % Iном (20..90)
      underloadSec: 15,   // с
      imbalancePct: 15,   // % (5..30)
      uMin: 340,          // В (300..380)
      uMax: 440,          // В (400..480)
      uImbPct: 5,         // % (2..15)
      rWarn: 500,         // кОм (200..2000)
      rTrip: 200,         // кОм (50..1000)
      pMinAt: 15.0,       // ат (5..40)
      tPedMax: 115,       // °C (60..140)
      vibMax: 4.0,        // м/с² (1.5..8.0)
      fMin: 35.0,         // Гц (30..45)
      fMax: 55.0,         // Гц (45..65)
      accelSec: 15,       // с (5..60)
      decelSec: 20,       // с (5..60)
      apvTries: 3,        // 0..5
      apvDelayMin: 30,    // мин (5..120)
      turbBrake: true,    // выбег / тормоз турб. вращения
      tmpnTapV: 1850,     // В (1500..2400)
      tmsAutoMode: true,  // true = авто-расчёт от режима, false = ручная симуляция ТМС
      tmsTPed: 26.0,      // °C
      tmsTFluid: 21.4,    // °C
      tmsPIn: 72.6        // ат
    };

    const SU_EDIT_SCHEMA = {
      prot: [
        { key: 'overloadPct',  label: 'ПЕРЕГРУЗ (I > Iном)',  step: 5,   min: 100, max: 150, fmt: (v) => `${v}% / ${suSettings.overloadSec} с` },
        { key: 'underloadPct', label: 'НЕДОГРУЗ (сухой/газ)', step: 5,   min: 20,  max: 90,  fmt: (v) => `${v}% / ${suSettings.underloadSec} с` },
        { key: 'imbalancePct', label: 'ДИСБАЛАНС ТОКОВ',      step: 1,   min: 5,   max: 30,  fmt: (v) => `≤ ${v}% / 10 с` },
        { key: 'uMin',         label: 'U СЕТИ MIN',           step: 5,   min: 300, max: 380, fmt: (v) => `${v} В` },
        { key: 'uMax',         label: 'U СЕТИ MAX',           step: 5,   min: 400, max: 480, fmt: (v) => `${v} В` },
        { key: 'rWarn',        label: 'R ИЗОЛ. ПРЕДУПР.',     step: 50,  min: 200, max: 2000,fmt: (v) => `${v} кОм` },
        { key: 'rTrip',        label: 'R ИЗОЛ. АВАРИЯ',       step: 25,  min: 50,  max: 1000,fmt: (v) => `${v} кОм` },
        { key: 'pMinAt',       label: 'P ПРИЁМА MIN (ТМС)',   step: 1,   min: 5,   max: 40,  fmt: (v) => `${v.toFixed(1)} ат` },
        { key: 'tPedMax',      label: 'T ОБМОТКИ ПЭД MAX',    step: 5,   min: 60,  max: 140, fmt: (v) => `${v} °C` },
        { key: 'vibMax',       label: 'ВИБРАЦИЯ X/Y MAX',     step: 0.5, min: 1.5, max: 8.0, fmt: (v) => `${v.toFixed(1)} м/с²` }
      ],
      apv: [
        { key: 'fMin',         label: 'F MIN ЧРП',            step: 0.5, min: 30,  max: 45,  fmt: (v) => `${v.toFixed(1)} Гц` },
        { key: 'fMax',         label: 'F MAX ЧРП',            step: 0.5, min: 45,  max: 65,  fmt: (v) => `${v.toFixed(1)} Гц` },
        { key: 'accelSec',     label: 'ВРЕМЯ РАЗГОНА',        step: 5,   min: 5,   max: 60,  fmt: (v) => `${v} с` },
        { key: 'decelSec',     label: 'ВРЕМЯ ТОРМОЖЕНИЯ',     step: 5,   min: 5,   max: 60,  fmt: (v) => `${v} с` },
        { key: 'apvTries',     label: 'АПВ (ПОПЫТОК)',        step: 1,   min: 0,   max: 5,   fmt: (v) => `${v} шт.` },
        { key: 'apvDelayMin',  label: 'ЗАДЕРЖКА АПВ',         step: 5,   min: 5,   max: 120, fmt: (v) => `${v} мин` },
        { key: 'turbBrake',    label: 'ТОРМОЗ ТУРБ. ВРАЩ.',   type: 'bool', fmt: (v) => v ? 'ВКЛ (20 с)' : 'ОТКЛ' }
      ],
      tmpn: [
        { key: 'tmpnTapV',     label: 'ОТПАЙКА ТМПН',         step: 50,  min: 1500, max: 2400, fmt: (v) => `${v} В` }
      ],
      tms: [
        { key: 'tmsAutoMode',  label: 'РЕЖИМ ТМС',            type: 'bool', fmt: (v) => v ? 'АВТО (ДАТЧИК)' : 'РУЧН. (СИМУЛ.)' },
        { key: 'tmsTPed',      label: 'T ОБМОТКИ ПЭД',        step: 5,   min: 0,    max: 160,  fmt: (v) => `${v.toFixed(1)} °C` },
        { key: 'tmsTFluid',    label: 'T ПЛАСТ. ЖИДКОСТИ',    step: 2,   min: 0,    max: 120,  fmt: (v) => `${v.toFixed(1)} °C` },
        { key: 'tmsPIn',       label: 'P ПРИЁМА НАСОСА',      step: 2,   min: 0,    max: 160,  fmt: (v) => `${v.toFixed(1)} ат` }
      ]
    };

    function suSyncFreqRange() {
      ui.espFreq.min = String(suSettings.fMin);
      ui.espFreq.max = String(suSettings.fMax);
      const clamped = Math.max(suSettings.fMin, Math.min(suSettings.fMax, +ui.espFreq.value));
      if (clamped !== +ui.espFreq.value) {
        ui.espFreq.value = clamped.toFixed(1);
        setEspHz(clamped);
      }
    }

    function suAdjustParam(dir) {
      const schema = SU_EDIT_SCHEMA[suView];
      if (!schema || !schema[suParamIdx]) return;
      const p = schema[suParamIdx];
      if (p.type === 'bool') {
        suSettings[p.key] = !suSettings[p.key];
      } else {
        const next = Math.max(p.min, Math.min(p.max, +(suSettings[p.key] + dir * p.step).toFixed(2)));
        suSettings[p.key] = next;
        if (p.key === 'fMin' && suSettings.fMin >= suSettings.fMax) suSettings.fMin = suSettings.fMax - 1;
        if (p.key === 'fMax' && suSettings.fMax <= suSettings.fMin) suSettings.fMax = suSettings.fMin + 1;
        if (p.key === 'rWarn' && suSettings.rWarn < suSettings.rTrip) suSettings.rWarn = suSettings.rTrip;
        if (p.key === 'rTrip' && suSettings.rTrip > suSettings.rWarn) suSettings.rTrip = suSettings.rWarn;
        if (p.key === 'fMin' || p.key === 'fMax') suSyncFreqRange();
        if (p.key === 'tmsTPed' || p.key === 'tmsTFluid' || p.key === 'tmsPIn') {
          suSettings.tmsAutoMode = false;
        }
      }
      renderSuMenu();
    }
    const suEvents = [
      '01/04 15:06 ПУСК ПЭД (АВТО, 46.5 Гц)',
      '01/04 12:43 СТОП: НЕДОГРУЗ (газ)',
      '01/04 12:12 АПВ #1: ОЖИДАНИЕ 30 мин',
      '01/04 08:15 ПОДОГРЕВ ШКАФА: ОТКЛ'
    ];
    function suLogEvent(msg) {
      const now = new Date();
      const ts = `${String(now.getDate()).padStart(2,'0')}/${String(now.getMonth()+1).padStart(2,'0')} ${now.toTimeString().slice(0,5)}`;
      suEvents.unshift(`${ts} ${msg}`);
      if (suEvents.length > 14) suEvents.length = 14;
      if (suView === 'log') renderSuMenu();
    }

    const SU_MENU_ITEMS = [
      { id: 'prot',  label: '1. УСТАВКИ ЗАЩИТ ПЭД' },
      { id: 'apv',   label: '2. АПВ И РЕЖИМЫ ПЧ' },
      { id: 'tms',   label: '3. ТЕЛЕМЕТРИЯ ТМС' },
      { id: 'tmpn',  label: '4. ТМПН И КАБЕЛЬ' },
      { id: 'log',   label: '5. ЖУРНАЛ СОБЫТИЙ' },
      { id: 'hw',    label: '6. СОСТАВ ШКАФА СУ' },
      { id: 'check', label: '7. ПАМЯТКА ТЕХНОЛОГА' }
    ];

    function renderSuMenu() {
      const inStatus = suView === 'status';
      ui.suScreenStatus.classList.toggle('hidden', !inStatus);
      ui.suScreenMenu.classList.toggle('hidden', inStatus);
      const isEditable = Boolean(SU_EDIT_SCHEMA[suView]);
      ui.suArrowsLabel.textContent = suEditing ? 'ИЗМЕН.' : (suView === 'menu' || isEditable ? 'КУРСОР' : (inStatus ? 'ЧАСТОТА' : 'СПИСОК'));
      if (inStatus) return;

      if (suView === 'menu') {
        ui.suMenuTitle.textContent = 'ГЛАВНОЕ МЕНЮ СУ';
        ui.suMenuBreadcrumb.textContent = `${suMenuIdx + 1}/${SU_MENU_ITEMS.length}`;
        ui.suMenuHint.textContent = 'OK / КЛИК — ОТКРЫТЬ';
        ui.suMenuBody.innerHTML = SU_MENU_ITEMS.map((it, idx) => {
          const sel = idx === suMenuIdx;
          return `<button type="button" data-sumenu="${it.id}" class="w-full text-left px-1.5 py-0.5 rounded font-semibold transition ${sel ? 'bg-[#111d14] text-[#c8d8c7]' : 'hover:bg-[#111d14]/15'}">${sel ? '▸ ' : '&nbsp; '}${it.label}</button>`;
        }).join('');
        ui.suMenuBody.querySelectorAll('[data-sumenu]').forEach((b) => {
          b.addEventListener('click', () => {
            suMenuIdx = SU_MENU_ITEMS.findIndex((x) => x.id === b.dataset.sumenu);
            suView = b.dataset.sumenu;
            renderSuMenu();
          });
        });
        return;
      }

      ui.suMenuHint.textContent = 'МЕНЮ: СПИСОК · ESC: НАЗАД';
      ui.suMenuBreadcrumb.textContent = 'ИНФО';
      const row = (k, v) => `<div class="flex justify-between gap-2 border-b border-[#8b998b]/45 py-0.5"><span>${k}</span><span class="font-bold text-right tabular-nums">${v}</span></div>`;

      const renderEditableList = (title, schema, extraRowsHtml = '') => {
        ui.suMenuTitle.textContent = title;
        ui.suMenuBreadcrumb.textContent = suEditing ? 'РЕД. ▲▼' : `${suParamIdx + 1}/${schema.length}`;
        ui.suMenuHint.textContent = suEditing ? '▲▼: ЗНАЧ. · OK: СОХР.' : 'OK / КЛИК: ИЗМЕНИТЬ';
        ui.suMenuBody.innerHTML = schema.map((p, i) => {
          const sel = i === suParamIdx;
          const ed = sel && suEditing;
          const valStr = p.fmt(suSettings[p.key]);
          return `<button type="button" data-suparam="${i}" class="w-full flex justify-between gap-2 text-left px-1 py-0.5 rounded border-b border-[#8b998b]/45 transition ${ed ? 'bg-[#0e6b43] text-white font-bold' : sel ? 'bg-[#111d14] text-[#c8d8c7] font-semibold' : 'hover:bg-[#111d14]/12'}"><span>${sel ? (ed ? '✎ ' : '▸ ') : '&nbsp; '}${p.label}</span><span class="font-bold text-right tabular-nums">${ed ? '◀ ' + valStr + ' ▶' : valStr}</span></button>`;
        }).join('') + extraRowsHtml;
        ui.suMenuBody.querySelectorAll('[data-suparam]').forEach((b) => {
          b.addEventListener('click', () => {
            const idx = Number(b.dataset.suparam);
            if (suParamIdx === idx && suEditing) {
              const p = schema[idx];
              suEditing = false;
              suLogEvent(`УСТАВКА: ${p.label} = ${p.fmt(suSettings[p.key])}`);
            } else {
              suParamIdx = idx;
              suEditing = true;
            }
            renderSuMenu();
          });
        });
      };

      if (suView === 'prot') {
        renderEditableList('1. УСТАВКИ ЗАЩИТ ПЭД', SU_EDIT_SCHEMA.prot);
      } else if (suView === 'apv') {
        renderEditableList(
          '2. АПВ И РЕЖИМЫ ПЧ',
          SU_EDIT_SCHEMA.apv,
          `<div class="mt-1 pt-0.5 opacity-85 text-[9.5px]">${row('РЕЖИМ СТАНЦИИ', suAutoMode ? 'АВТОМАТ' : 'РУЧНОЙ')}${row('ФАЗИРОВКА (ВРАЩ.)', 'ПРЯМАЯ A-B-C')}${row('ОБОГРЕВ ШКАФА (ХЛ)', suHeatOn ? 'ВКЛ (РУЧ.)' : 'АВТО < +5 °C')}</div>`
        );
      } else if (suView === 'tms') {
        renderEditableList(
          '3. ТЕЛЕМЕТРИЯ ТМС',
          SU_EDIT_SCHEMA.tms,
          `<div class="mt-1 opacity-90">${row('СТАТУС КАНАЛА', ui.tmsStatus ? ui.tmsStatus.textContent : 'ОНЛАЙН')}${row('R ИЗОЛ. КАБ.+ПЭД', `${ui.tmsR ? ui.tmsR.textContent : '9999'} кОм`)}${row('ВИБРАЦИЯ X/Y', `${ui.tmsVxy ? ui.tmsVxy.textContent : '1.15'} м/с²`)}${row('ВИБРАЦИЯ Z', `${ui.tmsVz ? ui.tmsVz.textContent : '0.19'} м/с²`)}</div>` +
          `<div class="text-[9.5px] pt-1 opacity-85 leading-snug">Измени T обмотки, T жидкости или P приёма через OK / ▲▼ — включится ручная симуляция ТМС.</div>`
        );
      } else if (suView === 'tmpn') {
        renderEditableList(
          '4. ТМПН И КАБЕЛЬ',
          SU_EDIT_SCHEMA.tmpn,
          `<div class="mt-1 opacity-90">${row('ТИП ТРАНСФОРМАТ.', 'ТМПН-250/3')}${row('U ВХОДА (ОТ ПЧ)', '380–400 В')}${row('КАБЕЛЬ ПОГРУЖНОЙ', 'КПБП 3×16 мм²')}${row('ПОТЕРИ В КАБЕЛЕ', '≈ 5–10% U')}${row('U/f ХАРАКТЕРИСТИКА', 'КВАДР. + БУСТ')}</div>` +
          `<div class="text-[9.5px] pt-1 opacity-85 leading-snug">Нажмите OK на «ОТПАЙКА ТМПН», чтобы изменить напряжение (1500–2400 В).</div>`
        );
      } else if (suView === 'log') {
        ui.suMenuTitle.textContent = '5. ЖУРНАЛ СОБЫТИЙ';
        ui.suMenuBody.innerHTML = suEvents.map((e) => `<div class="border-b border-[#8b998b]/45 py-0.5 text-[9.8px]">${e}</div>`).join('');
      } else if (suView === 'hw') {
        ui.suMenuTitle.textContent = '6. СОСТАВ ШКАФА СУ';
        const parts = [
          ['QF Вводной автомат', 'защита от КЗ и отключение питания'],
          ['ЭМС / сетевой дроссель', 'гашение гармоник и защита сети'],
          ['Выпрямитель + DC-шина', 'преобразование AC 380В → DC'],
          ['Инвертор IGBT (ЧРП)', 'формирование частоты 35–55 Гц'],
          ['Синусный dU/dt фильтр', 'защита изоляции кабеля и ПЭД'],
          ['Контроллер (ПЛК)', 'логика, АПВ, защиты, журнал'],
          ['Наземный блок ТМС', 'демодуляция P/T/вибрации/R'],
          ['Датчики I, U и КИ', 'фазные токи, напряжения, мегаом'],
          ['Обогрев и вентиляция', 'ТЭН + термостат (исполн. ХЛ)'],
          ['Связь (Modbus/GSM)', 'RS-485, телеметрия на куст/ЦДНГ']
        ];
        ui.suMenuBody.innerHTML = parts.map(([t, d]) =>
          `<div class="border-b border-[#8b998b]/45 py-0.5 leading-tight"><div class="font-bold">${t}</div><div class="text-[9.2px] opacity-85">${d}</div></div>`
        ).join('');
      } else if (suView === 'check') {
        ui.suMenuTitle.textContent = '7. ПАМЯТКА ТЕХНОЛОГА';
        const steps = [
          '1. Перед пуском проверить поз. 3, 4, 7 и ШДФ (поз. 14).',
          '2. Убедиться, что R изоляции ≥ 500 кОм (≥ 0.5 МОм).',
          '3. Проверить отпайку ТМПН и правильность фазировки.',
          '4. После пуска сверить I A/B/C, COS φ и загрузку %.',
          '5. Контролировать Pприёма (нет ли срыва/газа) и TПЭД.',
          '6. При клине/перегрузе или низком R — ПУСК запрещён.'
        ];
        ui.suMenuBody.innerHTML = steps.map((s) => `<div class="border-b border-[#8b998b]/40 py-0.5 text-[9.8px] leading-snug">${s}</div>`).join('');
      }
    }

    ui.btnOpenSuModal.addEventListener('click', () => { renderSuMenu(); openSuModal(); });
    ui.btnCloseSuModalTop.addEventListener('click', closeSuModal);
    ui.suMenuBtn.addEventListener('click', () => {
      suEditing = false;
      suParamIdx = 0;
      suView = (suView === 'menu') ? 'status' : 'menu';
      renderSuMenu();
    });
    ui.suOkBtn.addEventListener('click', () => {
      if (suView === 'status') {
        suView = 'menu';
      } else if (suView === 'menu') {
        suView = SU_MENU_ITEMS[suMenuIdx].id;
        suParamIdx = 0;
        suEditing = false;
      } else if (SU_EDIT_SCHEMA[suView]) {
        if (suEditing) {
          const p = SU_EDIT_SCHEMA[suView][suParamIdx];
          suEditing = false;
          suLogEvent(`УСТАВКА: ${p.label} = ${p.fmt(suSettings[p.key])}`);
        } else {
          suEditing = true;
        }
      } else {
        suView = 'menu';
      }
      renderSuMenu();
    });
    ui.suEscBtn.addEventListener('click', () => {
      if (suEditing) {
        suEditing = false;
        renderSuMenu();
      } else if (suView === 'menu') {
        suView = 'status';
        renderSuMenu();
      } else if (suView !== 'status') {
        suView = 'menu';
        renderSuMenu();
      } else {
        closeSuModal();
      }
    });
    ui.suModal.addEventListener('click', (e) => { if (e.target === ui.suModal) closeSuModal(); });

    ui.suStartBtn.addEventListener('click', () => {
      espRunning = true;
      syncEspUI();
      suLogEvent(`ПУСК ПЭД (${suAutoMode ? 'АВТО' : 'РУЧ'}, ${(+ui.espFreq.value).toFixed(1)} Гц)`);
    });
    ui.suStopBtn.addEventListener('click', () => {
      espRunning = false;
      const now = new Date();
      ui.suLcdLastStop.textContent = `${String(now.getDate()).padStart(2,'0')}/${String(now.getMonth()+1).padStart(2,'0')}/${String(now.getFullYear()).slice(-2)} ${now.toTimeString().slice(0,8)}`;
      syncEspUI();
      suLogEvent('СТОП ОПЕРАТОРОМ');
    });
    ui.suFreqUp.addEventListener('click', () => {
      ui.espFreq.value = Math.min(suSettings.fMax, +ui.espFreq.value + 0.5).toFixed(1);
      setEspHz(Number(ui.espFreq.value));
    });
    ui.suFreqDn.addEventListener('click', () => {
      ui.espFreq.value = Math.max(suSettings.fMin, +ui.espFreq.value - 0.5).toFixed(1);
      setEspHz(Number(ui.espFreq.value));
    });
    ui.suNavUp.addEventListener('click', () => {
      if (suView === 'status') {
        suView = 'menu';
        renderSuMenu();
      } else if (suEditing && SU_EDIT_SCHEMA[suView]) {
        suAdjustParam(+1);
      } else if (suView === 'menu') {
        suMenuIdx = (suMenuIdx - 1 + SU_MENU_ITEMS.length) % SU_MENU_ITEMS.length;
        renderSuMenu();
      } else if (SU_EDIT_SCHEMA[suView]) {
        const len = SU_EDIT_SCHEMA[suView].length;
        suParamIdx = (suParamIdx - 1 + len) % len;
        renderSuMenu();
      } else {
        ui.suMenuBody.scrollTop -= 42;
      }
    });
    ui.suNavDn.addEventListener('click', () => {
      if (suView === 'status') {
        suView = 'menu';
        renderSuMenu();
      } else if (suEditing && SU_EDIT_SCHEMA[suView]) {
        suAdjustParam(-1);
      } else if (suView === 'menu') {
        suMenuIdx = (suMenuIdx + 1) % SU_MENU_ITEMS.length;
        renderSuMenu();
      } else if (SU_EDIT_SCHEMA[suView]) {
        const len = SU_EDIT_SCHEMA[suView].length;
        suParamIdx = (suParamIdx + 1) % len;
        renderSuMenu();
      } else {
        ui.suMenuBody.scrollTop += 42;
      }
    });
    ui.suNavLeft.addEventListener('click', () => {
      if (suEditing && SU_EDIT_SCHEMA[suView]) {
        suAdjustParam(-1);
      } else if (suView === 'menu') {
        suView = 'status';
        renderSuMenu();
      } else if (suView !== 'status') {
        suView = 'menu';
        renderSuMenu();
      }
    });
    ui.suNavRight.addEventListener('click', () => {
      if (suView === 'status') {
        suView = 'menu';
        renderSuMenu();
      } else if (suView === 'menu') {
        suView = SU_MENU_ITEMS[suMenuIdx].id;
        suParamIdx = 0;
        suEditing = false;
        renderSuMenu();
      } else if (suEditing && SU_EDIT_SCHEMA[suView]) {
        suAdjustParam(+1);
      } else if (SU_EDIT_SCHEMA[suView]) {
        suEditing = true;
        renderSuMenu();
      }
    });
    ui.suModeToggle.addEventListener('click', () => {
      suAutoMode = !suAutoMode;
      suLogEvent(`РЕЖИМ: ${suAutoMode ? 'АВТОМАТ' : 'РУЧНОЙ'}`);
      if (suView === 'apv') renderSuMenu();
    });
    ui.suHeatBtn.addEventListener('click', () => {
      suHeatOn = !suHeatOn;
      suLogEvent(`ПОДОГРЕВ ШКАФА: ${suHeatOn ? 'ВКЛ' : 'ОТКЛ'}`);
      if (suView === 'apv') renderSuMenu();
    });

    ui.btnEspToggle.addEventListener('click', () => {
      espRunning = !espRunning;
      syncEspUI();
    });

    function syncSamplerUI() {
      ui.btnSampler.textContent = samplerOpen ? 'Закрыть кран' : 'Открыть кран';
      ui.btnSampler.className = samplerOpen
        ? 'py-1.5 px-2 rounded-lg bg-amber-600/35 border border-amber-400/70 text-[10.5px] text-amber-200 font-semibold transition'
        : 'py-1.5 px-2 rounded-lg bg-white/[0.05] border border-white/10 text-[10.5px] text-slate-200 hover:border-amber-400/50 transition';
    }
    ui.btnSampler.addEventListener('click', () => { samplerOpen = !samplerOpen; syncSamplerUI(); });
    ui.btnEmptyBottle.addEventListener('click', () => { sampleFill = 0; });

    function syncXrayUI() {
      const xrayOn = ui.chkXray.checked;
      matPipeShell.transparent = xrayOn;
      matPipeShell.opacity = xrayOn ? 0.55 : 1.0;
      matPipeShell.depthWrite = !xrayOn;
      matPipeShell.needsUpdate = true;

      casingShellMaterials.forEach((m) => {
        m.transparent = xrayOn;
        m.opacity = xrayOn ? 0.46 : 1.0;
        m.depthWrite = !xrayOn;
        m.needsUpdate = true;
      });
      nktMat.transparent = xrayOn;
      nktMat.opacity = xrayOn ? 0.35 : 0.9;
      nktMat.needsUpdate = true;
    }
    ui.btnToggleXray.addEventListener('click', () => { ui.chkXray.checked = !ui.chkXray.checked; syncXrayUI(); });
    ui.chkXray.addEventListener('change', syncXrayUI);

    ui.chkFlow.addEventListener('change', () => {
      flowGroup.visible = ui.chkFlow.checked && (typeof wellMode === "undefined" || (wellMode === "esp" && (typeof krsOp === "undefined" || krsOp === "none")));
      ui.flowLegend.style.display = ui.chkFlow.checked ? 'block' : 'none';
    });

    function toggleBRS(key) {
      const b = brsPlugs[key];
      if (!b) return;
      b.open = !b.open;
      const btnMap = { top: ui.btnBrsTop, mid: ui.btnBrsMid, low: ui.btnBrsLow };
      const labelMap = { top: 'Буфер.', mid: 'Затруб.', low: 'Кол.гол.' };
      const btn = btnMap[key];
      if (btn) {
        btn.textContent = b.open ? `${labelMap[key]} ОТКР.` : `${labelMap[key]} ✓`;
        btn.className = b.open
          ? 'py-1.5 px-1.5 rounded-lg bg-rose-600/30 border border-rose-500/60 text-[10px] text-rose-200 font-semibold transition'
          : 'py-1.5 px-1.5 rounded-lg bg-white/[0.05] border border-white/10 text-[10px] text-slate-200 hover:border-rose-500/40 transition';
      }
    }
    ui.btnBrsTop.addEventListener('click', () => toggleBRS('top'));
    ui.btnBrsMid.addEventListener('click', () => toggleBRS('mid'));
    ui.btnBrsLow.addEventListener('click', () => toggleBRS('low'));

    // Camera presets
    function goCam(pos, target) {
      camera.position.set(...pos);
      controls.target.set(...target);
      controls.update();
    }
    ui.camAll.addEventListener('click', () => goCam([6.8, 3.8, 17.5], [0.4, -1.5, -0.4]));
    ui.camTree.addEventListener('click', () => goCam([5.6, 5.2, 13.8], [-0.35, 4.1, 0]));
    ui.camSU.addEventListener('click', () => goCam([4.9, 2.2, 3.4], [4.1, 1.3, -2.2]));
    ui.camESP.addEventListener('click', () => goCam([2.8, -8.6, 8.2], [0, -8.9, 0]));
    ui.camCasing.addEventListener('click', () => goCam([4.6, -5.2, 12.2], [0, -5.8, 0]));
    ui.btnResetView.addEventListener('click', () => goCam([6.8, 3.8, 17.5], [0.4, -1.5, -0.4]));

    // Tab switching
    function setTab(active) {
      ui.viewCtrl.classList.toggle('hidden', active !== 'ctrl');
      ui.viewSpec.classList.toggle('hidden', active !== 'spec');
      ui.viewEsp.classList.toggle('hidden', active !== 'esp');
      ui.viewKrs.classList.toggle('hidden', active !== 'krs');
      const clsOn = 'py-1.5 rounded-lg font-medium bg-rose-600 text-white transition';
      const clsOff = 'py-1.5 rounded-lg font-medium text-slate-400 hover:text-white transition';
      ui.tabCtrl.className = active === 'ctrl' ? clsOn : clsOff;
      ui.tabSpec.className = active === 'spec' ? clsOn : clsOff;
      ui.tabEsp.className = active === 'esp' ? clsOn : clsOff;
      ui.tabKrs.className = active === 'krs' ? clsOn : clsOff;
    }
    ui.tabCtrl.addEventListener('click', () => setTab('ctrl'));
    ui.tabSpec.addEventListener('click', () => setTab('spec'));
    ui.tabEsp.addEventListener('click', () => setTab('esp'));
    ui.tabKrs.addEventListener('click', () => setTab('krs'));

    // Raycaster for 3D interactions
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    const tooltip = document.getElementById('callout-tooltip');
    const ttTitle = document.getElementById('tt-title');
    const ttDesc = document.getElementById('tt-desc');
    const wheelSpinners = wheels.map((w) => w.spinner);
    let downPos = { x: 0, y: 0 };

    let toastTimer = null;
    const actionToast = document.getElementById('action-toast');
    function showActionToast(msg, isWarn = false) {
      if (!actionToast) return;
      actionToast.textContent = msg;
      actionToast.className = isWarn
        ? 'pointer-events-none fixed bottom-16 left-1/2 -translate-x-1/2 z-40 rounded-full bg-black/90 border border-amber-400/60 px-3.5 py-1.5 text-[11px] font-semibold text-amber-200 shadow-2xl backdrop-blur-md whitespace-nowrap'
        : 'pointer-events-none fixed bottom-16 left-1/2 -translate-x-1/2 z-40 rounded-full bg-black/90 border border-emerald-400/50 px-3.5 py-1.5 text-[11px] font-semibold text-emerald-200 shadow-2xl backdrop-blur-md whitespace-nowrap';
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => actionToast.classList.add('hidden'), 1800);
    }

    // Wire upgraded bottom quick-bar buttons & vertical depth scrubber
    const depthSlider = document.getElementById('depthSlider');
    const depthReadout = document.getElementById('depthReadout');
    const depthScrubberPanel = document.getElementById('depth-scrubber');
    const btnToggleDepthScrubber = document.getElementById('btnToggleDepthScrubber');
    const depthScrubberArrow = document.getElementById('depthScrubberArrow');
    if (btnToggleDepthScrubber && depthScrubberPanel) {
      btnToggleDepthScrubber.addEventListener('click', () => {
        const isClosed = depthScrubberPanel.classList.contains('hidden');
        depthScrubberPanel.classList.toggle('hidden', !isClosed);
        depthScrubberPanel.classList.toggle('flex', isClosed);
        if (depthScrubberArrow) depthScrubberArrow.textContent = isClosed ? '›' : '‹';
      });
    }
    const qPumpToggle = document.getElementById('qPumpToggle');

    function updateDepthReadoutFromY(ty) {
      if (!depthReadout) return;
      if (ty >= 0.05) {
        depthReadout.textContent = `+${ty.toFixed(1)} м`;
      } else {
        const m = Math.round(Math.min(1700, Math.max(0, (-ty / 12.24) * 1700)));
        depthReadout.textContent = `${m} м`;
      }
    }

    function syncQuickPumpBtn() {
      if (!qPumpToggle) return;
      if (espRunning) {
        qPumpToggle.textContent = '■';
        qPumpToggle.title = 'Остановить УЭЦН';
        qPumpToggle.className = 'px-2 py-1.5 rounded-xl text-[11px] font-bold bg-rose-600/85 hover:bg-rose-500 text-white active:scale-95 transition whitespace-nowrap';
      } else {
        qPumpToggle.textContent = '▶';
        qPumpToggle.title = 'Запустить УЭЦН';
        qPumpToggle.className = 'px-2 py-1.5 rounded-xl text-[11px] font-bold bg-emerald-600/85 hover:bg-emerald-500 text-white active:scale-95 transition whitespace-nowrap';
      }
    }
    setInterval(syncQuickPumpBtn, 400);

    document.getElementById('qCamAll')?.addEventListener('click', () => {
      document.getElementById('camAll')?.click();
      if (depthSlider) depthSlider.value = 34;
      updateDepthReadoutFromY(-1.5);
    });
    document.getElementById('qCamTree')?.addEventListener('click', () => {
      document.getElementById('camTree')?.click();
      if (depthSlider) depthSlider.value = 0;
      updateDepthReadoutFromY(4.1);
    });
    document.getElementById('qCamEsp')?.addEventListener('click', () => {
      document.getElementById('camESP')?.click();
      if (depthSlider) depthSlider.value = 79;
      updateDepthReadoutFromY(-8.9);
    });
    document.getElementById('qCamHoriz')?.addEventListener('click', () => {
      goCam([2.9, -11.4, 8.6], [2.4, -12.0, 0]);
      if (depthSlider) depthSlider.value = 100;
      updateDepthReadoutFromY(-12.24);
    });
    qPumpToggle?.addEventListener('click', () => {
      if (wellMode !== 'esp' || krsOp !== 'none') {
        showActionToast('Переключи режим на «Эксплуатация»', true);
        return;
      }
      espRunning = !espRunning;
      syncEspUI();
      syncQuickPumpBtn();
      showActionToast(espRunning ? 'УЭЦН запущена' : 'УЭЦН остановлена', !espRunning);
    });
    document.getElementById('qOpenSu')?.addEventListener('click', () => { if (typeof openSuModal === 'function') openSuModal(); });
    document.getElementById('qZoomIn')?.addEventListener('click', () => document.getElementById('btnZoomIn')?.click());
    document.getElementById('qZoomOut')?.addEventListener('click', () => document.getElementById('btnZoomOut')?.click());

    depthSlider?.addEventListener('input', () => {
      const pct = Number(depthSlider.value) / 100;
      const newTargetY = THREE.MathUtils.lerp(4.1, -12.24, pct);
      const dy = newTargetY - controls.target.y;
      controls.target.y = newTargetY;
      camera.position.y += dy;
      controls.update();
      updateDepthReadoutFromY(newTargetY);
    });

    // Reliable mobile tap detection (15px tolerance instead of tiny 6px)
    let ngDraggingBtn = -1;
    renderer.domElement.addEventListener('pointerdown', (e) => {
      downPos.x = e.clientX;
      downPos.y = e.clientY;
      if (e.pointerType === 'mouse') {
        ngDraggingBtn = e.button;
        if (e.button === 1) renderer.domElement.style.cursor = 'move';
        else if (e.button === 2) renderer.domElement.style.cursor = 'grabbing';
      }
    });
    window.addEventListener('pointerup', () => { ngDraggingBtn = -1; });
    renderer.domElement.addEventListener('pointerup', (e) => {
      if (e.pointerType === 'mouse' && e.button !== 0) return;
      if (Math.hypot(e.clientX - downPos.x, e.clientY - downPos.y) > 15) return;
      pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);

      const suHits = raycaster.intersectObjects(interactiveSuButtons, false);
      if (suHits.length > 0) {
        const hitData = suHits[0].object.userData;
        if (hitData.openSuModal) {
          openSuModal();
        } else {
          espRunning = hitData.suAction === 'start';
          syncEspUI();
          openSuModal();
        }
        return;
      }

      const chokeHits = raycaster.intersectObject(chokeKnob, false);
      if (chokeHits.length > 0) {
        const curIdx = CHOKE_SIZES.indexOf(Number(ui.selChoke.value));
        const nextMm = CHOKE_SIZES[(curIdx + 1) % CHOKE_SIZES.length];
        setChokeSize(nextMm);
        return;
      }

      const gaugeHits = raycaster.intersectObjects(interactiveGaugeMeshes, true);
      if (gaugeHits.length > 0) {
        let obj = gaugeHits[0].object;
        while (obj && !obj.userData.gaugeKey) obj = obj.parent;
        const k = obj?.userData?.gaugeKey;
        if (k && k in gaugeRemoved) {
          gaugeRemoved[k] = !gaugeRemoved[k];
          const names = { top: 'Pбуф', mid: 'Pзат', low: 'Pмкп', line: 'Pлин' };
          if (gaugeRemoved[k]) {
            const unsafe = !!kvdState[k];
            showActionToast(
              unsafe
                ? `ОПАСНО: манометр ${names[k]} снят при открытом КВД!`
                : `Манометр ${names[k]}: ОТКРУЧЕН (КВД закрыт)`,
              unsafe
            );
          } else {
            showActionToast(`Манометр ${names[k]}: ЗАКРУЧЕН на место`, false);
          }
          return;
        }
      }

      const kvdHits = raycaster.intersectObjects(interactiveKvdMeshes, true);
      if (kvdHits.length > 0) {
        let obj = kvdHits[0].object;
        while (obj && !obj.userData.kvdKey) obj = obj.parent;
        const k = obj?.userData?.kvdKey;
        if (k && k in kvdState) {
          kvdState[k] = !kvdState[k];
          const names = { top: 'Pбуф', mid: 'Pзат', low: 'Pмкп', line: 'Pлин' };
          showActionToast(`КВД ${names[k] || k}: ${kvdState[k] ? 'ОТКРЫТ (замер)' : 'ЗАКРЫТ (манометр отсечён)'}`, !kvdState[k]);
          return;
        }
      }

      const cvHits = raycaster.intersectObjects(interactiveCheckValveMeshes, true);
      if (cvHits.length > 0) {
        ui.chkValve.checked = !ui.chkValve.checked;
        showActionToast(ui.chkValve.checked ? 'Клапан (8): В РАБОТЕ' : 'Клапан (8): ОТКЛЮЧЁН (байпас)', !ui.chkValve.checked);
        return;
      }

      const lubCapHits = raycaster.intersectObjects(interactiveLubCapMeshes, true);
      if (lubCapHits.length > 0) { lubPlugOpen = !lubPlugOpen; syncLubPlugUI(); return; }

      const sampHits = raycaster.intersectObjects(interactiveSamplerMeshes, true);
      if (sampHits.length > 0) { samplerOpen = !samplerOpen; syncSamplerUI(); return; }

      const brsHits = raycaster.intersectObjects(brsMeshes, true);
      if (brsHits.length > 0) {
        let obj = brsHits[0].object;
        while (obj && !obj.userData.brsKey) obj = obj.parent;
        if (obj?.userData?.brsKey) { toggleBRS(obj.userData.brsKey); return; }
      }

      const hits = raycaster.intersectObjects(wheelSpinners, true);
      if (hits.length > 0) {
        let obj = hits[0].object;
        while (obj && !obj.userData.groupKey) obj = obj.parent;
        const key = obj?.userData?.groupKey;
        if (key && sliderMap[key]) {
          const cur = parseFloat(sliderMap[key].value);
          const nextOpen = cur <= 0.5;
          sliderMap[key].value = nextOpen ? '1' : '0';
          sliderMap[key].dispatchEvent(new Event('input'));
          showActionToast(`Задвижка ${key}: ${nextOpen ? 'ОТКРЫТА' : 'ЗАКРЫТА'}`, !nextOpen);
        }
      }
    });

    window.addEventListener('pointermove', (e) => {
      pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      if (calloutsGroup.visible) {
        const hits = raycaster.intersectObjects(calloutSprites, false);
        if (hits.length > 0) {
          const d = hits[0].object.userData;
          ttTitle.textContent = `${d.badgeLabel}: ${d.title}`;
          ttDesc.textContent = d.desc;
          tooltip.style.left = `${Math.min(window.innerWidth - 275, e.clientX + 14)}px`;
          tooltip.style.top = `${Math.max(12, e.clientY + 14)}px`;
          tooltip.classList.remove('hidden');
          renderer.domElement.style.cursor = 'pointer';
          return;
        }
      }
      const hit = raycaster.intersectObjects(wheelSpinners, true).length > 0 ||
                  raycaster.intersectObjects(brsMeshes, true).length > 0 ||
                  raycaster.intersectObjects(interactiveSamplerMeshes, true).length > 0 ||
                  raycaster.intersectObjects(interactiveSuButtons, false).length > 0 || raycaster.intersectObjects(interactiveLubCapMeshes, true).length > 0 || raycaster.intersectObjects(interactiveCheckValveMeshes, true).length > 0 || raycaster.intersectObjects(interactiveKvdMeshes, true).length > 0 || raycaster.intersectObjects(interactiveGaugeMeshes, true).length > 0;
      if (ngDraggingBtn === 1) renderer.domElement.style.cursor = 'move';
      else if (ngDraggingBtn === 2) renderer.domElement.style.cursor = 'grabbing';
      else renderer.domElement.style.cursor = hit ? 'pointer' : 'default';
      tooltip.classList.add('hidden');
    });

    let hudOpen = window.innerWidth >= 768;
    function syncHudVisibility() {
      ui.hud.classList.remove('md:translate-x-0');
      ui.hud.classList.toggle('translate-x-[115%]', !hudOpen);
      ui.hud.classList.toggle('translate-x-0', hudOpen);
      ui.hud.classList.toggle('pointer-events-none', !hudOpen);
    }
    syncHudVisibility();
    ui.hudToggle.addEventListener('click', () => {
      hudOpen = !hudOpen;
      syncHudVisibility();
    });

    let is3DMode = true;
    ui.btnMode3D.addEventListener('click', () => {
      is3DMode = !is3DMode;
      controls.enableRotate = is3DMode;
      if (is3DMode) {
        ui.modeText.textContent = '3D режим';
        ui.modeDot.className = 'w-2 h-2 rounded-full bg-emerald-400';
        ui.modePill.className = 'w-7 h-4 rounded-full bg-rose-600 relative transition';
        ui.modeKnob.className = 'absolute top-0.5 right-0.5 w-3 h-3 rounded-full bg-white transition-all';
        goCam([6.8, 3.8, 17.5], [0.4, -1.5, -0.4]);
      } else {
        ui.modeText.textContent = '2D чертёж';
        ui.modeDot.className = 'w-2 h-2 rounded-full bg-sky-400';
        ui.modePill.className = 'w-7 h-4 rounded-full bg-slate-700 relative transition';
        ui.modeKnob.className = 'absolute top-0.5 left-0.5 w-3 h-3 rounded-full bg-slate-300 transition-all';
        goCam([0, -2.2, 24], [0, -2.2, 0]);
      }
    });

    function zoomCamera(factor) {
      const dir = new THREE.Vector3().subVectors(camera.position, controls.target);
      dir.multiplyScalar(factor);
      dir.setLength(THREE.MathUtils.clamp(dir.length(), controls.minDistance, controls.maxDistance));
      camera.position.copy(controls.target).add(dir);
      controls.update();
    }
    ui.btnZoomIn.addEventListener('click', () => zoomCamera(0.82));
    ui.btnZoomOut.addEventListener('click', () => zoomCamera(1.22));

    function syncCalloutsUI() {
      calloutsGroup.visible = ui.chkLabels.checked && (typeof wellMode === 'undefined' || wellMode === 'esp');
      ui.btnToggleCallouts.className = ui.chkLabels.checked
        ? 'px-2.5 py-1.5 rounded-xl bg-rose-600/90 border border-rose-400/30 text-[10.5px] font-medium text-white hover:bg-rose-500 backdrop-blur-xl shadow-lg text-left transition active:scale-95'
        : 'px-2.5 py-1.5 rounded-xl bg-[#050608]/90 border border-white/10 text-[10.5px] font-medium text-slate-300 hover:bg-white/10 backdrop-blur-xl shadow-lg text-left transition active:scale-95';
    }
    ui.btnToggleCallouts.addEventListener('click', () => { ui.chkLabels.checked = !ui.chkLabels.checked; syncCalloutsUI(); });
    ui.chkLabels.addEventListener('change', syncCalloutsUI);

    ui.btnExportGLB.addEventListener('click', () => {
      const exporter = new GLTFExporter();
      exporter.parse(scene, (res) => {
        const blob = new Blob([res], { type: 'application/octet-stream' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'ESP-AFK-E6-80x80x21-HL.glb';
        a.click();
        URL.revokeObjectURL(url);
        ui.exportStatus.textContent = 'Сохранено: ESP-AFK-E6-80x80x21-HL.glb';
        ui.exportStatus.classList.remove('hidden');
        setTimeout(() => ui.exportStatus.classList.add('hidden'), 3000);
      }, () => {
        ui.exportStatus.textContent = 'Ошибка экспорта GLB';
        ui.exportStatus.classList.remove('hidden');
      }, { binary: true });
    });


    ui.btnShareApp.addEventListener('click', async () => {
      const fullHtml = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
      const fileName = 'Skvazhina-UECN-AFK-E6.html';
      const blob = new Blob([fullHtml], { type: 'text/html;charset=utf-8' });
      const file = new File([blob], fileName, { type: 'text/html' });

      if (navigator.canShare && navigator.canShare({ files: [file] })) {
        try {
          await navigator.share({
            title: '3D Скважина с УЭЦН и АФК Э6-80х80х21 ХЛ',
            text: 'Открой файл в браузере (Chrome/Safari) — работает как интерактивное 3D-приложение.',
            files: [file]
          });
          ui.exportStatus.textContent = 'Файл отправлен!';
          ui.exportStatus.classList.remove('hidden');
          setTimeout(() => ui.exportStatus.classList.add('hidden'), 3000);
          return;
        } catch (err) {
          if (err && err.name === 'AbortError') return;
        }
      }

      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = fileName;
      a.click();
      URL.revokeObjectURL(url);
      ui.exportStatus.textContent = 'Скачано: ' + fileName + ' (перешли файл друзьям)';
      ui.exportStatus.classList.remove('hidden');
      setTimeout(() => ui.exportStatus.classList.add('hidden'), 4000);
    });

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2.5));
    });

    // -------------------------------------------------------------------------
    // 13. Animation Loop (ESP Physics, Ammeter, Shok Ball, Multiphase Flow)
    // -------------------------------------------------------------------------
    const clock = new THREE.Clock();
    let rotorSpeed = 0;
    let dynBufP = 12.0;   // Динамическое давление в буфере (МПа)
    let dynAnnP = 4.5;    // Динамическое давление в затрубье (МПа)
    let dynLowP = 0.0;    // Межколоночное давление МКП (в норме 0 МПа!)
    let gTopDisp = 0, gMidDisp = 0, gLowDisp = 0;

    function updateParticleSet(list, instMesh, dt, time, segRates, segActive, isGas, gasShare, bufferOilOn = true) {
      let idx = 0;
      for (let i = 0; i < list.length; i++) {
        const p = list[i];
        const sid = p.seg.id;
        const rate = segRates[sid] || 0;
        const active = segActive[sid] && rate > 0.01;
        const phaseRatio = isGas ? gasShare : Math.max(0.12, 1 - gasShare * 0.8);
        const oilBlockedOut = !isGas && sid === 'outflow' && !bufferOilOn;
        const visibleByShare = oilBlockedOut ? false : ((sid === 'sampler' || sid === 'annGasL' || sid === 'annGasR' || (isGas && sid === 'outflow' && !bufferOilOn)) ? true : (((i % 20) / 20) < phaseRatio));

        if (!active || !visibleByShare) {
          _dummy.scale.set(0, 0, 0);
          _dummy.position.set(0, -100, 0);
          _dummy.updateMatrix();
          instMesh.setMatrixAt(idx++, _dummy.matrix);
          continue;
        }

        const speedFactor = isGas ? 1.28 : 0.88;
        p.t = (p.t + dt * p.seg.speed * rate * p.speedMul * speedFactor) % 1.0;
        p.seg.curve.getPoint(p.t, _pt);
        p.seg.curve.getTangent(p.t, _tan);

        const isJet = sid === 'topJet' || sid === 'midJet' || sid === 'lowJet' || sid === 'lubJet' || (sid === 'outflow' && p.t > 0.82);
        const spread = isJet ? (sid === 'outflow' ? (p.t - 0.82) * 1.3 : p.t * 0.34) : 0;
        let yBias = p.seg.horizontal && !isJet ? (isGas ? 0.075 : -0.055) : 0;

        const swirl = time * (isGas ? 3.2 : 1.5) + p.phase;
        const r = (p.rOff + spread) * (isJet ? 1.2 : 0.72);
        let ox = 0, oy = yBias, oz = Math.sin(swirl + p.aOff) * r;
        if (Math.abs(_tan.y) > 0.7) {
          ox = Math.cos(swirl + p.aOff) * r;
          oy = 0;
        } else {
          oy += Math.cos(swirl + p.aOff) * r * (isJet ? 1.0 : 0.55);
        }

        let sScale = p.size;
        if (isGas && (sid === 'linPost' || sid === 'outflow' || isJet)) sScale *= 1.35;
        if (isJet && p.t > 0.4) sScale *= Math.max(0.25, 1.15 - p.t * 0.65);

        _dummy.position.set(_pt.x + ox, _pt.y + oy, _pt.z + oz);
        _dummy.scale.set(sScale, sScale, sScale);
        _dummy.updateMatrix();
        instMesh.setMatrixAt(idx++, _dummy.matrix);
      }
      instMesh.instanceMatrix.needsUpdate = true;
    }


    // =========================================================================
    // DRILLING RIG (БУРОВАЯ + ПВО), WORKOVER RIG (АПРС + ПВО) & KRS OPERATIONS
    // =========================================================================
    let wellMode = 'esp'; // 'esp' | 'drill' | 'krs'
    let krsOp = 'none';   // 'none' | 'kill' | 'rir' | 'fish' | 'clean' | 'frac' | 'perf'

    const matRigSteel = new THREE.MeshStandardMaterial({ color: 0x3b4858, metalness: 0.72, roughness: 0.34 });
    const matRigYellow = new THREE.MeshStandardMaterial({ color: 0xd99b26, metalness: 0.35, roughness: 0.42 });
    const matBopRed = new THREE.MeshStandardMaterial({ color: 0xb52424, metalness: 0.55, roughness: 0.36 });
    const matBopBlue = new THREE.MeshStandardMaterial({ color: 0x1e5c8a, metalness: 0.5, roughness: 0.38 });
    const matMudTank = new THREE.MeshStandardMaterial({ color: 0x2f5f4f, metalness: 0.35, roughness: 0.5 });

    function addBeam(parent, p1, p2, radius = 0.045, mat = matRigSteel) {
      const a = new THREE.Vector3(...p1);
      const b = new THREE.Vector3(...p2);
      const dir = new THREE.Vector3().subVectors(b, a);
      const len = dir.length();
      const mesh = new THREE.Mesh(new THREE.CylinderGeometry(radius, radius, len, 8), mat);
      mesh.position.copy(a).add(b).multiplyScalar(0.5);
      mesh.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), dir.normalize());
      parent.add(mesh);
      return mesh;
    }

    function buildBopStack(parent, yBase = 0.35) {
      const bop = new THREE.Group();
      bop.position.y = yBase;
      // Lower flange / spool on conductor
      const spool = new THREE.Mesh(new THREE.CylinderGeometry(0.46, 0.52, 0.5, 24), matRigSteel);
      spool.position.y = 0.25;
      bop.add(spool);
      // Double ram preventer (плашечный ПВО)
      for (const ry of [0.82, 1.38]) {
        const body = new THREE.Mesh(new THREE.BoxGeometry(0.95, 0.42, 0.72), matBopRed);
        body.position.y = ry;
        bop.add(body);
        const ramL = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.65, 16), matRigSteel);
        ramL.rotation.z = Math.PI / 2;
        ramL.position.set(-0.74, ry, 0);
        bop.add(ramL);
        const ramR = ramL.clone();
        ramR.position.x = 0.74;
        bop.add(ramR);
      }
      // Annular preventer (универсальный / кольцевой ПВО)
      const ann = new THREE.Mesh(new THREE.CylinderGeometry(0.52, 0.58, 0.58, 24), matBopBlue);
      ann.position.y = 2.02;
      bop.add(ann);
      const topFl = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.42, 0.16, 24), matRigSteel);
      topFl.position.y = 2.38;
      bop.add(topFl);
      // Kill & Choke manifold pipes
      addBeam(bop, [-0.48, 0.35, 0], [-2.1, 0.35, 0], 0.075, matBopRed);
      addBeam(bop, [0.48, 0.35, 0], [2.1, 0.35, 0], 0.075, matBopBlue);
      addNameplate(bop, [1.55, 1.38, 0.45], 'ПВО (2ПП + ПУ)', 'Противовыбросовое оборуд.', 1.05, 0.24);
      parent.add(bop);
      return bop;
    }

    // 1) Drilling Rig Group (100% Detailed)
    const drillRigGroup = new THREE.Group();
    drillRigGroup.visible = false;
    scene.add(drillRigGroup);

    buildBopStack(drillRigGroup, 0.25);

    // Choke & Kill vertical manifold stands with small gauges
    for (const side of [-1, 1]) {
      const mCol = side < 0 ? matBopRed : matBopBlue;
      addBeam(drillRigGroup, [side * 2.1, 0.60, 0], [side * 2.1, 1.55, 0], 0.065, mCol);
      const gm = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.06, 16), new THREE.MeshStandardMaterial({ color: 0xefefef, metalness: 0.4, roughness: 0.3 }));
      gm.rotation.x = Math.PI / 2;
      gm.position.set(side * 2.1, 1.65, 0.08);
      drillRigGroup.add(gm);
    }

    // Substructure floor + rotary table (роторный стол)
    const rigFloor = new THREE.Mesh(new THREE.BoxGeometry(5.4, 0.28, 4.5), matRigSteel);
    rigFloor.position.set(0, 2.85, 0);
    drillRigGroup.add(rigFloor);
    const rotaryTable = new THREE.Mesh(new THREE.CylinderGeometry(0.68, 0.72, 0.18, 24), matBopBlue);
    rotaryTable.position.set(0, 3.04, 0);
    drillRigGroup.add(rotaryTable);
    const rotaryBushing = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.16, 0.56), matRigYellow);
    rotaryBushing.position.set(0, 3.15, 0);
    drillRigGroup.add(rotaryBushing);

    for (const sx of [-2.3, 2.3]) {
      for (const sz of [-1.85, 1.85]) {
        addBeam(drillRigGroup, [sx, 0, sz], [sx, 2.85, sz], 0.125, matRigSteel);
      }
    }

    // Drawworks (лебёдка) on rig floor
    const drawworks = new THREE.Mesh(new THREE.BoxGeometry(1.15, 0.85, 1.15), matBopRed);
    drawworks.position.set(-1.75, 3.4, -0.7);
    drillRigGroup.add(drawworks);
    const drumMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.32, 0.9, 18), matRigSteel);
    drumMesh.rotation.z = Math.PI / 2;
    drumMesh.position.set(-1.75, 3.5, 0.1);
    drillRigGroup.add(drumMesh);

    // 4-leg tapered derrick mast
    const legsB = [[-1.75, 2.95, -1.55], [1.75, 2.95, -1.55], [1.75, 2.95, 1.55], [-1.75, 2.95, 1.55]];
    const legsT = [[-0.65, 9.8, -0.55], [0.65, 9.8, -0.55], [0.65, 9.8, 0.55], [-0.65, 9.8, 0.55]];
    for (let i = 0; i < 4; i++) {
      addBeam(drillRigGroup, legsB[i], legsT[i], 0.088, matRigYellow);
      addBeam(drillRigGroup, legsT[i], legsT[(i + 1) % 4], 0.06, matRigYellow);
    }
    // Cross & X-bracing tiers
    for (let t = 0.2; t <= 0.82; t += 0.21) {
      const tier = legsB.map((b, i) => [
        b[0] + (legsT[i][0] - b[0]) * t,
        b[1] + (legsT[i][1] - b[1]) * t,
        b[2] + (legsT[i][2] - b[2]) * t
      ]);
      for (let i = 0; i < 4; i++) {
        addBeam(drillRigGroup, tier[i], tier[(i + 1) % 4], 0.04, matRigYellow);
      }
    }
    // Crown block
    const crownBlock = new THREE.Mesh(new THREE.BoxGeometry(1.48, 0.44, 1.28), matBopRed);
    crownBlock.position.set(0, 10.0, 0);
    drillRigGroup.add(crownBlock);

    // Traveling block + Top Drive (СВП)
    const drillSwivel = new THREE.Group();
    drillSwivel.position.set(0, 6.4, 0);
    const tBlock = new THREE.Mesh(new THREE.BoxGeometry(0.62, 0.85, 0.52), matRigYellow);
    tBlock.position.y = 0.65;
    drillSwivel.add(tBlock);
    const svpBody = new THREE.Mesh(new THREE.CylinderGeometry(0.29, 0.35, 0.78, 20), matBopBlue);
    drillSwivel.add(svpBody);
    const svpBailL = new THREE.Mesh(new THREE.CylinderGeometry(0.035, 0.035, 0.85, 8), matRigSteel);
    svpBailL.position.set(-0.28, 0.2, 0);
    drillSwivel.add(svpBailL);
    const svpBailR = svpBailL.clone();
    svpBailR.position.x = 0.28;
    drillSwivel.add(svpBailR);
    drillRigGroup.add(drillSwivel);

    // Standpipe (стояк) & hoisting cables
    addBeam(drillRigGroup, [-1.55, 2.95, 1.2], [-1.25, 7.6, 0.9], 0.055, matBopRed);
    addBeam(drillRigGroup, [-0.18, 9.9, 0], [-0.18, 6.9, 0], 0.02, matRigSteel);
    addBeam(drillRigGroup, [0.18, 9.9, 0], [0.18, 6.9, 0], 0.02, matRigSteel);

    // Rotating drill string + tricone bit (шарошечное долото)
    const drillPipeMesh = new THREE.Mesh(
      new THREE.CylinderGeometry(0.085, 0.085, 18.2, 12),
      new THREE.MeshStandardMaterial({ color: 0xc8d2dc, metalness: 0.84, roughness: 0.24 })
    );
    drillPipeMesh.position.set(0, -2.6, 0);
    drillRigGroup.add(drillPipeMesh);

    const drillBitMesh = new THREE.Group();
    drillBitMesh.position.set(0, -11.75, 0);
    for (let k = 0; k < 3; k++) {
      const ang = (k / 3) * Math.PI * 2;
      const cone = new THREE.Mesh(new THREE.ConeGeometry(0.14, 0.34, 8), new THREE.MeshStandardMaterial({ color: 0xf59e0b, metalness: 0.8, roughness: 0.25 }));
      cone.position.set(Math.cos(ang) * 0.14, 0, Math.sin(ang) * 0.14);
      cone.rotation.x = Math.PI;
      drillBitMesh.add(cone);
    }
    drillRigGroup.add(drillBitMesh);

    // Mud tanks (ЦС) + mud pump (буровой насос)
    const mudTank = new THREE.Mesh(new THREE.BoxGeometry(3.4, 1.15, 1.55), matMudTank);
    mudTank.position.set(-4.5, 0.58, -1.9);
    drillRigGroup.add(mudTank);
    const mudPump = new THREE.Mesh(new THREE.BoxGeometry(1.45, 0.95, 1.15), matBopRed);
    mudPump.position.set(-4.2, 0.48, -0.3);
    drillRigGroup.add(mudPump);
    addBeam(drillRigGroup, [-3.45, 0.55, -0.3], [-2.1, 0.65, -0.2], 0.06, matBopRed);
    addNameplate(drillRigGroup, [-4.5, 1.75, -1.1], 'ЦС + Буровой насос', 'Вибросита · дегазатор · УНБТ', 1.48, 0.26);
    addNameplate(drillRigGroup, [0, 10.85, 0], 'БУРОВАЯ ВЫШКА + СВП', 'Ротор · лебёдка · долото', 1.52, 0.28);

    // 2) KRS Workover Rig (АПРС / УПА + ЦА-320)
    const krsRigGroup = new THREE.Group();
    krsRigGroup.visible = false;
    scene.add(krsRigGroup);

    buildBopStack(krsRigGroup, 0.25);

    // Carrier truck + drawworks + cab
    const truckBed = new THREE.Mesh(new THREE.BoxGeometry(4.4, 0.45, 1.65), matRigSteel);
    truckBed.position.set(-2.65, 0.72, 0);
    krsRigGroup.add(truckBed);
    const krsDrawworks = new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.72, 1.25), matBopRed);
    krsDrawworks.position.set(-2.1, 1.25, 0);
    krsRigGroup.add(krsDrawworks);
    const truckCab = new THREE.Mesh(new THREE.BoxGeometry(1.2, 1.18, 1.48), matBopBlue);
    truckCab.position.set(-4.25, 1.44, 0);
    krsRigGroup.add(truckCab);
    for (const wx of [-4.2, -3.0, -1.45]) {
      const wheel = new THREE.Mesh(new THREE.CylinderGeometry(0.36, 0.36, 0.26, 18), new THREE.MeshStandardMaterial({ color: 0x1a1d22, roughness: 0.9 }));
      wheel.rotation.x = Math.PI / 2;
      wheel.position.set(wx, 0.36, 0.88);
      krsRigGroup.add(wheel);
      const wheel2 = wheel.clone();
      wheel2.position.z = -0.88;
      krsRigGroup.add(wheel2);
    }
    // Outrigger stabilizer jacks (аутригеры)
    for (const oz of [-1.05, 1.05]) {
      addBeam(krsRigGroup, [-1.5, 0.68, oz * 0.72], [-1.5, 0.05, oz], 0.06, matRigYellow);
      const pad = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.08, 0.36), matRigSteel);
      pad.position.set(-1.5, 0.04, oz);
      krsRigGroup.add(pad);
    }

    // Slanted A-frame mast (АПРС) + hydraulic lifting cylinders
    addBeam(krsRigGroup, [-1.45, 0.95, -0.52], [-0.22, 8.4, -0.35], 0.085, matRigYellow);
    addBeam(krsRigGroup, [-1.45, 0.95, 0.52], [-0.22, 8.4, 0.35], 0.085, matRigYellow);
    addBeam(krsRigGroup, [-0.22, 8.4, -0.35], [-0.22, 8.4, 0.35], 0.075, matBopRed);
    addBeam(krsRigGroup, [-2.55, 0.95, -0.45], [-0.88, 3.85, -0.45], 0.05, matRigSteel);
    addBeam(krsRigGroup, [-2.55, 0.95, 0.45], [-0.88, 3.85, 0.45], 0.05, matRigSteel);

    const krsBlock = new THREE.Mesh(new THREE.BoxGeometry(0.46, 0.72, 0.44), matBopRed);
    krsBlock.position.set(0, 5.2, 0);
    krsRigGroup.add(krsBlock);
    addBeam(krsRigGroup, [-0.16, 8.35, 0], [0, 5.55, 0], 0.02, matRigSteel);
    addBeam(krsRigGroup, [0.16, 8.35, 0], [0, 5.55, 0], 0.02, matRigSteel);

    // Workstring NKT hanging from block into BOP
    const krsWorkString = new THREE.Mesh(
      new THREE.CylinderGeometry(0.068, 0.068, 13.8, 10),
      new THREE.MeshStandardMaterial({ color: 0xb0bcc9, metalness: 0.8, roughness: 0.28 })
    );
    krsWorkString.position.set(0, -1.8, 0);
    krsRigGroup.add(krsWorkString);

    // CA-320 Cementing / Kill Pump Unit (ЦА-320)
    const caTank = new THREE.Mesh(new THREE.BoxGeometry(2.6, 1.05, 1.25), matBopBlue);
    caTank.position.set(3.25, 0.65, -0.6);
    krsRigGroup.add(caTank);
    const caPump = new THREE.Mesh(new THREE.BoxGeometry(1.0, 0.72, 0.9), matBopRed);
    caPump.position.set(2.3, 0.48, -0.6);
    krsRigGroup.add(caPump);
    addBeam(krsRigGroup, [1.8, 0.55, -0.45], [0.48, 0.6, 0], 0.055, matBopBlue);
    addNameplate(krsRigGroup, [3.0, 1.65, -0.2], 'ЦА-320 (Глушение / РИР)', 'Насосно-цементировочный агрегат', 1.48, 0.26);
    addNameplate(krsRigGroup, [-1.75, 5.1, 0.85], 'АПРС / УПА (КРС)', 'Подъёмник · лебёдка · аутригеры', 1.42, 0.26);

    // 3) Downhole KRS Visuals inside the well cutaway (100% Detailed)
    const krsDownhole = new THREE.Group();
    scene.add(krsDownhole);

    // Kill fluid column (blue-cyan overlay in annulus)
    const killFluidMesh = new THREE.Mesh(
      new THREE.CylinderGeometry(0.45, 0.45, 6.8, 24, 1, true, Math.PI * 0.12, Math.PI * 1.76),
      new THREE.MeshStandardMaterial({ color: 0x1e90ff, transparent: true, opacity: 0.44, side: THREE.DoubleSide })
    );
    killFluidMesh.position.set(0, -3.6, 0);
    killFluidMesh.visible = false;
    krsDownhole.add(killFluidMesh);

    // Cement bridge (РИР) + packer + squeeze pipe above
    const rirGroup = new THREE.Group();
    rirGroup.visible = false;
    const cementBridge = new THREE.Mesh(
      new THREE.CylinderGeometry(0.40, 0.40, 1.35, 22),
      new THREE.MeshStandardMaterial({ color: 0x9aa3ad, roughness: 0.92, metalness: 0.05 })
    );
    cementBridge.position.set(0, -10.35, 0);
    rirGroup.add(cementBridge);
    const rirPacker = new THREE.Mesh(
      new THREE.CylinderGeometry(0.37, 0.37, 0.38, 20),
      new THREE.MeshStandardMaterial({ color: 0xd946ef, metalness: 0.4, roughness: 0.4 })
    );
    rirPacker.position.set(0, -9.25, 0);
    rirGroup.add(rirPacker);
    const rirPipe = new THREE.Mesh(
      new THREE.CylinderGeometry(0.065, 0.065, 3.2, 10),
      new THREE.MeshStandardMaterial({ color: 0xc2cbd4, metalness: 0.8, roughness: 0.25 })
    );
    rirPipe.position.set(0, -7.6, 0);
    rirGroup.add(rirPipe);
    krsDownhole.add(rirGroup);

    // Fishing tool (Ловильные работы: overshot + fish + fishing string)
    const fishGroup = new THREE.Group();
    fishGroup.visible = false;
    const fishPipe = new THREE.Mesh(
      new THREE.CylinderGeometry(0.11, 0.11, 1.6, 16),
      new THREE.MeshStandardMaterial({ color: 0x8b6e52, metalness: 0.65, roughness: 0.55 })
    );
    fishPipe.position.y = -10.6;
    fishGroup.add(fishPipe);
    const overshot = new THREE.Mesh(
      new THREE.CylinderGeometry(0.20, 0.26, 0.65, 16),
      new THREE.MeshStandardMaterial({ color: 0xe6b800, metalness: 0.7, roughness: 0.28 })
    );
    overshot.position.y = -9.45;
    fishGroup.add(overshot);
    const fishString = new THREE.Mesh(
      new THREE.CylinderGeometry(0.06, 0.06, 4.0, 10),
      new THREE.MeshStandardMaterial({ color: 0xc2cbd4, metalness: 0.8, roughness: 0.25 })
    );
    fishString.position.y = -7.2;
    fishGroup.add(fishString);
    krsDownhole.add(fishGroup);

    // Bottom cleanout / bit (Нормализация забоя)
    const cleanBit = new THREE.Mesh(
      new THREE.ConeGeometry(0.32, 0.62, 6),
      new THREE.MeshStandardMaterial({ color: 0xff7b29, metalness: 0.78, roughness: 0.28 })
    );
    cleanBit.rotation.x = Math.PI;
    cleanBit.position.set(0, -11.55, 0);
    cleanBit.visible = false;
    krsDownhole.add(cleanBit);

    // Hydraulic fracturing wings (ГРП) + animated proppant particles
    const fracGroup = new THREE.Group();
    fracGroup.visible = false;
    const matFrac = new THREE.MeshBasicMaterial({ color: 0xff9f1a, transparent: true, opacity: 0.62, side: THREE.DoubleSide });
    for (const side of [-1, 1]) {
      const wing = new THREE.Mesh(new THREE.PlaneGeometry(3.2, 0.85), matFrac);
      wing.position.set(side * 2.0, -11.2, 0.08);
      fracGroup.add(wing);
    }
    const proppantDots = [];
    const propGeo = new THREE.SphereGeometry(0.055, 6, 6);
    const propMat = new THREE.MeshBasicMaterial({ color: 0xffe066 });
    for (let i = 0; i < 16; i++) {
      const side = i % 2 === 0 ? 1 : -1;
      const d = new THREE.Mesh(propGeo, propMat);
      d.userData = { side, phase: Math.random() };
      d.position.set(side * (0.45 + Math.random() * 2.8), -11.2 + (Math.random() - 0.5) * 0.48, 0.14);
      fracGroup.add(d);
      proppantDots.push(d);
    }
    krsDownhole.add(fracGroup);

    // Perforation gun body (ПКО) + pulsing radial shaped-charge jets
    const perfGroup = new THREE.Group();
    perfGroup.visible = false;
    const perfGunBody = new THREE.Mesh(
      new THREE.CylinderGeometry(0.14, 0.14, 1.8, 16),
      new THREE.MeshStandardMaterial({ color: 0x475569, metalness: 0.85, roughness: 0.25 })
    );
    perfGunBody.position.set(0, -11.2, 0.06);
    perfGroup.add(perfGunBody);
    const perfJets = [];
    const matPerf = new THREE.MeshBasicMaterial({ color: 0xff3b5c, transparent: true, opacity: 0.88 });
    for (let i = 0; i < 6; i++) {
      const py = -10.55 - i * 0.26;
      for (const side of [-1, 1]) {
        const jet = new THREE.Mesh(new THREE.ConeGeometry(0.085, 1.35, 8), matPerf);
        jet.rotation.z = side > 0 ? -Math.PI / 2 : Math.PI / 2;
        jet.position.set(side * 1.05, py, 0.12);
        perfGroup.add(jet);
        perfJets.push(jet);
      }
    }
    krsDownhole.add(perfGroup);

    const krsOpDescriptions = {
      none: 'Штатная работа скважины без ремонтного вмешательства.',
      kill: 'Глушение скважины: замена флюида утяжелённым раствором (создаёт репрессию против Pпл). Обязательна выдержка на технологический отстой.',
      rir: 'РИР (ремонтно-изоляционные работы): установка цементного моста над интервалом негерметичности или подошвенной воды под давлением.',
      fish: 'Ловильные работы: спуск овершота/колокола/метчика на НКТ для захвата и подъёма оборванных труб («рыбы»).',
      clean: 'Нормализация забоя: вращение долота/фрезера и обратная промывка песчано-глинистой пробки или разбуривание цементного моста.',
      frac: 'ГРП / СКО: создание высокопроводящих трещин в продуктивном пласте закачкой жидкости разрыва и проппанта для роста дебита.',
      perf: 'Вторичное вскрытие (кумулятивная перфорация): прожиг перфорационных каналов через обсадную колонну и цементный камень в пласт.'
    };

    function syncDownholeVisibility() {
      const espInHole = (wellMode === 'esp') && (krsOp === 'none');
      espGroup.visible = espInHole;
      downCableMesh.visible = espInHole;
      flowGroup.visible = ui.chkFlow.checked && espInHole;
      calloutsGroup.visible = ui.chkLabels.checked && (wellMode === 'esp') && (krsOp === 'none');
    }

    function setWellMode(mode) {
      wellMode = mode;
      if (mode === 'drill' && krsOp !== 'none') {
        krsOp = 'none';
        killFluidMesh.visible = false;
        rirGroup.visible = false;
        fishGroup.visible = false;
        cleanBit.visible = false;
        fracGroup.visible = false;
        perfGroup.visible = false;
      }
      if (mode !== 'esp' && espRunning) {
        espRunning = false;
        syncEspUI();
      }
      tree.visible = (mode === 'esp');
      drillRigGroup.visible = (mode === 'drill');
      krsRigGroup.visible = (mode === 'krs');
      syncDownholeVisibility();

      const badge = document.getElementById('krsModeBadge');
      const note = document.getElementById('krsModeNote');
      if (mode === 'esp') {
        badge.textContent = 'Эксплуатация';
        badge.className = 'text-[9.5px] font-semibold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/30';
        note.textContent = 'На устье смонтирована фонтанная арматура АФК Э6-80х80х21 ХЛ. Переключите режим для просмотра бурения или КРС с ПВО.';
        goCam([6.8, 3.8, 17.5], [0.4, -1.5, -0.4]);
      } else if (mode === 'drill') {
        badge.textContent = 'Бурение';
        badge.className = 'text-[9.5px] font-semibold px-1.5 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-500/30';
        note.textContent = 'Установлена буровая вышка, верхний привод (СВП), циркуляционная система (ЦС) и превентор ПВО (2 плашечных + универсальный).';
        goCam([8.8, 5.8, 18.5], [-0.4, 3.2, -0.2]);
      } else {
        badge.textContent = 'КРС (АПРС)';
        badge.className = 'text-[9.5px] font-semibold px-1.5 py-0.5 rounded bg-sky-500/20 text-sky-300 border border-sky-500/30';
        note.textContent = 'АФК демонтирована. На устье установлен подъёмник АПРС/УПА и блок ПВО для безопасного проведения ремонтных работ.';
        goCam([8.2, 4.8, 17.0], [-0.8, 2.4, -0.1]);
      }

      document.querySelectorAll('.wm-btn').forEach((btn) => {
        const active = btn.dataset.wellmode === mode;
        btn.className = active
          ? 'wm-btn py-1.5 px-1 rounded-lg bg-rose-600 text-white font-semibold text-[9.5px] border border-rose-400/50 transition'
          : 'wm-btn py-1.5 px-1 rounded-lg bg-white/[0.06] text-slate-200 font-semibold text-[9.5px] border border-white/10 hover:border-amber-400/50 transition';
      });
    }

    function setKrsOp(op) {
      krsOp = op;
      if (op !== 'none' && espRunning) {
        espRunning = false;
        syncEspUI();
      }
      killFluidMesh.visible = (op === 'kill');
      rirGroup.visible = (op === 'rir');
      fishGroup.visible = (op === 'fish');
      cleanBit.visible = (op === 'clean');
      fracGroup.visible = (op === 'frac');
      perfGroup.visible = (op === 'perf');

      const desc = document.getElementById('krsOpDesc');
      const lbl = document.getElementById('krsOpLabel');
      desc.textContent = krsOpDescriptions[op] || '';
      const activeBtn = document.querySelector(`.krsop-btn[data-krsop="${op}"]`);
      lbl.textContent = activeBtn ? activeBtn.textContent.trim() : 'Штатный';

      document.querySelectorAll('.krsop-btn').forEach((btn) => {
        const isAct = btn.dataset.krsop === op;
        const baseSpan = btn.dataset.krsop === 'perf' ? ' col-span-2' : '';
        btn.className = isAct
          ? `krsop-btn py-1.5 px-2 rounded-lg bg-sky-600 text-white font-semibold text-[9.5px] border border-sky-400/50 text-left transition${baseSpan}`
          : `krsop-btn py-1.5 px-2 rounded-lg bg-white/[0.06] text-slate-200 font-medium text-[9.5px] border border-white/10 text-left hover:border-sky-400/50 transition${baseSpan}`;
      });

      syncDownholeVisibility();
      if (op !== 'none') goCam([4.0, -9.2, 10.2], [0, -10.2, 0]);
    }

    document.querySelectorAll('.wm-btn').forEach((btn) => btn.addEventListener('click', () => setWellMode(btn.dataset.wellmode)));
    document.querySelectorAll('.krsop-btn').forEach((btn) => btn.addEventListener('click', () => setKrsOp(btn.dataset.krsop)));

    // Kill Fluid & GNVP Calculator
    const calcH = document.getElementById('calcH');
    const calcPpl = document.getElementById('calcPpl');
    const calcRho = document.getElementById('calcRho');
    const calcK = document.getElementById('calcK');
    function updateGnvpCalc() {
      const H = +calcH.value;
      const Ppl = +calcPpl.value;
      const rho = +calcRho.value;
      const kPct = +calcK.value;
      const Pg = (rho * 9.81 * H) / 1e6;
      const dP = Pg - Ppl;
      const rhoKill = (Ppl * (1 + kPct / 100)) / (0.00981 * H);

      document.getElementById('lblCalcH').textContent = H;
      document.getElementById('lblCalcPpl').textContent = Ppl.toFixed(1);
      document.getElementById('lblCalcRho').textContent = rho;
      document.getElementById('lblCalcK').textContent = `${kPct}%`;
      document.getElementById('outPg').textContent = `${Pg.toFixed(1)} МПа`;
      const dpEl = document.getElementById('outDp');
      dpEl.textContent = `${dP >= 0 ? '+' : ''}${dP.toFixed(1)} МПа`;
      document.getElementById('outRhoKill').textContent = `${Math.round(rhoKill)} кг/м³`;

      const statusEl = document.getElementById('gnvpStatus');
      const advEl = document.getElementById('gnvpAdvice');
      if (dP < 0) {
        statusEl.textContent = 'РИСК ГНВП!';
        statusEl.className = 'text-[9px] font-bold px-1.5 py-0.5 rounded bg-rose-500/25 text-rose-300 border border-rose-500/50 animate-pulse';
        dpEl.className = 'text-[11px] font-bold text-rose-400 tabular-nums';
        advEl.textContent = `ДЕПРЕССИЯ! Пласт выше столба раствора. Немедленно утяжелить до ${Math.round(rhoKill)} кг/м³ и держать ПВО в готовности.`;
      } else if (dP > Ppl * 0.25) {
        statusEl.textContent = 'ПОГЛОЩЕНИЕ';
        statusEl.className = 'text-[9px] font-bold px-1.5 py-0.5 rounded bg-amber-500/25 text-amber-300 border border-amber-500/50';
        dpEl.className = 'text-[11px] font-bold text-amber-300 tabular-nums';
        advEl.textContent = `Избыточная репрессия (+${dP.toFixed(1)} МПа): риск поглощения раствора или гидроразрыва пласта. Оптимум: ~${Math.round(rhoKill)} кг/м³.`;
      } else {
        statusEl.textContent = 'РЕПРЕССИЯ';
        statusEl.className = 'text-[9px] font-bold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/30';
        dpEl.className = 'text-[11px] font-bold text-emerald-300 tabular-nums';
        advEl.textContent = `Безопасное противодавление на пласт. Расчётная плотность глушения с запасом ${kPct}%: ${Math.round(rhoKill)} кг/м³.`;
      }
    }
    [calcH, calcPpl, calcRho, calcK].forEach((el) => el.addEventListener('input', updateGnvpCalc));
    updateGnvpCalc();

    // --- Northgard-style PC camera controls (WASD/Arrows pan, Q/E rotate, edge scroll, 1-5 presets, R reset) ---
    const ngKeys = new Set();
    let ngEdgeScrollEnabled = !isMobile;
    let ngMouseX = -1, ngMouseY = -1, ngPointerInWindow = false, ngMouseOnCanvas = false;
    const ngPanRight = new THREE.Vector3();
    const ngPanUp = new THREE.Vector3();
    const ngPanDelta = new THREE.Vector3();
    const ngCamOffset = new THREE.Vector3();
    const ngUpAxis = new THREE.Vector3(0, 1, 0);

    const btnToggleEdgeScroll = document.getElementById('btnToggleEdgeScroll');
    function syncEdgeScrollBtn() {
      if (!btnToggleEdgeScroll) return;
      btnToggleEdgeScroll.textContent = ngEdgeScrollEnabled ? 'Край экрана: ВКЛ' : 'Край экрана: ВЫКЛ';
      btnToggleEdgeScroll.className = ngEdgeScrollEnabled
        ? 'hidden md:block px-2.5 py-1.5 rounded-xl bg-emerald-600/80 border border-emerald-400/30 text-[10.5px] font-medium text-white hover:bg-emerald-500 backdrop-blur-xl shadow-lg text-left transition active:scale-95'
        : 'hidden md:block px-2.5 py-1.5 rounded-xl bg-[#050608]/90 border border-white/10 text-[10.5px] font-medium text-slate-300 hover:bg-white/10 backdrop-blur-xl shadow-lg text-left transition active:scale-95';
    }
    if (btnToggleEdgeScroll) {
      syncEdgeScrollBtn();
      btnToggleEdgeScroll.addEventListener('click', () => {
        ngEdgeScrollEnabled = !ngEdgeScrollEnabled;
        syncEdgeScrollBtn();
      });
    }

    function isNgTypingOrModal() {
      const ae = document.activeElement;
      if (ae && (ae.tagName === 'INPUT' || ae.tagName === 'TEXTAREA' || ae.tagName === 'SELECT' || ae.isContentEditable)) {
        return true;
      }
      if (ui.suModal && !ui.suModal.classList.contains('hidden')) return true;
      return false;
    }

    window.addEventListener('keydown', (e) => {
      if (isNgTypingOrModal()) return;
      const code = e.code;
      if (code === 'ArrowUp' || code === 'ArrowDown' || code === 'ArrowLeft' || code === 'ArrowRight') {
        e.preventDefault();
      }
      ngKeys.add(code);

      if (e.repeat || e.ctrlKey || e.metaKey || e.altKey) return;
      if (code === 'Digit1') goCam([6.8, 3.8, 17.5], [0.4, -1.5, -0.4]);
      else if (code === 'Digit2') goCam([5.6, 5.2, 13.8], [-0.35, 4.1, 0]);
      else if (code === 'Digit3') goCam([4.9, 2.2, 3.4], [4.1, 1.3, -2.2]);
      else if (code === 'Digit4') goCam([2.8, -8.6, 8.2], [0, -8.9, 0]);
      else if (code === 'Digit5') goCam([4.6, -5.2, 12.2], [0, -5.8, 0]);
      else if (code === 'KeyR' || code === 'Home') goCam([6.8, 3.8, 17.5], [0.4, -1.5, -0.4]);
    });

    window.addEventListener('keyup', (e) => { ngKeys.delete(e.code); });
    window.addEventListener('blur', () => { ngKeys.clear(); ngPointerInWindow = false; ngMouseOnCanvas = false; });

    window.addEventListener('pointermove', (e) => {
      if (e.pointerType !== 'mouse') return;
      ngMouseX = e.clientX;
      ngMouseY = e.clientY;
      ngPointerInWindow = true;
      ngMouseOnCanvas = (e.target === renderer.domElement);
    });
    document.addEventListener('mouseleave', () => { ngPointerInWindow = false; ngMouseOnCanvas = false; });

    function updateNorthgardCamera(dt) {
      if (isNgTypingOrModal()) return;
      let moveX = 0, moveY = 0, rotDir = 0;

      if (ngKeys.has('KeyA') || ngKeys.has('ArrowLeft')) moveX -= 1;
      if (ngKeys.has('KeyD') || ngKeys.has('ArrowRight')) moveX += 1;
      if (ngKeys.has('KeyW') || ngKeys.has('ArrowUp')) moveY += 1;
      if (ngKeys.has('KeyS') || ngKeys.has('ArrowDown')) moveY -= 1;
      if (ngKeys.has('KeyQ')) rotDir += 1;
      if (ngKeys.has('KeyE')) rotDir -= 1;

      if (ngEdgeScrollEnabled && ngPointerInWindow && ngMouseOnCanvas && ngDraggingBtn === -1) {
        const edge = 26;
        const w = window.innerWidth;
        const h = window.innerHeight;
        if (ngMouseX >= 0 && ngMouseX <= edge) moveX -= (1 - ngMouseX / edge) * 0.9;
        else if (ngMouseX >= w - edge && ngMouseX <= w) moveX += (1 - (w - ngMouseX) / edge) * 0.9;
        if (ngMouseY >= 0 && ngMouseY <= edge) moveY += (1 - ngMouseY / edge) * 0.9;
        else if (ngMouseY >= h - edge && ngMouseY <= h) moveY -= (1 - (h - ngMouseY) / edge) * 0.9;
      }

      const fastMult = (ngKeys.has('ShiftLeft') || ngKeys.has('ShiftRight')) ? 2.15 : 1.0;

      if (Math.abs(moveX) > 0.001 || Math.abs(moveY) > 0.001) {
        const dist = camera.position.distanceTo(controls.target);
        const panSpeed = Math.max(4.5, dist * 0.65) * fastMult * dt;
        ngPanRight.setFromMatrixColumn(camera.matrixWorld, 0).normalize();
        ngPanUp.setFromMatrixColumn(camera.matrixWorld, 1).normalize();
        ngPanDelta.set(0, 0, 0)
          .addScaledVector(ngPanRight, moveX * panSpeed)
          .addScaledVector(ngPanUp, moveY * panSpeed);

        const nextTx = THREE.MathUtils.clamp(controls.target.x + ngPanDelta.x, -16, 16);
        const nextTy = THREE.MathUtils.clamp(controls.target.y + ngPanDelta.y, -17, 11);
        const nextTz = THREE.MathUtils.clamp(controls.target.z + ngPanDelta.z, -16, 16);
        const appliedX = nextTx - controls.target.x;
        const appliedY = nextTy - controls.target.y;
        const appliedZ = nextTz - controls.target.z;

        controls.target.x = nextTx;
        controls.target.y = nextTy;
        controls.target.z = nextTz;
        camera.position.x += appliedX;
        camera.position.y += appliedY;
        camera.position.z += appliedZ;

        if (Math.abs(appliedY) > 0.0001) {
          if (typeof depthSlider !== 'undefined' && depthSlider) {
            const pct = THREE.MathUtils.clamp((4.1 - nextTy) / (4.1 - (-12.24)), 0, 1);
            depthSlider.value = String(Math.round(pct * 100));
          }
          if (typeof updateDepthReadoutFromY === 'function') {
            updateDepthReadoutFromY(nextTy);
          }
        }
      }

      if (rotDir !== 0 && is3DMode) {
        const rotAngle = rotDir * 1.45 * fastMult * dt;
        ngCamOffset.subVectors(camera.position, controls.target);
        ngCamOffset.applyAxisAngle(ngUpAxis, rotAngle);
        camera.position.copy(controls.target).add(ngCamOffset);
      }
    }

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.elapsedTime;
      updateNorthgardCamera(dt);
      controls.update();

      const freq = +ui.espFreq.value;
      const chokeMm = +ui.selChoke.value;
      const chokeNorm = chokeMm / 18;
      const gasShare = +ui.gasRatio.value;

      const s = {
        lub: +ui.vLub.value, center: +ui.vCenter.value,
        topR1: +ui.vTopR1.value, topR2: +ui.vTopR2.value,
        midR1: +ui.vMidR1.value, midR2: +ui.vMidR2.value,
        lin: +ui.vLin.value, choke: chokeNorm, annLine: +ui.vAnnLine.value, lowR: +ui.vLowR.value
      };

      ui.lblFreq.textContent = `${freq.toFixed(1)} Гц`;
      ui.lblLub.textContent = `${Math.round(s.lub * 100)}%`;
      const lubMeters = +ui.lubLen.value;
      ui.lblLubLen.textContent = `${lubMeters.toFixed(1)} м`;
      const lubScaleY = (lubMeters / 3.0) * 1.45;
      const baseLubH = 0.94;
      const curLubH = baseLubH * lubScaleY;
      const lubTopY = 6.05 + curLubH;
      lub.scale.set(1, lubScaleY, 1);
      lub.position.y = 6.05 + curLubH * 0.5;
      lubCapLift = THREE.MathUtils.lerp(lubCapLift, lubPlugOpen ? 0.62 : 0, 0.12);
      lubCap.position.y = lubTopY + 0.04 + lubCapLift;
      lubCap.rotation.y = THREE.MathUtils.lerp(lubCap.rotation.y, lubPlugOpen ? Math.PI * 2.5 : 0, 0.12);
      curveLubPost.v2.y = lubTopY;
      curveLubJet.v1.y = lubTopY;
      curveLubJet.v2.y = lubTopY + 1.85;
      const lubCallout = calloutSprites.find((sp) => sp.userData && sp.userData.n === 10);
      if (lubCallout) lubCallout.position.y = 6.05 + curLubH * 0.68;
      ui.lblCenter.textContent = `${Math.round(s.center * 100)}%`;
      ui.lblTopR1.textContent = `${Math.round(s.topR1 * 100)}%`;
      ui.lblTopR2.textContent = `${Math.round(s.topR2 * 100)}%`;
      ui.lblMidR1.textContent = `${Math.round(s.midR1 * 100)}%`;
      ui.lblMidR2.textContent = `${Math.round(s.midR2 * 100)}%`;
      ui.lblLin.textContent = `${Math.round(s.lin * 100)}%`;
      ui.lblChoke.textContent = `${chokeMm} мм`;
      ui.lblAnnLine.textContent = `${Math.round(s.annLine * 100)}%`;
      ui.lblLowR.textContent = `${Math.round(s.lowR * 100)}%`;
      ui.lblGasRatio.textContent = `${Math.round(gasShare * 100)}%`;

      const fault = ui.selFault.value;
      const isJammed = fault === 'jam';
      const isAspo = fault === 'aspo';
      const isGasLock = fault === 'gaslock';
      const isHydrate = fault === 'hydrate';
      const isLowR = fault === 'insulation';
      const isMkpFault = fault === 'mkp';

      // Smooth ESP affinity laws + active fault modifiers
      const espAllowed = (wellMode === 'esp') && (krsOp === 'none');
      if (!espAllowed && espRunning) { espRunning = false; syncEspUI(); }
      const activeRun = espRunning && !isJammed && espAllowed;
      const fNorm = activeRun ? (freq / 50) : 0;
      rotorSpeed = THREE.MathUtils.lerp(rotorSpeed, activeRun ? fNorm * 9.5 : 0, 0.08);
      espRotorGroup.rotation.y += rotorSpeed * dt;

      const currentBase = 9.4 * Math.pow(espOutFreq / 46.5, 1.45);
      const currentA = !espRunning ? 0
        : isJammed ? 18.6
        : isGasLock ? Math.max(2.1, currentBase * 0.42)
        : isAspo ? currentBase * 1.24
        : currentBase;
      const voltKv = activeRun ? (suSettings.tmpnTapV / 1000) * fNorm : (isJammed && espRunning ? (suSettings.tmpnTapV / 1000) * 0.93 : 0);
      const faultFlowMul = isJammed || isHydrate ? 0 : isAspo ? 0.35 : isGasLock ? 0.18 : 1.0;
      const flowQ = activeRun && s.center > 0.05 && s.lin > 0.05 && s.choke > 0 ? Math.round(145 * fNorm * Math.max(0.25, s.choke) * faultFlowMul) : 0;
      const headM = activeRun ? Math.round(1820 * fNorm * fNorm * (isGasLock ? 0.25 : 1.0)) : 0;

      ui.rAmp.textContent = currentA.toFixed(1);
      ui.rVolt.textContent = voltKv.toFixed(2);
      ui.rQ.textContent = flowQ;
      ui.rFlow.textContent = headM;

      // Update 3D SU Ammeter needle
      const ampNorm = Math.min(1, currentA / 20);
      ammNeedlePivot.rotation.z = THREE.MathUtils.lerp(ammNeedlePivot.rotation.z, THREE.MathUtils.lerp(1.0, -1.0, ampNorm), 0.12);

      // Update authentic SU LCD panel values (Photo 2)
      espOutFreq = THREE.MathUtils.lerp(espOutFreq, espRunning ? freq : 0, 0.08);
      if (espRunning) runSeconds += dt;
      const days = Math.floor(runSeconds / 86400);
      const hrs = String(Math.floor((runSeconds % 86400) / 3600)).padStart(2, '0');
      const mins = String(Math.floor((runSeconds % 3600) / 60)).padStart(2, '0');
      const secs = String(Math.floor(runSeconds % 60)).padStart(2, '0');
      const iPhase = currentA.toFixed(1);
      const cosVal = !espRunning ? '0.00' : isGasLock ? '0.31' : isJammed ? '0.88' : (0.69 * (0.85 + 0.15 * (espOutFreq / 46.5))).toFixed(2);
      const loadPct = !espRunning ? 0 : isGasLock ? 18 : isJammed ? 142 : isAspo ? Math.min(115, Math.round(78 * (espOutFreq / 46.5))) : Math.round(59 * Math.pow(espOutFreq / 46.5, 1.35));
      const deadhead = espRunning && (s.center < 0.05 || s.lin < 0.05 || chokeMm === 0);
      const highAnnGas = espRunning && s.annLine < 0.05 && gasShare > 0.55;
      const pIntakeAuto = Math.max(12.0, 72.58 - (espRunning ? 16.5 * ((espOutFreq - 46.5) / 10) : -14.2) + (isGasLock ? -18.5 : 0) + (highAnnGas ? 8.0 : 0));
      const tPedAuto = 26.22 + (espRunning ? (espOutFreq - 46.5) * 0.55 : -2.4) + (isJammed ? 24.5 : isAspo ? 8.2 : deadhead ? 11.5 : 0);
      const tFluidAuto = 21.35 + (isAspo ? -1.8 : 0) + (espRunning ? 0.4 : -0.8);
      if (suSettings.tmsAutoMode) {
        suSettings.tmsPIn = +pIntakeAuto.toFixed(1);
        suSettings.tmsTPed = +tPedAuto.toFixed(1);
        suSettings.tmsTFluid = +tFluidAuto.toFixed(1);
      }
      const pIntakeNum = suSettings.tmsAutoMode ? pIntakeAuto : suSettings.tmsPIn;
      const tPedNum = suSettings.tmsAutoMode ? tPedAuto : suSettings.tmsTPed;
      const tFluidNum = suSettings.tmsAutoMode ? tFluidAuto : suSettings.tmsTFluid;
      const vXyNum = !espRunning ? 0.02 : (1.12 * (espOutFreq / 46.5) + (isJammed ? 4.8 : isGasLock ? 2.6 : isAspo ? 1.4 : 0) + Math.sin(elapsed * 7.2) * 0.08);
      const vZNum = !espRunning ? 0.01 : (0.19 * (espOutFreq / 46.5) + (isJammed ? 1.6 : isGasLock ? 0.7 : 0) + Math.cos(elapsed * 5.8) * 0.02);
      const rValStr = isLowR ? '180' : '9999';

      const pIntake = pIntakeNum.toFixed(2);
      const tPed = tPedNum.toFixed(2);

      ui.tmsP.textContent = pIntakeNum.toFixed(1);
      ui.tmsT.textContent = tPedNum.toFixed(1);
      ui.tmsR.textContent = rValStr;
      ui.tmsR.className = isLowR ? 'text-[10.5px] font-semibold tabular-nums text-rose-400' : 'text-[10.5px] font-semibold tabular-nums text-emerald-300';
      ui.tmsVxy.textContent = Math.max(0, vXyNum).toFixed(2);
      ui.tmsVz.textContent = Math.max(0, vZNum).toFixed(2);
      ui.tmsTf.textContent = tFluidNum.toFixed(1);
      const tmsAlert = isJammed || isLowR || isGasLock || deadhead || (loadPct > suSettings.overloadPct) || (espRunning && loadPct < suSettings.underloadPct) || (pIntakeNum < suSettings.pMinAt) || (tPedNum > suSettings.tPedMax) || (vXyNum > suSettings.vibMax) || ((isLowR ? 180 : 9999) < suSettings.rWarn);
      ui.tmsStatus.textContent = !espRunning ? 'ОЖИДАНИЕ' : (tmsAlert ? 'ТРЕВОГА' : 'ОНЛАЙН');
      ui.tmsStatus.className = !espRunning
        ? 'text-[9px] font-semibold px-1.5 py-0.5 rounded bg-slate-600/30 text-slate-300'
        : tmsAlert
          ? 'text-[9px] font-semibold px-1.5 py-0.5 rounded bg-rose-500/25 text-rose-300'
          : 'text-[9px] font-semibold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300';
      const now = new Date();


      ui.suLcdPed.textContent = espRunning ? (deadhead ? 'ПЭД: ТУПИК!' : 'ПЭД: ВКЛ') : 'ПЭД: ОТКЛ';
      const suReasonEl = document.getElementById('suLcdReason');
      if (suReasonEl) {
        if (isJammed) suReasonEl.textContent = 'КЛИН / ПЕРЕГРУЗ';
        else if (isLowR) suReasonEl.textContent = 'НИЗК. R ИЗОЛ.';
        else if (isAspo) suReasonEl.textContent = 'АСПО / ШДФ';
        else if (isHydrate) suReasonEl.textContent = 'ГИДРАТЫ ШДФ';
        else if (isGasLock) suReasonEl.textContent = 'НЕДОГРУЗ (ГАЗ)';
        else if (isMkpFault) suReasonEl.textContent = 'МКТ (ПОЗ. 5)';
        else if (tPedNum > suSettings.tPedMax) suReasonEl.textContent = 'ПЕРЕГРЕВ ПЭД!';
        else if (pIntakeNum < suSettings.pMinAt) suReasonEl.textContent = 'НИЗК. P ПРИЁМА';
        else suReasonEl.textContent = deadhead ? 'ЗАКР. ЗАДВИЖКА' : (highAnnGas ? 'ВЫСОК. P ЗАТР.' : (espRunning ? 'НОРМА' : 'ОСТАНОВ ОПЕР.'));
      }
      if (ui.suLcdR) {
        ui.suLcdR.textContent = isLowR ? '180' : '9999';
      }
      ui.suLcdMode.textContent = suAutoMode ? 'АВТОМАТ' : 'РУЧНОЙ';
      ui.suLcdUptime.textContent = `${days}д${hrs}ч${mins}м${secs}с`;
      ui.suLcdI.innerHTML = `${iPhase} &nbsp;${iPhase} &nbsp;${iPhase}`;
      ui.suLcdU.innerHTML = `401 &nbsp;400 &nbsp;401`;
      ui.suLcdCos.innerHTML = `${cosVal} &nbsp; ${loadPct}`;
      ui.suLcdFSet.textContent = `${freq.toFixed(1)} / ${freq.toFixed(1)}`;
      ui.suLcdFOut.textContent = `${espOutFreq.toFixed(1)} / ${espOutFreq.toFixed(1)}`;
      ui.suLcdPT.innerHTML = `${pIntake} &nbsp;${tPed}`;
      ui.suLcdClock.textContent = `ВРЕМЯ: ${String(now.getDate()).padStart(2,'0')}/${String(now.getMonth()+1).padStart(2,'0')}/${String(now.getFullYear()).slice(-2)} ${now.toTimeString().slice(0,8)}`;
      ui.suLcdHeat.textContent = suHeatOn ? 'ПОДОГРЕВ: ВКЛ' : 'ПОДОГРЕВ: ОТКЛ';

      // LEDs on SU LCD modal
      const isWait = !espRunning && suAutoMode;
      ui.suLedStop.className = !espRunning
        ? 'w-5 h-5 rounded-full bg-[#ef4444] border-2 border-[#475569] shadow-[0_0_12px_rgba(239,68,68,0.95)] transition'
        : 'w-5 h-5 rounded-full bg-[#2a1616] border-2 border-[#475569] shadow-inner transition';
      ui.suLedWait.className = isWait
        ? 'w-5 h-5 rounded-full bg-[#facc15] border-2 border-[#475569] shadow-[0_0_10px_rgba(250,204,21,0.85)] transition'
        : 'w-5 h-5 rounded-full bg-[#262317] border-2 border-[#475569] shadow-inner transition';
      ui.suLedRun.className = espRunning
        ? 'w-5 h-5 rounded-full bg-[#22c55e] border-2 border-[#475569] shadow-[0_0_12px_rgba(34,197,94,0.95)] transition'
        : 'w-5 h-5 rounded-full bg-[#16281c] border-2 border-[#475569] shadow-inner transition';

      // Update wellhead valves & sliding gates
      for (const w of wheels) {
        const val = s[w.group] ?? 0;
        w.spinner.rotation.z = THREE.MathUtils.lerp(w.spinner.rotation.z, val * Math.PI * 4, 0.14);
        const gate = gates[w.group];
        if (gate) {
          const closedFactor = Math.max(0.02, 1.0 - val);
          if (gate.axis === 'x') {
            gate.mesh.scale.y = THREE.MathUtils.lerp(gate.mesh.scale.y, closedFactor, 0.16);
            gate.mesh.position.y = THREE.MathUtils.lerp(gate.mesh.position.y, gate.baseY + val * 0.11, 0.16);
          } else {
            gate.mesh.scale.x = THREE.MathUtils.lerp(gate.mesh.scale.x, closedFactor, 0.16);
            gate.mesh.position.x = THREE.MathUtils.lerp(gate.mesh.position.x, gate.baseX + val * 0.11, 0.16);
          }
          gate.mesh.visible = val < 0.96;
          gate.mesh.material.emissive.setHex(val < 0.05 ? 0x991b1b : 0x064e3b);
          gate.mesh.material.emissiveIntensity = val < 0.05 ? 0.35 : 0.12;
        }
      }
      chokeKnob.rotation.z = THREE.MathUtils.lerp(chokeKnob.rotation.z, chokeNorm * Math.PI * 3, 0.14);

      for (const key of Object.keys(brsPlugs)) {
        const b = brsPlugs[key];
        b.group.position.x = THREE.MathUtils.lerp(b.group.position.x, b.open ? 0.52 : 0, 0.12);
        b.group.rotation.x = THREE.MathUtils.lerp(b.group.rotation.x, b.open ? Math.PI * 2.5 : 0, 0.12);
      }

      // Real dynamic wellhead pressure physics (build-up on closed valves, venting on open BRS!)
      const openLow = s.lowR > 0.05;
      const openMid1 = s.midR1 > 0.05;
      const openMid2 = openMid1 && s.midR2 > 0.05;
      const openTop1 = s.center > 0.05 && s.topR1 > 0.05;
      const openTop2 = openTop1 && s.topR2 > 0.05;
      const openCenter = s.center > 0.05;
      const openLub = openCenter && s.lub > 0.05;
      const openLin = openCenter && s.lin > 0.05;
      const openAnn = s.annLine > 0.05;

      const bufBrsVent = openTop2 && brsPlugs.top.open;
      const annBrsVent = openMid2 && brsPlugs.mid.open;
      const lowBrsVent = openLow && brsPlugs.low.open;
      const lubVent = openLub && lubPlugOpen;

      // Target buffer pressure: surges to ~23.5 MPa when closed/deadhead/ASPO/hydrate!
      const pPumpBase = activeRun ? Math.min(24, 15.2 * fNorm * fNorm * (isGasLock ? 0.35 : 1.0)) : 1.0;
      let targetBufP = pPumpBase;
      if (activeRun && openCenter) {
        if (bufBrsVent || lubVent) targetBufP = Math.max(2.5, pPumpBase * 0.28);
        else if (s.lin < 0.05 || chokeMm === 0 || isHydrate) targetBufP = 23.5;
        else if (isAspo) targetBufP = Math.min(22.5, pPumpBase * 1.42);
        else targetBufP = Math.min(21.0, pPumpBase * (1.28 - s.choke * 0.38));
      } else if (activeRun && !openCenter) {
        targetBufP = 24.0; // давление давит снизу под закрытую поз. 7
      } else {
        targetBufP = 1.2;
      }
      dynBufP = THREE.MathUtils.lerp(dynBufP, targetBufP, Math.min(1, dt * (bufBrsVent || lubVent ? 2.2 : 0.75)));

      const cvEnabled = ui.chkValve.checked;
      const cvCrackP = 2.0; // Давление срабатывания (открытия) пружины обратного клапана, МПа
      // Target annulus pressure: climbs when поз. 4 CLOSED or resisted by spring check valve (поз. 8)
      let targetAnnP = 1.2;
      if (activeRun) {
        if (annBrsVent) targetAnnP = 1.8;
        else if (!openAnn) targetAnnP = Math.min(21.5, 9.0 + gasShare * 12.5);
        else if (cvEnabled) targetAnnP = cvCrackP + 1.4 + gasShare * 3.8; // сопротивление пружины удерживает подпор
        else targetAnnP = 2.0 + gasShare * 2.8; // без клапана сопротивление ниже
      } else {
        if (annBrsVent) targetAnnP = 1.2;
        else if (openAnn && !cvEnabled) targetAnnP = Math.min(12.0, dynBufP * 0.55 + 1.2); // обратный переток при байпасе
        else if (openAnn && cvEnabled) targetAnnP = Math.max(1.2, dynAnnP * 0.996); // клапан удерживает давление в затрубье
        else targetAnnP = dynAnnP;
      }
      dynAnnP = THREE.MathUtils.lerp(dynAnnP, targetAnnP, Math.min(1, dt * (annBrsVent ? 2.4 : (!openAnn ? 0.55 : (cvEnabled ? 0.72 : 1.15)))));

      // Межколонка (МКП, поз. 5) герметична: в норме Pмкп = 0 МПа и газа там НЕТ!
      const targetLowP = isMkpFault ? (lowBrsVent ? 1.2 : Math.min(14.0, 4.5 + gasShare * 9.5)) : 0.0;
      dynLowP = THREE.MathUtils.lerp(dynLowP, targetLowP, Math.min(1, dt * 0.9));

      const pPump = dynBufP;
      const pAnnBase = dynAnnP;

      // Animate KVD handles (0 rad = vertical/open, PI/2 = horizontal/closed) & status rings
      Object.keys(kvdState).forEach((k) => {
        const isOpen = !!kvdState[k];
        if (kvdHandles[k]) {
          kvdHandles[k].rotation.z = THREE.MathUtils.lerp(kvdHandles[k].rotation.z, isOpen ? Math.PI / 2 : 0, 0.18);
        }
        if (kvdRingMats[k]) {
          const c = isOpen ? 0x10b981 : 0xf43f5e;
          kvdRingMats[k].color.setHex(c);
          kvdRingMats[k].emissive.setHex(c);
        }
      });

      // Animate removable manometers (spin & lift when unscrewed) + safety blowout jet if KVD left open
      const liveSrcP = { top: openTop1 ? dynBufP : 0, mid: openMid1 ? dynAnnP : 0, low: openLow ? dynLowP : 0, line: openLin ? dynBufP : 0 };
      Object.keys(gaugeRemoved).forEach((k) => {
        const asm = gaugeAssemblies[k];
        const rem = !!gaugeRemoved[k];
        if (asm) {
          asm.position.y = THREE.MathUtils.lerp(asm.position.y, rem ? 0.56 : 0, 0.12);
          asm.position.z = THREE.MathUtils.lerp(asm.position.z, rem ? 0.24 : 0, 0.12);
          asm.rotation.y = THREE.MathUtils.lerp(asm.rotation.y, rem ? Math.PI * 2.25 : 0, 0.12);
        }
        const jet = gaugeJets[k];
        if (jet) {
          const blowing = rem && !!kvdState[k] && liveSrcP[k] > 0.3;
          jet.visible = blowing;
          if (blowing) {
            const jScale = 0.85 + Math.sin(elapsed * 28) * 0.18;
            jet.scale.set(jScale, 0.8 + Math.min(0.8, liveSrcP[k] / 12), jScale);
          }
        }
      });

      // Manometer readings: isolated gauges hold zero when upstream valve closed, KVD closed, OR gauge removed!
      gTopDisp = THREE.MathUtils.lerp(gTopDisp, openTop1 && kvdState.top && !gaugeRemoved.top ? dynBufP : 0, Math.min(1, dt * 2.5));
      gMidDisp = THREE.MathUtils.lerp(gMidDisp, openMid1 && kvdState.mid && !gaugeRemoved.mid ? dynAnnP : 0, Math.min(1, dt * 2.5));
      gLowDisp = THREE.MathUtils.lerp(gLowDisp, openLow && kvdState.low && !gaugeRemoved.low ? dynLowP : 0, Math.min(1, dt * 2.5));

      const pTop = gTopDisp;
      const pMid = gMidDisp;
      const pLow = gLowDisp;
      const pLin = openLin && kvdState.line && !gaugeRemoved.line && !isHydrate && chokeMm > 0
        ? Math.max(0, dynBufP * s.lin * (0.25 + 0.75 * s.choke) * (isAspo ? 0.35 : isGasLock ? 0.25 : 1.0))
        : 0;

      // Downhole ШОК ball position: lifts when ESP actually pumps, drops onto seat when stopped or blocked
      const shokOpen = activeRun && fNorm > 0.1 && !deadhead;
      shokBall.position.y = THREE.MathUtils.lerp(shokBall.position.y, shokOpen ? -4.40 : -4.58, 0.14);

      // Spring check valve (Поз. 8) with hydraulic cracking pressure & fluid resistance:
      const cvDiffP = Math.max(0, dynAnnP - cvCrackP); // перепад давления сверх усилия пружины
      const cvPressOpen = openAnn && dynAnnP > cvCrackP && activeRun;
      const cvPushing = openAnn && !cvPressOpen && dynAnnP > 0.5 && cvEnabled;
      const checkAllowed = !cvEnabled || cvPressOpen;
      const flowPulse = cvPressOpen ? Math.sin(elapsed * 18) * 0.035 : (cvPushing ? Math.sin(elapsed * 26) * 0.025 : 0);
      const springForce = !cvEnabled
        ? 0.88
        : (cvPressOpen
            ? Math.min(1, Math.max(0.28, (cvDiffP * s.annLine) / 5.5 + flowPulse))
            : (cvPushing ? Math.max(0, 0.08 + flowPulse) : 0));
      poppetGroup.position.x = THREE.MathUtils.lerp(poppetGroup.position.x, 0.04 - springForce * 0.20, 0.18);
      springMesh.scale.x = THREE.MathUtils.lerp(springMesh.scale.x, 1.0 - springForce * 0.42, 0.18);

      const cvRingColor = !cvEnabled ? 0xf59e0b : (cvPressOpen ? 0x10b981 : (cvPushing ? 0xfbbf24 : 0xf43f5e));
      cvStatusMat.color.setHex(cvRingColor);
      cvStatusMat.emissive.setHex(cvRingColor);

      sampHandle.rotation.y = THREE.MathUtils.lerp(sampHandle.rotation.y, samplerOpen ? Math.PI / 2 : 0, 0.16);
      const samplerFlowing = samplerOpen && activeRun && openLin && s.choke > 0.01 && !isHydrate;
      if (samplerFlowing && sampleFill < 1) sampleFill = Math.min(1, sampleFill + dt * 0.18 * fNorm);
      const fluidH = Math.max(0.001, sampleFill * 0.35);
      bottleFluid.scale.set(1, fluidH, 1);
      bottleFluid.position.y = -0.84 + fluidH * 0.5;
      ui.lblSampleFill.textContent = `Колба: ${Math.round(sampleFill * 100)}%`;

      ui.rTop.textContent = dynBufP.toFixed(1);
      ui.rMid.textContent = dynAnnP.toFixed(1);
      ui.rLow.textContent = pLin.toFixed(1);

      if (!cvEnabled) {
        ui.valveStatus.textContent = !espRunning
          ? 'КЛАПАН (8) ОТКЛЮЧЁН (байпас) · риск обратного потока!'
          : 'ВНИМАНИЕ: клапан (8) отключён (нет запирания)!';
        ui.valveStatus.className = 'text-[10px] text-center py-1 px-2 rounded-lg bg-amber-500/20 border border-amber-400/50 text-amber-200';
      } else if (!espRunning) {
        ui.valveStatus.textContent = 'УЭЦН ОСТАНОВЛЕНА · ШОК на седле · клапан (8) ЗАПЕРТ';
        ui.valveStatus.className = 'text-[10px] text-center py-1 px-2 rounded-lg bg-rose-500/15 border border-rose-500/35 text-rose-300';
      } else if (deadhead) {
        ui.valveStatus.textContent = 'ВНИМАНИЕ: УЭЦН на закрытую задвижку (рост Pбуф)!';
        ui.valveStatus.className = 'text-[10px] text-center py-1 px-2 rounded-lg bg-amber-500/20 border border-amber-400/50 text-amber-200';
      } else if (cvPressOpen) {
        ui.valveStatus.textContent = `Клапан (8) ОТКРЫТ · Pзат ${dynAnnP.toFixed(1)} > ${cvCrackP.toFixed(1)} МПа (сжатие ${Math.round(springForce * 100)}%)`;
        ui.valveStatus.className = 'text-[10px] text-center py-1 px-2 rounded-lg bg-emerald-500/10 border border-emerald-500/25 text-emerald-300';
      } else if (cvPushing) {
        ui.valveStatus.textContent = `Сопротивление пружины: Pзат ${dynAnnP.toFixed(1)} / ${cvCrackP.toFixed(1)} МПа (ждёт открытия)`;
        ui.valveStatus.className = 'text-[10px] text-center py-1 px-2 rounded-lg bg-amber-500/15 border border-amber-500/35 text-amber-200';
      } else {
        ui.valveStatus.textContent = 'Обратный клапан (8): ЗАПЕРТ пружиной';
        ui.valveStatus.className = 'text-[10px] text-center py-1 px-2 rounded-lg bg-rose-500/15 border border-rose-500/35 text-rose-300';
      }

      if (ui.chkFlow.checked) {
        const pNorm = fNorm * 0.95;
        const stemUpRate = espRunning && openCenter ? pNorm * s.center : 0;
        const linRate = openLin && s.choke > 0.01 && !isHydrate ? Math.max(0.18, stemUpRate * s.lin * s.choke * faultFlowMul) : 0;
        const annRate = cvPressOpen ? Math.max(0.22, (cvDiffP / 6.0) + 0.15) * s.annLine : (!cvEnabled && openAnn ? (activeRun ? Math.max(0.28, dynAnnP / 8.0) : -0.42) * s.annLine : 0);
        const outRate = Math.min(1.3, linRate * 0.78 + annRate * 0.45);

        const segRates = {
          horizIn: espRunning ? pNorm * 0.95 : 0,
          resInL: espRunning ? pNorm * 0.9 : 0,
          resInR: espRunning ? pNorm * 0.9 : 0,
          espUp: espRunning ? pNorm * 1.15 : 0,
          nktUp: espRunning ? pNorm * Math.max(0.2, s.center) : 0,
          annGasL: espRunning ? pNorm * (0.4 + gasShare * 0.9) : 0.12,
          annGasR: espRunning ? pNorm * (0.4 + gasShare * 0.9) : 0.12,
          stemLower: espRunning ? pNorm * Math.max(0.22, s.center) : 0,
          stemUpper: stemUpRate * Math.max(s.lin * s.choke, s.topR1, s.lub * 0.25),
          lubPre: stemUpRate * 0.25,
          lubPost: openLub ? stemUpRate * s.lub * 0.45 : 0,
          lubJet: openLub && lubPlugOpen ? stemUpRate * s.lub * 1.3 : 0,
          linPre: openCenter ? stemUpRate * Math.max(0.2, s.lin * s.choke) : 0,
          linMid: openLin ? stemUpRate * s.lin * Math.max(0.2, s.choke) : 0,
          linPost: linRate,
          annPre: openAnn && dynAnnP > 0.3 ? (cvPressOpen ? annRate * 0.85 : (!cvEnabled ? annRate : 0.16 * s.annLine)) : 0,
          annPost: annRate,
          outflow: outRate,
          sampler: samplerFlowing ? 1.0 + fNorm * 0.35 : 0,
          topPre: openCenter ? Math.max(0.28, stemUpRate * 0.65) : 0,
          topMid: openTop1 ? Math.max(0.32, (dynBufP / 18) * s.topR1 * (bufBrsVent ? 1.45 : 0.55)) : 0,
          topJet: openTop2 && brsPlugs.top.open ? Math.max(0.6, (dynBufP / 14) * s.topR1 * s.topR2 * 1.55) : 0,
          midPre: Math.max(0.22, dynAnnP / 14),
          midMid: openMid1 ? Math.max(0.32, (dynAnnP / 12) * s.midR1 * (annBrsVent ? 1.45 : 0.55)) : 0,
          midJet: openMid2 && brsPlugs.mid.open ? Math.max(0.55, (dynAnnP / 10) * s.midR1 * s.midR2 * 1.45) : 0,
          lowPre: Math.max(0.20, dynLowP / 14),
          lowJet: openLow && brsPlugs.low.open ? Math.max(0.5, (dynLowP / 10) * s.lowR * 1.35) : 0
        };

        const segActive = {
          horizIn: espRunning, resInL: espRunning, resInR: espRunning, espUp: espRunning, nktUp: espRunning && s.center > 0.05,
          annGasL: gasShare > 0.05, annGasR: gasShare > 0.05,
          stemLower: activeRun, stemUpper: activeRun && openCenter,
          lubPre: espRunning && openCenter, lubPost: espRunning && openLub, lubJet: espRunning && openLub && lubPlugOpen,
          linPre: espRunning && openCenter, linMid: espRunning && openLin,
          linPost: activeRun && openLin && s.choke > 0.01 && !isHydrate,
          annPre: openAnn && dynAnnP > 0.3, annPost: openAnn && (cvPressOpen || (!cvEnabled && Math.abs(annRate) > 0.05)),
          outflow: (linRate > 0.02 || annRate > 0.02),
          sampler: samplerFlowing,
          topPre: openCenter,
          topMid: openTop1 && dynBufP > 0.3,
          topJet: openTop2 && brsPlugs.top.open && dynBufP > 0.3,
          midPre: dynAnnP > 0.3,
          midMid: openMid1 && dynAnnP > 0.3,
          midJet: openMid2 && brsPlugs.mid.open && dynAnnP > 0.3,
          lowPre: isMkpFault && dynLowP > 0.3,
          lowJet: isMkpFault && openLow && brsPlugs.low.open && dynLowP > 0.3
        };

        const bufferOilActive = activeRun && openLin && s.choke > 0.01 && !isHydrate && linRate > 0.02;
        const oilShare = Math.max(0, 1 - gasShare);
        oilStreamTubes.forEach((st) => {
          st.mesh.visible = false; // Replaced by oil bubbles (oilInst)
        });
        updateParticleSet(oilParticles, oilInst, dt, elapsed, segRates, segActive, false, gasShare, bufferOilActive);
        updateParticleSet(gasParticles, gasInst, dt, elapsed, segRates, segActive, true, gasShare, bufferOilActive);
      }

      gauges.top.rotation.z = THREE.MathUtils.lerp(gauges.top.rotation.z, THREE.MathUtils.lerp(2.35, -2.35, Math.min(1, pTop / 25)), 0.14);
      gauges.mid.rotation.z = THREE.MathUtils.lerp(gauges.mid.rotation.z, THREE.MathUtils.lerp(2.35, -2.35, Math.min(1, pMid / 25)), 0.14);
      gauges.low.rotation.z = THREE.MathUtils.lerp(gauges.low.rotation.z, THREE.MathUtils.lerp(2.35, -2.35, Math.min(1, pLow / 25)), 0.14);
      if (gauges.line) gauges.line.rotation.z = THREE.MathUtils.lerp(gauges.line.rotation.z, THREE.MathUtils.lerp(2.35, -2.35, Math.min(1, pLin / 25)), 0.14);

      if (drillRigGroup.visible) {
        drillSwivel.position.y = 6.2 + Math.sin(elapsed * 0.7) * 0.75;
        drillPipeMesh.rotation.y += dt * 3.8;
        drillBitMesh.rotation.y += dt * 4.2;
        rotaryBushing.rotation.y += dt * 3.8;
      }
      if (krsRigGroup.visible) {
        krsBlock.position.y = 5.1 + Math.sin(elapsed * 1.1) * 0.55;
      }
      if (fishGroup.visible) {
        overshot.position.y = -9.45 + Math.sin(elapsed * 1.8) * 0.14;
      }
      if (cleanBit.visible) {
        cleanBit.rotation.y += dt * 5.0;
        cleanBit.position.y = -11.55 + Math.sin(elapsed * 2.2) * 0.08;
      }
      if (fracGroup.visible) {
        for (const d of proppantDots) {
          d.userData.phase = (d.userData.phase + dt * 0.65) % 1;
          d.position.x = d.userData.side * (0.45 + d.userData.phase * 3.05);
        }
      }
      if (perfGroup.visible) {
        const ps = 0.72 + 0.34 * (0.5 + 0.5 * Math.sin(elapsed * 6.5));
        for (const j of perfJets) j.scale.set(ps, 1, 1);
      }

      renderer.render(scene, camera);
    }

    syncEspUI();
    animate();
  </script>
</body>
</html>loading index.html…]()
