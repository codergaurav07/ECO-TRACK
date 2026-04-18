<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>EcoTrack – Smart Plastic Waste Management</title>

  <!-- ─── Google Fonts ─── -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,400&display=swap" rel="stylesheet" />

  <!-- ─── Phosphor Icons CDN ─── -->
  <script src="https://unpkg.com/@phosphor-icons/web@2.1.1/src/index.js"></script>

  <!-- ═══════════════════════════════════════════════════════════
       GLOBAL CSS
  ═══════════════════════════════════════════════════════════ -->
  <style>
    /* ─── CSS Variables ─── */
    :root {
      --bg-deep:   #060d07;
      --bg-card:   rgba(10, 28, 12, 0.72);
      --bg-glass:  rgba(18, 48, 20, 0.55);
      --border:    rgba(52, 211, 99, 0.18);
      --border-hi: rgba(52, 211, 99, 0.45);
      --green-1:   #00e564;
      --green-2:   #34d363;
      --green-3:   #0aab42;
      --green-dim: #1a7a3a;
      --accent:    #b9ff6a;
      --text-hi:   #e8fded;
      --text-md:   #92c89c;
      --text-lo:   #4a7a52;
      --danger:    #ff6b6b;
      --warn:      #ffd166;
      --radius-lg: 20px;
      --radius-md: 14px;
      --radius-sm: 8px;
      --shadow-glow: 0 0 32px rgba(0, 229, 100, 0.18);
      --shadow-card: 0 8px 40px rgba(0,0,0,0.55);
      --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
    }

    /* ─── Reset & Base ─── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%; height: 100%; overflow: hidden;
      font-family: 'DM Sans', sans-serif;
      background: var(--bg-deep);
      color: var(--text-hi);
    }

    /* ─── Ambient background mesh ─── */
    body::before {
      content: '';
      position: fixed; inset: 0; z-index: 0;
      background:
        radial-gradient(ellipse 60% 50% at 10% 0%,  rgba(0,100,40,0.22) 0%, transparent 70%),
        radial-gradient(ellipse 50% 60% at 90% 100%, rgba(0,180,80,0.15) 0%, transparent 70%),
        radial-gradient(ellipse 40% 40% at 50% 50%,  rgba(0,50,20,0.12) 0%, transparent 80%);
      pointer-events: none;
    }

    /* ─── Scrollable section wrapper ─── */
    #app {
      position: fixed; inset: 0; z-index: 1;
      display: flex; flex-direction: column;
    }

    /* ═══════════════════════════════════════════════════════
       NAV BAR
    ═══════════════════════════════════════════════════════ */
    #navbar {
      display: flex;
      align-items: center;
      gap: 4px;
      padding: 0 28px;
      height: 64px;
      background: rgba(6,13,7,0.88);
      backdrop-filter: blur(20px);
      border-bottom: 1px solid var(--border);
      flex-shrink: 0;
      z-index: 100;
    }

    #navbar .logo {
      display: flex; align-items: center; gap: 10px;
      margin-right: 20px; flex-shrink: 0;
    }
    #navbar .logo .logo-icon {
      width: 36px; height: 36px;
      background: linear-gradient(135deg, var(--green-1), var(--green-3));
      border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 18px;
      box-shadow: 0 0 14px rgba(0,229,100,0.4);
    }
    #navbar .logo span {
      font-family: 'Syne', sans-serif;
      font-size: 1.2rem; font-weight: 800;
      background: linear-gradient(90deg, var(--green-1), var(--accent));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    }

    .nav-btn {
      display: flex; align-items: center; gap: 6px;
      padding: 7px 13px;
      background: transparent;
      border: 1px solid transparent;
      border-radius: var(--radius-sm);
      color: var(--text-md);
      font-family: 'DM Sans', sans-serif;
      font-size: 0.82rem; font-weight: 500;
      cursor: pointer;
      transition: var(--transition);
      white-space: nowrap;
    }
    .nav-btn:hover {
      background: var(--bg-glass);
      border-color: var(--border);
      color: var(--text-hi);
    }
    .nav-btn.active {
      background: rgba(0,229,100,0.12);
      border-color: var(--border-hi);
      color: var(--green-1);
    }
    .nav-btn i { font-size: 1rem; }

    /* ─── Spacer ─── */
    .nav-spacer { flex: 1; }

    /* ─── Notification dot ─── */
    .nav-badge {
      display: inline-flex; align-items: center; justify-content: center;
      width: 16px; height: 16px;
      background: var(--green-1);
      border-radius: 50%;
      font-size: 0.65rem; font-weight: 700;
      color: #000;
    }

    /* ═══════════════════════════════════════════════════════
       SECTION SYSTEM
    ═══════════════════════════════════════════════════════ */
    .section {
      display: none;
      flex: 1;
      overflow-y: auto;
      padding: 32px 40px;
      animation: fadeUp 0.4s ease forwards;
    }
    .section.active { display: block; }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(18px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* ─── Scrollbar styling ─── */
    .section::-webkit-scrollbar { width: 6px; }
    .section::-webkit-scrollbar-track { background: transparent; }
    .section::-webkit-scrollbar-thumb { background: var(--green-dim); border-radius: 99px; }

    /* ═══════════════════════════════════════════════════════
       REUSABLE COMPONENTS
    ═══════════════════════════════════════════════════════ */

    /* ─── Glass Card ─── */
    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      backdrop-filter: blur(18px);
      box-shadow: var(--shadow-card);
      transition: var(--transition);
    }
    .card:hover { border-color: var(--border-hi); box-shadow: var(--shadow-glow); }

    /* ─── Section Title ─── */
    .sec-title {
      font-family: 'Syne', sans-serif;
      font-size: 2rem; font-weight: 800;
      background: linear-gradient(90deg, var(--text-hi) 0%, var(--green-1) 100%);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      margin-bottom: 6px;
    }
    .sec-sub {
      color: var(--text-md); font-size: 0.95rem; margin-bottom: 28px;
    }

    /* ─── Green Button ─── */
    .btn-primary {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 12px 26px;
      background: linear-gradient(135deg, var(--green-1), var(--green-3));
      color: #020f03;
      font-family: 'DM Sans', sans-serif;
      font-size: 0.9rem; font-weight: 700;
      border: none; border-radius: 10px;
      cursor: pointer;
      box-shadow: 0 4px 20px rgba(0,229,100,0.35);
      transition: var(--transition);
    }
    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 30px rgba(0,229,100,0.5);
    }
    .btn-primary:active { transform: translateY(0); }

    /* ─── Ghost Button ─── */
    .btn-ghost {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 11px 24px;
      background: transparent;
      color: var(--green-1);
      font-family: 'DM Sans', sans-serif;
      font-size: 0.9rem; font-weight: 600;
      border: 1.5px solid var(--green-dim);
      border-radius: 10px;
      cursor: pointer;
      transition: var(--transition);
    }
    .btn-ghost:hover {
      border-color: var(--green-1);
      background: rgba(0,229,100,0.08);
      transform: translateY(-2px);
    }

    /* ─── Tag/Badge ─── */
    .badge {
      display: inline-flex; align-items: center; gap: 5px;
      padding: 4px 11px;
      border-radius: 99px;
      font-size: 0.75rem; font-weight: 600;
    }
    .badge-green { background: rgba(0,229,100,0.12); color: var(--green-1); border: 1px solid rgba(0,229,100,0.22); }
    .badge-gold  { background: rgba(255,209,102,0.12); color: var(--warn);   border: 1px solid rgba(255,209,102,0.22); }
    .badge-red   { background: rgba(255,107,107,0.12); color: var(--danger); border: 1px solid rgba(255,107,107,0.22); }

    /* ─── Progress Bar ─── */
    .progress-wrap { background: rgba(255,255,255,0.06); border-radius: 99px; height: 8px; overflow: hidden; }
    .progress-fill {
      height: 100%; border-radius: 99px;
      background: linear-gradient(90deg, var(--green-3), var(--green-1));
      transition: width 1.2s cubic-bezier(0.4,0,0.2,1);
    }

    /* ─── Divider ─── */
    .divider { height: 1px; background: var(--border); margin: 20px 0; }

    /* ─── Grid Helpers ─── */
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3,1fr); gap: 20px; }
    .grid-4 { display: grid; grid-template-columns: repeat(4,1fr); gap: 18px; }

    /* ═══════════════════════════════════════════════════════
       ① HOME SECTION
    ═══════════════════════════════════════════════════════ */
    #sec-home {
      display: flex;
      flex-direction: column;
      justify-content: center;
      min-height: calc(100vh - 64px);
      padding: 0 60px;
    }

    #sec-home.active { display: flex; }

    .home-hero {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 60px;
      align-items: center;
      max-width: 1200px;
      margin: 0 auto;
    }

    .home-tagline {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 6px 14px;
      background: rgba(0,229,100,0.08);
      border: 1px solid rgba(0,229,100,0.2);
      border-radius: 99px;
      color: var(--green-1);
      font-size: 0.82rem; font-weight: 600;
      margin-bottom: 22px;
      animation: pulse-badge 3s ease infinite;
    }
    @keyframes pulse-badge {
      0%,100% { box-shadow: 0 0 0 0 rgba(0,229,100,0.2); }
      50%      { box-shadow: 0 0 0 8px rgba(0,229,100,0); }
    }

    .home-h1 {
      font-family: 'Syne', sans-serif;
      font-size: clamp(2.4rem, 4vw, 3.4rem);
      font-weight: 800;
      line-height: 1.12;
      margin-bottom: 20px;
    }
    .home-h1 .highlight {
      background: linear-gradient(90deg, var(--green-1) 0%, var(--accent) 100%);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    }

    .home-desc {
      color: var(--text-md);
      font-size: 1.05rem; line-height: 1.7;
      margin-bottom: 34px;
      max-width: 480px;
    }

    .home-cta { display: flex; gap: 14px; align-items: center; margin-bottom: 44px; }

    .home-stats {
      display: flex; gap: 32px;
      padding-top: 28px;
      border-top: 1px solid var(--border);
    }
    .home-stat-num {
      font-family: 'Syne', sans-serif;
      font-size: 1.6rem; font-weight: 800;
      color: var(--green-1);
    }
    .home-stat-lbl { font-size: 0.78rem; color: var(--text-lo); margin-top: 2px; }

    /* ─── Hero visual ─── */
    .home-visual {
      position: relative;
      height: 420px;
    }
    .home-globe {
      position: absolute;
      inset: 0;
      display: flex; align-items: center; justify-content: center;
    }
    .globe-ring {
      position: absolute;
      border-radius: 50%;
      border: 1.5px solid var(--border);
    }
    .globe-ring:nth-child(1) { width: 340px; height: 340px; animation: spin 28s linear infinite; }
    .globe-ring:nth-child(2) { width: 260px; height: 260px; animation: spin 18s linear infinite reverse; border-style: dashed; }
    .globe-ring:nth-child(3) { width: 180px; height: 180px; animation: spin 12s linear infinite; }

    @keyframes spin { to { transform: rotate(360deg); } }

    .globe-center {
      width: 120px; height: 120px;
      background: linear-gradient(135deg, var(--green-3), rgba(0,229,100,0.2));
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 3rem;
      box-shadow: 0 0 60px rgba(0,229,100,0.3), inset 0 0 30px rgba(0,229,100,0.1);
      z-index: 2;
    }

    .floating-card {
      position: absolute;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 12px 16px;
      backdrop-filter: blur(12px);
      box-shadow: var(--shadow-card);
      font-size: 0.82rem;
    }
    .floating-card.fc-1 { top: 30px; right: 20px; animation: float1 4s ease infinite; }
    .floating-card.fc-2 { bottom: 50px; left: 10px; animation: float2 5s ease infinite; }
    .floating-card.fc-3 { top: 50%; right: -20px; transform: translateY(-50%); animation: float1 3.5s ease infinite; }

    @keyframes float1 {
      0%,100% { transform: translateY(0); }
      50%      { transform: translateY(-10px); }
    }
    @keyframes float2 {
      0%,100% { transform: translateY(0); }
      50%      { transform: translateY(8px); }
    }

    .fc-icon { font-size: 1.4rem; margin-bottom: 4px; }
    .fc-val { font-family: 'Syne', sans-serif; font-size: 1.1rem; font-weight: 700; color: var(--green-1); }
    .fc-lbl { color: var(--text-lo); font-size: 0.7rem; }

    /* motivational ticker */
    .eco-ticker {
      display: flex; align-items: center; gap: 12px;
      padding: 10px 20px;
      background: rgba(0,229,100,0.05);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      color: var(--green-1);
      font-size: 0.82rem; font-weight: 500;
      position: sticky; bottom: 0;
      overflow: hidden;
    }
    .ticker-track {
      display: flex; gap: 60px;
      animation: ticker 20s linear infinite;
      white-space: nowrap;
    }
    @keyframes ticker { from { transform: translateX(0); } to { transform: translateX(-50%); } }

    /* ═══════════════════════════════════════════════════════
       ② DASHBOARD SECTION
    ═══════════════════════════════════════════════════════ */
    .dash-kpi-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 18px;
      margin-bottom: 24px;
    }
    .kpi-card {
      padding: 22px 20px;
      position: relative;
      overflow: hidden;
    }
    .kpi-card::after {
      content: '';
      position: absolute;
      bottom: -20px; right: -20px;
      width: 80px; height: 80px;
      background: radial-gradient(circle, var(--green-3) 0%, transparent 70%);
      opacity: 0.25;
    }
    .kpi-icon {
      width: 40px; height: 40px;
      background: rgba(0,229,100,0.1);
      border: 1px solid var(--border);
      border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.2rem;
      margin-bottom: 14px;
    }
    .kpi-val {
      font-family: 'Syne', sans-serif;
      font-size: 2rem; font-weight: 800;
      color: var(--text-hi);
    }
    .kpi-lbl { font-size: 0.82rem; color: var(--text-md); margin-top: 4px; }
    .kpi-delta {
      display: inline-flex; align-items: center; gap: 4px;
      margin-top: 8px;
      font-size: 0.75rem;
    }
    .kpi-delta.up { color: var(--green-1); }
    .kpi-delta.dn { color: var(--danger); }

    /* ─── Charts Row ─── */
    .dash-charts { display: grid; grid-template-columns: 1.5fr 1fr; gap: 20px; margin-bottom: 24px; }

    .chart-panel { padding: 22px; }
    .chart-title {
      font-family: 'Syne', sans-serif;
      font-size: 1rem; font-weight: 700;
      color: var(--text-hi); margin-bottom: 18px;
    }

    /* Bar chart */
    .bar-chart {
      display: flex;
      align-items: flex-end;
      gap: 10px;
      height: 160px;
    }
    .bar-group { flex: 1; display: flex; flex-direction: column; align-items: center; gap: 6px; }
    .bar {
      width: 100%;
      border-radius: 6px 6px 0 0;
      background: linear-gradient(180deg, var(--green-1), var(--green-3));
      transition: height 1.2s cubic-bezier(0.4,0,0.2,1);
      position: relative;
      cursor: pointer;
    }
    .bar:hover { filter: brightness(1.2); }
    .bar-lbl { font-size: 0.68rem; color: var(--text-lo); }
    .bar-val { font-size: 0.7rem; color: var(--green-1); font-weight: 600; }

    /* Doughnut-style ring chart */
    .ring-chart {
      display: flex; flex-direction: column; align-items: center;
      gap: 16px; padding-top: 10px;
    }
    .ring-svg { position: relative; }
    .ring-center-text {
      position: absolute; inset: 0;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
    }
    .ring-big-num {
      font-family: 'Syne', sans-serif;
      font-size: 1.5rem; font-weight: 800;
      color: var(--text-hi);
    }
    .ring-sub { font-size: 0.68rem; color: var(--text-lo); }

    .ring-legend {
      display: flex; flex-direction: column; gap: 8px; width: 100%;
    }
    .legend-item {
      display: flex; align-items: center; justify-content: space-between;
      font-size: 0.78rem;
    }
    .legend-dot { width: 10px; height: 10px; border-radius: 50%; margin-right: 8px; }

    /* ─── Activity Feed ─── */
    .activity-feed { padding: 22px; }
    .feed-item {
      display: flex; align-items: center; gap: 14px;
      padding: 12px 0;
      border-bottom: 1px solid var(--border);
    }
    .feed-item:last-child { border-bottom: none; }
    .feed-icon-wrap {
      width: 36px; height: 36px; border-radius: 10px;
      background: rgba(0,229,100,0.1);
      display: flex; align-items: center; justify-content: center;
      flex-shrink: 0;
    }
    .feed-text { flex: 1; }
    .feed-title { font-size: 0.85rem; font-weight: 500; }
    .feed-time { font-size: 0.72rem; color: var(--text-lo); }
    .feed-pts { font-size: 0.82rem; font-weight: 700; color: var(--green-1); }

    /* ─── Eco Score Ring ─── */
    .eco-score-big {
      display: flex; align-items: center; gap: 28px;
      padding: 24px;
    }
    .eco-score-num {
      font-family: 'Syne', sans-serif;
      font-size: 4rem; font-weight: 800;
      color: var(--green-1);
      line-height: 1;
    }
    .eco-score-lbl { font-size: 0.9rem; color: var(--text-md); margin-top: 6px; }
    .eco-score-progress { flex: 1; }

    /* ═══════════════════════════════════════════════════════
       ③ SCAN PLASTIC
    ═══════════════════════════════════════════════════════ */
    .scan-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; align-items: start; }

    .camera-panel { padding: 28px; text-align: center; }
    .camera-frame {
      width: 100%;
      aspect-ratio: 16/10;
      background: rgba(0,0,0,0.5);
      border-radius: 14px;
      overflow: hidden;
      border: 2px solid var(--border);
      position: relative;
      margin-bottom: 20px;
    }
    .camera-frame video { width: 100%; height: 100%; object-fit: cover; border-radius: 12px; }
    .camera-placeholder {
      position: absolute; inset: 0;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      gap: 14px;
      color: var(--text-lo);
    }
    .camera-placeholder i { font-size: 3rem; }
    .camera-placeholder p { font-size: 0.88rem; }

    /* scanning overlay */
    .scan-overlay {
      position: absolute; inset: 0;
      display: none;
      align-items: center; justify-content: center;
      background: rgba(0,0,0,0.2);
    }
    .scan-line {
      position: absolute;
      left: 0; right: 0;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--green-1), transparent);
      animation: scan-anim 2s ease-in-out infinite;
    }
    @keyframes scan-anim {
      0%   { top: 10%; }
      50%  { top: 88%; }
      100% { top: 10%; }
    }
    .scan-corners { position: absolute; inset: 15%; }
    .scan-corners::before, .scan-corners::after {
      content: '';
      position: absolute;
      width: 24px; height: 24px;
      border-color: var(--green-1);
      border-style: solid;
    }
    .scan-corners::before { top: 0; left: 0; border-width: 3px 0 0 3px; }
    .scan-corners::after  { bottom: 0; right: 0; border-width: 0 3px 3px 0; }

    /* ─── AI Result Panel ─── */
    .ai-result-panel { padding: 24px; }
    .ai-result-empty {
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      gap: 12px;
      color: var(--text-lo);
      min-height: 200px;
      text-align: center;
    }
    .ai-result-empty i { font-size: 2.5rem; }

    .ai-detected { display: none; }
    .ai-type-chip {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 8px 16px;
      background: rgba(0,229,100,0.1);
      border: 1px solid var(--green-1);
      border-radius: 99px;
      color: var(--green-1);
      font-weight: 700; font-size: 0.9rem;
      margin-bottom: 20px;
    }
    .ai-info-row {
      display: flex; justify-content: space-between;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
      font-size: 0.85rem;
    }
    .ai-info-row span:first-child { color: var(--text-lo); }
    .ai-info-row span:last-child { color: var(--text-hi); font-weight: 600; }

    .scan-tip {
      margin-top: 16px;
      padding: 14px;
      background: rgba(0,229,100,0.05);
      border-radius: 10px;
      border-left: 3px solid var(--green-1);
      font-size: 0.82rem; color: var(--text-md); line-height: 1.6;
    }

    /* recent scan history */
    .scan-history { margin-top: 24px; }
    .scan-history-title {
      font-family: 'Syne', sans-serif;
      font-size: 0.95rem; font-weight: 700;
      color: var(--text-md); margin-bottom: 12px;
    }
    .history-row {
      display: flex; align-items: center; gap: 12px;
      padding: 10px 14px;
      background: var(--bg-glass);
      border-radius: 10px;
      border: 1px solid var(--border);
      margin-bottom: 8px;
      font-size: 0.83rem;
    }
    .history-row .hr-icon { font-size: 1.2rem; }
    .history-row .hr-name { flex: 1; color: var(--text-hi); }
    .history-row .hr-pts { color: var(--green-1); font-weight: 700; }
    .history-row .hr-time { color: var(--text-lo); font-size: 0.72rem; }

    /* ═══════════════════════════════════════════════════════
       ④ REWARDS SECTION
    ═══════════════════════════════════════════════════════ */
    .rewards-top { display: grid; grid-template-columns: 1fr 2fr; gap: 24px; margin-bottom: 24px; }

    /* Wallet Card */
    .wallet-card {
      padding: 28px;
      background: linear-gradient(135deg, rgba(0,80,30,0.8), rgba(0,40,15,0.8));
      border: 1px solid var(--border-hi);
      border-radius: var(--radius-lg);
      position: relative;
      overflow: hidden;
    }
    .wallet-card::before {
      content: '';
      position: absolute;
      top: -40px; right: -40px;
      width: 160px; height: 160px;
      background: radial-gradient(circle, rgba(0,229,100,0.15) 0%, transparent 70%);
    }
    .wallet-label { font-size: 0.78rem; color: var(--text-md); letter-spacing: 0.08em; text-transform: uppercase; margin-bottom: 8px; }
    .wallet-balance {
      font-family: 'Syne', sans-serif;
      font-size: 2.8rem; font-weight: 800;
      color: var(--green-1);
      margin-bottom: 4px;
    }
    .wallet-sub { font-size: 0.82rem; color: var(--text-lo); margin-bottom: 24px; }
    .wallet-meta {
      display: flex; gap: 20px;
      border-top: 1px solid rgba(255,255,255,0.07);
      padding-top: 16px;
    }
    .wallet-meta-item { font-size: 0.78rem; color: var(--text-md); }
    .wallet-meta-num { font-weight: 700; color: var(--text-hi); }

    /* Quick actions */
    .quick-actions { padding: 22px; }
    .qa-title { font-family: 'Syne', sans-serif; font-size: 1rem; font-weight: 700; margin-bottom: 16px; }
    .qa-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: 12px; }
    .qa-btn {
      display: flex; flex-direction: column; align-items: center; gap: 8px;
      padding: 16px 10px;
      background: var(--bg-glass);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      cursor: pointer;
      transition: var(--transition);
      color: var(--text-md);
      font-size: 0.78rem; text-align: center;
    }
    .qa-btn:hover { border-color: var(--border-hi); color: var(--green-1); background: rgba(0,229,100,0.06); transform: translateY(-3px); }
    .qa-btn i { font-size: 1.6rem; }

    /* Reward Cards */
    .reward-cards-title {
      font-family: 'Syne', sans-serif;
      font-size: 1.1rem; font-weight: 700;
      margin-bottom: 16px;
    }
    .reward-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 18px; }
    .reward-card {
      padding: 20px;
      border-radius: var(--radius-lg);
      border: 1px solid var(--border);
      position: relative; overflow: hidden;
      cursor: pointer;
      transition: var(--transition);
    }
    .reward-card:hover { transform: translateY(-4px); box-shadow: var(--shadow-glow); border-color: var(--border-hi); }
    .rc-brand { font-size: 0.72rem; color: var(--text-lo); text-transform: uppercase; letter-spacing: 0.06em; }
    .rc-name { font-family: 'Syne', sans-serif; font-size: 1rem; font-weight: 700; margin: 6px 0 10px; }
    .rc-val { font-size: 1.4rem; font-weight: 800; color: var(--warn); font-family: 'Syne', sans-serif; }
    .rc-cost { font-size: 0.78rem; color: var(--text-lo); margin-top: 4px; }
    .rc-bg {
      position: absolute;
      bottom: -10px; right: -10px;
      font-size: 4rem;
      opacity: 0.08;
    }

    /* ═══════════════════════════════════════════════════════
       ⑤ MAP SECTION
    ═══════════════════════════════════════════════════════ */
    .map-layout { display: grid; grid-template-columns: 1fr 280px; gap: 24px; height: calc(100vh - 180px); }

    .map-panel {
      border-radius: var(--radius-lg);
      overflow: hidden;
      border: 1px solid var(--border);
      position: relative;
    }

    /* Fake styled map */
    .fake-map {
      width: 100%; height: 100%;
      background:
        linear-gradient(rgba(6,20,8,0.7), rgba(6,20,8,0.7)),
        repeating-linear-gradient(0deg, transparent, transparent 39px, rgba(52,211,99,0.06) 40px),
        repeating-linear-gradient(90deg, transparent, transparent 39px, rgba(52,211,99,0.06) 40px);
      background-color: #0a1a0b;
      position: relative;
    }

    /* Road lines */
    .map-road {
      position: absolute;
      background: rgba(52,211,99,0.12);
      border-radius: 4px;
    }

    /* Markers */
    .map-marker {
      position: absolute;
      transform: translate(-50%,-100%);
      cursor: pointer;
    }
    .marker-pin {
      width: 36px; height: 36px;
      border-radius: 50% 50% 50% 0;
      transform: rotate(-45deg);
      display: flex; align-items: center; justify-content: center;
      border: 2px solid rgba(255,255,255,0.2);
      transition: var(--transition);
    }
    .marker-pin i {
      transform: rotate(45deg);
      font-size: 0.9rem;
    }
    .marker-pin.green { background: var(--green-3); box-shadow: 0 0 18px rgba(0,229,100,0.5); }
    .marker-pin.blue  { background: #2060b0; box-shadow: 0 0 18px rgba(32,96,176,0.5); }
    .marker-pin.warn  { background: #b07020; box-shadow: 0 0 18px rgba(176,112,32,0.5); }
    .map-marker:hover .marker-pin { transform: rotate(-45deg) scale(1.15); }

    .marker-tooltip {
      position: absolute;
      bottom: calc(100% + 8px);
      left: 50%; transform: translateX(-50%);
      background: rgba(10,20,11,0.95);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 12px;
      font-size: 0.75rem;
      white-space: nowrap;
      opacity: 0; pointer-events: none;
      transition: opacity 0.2s;
    }
    .map-marker:hover .marker-tooltip { opacity: 1; }

    /* Map sidebar */
    .map-sidebar { display: flex; flex-direction: column; gap: 14px; overflow-y: auto; }
    .map-center-card {
      padding: 16px;
      cursor: pointer;
      transition: var(--transition);
    }
    .map-center-card:hover { border-color: var(--border-hi); }
    .mcc-name { font-weight: 600; font-size: 0.88rem; margin-bottom: 4px; }
    .mcc-dist { font-size: 0.75rem; color: var(--text-lo); margin-bottom: 8px; }
    .mcc-tags { display: flex; gap: 6px; flex-wrap: wrap; }

    /* map search */
    .map-search {
      display: flex; gap: 10px; margin-bottom: 10px;
    }
    .map-search input {
      flex: 1; padding: 10px 14px;
      background: var(--bg-glass);
      border: 1px solid var(--border);
      border-radius: 10px;
      color: var(--text-hi);
      font-family: 'DM Sans', sans-serif;
      font-size: 0.85rem;
      outline: none;
      transition: border-color 0.2s;
    }
    .map-search input:focus { border-color: var(--border-hi); }

    /* ═══════════════════════════════════════════════════════
       ⑥ SMART DUSTBIN
    ═══════════════════════════════════════════════════════ */
    .dustbin-layout { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; align-items: start; }

    .dustbin-visual-card { padding: 32px; text-align: center; }
    .dustbin-3d {
      width: 180px; height: 240px;
      margin: 0 auto 24px;
      position: relative;
    }
    /* SVG dustbin drawn in CSS */
    .bin-body {
      width: 140px; height: 190px;
      background: linear-gradient(135deg, rgba(0,80,30,0.9), rgba(0,40,15,0.9));
      border: 2px solid var(--green-dim);
      border-radius: 8px 8px 20px 20px;
      position: absolute;
      left: 50%; transform: translateX(-50%);
      bottom: 0;
      overflow: hidden;
    }
    .bin-fill {
      position: absolute;
      bottom: 0; left: 0; right: 0;
      background: linear-gradient(180deg, rgba(0,229,100,0.15), rgba(0,100,40,0.6));
      transition: height 1s cubic-bezier(0.4,0,0.2,1);
      border-radius: 0 0 18px 18px;
    }
    .bin-lid {
      width: 160px; height: 22px;
      background: linear-gradient(135deg, rgba(0,100,40,0.9), rgba(0,60,20,0.9));
      border: 2px solid var(--green-dim);
      border-radius: 6px;
      position: absolute;
      top: 0; left: 50%; transform: translateX(-50%);
      transition: transform 0.5s ease;
      transform-origin: center bottom;
    }
    .bin-lid.open { transform: translateX(-50%) rotateX(-60deg); }

    .bin-handle {
      width: 50px; height: 16px;
      border: 2px solid var(--green-dim);
      border-bottom: none;
      border-radius: 20px 20px 0 0;
      position: absolute;
      top: -14px; left: 50%; transform: translateX(-50%);
    }
    .bin-level-lines {
      position: absolute; left: 0; right: 0;
      bottom: 0; top: 0;
      display: flex; flex-direction: column-reverse;
      justify-content: space-around;
      padding: 8px;
    }
    .bin-level-line { height: 1px; background: rgba(255,255,255,0.07); }

    .dustbin-status-badge {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 8px 18px;
      border-radius: 99px;
      font-weight: 600; font-size: 0.88rem;
      transition: var(--transition);
    }
    .dsb-connected   { background: rgba(0,229,100,0.12); border: 1px solid var(--green-1); color: var(--green-1); }
    .dsb-disconnected{ background: rgba(255,107,107,0.1); border: 1px solid var(--danger); color: var(--danger); }

    .status-dot {
      width: 8px; height: 8px; border-radius: 50%;
      animation: blink 1.5s ease infinite;
    }
    .status-dot.green { background: var(--green-1); }
    .status-dot.red   { background: var(--danger); }
    @keyframes blink { 0%,100%{opacity:1;} 50%{opacity:0.3;} }

    .dustbin-controls { padding: 28px; }
    .control-row {
      display: flex; align-items: center; justify-content: space-between;
      padding: 14px 0;
      border-bottom: 1px solid var(--border);
    }
    .cr-label { font-size: 0.85rem; color: var(--text-md); }
    .cr-val { font-family: 'Syne', sans-serif; font-size: 1rem; font-weight: 700; color: var(--text-hi); }

    .deposit-btn {
      width: 100%; margin-top: 24px;
      padding: 16px;
      background: linear-gradient(135deg, var(--green-1), var(--green-3));
      color: #020f03;
      font-family: 'DM Sans', sans-serif;
      font-size: 1rem; font-weight: 800;
      border: none; border-radius: 12px;
      cursor: pointer;
      box-shadow: 0 4px 24px rgba(0,229,100,0.3);
      transition: var(--transition);
    }
    .deposit-btn:hover { transform: translateY(-3px); box-shadow: 0 8px 32px rgba(0,229,100,0.5); }
    .deposit-btn:active { transform: scale(0.98); }

    /* deposit animation */
    .deposit-feedback {
      display: none;
      text-align: center;
      padding: 14px;
      margin-top: 14px;
      background: rgba(0,229,100,0.08);
      border-radius: 10px;
      border: 1px solid var(--border-hi);
      color: var(--green-1);
      font-weight: 600;
      animation: fadeUp 0.3s ease;
    }

    /* right column stats */
    .bin-stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-top: 20px; }
    .bin-stat { padding: 16px; }
    .bin-stat-num {
      font-family: 'Syne', sans-serif;
      font-size: 1.5rem; font-weight: 800;
      color: var(--green-1);
    }
    .bin-stat-lbl { font-size: 0.75rem; color: var(--text-lo); margin-top: 4px; }

    /* ═══════════════════════════════════════════════════════
       ⑦ LEADERBOARD
    ═══════════════════════════════════════════════════════ */
    .lb-layout { display: grid; grid-template-columns: 1fr 320px; gap: 24px; }

    /* Podium */
    .podium-row {
      display: flex;
      align-items: flex-end;
      justify-content: center;
      gap: 16px;
      padding: 28px 20px;
      height: 180px;
    }
    .podium-slot { display: flex; flex-direction: column; align-items: center; gap: 0; }
    .podium-avatar {
      width: 52px; height: 52px; border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.5rem;
      border: 2px solid var(--border);
      margin-bottom: 8px;
      position: relative;
    }
    .podium-avatar .rank-badge {
      position: absolute; bottom: -6px; left: 50%; transform: translateX(-50%);
      background: var(--bg-deep);
      padding: 1px 6px;
      border-radius: 99px;
      font-size: 0.7rem; font-weight: 800;
      border: 1px solid var(--border);
    }
    .podium-name { font-size: 0.78rem; font-weight: 600; text-align: center; margin-bottom: 6px; }
    .podium-block {
      width: 90px;
      background: linear-gradient(180deg, rgba(52,211,99,0.25), rgba(52,211,99,0.05));
      border: 1px solid var(--border);
      border-radius: 8px 8px 0 0;
      display: flex; align-items: center; justify-content: center;
      font-family: 'Syne', sans-serif;
      font-size: 0.72rem; font-weight: 700;
      color: var(--text-md);
    }
    .podium-slot.first .podium-avatar { width: 62px; height: 62px; font-size: 1.8rem; border-color: var(--warn); }
    .podium-slot.first .podium-block  { height: 90px; background: linear-gradient(180deg, rgba(255,209,102,0.2), rgba(255,209,102,0.03)); border-color: rgba(255,209,102,0.3); color: var(--warn); width: 100px; }
    .podium-slot.second .podium-block { height: 66px; }
    .podium-slot.third  .podium-block { height: 46px; }

    /* Table */
    .lb-table-wrap { padding: 20px; }
    .lb-row {
      display: flex; align-items: center; gap: 14px;
      padding: 12px 14px;
      border-radius: 10px;
      transition: var(--transition);
      margin-bottom: 6px;
    }
    .lb-row:hover { background: rgba(0,229,100,0.04); }
    .lb-row.me { background: rgba(0,229,100,0.07); border: 1px solid var(--border-hi); }
    .lb-rank { width: 28px; text-align: center; font-size: 0.82rem; font-weight: 700; color: var(--text-lo); }
    .lb-ava { width: 38px; height: 38px; border-radius: 50%; background: var(--bg-glass); display: flex; align-items: center; justify-content: center; font-size: 1.1rem; border: 1px solid var(--border); }
    .lb-name { flex: 1; font-size: 0.88rem; font-weight: 500; }
    .lb-city { font-size: 0.72rem; color: var(--text-lo); }
    .lb-pts { font-family: 'Syne', sans-serif; font-size: 0.92rem; font-weight: 800; color: var(--green-1); }
    .lb-badge-wrap { display: flex; gap: 4px; }

    /* Right sidebar */
    .lb-sidebar { display: flex; flex-direction: column; gap: 16px; }
    .lb-your-rank { padding: 20px; text-align: center; }
    .lyr-num {
      font-family: 'Syne', sans-serif;
      font-size: 3rem; font-weight: 800;
      color: var(--green-1); margin: 8px 0;
    }
    .lyr-lbl { font-size: 0.8rem; color: var(--text-lo); }
    .lyr-change { font-size: 0.82rem; color: var(--green-1); font-weight: 600; margin-top: 6px; }

    .lb-badges-card { padding: 18px; }
    .lb-b-title { font-size: 0.85rem; font-weight: 700; margin-bottom: 12px; color: var(--text-md); }
    .badge-row { display: flex; gap: 10px; flex-wrap: wrap; }
    .badge-pill {
      display: inline-flex; align-items: center; gap: 6px;
      padding: 6px 12px;
      border-radius: 99px;
      font-size: 0.75rem; font-weight: 600;
      cursor: default;
    }
    .bp-gold   { background: rgba(255,209,102,0.12); color: var(--warn); border: 1px solid rgba(255,209,102,0.25); }
    .bp-green  { background: rgba(0,229,100,0.1);    color: var(--green-1); border: 1px solid rgba(0,229,100,0.2); }
    .bp-silver { background: rgba(180,180,200,0.08); color: #aab;          border: 1px solid rgba(180,180,200,0.2); }

    /* ═══════════════════════════════════════════════════════
       ⑧ PROFILE SECTION
    ═══════════════════════════════════════════════════════ */
    .profile-layout { display: grid; grid-template-columns: 300px 1fr; gap: 24px; }

    .profile-card { padding: 28px; text-align: center; }
    .profile-avatar-wrap { position: relative; display: inline-block; margin-bottom: 16px; }
    .profile-avatar {
      width: 96px; height: 96px; border-radius: 50%;
      background: linear-gradient(135deg, var(--green-3), var(--green-dim));
      display: flex; align-items: center; justify-content: center;
      font-size: 2.8rem;
      border: 3px solid var(--green-1);
      box-shadow: 0 0 24px rgba(0,229,100,0.3);
    }
    .profile-level-ring {
      position: absolute; inset: -6px;
      border-radius: 50%;
      border: 2px dashed rgba(0,229,100,0.35);
      animation: spin 12s linear infinite;
    }
    .profile-name {
      font-family: 'Syne', sans-serif;
      font-size: 1.3rem; font-weight: 800;
      margin-bottom: 4px;
    }
    .profile-handle { color: var(--text-lo); font-size: 0.82rem; margin-bottom: 14px; }
    .profile-level-badge {
      display: inline-flex; align-items: center; gap: 6px;
      padding: 5px 14px;
      background: rgba(255,209,102,0.1);
      border: 1px solid rgba(255,209,102,0.25);
      border-radius: 99px;
      color: var(--warn);
      font-size: 0.8rem; font-weight: 700;
      margin-bottom: 20px;
    }

    .profile-stats { display: flex; justify-content: space-around; margin: 16px 0; }
    .ps-item { text-align: center; }
    .ps-num { font-family: 'Syne', sans-serif; font-size: 1.2rem; font-weight: 800; color: var(--text-hi); }
    .ps-lbl { font-size: 0.7rem; color: var(--text-lo); }

    .profile-actions { display: flex; flex-direction: column; gap: 10px; margin-top: 20px; }
    .profile-action-btn {
      display: flex; align-items: center; gap: 10px;
      padding: 11px 16px;
      background: var(--bg-glass);
      border: 1px solid var(--border);
      border-radius: 10px;
      color: var(--text-md);
      font-family: 'DM Sans', sans-serif;
      font-size: 0.85rem;
      cursor: pointer;
      transition: var(--transition);
    }
    .profile-action-btn:hover { border-color: var(--border-hi); color: var(--green-1); }

    /* Right column */
    .profile-right { display: flex; flex-direction: column; gap: 20px; }

    .achievements-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 12px; }
    .ach-card {
      padding: 16px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    .ach-card.locked { opacity: 0.4; filter: grayscale(0.8); }
    .ach-emoji { font-size: 2.2rem; margin-bottom: 8px; }
    .ach-name { font-size: 0.8rem; font-weight: 700; color: var(--text-hi); }
    .ach-desc { font-size: 0.7rem; color: var(--text-lo); margin-top: 3px; }
    .ach-lock { position: absolute; top: 8px; right: 8px; font-size: 0.8rem; color: var(--text-lo); }

    /* Recycling history */
    .recycle-timeline { padding: 22px; }
    .rt-item {
      display: flex; align-items: center; gap: 14px;
      padding: 12px 0;
      border-bottom: 1px solid var(--border);
    }
    .rt-date-col { width: 60px; text-align: center; }
    .rt-day { font-family: 'Syne', sans-serif; font-size: 1.2rem; font-weight: 800; color: var(--text-hi); }
    .rt-mon { font-size: 0.7rem; color: var(--text-lo); }
    .rt-bar { flex: 1; }
    .rt-name { font-size: 0.85rem; font-weight: 500; }
    .rt-kg { font-size: 0.75rem; color: var(--text-md); }
    .rt-pts { font-family: 'Syne', sans-serif; font-size: 0.9rem; font-weight: 800; color: var(--green-1); }

    /* ═══════════════════════════════════════════════════════
       ⑨ CONTACT SECTION
    ═══════════════════════════════════════════════════════ */
    .contact-layout { display: grid; grid-template-columns: 340px 1fr; gap: 28px; }

    .contact-info { display: flex; flex-direction: column; gap: 18px; }
    .contact-brand { padding: 26px; }
    .cb-title {
      font-family: 'Syne', sans-serif;
      font-size: 1.6rem; font-weight: 800;
      background: linear-gradient(90deg, var(--green-1), var(--accent));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      margin-bottom: 8px;
    }
    .cb-desc { font-size: 0.85rem; color: var(--text-md); line-height: 1.7; }

    .contact-detail-card { padding: 22px; }
    .cd-item {
      display: flex; align-items: flex-start; gap: 14px;
      padding: 14px 0;
      border-bottom: 1px solid var(--border);
    }
    .cd-item:last-child { border-bottom: none; }
    .cd-icon-wrap {
      width: 40px; height: 40px;
      background: rgba(0,229,100,0.1);
      border: 1px solid var(--border);
      border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      flex-shrink: 0;
      font-size: 1.1rem;
    }
    .cd-label { font-size: 0.72rem; color: var(--text-lo); text-transform: uppercase; letter-spacing: 0.06em; }
    .cd-val { font-size: 0.9rem; font-weight: 600; color: var(--text-hi); margin-top: 2px; }
    .cd-val a { color: var(--green-1); text-decoration: none; }
    .cd-val a:hover { text-decoration: underline; }

    /* Social */
    .social-row { display: flex; gap: 10px; margin-top: 8px; }
    .social-btn {
      width: 38px; height: 38px;
      background: var(--bg-glass);
      border: 1px solid var(--border);
      border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1rem;
      cursor: pointer;
      transition: var(--transition);
      color: var(--text-md);
    }
    .social-btn:hover { border-color: var(--border-hi); color: var(--green-1); }

    /* Google Form embed */
    .form-panel { padding: 24px; display: flex; flex-direction: column; height: 100%; }
    .form-panel-title {
      font-family: 'Syne', sans-serif;
      font-size: 1.1rem; font-weight: 700;
      margin-bottom: 16px;
    }
    .form-panel iframe {
      flex: 1;
      width: 100%;
      min-height: 500px;
      border: none;
      border-radius: 10px;
      background: white;
    }
    .form-note {
      margin-top: 12px;
      font-size: 0.75rem;
      color: var(--text-lo);
    }

    /* ═══════════════════════════════════════════════════════
       TOAST NOTIFICATION
    ═══════════════════════════════════════════════════════ */
    #toast {
      position: fixed;
      bottom: 28px; right: 28px;
      z-index: 9999;
      background: var(--bg-card);
      border: 1px solid var(--border-hi);
      border-radius: var(--radius-md);
      padding: 14px 20px;
      display: flex; align-items: center; gap: 12px;
      box-shadow: var(--shadow-glow);
      transform: translateY(100px);
      opacity: 0;
      transition: all 0.4s cubic-bezier(0.4,0,0.2,1);
      font-size: 0.88rem; font-weight: 500;
      pointer-events: none;
      max-width: 320px;
    }
    #toast.show { transform: translateY(0); opacity: 1; }
    #toast i { font-size: 1.2rem; color: var(--green-1); }

    /* ═══════════════════════════════════════════════════════
       MISC UTILITIES
    ═══════════════════════════════════════════════════════ */
    .flex-between { display: flex; align-items: center; justify-content: space-between; }
    .mb-4 { margin-bottom: 4px; }
    .mb-8 { margin-bottom: 8px; }
    .mb-16 { margin-bottom: 16px; }
    .mb-20 { margin-bottom: 20px; }

    /* Credits counter float */
    #credit-float {
      position: fixed;
      top: 80px; right: 20px;
      z-index: 200;
      background: var(--bg-card);
      border: 1px solid var(--border-hi);
      border-radius: var(--radius-md);
      padding: 10px 16px;
      font-size: 0.82rem;
      display: flex; align-items: center; gap: 8px;
      box-shadow: var(--shadow-glow);
      backdrop-filter: blur(16px);
      transition: var(--transition);
    }
    #credit-float:hover { border-color: var(--green-1); }
    #credit-float .cf-num {
      font-family: 'Syne', sans-serif;
      font-size: 1rem; font-weight: 800;
      color: var(--green-1);
    }
  </style>
