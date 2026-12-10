# GROUND-tev
a rescue story 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <!-- Date-based build version (YYYY-MM-DD.N) -->
  <meta name="build" content="2026-12-10.11" />
  <title>GROUNDED — Interactive Animated Short Film</title>
  <style>
    :root {
      --bg: #07090e;
      --ink: #f4f6fb;
      --cyan: #2cf6ff;
      --amber: #ffae19;
      --magenta: #ff2a6d;
      --teal: #1de9b6;
      --panel: rgba(12, 16, 26, 0.94);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%; height: 100%;
      background: var(--bg);
      color: var(--ink);
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      overflow: hidden;
      user-select: none;
    }
    #stage-wrap {
      position: relative;
      width: 100vw;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at center, #111625 0%, #05070b 100%);
    }
    canvas#film-canvas {
      width: 100%;
      height: 100%;
      max-width: 177.78vh;
      max-height: 56.25vw;
      background: #090b12;
      box-shadow: 0 0 40px rgba(0, 0, 0, 0.9);
      display: block;
    }

    /* Top Tactical HUD */
    #hud-top {
      position: absolute;
      top: 14px; left: 18px; right: 18px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      pointer-events: none;
      z-index: 15;
      gap: 10px;
      flex-wrap: wrap;
    }
    .hud-left {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }
    .badge {
      background: rgba(11, 15, 26, 0.94);
      border: 2px solid var(--ink);
      border-radius: 6px;
      box-shadow: 3px 3px 0 var(--cyan);
      padding: 5px 11px;
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 1px;
      text-transform: uppercase;
    }
    .badge.endings-badge {
      box-shadow: 3px 3px 0 var(--teal);
      color: var(--teal);
    }
    #controls-bar {
      pointer-events: auto;
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }
    button.ui-btn {
      background: #121827;
      color: var(--ink);
      border: 2px solid var(--ink);
      border-radius: 6px;
      box-shadow: 3px 3px 0 var(--amber);
      padding: 6px 12px;
      font-weight: 800;
      font-size: 12px;
      letter-spacing: 0.8px;
      cursor: pointer;
      text-transform: uppercase;
      transition: transform 0.08s ease, background 0.12s ease;
    }
    button.ui-btn:hover { background: #1a2338; }
    button.ui-btn:active {
      transform: translate(2px, 2px);
      box-shadow: 1px 1px 0 var(--amber);
    }

    /* Anime Dialogue / Caption Box */
    #caption-box {
      position: absolute;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%);
      width: min(880px, 92vw);
      background: rgba(10, 13, 22, 0.94);
      border: 2px solid var(--ink);
      border-left: 6px solid var(--cyan);
      border-radius: 8px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.8);
      padding: 14px 20px;
      z-index: 16;
      display: none;
    }
    #caption-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
    }
    #speaker-tag {
      display: inline-block;
      background: var(--amber);
      color: #07090e;
      font-weight: 900;
      font-size: 12px;
      padding: 2px 9px;
      border-radius: 4px;
      text-transform: uppercase;
      letter-spacing: 1px;
    }
    #beat-progress {
      font-size: 11px;
      color: #8fa1c7;
      font-weight: 700;
      letter-spacing: 0.8px;
    }
    #caption-text {
      font-size: clamp(14px, 2vw, 18px);
      line-height: 1.42;
      font-weight: 600;
      color: var(--ink);
    }

    /* Ending Banner Overlay */
    #ending-card-banner {
      position: absolute;
      top: 66px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(10, 13, 22, 0.95);
      border: 2px solid var(--amber);
      border-radius: 8px;
      box-shadow: 0 10px 32px rgba(0, 0, 0, 0.85);
      padding: 10px 24px;
      text-align: center;
      z-index: 16;
      display: none;
    }
    #ending-card-sub {
      font-size: 11px;
      font-weight: 900;
      color: var(--amber);
      letter-spacing: 2px;
      text-transform: uppercase;
    }
    #ending-card-title {
      font-size: 20px;
      font-weight: 900;
      letter-spacing: 1.5px;
      text-transform: uppercase;
    }

    /* Dispatch-Style Tactical Choice Overlay */
    #choice-overlay {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at center, rgba(8, 12, 22, 0.42) 0%, rgba(4, 6, 12, 0.86) 100%);
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: flex-end;
      padding: 20px 20px 44px;
      z-index: 22;
    }
    #choice-timer-wrap {
      width: min(780px, 88vw);
      height: 7px;
      background: rgba(255, 255, 255, 0.15);
      border: 1px solid rgba(255, 255, 255, 0.3);
      border-radius: 99px;
      overflow: hidden;
      margin-bottom: 12px;
    }
    #choice-timer-bar {
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, var(--magenta), var(--amber), var(--cyan));
      transform-origin: left center;
    }
    #choice-prompt {
      background: rgba(11, 15, 26, 0.96);
      border: 2px solid var(--ink);
      border-left: 6px solid var(--amber);
      border-radius: 6px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.8);
      padding: 12px 22px;
      font-size: clamp(15px, 2.2vw, 20px);
      font-weight: 900;
      text-transform: uppercase;
      letter-spacing: 1.2px;
      margin-bottom: 16px;
      text-align: center;
      max-width: 780px;
    }
    #choice-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      justify-content: center;
      max-width: 880px;
    }
    .choice-card {
      background: linear-gradient(160deg, rgba(18, 25, 42, 0.96), rgba(10, 14, 24, 0.98));
      color: var(--ink);
      border: 2px solid rgba(244, 246, 251, 0.78);
      border-radius: 8px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.65);
      padding: 15px 18px;
      min-width: 245px;
      max-width: 275px;
      cursor: pointer;
      text-align: left;
      transition: transform 0.14s ease, border-color 0.14s ease, box-shadow 0.14s ease;
    }
    .choice-card:hover {
      background: linear-gradient(160deg, rgba(28, 40, 66, 0.98), rgba(15, 22, 38, 0.98));
      border-color: var(--cyan);
      transform: translateY(-4px);
      box-shadow: 0 12px 28px rgba(44, 246, 255, 0.25);
    }
    .choice-card .c-key {
      display: inline-block;
      background: var(--cyan);
      color: #05070b;
      font-weight: 900;
      font-size: 11px;
      padding: 2px 7px;
      border-radius: 4px;
      margin-bottom: 8px;
    }
    .choice-card .c-title {
      font-size: 16px;
      font-weight: 900;
      margin-bottom: 6px;
      text-transform: uppercase;
    }
    .choice-card .c-desc {
      font-size: 13px;
      color: #c8d2e8;
      line-height: 1.35;
    }

    /* Rig Inspector Bio & Toolbar */
    #rig-bio-card {
      position: absolute;
      top: 66px;
      left: 20px;
      width: min(370px, 88vw);
      background: rgba(10, 13, 22, 0.94);
      border: 2px solid var(--ink);
      border-left: 5px solid var(--cyan);
      border-radius: 8px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.75);
      padding: 14px 16px;
      z-index: 24;
      display: none;
    }
    #rig-bio-name {
      font-size: 17px;
      font-weight: 900;
      color: var(--amber);
      margin-bottom: 4px;
      text-transform: uppercase;
    }
    #rig-bio-role {
      font-size: 11px;
      font-weight: 800;
      color: var(--cyan);
      letter-spacing: 1px;
      margin-bottom: 8px;
      text-transform: uppercase;
    }
    #rig-bio-desc {
      font-size: 13px;
      color: #d6e0f5;
      line-height: 1.4;
    }
    #rig-toolbar {
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      display: none;
      gap: 8px;
      background: rgba(10, 13, 22, 0.95);
      border: 2px solid var(--ink);
      border-radius: 8px;
      box-shadow: 0 8px 28px rgba(0, 0, 0, 0.85);
      padding: 10px 14px;
      z-index: 25;
      flex-wrap: wrap;
      justify-content: center;
      width: min(920px, 95vw);
    }

    /* Main Title & Ending Gallery Overlay */
    #menu-overlay {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at 50% 42%, rgba(16, 23, 40, 0.86), rgba(5, 7, 12, 0.96));
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px;
      z-index: 30;
      text-align: center;
    }
    .subtitle-tag {
      font-size: 13px;
      font-weight: 800;
      letter-spacing: 2px;
      color: var(--amber);
      text-transform: uppercase;
      margin-bottom: 10px;
    }
    .comic-title {
      font-size: clamp(44px, 7.5vw, 88px);
      font-weight: 900;
      font-style: italic;
      letter-spacing: 4px;
      color: var(--ink);
      text-shadow: -3px -3px 0 var(--cyan), 3px 3px 0 var(--magenta), 7px 7px 0 #000;
      margin-bottom: 12px;
    }
    #menu-desc {
      max-width: 650px;
      color: #d4def2;
      margin-bottom: 22px;
      line-height: 1.5;
      font-size: 15px;
    }
    .menu-actions {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
      justify-content: center;
      margin-bottom: 20px;
    }
    .big-btn {
      background: var(--cyan);
      color: #05070b;
      border: 3px solid var(--ink);
      border-radius: 8px;
      box-shadow: 5px 5px 0 var(--magenta);
      padding: 13px 26px;
      font-size: 17px;
      font-weight: 900;
      letter-spacing: 1.4px;
      text-transform: uppercase;
      cursor: pointer;
      transition: transform 0.1s ease;
    }
    .big-btn:hover { transform: translate(-2px, -2px); }
    .big-btn.secondary {
      background: #141b2d;
      color: var(--ink);
      box-shadow: 5px 5px 0 var(--amber);
    }
    #endings-gallery {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
      max-width: 860px;
      margin-bottom: 14px;
    }
    .ending-pill {
      background: rgba(14, 19, 32, 0.9);
      border: 1.5px solid rgba(255, 255, 255, 0.22);
      border-radius: 6px;
      padding: 6px 12px;
      font-size: 11px;
      font-weight: 800;
      color: #7c8db0;
      letter-spacing: 0.6px;
      text-transform: uppercase;
    }
    .ending-pill.unlocked {
      border-color: var(--teal);
      color: var(--teal);
      box-shadow: 0 0 12px rgba(29, 233, 182, 0.22);
    }
    #build-status {
      font-size: 11px;
      color: #8fa1c7;
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <div id="stage-wrap">
    <canvas id="film-canvas" width="1280" height="720"></canvas>

    <!-- Top Tactical HUD -->
    <div id="hud-top">
      <div class="hud-left">
        <div class="badge" id="chapter-badge">EPISODE 00 // STANDBY</div>
        <div class="badge endings-badge" id="endings-counter">ENDINGS: 0/5</div>
      </div>
      <div id="controls-bar">
        <button class="ui-btn" id="btn-next-beat" style="display:none;background:#1a2742;">NEXT BEAT &gt;&gt;</button>
        <button class="ui-btn" id="btn-mute">AUDIO: ON</button>
        <button class="ui-btn" id="btn-rigs">CHARACTER RIGS</button>
        <button class="ui-btn" id="btn-restart">RESTART</button>
      </div>
    </div>

    <!-- Ending Title Banner -->
    <div id="ending-card-banner">
      <div id="ending-card-sub">ENDING 01 // 05</div>
      <div id="ending-card-title">THE GROUNDED CIRCUIT</div>
    </div>

    <!-- Anime Dialogue Caption Box -->
    <div id="caption-box">
      <div id="caption-header">
        <div id="speaker-tag">TAKARA</div>
        <div id="beat-progress">SCENE 1 // 1</div>
      </div>
      <div id="caption-text">...</div>
    </div>

    <!-- Dispatch-Style Interactive Choice Overlay -->
    <div id="choice-overlay">
      <div id="choice-timer-wrap"><div id="choice-timer-bar"></div></div>
      <div id="choice-prompt">MAKE YOUR CALL</div>
      <div id="choice-buttons"></div>
    </div>

    <!-- Rig Inspector Bio Card & Toolbar -->
    <div id="rig-bio-card">
      <div id="rig-bio-name">TAKARA</div>
      <div id="rig-bio-role">SQUAD POINT-MAN // 10FT GROUNDED ARC</div>
      <div id="rig-bio-desc">
        Emits a 10-foot electrical discharge while his copper-soled grounding boots touch the earth. Leaving the ground breaks his circuit immediately.
      </div>
    </div>

    <div id="rig-toolbar">
      <button class="ui-btn" data-rig="takara">TAKARA</button>
      <button class="ui-btn" data-rig="lily">LILY</button>
      <button class="ui-btn" data-rig="ethan">ETHAN</button>
      <button class="ui-btn" data-rig="anomaly">ANOMALY</button>
      <button class="ui-btn" id="btn-rig-action" style="background:#1c3144;">TRIGGER SIGNATURE POWER</button>
      <button class="ui-btn" id="btn-rig-alt" style="background:#2b2140;">ALT / UNGROUNDED POSE</button>
      <button class="ui-btn" id="btn-rig-back" style="background:#ff2a6d;color:#fff;">BACK TO MENU</button>
    </div>

    <!-- Main Title & Ending Gallery Overlay -->
    <div id="menu-overlay">
      <div class="subtitle-tag">INTERACTIVE ANIME SHORT FILM // 5 BRANCHING CHOICES &amp; 5 ENDINGS</div>
      <div class="comic-title">GROUNDED</div>
      <p id="menu-desc">
        No matter how strong superhumans become, nature always finds a way to restore balance.
        Command Takara, Lily, and Ethan through the Sector 9 evacuation.
      </p>
      <div class="menu-actions">
        <button class="big-btn" id="btn-start">PLAY FILM</button>
        <button class="big-btn secondary" id="btn-open-rigs">INSPECT CHARACTER RIGS</button>
      </div>
      <div id="endings-gallery"></div>
      <div id="build-status">Build: 2026-12-10.11 | Dispatch-Grade 60FPS Skeletal &amp; Parallax Engine</div>
    </div>
  </div>

  <!-- Build Version Checker & Smart Cache-Busting -->
  <script>
    (function () {
      const localMeta = document.querySelector('meta[name="build"]');
      const localBuild = localMeta ? localMeta.getAttribute('content').trim() : '2026-12-10.11';

      window.checkBuildUpdate = async function checkBuildUpdate(isPlaybackActive) {
        if (isPlaybackActive) return false;
        if (!window.location.protocol.startsWith('http')) return false;
        try {
          const checkUrl = window.location.pathname + '?v=' + Date.now();
          const res = await fetch(checkUrl, { cache: 'no-store' });
          if (!res.ok) return false;
          const contentType = res.headers.get('content-type') || '';
          if (!contentType.includes('text/html')) return false;
          const html = await res.text();
          const match = html.match(/<meta\s+name=["']build["']\s+content=["']([^"']+)["']/i);
          if (match && match[1] && match[1].trim() !== localBuild) {
            const remoteBuild = match[1].trim();
            const loopKey = 'grounded_reloaded_' + remoteBuild;
            if (!sessionStorage.getItem(loopKey)) {
              sessionStorage.setItem(loopKey, '1');
              const url = new URL(window.location.href);
              url.searchParams.set('v', remoteBuild);
              window.location.replace(url.toString());
              return true;
            }
          }
        } catch (e) {
          // Offline or sandboxed environment — continue smoothly
        }
        return false;
      };

      window.addEventListener('DOMContentLoaded', () => {
        window.checkBuildUpdate(false);
      });
    })();
  </script>

  <!-- Main Interactive Anime Film Engine -->
  <script>
    (() => {
      const canvas = document.getElementById('film-canvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d', { alpha: false });

      // DOM References
      const menuOverlay = document.getElementById('menu-overlay');
      const menuDesc = document.getElementById('menu-desc');
      const choiceOverlay = document.getElementById('choice-overlay');
      const choiceTimerBar = document.getElementById('choice-timer-bar');
      const choicePrompt = document.getElementById('choice-prompt');
      const choiceButtons = document.getElementById('choice-buttons');
      const captionBox = document.getElementById('caption-box');
      const speakerTag = document.getElementById('speaker-tag');
      const beatProgress = document.getElementById('beat-progress');
      const captionText = document.getElementById('caption-text');
      const chapterBadge = document.getElementById('chapter-badge');
      const endingsCounter = document.getElementById('endings-counter');
      const endingsGallery = document.getElementById('endings-gallery');
      const rigToolbar = document.getElementById('rig-toolbar');
      const rigBioCard = document.getElementById('rig-bio-card');
      const rigBioName = document.getElementById('rig-bio-name');
      const rigBioRole = document.getElementById('rig-bio-role');
      const rigBioDesc = document.getElementById('rig-bio-desc');
      const btnNextBeat = document.getElementById('btn-next-beat');
      const endingCardBanner = document.getElementById('ending-card-banner');
      const endingCardSub = document.getElementById('ending-card-sub');
      const endingCardTitle = document.getElementById('ending-card-title');

      function bindClick(id, handler) {
        const el = document.getElementById(id);
        if (el) el.addEventListener('click', handler);
      }

      // Pre-rendered offscreen halftone pattern for Chromebook 60FPS efficiency
      const dotCanvas = document.createElement('canvas');
      dotCanvas.width = 16;
      dotCanvas.height = 16;
      const dctx = dotCanvas.getContext('2d');
      dctx.fillStyle = 'rgba(255, 255, 255, 0.05)';
      dctx.beginPath();
      dctx.arc(4, 4, 1.4, 0, Math.PI * 2);
      dctx.arc(12, 12, 1.4, 0, Math.PI * 2);
      dctx.fill();
      const halftonePattern = ctx.createPattern(dotCanvas, 'repeat');

      // Procedural Web Audio Synthesizer (Zero external sound URLs)
      class SoundFX {
        constructor() {
          this.ctx = null;
          this.muted = false;
        }
        init() {
          if (!this.ctx) {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (AudioCtx) this.ctx = new AudioCtx();
          }
          if (this.ctx && this.ctx.state === 'suspended') this.ctx.resume();
        }
        zap(freq = 240, duration = 0.28) {
          if (this.muted || !this.ctx) return;
          const now = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(freq, now);
          osc.frequency.exponentialRampToValueAtTime(52, now + duration);
          gain.gain.setValueAtTime(0.15, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + duration);
        }
        thud(duration = 0.32) {
          if (this.muted || !this.ctx) return;
          const now = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(115, now);
          osc.frequency.exponentialRampToValueAtTime(26, now + duration);
          gain.gain.setValueAtTime(0.24, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + duration);
        }
        pulse() {
          if (this.muted || !this.ctx) return;
          const now = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(440, now);
          osc.frequency.setValueAtTime(660, now + 0.08);
          gain.gain.setValueAtTime(0.1, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.2);
        }
      }
      const sfx = new SoundFX();

      // Kinematic Rig Helper
      function createRigActor(x, y, scale, pose) {
        return {
          x, y, targetX: x, targetY: y,
          scale, targetScale: scale,
          pose,
          jumpY: 0,
          lean: 0,
          tumbleRot: 0,
          afterimages: []
        };
      }

      // 5 Unlockable Endings Catalog
      const ENDING_CATALOG = [
        {
          id: 'grounded_circuit',
          num: 'ENDING 01 // 05',
          title: 'THE GROUNDED CIRCUIT',
          subtitle: 'SOLO SACRIFICE // BALANCE RESTORED',
          bg: 'skyline',
          narration1: 'Get the train rolling! My copper soles are locked into the steel—this city’s circuit ends with me.',
          narration2: 'Takara discharges his full 10-foot arc into the earth, grounding the anomaly surge as the last train escapes into the dawn.'
        },
        {
          id: 'unbroken_vanguard',
          num: 'ENDING 02 // 05',
          title: 'UNBROKEN VANGUARD',
          subtitle: 'UNITED SQUAD // TRUE BALANCE',
          bg: 'skyline',
          narration1: 'We started this rescue as a squad, and we hold the line as a squad. Watch my 10-foot perimeter!',
          narration2: 'With Lily healed and Ethan guarding his flank, the three operatives contain the breach without losing a single soul.'
        },
        {
          id: 'overgrown_vessel',
          num: 'ENDING 03 // 05',
          title: 'OVERGROWN VESSEL',
          subtitle: 'NATURE RECLAIMS ITS OWN',
          bg: 'overgrown',
          narration1: 'The roots... they’re not attacking anymore, Takara. They’re answering the city’s pulse.',
          narration2: 'Because Lily’s infection went unsevered, nature bridges through her—halting the slaughter by turning Sector 9 into a silent emerald sanctuary.'
        },
        {
          id: 'short_circuit',
          num: 'ENDING 04 // 05',
          title: 'SHORT CIRCUIT',
          subtitle: 'COST OF HESITATION',
          bg: 'tracks',
          narration1: 'Ethan’s armor is scorched and Lily can barely stand—but the evac train cleared the tunnel!',
          narration2: 'Battered by friendly fire and spreading spores, the squad barely survives the fallout—a stark reminder that nature punishes reckless power.'
        },
        {
          id: 'last_departure',
          num: 'ENDING 05 // 05',
          title: 'THE LAST DEPARTURE',
          subtitle: 'SURVIVAL AT A PRICE',
          bg: 'platform',
          narration1: 'We tumbled clear of the tracks just as the doors sealed—we’re alive, even if Sector 9 falls behind us.',
          narration2: 'Grounded by gravity and bruised from the tumble, Takara watches the forest swallow the skyline as humanity learns humility.'
        }
      ];

      function getUnlockedEndings() {
        try {
          const raw = localStorage.getItem('grounded_unlocked_endings');
          return raw ? JSON.parse(raw) : [];
        } catch (e) {
          return [];
        }
      }

      function saveUnlockedEnding(id) {
        try {
          const list = getUnlockedEndings();
          if (!list.includes(id)) {
            list.push(id);
            localStorage.setItem('grounded_unlocked_endings', JSON.stringify(list));
          }
        } catch (e) {
          // Ignore storage restrictions
        }
        renderEndingsGallery();
      }

      function renderEndingsGallery() {
        const unlocked = getUnlockedEndings();
        if (endingsCounter) {
          endingsCounter.textContent = `ENDINGS: ${unlocked.length}/${ENDING_CATALOG.length}`;
        }
        if (!endingsGallery) return;
        endingsGallery.innerHTML = '';
        ENDING_CATALOG.forEach((ed, i) => {
          const isUnlocked = unlocked.includes(ed.id);
          const pill = document.createElement('div');
          pill.className = 'ending-pill' + (isUnlocked ? ' unlocked' : '');
          pill.textContent = isUnlocked ? `0${i + 1}: ${ed.title}` : `0${i + 1}: LOCKED ENDING`;
          endingsGallery.appendChild(pill);
        });
      }

      function evaluateEnding(c) {
        if (c.c3 === 'trust' && c.c5 === 'team') return ENDING_CATALOG[2]; // Overgrown Vessel
        if (c.c3 === 'trust' && c.c4 === 'blast') return ENDING_CATALOG[3]; // Short Circuit
        if (c.c5 === 'alone') return ENDING_CATALOG[0]; // The Grounded Circuit
        if (c.c3 === 'sever' && c.c5 === 'team') return ENDING_CATALOG[1]; // Unbroken Vanguard
        return ENDING_CATALOG[4]; // The Last Departure
      }

      // Application & Story State
      const state = {
        mode: 'menu', // 'menu' | 'playing' | 'bridge' | 'choice' | 'rigs' | 'ended'
        chapterIndex: 0,
        beatIndex: 0,
        beatTimer: 0,
        animTime: 0,
        stepFrame: 0,
        stepAccum: 0,
        shake: 0,
        flash: 0,
        silhouetteFlash: 0,
        camera: { zoom: 1, targetZoom: 1, panX: 0, targetPanX: 0, panY: 0, targetPanY: 0 },
        trainX: 830,
        targetTrainX: 830,
        particles: [],
        activeEnding: null,
        bridge: null,
        choiceTimer: 0,
        choiceMaxTime: 14.0,
        choiceOptionsCache: [],
        _activeChoiceSelect: null,
        actors: {
          takara: createRigActor(400, 560, 1.35, 'idle'),
          lily: createRigActor(230, 560, 1.3, 'normal'),
          ethan: createRigActor(575, 560, 1.35, 'guard'),
          anomalies: [
            createRigActor(860, 560, 1.25, 'stalk'),
            createRigActor(980, 560, 1.25, 'stalk'),
            createRigActor(1100, 560, 1.25, 'stalk')
          ]
        },
        comicPopups: [],
        choices: {
          c1: null,
          c2: null,
          c3: null,
          c4: null,
          c5: null
        },
        rigInspect: {
          character: 'takara',
          poseOverride: null,
          timer: 0
        }
      };

      // Populate atmospheric particles
      for (let i = 0; i < 42; i++) {
        state.particles.push({
          x: Math.random() * 1280,
          y: Math.random() * 680,
          vx: -18 - Math.random() * 35,
          vy: -8 + Math.random() * 24,
          size: 1.5 + Math.random() * 2.5,
          type: i % 3 === 0 ? 'spark' : 'spore',
          phase: Math.random() * Math.PI * 2
        });
      }

      // =========================================================================
      // KINEMATIC & VFX HELPERS
      // =========================================================================
      function damp(current, target, lambda, dt) {
        return current + (target - current) * (1 - Math.exp(-lambda * dt));
      }

      function drawComicLine(x1, y1, x2, y2, color, width = 4) {
        ctx.strokeStyle = color;
        ctx.lineWidth = width;
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.moveTo(x1, y1);
        ctx.lineTo(x2, y2);
        ctx.stroke();
      }

      function drawLightningBolt(x1, y1, x2, y2, color = '#2cf6ff', jagged = 18, width = 3) {
        const steps = 6;
        ctx.save();
        ctx.strokeStyle = color;
        ctx.lineWidth = width;
        ctx.shadowColor = color;
        ctx.shadowBlur = 12;
        ctx.beginPath();
        ctx.moveTo(x1, y1);
        for (let i = 1; i < steps; i++) {
          const t = i / steps;
          const mx = x1 + (x2 - x1) * t + (Math.random() - 0.5) * jagged;
          const my = y1 + (y2 - y1) * t + (Math.random() - 0.5) * jagged;
          ctx.lineTo(mx, my);
        }
        ctx.lineTo(x2, y2);
        ctx.stroke();
        ctx.restore();
      }

      function recordAfterimage(actor, color) {
        actor.afterimages.push({
          x: actor.x,
          y: actor.y + actor.jumpY,
          scale: actor.scale,
          lean: actor.lean,
          color,
          life: 0.28
        });
      }

      function spawnComicPopup(text, x, y, color = '#2cf6ff') {
        state.comicPopups.push({ text, x, y, color, life: 1.1 });
      }

      function drawComicPopups(dt) {
        for (let i = state.comicPopups.length - 1; i >= 0; i--) {
          const p = state.comicPopups[i];
          p.life -= dt;
          p.y -= 28 * dt;
          if (p.life <= 0) {
            state.comicPopups.splice(i, 1);
            continue;
          }
          ctx.save();
          ctx.globalAlpha = Math.min(1, p.life * 1.6);
          ctx.translate(p.x, p.y);
          ctx.rotate(-0.08);
          ctx.font = '900 26px sans-serif';
          ctx.strokeStyle = '#05070b';
          ctx.lineWidth = 6;
          ctx.strokeText(p.text, 0, 0);
          ctx.fillStyle = p.color;
          ctx.fillText(p.text, 0, 0);
          ctx.restore();
        }
      }

      // =========================================================================
      // ANIME CHARACTER & ANOMALY RIGS (DISPATCH-GRADE 60FPS KINEMATICS)
      // =========================================================================
      function drawAnimeFace(skin, skinShadow, eyeColor, expression = 'neutral', isSilhouette = false) {
        // Neck & Cel-Shaded Collar Shadow
        ctx.fillStyle = skinShadow;
        ctx.fillRect(-5, -122, 10, 10);

        // Tapered Shonen Anime Jawline
        ctx.fillStyle = skin;
        ctx.strokeStyle = isSilhouette ? '#ffffff' : '#05070b';
        ctx.lineWidth = 2.6;
        ctx.beginPath();
        ctx.moveTo(-14, -142);
        ctx.lineTo(14, -142);
        ctx.lineTo(13, -128);
        ctx.lineTo(2, -118);
        ctx.lineTo(-11, -127);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

        if (isSilhouette) return;

        // Cheek Cel-Shade
        ctx.fillStyle = skinShadow;
        ctx.beginPath();
        ctx.moveTo(-13, -133);
        ctx.lineTo(-5, -129);
        ctx.lineTo(1, -119);
        ctx.lineTo(-10, -127);
        ctx.closePath();
        ctx.fill();

        // Anime Eyes + Specular Catchlight
        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        ctx.moveTo(-2, -136);
        ctx.lineTo(10, -137);
        ctx.lineTo(9, -131);
        ctx.lineTo(-1, -131);
        ctx.closePath();
        ctx.fill();

        ctx.fillStyle = eyeColor;
        ctx.fillRect(3, -136, 5, 5);
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(4, -135, 2, 2);

        // Angled Eyebrow
        ctx.strokeStyle = '#090b10';
        ctx.lineWidth = 2.5;
        ctx.beginPath();
        if (expression === 'intense') {
          ctx.moveTo(-3, -140);
          ctx.lineTo(11, -137);
        } else {
          ctx.moveTo(-2, -139);
          ctx.lineTo(11, -139);
        }
        ctx.stroke();

        // Mouth
        ctx.strokeStyle = '#1b0f0a';
        ctx.lineWidth = 2;
        ctx.beginPath();
        if (expression === 'intense') {
          ctx.fillStyle = '#ffffff';
          ctx.fillRect(0, -126, 8, 3);
        } else {
          ctx.moveTo(1, -124);
          ctx.lineTo(7, -124);
          ctx.stroke();
        }
      }

      // RIG 1: TAKARA
      function drawTakaraRig(x, y, scale = 1, pose = 'idle', frame = 0, isSilhouette = false, kin = null) {
        const t = state.animTime;
        const jumpY = kin ? kin.jumpY : (pose === 'lunge' ? -38 : 0);
        const tumbleRot = kin ? kin.tumbleRot : 0;
        const extraLean = kin ? kin.lean : 0;

        if (kin && kin.afterimages && kin.afterimages.length > 0 && !isSilhouette) {
          kin.afterimages.forEach((img) => {
            ctx.save();
            ctx.translate(img.x, img.y);
            ctx.scale(img.scale, img.scale);
            ctx.rotate(img.lean);
            ctx.globalAlpha = Math.max(0, img.life * 1.4);
            ctx.fillStyle = img.color;
            ctx.beginPath();
            ctx.moveTo(-22, -118);
            ctx.lineTo(22, -118);
            ctx.lineTo(18, -12);
            ctx.lineTo(-18, -12);
            ctx.closePath();
            ctx.fill();
            ctx.restore();
          });
        }

        ctx.save();
        ctx.translate(x, y);
        ctx.scale(scale, scale);

        if (!isSilhouette) {
          const shadowScale = Math.max(0.45, 1 + jumpY / 140);
          ctx.fillStyle = 'rgba(0, 0, 0, 0.55)';
          ctx.beginPath();
          ctx.ellipse(0, 2, 34 * shadowScale, 8 * shadowScale, 0, 0, Math.PI * 2);
          ctx.fill();
        }

        const breath = Math.sin(t * 3.4) * 2.2;
        const microSway = Math.cos(t * 2.1) * 0.018;
        const isAirborne = pose === 'lunge' || jumpY < -10;
        const lean = extraLean + microSway + (pose === 'lunge' ? 0.36 : (pose === 'charge' ? -0.08 : (pose === 'dash' ? 0.28 : 0)));

        // 10-Foot Grounded Electrical Circuit
        if (!isAirborne && !isSilhouette && pose !== 'fallen') {
          const pulseWave = Math.sin(t * 6) * 6;
          const radiusX = (pose === 'charge' ? 235 : 145) + pulseWave;
          const radiusY = (pose === 'charge' ? 42 : 24) + pulseWave * 0.18;
          ctx.save();
          ctx.strokeStyle = pose === 'charge' ? '#2cf6ff' : 'rgba(44, 246, 255, 0.42)';
          ctx.lineWidth = pose === 'charge' ? 4 : 2;
          ctx.setLineDash([14, 6]);
          ctx.lineDashOffset = -t * 48;
          ctx.beginPath();
          ctx.ellipse(0, 0, radiusX, radiusY, 0, 0, Math.PI * 2);
          ctx.stroke();

          ctx.setLineDash([]);
          ctx.strokeStyle = pose === 'charge' ? 'rgba(255, 174, 25, 0.75)' : 'rgba(44, 246, 255, 0.22)';
          ctx.lineWidth = 1.6;
          ctx.beginPath();
          ctx.ellipse(0, 0, radiusX * 0.72, radiusY * 0.72, 0, 0, Math.PI * 2);
          ctx.stroke();
          ctx.restore();

          ctx.fillStyle = 'rgba(44, 246, 255, 0.85)';
          ctx.font = '800 10px sans-serif';
          ctx.fillText('10FT GROUNDED CIRCUIT', -58, 22);

          if (pose === 'charge') {
            for (let i = 0; i < 6; i++) {
              const ang = (i / 6) * Math.PI * 2 + t * 2.8;
              const bx = Math.cos(ang) * radiusX;
              const by = Math.sin(ang) * radiusY;
              drawLightningBolt(0, -10, bx, by, '#2cf6ff', 22, 3);
            }
          }
        } else if (isAirborne && !isSilhouette) {
          ctx.fillStyle = '#ff2a6d';
          ctx.font = '900 12px sans-serif';
          ctx.fillText('UNGROUNDED // CHARGE LOST', -88, -178);
        }

        ctx.translate(0, jumpY + (pose === 'fallen' ? 0 : breath));
        ctx.rotate(lean + tumbleRot);

        const skin = isSilhouette ? '#000000' : '#593722';
        const skinShadow = isSilhouette ? '#000000' : '#3a2213';
        const jacket = isSilhouette ? '#000000' : '#1b2336';
        const jacketShadow = isSilhouette ? '#000000' : '#0f1420';
        const innerShirt = isSilhouette ? '#000000' : '#0c0f17';
        const stripe = isSilhouette ? '#ffffff' : '#ffae19';
        const cyan = isSilhouette ? '#ffffff' : '#2cf6ff';
        const copper = isSilhouette ? '#ffffff' : '#d97724';

        // Billowing Amber Collar Scarf
        const scarfWave = Math.sin(t * 5.8) * 7 + (pose === 'dash' ? -24 : -6);
        const scarfTip = Math.cos(t * 7.2 - 0.8) * 6;
        ctx.fillStyle = stripe;
        ctx.beginPath();
        ctx.moveTo(-12, -114);
        ctx.quadraticCurveTo(-34, -118 + scarfWave * 0.4, -50 + scarfWave, -104 + scarfWave + scarfTip);
        ctx.lineTo(-43 + scarfWave, -94 + scarfWave + scarfTip);
        ctx.quadraticCurveTo(-26, -106, -10, -106);
        ctx.closePath();
        ctx.fill();

        // Cargo Pants & Knee Guards
        const stride = pose === 'dash' ? Math.sin(t * 14) * 22 : 0;
        const leftFootX = (pose === 'lunge' ? -30 : -15) - stride;
        const rightFootX = (pose === 'lunge' ? 28 : 15) + stride;
        drawComicLine(-11, -54, leftFootX, -16, '#141926', 14);
        drawComicLine(11, -54, rightFootX, -16, '#141926', 14);

        ctx.fillStyle = jacketShadow;
        ctx.fillRect(leftFootX - 7, -38, 14, 9);
        ctx.fillRect(rightFootX - 7, -38, 14, 9);

        // Copper-Soled Grounding Boots
        ctx.fillStyle = isSilhouette ? '#000000' : '#273042';
        ctx.fillRect(leftFootX - 10, -18, 22, 18);
        ctx.fillRect(rightFootX - 10, -18, 22, 18);
        ctx.fillStyle = copper;
        ctx.fillRect(leftFootX - 10, -6, 22, 6);
        ctx.fillRect(rightFootX - 10, -6, 22, 6);

        // Inner Compression Shirt & Utility Belt
        ctx.fillStyle = innerShirt;
        ctx.fillRect(-18, -112, 36, 60);
        ctx.fillStyle = jacketShadow;
        ctx.fillRect(-20, -58, 40, 8);
        ctx.fillStyle = cyan;
        ctx.fillRect(-5, -57, 10, 6);

        // Cropped Charcoal Rescue Jacket + Windswept Coat Tails
        const coatFlutter = Math.sin(t * 6.4 - 0.5) * 6 + (pose === 'dash' ? -16 : 0);
        ctx.fillStyle = jacketShadow;
        ctx.beginPath();
        ctx.moveTo(-21, -60);
        ctx.lineTo(-28 + coatFlutter, -34);
        ctx.lineTo(-10 + coatFlutter * 0.5, -40);
        ctx.closePath();
        ctx.fill();

        ctx.fillStyle = jacket;
        ctx.strokeStyle = isSilhouette ? '#ffffff' : '#05070b';
        ctx.lineWidth = 2.8;
        ctx.beginPath();
        ctx.moveTo(-24, -116);
        ctx.lineTo(24, -116);
        ctx.lineTo(21, -62);
        ctx.lineTo(9, -62);
        ctx.lineTo(7, -108);
        ctx.lineTo(-7, -108);
        ctx.lineTo(-9, -62);
        ctx.lineTo(-21, -62);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

        // High-Vis Amber Stripes
        ctx.fillStyle = stripe;
        ctx.fillRect(-22, -96, 13, 6);
        ctx.fillRect(9, -96, 13, 6);
        ctx.fillRect(-21, -78, 12, 5);
        ctx.fillRect(9, -78, 12, 5);

        // Arms & Glowing Wrist Coils
        if (pose === 'lunge') {
          drawComicLine(-22, -108, -36, -80, jacket, 11);
          drawComicLine(22, -108, 64, -104, jacket, 12);
          ctx.fillStyle = skin;
          ctx.beginPath();
          ctx.arc(68, -104, 8, 0, Math.PI * 2);
          ctx.fill();
        } else if (pose === 'charge') {
          drawComicLine(-22, -108, -46, -85, jacket, 11);
          drawComicLine(22, -108, 46, -85, jacket, 11);
          ctx.fillStyle = cyan;
          ctx.fillRect(-52, -90, 12, 10);
          ctx.fillRect(40, -90, 12, 10);
        } else {
          drawComicLine(-22, -108, -28, -68, jacket, 11);
          drawComicLine(22, -108, 28, -68, jacket, 11);
          ctx.fillStyle = cyan;
          ctx.fillRect(-33, -74, 10, 7);
          ctx.fillRect(23, -74, 10, 7);
        }

        // Anime Head & Static-Charged Short Locs
        const expr = (pose === 'charge' || pose === 'lunge' || pose === 'dash') ? 'intense' : 'neutral';
        drawAnimeFace(skin, skinShadow, pose === 'charge' ? cyan : '#38bdf8', expr, isSilhouette);

        const staticLift = pose === 'charge' ? -11 + Math.sin(t * 12) * 2 : Math.sin(t * 4.2) * 1.8;
        ctx.strokeStyle = isSilhouette ? '#000000' : '#120c08';
        ctx.lineWidth = 5.2;
        ctx.lineCap = 'round';
        for (let i = -3; i <= 3; i++) {
          const tipSway = Math.cos(t * 5 + i) * 1.5;
          ctx.beginPath();
          ctx.moveTo(i * 4.5, -142);
          ctx.quadraticCurveTo(i * 7.5, -158 + staticLift, i * 9 + tipSway, -150 + staticLift * 1.45);
          ctx.stroke();

          if (pose === 'charge' && !isSilhouette) {
            ctx.fillStyle = cyan;
            ctx.beginPath();
            ctx.arc(i * 9 + tipSway, -150 + staticLift * 1.45, 2.2, 0, Math.PI * 2);
            ctx.fill();
          }
        }

        ctx.restore();
      }

      // RIG 2: LILY (Australasian Tactical / Comms Specialist)
      function drawLilyRig(x, y, scale = 1, stateFlag = 'normal', frame = 0, isSilhouette = false, kin = null) {
        const t = state.animTime;
        const jumpY = kin ? kin.jumpY : 0;
        const extraLean = kin ? kin.lean : 0;

        ctx.save();
        ctx.translate(x, y + jumpY);
        ctx.scale(scale, scale);

        if (!isSilhouette) {
          ctx.fillStyle = 'rgba(0, 0, 0, 0.5)';
          ctx.beginPath();
          ctx.ellipse(0, 2, 28, 7, 0, 0, Math.PI * 2);
          ctx.fill();
        }

        const breath = Math.sin(t * 3.1 + 1.1) * 2.0;
        const microSway = Math.sin(t * 2.3 + 0.7) * 0.015;
        ctx.translate(0, breath);
        ctx.rotate(extraLean + microSway);

        const skin = isSilhouette ? '#000000' : '#e8be9e';
        const skinShadow = isSilhouette ? '#000000' : '#c49675';
        const vest = isSilhouette ? '#000000' : '#1c2536';
        const teal = isSilhouette ? '#ffffff' : '#1de9b6';
        const hairColor = isSilhouette ? '#000000' : '#261d19';

        // Recon Leggings & Boots
        drawComicLine(-10, -52, -13, -12, '#131824', 11);
        drawComicLine(10, -52, 13, -12, '#131824', 11);
        ctx.fillStyle = isSilhouette ? '#000000' : '#222b3d';
        ctx.fillRect(-20, -14, 16, 14);
        ctx.fillRect(4, -14, 16, 14);
        ctx.fillStyle = teal;
        ctx.fillRect(-20, -5, 16, 4);
        ctx.fillRect(4, -5, 16, 4);

        // Tactical Vest & Harness Straps
        ctx.fillStyle = vest;
        ctx.strokeStyle = isSilhouette ? '#ffffff' : '#05070b';
        ctx.lineWidth = 2.6;
        ctx.beginPath();
        ctx.moveTo(-19, -110);
        ctx.lineTo(19, -110);
        ctx.lineTo(16, -50);
        ctx.lineTo(-16, -50);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

        ctx.fillStyle = teal;
        ctx.fillRect(-17, -92, 34, 5);
        ctx.fillRect(-11, -110, 4, 58);
        ctx.fillRect(7, -110, 4, 58);

        // Left Arm + Holographic Comms Projection
        drawComicLine(-19, -104, -30, -68, skin, 9);
        ctx.fillStyle = teal;
        ctx.fillRect(-35, -78, 11, 10);

        if (stateFlag === 'comms' && !isSilhouette) {
          ctx.save();
          ctx.strokeStyle = 'rgba(29, 233, 182, 0.8)';
          ctx.fillStyle = 'rgba(29, 233, 182, 0.16)';
          ctx.lineWidth = 1.5;
          ctx.beginPath();
          ctx.moveTo(-30, -76);
          ctx.lineTo(-76, -115);
          ctx.lineTo(-26, -124);
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
          ctx.restore();
        }

        // Right Arm (Normal / Infected Root-Veins / Ripping Silhouette)
        drawComicLine(19, -104, 33, -70, skin, 9);
        if (stateFlag === 'infected') {
          ctx.strokeStyle = isSilhouette ? '#ff2a6d' : '#8a002b';
          ctx.lineWidth = 3;
          ctx.beginPath();
          ctx.moveTo(33, -70);
          ctx.lineTo(24, -88);
          ctx.lineTo(17, -104);
          ctx.stroke();
        } else if (stateFlag === 'ripping') {
          ctx.strokeStyle = '#2cf6ff';
          ctx.lineWidth = 4;
          for (let v = 0; v < 4; v++) {
            ctx.beginPath();
            ctx.moveTo(25 + v * 3, -95 + v * 5);
            ctx.lineTo(62 + v * 9, -112 + v * 9);
            ctx.stroke();
          }
        }

        // Anime Head, Cropped Bob & Comms Headset
        const expr = (stateFlag === 'infected' || stateFlag === 'ripping') ? 'intense' : 'neutral';
        drawAnimeFace(skin, skinShadow, teal, expr, isSilhouette);

        const hairFlutter = Math.sin(t * 4.8) * 3.2;
        ctx.fillStyle = hairColor;
        ctx.beginPath();
        ctx.arc(-1, -135, 16, Math.PI * 0.85, Math.PI * 2.15);
        ctx.lineTo(15 + hairFlutter * 0.5, -122);
        ctx.lineTo(5, -136);
        ctx.lineTo(-14 - hairFlutter * 0.5, -120);
        ctx.closePath();
        ctx.fill();

        if (!isSilhouette) {
          ctx.fillStyle = teal;
          ctx.fillRect(-16, -137, 5, 8);
          drawComicLine(-14, -131, -2, -125, teal, 2);
        }

        ctx.restore();
      }

      // RIG 3: ETHAN (Heavy Vanguard Defender)
      function drawEthanRig(x, y, scale = 1, pose = 'guard', frame = 0, kin = null) {
        const t = state.animTime;
        const jumpY = kin ? kin.jumpY : 0;
        const tumbleRot = kin ? kin.tumbleRot : 0;
        const extraLean = kin ? kin.lean : 0;

        ctx.save();
        ctx.translate(x, y + jumpY);
        ctx.scale(scale, scale);

        ctx.fillStyle = 'rgba(0, 0, 0, 0.55)';
        ctx.beginPath();
        ctx.ellipse(0, 2, 36, 8, 0, 0, Math.PI * 2);
        ctx.fill();

        const breath = pose === 'fallen' ? 0 : Math.sin(t * 2.8 + 2.0) * 2.2;
        const grappleShake = pose === 'headlock' ? Math.sin(t * 26) * 1.6 : 0;
        ctx.translate(grappleShake, breath);
        ctx.rotate(extraLean + tumbleRot);

        const armor = '#252e40';
        const armorDark = '#151b26';
        const orange = '#ff6d00';
        const skin = '#c9936b';
        const skinShadow = '#9e6d49';

        // Armored Greaves & Heavy Boots
        drawComicLine(-15, -56, -21, -12, armorDark, 15);
        drawComicLine(15, -56, 21, -12, armorDark, 15);
        ctx.fillStyle = armor;
        ctx.fillRect(-30, -16, 22, 16);
        ctx.fillRect(8, -16, 22, 16);
        ctx.fillStyle = orange;
        ctx.fillRect(-30, -6, 22, 6);
        ctx.fillRect(8, -6, 22, 6);

        // Segmented Vanguard Chestplate
        ctx.fillStyle = armor;
        ctx.strokeStyle = '#05070b';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(-30, -122);
        ctx.lineTo(30, -122);
        ctx.lineTo(24, -54);
        ctx.lineTo(-24, -54);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

        ctx.fillStyle = armorDark;
        ctx.fillRect(-22, -110, 44, 18);
        ctx.fillStyle = orange;
        ctx.fillRect(-18, -86, 36, 6);

        // Layered Orange Shoulder Pauldrons
        ctx.fillStyle = orange;
        ctx.fillRect(-36, -125, 17, 19);
        ctx.fillRect(19, -125, 17, 19);

        // Heavy Gauntlet Arms
        if (pose === 'headlock') {
          drawComicLine(26, -110, 58, -98, skin, 13);
          drawComicLine(-26, -110, 54, -92, skin, 12);
          ctx.fillStyle = armor;
          ctx.fillRect(46, -104, 16, 14);
        } else {
          drawComicLine(-30, -110, -36, -68, skin, 12);
          drawComicLine(30, -110, 36, -68, skin, 12);
          ctx.fillStyle = armor;
          ctx.fillRect(-42, -78, 12, 14);
          ctx.fillRect(30, -78, 12, 14);
        }

        // Anime Face & Spiky Shonen Hair
        drawAnimeFace(skin, skinShadow, orange, pose === 'headlock' ? 'intense' : 'neutral', false);
        ctx.fillStyle = '#1e1712';
        ctx.beginPath();
        ctx.moveTo(-15, -140);
        ctx.lineTo(-10, -155);
        ctx.lineTo(-2, -146);
        ctx.lineTo(5, -157);
        ctx.lineTo(12, -145);
        ctx.lineTo(16, -138);
        ctx.closePath();
        ctx.fill();

        ctx.restore();
      }

      // RIG 4: NATURE ANOMALY
      function drawAnomalyRig(x, y, scale = 1, frame = 0, stunned = false) {
        const t = state.animTime;
        ctx.save();
        ctx.translate(x, y);
        ctx.scale(scale, scale);

        const twitch = Math.sin(t * 9.5) * 4.5 + Math.cos(t * 15) * 2;
        const pulseRadius = 11 + Math.sin(t * 6.5) * 3;

        // Ambient Shadow Aura
        ctx.fillStyle = stunned ? 'rgba(44, 246, 255, 0.14)' : 'rgba(255, 42, 109, 0.16)';
        ctx.beginPath();
        ctx.ellipse(0, -65, 58, 76, 0, 0, Math.PI * 2);
        ctx.fill();

        // Jagged Botanical Shadow Body
        ctx.fillStyle = stunned ? '#2d1c2b' : '#0b0810';
        ctx.strokeStyle = stunned ? '#2cf6ff' : '#ff2a6d';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(-36, 0);
        ctx.lineTo(-30, -94 + twitch);
        ctx.lineTo(0, -126 - twitch);
        ctx.lineTo(32, -90 + twitch);
        ctx.lineTo(38, 0);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

        // Twisted Root-Antlers
        drawComicLine(-14, -115, -48, -168 + twitch, '#1d3b23', 5);
        drawComicLine(14, -115, 50, -165 - twitch, '#1d3b23', 5);
        drawComicLine(-28, -142, -52, -138, '#285230', 3.5);
        drawComicLine(28, -142, 54, -136, '#285230', 3.5);

        // Pulsing Nature-Balance Core Eye with Slit Pupil
        ctx.fillStyle = stunned ? '#2cf6ff' : '#ff2a6d';
        ctx.beginPath();
        ctx.arc(0, -86, pulseRadius, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#05070b';
        ctx.fillRect(-2, -93, 4, 14);

        ctx.restore();
      }

      // =========================================================================
      // INTERACTIVE STORY SCRIPT & ACTION-BRIDGE SEQUENCES
      // =========================================================================
      const chapters = [
        {
          id: 'ch1',
          title: 'EPISODE 01 // THE SURGE',
          bg: 'city_gate',
          beats: [
            { speaker: 'SYSTEM', text: 'SECTOR 9 TRANSIT PERIMETER — BOTANICAL ANOMALY OVERFLOW DETECTED.', dur: 4.5, poseT: 'idle', poseL: 'comms', poseE: 'guard', anomalies: 1 },
            { speaker: 'LILY', text: 'Sensors are redlining! Nature’s backlash is tearing straight through the subway plaza!', dur: 5.0, poseT: 'idle', poseL: 'comms', poseE: 'guard', anomalies: 2 },
            { speaker: 'ETHAN', text: 'Civilians are still trapped inside the concourse! What’s the play, Takara?', dur: 5.0, poseT: 'charge', poseL: 'normal', poseE: 'guard', anomalies: 2 }
          ],
          choice: {
            key: 'c1',
            prompt: 'CHOICE 1: THE BREACH OPENS — HOW DO YOU RESPOND?',
            options: [
              { val: 'report', tag: 'PROTOCOL', title: 'Report to Base', desc: 'Hold the gate with Ethan while Lily relays coordinates for backup.' },
              { val: 'solo', tag: 'INSTINCT', title: 'Go In Solo', desc: 'Charge ahead alone to contain the surge while Lily & Ethan report in.' }
            ]
          }
        },
        {
          id: 'ch2',
          title: 'EPISODE 02 // CONCOURSE',
          bg: 'concourse',
          beats: [
            {
              speaker: 'TAKARA',
              textFn: (c) => c.c1 === 'solo'
                ? 'I’m inside! My boots are planted on the steel floor—10-foot arc is live!'
                : 'Backup is en route! Ethan, cover the east stairwell while I push forward!',
              dur: 5.2, poseT: 'charge', poseL: 'normal', poseE: 'guard', anomalies: 3
            },
            {
              speaker: 'LILY',
              textFn: (c) => c.c1 === 'solo'
                ? 'Comms locked! Watch your footing, Takara—if you leave the ground, you lose your charge!'
                : 'Three dozen commuters pinned near Track 2! Anomalies are converging fast!',
              dur: 5.2, poseT: 'idle', poseL: 'comms', poseE: 'guard', anomalies: 3
            }
          ],
          choice: {
            key: 'c2',
            prompt: 'CHOICE 2: THE SWARM CLOSES IN — PICK YOUR TACTIC',
            options: [
              { val: 'save', tag: 'RESCUE', title: 'Save Civilians', desc: 'Shield commuters and escort them toward the evacuation platform.' },
              { val: 'kill', tag: 'OFFENSE', title: 'Eliminate Anomalies', desc: 'Unleash grounded 10ft arc bursts to thin the predator pack.' },
              { val: 'agro', tag: 'DECOY', title: 'Draw All Agro', desc: 'Split off from your squad and overdrive your field to pull every anomaly onto you.' }
            ]
          }
        },
        {
          id: 'ch3',
          title: 'EPISODE 03 // THE INFECTION',
          bg: 'corridor',
          beats: [
            {
              speaker: 'ETHAN',
              textFn: (c) => c.c2 === 'agro'
                ? 'Takara pulled the whole pack! Wait—Lily, watch your flank!'
                : 'One slipped past the barrier! Lily, look out!',
              dur: 4.5, poseT: 'idle', poseL: 'infected', poseE: 'guard', anomalies: 1
            },
            {
              speaker: 'LILY',
              text: 'Agh! It grazed my forearm... dark root-veins are spreading, but I’m fine! Keep moving!',
              dur: 5.2, poseT: 'charge', poseL: 'infected', poseE: 'guard', anomalies: 0
            }
          ],
          choice: {
            key: 'c3',
            prompt: 'CHOICE 3: SPORE VEINS CREEP UP LILY’S ARM',
            options: [
              { val: 'sever', tag: 'SURGICAL ARC', title: 'Rip Out the Infection', desc: 'Channel a focused voltage flash to sever the parasitic veins before they spread.' },
              { val: 'trust', tag: 'FAITH', title: 'Trust Lily', desc: 'Take her word that she can fight it off and push immediately for the train.' }
            ]
          }
        },
        {
          id: 'ch4',
          title: 'EPISODE 04 // ESCAPE TRAIN',
          bg: 'platform',
          beats: [
            {
              speaker: 'TAKARA',
              textFn: (c) => c.c3 === 'sever'
                ? 'Hold steady, Lily—one clean flash! ...The veins are severed! Let’s move!'
                : 'Stay close to me, Lily! Don’t let that infection take hold before we board!',
              dur: 5.0, poseT: 'idle', poseL: (c) => c.c3 === 'sever' ? 'normal' : 'infected', poseE: 'headlock', anomalies: 1
            },
            {
              speaker: 'ETHAN',
              text: 'Last train is boarding! I’ve got this alpha anomaly in a headlock—don’t let it reach the doors!',
              dur: 5.2, poseT: 'charge', poseL: (c) => c.c3 === 'sever' ? 'normal' : 'infected', poseE: 'headlock', anomalies: 1
            }
          ],
          choice: {
            key: 'c4',
            prompt: 'CHOICE 4: ETHAN HAS THE ANOMALY IN A HEADLOCK!',
            options: [
              { val: 'blast', tag: 'HIGH RISK', title: 'Fire Electrical Blast', desc: 'Send a 10ft arc straight at them—risking friendly fire on Ethan.' },
              { val: 'hook', tag: 'GROUNDED', title: 'Lunge Right Hook', desc: 'Leave your feet for a heavy right hook—losing your charge and tumbling by the train!' }
            ]
          }
        },
        {
          id: 'ch5',
          title: 'EPISODE 05 // BALANCE',
          bg: 'tracks',
          beats: [
            {
              speaker: 'ETHAN',
              textFn: (c) => c.c4 === 'blast'
                ? 'Gah! That shock clipped my shoulder—but the anomaly is down! Train doors are closing!'
                : 'Oof! We tumbled right past the tracks—you lost your ground charge, but that right hook knocked it cold!',
              dur: 5.4, poseT: (c) => c.c4 === 'hook' ? 'lunge' : 'idle', poseL: (c) => c.c3 === 'sever' ? 'normal' : 'infected', poseE: 'guard', anomalies: 0
            },
            {
              speaker: 'LILY',
              textFn: (c) => c.c3 === 'trust'
                ? 'The civilians are aboard... *cough*... the veins are spreading, Takara. The city isn’t clear yet.'
                : 'All civilians are safe on the train! But more anomalies are rising from the earth to restore balance.',
              dur: 5.4, poseT: 'idle', poseL: (c) => c.c3 === 'sever' ? 'normal' : 'infected', poseE: 'guard', anomalies: 2
            }
          ],
          choice: {
            key: 'c5',
            prompt: 'FINAL CHOICE: THE TRAIN IS READY TO DEPART',
            options: [
              { val: 'alone', tag: 'SACRIFICE', title: 'Go Back Alone', desc: 'Send Lily & Ethan to safety while you plant your boots and clear the city yourself.' },
              { val: 'team', tag: 'UNITED', title: 'Bring Your Team', desc: 'Rally Lily & Ethan back into Sector 9 for one final stand together.' }
            ]
          }
        }
      ];

      function startActionBridge(choiceKey, val, onComplete) {
        state.mode = 'bridge';
        captionBox.style.display = 'block';
        btnNextBeat.style.display = 'none';

        let dur = 2.6;
        let caption = '';
        let speaker = 'ACTION';

        if (choiceKey === 'c1') {
          speaker = val === 'solo' ? 'TAKARA' : 'LILY';
          caption = val === 'solo'
            ? 'Takara blitzes ahead into the concourse in a streak of cyan static!'
            : 'Lily locks in the perimeter relay while Takara and Ethan advance together!';
          state.actors.takara.targetX = val === 'solo' ? 620 : 450;
          state.actors.takara.pose = val === 'solo' ? 'dash' : 'charge';
          state.camera.targetZoom = 1.08;
          sfx.zap(290, 0.35);
          spawnComicPopup(val === 'solo' ? 'BLITZ!' : 'LOCKED IN!', 520, 360, '#2cf6ff');
        } else if (choiceKey === 'c2') {
          speaker = 'TAKARA';
          caption = val === 'agro'
            ? 'Takara overdrives his 10-foot arc, pulling every anomaly away from the squad!'
            : (val === 'kill'
              ? 'High-voltage bolts snap across the steel floor, shattering the frontline pack!'
              : 'Takara shields the commuters as Lily guides them toward the platform!');
          state.actors.takara.pose = 'charge';
          state.flash = 0.4;
          state.shake = 10;
          sfx.zap(340, 0.4);
          spawnComicPopup('10FT SURGE!', 460, 340, '#ffae19');
        } else if (choiceKey === 'c3') {
          dur = 3.0;
          speaker = val === 'sever' ? 'TAKARA' : 'LILY';
          caption = val === 'sever'
            ? 'A blinding voltage flash rips the glowing parasitic root-veins clear of Lily’s arm!'
            : 'Lily clenches her arm as dark botanical veins pulse beneath her sleeve...';
          if (val === 'sever') {
            state.silhouetteFlash = 1.6;
            sfx.zap(460, 0.5);
            spawnComicPopup('SEVERED!', 320, 330, '#2cf6ff');
          } else {
            sfx.thud(0.35);
            spawnComicPopup('SPREADING...', 320, 350, '#ff2a6d');
          }
        } else if (choiceKey === 'c4') {
          dur = 3.0;
          speaker = val === 'blast' ? 'TAKARA' : 'ETHAN';
          caption = val === 'blast'
            ? 'Takara fires a razor-thin arc—blasting the anomaly free of Ethan’s grip!'
            : 'Takara leaps off his feet for a heavy right hook—losing his charge as both tumble beside the train!';
          if (val === 'blast') {
            state.flash = 0.45;
            state.shake = 14;
            state.actors.takara.pose = 'charge';
            sfx.zap(380, 0.4);
            spawnComicPopup('ZAP!!', 680, 340, '#2cf6ff');
          } else {
            state.actors.takara.pose = 'lunge';
            state.actors.takara.jumpY = -44;
            state.actors.takara.tumbleRot = 0.35;
            state.actors.ethan.tumbleRot = -0.25;
            state.shake = 16;
            sfx.thud(0.45);
            spawnComicPopup('RIGHT HOOK!', 660, 340, '#ffae19');
          }
        } else if (choiceKey === 'c5') {
          dur = 3.0;
          speaker = 'TAKARA';
          caption = val === 'alone'
            ? 'The Evac Express accelerates out of Sector 9 as Takara plants his boots for the final circuit!'
            : 'Takara, Lily, and Ethan turn back toward the overgrown skyline—united for the final stand!';
          if (val === 'alone') {
            state.targetTrainX = 1360;
          }
          state.actors.takara.pose = 'charge';
          state.camera.targetZoom = 1.12;
          sfx.zap(310, 0.45);
        }

        speakerTag.textContent = speaker;
        beatProgress.textContent = 'ACTION SEQUENCE';
        captionText.textContent = caption;

        state.bridge = {
          timer: 0,
          dur,
          choiceKey,
          val,
          onComplete
        };
      }

      // =========================================================================
      // BACKGROUND RENDERER (MULTI-PLANE PARALLAX & VOLUMETRICS)
      // =========================================================================
      function drawSceneBackground(bgType) {
        const t = state.animTime;
        const camOffset = (state.camera.zoom - 1) * 90;

        const grad = ctx.createLinearGradient(0, 0, 1280, 720);
        if (bgType === 'platform' || bgType === 'tracks') {
          grad.addColorStop(0, '#08101c');
          grad.addColorStop(1, '#190c1d');
        } else if (bgType === 'skyline') {
          grad.addColorStop(0, '#061220');
          grad.addColorStop(1, '#21140b');
        } else if (bgType === 'overgrown') {
          grad.addColorStop(0, '#081c13');
          grad.addColorStop(1, '#170b19');
        } else {
          grad.addColorStop(0, '#090c17');
          grad.addColorStop(1, '#141a2e');
        }
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, 1280, 720);

        // Far Parallax Skyline
        ctx.save();
        ctx.translate(-camOffset * 0.3, 0);
        ctx.fillStyle = 'rgba(13, 19, 34, 0.85)';
        const buildings = [
          { x: 40, w: 120, h: 340 }, { x: 185, w: 95, h: 270 }, { x: 310, w: 150, h: 410 },
          { x: 520, w: 110, h: 310 }, { x: 690, w: 165, h: 390 }, { x: 910, w: 130, h: 330 },
          { x: 1080, w: 170, h: 420 }
        ];
        buildings.forEach((b, idx) => {
          ctx.fillRect(b.x, 560 - b.h, b.w, b.h);
          ctx.fillStyle = idx % 2 === 0 ? 'rgba(44, 246, 255, 0.14)' : 'rgba(255, 174, 25, 0.12)';
          for (let wy = 560 - b.h + 24; wy < 520; wy += 36) {
            ctx.fillRect(b.x + 18, wy, b.w - 36, 6);
          }
          ctx.fillStyle = 'rgba(13, 19, 34, 0.85)';
        });
        ctx.restore();

        // Volumetric Spotlight Cone
        ctx.save();
        const beamGrad = ctx.createLinearGradient(0, 0, 0, 560);
        beamGrad.addColorStop(0, 'rgba(44, 246, 255, 0.11)');
        beamGrad.addColorStop(1, 'rgba(44, 246, 255, 0.0)');
        ctx.fillStyle = beamGrad;
        ctx.beginPath();
        ctx.moveTo(360, 0);
        ctx.lineTo(520, 0);
        ctx.lineTo(680, 560);
        ctx.lineTo(220, 560);
        ctx.closePath();
        ctx.fill();
        ctx.restore();

        // Halftone Screen-Tone
        ctx.fillStyle = halftonePattern;
        ctx.fillRect(0, 0, 1280, 720);

        // Diagonal Shonen Speed Lines
        ctx.strokeStyle = 'rgba(44, 246, 255, 0.055)';
        ctx.lineWidth = 2;
        const lineShift = (t * 60) % 90;
        for (let i = -400; i < 1400; i += 90) {
          ctx.beginPath();
          ctx.moveTo(i + lineShift, 0);
          ctx.lineTo(i - 260 + lineShift, 720);
          ctx.stroke();
        }

        // Conductive Ground Plane
        ctx.fillStyle = '#070910';
        ctx.fillRect(0, 560, 1280, 160);
        const floorGlow = ctx.createLinearGradient(0, 560, 0, 625);
        floorGlow.addColorStop(0, 'rgba(44, 246, 255, 0.16)');
        floorGlow.addColorStop(1, 'rgba(44, 246, 255, 0)');
        ctx.fillStyle = floorGlow;
        ctx.fillRect(0, 560, 1280, 65);

        ctx.strokeStyle = '#2cf6ff';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(0, 560);
        ctx.lineTo(1280, 560);
        ctx.stroke();

        // Escape Train
        if (bgType === 'platform' || bgType === 'tracks') {
          const tx = state.trainX;
          ctx.fillStyle = '#141c2e';
          ctx.strokeStyle = '#ffae19';
          ctx.lineWidth = 3;
          ctx.fillRect(tx, 340, 430, 215);
          ctx.strokeRect(tx, 340, 430, 215);
          ctx.fillStyle = '#2cf6ff';
          for (let wx = tx + 30; wx < tx + 390; wx += 95) {
            ctx.fillRect(wx, 380, 62, 54);
          }
          ctx.fillStyle = '#ffae19';
          ctx.font = '900 13px sans-serif';
          ctx.fillText('EVAC EXPRESS // TRACK 01', tx + 30, 365);
        }

        // Swaying Overgrown Vines
        const vineSway = Math.sin(t * 2.2) * 14;
        ctx.strokeStyle = bgType === 'overgrown' ? '#235e38' : '#183824';
        ctx.lineWidth = bgType === 'overgrown' ? 14 : 8;
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.quadraticCurveTo(180 + vineSway, 140, 90 + vineSway * 1.4, 310);
        ctx.moveTo(1280, 0);
        ctx.quadraticCurveTo(1080 - vineSway, 160, 1190 - vineSway * 1.4, 340);
        if (bgType === 'overgrown') {
          ctx.moveTo(320, 0);
          ctx.quadraticCurveTo(420 + vineSway, 210, 290 + vineSway * 1.5, 420);
          ctx.moveTo(960, 0);
          ctx.quadraticCurveTo(840 - vineSway, 230, 990 - vineSway * 1.5, 450);
        }
        ctx.stroke();

        // Atmospheric Particles
        state.particles.forEach((p) => {
          ctx.fillStyle = p.type === 'spark'
            ? 'rgba(44, 246, 255, 0.55)'
            : 'rgba(29, 233, 182, 0.35)';
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
          ctx.fill();
        });
      }

      // =========================================================================
      // PLAYBACK & INTERACTION CONTROLLERS
      // =========================================================================
      function startFilm() {
        sfx.init();
        window.checkBuildUpdate(false);
        state.mode = 'playing';
        state.chapterIndex = 0;
        state.beatIndex = 0;
        state.beatTimer = 0;
        state.activeEnding = null;
        state.trainX = 830;
        state.targetTrainX = 830;
        state.camera.targetZoom = 1;
        state.choices = { c1: null, c2: null, c3: null, c4: null, c5: null };
        state.actors.takara = createRigActor(400, 560, 1.35, 'idle');
        state.actors.lily = createRigActor(230, 560, 1.3, 'normal');
        state.actors.ethan = createRigActor(575, 560, 1.35, 'guard');

        menuOverlay.style.display = 'none';
        rigToolbar.style.display = 'none';
        rigBioCard.style.display = 'none';
        choiceOverlay.style.display = 'none';
        endingCardBanner.style.display = 'none';
        captionBox.style.display = 'block';
        btnNextBeat.style.display = 'inline-block';
        triggerBeatEffects();
      }

      function triggerBeatEffects() {
        if (state.activeEnding) {
          chapterBadge.textContent = `${state.activeEnding.num} // ${state.activeEnding.title}`;
          if (state.beatIndex === 0) {
            sfx.zap(290, 0.35);
            state.flash = 0.3;
          }
          return;
        }
        const ch = chapters[state.chapterIndex];
        if (!ch) return;
        chapterBadge.textContent = ch.title;
        const beat = ch.beats[state.beatIndex];
        if (!beat) return;

        state.actors.takara.targetX = 410;
        state.actors.takara.jumpY = 0;
        state.actors.takara.tumbleRot = 0;
        state.actors.ethan.tumbleRot = 0;
        state.camera.targetZoom = 1.0;

        const poseT = typeof beat.poseT === 'function' ? beat.poseT(state.choices) : beat.poseT;
        if (poseT === 'charge') {
          sfx.zap(280, 0.3);
          state.flash = 0.3;
        } else if (poseT === 'lunge') {
          sfx.thud(0.35);
          state.shake = 10;
        }
      }

      function advanceBeat() {
        if (state.mode !== 'playing') return;
        state.beatTimer = 0;
        state.beatIndex++;

        if (state.activeEnding) {
          if (state.beatIndex < 2) {
            triggerBeatEffects();
          } else {
            showEndingSummary();
          }
          return;
        }

        const ch = chapters[state.chapterIndex];
        if (state.beatIndex < ch.beats.length) {
          triggerBeatEffects();
        } else if (ch.choice) {
          presentChoice(ch.choice);
        } else {
          showEndingSummary();
        }
      }

      function presentChoice(choiceObj) {
        state.mode = 'choice';
        state.choiceTimer = state.choiceMaxTime;
        state.choiceOptionsCache = choiceObj.options;
        captionBox.style.display = 'none';
        btnNextBeat.style.display = 'none';
        choiceOverlay.style.display = 'flex';
        choicePrompt.textContent = choiceObj.prompt;
        choiceButtons.innerHTML = '';

        const selectOption = (opt) => {
          if (state.mode !== 'choice') return;
          sfx.pulse();
          state.choices[choiceObj.key] = opt.val;
          choiceOverlay.style.display = 'none';

          startActionBridge(choiceObj.key, opt.val, () => {
            state.chapterIndex++;
            state.beatIndex = 0;
            state.beatTimer = 0;

            if (state.chapterIndex >= chapters.length) {
              state.activeEnding = evaluateEnding(state.choices);
              saveUnlockedEnding(state.activeEnding.id);
              endingCardSub.textContent = state.activeEnding.num;
              endingCardTitle.textContent = state.activeEnding.title;
              endingCardBanner.style.display = 'block';
            }

            captionBox.style.display = 'block';
            btnNextBeat.style.display = 'inline-block';
            state.mode = 'playing';
            triggerBeatEffects();
          });
        };

        choiceObj.options.forEach((opt, idx) => {
          const btn = document.createElement('button');
          btn.className = 'choice-card';
          btn.innerHTML = `
            <div class="c-key">[${idx + 1}] ${opt.tag}</div>
            <div class="c-title">${opt.title}</div>
            <div class="c-desc">${opt.desc}</div>
          `;
          btn.onclick = () => selectOption(opt);
          choiceButtons.appendChild(btn);
        });

        state._activeChoiceSelect = selectOption;
      }

      function showEndingSummary() {
        state.mode = 'ended';
        captionBox.style.display = 'none';
        btnNextBeat.style.display = 'none';
        endingCardBanner.style.display = 'none';
        menuOverlay.style.display = 'flex';

        const ed = state.activeEnding || ENDING_CATALOG[0];
        const c = state.choices;
        const pathSummary = `[${(c.c1 || '').toUpperCase()}] → [${(c.c2 || '').toUpperCase()}] → [${(c.c3 || '').toUpperCase()}] → [${(c.c4 || '').toUpperCase()}] → [${(c.c5 || '').toUpperCase()}]`;

        menuOverlay.querySelector('.subtitle-tag').textContent = `${ed.num} UNLOCKED // ${ed.subtitle}`;
        menuDesc.innerHTML = `
          <strong style="color:#2cf6ff;font-size:18px;">${ed.title}</strong><br>
          <span style="font-size:12px;color:#ffae19;">Decision Path: ${pathSummary}</span><br><br>
          Replay to unlock all 5 endings or inspect the animated character rigs!
        `;
        const startBtn = document.getElementById('btn-start');
        if (startBtn) startBtn.textContent = 'PLAY AGAIN';
      }

      // =========================================================================
      // MAIN 60FPS ANIMATION LOOP
      // =========================================================================
      let lastTime = performance.now();
      function loop(now) {
        const dt = Math.min((now - lastTime) / 1000, 0.1);
        lastTime = now;

        state.animTime += dt;
        state.stepAccum += dt;
        if (state.stepAccum >= 1 / 24) {
          state.stepFrame++;
          state.stepAccum = 0;
        }

        // Update particles
        state.particles.forEach((p) => {
          p.x += p.vx * dt;
          p.y += (p.vy + Math.sin(state.animTime * 2 + p.phase) * 10) * dt;
          if (p.x < -10) p.x = 1290;
          if (p.y < -10) p.y = 670;
          if (p.y > 680) p.y = 0;
        });

        // Smooth camera & train kinematics
        state.camera.zoom = damp(state.camera.zoom, state.camera.targetZoom, 5, dt);
        state.trainX = damp(state.trainX, state.targetTrainX, 2.5, dt);

        // Update actor positions & afterimages
        Object.values(state.actors).forEach((actor) => {
          if (Array.isArray(actor)) return;
          actor.x = damp(actor.x, actor.targetX, 7, dt);
          if (Math.abs(actor.x - actor.targetX) > 25 && state.stepFrame % 2 === 0) {
            recordAfterimage(actor, 'rgba(44, 246, 255, 0.35)');
          }
          for (let i = actor.afterimages.length - 1; i >= 0; i--) {
            actor.afterimages[i].life -= dt;
            if (actor.afterimages[i].life <= 0) actor.afterimages.splice(i, 1);
          }
        });

        // Timed choice countdown
        if (state.mode === 'choice' && state.choiceTimer > 0) {
          state.choiceTimer = Math.max(0, state.choiceTimer - dt);
          if (choiceTimerBar) {
            choiceTimerBar.style.transform = `scaleX(${state.choiceTimer / state.choiceMaxTime})`;
          }
          if (state.choiceTimer === 0 && state._activeChoiceSelect && state.choiceOptionsCache.length > 0) {
            state._activeChoiceSelect(state.choiceOptionsCache[0]);
          }
        }

        if (state.shake > 0) state.shake = Math.max(0, state.shake - dt * 35);
        if (state.flash > 0) state.flash = Math.max(0, state.flash - dt * 1.5);
        if (state.silhouetteFlash > 0) state.silhouetteFlash = Math.max(0, state.silhouetteFlash - dt * 1.1);

        ctx.save();
        if (state.shake > 0) {
          ctx.translate((Math.random() - 0.5) * state.shake, (Math.random() - 0.5) * state.shake);
        }

        // Camera zoom transform
        if (state.camera.zoom !== 1) {
          ctx.translate(640, 360);
          ctx.scale(state.camera.zoom, state.camera.zoom);
          ctx.translate(-640, -360);
        }

        if (state.mode === 'rigs') {
          drawSceneBackground('city_gate');
          chapterBadge.textContent = 'RIG INSPECTOR // 60FPS ANIME KINEMATICS';

          if (state.rigInspect.timer > 0) {
            state.rigInspect.timer -= dt;
            if (state.rigInspect.timer <= 0) state.rigInspect.poseOverride = null;
          }

          const char = state.rigInspect.character;
          const ov = state.rigInspect.poseOverride;

          if (char === 'takara') {
            drawTakaraRig(640, 560, 1.85, ov || 'idle', state.stepFrame, false);
          } else if (char === 'lily') {
            const isSil = ov === 'ripping';
            if (isSil) {
              ctx.fillStyle = '#ffffff';
              ctx.fillRect(0, 0, 1280, 720);
            }
            drawLilyRig(640, 560, 1.85, ov || 'comms', state.stepFrame, isSil);
          } else if (char === 'ethan') {
            drawEthanRig(590, 560, 1.85, ov || 'guard', state.stepFrame);
            if (ov === 'headlock') drawAnomalyRig(735, 560, 1.5, state.stepFrame, true);
          } else if (char === 'anomaly') {
            drawAnomalyRig(640, 560, 2.0, state.stepFrame, ov === 'stunned');
          }
        } else if (state.mode === 'bridge' && state.bridge) {
          const isSil = state.silhouetteFlash > 0;
          if (isSil) {
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, 1280, 720);
          } else {
            const ch = chapters[state.chapterIndex] || chapters[chapters.length - 1];
            drawSceneBackground(ch.bg);
          }

          drawTakaraRig(state.actors.takara.x, 560, 1.35, state.actors.takara.pose, state.stepFrame, isSil, state.actors.takara);
          drawLilyRig(240, 560, 1.3, isSil ? 'ripping' : (state.choices.c3 === 'trust' ? 'infected' : 'normal'), state.stepFrame, isSil);
          if (!isSil) {
            drawEthanRig(600, 560, 1.35, 'guard', state.stepFrame, state.actors.ethan);
            drawAnomalyRig(880, 560, 1.25, state.stepFrame, true);
          }

          state.bridge.timer += dt;
          if (state.bridge.timer >= state.bridge.dur) {
            const cb = state.bridge.onComplete;
            state.bridge = null;
            if (cb) cb();
          }
        } else if (state.mode === 'playing' || state.mode === 'choice') {
          if (state.activeEnding) {
            const ed = state.activeEnding;
            drawSceneBackground(ed.bg);
            const showTeam = state.choices.c5 === 'team';
            drawTakaraRig(430, 560, 1.38, 'charge', state.stepFrame, false, state.actors.takara);
            if (showTeam) {
              drawLilyRig(250, 560, 1.3, state.choices.c3 === 'trust' ? 'infected' : 'normal', state.stepFrame, false);
              drawEthanRig(615, 560, 1.35, 'guard', state.stepFrame);
            }
            speakerTag.textContent = state.beatIndex === 0 ? 'TAKARA' : 'NARRATOR';
            beatProgress.textContent = `${ed.num} // BEAT ${state.beatIndex + 1}/2`;
            captionText.textContent = state.beatIndex === 0 ? ed.narration1 : ed.narration2;

            if (state.mode === 'playing') {
              state.beatTimer += dt;
              if (state.beatTimer >= 5.8) advanceBeat();
            }
          } else {
            const ch = chapters[state.chapterIndex];
            const beat = ch.beats[Math.min(state.beatIndex, ch.beats.length - 1)];
            drawSceneBackground(ch.bg);

            const poseT = typeof beat.poseT === 'function' ? beat.poseT(state.choices) : beat.poseT;
            const poseL = typeof beat.poseL === 'function' ? beat.poseL(state.choices) : beat.poseL;
            const poseE = typeof beat.poseE === 'function' ? beat.poseE(state.choices) : beat.poseE;

            drawTakaraRig(state.actors.takara.x, 560, 1.35, poseT, state.stepFrame, false, state.actors.takara);
            drawLilyRig(240, 560, 1.3, poseL, state.stepFrame, false);
            drawEthanRig(605, 560, 1.35, poseE, state.stepFrame, state.actors.ethan);
            for (let a = 0; a < (beat.anomalies || 0); a++) {
              drawAnomalyRig(860 + a * 125, 560, 1.25, state.stepFrame + a * 3, poseE === 'headlock');
            }

            speakerTag.textContent = beat.speaker;
            beatProgress.textContent = `BEAT ${state.beatIndex + 1} // ${ch.beats.length}`;
            captionText.textContent = typeof beat.textFn === 'function' ? beat.textFn(state.choices) : beat.text;

            if (state.mode === 'playing') {
              state.beatTimer += dt;
              if (state.beatTimer >= beat.dur) advanceBeat();
            }
          }
        } else {
          // Animated Title / Ending Showcase Backdrop
          drawSceneBackground('city_gate');
          drawTakaraRig(330, 560, 1.35, 'charge', state.stepFrame);
          drawLilyRig(175, 560, 1.3, 'comms', state.stepFrame);
          drawEthanRig(495, 560, 1.35, 'guard', state.stepFrame);
          drawAnomalyRig(980, 560, 1.4, state.stepFrame);
        }

        drawComicPopups(dt);
        ctx.restore();

        // Impact Flash Overlay
        if (state.flash > 0) {
          ctx.fillStyle = `rgba(44, 246, 255, ${state.flash})`;
          ctx.fillRect(0, 0, 1280, 720);
        }

        // 2.39:1 Theatrical Anime Letterbox Bars
        ctx.fillStyle = '#040509';
        ctx.fillRect(0, 0, 1280, 26);
        ctx.fillRect(0, 694, 1280, 26);

        requestAnimationFrame(loop);
      }

      // =========================================================================
      // UI EVENT BINDINGS
      // =========================================================================
      const RIG_BIOS = {
        takara: {
          name: 'TAKARA',
          role: 'SQUAD POINT-MAN // 10FT GROUNDED ARC',
          desc: 'Emits a 10-foot electrical discharge while his copper-soled grounding boots touch solid ground. Leaving his feet breaks the circuit immediately.'
        },
        lily: {
          name: 'LILY',
          role: 'TACTICAL & COMMS SPECIALIST',
          desc: 'Australasian evac coordinator equipped with a wrist holographic scanner. Suffers a creeping botanical root-vein infection in Episode 03.'
        },
        ethan: {
          name: 'ETHAN',
          role: 'HEAVY VANGUARD DEFENDER',
          desc: 'Close-quarters frontline operative in orange-plated armor who pins a surging anomaly in a desperate headlock beside the escape train.'
        },
        anomaly: {
          name: 'NATURE ANOMALY',
          role: 'ECOSYSTEM BALANCE MANIFESTATION',
          desc: 'Predatory shadow-root manifestation that surges whenever superhuman power threatens natural equilibrium.'
        }
      };

      function updateRigBio(key) {
        const info = RIG_BIOS[key] || RIG_BIOS.takara;
        rigBioName.textContent = info.name;
        rigBioRole.textContent = info.role;
        rigBioDesc.textContent = info.desc;
      }

      function openRigInspector() {
        sfx.init();
        state.mode = 'rigs';
        state.rigInspect.character = 'takara';
        state.rigInspect.poseOverride = null;
        updateRigBio('takara');
        menuOverlay.style.display = 'none';
        choiceOverlay.style.display = 'none';
        captionBox.style.display = 'none';
        endingCardBanner.style.display = 'none';
        btnNextBeat.style.display = 'none';
        rigToolbar.style.display = 'flex';
        rigBioCard.style.display = 'block';
      }

      bindClick('btn-start', startFilm);
      bindClick('btn-restart', startFilm);
      bindClick('btn-next-beat', advanceBeat);
      bindClick('btn-rigs', openRigInspector);
      bindClick('btn-open-rigs', openRigInspector);

      bindClick('btn-mute', (e) => {
        sfx.init();
        sfx.muted = !sfx.muted;
        e.target.textContent = sfx.muted ? 'AUDIO: OFF' : 'AUDIO: ON';
      });

      bindClick('btn-rig-back', () => {
        state.mode = 'menu';
        rigToolbar.style.display = 'none';
        rigBioCard.style.display = 'none';
        menuOverlay.style.display = 'flex';
        chapterBadge.textContent = 'EPISODE 00 // STANDBY';
      });

      document.querySelectorAll('#rig-toolbar [data-rig]').forEach((btn) => {
        btn.addEventListener('click', () => {
          sfx.pulse();
          const key = btn.getAttribute('data-rig');
          state.rigInspect.character = key;
          state.rigInspect.poseOverride = null;
          updateRigBio(key);
        });
      });

      bindClick('btn-rig-action', () => {
        sfx.init();
        const c = state.rigInspect.character;
        state.rigInspect.timer = 1.8;
        if (c === 'takara') {
          state.rigInspect.poseOverride = 'charge';
          sfx.zap(320, 0.35);
        } else if (c === 'lily') {
          state.rigInspect.poseOverride = 'ripping';
          sfx.zap(420, 0.4);
        } else if (c === 'ethan') {
          state.rigInspect.poseOverride = 'headlock';
          sfx.thud(0.3);
        } else {
          state.rigInspect.poseOverride = 'stunned';
          sfx.zap(260, 0.3);
        }
      });

      bindClick('btn-rig-alt', () => {
        sfx.init();
        const c = state.rigInspect.character;
        state.rigInspect.timer = 1.8;
        if (c === 'takara') {
          state.rigInspect.poseOverride = 'lunge';
          sfx.thud(0.3);
        } else if (c === 'lily') {
          state.rigInspect.poseOverride = 'infected';
          sfx.pulse();
        } else {
          state.rigInspect.poseOverride = null;
          sfx.pulse();
        }
      });

      // Keyboard Shortcuts: 1/2/3 for Dispatch choice selection, Space/Right for Next Beat
      window.addEventListener('keydown', (e) => {
        if (state.mode === 'choice' && state._activeChoiceSelect) {
          const idx = parseInt(e.key, 10) - 1;
          if (idx >= 0 && idx < state.choiceOptionsCache.length) {
            state._activeChoiceSelect(state.choiceOptionsCache[idx]);
          }
        } else if (state.mode === 'playing' && (e.key === 'ArrowRight' || e.key === ' ')) {
          e.preventDefault();
          advanceBeat();
        }
      });

      renderEndingsGallery();
      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
