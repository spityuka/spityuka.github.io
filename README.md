<!DOCTYPE html>
<html lang="hu">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>37 billentyűs HTML Zongora (C3–C6) — v11</title>
  <style>
    :root {
      --bg: #0b1120;
      --panel: #111827;
      --panel-2: #1e293b;
      --border: #334155;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-dark: #0284c7;
      --danger: #ef4444;
      --ok: #22c55e;
      --white-w: 50px;
      --black-w: 32px;
      --key-h: 220px;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at top, #172554 0%, var(--bg) 52%);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      overscroll-behavior: none;
      -webkit-tap-highlight-color: transparent;
    }

    .app {
      width: 100%;
      max-width: 1120px;
      margin: 0 auto;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .card {
      background: rgba(17, 24, 39, 0.92);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 12px;
    }

    .header-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .title {
      font-size: 16px;
      font-weight: 700;
      letter-spacing: 0.2px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .active-notes {
      font-size: 13px;
      color: var(--accent);
      font-weight: 600;
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 4px 10px;
      min-width: 120px;
      text-align: center;
    }

    .controls-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      margin-top: 8px;
    }

    .ctrl-group {
      display: flex;
      align-items: center;
      gap: 6px;
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 5px 8px;
      font-size: 12px;
    }

    select, input[type="text"], input[type="number"], textarea {
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 7px;
      padding: 5px 8px;
      font-size: 12px;
      font-family: inherit;
    }

    button {
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s, border-color 0.15s, transform 0.05s;
    }

    button:hover { background: #334155; }
    button:active { transform: translateY(1px); }

    button.active, .oct-jump-btn.active {
      background: var(--accent-dark);
      border-color: var(--accent);
      color: #fff;
    }

    button.rec-active {
      background: rgba(239, 68, 68, 0.25);
      border-color: var(--danger);
      color: #fecaca;
    }

    button.ok {
      background: rgba(34, 197, 94, 0.2);
      border-color: var(--ok);
      color: #bbf7d0;
    }

    .dot {
      display: inline-block;
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: #64748b;
      margin-right: 4px;
      vertical-align: middle;
    }

    .dot.on { background: var(--ok); box-shadow: 0 0 8px var(--ok); }
    .dot.rec { background: var(--danger); box-shadow: 0 0 8px var(--danger); animation: pulse 0.9s infinite; }

    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.35; }
    }

    .beats {
      display: flex;
      gap: 4px;
      align-items: center;
    }

    .beat-dot {
      width: 10px;
      height: 10px;
      border-radius: 999px;
      background: #334155;
      transition: transform 0.08s, background 0.08s;
    }

    .beat-dot.now {
      background: var(--accent);
      transform: scale(1.25);
      box-shadow: 0 0 8px var(--accent);
    }

    .beat-dot.now.accent {
      background: #f59e0b;
      box-shadow: 0 0 10px #f59e0b;
    }

    .sheet-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .sheet-body {
      margin-top: 10px;
      display: none;
      flex-direction: column;
      gap: 8px;
    }

    .sheet-body.open { display: flex; }

    .sheet-notes {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px;
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      min-height: 44px;
      align-items: center;
    }

    .sheet-chip {
      padding: 4px 8px;
      border-radius: 6px;
      background: var(--panel-2);
      border: 1px solid var(--border);
      font-size: 12px;
      font-weight: 600;
      color: var(--text);
      cursor: pointer;
      transition: background 0.12s, border-color 0.12s, transform 0.08s;
    }

    .sheet-chip:hover {
      background: #334155;
      border-color: var(--accent);
    }

    .sheet-chip.current {
      background: var(--accent-dark);
      border-color: var(--accent);
      color: #fff;
      transform: scale(1.06);
    }

    .sheet-editor {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    @media (max-width: 640px) {
      .sheet-editor { grid-template-columns: 1fr; }
    }

    .sheet-editor textarea {
      grid-column: 1 / -1;
      resize: vertical;
      min-height: 58px;
    }

    .nav-bar {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .nav-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      font-size: 12px;
      color: var(--muted);
    }

    .jump-btns {
      display: flex;
      gap: 4px;
      align-items: center;
    }

    .oct-jump-btn {
      padding: 4px 9px;
      font-size: 11px;
      border-radius: 7px;
    }

    .octave-minimap-track {
      position: relative;
      height: 36px;
      border-radius: 10px;
      background: linear-gradient(180deg, #0f172a 0%, #1e293b 100%);
      border: 1px solid var(--border);
      overflow: hidden;
      touch-action: none;
    }

    .minimap-labels {
      position: absolute;
      inset: 0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0 10px;
      font-size: 11px;
      font-weight: 700;
      color: #64748b;
      pointer-events: none;
      z-index: 1;
    }

    .octave-minimap-slider {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 100%;
      background: transparent;
      cursor: pointer;
      position: relative;
      z-index: 2;
      margin: 0;
    }

    .octave-minimap-slider:focus { outline: none; }

    .octave-minimap-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 60px;
      height: 34px;
      border-radius: 8px;
      background: rgba(56, 189, 248, 0.28);
      border: 2px solid var(--accent);
      box-shadow: 0 0 12px rgba(56, 189, 248, 0.45);
      cursor: grab;
    }

    .octave-minimap-slider::-moz-range-thumb {
      width: 60px;
      height: 34px;
      border-radius: 8px;
      background: rgba(56, 189, 248, 0.28);
      border: 2px solid var(--accent);
      box-shadow: 0 0 12px rgba(56, 189, 248, 0.45);
      cursor: grab;
    }

    .piano-scroll-container {
      overflow-x: auto;
      overflow-y: hidden;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: #020617;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: thin;
      scrollbar-color: #475569 #0f172a;
    }

    .piano-scroll-container::-webkit-scrollbar { height: 8px; }
    .piano-scroll-container::-webkit-scrollbar-track { background: #0f172a; }
    .piano-scroll-container::-webkit-scrollbar-thumb { background: #475569; border-radius: 999px; }

    .piano-keys {
      position: relative;
      display: flex;
      height: var(--key-h);
      touch-action: none;
      user-select: none;
      -webkit-user-select: none;
      margin: 0;
    }

    .key-white {
      width: var(--white-w);
      height: 100%;
      flex: 0 0 var(--white-w);
      background: linear-gradient(180deg, #f8fafc 0%, #e2e8f0 92%, #cbd5e1 100%);
      border-right: 1px solid #94a3b8;
      border-radius: 0 0 7px 7px;
      position: relative;
      z-index: 1;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      align-items: center;
      padding-bottom: 10px;
      color: #334155;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }

    .key-white.active {
      background: linear-gradient(180deg, #bae6fd 0%, #38bdf8 100%);
      color: #0f172a;
      transform: translateY(2px);
    }

    .key-black {
      position: absolute;
      top: 0;
      width: var(--black-w);
      height: 62%;
      background: linear-gradient(180deg, #334155 0%, #0f172a 85%, #020617 100%);
      border: 1px solid #020617;
      border-radius: 0 0 6px 6px;
      z-index: 3;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      align-items: center;
      padding-bottom: 8px;
      color: #cbd5e1;
      font-size: 9px;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.55);
    }

    .key-black.active {
      background: linear-gradient(180deg, #0284c7 0%, #0369a1 100%);
      color: #fff;
      transform: translateY(2px);
    }

    .kbd-label {
      font-size: 9px;
      font-weight: 600;
      opacity: 0.65;
      margin-top: 2px;
    }

    .hide-labels .note-label,
    .hide-labels .kbd-label {
      display: none;
    }


    .reflex-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .reflex-body {
      margin-top: 10px;
      display: none;
      flex-direction: column;
      gap: 8px;
    }

    .reflex-body.open { display: flex; }

    .reflex-stage {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .reflex-stage-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .reflex-ribbon-wrap {
      position: relative;
      height: 54px;
      border-radius: 10px;
      background: linear-gradient(90deg, rgba(56, 189, 248, 0.14) 0%, #020617 28%, #020617 100%);
      border: 1px solid var(--border);
      overflow: hidden;
      display: flex;
      align-items: center;
      padding: 0 10px;
    }

    .reflex-ribbon-anchor {
      position: absolute;
      left: 10px;
      top: 4px;
      bottom: 4px;
      width: 78px;
      border-radius: 8px;
      border: 2px solid var(--accent);
      background: rgba(56, 189, 248, 0.12);
      pointer-events: none;
      z-index: 1;
    }

    .reflex-ribbon-track {
      position: relative;
      display: flex;
      align-items: center;
      gap: 8px;
      z-index: 2;
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1);
      will-change: transform;
    }

    .reflex-chip {
      flex: 0 0 78px;
      height: 40px;
      border-radius: 8px;
      background: var(--panel-2);
      border: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      font-size: 13px;
      font-weight: 800;
      color: var(--text);
      position: relative;
      overflow: hidden;
      transition: transform 0.18s ease, background 0.18s ease, border-color 0.18s ease, opacity 0.18s ease;
    }

    .reflex-chip-dur {
      font-size: 9px;
      font-weight: 700;
      opacity: 0.78;
      line-height: 1;
    }

    .reflex-hold-bar {
      position: absolute;
      left: 0;
      bottom: 0;
      height: 4px;
      width: 0%;
      background: var(--ok);
      transition: width 0.06s linear;
    }

    .reflex-chip.current {
      background: var(--accent-dark);
      border-color: var(--accent);
      color: #fff;
      transform: scale(1.04);
    }

    .reflex-chip.hit {
      background: rgba(34, 197, 94, 0.28);
      border-color: var(--ok);
      color: #bbf7d0;
    }

    .reflex-chip.miss {
      background: rgba(239, 68, 68, 0.28);
      border-color: var(--danger);
      color: #fecaca;
    }

    .reflex-chip.done {
      opacity: 0.42;
    }

    .reflex-target {
      font-size: 28px;
      font-weight: 800;
      letter-spacing: 0.5px;
      color: var(--accent);
      min-width: 110px;
      text-align: center;
      background: var(--panel-2);
      border: 2px solid var(--accent);
      border-radius: 10px;
      padding: 6px 14px;
    }

    .reflex-target.hit {
      border-color: var(--ok);
      color: #bbf7d0;
      background: rgba(34, 197, 94, 0.2);
    }

    .reflex-target.miss {
      border-color: var(--danger);
      color: #fecaca;
      background: rgba(239, 68, 68, 0.2);
    }

    .reflex-stats {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      font-size: 12px;
      color: var(--muted);
    }

    .reflex-pill {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 5px 9px;
      color: var(--text);
      font-weight: 600;
    }

    .key-white.reflex-hint {
      box-shadow: inset 0 0 0 3px #f59e0b;
    }

    .key-black.reflex-hint {
      box-shadow: inset 0 0 0 3px #f59e0b, 0 4px 10px rgba(0, 0, 0, 0.55);
    }


    .mic-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .mic-body {
      margin-top: 10px;
      display: none;
      flex-direction: column;
      gap: 8px;
    }

    .mic-body.open { display: flex; }

    .mic-panel {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .mic-readout {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .mic-note-box {
      font-size: 26px;
      font-weight: 800;
      color: var(--accent);
      background: var(--panel-2);
      border: 2px solid var(--accent);
      border-radius: 10px;
      min-width: 84px;
      text-align: center;
      padding: 6px 12px;
    }

    .mic-meter-wrap {
      width: 140px;
      height: 10px;
      border-radius: 999px;
      background: #1e293b;
      border: 1px solid var(--border);
      overflow: hidden;
      position: relative;
    }

    .mic-meter-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #22c55e, #38bdf8, #f59e0b);
      transition: width 0.05s linear;
    }

    .mic-meter-gate {
      position: absolute;
      top: 0;
      bottom: 0;
      width: 2px;
      background: #ef4444;
      pointer-events: none;
    }


    .range-cal-box {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 12px;
      display: none;
      flex-direction: column;
      gap: 8px;
      font-size: 12px;
    }

    .range-cal-box.open { display: flex; }

    .range-cal-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    @media (max-width: 640px) {
      .range-cal-grid { grid-template-columns: 1fr; }
    }

    .range-slot {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px 10px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .range-slot.armed {
      border-color: #f59e0b;
      box-shadow: 0 0 0 1px rgba(245, 158, 11, 0.35);
    }

    .range-slot.done {
      border-color: var(--ok);
    }

    .cal-box {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 12px;
      display: none;
      flex-direction: column;
      gap: 8px;
    }

    .cal-box.open { display: flex; }

    .cal-steps {
      display: flex;
      gap: 8px;
      align-items: center;
      flex-wrap: wrap;
    }

    .cal-step {
      padding: 5px 10px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: 700;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--muted);
    }

    .cal-step.active {
      border-color: #f59e0b;
      color: #fde68a;
      background: rgba(245, 158, 11, 0.16);
    }

    .cal-step.done {
      border-color: var(--ok);
      color: #bbf7d0;
      background: rgba(34, 197, 94, 0.18);
    }


    button.mic-denied {
      background: rgba(239, 68, 68, 0.22);
      border-color: var(--danger);
      color: #fecaca;
    }

    .perm-guide {
      background: #0f172a;
      border: 1px solid rgba(239, 68, 68, 0.55);
      border-radius: 12px;
      padding: 10px 12px;
      display: none;
      flex-direction: column;
      gap: 6px;
      font-size: 12px;
    }

    .perm-guide.open { display: flex; }

    .perm-guide-title {
      font-weight: 700;
      color: #fecaca;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .perm-guide ul {
      margin: 0;
      padding-left: 18px;
      display: flex;
      flex-direction: column;
      gap: 4px;
      color: var(--text);
    }

    .perm-guide-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 2px;
    }

    .perm-copy-msg {
      font-size: 11px;
      color: #bbf7d0;
      align-self: center;
    }

    .hint {
      font-size: 11px;
      color: var(--muted);
      text-align: center;
      margin-top: 4px;
    }
  
    .ear-bar, .twohand-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .ear-body, .twohand-body {
      margin-top: 10px;
      display: none;
      flex-direction: column;
      gap: 8px;
    }

    .ear-body.open, .twohand-body.open { display: flex; }

    .ear-stage {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .ear-prompt {
      font-size: 16px;
      font-weight: 700;
      color: var(--accent);
    }

    .ear-options {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .twohand-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    @media (max-width: 720px) {
      .twohand-grid { grid-template-columns: 1fr; }
    }

    .hand-box {
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 12px;
    }

    .hand-box.lh { border-left: 4px solid #f59e0b; }
    .hand-box.rh { border-left: 4px solid #38bdf8; }

    .hand-notes {
      font-size: 14px;
      font-weight: 700;
      color: var(--text);
      word-break: break-word;
    }

    .key-white.lh-hint { box-shadow: inset 0 0 0 3px #f59e0b; }
    .key-black.lh-hint { box-shadow: inset 0 0 0 3px #f59e0b, 0 4px 10px rgba(0,0,0,0.55); }
    .key-white.rh-hint { box-shadow: inset 0 0 0 3px #38bdf8; }
    .key-black.rh-hint { box-shadow: inset 0 0 0 3px #38bdf8, 0 4px 10px rgba(0,0,0,0.55); }

  </style>
</head>
<body>
  <div class="app">
    <div class="card">
      <div class="header-top">
        <div class="title">🎹 Zongora <span style="font-size:12px;color:var(-