</head>
<body>

<!-- ═══════════════════════════════════════════════════════════
     TOAST
═══════════════════════════════════════════════════════════ -->
<div id="toast"><i class="ph ph-check-circle"></i><span id="toast-msg">Action completed</span></div>

<!-- ═══════════════════════════════════════════════════════════
     CREDIT FLOAT
═══════════════════════════════════════════════════════════ -->
<div id="credit-float">
  <i class="ph ph-leaf" style="color:var(--green-1)"></i>
  <span>Credits:</span>
  <span class="cf-num" id="global-credits">1,240</span>
</div>

<!-- ═══════════════════════════════════════════════════════════
     MAIN APP
═══════════════════════════════════════════════════════════ -->
<div id="app">

  <!-- ─────── NAVBAR ─────── -->
  <nav id="navbar">
    <div class="logo">
      <div class="logo-icon">♻️</div>
      <span>EcoTrack</span>
    </div>

    <button class="nav-btn active" onclick="showSection('home', this)">
      <i class="ph ph-house"></i> Home
    </button>
    <button class="nav-btn" onclick="showSection('dashboard', this)">
      <i class="ph ph-chart-bar"></i> Dashboard
    </button>
    <button class="nav-btn" onclick="showSection('scan', this)">
      <i class="ph ph-scan"></i> Scan Plastic
    </button>
    <button class="nav-btn" onclick="showSection('rewards', this)">
      <i class="ph ph-gift"></i> Rewards <span class="nav-badge">3</span>
    </button>
    <button class="nav-btn" onclick="showSection('map', this)">
      <i class="ph ph-map-pin"></i> Map
    </button>
    <button class="nav-btn" onclick="showSection('dustbin', this)">
      <i class="ph ph-trash"></i> Smart Dustbin
    </button>
    <button class="nav-btn" onclick="showSection('leaderboard', this)">
      <i class="ph ph-trophy"></i> Leaderboard
    </button>
    <button class="nav-btn" onclick="showSection('profile', this)">
      <i class="ph ph-user-circle"></i> Profile
    </button>
    <button class="nav-btn" onclick="showSection('contact', this)">
      <i class="ph ph-envelope"></i> Contact
    </button>
  </nav>

  <!-- ═══════════════════════════════════════════════════════
       ① HOME
  ═══════════════════════════════════════════════════════ -->
  <section id="sec-home" class="section active">
    <div class="home-hero">
      <!-- Left content -->
      <div>
        <div class="home-tagline">
          <i class="ph ph-sparkle"></i>
          India's #1 Smart Plastic Tracker
        </div>
        <h1 class="home-h1">
          Turn Plastic Waste<br>into <span class="highlight">Smart Rewards</span>
        </h1>
        <p class="home-desc">
          EcoTrack empowers citizens to scan, track, and recycle plastic waste using AI-powered detection.
          Earn Plastic Credits, unlock rewards, and compete on the leaderboard — all while saving the planet. 🌍
        </p>
        <div class="home-cta">
          <button class="btn-primary" onclick="showSection('scan', document.querySelectorAll('.nav-btn')[2])">
            <i class="ph ph-scan"></i> Start Scanning
          </button>
          <button class="btn-ghost" onclick="showSection('dashboard', document.querySelectorAll('.nav-btn')[1])">
            <i class="ph ph-chart-bar"></i> View Dashboard
          </button>
        </div>
        <div class="home-stats">
          <div>
            <div class="home-stat-num" id="stat-recycled">0</div>
            <div class="home-stat-lbl">KG Plastic Recycled</div>
          </div>
          <div>
            <div class="home-stat-num" id="stat-users">0</div>
            <div class="home-stat-lbl">Active EcoTrackers</div>
          </div>
          <div>
            <div class="home-stat-num" id="stat-credits">0</div>
            <div class="home-stat-lbl">Credits Distributed</div>
          </div>
        </div>
      </div>

      <!-- Right visual -->
      <div class="home-visual">
        <div class="home-globe">
          <div class="globe-ring"></div>
          <div class="globe-ring"></div>
          <div class="globe-ring"></div>
          <div class="globe-center">🌿</div>
        </div>

        <div class="floating-card fc-1 card">
          <div class="fc-icon">♻️</div>
          <div class="fc-val">+50 pts</div>
          <div class="fc-lbl">Bottle scanned!</div>
        </div>

        <div class="floating-card fc-2 card">
          <div class="fc-icon">🏆</div>
          <div class="fc-val">Rank #3</div>
          <div class="fc-lbl">Jaipur City</div>
        </div>

        <div class="floating-card fc-3 card">
          <div class="fc-icon">🌱</div>
          <div class="fc-val">2.4 kg</div>
          <div class="fc-lbl">Recycled today</div>
        </div>
      </div>
    </div>

    <!-- Eco ticker -->
    <div class="eco-ticker" style="margin-top: 30px;">
      <i class="ph ph-leaf"></i>
      <div class="ticker-track" id="ticker">
        <span>🌍 Every bottle counts — recycle today!</span>
        <span>♻️ Plastic credits never expire — keep earning</span>
        <span>🏆 Jaipur ranked #2 in eco-cities this week</span>
        <span>💚 1 PET bottle = 50 Plastic Credits</span>
        <span>🌱 Join 12,000+ EcoTrackers across Rajasthan</span>
        <span>🚯 Say NO to single-use plastics</span>
        <span>🌍 Every bottle counts — recycle today!</span>
        <span>♻️ Plastic credits never expire — keep earning</span>
        <span>🏆 Jaipur ranked #2 in eco-cities this week</span>
        <span>💚 1 PET bottle = 50 Plastic Credits</span>
        <span>🌱 Join 12,000+ EcoTrackers across Rajasthan</span>
        <span>🚯 Say NO to single-use plastics</span>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════════════════════════════════════
       ② DASHBOARD
  ═══════════════════════════════════════════════════════ -->
  <section id="sec-dashboard" class="section">
    <div class="sec-title">Dashboard</div>
    <div class="sec-sub">Your plastic footprint & eco performance at a glance</div>

    <!-- KPI Row -->
    <div class="dash-kpi-grid">
      <div class="card kpi-card">
        <div class="kpi-icon"><i class="ph ph-star"></i></div>
        <div class="kpi-val" id="kpi-score">847</div>
        <div class="kpi-lbl">Eco Score</div>
        <div class="kpi-delta up"><i class="ph ph-trend-up"></i> +12 this week</div>
      </div>
      <div class="card kpi-card">
        <div class="kpi-icon"><i class="ph ph-coins"></i></div>
        <div class="kpi-val" id="kpi-credits">1,240</div>
        <div class="kpi-lbl">Plastic Credits</div>
        <div class="kpi-delta up"><i class="ph ph-trend-up"></i> +50 today</div>
      </div>
      <div class="card kpi-card">
        <div class="kpi-icon"><i class="ph ph-recycle"></i></div>
        <div class="kpi-val">14.6</div>
        <div class="kpi-lbl">KG Recycled Total</div>
        <div class="kpi-delta up"><i class="ph ph-trend-up"></i> +0.4 kg today</div>
      </div>
      <div class="card kpi-card">
        <div class="kpi-icon"><i class="ph ph-footprints"></i></div>
        <div class="kpi-val">0.3</div>
        <div class="kpi-lbl">Daily Plastic Footprint (kg)</div>
        <div class="kpi-delta dn"><i class="ph ph-trend-down"></i> -0.1 vs yesterday</div>
      </div>
    </div>

    <!-- Charts Row -->
    <div class="dash-charts">
      <!-- Weekly Bar Chart -->
      <div class="card chart-panel">
        <div class="flex-between mb-16">
          <div class="chart-title">Weekly Recycling Activity</div>
          <span class="badge badge-green"><i class="ph ph-check-circle"></i> This Week</span>
        </div>
        <div class="bar-chart" id="bar-chart">
          <!-- filled by JS -->
        </div>
      </div>

      <!-- Material Breakdown Ring -->
      <div class="card chart-panel">
        <div class="chart-title">Material Breakdown</div>
        <div class="ring-chart">
          <div class="ring-svg" style="position:relative;width:120px;height:120px;">
            <svg width="120" height="120" viewBox="0 0 120 120">
              <circle cx="60" cy="60" r="50" fill="none" stroke="rgba(255,255,255,0.05)" stroke-width="14"/>
              <!-- PET 55% -->
              <circle cx="60" cy="60" r="50" fill="none" stroke="var(--green-1)" stroke-width="14"
                stroke-dasharray="173 141" stroke-dashoffset="0" stroke-linecap="round" transform="rotate(-90 60 60)"/>
              <!-- HDPE 25% -->
              <circle cx="60" cy="60" r="50" fill="none" stroke="var(--accent)" stroke-width="14"
                stroke-dasharray="78 236" stroke-dashoffset="-173" stroke-linecap="round" transform="rotate(-90 60 60)"/>
              <!-- PP 12% -->
              <circle cx="60" cy="60" r="50" fill="none" stroke="var(--warn)" stroke-width="14"
                stroke-dasharray="38 276" stroke-dashoffset="-251" stroke-linecap="round" transform="rotate(-90 60 60)"/>
              <!-- Other 8% -->
              <circle cx="60" cy="60" r="50" fill="none" stroke="var(--danger)" stroke-width="14"
                stroke-dasharray="25 289" stroke-dashoffset="-289" stroke-linecap="round" transform="rotate(-90 60 60)"/>
            </svg>
            <div class="ring-center-text">
              <div class="ring-big-num">92</div>
              <div class="ring-sub">Items</div>
            </div>
          </div>
          <div class="ring-legend" style="padding:0 8px;">
            <div class="legend-item"><div style="display:flex;align-items:center;"><div class="legend-dot" style="background:var(--green-1)"></div>PET Bottles</div><strong>55%</strong></div>
            <div class="legend-item"><div style="display:flex;align-items:center;"><div class="legend-dot" style="background:var(--accent)"></div>HDPE Jugs</div><strong>25%</strong></div>
            <div class="legend-item"><div style="display:flex;align-items:center;"><div class="legend-dot" style="background:var(--warn)"></div>Polypropylene</div><strong>12%</strong></div>
            <div class="legend-item"><div style="display:flex;align-items:center;"><div class="legend-dot" style="background:var(--danger)"></div>Other</div><strong>8%</strong></div>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom Row -->
    <div class="grid-2">
      <!-- Eco Score detail -->
      <div class="card eco-score-big">
        <div>
          <div class="eco-score-num" id="eco-score-display">847</div>
          <div class="eco-score-lbl">Eco Score</div>
          <div class="mt-2" style="margin-top:10px;">
            <span class="badge badge-green">🌟 Silver EcoHero</span>
          </div>
        </div>
        <div class="eco-score-progress">
          <div class="flex-between mb-8" style="font-size:0.78rem;color:var(--text-lo);">
            <span>Progress to Gold</span><span>847 / 1000</span>
          </div>
          <div class="progress-wrap mb-16">
            <div class="progress-fill" style="width:84.7%"></div>
          </div>
          <p style="font-size:0.8rem;color:var(--text-md);line-height:1.6;">
            Recycle <strong style="color:var(--green-1)">153 more credits worth</strong> of plastic to reach 🥇 Gold EcoHero status and unlock exclusive rewards!
          </p>
        </div>
      </div>

      <!-- Recent Activity -->
      <div class="card activity-feed">
        <div class="chart-title">Recent Activity</div>
        <div class="feed-item">
          <div class="feed-icon-wrap"><i class="ph ph-recycle" style="color:var(--green-1)"></i></div>
          <div class="feed-text">
            <div class="feed-title">PET Bottle Scanned</div>
            <div class="feed-time">Today, 10:32 AM</div>
          </div>
          <div class="feed-pts">+50 pts</div>
        </div>
        <div class="feed-item">
          <div class="feed-icon-wrap"><i class="ph ph-trash" style="color:var(--green-2)"></i></div>
          <div class="feed-text">
            <div class="feed-title">Smart Dustbin Deposit</div>
            <div class="feed-time">Today, 09:15 AM</div>
          </div>
          <div class="feed-pts">+30 pts</div>
        </div>
        <div class="feed-item">
          <div class="feed-icon-wrap"><i class="ph ph-trophy" style="color:var(--warn)"></i></div>
          <div class="feed-text">
            <div class="feed-title">Reached Rank #3 in Jaipur</div>
            <div class="feed-time">Yesterday, 07:00 PM</div>
          </div>
          <div class="feed-pts">🏆</div>
        </div>
        <div class="feed-item">
          <div class="feed-icon-wrap"><i class="ph ph-gift" style="color:var(--accent)"></i></div>
          <div class="feed-text">
            <div class="feed-title">Redeemed ₹50 Coupon</div>
            <div class="feed-time">Yesterday, 03:20 PM</div>
          </div>
          <div class="feed-pts" style="color:var(--danger)">-200 pts</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════════════════════════════════════
       ③ SCAN PLASTIC
  ═══════════════════════════════════════════════════════ -->
  <section id="sec-scan" class="section">
    <div class="sec-title">Scan Plastic</div>
    <div class="sec-sub">Point your camera at any plastic item — our AI will detect and classify it instantly</div>

    <div class="scan-grid">
      <!-- Camera Panel -->
      <div class="card camera-panel">
        <div class="camera-frame" id="camera-frame">
          <div class="camera-placeholder" id="camera-placeholder">
            <i class="ph ph-camera-slash"></i>
            <p>Camera inactive<br><span style="font-size:0.75rem;color:var(--text-lo)">Click "Open Camera" to begin</span></p>
          </div>
          <video id="camera-video" autoplay playsinline style="display:none;"></video>
          <div class="scan-overlay" id="scan-overlay">
            <div class="scan-line"></div>
            <div class="scan-corners"></div>
          </div>
        </div>

        <div style="display:flex;gap:12px;justify-content:center;flex-wrap:wrap;">
          <button class="btn-primary" id="open-camera-btn" onclick="openCamera()">
            <i class="ph ph-camera"></i> Open Camera
          </button>
          <button class="btn-ghost" id="scan-btn" onclick="simulateScan()" style="display:none;">
            <i class="ph ph-scan"></i> Scan Item
          </button>
          <button class="btn-ghost" id="close-camera-btn" onclick="closeCamera()" style="display:none;">
            <i class="ph ph-x"></i> Close
          </button>
        </div>

        <p style="font-size:0.75rem;color:var(--text-lo);margin-top:14px;text-align:center;">
          🔒 Camera access is only used for scanning. No data is stored.
        </p>

        <!-- Scan History -->
        <div class="scan-history">
          <div class="scan-history-title">Recent Scans</div>
          <div class="history-row">
            <span class="hr-icon">🍶</span>
            <span class="hr-name">PET Water Bottle</span>
            <span class="hr-time">2 hrs ago</span>
            <span class="hr-pts">+50 pts</span>
          </div>
          <div class="history-row">
            <span class="hr-icon">🥛</span>
            <span class="hr-name">HDPE Milk Jug</span>
            <span class="hr-time">Yesterday</span>
            <span class="hr-pts">+40 pts</span>
          </div>
          <div class="history-row">
            <span class="hr-icon">🧴</span>
            <span class="hr-name">LDPE Shampoo Bottle</span>
            <span class="hr-time">2 days ago</span>
            <span class="hr-pts">+35 pts</span>
          </div>
        </div>
      </div>

      <!-- AI Result Panel -->
      <div>
        <div class="card ai-result-panel">
          <div class="chart-title">AI Detection Result</div>

          <div class="ai-result-empty" id="ai-empty">
            <i class="ph ph-robot"></i>
            <p style="font-size:0.88rem;">Waiting for scan…<br><span style="font-size:0.75rem;color:var(--text-lo)">Open camera and scan a plastic item to see results</span></p>
          </div>

          <div class="ai-detected" id="ai-result">
            <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:16px;">
              <div class="ai-type-chip" id="ai-type-chip">
                <i class="ph ph-check-circle"></i>
                <span id="ai-plastic-type">PET Bottle</span>
              </div>
              <span class="badge badge-green" id="ai-confidence">Conf: 94%</span>
            </div>

            <div class="ai-info-row">
              <span>Plastic Code</span>
              <span id="ai-code">#1 – PET (Polyethylene Terephthalate)</span>
            </div>
            <div class="ai-info-row">
              <span>Recyclable</span>
              <span style="color:var(--green-1)">✅ Yes — Highly Recyclable</span>
            </div>
            <div class="ai-info-row">
              <span>Credits Earned</span>
              <span id="ai-credits">+50 Plastic Credits</span>
            </div>
            <div class="ai-info-row">
              <span>Decomposition Time</span>
              <span id="ai-decomp">450 years</span>
            </div>
            <div class="ai-info-row">
              <span>CO₂ Saved</span>
              <span style="color:var(--green-1)" id="ai-co2">~0.08 kg CO₂</span>
            </div>

            <div class="scan-tip" id="ai-tip">
              💡 <strong>Tip:</strong> Rinse this bottle before recycling to prevent contamination and maximize recycling efficiency.
            </div>

            <button class="btn-primary" onclick="confirmScan()" style="width:100%;margin-top:16px;justify-content:center;">
              <i class="ph ph-check"></i> Confirm & Earn Credits
            </button>
          </div>
        </div>

        <!-- Plastic Credit Economy Info -->
        <div class="card" style="padding:22px;margin-top:18px;">
          <div class="chart-title">♻️ Plastic Credit Economy</div>
          <p style="font-size:0.83rem;color:var(--text-md);line-height:1.7;margin-bottom:16px;">
            Every piece of plastic you recycle through EcoTrack generates <strong style="color:var(--green-1)">Plastic Credits (PC)</strong> — our digital eco-currency.
            Credits can be redeemed for mobile recharges, coupons, and exclusive rewards.
          </p>
          <div class="grid-2" style="gap:12px;">
            <div style="background:var(--bg-glass);border:1px solid var(--border);border-radius:10px;padding:14px;text-align:center;">
              <div style="font-family:'Syne',sans-serif;font-size:1.3rem;font-weight:800;color:var(--green-1)">50 PC</div>
              <div style="font-size:0.75rem;color:var(--text-lo);margin-top:4px;">PET Bottle (500ml)</div>
            </div>
            <div style="background:var(--bg-glass);border:1px solid var(--border);border-radius:10px;padding:14px;text-align:center;">
              <div style="font-family:'Syne',sans-serif;font-size:1.3rem;font-weight:800;color:var(--accent)">200 PC</div>
              <div style="font-size:0.75rem;color:var(--text-lo);margin-top:4px;">≈ ₹10 reward value</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════════════════════════════════════
       ④ REWARDS
  ═══════════════════════════════════════════════════════ -->
  <section id="sec-rewards" class="section">
    <div class="sec-title">Rewards</div>
    <div class="sec-sub">Redeem your Plastic Credits for real-world rewards</div>

    <div class="rewards-top">
      <!-- Wallet -->
      <div class="wallet-card">
        <div class="wallet-label">💳 Plastic Credit Wallet</div>
        <div class="wallet-balance" id="wallet-balance">1,240</div>
        <div class="wallet-sub">Plastic Credits available</div>
        <div class="wallet-meta">
          <div class="wallet-meta-item"><div class="wallet-meta-num">₹62</div>Approx. Value</div>
          <div class="wallet-meta-item"><div class="wallet-meta-num">14.6 kg</div>Total Recycled</div>
          <div class="wallet-meta-item"><div class="wallet-meta-num">92</div>Items Scanned</div>
        </div>
      </div>

      <!-- Quick Actions -->
      <div class="card quick-actions">
        <div class="qa-title">Quick Actions</div>
        <div class="qa-grid">
          <div class="qa-btn" onclick="showToast('Recharge feature opens your operator page!')">
            <i class="ph ph-phone"></i>
            Mobile Recharge
          </div>
          <div class="qa-btn" onclick="showToast('Transferring credits…')">
            <i class="ph ph-arrows-left-right"></i>
            Transfer Credits
          </div>
          <div class="qa-btn" onclick="showToast('Transaction history loaded')">
            <i class="ph ph-clock-counter-clockwise"></i>
            History
          </div>
          <div class="qa-btn" onclick="showToast('Share your eco journey!')">
            <i class="ph ph-share-network"></i>
            Share & Earn
          </div>
        </div>
      </div>
    </div>

    <!-- Reward Cards -->
    <div class="reward-cards-title">🎁 Available Rewards</div>
    <div class="reward-grid" id="reward-grid">
      <!-- filled by JS -->
    </div>
  </section>

  <!-- ═══════════════════════════════════════════════════════
       ⑤ MAP
  ═══════════════════════════════════════════════════════ -->
  <section id="sec-map" class="section" style="padding-bottom:0;">
    <div class="sec-title">Recycling Centers Map</div>
    <div class="sec-sub">Find the nearest plastic recycling drop-off points in Jaipur</div>

    <div class="map-layout">
      <!-- Map -->
      <div class="map-panel">
        <div class="fake-map" id="fake-map">
          <!-- Roads -->
          <div class="map-road" style="width:60%;height:5px;top:38%;left:10%;transform:rotate(3deg);"></div>
          <div class="map-road" style="width:4px;height:55%;top:20%;left:42%;"></div>
          <div class="map-road" style="width:45%;height:5px;top:62%;left:30%;transform:rotate(-2deg);"></div>
          <div class="map-road" style="width:4px;height:40%;top:10%;left:68%;"></div>
          <div class="map-road" style="width:35%;height:4px;top:28%;left:5%;transform:rotate(8deg);"></div>

          <!-- City label -->
          <div style="position:absolute;top:8px;left:50%;transform:translateX(-50%);background:rgba(0,0,0,0.6);border:1px solid var(--border);border-radius:6px;padding:4px 12px;font-size:0.75rem;color:var(--text-md);">📍 Jaipur, Rajasthan</div>

          <!-- Markers -->
          <div class="map-marker" style="top:35%;left:40%;" onclick="selectCenter(0)">
            <div class="marker-tooltip">VGU Recycling Hub</div>
            <div class="marker-pin green"><i class="ph ph-recycle" style="color:#fff;transform:rotate(45deg);font-size:0.85rem;"></i></div>
          </div>
          <div class="map-marker" style="top:55%;left:65%;" onclick="selectCenter(1)">
            <div class="marker-tooltip">Mansarovar Drop-off</div>
            <div class="marker-pin green"><i class="ph ph-recycle" style="color:#fff;transform:rotate(45deg);font-size:0.85rem;"></i></div>
          </div>
          <div class="map-marker" style="top:25%;left:70%;" onclick="selectCenter(2)">
            <div class="marker-tooltip">C-Scheme MRF</div>
            <div class="marker-pin blue"><i class="ph ph-factory" style="color:#fff;transform:rotate(45deg);font-size:0.85rem;"></i></div>
          </div>
          <div class="map-marker" style="top:65%;left:25%;" onclick="selectCenter(3)">
            <div class="marker-tooltip">Vaishali Nagar Center</div>
            <div class="marker-pin green"><i class="ph ph-recycle" style="color:#fff;transform:rotate(45deg);font-size:0.85rem;"></i></div>
          </div>
          <div class="map-marker" style="top:45%;left:15%;" onclick="selectCenter(4)">
            <div class="marker-tooltip">Sanganer MRF Plant</div>
            <div class="marker-pin warn"><i class="ph ph-factory" style="color:#fff;transform:rotate(45deg);font-size:0.85rem;"></i></div>
          </div>

          <!-- Legend -->
          <div style="position:absolute;bottom:12px;left:12px;background:rgba(6,13,7,0.88);border:1px solid var(--border);border-radius:8px;padding:10px 14px;font-size:0.72rem;display:flex;gap:14px;">
            <span><span style="display:inline-block;width:10px;height:10px;background:var(--green-3);border-radius:50%;margin-right:5px;"></span>Drop-off</span>
            <span><span style="display:inline-block;width:10px;height:10px;background:#2060b0;border-radius:50%;margin-right:5px;"></span>MRF Plant</span>
            <span><span style="display:inline-block;width:10px;height:10px;background:#b07020;border-radius:50%;margin-right:5px;"></span>Collection</span>
          </div>
        </div>
      </div>

      <!-- Sidebar -->
      <div class="map-sidebar">
        <div class="map-search">
          <input type="text" placeholder="🔍 Search centers…" />
        </div>

        <div id="map-center-list">
          <!-- Filled by JS -->
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════════════════════════════════════
       ⑥ SMART DUSTBIN
  ═══════════════════════════════════════════════════════ -->
  <section id="sec-dustbin" class="section">
    <div class="sec-title">Smart Dustbin</div>
    <div class="sec-sub">IoT-connected smart bins that auto-detect and credit plastic deposits</div>

    <div class="dustbin-layout">
      <!-- Left: Visual + Controls -->
      <div>
        <div class="card dustbin-visual-card">
          <!-- 3D Dustbin -->
          <div class="dustbin-3d">
            <div class="bin-lid" id="bin-lid">
              <div class="bin-handle"></div>
            </div>
            <div class="bin-body">
              <div class="bin-level-lines">
                <div class="bin-level-line"></div>
                <div class="bin-level-line"></div>
                <div class="bin-level-line"></div>
                <div class="bin-level-line"></div>
              </div>
              <div class="bin-fill" id="bin-fill" style="height:30%;"></div>
            </div>
          </div>

          <div class="dustbin-status-badge dsb-connected" id="bin-status-badge">
            <div class="status-dot green" id="bin-status-dot"></div>
            <span id="bin-status-text">Connected — BIN-JK-042</span>
          </div>

          <p style="font-size:0.78rem;color:var(--text-lo);margin-top:10px;">
            Last sync: 3 minutes ago
          </p>
        </div>

        <div class="card dustbin-controls" style="margin-top:18px;">
          <div class="chart-title">Bin Controls</div>

          <div class="control-row">
            <span class="cr-label">Current Fill Level</span>
            <span class="cr-val" id="bin-fill-pct">30%</span>
          </div>
          <div class="control-row">
            <span class="cr-label">Items Deposited Today</span>
            <span class="cr-val" id="bin-items-today">7</span>
          </div>
          <div class="control-row">
            <span class="cr-label">Credits Earned Today</span>
            <span class="cr-val" style="color:var(--green-1)" id="bin-cred-today">210 PC</span>
          </div>
          <div class="control-row">
            <span class="cr-label">Bin Location</span>
            <span class="cr-val">VGU Campus, Jaipur</span>
          </div>

          <button class="deposit-btn" onclick="simulateDeposit()">
            <i class="ph ph-arrow-fat-down"></i> Simulate Deposit
          </button>

          <div class="deposit-feedback" id="deposit-feedback">
            🎉 +30 Plastic Credits earned! Bin fill: <span id="fb-fill">—</span>
          </div>
        </div>
      </div>

      <!-- Right: Stats & Info -->
      <div>
        <div class="card" style="padding:22px;">
          <div class="chart-title">Bin Performance</div>
          <div class="bin-stats-grid">
            <div class="card bin-stat">
              <div class="bin-stat-num" id="bs-total">37</div>
              <div class="bin-stat-lbl">Total Deposits</div>
            </div>
            <div class="card bin-stat">
              <div class="bin-stat-num" id="bs-cred">1,110</div>
              <div class="bin-stat-lbl">Credits from Bin</div>
            </div>
            <div class="card bin-stat">
              <div class="bin-stat-num">4.2</div>
              <div class="bin-stat-lbl">KG via Smart Bin</div>
            </div>
            <div class="card bin-stat">
              <div class="bin-stat-num">98%</div>
              <div class="bin-stat-lbl">Uptime</div>
            </div>
          </div>
        </div>

        <!-- Weekly bin usage -->
        <div class="card" style="padding:22px;margin-top:18px;">
          <div class="chart-title">Weekly Deposits</div>
          <div class="bar-chart" id="bin-bar-chart" style="height:120px;"></div>
        </div>

        <!-- How it works -->
        <div class="card" style="padding:22px;margin-top:18px;">
          <div class="chart-title">🤖 How Smart Dustbin Works</div>
          <div style="display:flex;flex-direction:column;gap:12px;margin-top:8px;">
            <div style="display:flex;align-items:center;gap:12px;font-size:0.83rem;color:var(--text-md);">
              <div style="width:28px;height:28px;background:rgba(0,229,100,0.1);border:1px solid var(--border);border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:0.75rem;font-weight:800;color:var(--green-1)">1</div>
              Drop plastic waste into the IoT-enabled bin
            </div>
            <div style="display:flex;align-items:center;gap:12px;font-size:0.83rem;color:var(--text-md);">
              <div style="width:28px;height:28px;background:rgba(0,229,100,0.1);border:1px solid var(--border);border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:0.75rem;font-weight:800;color:var(--green-1)">2</div>
              Ultrasonic sensors detect item type & weight
            </div>
            <div style="display:flex;align-items:center;gap:12px;font-size:0.83rem;color:var(--text-md);">
              <div style="width:28px;height:28px;background:rgba(0,229,100,0.1);border:1px solid var(--border);border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:0.75rem;font-weight:800;color:var(--green-1)">3</div>
              RFID / QR links deposit to your EcoTrack profile
            </div>
            <div style="display:flex;align-items:center;gap:12px;font-size:0.83rem;color:var(--text-md);">
              <div style="width:28px;height:28px;background:rgba(0,229,100,0.1);border:1px solid var(--border);border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:0.75rem;font-weight:800;color:var(--green-1)">4</div>
              Plastic Credits credited instantly to your wallet
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════════════════════════════════════
       ⑦ LEADERBOARD
  ═══════════════════════════════════════════════════════ -->
  <section id="sec-leaderboard" class="section">
    <div class="sec-title">Leaderboard</div>
    <div class="sec-sub">Top EcoTrackers in Jaipur — who's saving the planet fastest?</div>

    <div class="lb-layout">
      <!-- Main Table -->
      <div>
        <!-- Podium -->
        <div class="card" style="margin-bottom:18px;">
          <div class="podium-row">
            <div class="podium-slot second">
              <div class="podium-avatar" style="background:linear-gradient(135deg,rgba(180,180,200,0.2),rgba(180,180,200,0.05));">🧑
                <div class="rank-badge" style="color:#aab;">2</div>
              </div>
              <div class="podium-name" style="color:var(--text-md);">Riya Sharma</div>
              <div class="podium-block">3,810</div>
            </div>
            <div class="podium-slot first">
              <div class="podium-avatar" style="background:linear-gradient(135deg,rgba(255,209,102,0.25),rgba(255,209,102,0.05));">👩
                <div class="rank-badge" style="color:var(--warn);">1</div>
              </div>
              <div class="podium-name" style="color:var(--warn);">Priya Verma</div>
              <div class="podium-block">4,920</div>
            </div>
            <div class="podium-slot third">
              <div class="podium-avatar" style="background:linear-gradient(135deg,rgba(200,130,50,0.2),rgba(200,130,50,0.05));">👦
                <div class="rank-badge" style="color:#c47a3a;">3</div>
              </div>
              <div class="podium-name" style="color:var(--text-md);">Arjun Mehta</div>
              <div class="podium-block">3,540</div>
            </div>
          </div>
        </div>

        <!-- Table -->
        <div class="card lb-table-wrap">
          <div id="lb-rows"><!-- filled by JS --></div>
        </div>
      </div>

      <!-- Sidebar -->
      <div class="lb-sidebar">
        <div class="card lb-your-rank">
          <div style="font-size:0.8rem;color:var(--text-lo);">Your Current Rank</div>
          <div class="lyr-num">#8</div>
          <div class="lyr-lbl">out of 1,240 in Jaipur</div>
          <div class="lyr-change">↑ +3 since last week 🚀</div>
          <div style="margin-top:14px;">
            <div class="progress-wrap">
              <div class="progress-fill" style="width:62%"></div>
            </div>
            <div style="font-size:0.72rem;color:var(--text-lo);margin-top:6px;">380 pts to reach #5</div>
          </div>
        </div>

        <div class="card lb-badges-card">
          <div class="lb-b-title">🏅 Your Badges</div>
          <div class="badge-row">
            <span class="badge-pill bp-gold">🏆 Top 10</span>
            <span class="badge-pill bp-green">♻️ 100+ Scans</span>
            <span class="badge-pill bp-silver">⭐ Silver Hero</span>
            <span class="badge-pill bp-green">🌱 7-Day Streak</span>
            <span class="badge-pill bp-gold">🔥 Hot Streak</span>
          </div>
        </div>

        <div class="card" style="padding:18px;">
          <div class="lb-b-title">🌍 City Rankings</div>
          <div style="display:flex;flex-direction:column;gap:10px;margin-top:6px;">
            <div style="display:flex;align-items:center;justify-content:space-between;font-size:0.82rem;">
              <span>🥇 Bengaluru</span><span style="color:var(--green-1);font-weight:700;">92,400 PC</span>
            </div>
            <div style="display:flex;align-items:center;justify-content:space-between;font-size:0.82rem;">
              <span>🥈 Jaipur</span><span style="color:var(--green-1);font-weight:700;">74,100 PC</span>
            </div>
            <div style="display:flex;align-items:center;justify-content:space-between;font-size:0.82rem;">
              <span>🥉 Pune</span><span style="color:var(--green-2);font-weight:700;">68,500 PC</span>
            </div>
            <div style="display:flex;align-items:center;justify-content:space-between;font-size:0.82rem;">
              <span>4. Ahmedabad</span><span style="color:var(--text-md);">51,200 PC</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════════════════════════════════════
       ⑧ PROFILE
  ═══════════════════════════════════════════════════════ -->
  <section id="sec-profile" class="section">
    <div class="sec-title">Profile</div>
    <div class="sec-sub">Your EcoTrack identity, achievements, and recycling history</div>

    <div class="profile-layout">
      <!-- Left Card -->
      <div class="card profile-card">
        <div class="profile-avatar-wrap">
          <div class="profile-avatar">🧑‍🎓</div>
          <div class="profile-level-ring"></div>
        </div>
        <div class="profile-name">Eco User</div>
        <div class="profile-handle">@ecotracker_vgu • Jaipur</div>
        <div class="profile-level-badge">⭐ Silver EcoHero — Level 7</div>

        <div class="divider"></div>

        <div class="profile-stats">
          <div class="ps-item"><div class="ps-num">14.6</div><div class="ps-lbl">KG Recycled</div></div>
          <div class="ps-item"><div class="ps-num">92</div><div class="ps-lbl">Items</div></div>
          <div class="ps-item"><div class="ps-num">1,240</div><div class="ps-lbl">Credits</div></div>
        </div>

        <div class="divider"></div>

        <div style="text-align:left;width:100%;">
          <div style="font-size:0.75rem;color:var(--text-lo);margin-bottom:6px;">Member since Jan 2025</div>
          <div style="font-size:0.75rem;color:var(--text-lo);margin-bottom:6px;">📍 VGU Campus, Jaipur</div>
          <div style="font-size:0.75rem;color:var(--text-lo);">🔥 Current streak: <strong style="color:var(--green-1)">7 days</strong></div>
        </div>

        <div class="profile-actions">
          <button class="profile-action-btn" onclick="showToast('Edit profile feature coming soon!')">
            <i class="ph ph-pencil"></i> Edit Profile
          </button>
          <button class="profile-action-btn" onclick="showToast('Settings panel coming soon!')">
            <i class="ph ph-gear"></i> Settings
          </button>
          <button class="profile-action-btn" onclick="showToast('Report generated!')">
            <i class="ph ph-file-text"></i> Download Eco Report
          </button>
        </div>
      </div>

      <!-- Right -->
      <div class="profile-right">
        <!-- Achievements -->
        <div class="card" style="padding:22px;">
          <div class="chart-title">🏅 Achievements</div>
          <div class="achievements-grid">
            <div class="card ach-card">
              <div class="ach-emoji">🌱</div>
              <div class="ach-name">First Scan</div>
              <div class="ach-desc">Scanned your first plastic item</div>
            </div>
            <div class="card ach-card">
              <div class="ach-emoji">🔥</div>
              <div class="ach-name">7-Day Streak</div>
              <div class="ach-desc">Recycled 7 days in a row</div>
            </div>
            <div class="card ach-card">
              <div class="ach-emoji">🌊</div>
              <div class="ach-name">Ocean Saver</div>
              <div class="ach-desc">Recycled 10+ kg plastic</div>
            </div>
            <div class="card ach-card">
              <div class="ach-emoji">🏆</div>
              <div class="ach-name">Top 10</div>
              <div class="ach-desc">Ranked in city top 10</div>
            </div>
            <div class="card ach-card locked">
              <div class="ach-emoji">💎</div>
              <div class="ach-name">Gold Hero</div>
              <div class="ach-desc">Reach 1000 Eco Score</div>
              <div class="ach-lock">🔒</div>
            </div>
            <div class="card ach-card locked">
              <div class="ach-emoji">🦸</div>
              <div class="ach-name">Eco Legend</div>
              <div class="ach-desc">Recycle 50 kg total</div>
              <div class="ach-lock">🔒</div>
            </div>
          </div>
        </div>

        <!-- Timeline -->
        <div class="card recycle-timeline">
          <div class="chart-title">📋 Recycling History</div>
          <div class="rt-item">
            <div class="rt-date-col"><div class="rt-day">18</div><div class="rt-mon">Apr</div></div>
            <div class="rt-bar">
              <div class="rt-name">PET Bottle × 3</div>
              <div class="rt-kg">0.4 kg deposited at VGU Bin</div>
            </div>
            <div class="rt-pts">+150 PC</div>
          </div>
          <div class="rt-item">
            <div class="rt-date-col"><div class="rt-day">17</div><div class="rt-mon">Apr</div></div>
            <div class="rt-bar">
              <div class="rt-name">HDPE Jug × 2</div>
              <div class="rt-kg">0.8 kg — Mansarovar Center</div>
            </div>
            <div class="rt-pts">+80 PC</div>
          </div>
          <div class="rt-item">
            <div class="rt-date-col"><div class="rt-day">16</div><div class="rt-mon">Apr</div></div>
            <div class="rt-bar">
              <div class="rt-name">Mixed Plastic × 5</div>
              <div class="rt-kg">1.2 kg — C-Scheme MRF</div>
            </div>
            <div class="rt-pts">+175 PC</div>
          </div>
          <div class="rt-item">
            <div class="rt-date-col"><div class="rt-day">15</div><div class="rt-mon">Apr</div></div>
            <div class="rt-bar">
              <div class="rt-name">PET Bottles × 6</div>
              <div class="rt-kg">0.9 kg — VGU Bin</div>
            </div>
            <div class="rt-pts">+300 PC</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════════════════════════════════════════════════════
       ⑨ CONTACT
  ═══════════════════════════════════════════════════════ -->
  <section id="sec-contact" class="section">
    <div class="sec-title">Contact Us</div>
    <div class="sec-sub">Reach out to the EcoTrack team — we'd love to hear from you</div>

    <div class="contact-layout">
      <!-- Info Column -->
      <div class="contact-info">
        <div class="card contact-brand">
          <div class="cb-title">EcoTrack 🌿</div>
          <div class="cb-desc">
            Smart Plastic Waste Management System developed at VGU Jaipur.
            We're on a mission to make plastic recycling rewarding, transparent, and accessible to everyone.
          </div>
          <div class="social-row" style="margin-top:16px;">
            <div class="social-btn" title="Instagram" onclick="showToast('Instagram — @ecotrack.in')">📷</div>
            <div class="social-btn" title="Twitter" onclick="showToast('Twitter — @EcoTrackIN')">🐦</div>
            <div class="social-btn" title="LinkedIn" onclick="showToast('LinkedIn — EcoTrack India')">💼</div>
            <div class="social-btn" title="YouTube" onclick="showToast('YouTube channel coming soon!')">▶️</div>
          </div>
        </div>

        <div class="card contact-detail-card">
          <div class="cd-item">
            <div class="cd-icon-wrap">📧</div>
            <div>
              <div class="cd-label">Email</div>
              <div class="cd-val"><a href="mailto:24csa2bc151@vgu.ac.in">24csa2bc151@vgu.ac.in</a></div>
            </div>
          </div>
          <div class="cd-item">
            <div class="cd-icon-wrap">📞</div>
            <div>
              <div class="cd-label">Phone</div>
              <div class="cd-val"><a href="tel:7991187225">+91 7991187225</a></div>
            </div>
          </div>
          <div class="cd-item">
            <div class="cd-icon-wrap">📍</div>
            <div>
              <div class="cd-label">Location</div>
              <div class="cd-val">VGU Jaipur, Rajasthan, India</div>
            </div>
          </div>
          <div class="cd-item">
            <div class="cd-icon-wrap">🕐</div>
            <div>
              <div class="cd-label">Support Hours</div>
              <div class="cd-val">Mon – Sat, 9 AM – 6 PM IST</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Google Form Embed -->
      <div class="card form-panel" style="min-height:560px;">
        <div class="form-panel-title">📩 Send us a Message</div>
        <!--
          ╔══════════════════════════════════════════════════════════╗
          ║  GOOGLE FORM EMBEDDED BELOW                              ║
          ║  Link: https://docs.google.com/forms/d/e/               ║
          ║  1FAIpQLSeAURWmUEINTLQ0iS6N-PYtEWvKrRA0GNk3KDe1f9jNd  ║
          ║  WCFvw/viewform?usp=publish-editor                       ║
          ╚══════════════════════════════════════════════════════════╝
        -->
        <iframe
          src="https://docs.google.com/forms/d/e/1FAIpQLSeAURWmUEINTLQ0iS6N-PYtEWvKrRA0GNk3KDe1f9jNdWCFvw/viewform?embedded=true"
          width="100%"
          frameborder="0"
          marginheight="0"
          marginwidth="0"
          title="EcoTrack Contact Form"
          style="min-height:500px;border-radius:10px;background:#fff;">
          Loading form…
        </iframe>
        <div class="form-note">
          🔒 Your information is protected and will only be used to respond to your inquiry.
          This form is powered by Google Forms.
        </div>
      </div>
    </div>
  </section>

