<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Reciclaje de Plástico como Materia Prima — Innovation Program 2026</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;900&family=Space+Grotesk:wght@400;500;700&family=Space+Mono:wght@400;700&display=swap');

  :root {
    --bg: #0A0F0D;
    --bg2: #111816;
    --bg3: #161D1A;
    --surface: #1C2420;
    --surface2: #243028;
    --green: #00C896;
    --green-dim: #00A87A;
    --green-faint: rgba(0,200,150,0.08);
    --green-border: rgba(0,200,150,0.2);
    --amber: #F5A623;
    --amber-faint: rgba(245,166,35,0.08);
    --red: #E85D4A;
    --blue: #4A9EFF;
    --blue-faint: rgba(74,158,255,0.08);
    --text: #E8F0EC;
    --text2: #9AB0A5;
    --text3: #5C7A6E;
    --border: rgba(255,255,255,0.06);
    --border2: rgba(255,255,255,0.1);
    --mono: 'Space Mono', monospace;
    --display: 'Space Grotesk', sans-serif;
    --body: 'Inter', sans-serif;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--body);
    font-size: 16px;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    background: rgba(10,15,13,0.92);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid var(--border);
    padding: 0 40px;
    height: 60px;
    display: flex; align-items: center; justify-content: space-between;
  }
  .nav-logo {
    font-family: var(--mono); font-size: 12px; color: var(--green);
    letter-spacing: 0.12em; text-transform: uppercase;
  }
  .nav-links { display: flex; gap: 32px; list-style: none; }
  .nav-links a {
    font-family: var(--body); font-size: 13px; font-weight: 500;
    color: var(--text2); text-decoration: none; letter-spacing: 0.02em;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--green); }
  .nav-badge {
    font-family: var(--mono); font-size: 11px;
    background: var(--green-faint); border: 1px solid var(--green-border);
    color: var(--green); padding: 4px 12px; border-radius: 100px;
  }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex; flex-direction: column; justify-content: center;
    padding: 120px 80px 80px;
    position: relative; overflow: hidden;
  }
  .hero-grid {
    position: absolute; inset: 0; opacity: 0.04;
    background-image:
      linear-gradient(var(--green) 1px, transparent 1px),
      linear-gradient(90deg, var(--green) 1px, transparent 1px);
    background-size: 60px 60px;
  }
  .hero-glow {
    position: absolute; top: -200px; right: -200px;
    width: 800px; height: 800px; border-radius: 50%;
    background: radial-gradient(circle, rgba(0,200,150,0.06) 0%, transparent 70%);
    pointer-events: none;
  }
  .eyebrow {
    font-family: var(--mono); font-size: 11px; letter-spacing: 0.18em;
    color: var(--green); text-transform: uppercase;
    margin-bottom: 24px; display: flex; align-items: center; gap: 12px;
  }
  .eyebrow::before {
    content: ''; display: block; width: 32px; height: 1px; background: var(--green);
  }
  h1 {
    font-family: var(--display); font-size: clamp(42px,6vw,80px);
    font-weight: 700; line-height: 1.05; letter-spacing: -0.03em;
    max-width: 900px; margin-bottom: 28px;
  }
  h1 span { color: var(--green); }
  .hero-sub {
    font-size: 18px; color: var(--text2); max-width: 620px;
    line-height: 1.7; margin-bottom: 48px;
  }
  .hero-stats {
    display: flex; gap: 48px; flex-wrap: wrap;
  }
  .hero-stat { display: flex; flex-direction: column; gap: 4px; }
  .hero-stat-num {
    font-family: var(--mono); font-size: 36px; font-weight: 700;
    color: var(--green); line-height: 1;
  }
  .hero-stat-label {
    font-size: 12px; color: var(--text3); letter-spacing: 0.06em; text-transform: uppercase;
  }
  .scroll-hint {
    position: absolute; bottom: 40px; left: 80px;
    font-family: var(--mono); font-size: 11px; color: var(--text3);
    letter-spacing: 0.1em; display: flex; align-items: center; gap: 10px;
  }
  .scroll-line {
    width: 1px; height: 40px; background: linear-gradient(to bottom, var(--text3), transparent);
    animation: scroll-pulse 2s ease-in-out infinite;
  }
  @keyframes scroll-pulse { 0%,100%{opacity:0.3} 50%{opacity:1} }

  /* ── SECTIONS ── */
  section { padding: 100px 80px; }
  .section-inner { max-width: 1200px; margin: 0 auto; }
  h2 {
    font-family: var(--display); font-size: clamp(28px,4vw,48px);
    font-weight: 700; letter-spacing: -0.02em; margin-bottom: 16px;
    line-height: 1.15;
  }
  h2 span { color: var(--green); }
  .section-label {
    font-family: var(--mono); font-size: 11px; letter-spacing: 0.16em;
    color: var(--green); text-transform: uppercase; margin-bottom: 16px;
    display: flex; align-items: center; gap: 10px;
  }
  .section-label::before { content:''; display:block; width:24px; height:1px; background:var(--green); }
  .lead {
    font-size: 18px; color: var(--text2); max-width: 720px;
    line-height: 1.8; margin-bottom: 60px;
  }

  /* ── PROBLEM ── */
  .problem-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 24px; margin-bottom: 60px;
  }
  .problem-card {
    background: var(--surface); border: 1px solid var(--border2);
    border-radius: 12px; padding: 32px;
    position: relative; overflow: hidden;
  }
  .problem-card::before {
    content:''; position:absolute; top:0; left:0; right:0; height:2px;
    background: linear-gradient(90deg, var(--red), transparent);
  }
  .problem-card h3 {
    font-family: var(--display); font-size: 16px; font-weight: 600;
    margin-bottom: 12px; color: var(--text);
  }
  .problem-card p { font-size: 14px; color: var(--text2); line-height: 1.7; }
  .big-number {
    font-family: var(--mono); font-size: 56px; font-weight: 700;
    color: var(--red); line-height: 1; margin-bottom: 8px;
    display: block;
  }

  .science-box {
    background: var(--bg2); border: 1px solid var(--green-border);
    border-left: 3px solid var(--green);
    border-radius: 8px; padding: 24px 28px; margin: 32px 0;
  }
  .science-box .sci-label {
    font-family: var(--mono); font-size: 10px; letter-spacing: 0.15em;
    color: var(--green); text-transform: uppercase; margin-bottom: 10px;
  }
  .science-box p { font-size: 14px; color: var(--text2); line-height: 1.8; }
  .science-box strong { color: var(--text); }

  .chain-row {
    display: flex; align-items: center; gap: 0; margin: 40px 0; overflow-x: auto;
    padding: 4px 0;
  }
  .chain-item {
    flex-shrink: 0; background: var(--surface); border: 1px solid var(--border2);
    border-radius: 10px; padding: 16px 20px; text-align: center; min-width: 140px;
  }
  .chain-item .ci-label { font-size: 11px; color: var(--text3); margin-bottom: 4px; }
  .chain-item .ci-val { font-family: var(--mono); font-size: 14px; color: var(--green); font-weight: 700; }
  .chain-arrow {
    flex-shrink: 0; color: var(--text3); font-size: 18px; padding: 0 8px;
    display: flex; align-items: center;
  }

  /* ── SOLUTION PREVIEW ── */
  .solution-preview { background: var(--bg2); }
  .solution-cols { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center; }
  .solution-list { list-style: none; }
  .solution-list li {
    display: flex; gap: 16px; align-items: flex-start;
    padding: 16px 0; border-bottom: 1px solid var(--border);
  }
  .solution-list li:last-child { border-bottom: none; }
  .sol-icon {
    width: 32px; height: 32px; border-radius: 8px; background: var(--green-faint);
    border: 1px solid var(--green-border); display: flex; align-items: center;
    justify-content: center; font-size: 14px; flex-shrink: 0; margin-top: 2px;
  }
  .sol-text h4 {
    font-family: var(--display); font-size: 15px; font-weight: 600;
    margin-bottom: 4px; color: var(--text);
  }
  .sol-text p { font-size: 13px; color: var(--text2); line-height: 1.6; }

  .metric-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 16px;
  }
  .metric-card {
    background: var(--surface); border: 1px solid var(--border2);
    border-radius: 10px; padding: 24px;
  }
  .metric-card .m-num {
    font-family: var(--mono); font-size: 32px; font-weight: 700;
    color: var(--green); line-height: 1; margin-bottom: 6px;
    display: block;
  }
  .metric-card .m-label { font-size: 12px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.06em; }
  .metric-card .m-sub { font-size: 13px; color: var(--text2); margin-top: 6px; }

  /* ── PHASE TABS ── */
  .phases { background: var(--bg); }
  .phase-tabs {
    display: flex; gap: 4px; margin-bottom: 48px;
    background: var(--surface); border-radius: 12px; padding: 6px;
    border: 1px solid var(--border);
  }
  .phase-tab {
    flex: 1; padding: 12px 16px; border-radius: 8px; cursor: pointer;
    border: none; background: transparent; color: var(--text2);
    font-family: var(--body); font-size: 13px; font-weight: 500;
    transition: all 0.25s; text-align: center; letter-spacing: 0.01em;
  }
  .phase-tab.active {
    background: var(--bg2); color: var(--text);
    box-shadow: 0 2px 12px rgba(0,0,0,0.3);
  }
  .phase-tab .tab-num {
    display: block; font-family: var(--mono); font-size: 10px;
    color: var(--green); margin-bottom: 4px; letter-spacing: 0.1em;
  }
  .phase-content { display: none; }
  .phase-content.active { display: block; }

  .phase-layout { display: grid; grid-template-columns: 1.1fr 0.9fr; gap: 60px; align-items: start; }
  .phase-header { margin-bottom: 32px; }
  .phase-header .ph-num {
    font-family: var(--mono); font-size: 11px; color: var(--green);
    letter-spacing: 0.15em; text-transform: uppercase; margin-bottom: 12px;
    display: block;
  }
  .phase-header h3 {
    font-family: var(--display); font-size: 32px; font-weight: 700;
    letter-spacing: -0.02em; line-height: 1.2; margin-bottom: 16px;
  }
  .phase-header h3 span { color: var(--green); }
  .phase-header .ph-desc { font-size: 16px; color: var(--text2); line-height: 1.75; }

  .step-list { list-style: none; margin: 28px 0; }
  .step-item {
    display: flex; gap: 20px; padding: 20px 0;
    border-bottom: 1px solid var(--border);
  }
  .step-item:last-child { border-bottom: none; }
  .step-num {
    font-family: var(--mono); font-size: 11px; color: var(--green);
    background: var(--green-faint); border: 1px solid var(--green-border);
    width: 28px; height: 28px; border-radius: 6px;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0; margin-top: 2px; font-weight: 700;
  }
  .step-body h4 { font-size: 15px; font-weight: 600; margin-bottom: 6px; color: var(--text); }
  .step-body p { font-size: 13px; color: var(--text2); line-height: 1.65; }

  .phase-data-panel {
    position: sticky; top: 80px;
  }
  .data-card {
    background: var(--surface); border: 1px solid var(--border2);
    border-radius: 12px; padding: 28px; margin-bottom: 16px;
  }
  .data-card h4 {
    font-family: var(--mono); font-size: 11px; letter-spacing: 0.14em;
    color: var(--green); text-transform: uppercase; margin-bottom: 20px;
  }
  .data-row {
    display: flex; justify-content: space-between; align-items: center;
    padding: 10px 0; border-bottom: 1px solid var(--border);
  }
  .data-row:last-child { border-bottom: none; }
  .data-row .dr-label { font-size: 13px; color: var(--text2); }
  .data-row .dr-val { font-family: var(--mono); font-size: 13px; color: var(--text); font-weight: 700; }
  .data-row .dr-val.green { color: var(--green); }
  .data-row .dr-val.amber { color: var(--amber); }

  .formula-box {
    background: var(--bg); border: 1px solid var(--green-border);
    border-radius: 8px; padding: 18px 20px; margin: 16px 0;
    font-family: var(--mono); font-size: 13px; color: var(--green);
    line-height: 1.8;
  }
  .formula-box .comment { color: var(--text3); font-size: 11px; }

  /* BAR CHART */
  .bar-chart { margin: 20px 0; }
  .bar-row { margin-bottom: 12px; }
  .bar-label { font-size: 12px; color: var(--text2); margin-bottom: 5px; display: flex; justify-content: space-between; }
  .bar-track { background: var(--bg); border-radius: 100px; height: 8px; overflow: hidden; }
  .bar-fill {
    height: 100%; border-radius: 100px;
    background: linear-gradient(90deg, var(--green-dim), var(--green));
    transition: width 1.2s cubic-bezier(0.16,1,0.3,1);
    width: 0;
  }

  /* ── FINANCIALS ── */
  .financials { background: var(--bg2); }
  .finance-timeline { display: grid; grid-template-columns: repeat(3,1fr); gap: 20px; margin: 40px 0; }
  .finance-card {
    background: var(--surface); border: 1px solid var(--border2);
    border-radius: 12px; padding: 28px; position: relative; overflow: hidden;
  }
  .finance-card.highlight { border-color: var(--green-border); }
  .finance-card.highlight::after {
    content:'CONSOLIDADO'; position:absolute; top:16px; right:16px;
    font-family:var(--mono); font-size:9px; letter-spacing:0.12em;
    color:var(--green); background:var(--green-faint); border:1px solid var(--green-border);
    padding:3px 8px; border-radius:100px;
  }
  .finance-card .f-month { font-family:var(--mono); font-size:11px; color:var(--text3); margin-bottom:16px; letter-spacing:0.1em; }
  .finance-card .f-kg { font-family:var(--mono); font-size:28px; font-weight:700; color:var(--text); line-height:1; margin-bottom:4px; }
  .finance-card .f-kg-label { font-size:12px; color:var(--text3); margin-bottom:20px; }
  .finance-card .f-row { display:flex; justify-content:space-between; font-size:13px; padding:6px 0; }
  .finance-card .f-row .fr-l { color:var(--text2); }
  .finance-card .f-row .fr-v { font-family:var(--mono); font-weight:700; }
  .finance-card .f-row .fr-v.inc { color: var(--green); }
  .finance-card .f-row .fr-v.exp { color: var(--amber); }
  .finance-card .f-divider { height:1px; background:var(--border); margin:10px 0; }
  .finance-card .f-net { display:flex; justify-content:space-between; padding-top:12px; }
  .finance-card .f-net .fn-l { font-weight:600; font-size:14px; }
  .finance-card .f-net .fn-v { font-family:var(--mono); font-size:18px; font-weight:700; color:var(--green); }
  .eq-line {
    background: var(--surface); border:1px solid var(--amber-faint);
    border-left:3px solid var(--amber); border-radius:8px;
    padding:18px 24px; margin-top:28px;
    display:flex; align-items:center; gap:20px;
  }
  .eq-line .eq-icon { font-size:24px; }
  .eq-line .eq-text h4 { font-size:14px; font-weight:600; color:var(--text); margin-bottom:4px; }
  .eq-line .eq-text p { font-size:13px; color:var(--text2); }

  /* ── ACTORS ── */
  .actors-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 20px; }
  .actor-card {
    background: var(--surface); border:1px solid var(--border2);
    border-radius:12px; padding:24px; transition: border-color 0.25s, transform 0.25s;
    cursor:default;
  }
  .actor-card:hover { border-color:var(--green-border); transform: translateY(-2px); }
  .actor-icon { font-size:28px; margin-bottom:14px; }
  .actor-card h4 { font-family:var(--display); font-size:15px; font-weight:600; margin-bottom:8px; }
  .actor-card p { font-size:13px; color:var(--text2); line-height:1.65; }
  .actor-tag {
    display:inline-block; margin-top:12px; font-family:var(--mono); font-size:10px;
    letter-spacing:0.1em; color:var(--green); background:var(--green-faint);
    border:1px solid var(--green-border); padding:3px 10px; border-radius:100px;
  }

  /* ── IMPACT ── */
  .impact { background: var(--bg); }
  .impact-cols { display:grid; grid-template-columns:1fr 1fr; gap:48px; align-items:start; }
  .impact-big {
    font-family:var(--mono); font-size:80px; font-weight:700;
    color:var(--green); line-height:1; margin-bottom:12px; display:block;
  }
  .impact-desc { font-size:16px; color:var(--text2); line-height:1.75; }
  .impact-items { list-style:none; margin-top:32px; }
  .impact-item {
    display:flex; align-items:flex-start; gap:16px;
    padding:16px 0; border-bottom:1px solid var(--border);
  }
  .impact-item:last-child { border-bottom:none; }
  .impact-item .ii-dot {
    width:8px; height:8px; border-radius:50%; background:var(--green);
    margin-top:7px; flex-shrink:0;
  }
  .impact-item .ii-text { font-size:14px; color:var(--text2); line-height:1.6; }
  .impact-item .ii-text strong { color:var(--text); }

  /* ── CTA ── */
  .cta-section {
    padding: 120px 80px; background: var(--bg2);
    border-top:1px solid var(--border);
  }
  .cta-inner { max-width:800px; margin:0 auto; text-align:center; }
  .cta-inner h2 { font-size: clamp(32px,4vw,52px); margin-bottom:20px; }
  .cta-inner p { font-size:18px; color:var(--text2); line-height:1.75; margin-bottom:40px; }
  .cta-pills { display:flex; gap:16px; justify-content:center; flex-wrap:wrap; }
  .pill {
    font-family:var(--mono); font-size:12px; letter-spacing:0.08em;
    padding:10px 24px; border-radius:100px;
    background:var(--green-faint); border:1px solid var(--green-border);
    color:var(--green); text-transform:uppercase;
  }

  /* ── FOOTER ── */
  footer {
    padding:40px 80px; border-top:1px solid var(--border);
    display:flex; justify-content:space-between; align-items:center;
    flex-wrap:wrap; gap:16px;
  }
  footer .f-left { font-family:var(--mono); font-size:11px; color:var(--text3); }
  footer .f-right { font-size:12px; color:var(--text3); }

  /* ── PROGRESS BAR ── */
  .reading-progress {
    position:fixed; top:0; left:0; height:2px; background:var(--green);
    z-index:200; transition:width 0.1s linear; width:0;
  }

  /* ── TOOLTIPS CIENTÍFICOS ── */
  .sci-tooltip {
    position:relative; cursor:help;
    border-bottom:1px dashed var(--green); color:var(--green);
  }
  .sci-tooltip::after {
    content: attr(data-tip);
    position:absolute; bottom:calc(100% + 8px); left:50%; transform:translateX(-50%);
    background:var(--surface2); border:1px solid var(--border2);
    border-radius:8px; padding:10px 14px; font-size:12px; color:var(--text2);
    width:240px; white-space:normal; text-align:left; line-height:1.5;
    pointer-events:none; opacity:0; transition:opacity 0.2s;
    z-index:50; font-family:var(--body); font-style:normal;
  }
  .sci-tooltip:hover::after { opacity:1; }

  /* ── INTERACTIVE CALCULATOR ── */
  .calc-section { background: var(--bg3); }
  .calc-box {
    background:var(--surface); border:1px solid var(--border2);
    border-radius:16px; padding:40px; max-width:860px; margin:0 auto;
  }
  .calc-box h3 {
    font-family:var(--display); font-size:22px; font-weight:700;
    margin-bottom:8px;
  }
  .calc-box .calc-sub { font-size:14px; color:var(--text2); margin-bottom:36px; }
  .calc-inputs { display:grid; grid-template-columns:1fr 1fr; gap:24px; margin-bottom:32px; }
  .calc-field { display:flex; flex-direction:column; gap:8px; }
  .calc-field label { font-size:13px; color:var(--text2); font-weight:500; }
  .calc-field input, .calc-field select {
    background:var(--bg2); border:1px solid var(--border2);
    border-radius:8px; padding:12px 16px; color:var(--text);
    font-family:var(--mono); font-size:14px; outline:none;
    transition: border-color 0.2s;
    -webkit-appearance: none;
  }
  .calc-field input:focus, .calc-field select:focus { border-color:var(--green); }
  .calc-field input[type="range"] {
    padding:4px 0; background:transparent; border:none; cursor:pointer;
    accent-color:var(--green);
  }
  .calc-field .range-val { font-family:var(--mono); font-size:13px; color:var(--green); }
  .calc-results {
    display:grid; grid-template-columns:repeat(4,1fr); gap:16px;
    padding:28px; background:var(--bg2); border-radius:12px;
    border:1px solid var(--green-border);
  }
  .calc-result { text-align:center; }
  .calc-result .cr-val {
    font-family:var(--mono); font-size:22px; font-weight:700;
    color:var(--green); display:block; margin-bottom:6px;
  }
  .calc-result .cr-label { font-size:11px; color:var(--text3); text-transform:uppercase; letter-spacing:0.06em; }

  /* animations */
  .fade-up { opacity:0; transform:translateY(24px); transition: opacity 0.6s ease, transform 0.6s ease; }
  .fade-up.visible { opacity:1; transform:translateY(0); }

  @media (max-width:900px) {
    section { padding: 70px 24px; }
    .hero { padding: 100px 24px 60px; }
    nav { padding: 0 20px; }
    .nav-links { display:none; }
    h1 { font-size: 36px; }
    .problem-grid, .solution-cols, .phase-layout, .impact-cols,
    .finance-timeline, .actors-grid, .calc-inputs, .calc-results { grid-template-columns:1fr; }
    .hero-stats { flex-direction:column; gap:24px; }
    .phase-tabs { flex-wrap:wrap; }
    footer { padding:32px 24px; flex-direction:column; text-align:center; }
    .cta-section { padding: 70px 24px; }
  }