</div><!-- /#app -->

<!-- ═══════════════════════════════════════════════════════════
     JAVASCRIPT
═══════════════════════════════════════════════════════════ -->
<script>
/* ─── Global State ─── */
const state = {
  credits: 1240,
  binFill: 30,
  binItems: 7,
  binCredToday: 210,
  binTotal: 37,
  binCredTotal: 1110,
  cameraStream: null,
  scanHistory: [],
  plasticTypes: [
    { type: 'PET Bottle',        code: '#1 – PET (Polyethylene Terephthalate)', conf: 94, credits: 50,  decomp: '450 years',  co2: '~0.08 kg CO₂', tip: '💡 Rinse before recycling. PET is 100% recyclable and widely accepted.' },
    { type: 'HDPE Jug',          code: '#2 – HDPE (High-Density Polyethylene)',  conf: 91, credits: 40,  decomp: '400 years',  co2: '~0.06 kg CO₂', tip: '💡 Remove the cap and label before recycling for best results.' },
    { type: 'PVC Container',     code: '#3 – PVC (Polyvinyl Chloride)',           conf: 87, credits: 25,  decomp: '500+ years', co2: '~0.05 kg CO₂', tip: '⚠️ PVC is rarely accepted at standard centers — check your local MRF.' },
    { type: 'LDPE Bag',          code: '#4 – LDPE (Low-Density Polyethylene)',    conf: 89, credits: 35,  decomp: '400 years',  co2: '~0.04 kg CO₂', tip: '💡 Collect multiple bags together for easier processing.' },
    { type: 'PP Container',      code: '#5 – PP (Polypropylene)',                 conf: 92, credits: 45,  decomp: '400 years',  co2: '~0.07 kg CO₂', tip: '💡 Clean and dry PP items before dropping off at a center.' },
    { type: 'PS Cup',            code: '#6 – PS (Polystyrene / Styrofoam)',       conf: 85, credits: 20,  decomp: '500+ years', co2: '~0.03 kg CO₂', tip: '⚠️ Polystyrene is difficult to recycle. Try to avoid single-use PS.' },
  ]
};

/* ─── Section Navigation ─── */
function showSection(id, btn) {
  // Hide all sections
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  // Remove active from all nav buttons
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  // Show target
  document.getElementById('sec-' + id).classList.add('active');
  if (btn) btn.classList.add('active');

  // Trigger section-specific inits
  if (id === 'dashboard') initDashboard();
  if (id === 'dustbin')   initBinChart();
  if (id === 'leaderboard') renderLeaderboard();
  if (id === 'rewards')   renderRewards();
  if (id === 'map')       renderMapCenters();
  if (id === 'home')      animateHomeStats();
}

/* ─── Toast ─── */
function showToast(msg) {
  const t = document.getElementById('toast');
  document.getElementById('toast-msg').textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3200);
}

/* ─── Update global credits display ─── */
function updateCredits(delta) {
  state.credits += delta;
  const fmt = n => n.toLocaleString('en-IN');
  document.getElementById('global-credits').textContent = fmt(state.credits);
  document.getElementById('kpi-credits').textContent    = fmt(state.credits);
  document.getElementById('wallet-balance').textContent = fmt(state.credits);
}

/* ═══════════════════════════════════════════════════════
   ① HOME STATS COUNTER
═══════════════════════════════════════════════════════ */
function animateCounter(el, target, duration, suffix='') {
  let start = 0, step = target / (duration / 16);
  const tick = () => {
    start = Math.min(start + step, target);
    el.textContent = Math.floor(start).toLocaleString('en-IN') + suffix;
    if (start < target) requestAnimationFrame(tick);
  };
  requestAnimationFrame(tick);
}