</style>
</head>
<body>

<div class="reading-progress" id="progress"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo">♻ IP2026 · Innova Schools</div>
  <ul class="nav-links">
    <li><a href="#problema">Problemática</a></li>
    <li><a href="#solucion">Solución</a></li>
    <li><a href="#fases">Fases</a></li>
    <li><a href="#financiero">Financiero</a></li>
    <li><a href="#impacto">Impacto</a></li>
  </ul>
  <div class="nav-badge">Versión Definitiva 2026</div>
</nav>

<!-- HERO -->
<section class="hero" id="inicio">
  <div class="hero-grid"></div>
  <div class="hero-glow"></div>
  <div class="eyebrow">Innovation Program 2026 · Innova Schools · 3er Grado de Secundaria</div>
  <h1>Reciclaje de Plástico<br>como <span>Materia Prima</span></h1>
  <p class="hero-sub">Un sistema tecnológico multiempresarial de recolección, clasificación y regulación porcentual que convierte el residuo comunitario en insumo industrial certificado — cumpliendo el 30% que permite la Ley N° 30884.</p>
  <div class="hero-stats">
    <div class="hero-stat">
      <span class="hero-stat-num" data-target="643">0</span>
      <span class="hero-stat-label">Toneladas plástico/día en Lima</span>
    </div>
    <div class="hero-stat">
      <span class="hero-stat-num" data-target="97" data-suffix=".5%">0%</span>
      <span class="hero-stat-label">Que no se recicla actualmente</span>
    </div>
    <div class="hero-stat">
      <span class="hero-stat-num" data-target="30" data-suffix="%">0%</span>
      <span class="hero-stat-label">Cupo legal desaprovechado</span>
    </div>
    <div class="hero-stat">
      <span class="hero-stat-num" data-target="13" data-prefix="S/ ">S/ 0</span>
      <span class="hero-stat-label">Inversión inicial total</span>
    </div>
  </div>
  <div class="scroll-hint">
    <div class="scroll-line"></div>
    DESPLAZAR PARA EXPLORAR
  </div>