function animateHomeStats() {
  animateCounter(document.getElementById('stat-recycled'), 12480, 1800, ' kg');
  animateCounter(document.getElementById('stat-users'),    3241,  1800);
  animateCounter(document.getElementById('stat-credits'),  847200, 1800);
}

/* ═══════════════════════════════════════════════════════
   ② DASHBOARD
═══════════════════════════════════════════════════════ */
const weekData = [
  { day: 'Mon', val: 0.3 },
  { day: 'Tue', val: 0.8 },
  { day: 'Wed', val: 0.5 },
  { day: 'Thu', val: 1.2 },
  { day: 'Fri', val: 0.9 },
  { day: 'Sat', val: 1.5 },
  { day: 'Sun', val: 0.4 },
];

function initDashboard() {
  const maxVal = Math.max(...weekData.map(d => d.val));
  const container = document.getElementById('bar-chart');
  container.innerHTML = '';
  weekData.forEach(d => {
    const pct = (d.val / maxVal) * 100;
    const group = document.createElement('div');
    group.className = 'bar-group';
    group.innerHTML = `
      <div class="bar-val">${d.val}</div>
      <div class="bar" style="height:0%;transition:height 1.2s cubic-bezier(0.4,0,0.2,1)" data-h="${pct}%"></div>
      <div class="bar-lbl">${d.day}</div>
    `;
    container.appendChild(group);
  });
  // Animate bars in
  requestAnimationFrame(() => {
    document.querySelectorAll('#bar-chart .bar').forEach(b => {
      b.style.height = b.dataset.h;
    });
  });
}

/* ═══════════════════════════════════════════════════════
   ③ SCAN / CAMERA
═══════════════════════════════════════════════════════ */
async function openCamera() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } });
    state.cameraStream = stream;
    const video = document.getElementById('camera-video');
    video.srcObject = stream;
    video.style.display = 'block';
    document.getElementById('camera-placeholder').style.display = 'none';
    document.getElementById('scan-overlay').style.display      = 'flex';
    document.getElementById('open-camera-btn').style.display   = 'none';
    document.getElementById('scan-btn').style.display          = 'inline-flex';
    document.getElementById('close-camera-btn').style.display  = 'inline-flex';
    showToast('📷 Camera active! Point at a plastic item and press Scan.');
  } catch (err) {
    showToast('⚠️ Camera permission denied or not available.');
    console.warn('Camera error:', err);
  }
}

function closeCamera() {
  if (state.cameraStream) {
    state.cameraStream.getTracks().forEach(t => t.stop());
    state.cameraStream = null;
  }
  const video = document.getElementById('camera-video');
  video.style.display = 'none';
  video.srcObject = null;
  document.getElementById('camera-placeholder').style.display = 'flex';
  document.getElementById('scan-overlay').style.display       = 'none';
  document.getElementById('open-camera-btn').style.display    = 'inline-flex';
  document.getElementById('scan-btn').style.display           = 'none';
  document.getElementById('close-camera-btn').style.display   = 'none';
  document.getElementById('ai-empty').style.display   = 'flex';
  document.getElementById('ai-result').style.display  = 'none';
}