</section>

<!-- PROBLEMA -->
<section id="problema">
  <div class="section-inner">
    <div class="section-label">01 — Diagnóstico del Problema</div>
    <h2>El plástico comunitario<br>existe. <span>Nadie lo captura.</span></h2>
    <p class="lead">Lima Metropolitana genera 643 toneladas de plástico residual cada día (MINAM, 2023). Solo el 2.5% ingresa a un circuito de reciclaje formal. El 97.5% restante termina en rellenos sanitarios, cauces hídricos y espacios públicos — contaminando el ecosistema durante décadas y representando una pérdida económica millonaria para la industria.</p>

    <div class="problem-grid fade-up">
      <div class="problem-card">
        <span class="big-number" data-target="643" data-animate>0</span>
        <h3>Toneladas de plástico desechadas por día en Lima</h3>
        <p>Equivale a vaciar 26 camiones de 25 toneladas cada hora. La mayoría proviene de envases de uso único (PET, HDPE, PP) que tienen valor industrial de recuperación pero terminan en basura por falta de sistemas de captura organizados.</p>
        <div class="science-box" style="margin-top:16px; margin-bottom:0">
          <div class="sci-label">Dato científico — degradación PET</div>
          <p>El <span class="sci-tooltip" data-tip="Politereftalato de etileno [C₁₀H₈O₄]ₙ. Tg=76°C, Tf=260°C. Altamente resistente a la biodegradación por su estructura aromática de cadena larga.">PET [C₁₀H₈O₄]ₙ</span> tarda entre <strong>450 y 1,000 años</strong> en degradarse en condiciones naturales. Durante ese proceso genera <strong>microplásticos &lt;5 mm</strong> que ingresan a la cadena trófica (GESAMP, 2016), detectados ya en tejido humano.</p>
        </div>
      </div>

      <div class="problem-card">
        <span class="big-number">2.5%</span>
        <h3>Es la tasa de reciclaje efectiva actual en Lima</h3>
        <p>Las causas son sistémicas: el plástico llega mezclado y sucio a los centros de acopio. Sin clasificación previa por tipo de resina, ninguna industria puede utilizarlo como insumo. El circuito informal opera sin registro, sin trazabilidad y sin garantía de calidad.</p>
        <div class="science-box" style="margin-top:16px; margin-bottom:0">
          <div class="sci-label">Química — por qué la mezcla invalida el material</div>
          <p>Cada resina tiene una <span class="sci-tooltip" data-tip="Temperatura de fusión: PET=260°C, HDPE=130°C, PP=160°C. Al mezclar, el material de menor Tf se degrada antes de que el otro funda, produciendo masa heterogénea inutilizable.">temperatura de fusión (Tf) diferente</span>. Mezclar PET (Tf=260°C), HDPE (Tf=130°C) y PP (Tf=160°C) en el mismo lote destruye las propiedades mecánicas de todos. La separación por tipo es una <strong>condición no negociable</strong> de la industria.</p>
        </div>
      </div>
    </div>

    <div class="problem-grid fade-up" style="margin-top:0">
      <div class="problem-card">
        <h3>¿Por qué Alonso Llimpe no puede usar el plástico de la comunidad hoy?</h3>
        <p style="margin-bottom:14px">Alonso es Gerente de Resinas Plásticas del <strong>Grupo Mathiessen</strong> (activo desde 1994). Su empresa distribuye resinas a industrias de envases, tuberías y empaques en el Perú. La <strong>Ley N° 30884</strong> le permite incorporar hasta el 30% de plástico reciclado post-consumo — un cupo que hoy está al 0% porque el material disponible no cumple los estándares mínimos.</p>
        <div class="chain-row">
          <div class="chain-item"><div class="ci-label">Plástico virgen</div><div class="ci-val">S/ 5.50/kg</div></div>
          <div class="chain-arrow">→</div>
          <div class="chain-item"><div class="ci-label">Reciclado ideal</div><div class="ci-val">S/ 3.20/kg</div></div>
          <div class="chain-arrow">→</div>
          <div class="chain-item" style="border-color:var(--red)"><div class="ci-label">Reciclado actual</div><div class="ci-val" style="color:var(--red)">No apto</div></div>
        </div>
        <p style="font-size:13px;color:var(--text2)">El ahorro potencial por kg es de <strong style="color:var(--green)">S/ 2.30 (−42%)</strong> si el material llegara clasificado y limpio. Ese dinero se pierde hoy por la ausencia de un sistema de captura organizado.</p>
      </div>

      <div class="problem-card">
        <h3>La oportunidad matemática que nadie está aprovechando</h3>
        <div class="formula-box" style="margin-top:8px">
          <div>643 t/día × 365 = <strong>234,595 t/año</strong> generadas</div>
          <div class="comment">— solo en Lima Metropolitana —</div>
          <br>
          <div>234,595 × 2.5% = 5,865 t recicladas</div>
          <div>234,595 × 97.5% = <strong style="color:var(--red)">228,730 t desperdiciadas</strong></div>
          <br>
          <div>228,730 t × S/ 1.00/kg = <strong style="color:var(--green)">S/ 228.7M perdidos/año</strong></div>
        </div>
        <p style="font-size:13px; color:var(--text2); margin-top:12px">Este cálculo representa solo el valor del PET en precio base. El valor industrial de la escama procesada (S/ 3.20/kg) eleva la pérdida económica sistémica a <strong style="color:var(--amber)">más de S/ 730 millones anuales</strong>.</p>
      </div>
    </div>
  </div>
</section>