function simulateScan() {
  // Pick random plastic type
  const item = state.plasticTypes[Math.floor(Math.random() * state.plasticTypes.length)];
  // Show result
  document.getElementById('ai-empty').style.display  = 'none';
  document.getElementById('ai-result').style.display = 'block';
  document.getElementById('ai-plastic-type').textContent = item.type;
  document.getElementById('ai-confidence').textContent   = 'Conf: ' + item.conf + '%';
  document.getElementById('ai-code').textContent         = item.code;
  document.getElementById('ai-credits').textContent      = '+' + item.credits + ' Plastic Credits';
  document.getElementById('ai-decomp').textContent       = item.decomp;
  document.getElementById('ai-co2').textContent          = item.co2;
  document.getElementById('ai-tip').innerHTML            = item.tip;
  // Pulse scan line
  showToast('🔍 AI detected: ' + item.type + ' (' + item.conf + '% confidence)');
}

function confirmScan() {
  const credText = document.getElementById('ai-credits').textContent;
  const pts = parseInt(credText.replace(/\D/g,'')) || 50;
  updateCredits(pts);
  showToast('✅ +' + pts + ' Plastic Credits added to your wallet!');
  document.getElementById('ai-empty').style.display  = 'flex';
  document.getElementById('ai-result').style.display = 'none';
  // Update kpi score
  const sc = parseInt(document.getElementById('kpi-score').textContent) + Math.ceil(pts/10);
  document.getElementById('kpi-score').textContent = sc;
  document.getElementById('eco-score-display').textContent = sc;
}