<!-- SOLUCIÓN PREVIEW -->
<section class="solution-preview" id="solucion">
  <div class="section-inner">
    <div class="section-label">02 — La Solución</div>
    <h2>Un sistema que cierra<br>el ciclo <span>de extremo a extremo</span></h2>

    <div class="solution-cols">
      <div>
        <p class="lead" style="margin-bottom:36px">Diseñamos un ecosistema multiempresarial de cuatro fases que transforma el plástico que los vecinos desechan en materia prima industrial certificada, apta para ingresar al proceso productivo de Alonso dentro del límite legal del 30%.</p>

        <ul class="solution-list">
          <li>
            <div class="sol-icon">📦</div>
            <div class="sol-text">
              <h4>5 puntos de acopio comunitarios con código QR</h4>
              <p>Contenedores codificados por tipo de resina (PET / HDPE / PP) en el colegio y el barrio, con imágenes didácticas. Cada depósito se registra digitalmente desde el navegador del celular — sin descargar ninguna aplicación.</p>
            </div>
          </li>
          <li>
            <div class="sol-icon">⚙️</div>
            <div class="sol-text">
              <h4>Clasificación profesional por recicladores formalizados</h4>
              <p>Dos clasificadores del barrio procesan el material con una eficiencia de 25–35 kg/hora — siete veces más productivo que la búsqueda en calle (3–5 kg/hora). El material se lava, seca y pesa antes de registrarse.</p>
            </div>
          </li>
          <li>
            <div class="sol-icon">🏭</div>
            <div class="sol-text">
              <h4>Procesamiento industrial a través de Recicloplas Perú</h4>
              <p>Empresa fundada en 2013, filial de Pamolsa. Procesó más de 9,000 toneladas de PET en 2023. Convierte el plástico clasificado en escama PET de grado industrial con viscosidad intrínseca ≥ 0.80 dl/g.</p>
            </div>
          </li>
          <li>
            <div class="sol-icon">📊</div>
            <div class="sol-text">
              <h4>Panel digital de control del 30% legal</h4>
              <p>Panel Google Sheets que calcula en tiempo real el porcentaje de reciclado en el lote de producción de Alonso, verificando el cumplimiento de la Ley N° 30884 y generando informes mensuales automáticos.</p>
            </div>
          </li>
        </ul>

        <div class="science-box">
          <div class="sci-label">Flujo completo — de la calle a la planta</div>
          <p><strong>Vecino desecha plástico</strong> → deposita en contenedor QR → <strong>App registra el acopio</strong> → clasificador procesa (lava, seca, pesa) → <strong>Panel calcula % legal</strong> → lote va a Recicloplas → escama PET industrial → <strong>Alonso incorpora al 30% de su producción</strong> → menos plástico en la comunidad + menor costo de materia prima para la empresa.</p>
        </div>
      </div>

      <div class="metric-grid">
        <div class="metric-card fade-up">
          <span class="m-num" data-target="256" data-suffix=" kg">0 kg</span>
          <div class="m-label">Captura mes 1</div>
          <div class="m-sub">200 familias × 0.4 kg/sem × 4 semanas − 20% rechazo</div>
        </div>
        <div class="metric-card fade-up">
          <span class="m-num" data-target="600" data-suffix=" kg">0 kg</span>
          <div class="m-label">Captura mes 6</div>
          <div class="m-sub">+134% crecimiento con 500 familias activas y 8 puntos</div>
        </div>
        <div class="metric-card fade-up">
          <span class="m-num">S/ 13</span>
          <div class="m-label">Inversión inicial</div>
          <div class="m-sub">5 QR (S/5) + etiquetas (S/8). Panel: gratuito.</div>
        </div>
        <div class="metric-card fade-up">
          <span class="m-num" data-target="30" data-suffix="%">0%</span>
          <div class="m-label">Cupo legal utilizado</div>
          <div class="m-sub">Meta: maximizar el % permitido por Ley N° 30884</div>
        </div>
        <div class="metric-card fade-up">
          <span class="m-num">266</span>
          <div class="m-label">Árboles equivalentes/año</div>
          <div class="m-sub">En CO₂ evitado: 5,832 kg CO₂eq/año (IPCC, 2021)</div>
        </div>
        <div class="metric-card fade-up">
          <span class="m-num">−42%</span>
          <div class="m-label">Ahorro en materia prima</div>
          <div class="m-sub">S/ 3.20/kg (escama) vs S/ 5.50/kg (virgen)</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FASES -->
<section class="phases" id="fases">
  <div class="section-inner">
    <div class="section-label">03 — Arquitectura del Sistema</div>
    <h2>Cuatro fases. <span>Un ecosistema completo.</span></h2>
    <p class="lead">Cada fase está diseñada para ser autosuficiente, medible y escalable. El sistema funciona como una cadena de valor donde cada eslabón agrega calidad, trazabilidad y valor económico al material.</p>

    <div class="phase-tabs">
      <button class="phase-tab active" onclick="showPhase(0)">
        <span class="tab-num">FASE 01</span>
        Recolección QR
      </button>
      <button class="phase-tab" onclick="showPhase(1)">
        <span class="tab-num">FASE 02</span>
        Clasificación
      </button>
      <button class="phase-tab" onclick="showPhase(2)">
        <span class="tab-num">FASE 03</span>
        Procesamiento
      </button>
      <button class="phase-tab" onclick="showPhase(3)">
        <span class="tab-num">FASE 04</span>
        Distribución 30%
      </button>
    </div>

    <!-- FASE 1 -->
    <div class="phase-content active" id="phase-0">
      <div class="phase-layout">
        <div>
          <div class="phase-header">
            <span class="ph-num">FASE 01 — RECOLECCIÓN</span>
            <h3>Captura comunitaria con <span>registro tecnológico QR</span></h3>
            <p class="ph-desc">El primer eslabón del sistema transforma a los vecinos en proveedores activos de materia prima. La tecnología QR elimina la fricción del registro manual y el sistema de puntos genera adherencia conductual sostenida — el mismo principio que utilizan programas como <em>Reciclos</em> en España o <em>Trashure</em> en Perú, adaptado al contexto barrial con costo cero.</p>
          </div>
          <ul class="step-list">
            <li class="step-item">
              <div class="step-num">1</div>
              <div class="step-body">
                <h4>Instalación de 5 puntos de acopio codificados</h4>
                <p>Cada contenedor acepta un único tipo de resina identificado por color e imagen didáctica: <strong>Verde = PET ♻1</strong> (botellas de agua y gaseosa), <strong>Azul = HDPE ♻2</strong> (galones, detergente, shampoo), <strong>Amarillo = PP ♻5</strong> (tapas, envases de yogur). La codificación visual elimina el error de clasificación en la fuente sin requerir conocimientos técnicos previos.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">2</div>
              <div class="step-body">
                <h4>Registro QR desde el navegador del celular</h4>
                <p>Un código QR impreso y plastificado (costo: S/ 1 por unidad) vinculado a un formulario en Google Forms. Al escanearlo, el vecino registra el tipo y la cantidad aproximada depositada. El sistema acumula datos por punto de acopio, generando un mapa de calor semanal que orienta el esfuerzo de recolección hacia los contenedores con mayor volumen. <strong>Sin descarga, sin registro de cuenta, sin fricción.</strong></p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">3</div>
              <div class="step-body">
                <h4>Sistema de puntos canjeables: fidelización ambiental</h4>
                <p>Cada registro QR acumula puntos equivalentes a <strong>S/ 2 de descuento</strong> en la bodega del barrio participante. Este mecanismo aplica el principio de <em>refuerzo positivo variable</em> (Skinner, 1938) para generar comportamiento repetido: el vecino no recibe dinero directamente, sino un beneficio diferido en un establecimiento de confianza. La participación crece orgánicamente sin costo fijo adicional.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">4</div>
              <div class="step-body">
                <h4>Campaña de activación comunitaria</h4>
                <p>Difusión por WhatsApp vecinal, carteles físicos en contenedores y charlas de 10 minutos en el colegio. La campaña explica tres mensajes clave: qué plásticos se aceptan, cómo usar el QR y cómo canjear los puntos. La sencillez del mensaje reduce la curva de adopción y maximiza la tasa de participación desde la primera semana.</p>
              </div>
            </li>
          </ul>
          <div class="science-box">
            <div class="sci-label">Fundamento científico — separación por densidad</div>
            <p>Las tres resinas tienen densidades distintas: <strong>PET = 1.38 g/cm³</strong>, <strong>HDPE = 0.96 g/cm³</strong>, <strong>PP = 0.91 g/cm³</strong>. Esta diferencia permite separación física por flotación en agua (método <em>sink-float</em>), validando que la clasificación visual en contenedor es redundantemente verificable con agua — sin equipamiento adicional.</p>
          </div>
        </div>
        <div class="phase-data-panel">
          <div class="data-card">
            <h4>Matemática del flujo — Mes 1</h4>
            <div class="data-row"><span class="dr-label">Familias participantes</span><span class="dr-val">200</span></div>
            <div class="data-row"><span class="dr-label">Aporte por familia/semana</span><span class="dr-val">0.40 kg</span></div>
            <div class="data-row"><span class="dr-label">Total bruto semanal</span><span class="dr-val">80 kg</span></div>
            <div class="data-row"><span class="dr-label">Tasa de rechazo (meta)</span><span class="dr-val amber">&lt; 20%</span></div>
            <div class="data-row"><span class="dr-label">Material útil/semana</span><span class="dr-val green">64 kg</span></div>
            <div class="data-row"><span class="dr-label">Material útil/mes</span><span class="dr-val green">256 kg</span></div>
            <div class="data-row"><span class="dr-label">Distribución PET (60%)</span><span class="dr-val">154 kg</span></div>
            <div class="data-row"><span class="dr-label">Distribución HDPE (30%)</span><span class="dr-val">77 kg</span></div>
            <div class="data-row"><span class="dr-label">Distribución PP (10%)</span><span class="dr-val">25 kg</span></div>
          </div>
          <div class="data-card">
            <h4>Inversión inicial — única vez</h4>
            <div class="data-row"><span class="dr-label">5 códigos QR plastificados</span><span class="dr-val">S/ 5.00</span></div>
            <div class="data-row"><span class="dr-label">Etiquetas didácticas</span><span class="dr-val">S/ 8.00</span></div>
            <div class="data-row"><span class="dr-label">Contenedores (donados)</span><span class="dr-val green">S/ 0.00</span></div>
            <div class="data-row"><span class="dr-label">Panel Google Sheets</span><span class="dr-val green">S/ 0.00</span></div>
            <div class="data-row"><span class="dr-label" style="font-weight:700; color:var(--text)">TOTAL INVERSIÓN</span><span class="dr-val green" style="font-size:16px">S/ 13.00</span></div>
          </div>
          <div class="data-card">
            <h4>Proyección de crecimiento</h4>
            <div class="bar-chart">
              <div class="bar-row">
                <div class="bar-label"><span>Mes 1 — 200 familias</span><span style="color:var(--green)">256 kg</span></div>
                <div class="bar-track"><div class="bar-fill" style="width:43%"></div></div>
              </div>
              <div class="bar-row">
                <div class="bar-label"><span>Mes 3 — 350 familias</span><span style="color:var(--green)">400 kg</span></div>
                <div class="bar-track"><div class="bar-fill" style="width:67%"></div></div>
              </div>
              <div class="bar-row">
                <div class="bar-label"><span>Mes 6 — 500 familias</span><span style="color:var(--green)">600 kg</span></div>
                <div class="bar-track"><div class="bar-fill" style="width:100%"></div></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- FASE 2 -->
    <div class="phase-content" id="phase-1">
      <div class="phase-layout">
        <div>
          <div class="phase-header">
            <span class="ph-num">FASE 02 — CLASIFICACIÓN Y CONTROL</span>
            <h3>Procesamiento manual con <span>control digital en tiempo real</span></h3>
            <p class="ph-desc">La segunda fase convierte el material acopiado en un insumo de calidad industrial certificada. Dos clasificadores formalizados del propio barrio ejecutan un proceso de cuatro etapas — inspección, separación, lavado y pesaje — mientras el panel digital calcula automáticamente el porcentaje legal disponible para la planta de Alonso.</p>
          </div>
          <ul class="step-list">
            <li class="step-item">
              <div class="step-num">1</div>
              <div class="step-body">
                <h4>Formalización de 2 clasificadores del barrio</h4>
                <p>Son recicladores informales que ya conocen el material. Su nuevo rol no es buscar plástico en la calle — una actividad de rendimiento muy bajo (3–5 kg/hora) — sino procesar el material que la comunidad ya trajo: <strong>7 veces más eficiente</strong>. Trabajan por hora según el volumen de material disponible, sin costo fijo garantizado para el sistema.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">2</div>
              <div class="step-body">
                <h4>Protocolo de clasificación y limpieza</h4>
                <p>Proceso secuencial: <strong>(a) Inspección visual</strong> — separar por código de resina y descartar material muy contaminado; <strong>(b) Lavado</strong> con agua y detergente industrial para eliminar residuos orgánicos, adhesivos y contaminantes; <strong>(c) Secado</strong> al ambiente; <strong>(d) Pesaje</strong> por tipo en báscula. El lavado es crítico: la norma EFSA 2011 exige eliminación de contaminantes orgánicos antes del reprocesamiento.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">3</div>
              <div class="step-body">
                <h4>Registro digital en panel Google Sheets</h4>
                <p>Al terminar cada turno, el clasificador registra cuatro campos: tipo de resina, kilos pesados, fecha y observaciones. El panel ejecuta automáticamente tres cálculos: <strong>(1)</strong> total de kg disponibles para entregar a Recicloplas esa semana; <strong>(2)</strong> porcentaje que representa en el lote de Alonso (verificando ≤ 30%); <strong>(3)</strong> ingreso proyectado por tipo. Cuando el lote supera 60 kg, el panel genera una alerta de entrega.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">4</div>
              <div class="step-body">
                <h4>Control del porcentaje legal en tiempo real</h4>
                <p>La fórmula regulatoria central del sistema: <code style="background:var(--bg2); padding:2px 8px; border-radius:4px; font-family:var(--mono); font-size:12px; color:var(--green)">% = (kg_reciclado / kg_totales_lote) × 100 ≤ 30%</code>. Si el resultado supera el umbral legal, el panel suspende la alerta de entrega y avisa al equipo. Este mecanismo protege a Alonso de un incumplimiento normativo y documenta el cumplimiento mensual para auditorías.</p>
              </div>
            </li>
          </ul>
          <div class="science-box">
            <div class="sci-label">Ejemplo real — Semana 2, Mes 1</div>
            <p>
              PET limpio: <strong>38 kg × S/ 1.00/kg = S/ 38.00</strong><br>
              HDPE limpio: <strong>17 kg × S/ 0.60/kg = S/ 10.20</strong><br>
              PP limpio: <strong>7 kg × S/ 0.50/kg = S/ 3.50</strong><br>
              <br>
              Total semana 2: <strong>62 kg · Ingreso: S/ 51.70</strong><br>
              Panel calcula: 62 kg ÷ lote Alonso × 100 = X% → verifica ≤ 30%<br>
              Resultado: <strong style="color:var(--green)">ALERTA — LISTO PARA ENTREGA A RECICLOPLAS</strong>
            </p>
          </div>
        </div>
        <div class="phase-data-panel">
          <div class="data-card">
            <h4>Eficiencia operativa comparada</h4>
            <div class="data-row"><span class="dr-label">Reciclador en calle</span><span class="dr-val amber">3–5 kg/hora</span></div>
            <div class="data-row"><span class="dr-label">Clasificador en contenedor</span><span class="dr-val green">25–35 kg/hora</span></div>
            <div class="data-row"><span class="dr-label">Factor de eficiencia</span><span class="dr-val green">×7 veces mayor</span></div>
            <div class="data-row"><span class="dr-label">Horas necesarias Mes 1</span><span class="dr-val">2.5 h/sem por clasif.</span></div>
            <div class="data-row"><span class="dr-label">Total horas/mes entre 2</span><span class="dr-val">12 horas</span></div>
          </div>
          <div class="data-card">
            <h4>Remuneración por mes</h4>
            <div class="data-row"><span class="dr-label">Tarifa hora</span><span class="dr-val">S/ 6.00/h</span></div>
            <div class="data-row"><span class="dr-label">Mes 1 — 12 h totales</span><span class="dr-val green">S/ 72/mes</span></div>
            <div class="data-row"><span class="dr-label">Mes 3 — 24 h totales</span><span class="dr-val green">S/ 144/mes</span></div>
            <div class="data-row"><span class="dr-label">Mes 6 — 36 h totales</span><span class="dr-val green">S/ 216/mes</span></div>
            <div class="data-row" style="border-top:1px solid var(--border); padding-top:10px; margin-top:4px">
              <span class="dr-label" style="font-size:12px; color:var(--text3)">El costo crece junto con los ingresos.<br>Nunca supera lo que genera.</span>
            </div>
          </div>
          <div class="data-card">
            <h4>Precios Recicloplas (Lima 2024–25)</h4>
            <div class="bar-chart">
              <div class="bar-row">
                <div class="bar-label"><span>PET limpio</span><span style="color:var(--green)">S/ 1.00/kg</span></div>
                <div class="bar-track"><div class="bar-fill" style="width:91%"></div></div>
              </div>
              <div class="bar-row">
                <div class="bar-label"><span>HDPE limpio</span><span style="color:var(--green)">S/ 0.60/kg</span></div>
                <div class="bar-track"><div class="bar-fill" style="width:55%"></div></div>
              </div>
              <div class="bar-row">
                <div class="bar-label"><span>PP limpio</span><span style="color:var(--green)">S/ 0.50/kg</span></div>
                <div class="bar-track"><div class="bar-fill" style="width:45%"></div></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- FASE 3 -->
    <div class="phase-content" id="phase-2">
      <div class="phase-layout">
        <div>
          <div class="phase-header">
            <span class="ph-num">FASE 03 — PROCESAMIENTO INDUSTRIAL</span>
            <h3>Recicloplas Perú convierte el plástico<br>en <span>escama de grado industrial</span></h3>
            <p class="ph-desc">Recicloplas Perú es la empresa puente que transforma el plástico limpio y clasificado del colegio en materia prima con estándares industriales. Fundada en 2013 como filial de Pamolsa (Peruana de Moldeados S.A.), procesó más de 9,000 toneladas de PET en 2023 y opera con una red de más de 700 recicladores en Lima Metropolitana. El colegio se suma como un nodo proveedor más de esa red — sin costo adicional para ninguna de las partes.</p>
          </div>
          <ul class="step-list">
            <li class="step-item">
              <div class="step-num">1</div>
              <div class="step-body">
                <h4>Generación de ficha digital de lote</h4>
                <p>El panel Google Sheets genera automáticamente una ficha de entrega con los datos del lote: tipo de resina, kilogramos por tipo, fecha de clasificación y turno del clasificador responsable. Recicloplas recibe esta ficha antes del recojo para preparar la recepción. Este mecanismo de trazabilidad digital diferencia al colegio de los proveedores informales y construye confianza institucional.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">2</div>
              <div class="step-body">
                <h4>Recojo semanal con umbral mínimo de 60 kg</h4>
                <p>Recicloplas recoge el material cuando el lote acumulado supera 60 kg — umbral que el sistema alcanza en la semana 2 del primer mes de operación. El transporte corre por cuenta de Recicloplas como parte de la relación proveedor-procesador. El equipo IP coordina la logística vía el mismo panel digital que gestiona el registro.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">3</div>
              <div class="step-body">
                <h4>Proceso industrial: trituración, lavado térmico y secado</h4>
                <p>La planta de Recicloplas ejecuta cuatro etapas: <strong>(a) Trituración mecánica</strong> hasta granulado de tamaño controlado; <strong>(b) Lavado a 85–90°C</strong> según norma EFSA 2011, que elimina contaminantes orgánicos, adhesivos y residuos de envasado; <strong>(c) Secado centrífugo</strong>; <strong>(d) Control de viscosidad intrínseca</strong> — el indicador técnico que certifica la aptitud del material para uso industrial.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">4</div>
              <div class="step-body">
                <h4>Producción de escama PET de grado industrial</h4>
                <p>El producto final es escama PET con <strong>viscosidad intrínseca ≥ 0.80 dl/g</strong> — el estándar que certifica que el material puede procesarse sin degradar las propiedades mecánicas del producto final. El mínimo para uso en envases es 0.72 dl/g; Recicloplas entrega consistentemente por encima de ese umbral, lo que lo hace directamente compatible con el proceso de Alonso.</p>
              </div>
            </li>
          </ul>
          <div class="science-box">
            <div class="sci-label">Química del PET reciclado — por qué el lavado térmico es indispensable</div>
            <p>El <span class="sci-tooltip" data-tip="[C₁₀H₈O₄]ₙ. La viscosidad intrínseca (IV) mide la longitud de las cadenas poliméricas. Cada ciclo de reciclaje reduce ligeramente el IV por hidrólisis y termólisis.">PET [C₁₀H₈O₄]ₙ</span> tiene Tg = 76°C y Tf = 260°C. A 85–90°C el lavado térmico elimina contaminantes sin iniciar la fusión del polímero. La viscosidad intrínseca (IV ≥ 0.72 dl/g para aplicaciones de envasado) se mide mediante viscosimetría capilar (norma ISO 1628-5). Una IV menor indica degradación de la cadena polimérica y pérdida de propiedades mecánicas: <strong>resistencia, rigidez y transparencia.</strong></p>
          </div>
        </div>
        <div class="phase-data-panel">
          <div class="data-card">
            <h4>Cadena de valor económico</h4>
            <div class="data-row"><span class="dr-label">Colegio → Recicloplas (PET)</span><span class="dr-val green">S/ 1.00/kg</span></div>
            <div class="data-row"><span class="dr-label">Colegio → Recicloplas (HDPE)</span><span class="dr-val green">S/ 0.60/kg</span></div>
            <div class="data-row"><span class="dr-label">Colegio → Recicloplas (PP)</span><span class="dr-val green">S/ 0.50/kg</span></div>
            <div class="data-row"><span class="dr-label">Recicloplas → Mathiessen (escama PET)</span><span class="dr-val">S/ 3.20/kg</span></div>
            <div class="data-row"><span class="dr-label">Margen de Recicloplas</span><span class="dr-val">+S/ 2.20/kg</span></div>
            <div class="data-row"><span class="dr-label">Plástico virgen referencia</span><span class="dr-val amber">S/ 5.50/kg</span></div>
            <div class="data-row"><span class="dr-label">Ahorro para Mathiessen</span><span class="dr-val green">−S/ 2.30/kg (−42%)</span></div>
          </div>
          <div class="data-card">
            <h4>Estándares técnicos PET</h4>
            <div class="data-row"><span class="dr-label">Fórmula química</span><span class="dr-val">[C₁₀H₈O₄]ₙ</span></div>
            <div class="data-row"><span class="dr-label">Temp. transición vítrea (Tg)</span><span class="dr-val">76°C</span></div>
            <div class="data-row"><span class="dr-label">Temp. de fusión (Tf)</span><span class="dr-val">260°C</span></div>
            <div class="data-row"><span class="dr-label">IV mínima — envases</span><span class="dr-val">0.72 dl/g</span></div>
            <div class="data-row"><span class="dr-label">IV Recicloplas (entregado)</span><span class="dr-val green">≥ 0.80 dl/g</span></div>
            <div class="data-row"><span class="dr-label">T° lavado industrial</span><span class="dr-val">85–90°C</span></div>
            <div class="data-row"><span class="dr-label">Norma lavado</span><span class="dr-val">EFSA 2011</span></div>
          </div>
          <div class="data-card">
            <h4>Escala Recicloplas Perú</h4>
            <div class="data-row"><span class="dr-label">Fundación</span><span class="dr-val">2013</span></div>
            <div class="data-row"><span class="dr-label">Casa matriz</span><span class="dr-val">Pamolsa S.A.</span></div>
            <div class="data-row"><span class="dr-label">PET procesado (2023)</span><span class="dr-val green">9,000+ toneladas</span></div>
            <div class="data-row"><span class="dr-label">Recicladores en red</span><span class="dr-val">700+</span></div>
            <div class="data-row"><span class="dr-label">Costo de unirse</span><span class="dr-val green">S/ 0.00</span></div>
          </div>
        </div>
      </div>
    </div>

    <!-- FASE 4 -->
    <div class="phase-content" id="phase-3">
      <div class="phase-layout">
        <div>
          <div class="phase-header">
            <span class="ph-num">FASE 04 — DISTRIBUCIÓN REGULADA</span>
            <h3>El 30% legal entra a producción<br>en <span>planta Grupo Mathiessen</span></h3>
            <p class="ph-desc">La fase final es donde el sistema cumple su promesa empresarial. La escama PET industrial de Recicloplas ingresa como materia prima en la planta de Grupo Mathiessen, siendo computada dentro del cupo del 30% que permite la Ley N° 30884. El panel digital documenta cada lote, garantizando el cumplimiento normativo y generando informes mensuales para auditoría interna y reportes ESG de la empresa.</p>
          </div>
          <ul class="step-list">
            <li class="step-item">
              <div class="step-num">1</div>
              <div class="step-body">
                <h4>Marco legal: Ley N° 30884 (Perú, vigente 2018)</h4>
                <p>La <em>Ley que Regula el Plástico de Un Solo Uso</em> establece que las empresas de resinas plásticas pueden incorporar hasta el <strong>30% de plástico reciclado post-consumo</strong> como materia prima en su proceso productivo, siempre que el material cumpla estándares mínimos de clasificación y limpieza según las normas técnicas sectoriales. Alonso cumple todos los requisitos de calidad con la escama de Recicloplas. El único problema era el suministro. <strong>El sistema lo resuelve.</strong></p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">2</div>
              <div class="step-body">
                <h4>Control del porcentaje con panel digital</h4>
                <p>El mismo panel Google Sheets que gestiona la clasificación calcula el porcentaje en el lote de Alonso. La fórmula: <code style="background:var(--bg2); padding:2px 8px; border-radius:4px; font-family:var(--mono); font-size:12px; color:var(--green)">% = (kg_escama_recicloplas / kg_totales_lote) × 100</code>. Si el resultado supera 30%, el sistema retiene el excedente para el siguiente lote. Si está dentro del umbral, genera la orden de uso. El sistema nunca expone a Alonso a un incumplimiento regulatorio.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">3</div>
              <div class="step-body">
                <h4>Informe mensual automático para Mathiessen</h4>
                <p>Al cierre de cada mes, el panel genera un informe con tres métricas para cada actor: para el colegio, los kg recolectados y el ingreso generado; para Alonso, los kg de materia prima reciclada incorporados y el porcentaje del total de producción; para el equipo IP, el indicador de cumplimiento normativo y el progreso hacia las metas. La reunión mensual entre el equipo IP y Alonso valida los números y ajusta el volumen para el mes siguiente.</p>
              </div>
            </li>
            <li class="step-item">
              <div class="step-num">4</div>
              <div class="step-body">
                <h4>Beneficio económico directo para Grupo Mathiessen</h4>
                <p>Cada kilogramo de escama PET de Recicloplas (S/ 3.20/kg) que reemplaza plástico virgen (S/ 5.50/kg) genera un ahorro de <strong>S/ 2.30/kg — una reducción del 42% en el costo de esa fracción de materia prima</strong>. Con 256 kg en el Mes 1 y 600 kg en el Mes 6, el ahorro proyectado para Alonso oscila entre <strong>S/ 589 y S/ 1,380 mensuales</strong>, sin contar el valor de cumplimiento regulatorio y el beneficio de comunicación ESG corporativa.</p>
              </div>
            </li>
          </ul>
          <div class="science-box">
            <div class="sci-label">Huella de carbono — argumento ambiental para el reporte ESG</div>
            <p>Producir 1 kg de PET virgen genera <strong>3.4 kg de CO₂ equivalente</strong> (Franklin Associates, 2011). El PET reciclado genera <strong>1.5 kg CO₂eq/kg</strong> — una reducción del <strong>56% en emisiones</strong>. Con 256 kg/mes de material reciclado incorporado: <strong>256 kg × 1.9 kg CO₂ ahorrado = 486 kg CO₂eq evitados por mes</strong>. Proyectado a un año: <strong>5,832 kg CO₂eq</strong> — equivalente a plantar aproximadamente <strong>266 árboles por año</strong> (1 árbol absorbe ~21.9 kg CO₂/año, IPCC 2021).</p>
          </div>
        </div>
        <div class="phase-data-panel">
          <div class="data-card">
            <h4>Ahorro Grupo Mathiessen por mes</h4>
            <div class="formula-box">
              <div>Ahorro = kg_recic × (S/5.50 − S/3.20)</div>
              <div>Ahorro = kg_recic × <strong>S/ 2.30/kg</strong></div>
              <br>
              <div class="comment">Mes 1: 256 kg × 2.30 = S/ 588.80</div>
              <div class="comment">Mes 3: 400 kg × 2.30 = S/ 920.00</div>
              <div class="comment">Mes 6: 600 kg × 2.30 = S/ 1,380.00</div>
              <div class="comment">Año 1 estimado:     ≈ S/ 8,532</div>
            </div>
          </div>
          <div class="data-card">
            <h4>Marco normativo</h4>
            <div class="data-row"><span class="dr-label">Ley aplicable</span><span class="dr-val">N° 30884</span></div>
            <div class="data-row"><span class="dr-label">Vigencia</span><span class="dr-val">Perú, desde 2018</span></div>
            <div class="data-row"><span class="dr-label">Cupo máximo reciclado</span><span class="dr-val green">30%</span></div>
            <div class="data-row"><span class="dr-label">Cupo actual Mathiessen</span><span class="dr-val amber">0%</span></div>
            <div class="data-row"><span class="dr-label">Cupo aprovechado c/ sistema</span><span class="dr-val green">hasta 30%</span></div>
            <div class="data-row"><span class="dr-label">Condición de calidad</span><span class="dr-val">cumplida con Recicloplas</span></div>
          </div>
          <div class="data-card">
            <h4>Impacto CO₂ acumulado</h4>
            <div class="data-row"><span class="dr-label">PET virgen — CO₂eq/kg</span><span class="dr-val amber">3.4 kg</span></div>
            <div class="data-row"><span class="dr-label">PET reciclado — CO₂eq/kg</span><span class="dr-val green">1.5 kg</span></div>
            <div class="data-row"><span class="dr-label">Reducción por kg</span><span class="dr-val green">−1.9 kg CO₂eq</span></div>
            <div class="data-row"><span class="dr-label">Mes 1: CO₂ evitado</span><span class="dr-val green">486 kg CO₂eq</span></div>
            <div class="data-row"><span class="dr-label">Año 1: CO₂ evitado</span><span class="dr-val green">5,832 kg CO₂eq</span></div>
            <div class="data-row"><span class="dr-label">Equivalencia forestal</span><span class="dr-val green">~266 árboles/año</span></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CALCULADORA INTERACTIVA -->