/* ═══════════════════════════════════════════════════════
   ④ REWARDS
═══════════════════════════════════════════════════════ */
const rewardsData = [
  { brand: 'Jio', name: '₹49 Recharge',    val: '₹49',  cost: 200, emoji: '📱', color: '#1a3a6a' },
  { brand: 'Airtel', name: '₹99 Recharge', val: '₹99',  cost: 400, emoji: '📶', color: '#1a2a3a' },
  { brand: 'Swiggy', name: '₹100 Off',     val: '₹100', cost: 500, emoji: '🍕', color: '#3a1a0a' },
  { brand: 'Zomato', name: '₹75 Coupon',   val: '₹75',  cost: 350, emoji: '🛵', color: '#3a0a0a' },
  { brand: 'Amazon', name: '₹50 Gift Card',val: '₹50',  cost: 250, emoji: '📦', color: '#2a1a0a' },
  { brand: 'BigBasket', name: '₹150 Off',  val: '₹150', cost: 700, emoji: '🛒', color: '#0a2a1a' },
];

function renderRewards() {
  const grid = document.getElementById('reward-grid');
  grid.innerHTML = '';
  rewardsData.forEach((r, i) => {
    const card = document.createElement('div');
    card.className = 'reward-card card';
    card.style.background = `linear-gradient(135deg, ${r.color}cc, ${r.color}44)`;
    const canAfford = state.credits >= r.cost;
    card.innerHTML = `
      <div class="rc-brand">${r.brand}</div>
      <div class="rc-name">${r.name}</div>
      <div class="rc-val">${r.val}</div>
      <div class="rc-cost">${r.cost} PC required ${canAfford ? '<span style="color:var(--green-1)">✓ Affordable</span>' : '<span style="color:var(--danger)">✗ Need more credits</span>'}</div>
      <div class="rc-bg">${r.emoji}</div>
      <button onclick="redeemReward(${i})" style="margin-top:14px;width:100%;padding:9px;border:1px solid ${canAfford ? 'var(--green-1)' : 'var(--text-lo)'};background:${canAfford ? 'rgba(0,229,100,0.1)' : 'transparent'};color:${canAfford ? 'var(--green-1)' : 'var(--text-lo)'};border-radius:8px;cursor:pointer;font-family:'DM Sans',sans-serif;font-size:0.82rem;font-weight:600;transition:all 0.3s;">
        ${canAfford ? '🎁 Redeem' : '🔒 Not enough credits'}
      </button>
    `;
    grid.appendChild(card);
  });
}

function redeemReward(i) {
  const r = rewardsData[i];
  if (state.credits < r.cost) { showToast('❌ Not enough Plastic Credits!'); return; }
  updateCredits(-r.cost);
  showToast(`🎉 Redeemed ${r.name} from ${r.brand}! Enjoy your reward!`);
  renderRewards();
}

/* ═══════════════════════════════════════════════════════
   ⑤ MAP CENTERS
═══════════════════════════════════════════════════════ */
const centers = [
  { name: 'VGU Recycling Hub',     dist: '0.3 km', types: ['PET', 'HDPE', 'PP'], hours: 'Mon–Sat 8AM–6PM', rating: '4.8 ⭐' },
  { name: 'Mansarovar Drop-off',   dist: '2.1 km', types: ['PET', 'LDPE'],       hours: 'Daily 7AM–8PM',   rating: '4.5 ⭐' },
  { name: 'C-Scheme MRF Plant',    dist: '3.8 km', types: ['All Plastics'],      hours: 'Mon–Fri 9AM–5PM', rating: '4.7 ⭐' },
  { name: 'Vaishali Nagar Center', dist: '4.2 km', types: ['PET', 'HDPE'],       hours: 'Daily 8AM–7PM',   rating: '4.3 ⭐' },
  { name: 'Sanganer MRF Plant',    dist: '7.5 km', types: ['All Plastics'],      hours: 'Mon–Sat 8AM–4PM', rating: '4.6 ⭐' },
];

function renderMapCenters() {
  const list = document.getElementById('map-center-list');
  list.innerHTML = '';
  centers.forEach((c, i) => {
    const card = document.createElement('div');
    card.className = 'card map-center-card';
    card.innerHTML = `
      <div class="mcc-name">${c.name}</div>
      <div class="mcc-dist">📍 ${c.dist} away  •  ${c.rating}</div>
      <div style="font-size:0.72rem;color:var(--text-lo);margin-bottom:8px;">🕐 ${c.hours}</div>
      <div class="mcc-tags">${c.types.map(t => `<span class="badge badge-green" style="font-size:0.68rem;">${t}</span>`).join('')}</div>
    `;
    card.onclick = () => selectCenter(i);
    list.appendChild(card);
  });
}

function selectCenter(i) {
  const c = centers[i];
  showToast(`📍 ${c.name} — ${c.dist} away. ${c.hours}`);
}

/* ═══════════════════════════════════════════════════════
   ⑥ SMART DUSTBIN
═══════════════════════════════════════════════════════ */
function simulateDeposit() {
  if (state.binFill >= 95) { showToast('⚠️ Bin is full! Please wait for collection.'); return; }

  state.binFill    = Math.min(state.binFill + 8, 100);
  state.binItems   += 1;
  state.binCredToday += 30;
  state.binTotal   += 1;
  state.binCredTotal += 30;
  updateCredits(30);

  // Animate bin lid
  const lid = document.getElementById('bin-lid');
  lid.classList.add('open');
  setTimeout(() => lid.classList.remove('open'), 1200);

  // Update fill bar
  document.getElementById('bin-fill').style.height = state.binFill + '%';
  document.getElementById('bin-fill-pct').textContent = state.binFill + '%';
  document.getElementById('bin-items-today').textContent  = state.binItems;
  document.getElementById('bin-cred-today').textContent   = state.binCredToday + ' PC';
  document.getElementById('bs-total').textContent = state.binTotal;
  document.getElementById('bs-cred').textContent  = state.binCredTotal.toLocaleString('en-IN');

  const fb = document.getElementById('deposit-feedback');
  document.getElementById('fb-fill').textContent = state.binFill + '%';
  fb.style.display = 'block';
  setTimeout(() => fb.style.display = 'none', 3000);

  showToast('🗑️ Deposit detected! +30 Plastic Credits earned!');
}

const binWeekData = [
  { day:'M', val:4 }, { day:'T', val:7 }, { day:'W', val:5 },
  { day:'T', val:9 }, { day:'F', val:6 }, { day:'S', val:11 }, { day:'S', val:3 }
];

function initBinChart() {
  const c = document.getElementById('bin-bar-chart');
  c.innerHTML = '';
  const maxV = Math.max(...binWeekData.map(d => d.val));
  binWeekData.forEach(d => {
    const pct = (d.val / maxV) * 100;
    const g = document.createElement('div');
    g.className = 'bar-group';
    g.innerHTML = `
      <div class="bar-val" style="font-size:0.65rem">${d.val}</div>
      <div class="bar" style="height:0%" data-h="${pct}%"></div>
      <div class="bar-lbl">${d.day}</div>
    `;
    c.appendChild(g);
  });
  requestAnimationFrame(() => {
    document.querySelectorAll('#bin-bar-chart .bar').forEach(b => b.style.height = b.dataset.h);
  });
}

/* ═══════════════════════════════════════════════════════
   ⑦ LEADERBOARD
═══════════════════════════════════════════════════════ */
const lbData = [
  { rank:1,  name:'Priya Verma',    city:'Jaipur',     pts:4920, avatar:'👩', badges:['🏆','⭐','🔥'], me:false },
  { rank:2,  name:'Riya Sharma',    city:'Jaipur',     pts:3810, avatar:'🧑', badges:['⭐','🌊'],    me:false },
  { rank:3,  name:'Arjun Mehta',    city:'Jaipur',     pts:3540, avatar:'👦', badges:['♻️','⭐'],    me:false },
  { rank:4,  name:'Sneha Gupta',    city:'Ajmer',      pts:3120, avatar:'👩', badges:['🌱','🔥'],    me:false },
  { rank:5,  name:'Vikram Singh',   city:'Jaipur',     pts:2890, avatar:'🧔', badges:['⭐'],          me:false },
  { rank:6,  name:'Ananya Jain',    city:'Kota',       pts:2600, avatar:'👩', badges:['🌱'],          me:false },
  { rank:7,  name:'Rohit Yadav',    city:'Jaipur',     pts:2310, avatar:'👦', badges:['♻️'],          me:false },
  { rank:8,  name:'Eco User (You)', city:'Jaipur',     pts:1980, avatar:'🧑‍🎓', badges:['🏅','🌱'],   me:true  },
  { rank:9,  name:'Deepika Patel',  city:'Udaipur',    pts:1740, avatar:'👩', badges:['🌱'],          me:false },
  { rank:10, name:'Manish Tiwari',  city:'Jaipur',     pts:1530, avatar:'👦', badges:['♻️'],          me:false },
];

function renderLeaderboard() {
  const container = document.getElementById('lb-rows');
  container.innerHTML = '';
  lbData.forEach(u => {
    const row = document.createElement('div');
    row.className = 'lb-row' + (u.me ? ' me' : '');
    row.innerHTML = `
      <div class="lb-rank">${u.rank <= 3 ? ['🥇','🥈','🥉'][u.rank-1] : '#'+u.rank}</div>
      <div class="lb-ava">${u.avatar}</div>
      <div>
        <div class="lb-name">${u.name}${u.me ? ' <span style="color:var(--green-1);font-size:0.72rem;">(You)</span>' : ''}</div>
        <div class="lb-city">📍 ${u.city}</div>
      </div>
      <div class="lb-badge-wrap">${u.badges.map(b=>`<span style="font-size:1rem;">${b}</span>`).join('')}</div>
      <div class="lb-pts">${u.pts.toLocaleString('en-IN')} PC</div>
    `;
    container.appendChild(row);
  });
}

/* ═══════════════════════════════════════════════════════
   INIT
═══════════════════════════════════════════════════════ */
document.addEventListener('DOMContentLoaded', () => {
  // Animate home stats on load
  animateHomeStats();
  // Init dashboard bars (pre-load for snappier feel)
  initDashboard();
  renderRewards();
  renderLeaderboard();
  renderMapCenters();
});
</script>

</body>
</html>