<section class="calc-section" id="calculadora">
  <div class="section-inner">
    <div class="section-label">04 — Simulador del Sistema</div>
    <h2>Calcule el impacto<br><span>en su propio escenario</span></h2>
    <p class="lead">Ajuste los parámetros del sistema y visualice en tiempo real el retorno económico, el impacto ambiental y la viabilidad financiera de implementar el modelo en cualquier escala.</p>

    <div class="calc-box fade-up">
      <h3>Simulador de impacto — Sistema Porcentual de Reciclado</h3>
      <p class="calc-sub">Modifique los parámetros de entrada para ver los resultados proyectados al mes.</p>
      <div class="calc-inputs">
        <div class="calc-field">
          <label>Familias participantes</label>
          <input type="range" min="50" max="1000" value="200" id="calc-familias" oninput="calcUpdate()">
          <span class="range-val" id="val-familias">200 familias</span>
        </div>
        <div class="calc-field">
          <label>Aporte promedio por familia/semana (kg)</label>
          <input type="range" min="0.1" max="1.5" step="0.1" value="0.4" id="calc-aporte" oninput="calcUpdate()">
          <span class="range-val" id="val-aporte">0.4 kg/semana</span>
        </div>
        <div class="calc-field">
          <label>Tasa de rechazo del material (%)</label>
          <input type="range" min="5" max="40" value="20" id="calc-rechazo" oninput="calcUpdate()">
          <span class="range-val" id="val-rechazo">20% rechazo</span>
        </div>
        <div class="calc-field">
          <label>Precio PET promedio (S//kg)</label>
          <input type="range" min="0.7" max="1.3" step="0.05" value="1.0" id="calc-precio" oninput="calcUpdate()">
          <span class="range-val" id="val-precio">S/ 1.00/kg</span>
        </div>
      </div>
      <div class="calc-results">
        <div class="calc-result">
          <span class="cr-val" id="cr-kg">0</span>
          <span class="cr-label">kg útiles/mes</span>
        </div>
        <div class="calc-result">
          <span class="cr-val" id="cr-ingreso">S/ 0</span>
          <span class="cr-label">ingreso bruto/mes</span>
        </div>
        <div class="calc-result">
          <span class="cr-val" id="cr-neto">S/ 0</span>
          <span class="cr-label">beneficio neto/mes</span>
        </div>
        <div class="calc-result">
          <span class="cr-val" id="cr-co2">0</span>
          <span class="cr-label">kg CO₂eq evitados/mes</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FINANCIERO -->
<section class="financials" id="financiero">
  <div class="section-inner">
    <div class="section-label">05 — Viabilidad Financiera</div>
    <h2>Rentable desde<br><span>el primer mes de operación</span></h2>
    <p class="lead">El sistema está diseñado para generar beneficio neto sin donaciones, subsidios ni inversión en maquinaria. Todos los precios han sido verificados en el mercado de Lima 2024–2025. Los costos variables crecen proporcionalmente a los ingresos, lo que garantiza que el margen positivo se mantiene en todo el rango de escala.</p>

    <div class="finance-timeline fade-up">
      <div class="finance-card">
        <div class="f-month">MES 01 — ARRANQUE</div>
        <div class="f-kg">256 kg</div>
        <div class="f-kg-label">plástico procesado y entregado</div>
        <div class="f-row"><span class="fr-l">PET — 154 kg × S/ 1.00</span><span class="fr-v inc">S/ 154.00</span></div>
        <div class="f-row"><span class="fr-l">HDPE — 77 kg × S/ 0.60</span><span class="fr-v inc">S/ 46.20</span></div>
        <div class="f-row"><span class="fr-l">PP — 25 kg × S/ 0.50</span><span class="fr-v inc">S/ 12.50</span></div>
        <div class="f-divider"></div>
        <div class="f-row"><span class="fr-l">Clasificadores (12 h)</span><span class="fr-v exp">−S/ 72.00</span></div>
        <div class="f-row"><span class="fr-l">Insumos (guantes, deterg.)</span><span class="fr-v exp">−S/ 35.00</span></div>
        <div class="f-row"><span class="fr-l">Transporte (4 viajes)</span><span class="fr-v exp">−S/ 60.00</span></div>
        <div class="f-row"><span class="fr-l">Folletos (50 unidades)</span><span class="fr-v exp">−S/ 15.00</span></div>
        <div class="f-divider"></div>
        <div class="f-net"><span class="fn-l">Beneficio neto</span><span class="fn-v">+S/ 30.70</span></div>
      </div>
      <div class="finance-card">
        <div class="f-month">MES 03 — CRECIMIENTO</div>
        <div class="f-kg">400 kg</div>
        <div class="f-kg-label">+56% vs. Mes 1 (350 familias)</div>
        <div class="f-row"><span class="fr-l">PET — 240 kg × S/ 1.00</span><span class="fr-v inc">S/ 240.00</span></div>
        <div class="f-row"><span class="fr-l">HDPE — 120 kg × S/ 0.60</span><span class="fr-v inc">S/ 72.00</span></div>
        <div class="f-row"><span class="fr-l">PP — 40 kg × S/ 0.50</span><span class="fr-v inc">S/ 20.00</span></div>
        <div class="f-divider"></div>
        <div class="f-row"><span class="fr-l">Clasificadores (24 h)</span><span class="fr-v exp">−S/ 144.00</span></div>
        <div class="f-row"><span class="fr-l">Insumos operativos</span><span class="fr-v exp">−S/ 38.00</span></div>
        <div class="f-row"><span class="fr-l">Transporte (5 viajes)</span><span class="fr-v exp">−S/ 75.00</span></div>
        <div class="f-row"><span class="fr-l">Comunicación comun.</span><span class="fr-v exp">−S/ 15.00</span></div>
        <div class="f-divider"></div>
        <div class="f-net"><span class="fn-l">Beneficio neto</span><span class="fn-v">+S/ 125.00</span></div>
      </div>
      <div class="finance-card highlight">
        <div class="f-month">MES 06 — CONSOLIDADO</div>
        <div class="f-kg">600 kg</div>
        <div class="f-kg-label">+134% vs. Mes 1 (500 familias)</div>
        <div class="f-row"><span class="fr-l">PET — 360 kg × S/ 1.00</span><span class="fr-v inc">S/ 360.00</span></div>
        <div class="f-row"><span class="fr-l">HDPE — 180 kg × S/ 0.60</span><span class="fr-v inc">S/ 108.00</span></div>
        <div class="f-row"><span class="fr-l">PP — 60 kg × S/ 0.50</span><span class="fr-v inc">S/ 30.00</span></div>
        <div class="f-divider"></div>
        <div class="f-row"><span class="fr-l">Clasificadores (36 h)</span><span class="fr-v exp">−S/ 216.00</span></div>
        <div class="f-row"><span class="fr-l">Insumos operativos</span><span class="fr-v exp">−S/ 42.00</span></div>
        <div class="f-row"><span class="fr-l">Transporte (6 viajes)</span><span class="fr-v exp">−S/ 90.00</span></div>
        <div class="f-row"><span class="fr-l">Comunicación comun.</span><span class="fr-v exp">−S/ 20.00</span></div>
        <div class="f-divider"></div>
        <div class="f-net"><span class="fn-l">Beneficio neto</span><span class="fn-v">+S/ 235.00</span></div>
      </div>
    </div>

    <div class="eq-line fade-up">
      <div class="eq-icon">⚖️</div>
      <div class="eq-text">
        <h4>Punto de equilibrio: 175 kg/mes de plástico clasificado y entregado</h4>
        <p>Con 5 puntos de acopio activos y 200 familias participando desde el Mes 1, el sistema supera este umbral con holgura. Esto significa que el riesgo financiero de no rentabilidad existe solo por debajo del 68% de la meta mínima — un escenario que el sistema de activación comunitaria está diseñado para evitar desde la primera semana.</p>
      </div>
    </div>
  </div>
</section>

<!-- ACTORES -->
<section id="actores" style="background:var(--bg3)">
  <div class="section-inner">
    <div class="section-label">06 — Ecosistema de Actores</div>
    <h2>Seis actores. <span>Un solo sistema.</span></h2>
    <p class="lead">La fortaleza del modelo es su carácter multiempresarial: cada actor tiene un incentivo claro y diferente para participar, y ninguno depende del altruismo de los demás. El sistema funciona porque es mutuamente beneficioso en términos económicos, normativos y sociales.</p>

    <div class="actors-grid fade-up">
      <div class="actor-card">
        <div class="actor-icon">🏘️</div>
        <h4>Vecinos y familias de la comunidad</h4>
        <p>Separan el plástico en casa y lo depositan en los contenedores del barrio. Opcionalmente escanean el QR para acumular puntos. Su motivación: ver menos plástico en su entorno y recibir descuentos reales en la bodega de barrio.</p>
        <span class="actor-tag">PROVEEDOR DE MATERIA PRIMA</span>
      </div>
      <div class="actor-card">
        <div class="actor-icon">👷</div>
        <h4>2 clasificadores del barrio</h4>
        <p>Recicladores informales formalizados con pago por hora (S/ 6/h). Reciben, inspeccionan, lavan, secan y pesan el material. Trabajan en el contenedor — no en calle — multiplicando su productividad por 7. Ganan entre S/ 72 y S/ 216 mensuales según el volumen disponible.</p>
        <span class="actor-tag">OPERADORES DE CLASIFICACIÓN</span>
      </div>
      <div class="actor-card">
        <div class="actor-icon">🎓</div>
        <h4>Equipo IP — alumnos Innova Schools</h4>
        <p>Administran la app QR, el panel Google Sheets y la coordinación logística con Recicloplas. Generan los informes mensuales y presentan resultados a Alonso. Roles asignados: Coordinador, Registrador Digital y Comunicador Comunitario.</p>
        <span class="actor-tag">GESTIÓN Y TECNOLOGÍA</span>
      </div>
      <div class="actor-card">
        <div class="actor-icon">🏭</div>
        <h4>Recicloplas Perú</h4>
        <p>Procesa industrialmente el material (triturado, lavado térmico, escama PET). Paga al colegio S/ 0.90–1.10/kg de PET limpio y vende la escama a S/ 3.20/kg. El colegio es un nodo proveedor adicional en su red existente de 700+ recicladores.</p>
        <span class="actor-tag">PROCESADOR INDUSTRIAL</span>
      </div>
      <div class="actor-card">
        <div class="actor-icon">🏢</div>
        <h4>Alonso Llimpe — Grupo Mathiessen</h4>
        <p>Recibe la escama PET y la incorpora como materia prima dentro del 30% legal. Ahorra S/ 2.30/kg (−42%) respecto al plástico virgen, cumple la Ley N° 30884 y fortalece su perfil ESG corporativo. Empresa activa en el Perú desde 1994.</p>
        <span class="actor-tag">BENEFICIARIO INDUSTRIAL</span>
      </div>
      <div class="actor-card">
        <div class="actor-icon">🏛️</div>
        <h4>Municipalidad (apoyo opcional)</h4>
        <p>Puede autorizar los puntos de acopio en espacios públicos y apoyar con materiales iniciales. Su incentivo: reducir el volumen de residuos sólidos en su jurisdicción sin costo operativo propio. Se coordina mediante carta formal del colegio al área de gestión ambiental.</p>
        <span class="actor-tag">HABILITADOR INSTITUCIONAL</span>
      </div>
    </div>
  </div>
</section>

<!-- IMPACTO -->
<section class="impact" id="impacto">
  <div class="section-inner">
    <div class="section-label">07 — Impacto Proyectado</div>
    <h2>Tres dimensiones<br>de <span>impacto verificable</span></h2>

    <div class="impact-cols fade-up">
      <div>
        <span class="impact-big" data-target="7" data-suffix="+ t">0 t</span>
        <h3 style="font-family:var(--display); font-size:22px; margin-bottom:16px">Plástico rescatado del entorno cada año</h3>
        <p class="impact-desc">Proyectando desde los 256 kg del Mes 1 hasta los 600 kg del Mes 6 y consolidando en operación estable, el sistema captura más de 7 toneladas de plástico por año que de otra forma terminarían en calles, ríos y rellenos sanitarios de Lima.</p>
        <ul class="impact-items">
          <li class="impact-item"><div class="ii-dot"></div><div class="ii-text"><strong>AMBIENTAL:</strong> 5,832 kg CO₂eq evitados al año. Reducción del 56% en emisiones por kg vs. producción virgen. Equivalente a plantar 266 árboles (IPCC, 2021).</div></li>
          <li class="impact-item"><div class="ii-dot"></div><div class="ii-text"><strong>ECONÓMICO:</strong> Beneficio neto para el sistema: de S/ 30.70 en Mes 1 a S/ 235.00 en Mes 6. Ahorro para Mathiessen: S/ 2.30/kg — hasta S/ 1,380/mes en Mes 6.</div></li>
          <li class="impact-item"><div class="ii-dot"></div><div class="ii-text"><strong>SOCIAL:</strong> 2 recicladores informales con trabajo organizado, pagado y formalizado. Ingresos de S/ 72 a S/ 216/mes según volumen. Sin trabajo fijo de alto riesgo en calle.</div></li>
          <li class="impact-item"><div class="ii-dot"></div><div class="ii-text"><strong>NORMATIVO:</strong> Mathiessen pasa de 0% a hasta 30% de aprovechamiento del cupo legal (Ley N° 30884). Documentación digital disponible para auditoría en todo momento.</div></li>
          <li class="impact-item"><div class="ii-dot"></div><div class="ii-text"><strong>TECNOLÓGICO:</strong> Panel digital y app QR que genera trazabilidad completa — desde el QR escaneado por el vecino hasta el porcentaje calculado en el lote de Alonso.</div></li>
        </ul>
      </div>
      <div>
        <div class="data-card" style="margin-bottom:16px">
          <h4>Tabla de métricas clave — Mes 1 → Mes 6</h4>
          <div class="data-row"><span class="dr-label">Plástico reciclado/mes</span><span class="dr-val">256 → 600 kg</span></div>
          <div class="data-row"><span class="dr-label">Familias activas</span><span class="dr-val">200 → 500</span></div>
          <div class="data-row"><span class="dr-label">Puntos de acopio</span><span class="dr-val">5 → 8</span></div>
          <div class="data-row"><span class="dr-label">Registros QR únicos/mes</span><span class="dr-val">~200 → ~500</span></div>
          <div class="data-row"><span class="dr-label">Tasa de rechazo</span><span class="dr-val amber">&lt; 20%</span></div>
          <div class="data-row"><span class="dr-label">% legal en planta Mathiessen</span><span class="dr-val green">0% → 30%</span></div>
          <div class="data-row"><span class="dr-label">Ingreso neto sistema/mes</span><span class="dr-val green">S/30.70 → S/235</span></div>
          <div class="data-row"><span class="dr-label">Ingreso clasificadores/mes</span><span class="dr-val green">S/72 → S/216</span></div>
          <div class="data-row"><span class="dr-label">Ahorro Mathiessen/mes</span><span class="dr-val green">S/589 → S/1,380</span></div>
          <div class="data-row"><span class="dr-label">CO₂eq evitado/mes</span><span class="dr-val green">486 → 1,140 kg</span></div>
        </div>
        <div class="science-box">
          <div class="sci-label">ODS alineados</div>
          <p><strong>ODS 12</strong> — Producción y consumo responsables: el sistema cierra el ciclo del plástico post-consumo.<br><strong>ODS 13</strong> — Acción por el clima: 5,832 kg CO₂eq evitados/año.<br><strong>ODS 8</strong> — Trabajo decente: 2 clasificadores formalizados con pago horario justo.<br><strong>ODS 17</strong> — Alianzas para lograr los objetivos: modelo multiempresarial replicable.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta-section">
  <div class="cta-inner fade-up">
    <div class="section-label" style="justify-content:center">08 — Objetivo Final</div>
    <h2>El sistema está listo<br><span>para operar</span></h2>
    <p>Presentamos a Alonso Llimpe un modelo funcional, prototipado y digitalmente documentado que garantiza un flujo constante, clasificado y trazable de plástico reciclado comunitario, ingresando como materia prima dentro del cupo del 30% que permite la Ley N° 30884 — reduciendo la contaminación plástica en la comunidad y los costos de materia prima del Grupo Mathiessen simultáneamente.</p>
    <div class="cta-pills">
      <div class="pill">♻ Ambiental: 7+ t/año</div>
      <div class="pill">💰 Económico: +S/235/mes en M6</div>
      <div class="pill">👷 Social: 2 empleos dignos</div>
      <div class="pill">📱 Tech: QR + Panel digital</div>
      <div class="pill">⚖ Legal: Ley N° 30884</div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="f-left">
    ♻ INNOVATION PROGRAM 2026 · INNOVA SCHOOLS · 3ER GRADO DE SECUNDARIA<br>
    Sesiones 1–12 completas · Fases Explore y Design · Versión Definitiva
  </div>
  <div class="f-right">
    Usuario: Alonso Llimpe — Grupo Mathiessen<br>
    Alianza estratégica: Recicloplas Perú
  </div>
</footer>

<script>
// Reading progress
window.addEventListener('scroll', () => {
  const s = document.documentElement;
  const p = (s.scrollTop / (s.scrollHeight - s.clientHeight)) * 100;
  document.getElementById('progress').style.width = p + '%';
});

// Counter animation
function animateCounter(el) {
  const target = parseFloat(el.dataset.target);
  const prefix = el.dataset.prefix || '';
  const suffix = el.dataset.suffix || '';
  const dur = 1800;
  const start = performance.now();
  const isDecimal = target % 1 !== 0;
  function step(now) {
    const t = Math.min((now - start) / dur, 1);
    const ease = 1 - Math.pow(1 - t, 3);
    const val = target * ease;
    el.textContent = prefix + (isDecimal ? val.toFixed(1) : Math.round(val)) + suffix;
    if (t < 1) requestAnimationFrame(step);
    else el.textContent = prefix + target + suffix;
  }
  requestAnimationFrame(step);
}

// Intersection observer
const io = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const el = entry.target;
      if (el.dataset.target) animateCounter(el);
      el.classList.add('visible');
      io.unobserve(el);
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('[data-target], .fade-up').forEach(el => io.observe(el));

// Bars animate on scroll
const barIO = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.querySelectorAll('.bar-fill').forEach(b => {
        const w = b.style.width;
        b.style.width = '0';
        setTimeout(() => b.style.width = w, 100);
      });
      barIO.unobserve(entry.target);
    }
  });
}, { threshold: 0.3 });
document.querySelectorAll('.bar-chart').forEach(el => barIO.observe(el));

// Phase tabs
function showPhase(i) {
  document.querySelectorAll('.phase-tab').forEach((t,j) => t.classList.toggle('active', i===j));
  document.querySelectorAll('.phase-content').forEach((c,j) => c.classList.toggle('active', i===j));
  // animate bars in the new panel
  const activePanel = document.getElementById('phase-' + i);
  if (activePanel) {
    activePanel.querySelectorAll('.bar-fill').forEach(b => {
      const w = b.style.width || b.getAttribute('style')?.match(/width:\s*([\d.]+%)/)?.[1];
      b.style.width = '0';
      setTimeout(() => { if(w) b.style.width = w; }, 80);
    });
    activePanel.querySelectorAll('[data-target]').forEach(el => {
      if (!el.classList.contains('visited')) {
        el.classList.add('visited');
        animateCounter(el);
      }
    });
  }
}

// Calculator
function calcUpdate() {
  const familias = parseInt(document.getElementById('calc-familias').value);
  const aporte = parseFloat(document.getElementById('calc-aporte').value);
  const rechazo = parseInt(document.getElementById('calc-rechazo').value) / 100;
  const precio = parseFloat(document.getElementById('calc-precio').value);

  document.getElementById('val-familias').textContent = familias + ' familias';
  document.getElementById('val-aporte').textContent = aporte.toFixed(1) + ' kg/semana';
  document.getElementById('val-rechazo').textContent = (rechazo*100).toFixed(0) + '% rechazo';
  document.getElementById('val-precio').textContent = 'S/ ' + precio.toFixed(2) + '/kg';

  const bruto = familias * aporte * 4;
  const util = bruto * (1 - rechazo);
  const pet = util * 0.6;
  const hdpe = util * 0.3;
  const pp = util * 0.1;
  const ingreso = (pet * precio) + (hdpe * precio * 0.6) + (pp * precio * 0.5);
  const horas = Math.ceil(util / 30);
  const gastos = (horas * 6) + 35 + (Math.ceil(util/60) * 15) + 15;
  const neto = ingreso - gastos;
  const co2 = util * 1.9;

  document.getElementById('cr-kg').textContent = Math.round(util) + ' kg';
  document.getElementById('cr-ingreso').textContent = 'S/ ' + ingreso.toFixed(2);
  document.getElementById('cr-neto').textContent = (neto >= 0 ? '+' : '') + 'S/ ' + neto.toFixed(2);
  document.getElementById('cr-neto').style.color = neto >= 0 ? 'var(--green)' : 'var(--red)';
  document.getElementById('cr-co2').textContent = Math.round(co2) + ' kg';
}
calcUpdate();

// Smooth nav
document.querySelectorAll('a[href^="#"]').forEach(a => {
  a.addEventListener('click', e => {
    e.preventDefault();
    const t = document.querySelector(a.getAttribute('href'));
    if (t) t.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
});
</script>
</body>
</html>
