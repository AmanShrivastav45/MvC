<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Model vs Code — System Design Document</title>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,300;0,400;0,600;0,700;1,300&family=DM+Sans:wght@300;400;500&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet"/>
<style>
:root {
  --navy:   #111827;
  --blue:   #2563EB;
  --blue-l: #EFF6FF;
  --blue-b: #BFDBFE;
  --teal:   #0D9488;
  --purple: #7C3AED;
  --amber:  #D97706;
  --red:    #DC2626;
  --green:  #059669;
  --gray1:  #F8FAFC;
  --gray2:  #F1F5F9;
  --gray3:  #E2E8F0;
  --gray4:  #CBD5E1;
  --gray5:  #94A3B8;
  --gray6:  #64748B;
  --gray7:  #475569;
  --gray8:  #334155;
  --text:   #0F172A;
  --body:   #1E293B;
  --paper:  #ffffff;
}

*{margin:0;padding:0;box-sizing:border-box;}

body {
  font-family: 'DM Sans', sans-serif;
  background: #F0F2F5;
  color: var(--body);
  font-size: 15px;
  line-height: 1.7;
  print-color-adjust: exact;
  -webkit-print-color-adjust: exact;
}

/* ── PAGE SHELL ── */
.page {
  max-width: 900px;
  margin: 40px auto;
  background: var(--paper);
  box-shadow: 0 4px 40px rgba(0,0,0,0.10);
}

@media print {
  body { background: white; }
  .page { margin: 0; box-shadow: none; max-width: 100%; }
  .no-print { display: none !important; }
}

/* ── NAV SIDEBAR ── */
.doc-layout { display: flex; }

.sidebar {
  width: 220px;
  flex-shrink: 0;
  background: var(--navy);
  min-height: 100vh;
  padding: 32px 0;
  position: sticky;
  top: 0;
  height: 100vh;
  overflow-y: auto;
}

.sidebar-logo {
  padding: 0 20px 24px;
  border-bottom: 1px solid rgba(255,255,255,0.08);
  margin-bottom: 20px;
}

.sidebar-logo-mark {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 4px;
}

.logo-dot {
  width: 8px; height: 8px;
  border-radius: 50%;
  background: var(--blue);
  flex-shrink: 0;
}

.sidebar-title {
  font-family: 'Fraunces', serif;
  font-size: 14px;
  font-weight: 600;
  color: white;
  letter-spacing: 0.01em;
}

.sidebar-sub {
  font-size: 11px;
  color: rgba(255,255,255,0.4);
  margin-top: 2px;
}

.nav-section {
  padding: 0 12px;
  margin-bottom: 4px;
}

.nav-section-label {
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.08em;
  color: rgba(255,255,255,0.3);
  text-transform: uppercase;
  padding: 0 8px;
  margin-bottom: 4px;
  margin-top: 16px;
}

.nav-item {
  display: block;
  padding: 6px 8px;
  border-radius: 6px;
  font-size: 12px;
  color: rgba(255,255,255,0.55);
  text-decoration: none;
  transition: all .15s;
  line-height: 1.4;
}

.nav-item:hover { background: rgba(255,255,255,0.07); color: white; }
.nav-item.active { background: rgba(37,99,235,0.25); color: #93C5FD; }

/* ── MAIN CONTENT ── */
.content {
  flex: 1;
  min-width: 0;
}

/* ── COVER ── */
.cover {
  padding: 72px 64px 56px;
  background: var(--navy);
  position: relative;
  overflow: hidden;
}

.cover::before {
  content: '';
  position: absolute;
  top: -80px; right: -80px;
  width: 400px; height: 400px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(37,99,235,0.18) 0%, transparent 70%);
  pointer-events: none;
}

.cover::after {
  content: '';
  position: absolute;
  bottom: -60px; left: 60px;
  width: 300px; height: 300px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(13,148,136,0.12) 0%, transparent 70%);
  pointer-events: none;
}

.cover-tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #93C5FD;
  background: rgba(37,99,235,0.15);
  border: 1px solid rgba(37,99,235,0.3);
  padding: 5px 12px;
  border-radius: 20px;
  margin-bottom: 28px;
}

.cover-tag::before {
  content: '';
  width: 6px; height: 6px;
  border-radius: 50%;
  background: #60A5FA;
}

.cover-title {
  font-family: 'Fraunces', serif;
  font-size: 52px;
  font-weight: 700;
  color: white;
  line-height: 1.1;
  margin-bottom: 12px;
  letter-spacing: -0.02em;
}

.cover-title span { color: #60A5FA; }

.cover-subtitle {
  font-size: 18px;
  color: rgba(255,255,255,0.55);
  font-weight: 300;
  margin-bottom: 40px;
  font-family: 'Fraunces', serif;
  font-style: italic;
}

.cover-meta {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}

.cover-meta-item {
  font-size: 12px;
  color: rgba(255,255,255,0.35);
}

.cover-meta-item strong {
  display: block;
  font-size: 13px;
  color: rgba(255,255,255,0.7);
  font-weight: 500;
  margin-bottom: 2px;
}

/* ── SECTION PAGES ── */
.section {
  padding: 56px 64px;
  border-bottom: 1px solid var(--gray3);
}

.section:last-child { border-bottom: none; }

.section-tag {
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--blue);
  margin-bottom: 8px;
}

.section-title {
  font-family: 'Fraunces', serif;
  font-size: 30px;
  font-weight: 600;
  color: var(--navy);
  margin-bottom: 24px;
  line-height: 1.2;
  letter-spacing: -0.01em;
}

.section-title .num {
  color: var(--gray4);
  font-weight: 300;
  font-size: 24px;
  margin-right: 8px;
}

h2 {
  font-family: 'Fraunces', serif;
  font-size: 20px;
  font-weight: 600;
  color: var(--navy);
  margin: 36px 0 12px;
  letter-spacing: -0.01em;
}

h3 {
  font-size: 14px;
  font-weight: 500;
  color: var(--blue);
  margin: 24px 0 8px;
  letter-spacing: 0.01em;
}

p { margin-bottom: 14px; color: var(--body); }

/* ── CALLOUT BOXES ── */
.callout {
  border-left: 3px solid var(--blue);
  background: var(--blue-l);
  border-radius: 0 8px 8px 0;
  padding: 16px 20px;
  margin: 20px 0;
}

.callout.amber {
  border-color: var(--amber);
  background: #FFFBEB;
}

.callout.green {
  border-color: var(--green);
  background: #F0FDF4;
}

.callout.red {
  border-color: var(--red);
  background: #FEF2F2;
}

.callout-title {
  font-size: 13px;
  font-weight: 500;
  color: var(--navy);
  margin-bottom: 6px;
}

.callout p, .callout li {
  font-size: 13px;
  color: var(--gray7);
  margin-bottom: 4px;
}

/* ── LISTS ── */
ul, ol {
  padding-left: 20px;
  margin-bottom: 14px;
}

li {
  margin-bottom: 6px;
  color: var(--body);
}

li strong { color: var(--navy); }

/* ── TABLES ── */
.tbl-wrap { overflow-x: auto; margin: 20px 0; }

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
}

th {
  background: var(--navy);
  color: white;
  font-weight: 500;
  padding: 10px 14px;
  text-align: left;
  font-size: 12px;
  letter-spacing: 0.02em;
}

th:first-child { border-radius: 6px 0 0 0; }
th:last-child  { border-radius: 0 6px 0 0; }

td {
  padding: 10px 14px;
  border-bottom: 1px solid var(--gray3);
  vertical-align: top;
  line-height: 1.5;
}

tr:nth-child(even) td { background: var(--gray1); }
tr:last-child td { border-bottom: none; }

td:first-child {
  font-weight: 500;
  color: var(--navy);
  background: var(--gray2) !important;
  white-space: nowrap;
}

/* ── ARCHITECTURE DIAGRAM ── */
.arch-wrap {
  margin: 28px 0;
  border: 1px solid var(--gray3);
  border-radius: 12px;
  overflow: hidden;
  background: var(--gray1);
}

.arch-diagram {
  width: 100%;
  padding: 24px;
}

svg.arch { width: 100%; height: auto; }

.arch-caption {
  text-align: center;
  font-size: 12px;
  color: var(--gray5);
  font-style: italic;
  padding: 10px 24px 16px;
  border-top: 1px solid var(--gray3);
  background: white;
}

/* ── PHASE CARDS ── */
.phases { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin: 20px 0; }

.phase-card {
  border: 1px solid var(--gray3);
  border-radius: 10px;
  padding: 18px 20px;
  position: relative;
  overflow: hidden;
}

.phase-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0;
  width: 100%; height: 3px;
}

.phase-card.p1::before { background: var(--blue); }
.phase-card.p2::before { background: var(--teal); }
.phase-card.p3::before { background: var(--purple); }
.phase-card.p4::before { background: var(--amber); }

.phase-num {
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--gray5);
  margin-bottom: 4px;
}

.phase-title {
  font-size: 14px;
  font-weight: 500;
  color: var(--navy);
  margin-bottom: 10px;
}

.phase-card ul { margin: 0; padding-left: 16px; }
.phase-card li { font-size: 12px; color: var(--gray7); margin-bottom: 4px; }

/* ── BADGE ── */
.badge {
  display: inline-flex;
  align-items: center;
  font-size: 11px;
  font-weight: 500;
  padding: 2px 9px;
  border-radius: 20px;
}

.badge-blue   { background:#EFF6FF; color:#1D4ED8; border:1px solid #BFDBFE; }
.badge-green  { background:#F0FDF4; color:#047857; border:1px solid #A7F3D0; }
.badge-amber  { background:#FFFBEB; color:#B45309; border:1px solid #FDE68A; }
.badge-red    { background:#FEF2F2; color:#B91C1C; border:1px solid #FECACA; }
.badge-purple { background:#F5F3FF; color:#5B21B6; border:1px solid #DDD6FE; }

/* ── SCREEN FLOW ── */
.screens { display:grid; grid-template-columns: repeat(3,1fr); gap:12px; margin:20px 0; }

.screen-card {
  border: 1px solid var(--gray3);
  border-radius: 10px;
  overflow: hidden;
}

.screen-header {
  background: var(--navy);
  color: white;
  padding: 10px 14px;
  font-size: 12px;
  font-weight: 500;
}

.screen-body { padding: 12px 14px; }
.screen-body li { font-size: 12px; color: var(--gray7); margin-bottom: 4px; }

/* ── STEP BAR ── */
.step-flow { display:flex; align-items:center; gap:0; margin:20px 0; }
.step-node {
  flex:1;
  text-align:center;
  position:relative;
}
.step-circle {
  width:36px;height:36px;border-radius:50%;
  background:var(--blue);
  color:white;
  font-size:13px;font-weight:500;
  display:flex;align-items:center;justify-content:center;
  margin:0 auto 6px;
}
.step-label { font-size:11px; color:var(--gray6); }
.step-line {
  height:2px; background:var(--gray3); flex:0 0 24px; margin-bottom:20px;
}

/* ── DECISION LOG ── */
.decision {
  border: 1px solid var(--gray3);
  border-radius: 8px;
  margin-bottom: 10px;
  overflow: hidden;
}
.decision-q {
  background: var(--gray2);
  padding: 10px 14px;
  font-size: 13px;
  font-weight: 500;
  color: var(--navy);
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.decision-a {
  padding: 10px 14px;
  font-size: 13px;
  color: var(--gray7);
  border-top: 1px solid var(--gray3);
}

/* ── MONO ── */
code {
  font-family: 'DM Mono', monospace;
  font-size: 12px;
  background: var(--gray2);
  padding: 2px 6px;
  border-radius: 4px;
  color: var(--navy);
}

/* ── PRINT BTN ── */
.print-btn {
  position: fixed;
  bottom: 28px;
  right: 28px;
  background: var(--blue);
  color: white;
  border: none;
  padding: 12px 22px;
  border-radius: 8px;
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  box-shadow: 0 4px 20px rgba(37,99,235,0.35);
  z-index: 1000;
  transition: all .15s;
}
.print-btn:hover { background: #1D4ED8; transform:translateY(-1px); }

/* ── METRIC CARDS ── */
.metrics { display:grid; grid-template-columns:repeat(3,1fr); gap:12px; margin:20px 0; }
.metric-card {
  background: var(--gray1);
  border: 1px solid var(--gray3);
  border-radius: 10px;
  padding: 16px;
  text-align: center;
}
.metric-val { font-size:24px; font-weight:600; color:var(--navy); font-family:'Fraunces',serif; }
.metric-lbl { font-size:11px; color:var(--gray5); margin-top:2px; }

/* ── TOC ── */
.toc { columns: 2; gap:32px; margin:20px 0; }
.toc-item {
  display:flex;
  justify-content:space-between;
  align-items:baseline;
  font-size:13px;
  color:var(--gray6);
  padding:5px 0;
  border-bottom:1px dotted var(--gray3);
  break-inside:avoid;
}
.toc-item a { color:var(--body); text-decoration:none; }
.toc-item a:hover { color:var(--blue); }
.toc-num { color:var(--gray4); font-size:12px; flex-shrink:0; margin-left:8px; }
</style>
</head>
<body>

<button class="print-btn no-print" onclick="window.print()">Print / Save PDF</button>

<div class="page">
<div class="doc-layout">

<!-- ── SIDEBAR NAV ── -->
<nav class="sidebar no-print">
  <div class="sidebar-logo">
    <div class="sidebar-logo-mark">
      <div class="logo-dot"></div>
      <div class="sidebar-title">Model vs Code</div>
    </div>
    <div class="sidebar-sub">System Design Document</div>
  </div>

  <div class="nav-section">
    <div class="nav-section-label">Overview</div>
    <a class="nav-item" href="#cover">Cover</a>
    <a class="nav-item" href="#toc">Table of Contents</a>
    <a class="nav-item" href="#s1">1. Executive Summary</a>
  </div>

  <div class="nav-section">
    <div class="nav-section-label">Context</div>
    <a class="nav-item" href="#s2">2. System Context</a>
    <a class="nav-item" href="#s3">3. Architecture Diagram</a>
  </div>

  <div class="nav-section">
    <div class="nav-section-label">Design</div>
    <a class="nav-item" href="#s4">4. Automated Pipeline</a>
    <a class="nav-item" href="#s5">5. Portal</a>
    <a class="nav-item" href="#s6">6. Manual Comparison (MVP)</a>
  </div>

  <div class="nav-section">
    <div class="nav-section-label">Reference</div>
    <a class="nav-item" href="#s7">7. Design Decisions</a>
    <a class="nav-item" href="#s8">8. Tech Stack</a>
    <a class="nav-item" href="#s9">9. Delivery Phases</a>
  </div>
</nav>

<!-- ── MAIN ── -->
<main class="content">

<!-- COVER -->
<div class="cover" id="cover">
  <div class="cover-tag">System Design Document · v1.0</div>
  <div class="cover-title">Model <span>vs</span> Code</div>
  <div class="cover-subtitle">Automated Model Validation Platform</div>
  <div class="cover-meta">
    <div class="cover-meta-item"><strong>Version</strong>1.0 — April 2026</div>
    <div class="cover-meta-item"><strong>Status</strong>Draft</div>
    <div class="cover-meta-item"><strong>Classification</strong>Confidential — Internal</div>
    <div class="cover-meta-item"><strong>Authors</strong>Early Grads Project Team</div>
  </div>
</div>

<!-- TABLE OF CONTENTS -->
<div class="section" id="toc">
  <div class="section-tag">Navigation</div>
  <div class="section-title">Table of Contents</div>
  <div class="toc">
    <div class="toc-item"><a href="#s1">1. Executive Summary</a><span class="toc-num">§1</span></div>
    <div class="toc-item"><a href="#s2">2. System Context &amp; Constraints</a><span class="toc-num">§2</span></div>
    <div class="toc-item"><a href="#s3">3. Architecture Diagram</a><span class="toc-num">§3</span></div>
    <div class="toc-item"><a href="#s4">4. Automated Pipeline</a><span class="toc-num">§4</span></div>
    <div class="toc-item"><a href="#s5">5. SonarQube-Style Portal</a><span class="toc-num">§5</span></div>
    <div class="toc-item"><a href="#s6">6. Manual Comparison Portal (MVP)</a><span class="toc-num">§6</span></div>
    <div class="toc-item"><a href="#s7">7. Key Design Decisions &amp; Risks</a><span class="toc-num">§7</span></div>
    <div class="toc-item"><a href="#s8">8. Technology Stack</a><span class="toc-num">§8</span></div>
    <div class="toc-item"><a href="#s9">9. Delivery Phases</a><span class="toc-num">§9</span></div>
  </div>
</div>

<!-- §1 EXECUTIVE SUMMARY -->
<div class="section" id="s1">
  <div class="section-tag">Section 1</div>
  <div class="section-title"><span class="num">01</span>Executive Summary</div>

  <p>Model vs Code is an automated model validation platform. The system compares financial model documentation (PDF/Word) against the corresponding source code (Python, Alteryx) to verify semantic alignment — eliminating the need for manual, line-by-line validation that is currently performed reactively after code changes.</p>

  <div class="callout amber">
    <div class="callout-title">Problem statement</div>
    <p>Today, validation is done manually after the fact — checking FTG outputs vs code (Python, Alteryx). Checks are reactive, not continuous. Documentation and code drift goes undetected between release cycles. The goal: automate alignment checking so changes in model logic are caught at the code level, before they reach production.</p>
  </div>

  <p>The platform consists of two complementary components:</p>

  <ul>
    <li><strong>Automated pipeline</strong> — continuously monitors hundreds of models, triggers comparison runs on code or document changes, and writes results back to the model inventory system (ROMAN).</li>
    <li><strong>Manual comparison portal (MVP)</strong> — a standalone SonarQube-style interface allowing any authorised user to upload a model document, point to a GitLab repository, select sections to compare, and receive a scored alignment report with section-level findings.</li>
  </ul>

  <div class="metrics">
    <div class="metric-card">
      <div class="metric-val">100+</div>
      <div class="metric-lbl">Models to monitor</div>
    </div>
    <div class="metric-card">
      <div class="metric-val">Weekly</div>
      <div class="metric-lbl">Typical doc change frequency</div>
    </div>
    <div class="metric-card">
      <div class="metric-val">~80%</div>
      <div class="metric-lbl">Embedding compute saved via delta ingestion</div>
    </div>
  </div>
</div>

<!-- §2 SYSTEM CONTEXT -->
<div class="section" id="s2">
  <div class="section-tag">Section 2</div>
  <div class="section-title"><span class="num">02</span>System Context &amp; Constraints</div>

  <h2>2.1 ROMAN</h2>
  <p>ROMAN (the firm's Online Repository of Model Risk Analytics) is the model inventory system. It manages validation workflows, approval chains, MRMC sign-offs, and action tracking across all quantitative models.</p>

  <div class="callout amber">
    <div class="callout-title">Integration constraint</div>
    <p>ROMAN is a stable, external system — we cannot request modifications to it. Our integration is strictly read-only via ROMAN's existing API, plus a single writeback endpoint to attach run reports to existing review records. We treat ROMAN as a source of truth — we consume it, we do not change it.</p>
  </div>

  <h2>2.2 External system dependencies</h2>
  <div class="tbl-wrap">
    <table>
      <thead><tr><th>System</th><th>Our integration</th></tr></thead>
      <tbody>
        <tr><td>SSO + SWARM</td><td>Identity provider. SWARM group claims on the JWT token determine which models a user can see and their role (developer / reviewer / owner). We never maintain a separate ACL.</td></tr>
        <tr><td>ROMAN read-only API</td><td>Provides the model catalogue — model IDs, names, version history, document storage locations. Polled on a schedule and cached locally; the portal reads from cache, decoupling our availability from ROMAN's.</td></tr>
        <tr><td>GitLab repositories</td><td>Source of business logic code. Accessed via webhook (auto-trigger on commit) and on-demand for manual runs. A registry maps each model to its repository and file path convention.</td></tr>
      </tbody>
    </table>
  </div>

  <h2>2.3 On-prem constraint</h2>
  <p>All compute — embedding, LLM inference, vector storage, and the comparison engine — must run on-premise. No calls to external LLM APIs are permitted.</p>
  <ul>
    <li><strong>Self-hosted LLM:</strong> Llama 3 or Mistral served via vLLM on internal GPU hardware.</li>
    <li><strong>Vector database:</strong> Weaviate or Milvus, both fully open-source and on-prem deployable.</li>
    <li><strong>Results database:</strong> PostgreSQL on internal infrastructure.</li>
  </ul>
</div>

<!-- §3 ARCHITECTURE DIAGRAM -->
<div class="section" id="s3">
  <div class="section-tag">Section 3</div>
  <div class="section-title"><span class="num">03</span>Architecture Diagram</div>
  <p>The diagram below shows the complete system — external dependencies, our system boundary, the automated pipeline, the manual comparison portal, shared on-prem infrastructure, and the portal views.</p>

  <div class="arch-wrap">
    <div class="arch-diagram">
      <svg class="arch" viewBox="0 0 860 760" xmlns="http://www.w3.org/2000/svg" font-family="DM Sans, sans-serif">
        <defs>
          <marker id="arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse">
            <path d="M2 1L8 5L2 9" fill="none" stroke="#94A3B8" stroke-width="1.5" stroke-linecap="round"/>
          </marker>
          <marker id="arr-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse">
            <path d="M2 1L8 5L2 9" fill="none" stroke="#D97706" stroke-width="1.5" stroke-linecap="round"/>
          </marker>
        </defs>

        <!-- ── EXTERNAL SYSTEMS ── -->
        <text x="16" y="18" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">EXTERNAL SYSTEMS — READ ONLY</text>
        <!-- SSO -->
        <rect x="16" y="24" width="155" height="50" rx="7" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
        <text x="93" y="45" font-size="12" fill="#334155" text-anchor="middle" font-weight="600">SSO + SWARM</text>
        <text x="93" y="60" font-size="10" fill="#64748B" text-anchor="middle">Identity &amp; group claims</text>
        <!-- Git -->
        <rect x="188" y="24" width="155" height="50" rx="7" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
        <text x="265" y="45" font-size="12" fill="#334155" text-anchor="middle" font-weight="600">Git repositories</text>
        <text x="265" y="60" font-size="10" fill="#64748B" text-anchor="middle">Python / Alteryx source</text>
        <!-- ROMAN -->
        <rect x="360" y="24" width="165" height="50" rx="7" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
        <text x="442" y="45" font-size="12" fill="#334155" text-anchor="middle" font-weight="600">ROMAN (read-only API)</text>
        <text x="442" y="60" font-size="10" fill="#64748B" text-anchor="middle">Model catalogue &amp; doc refs</text>
        <!-- Manual Compare box -->
        <rect x="556" y="14" width="178" height="70" rx="7" fill="#FFFBEB" stroke="#FCD34D" stroke-width="1.5"/>
        <text x="645" y="34" font-size="11" fill="#92400E" text-anchor="middle" font-weight="600">Manual comparison portal</text>
        <text x="645" y="50" font-size="10" fill="#B45309" text-anchor="middle">(MVP)</text>
        <text x="645" y="64" font-size="10" fill="#B45309" text-anchor="middle">Upload doc + GitLab → Run</text>
        <!-- Manual → orchestrator dashed -->
        <line x1="645" y1="84" x2="645" y2="185" stroke="#D97706" stroke-width="1" stroke-dasharray="4 3" marker-end="url(#arr-amber)"/>
        <text x="652" y="140" font-size="9" fill="#B45309">manual trigger</text>

        <!-- ── OUR SYSTEM BOUNDARY ── -->
        <rect x="10" y="98" width="530" height="540" rx="12" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="6 3"/>
        <text x="22" y="115" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">OUR SYSTEM BOUNDARY</text>

        <!-- ── AUTH & SYNC ── -->
        <text x="22" y="140" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">AUTH &amp; SYNC LAYER</text>
        <!-- Auth middleware -->
        <rect x="22" y="148" width="155" height="50" rx="7" fill="#7C3AED" stroke="#5B21B6" stroke-width="1"/>
        <text x="99" y="169" font-size="11" fill="white" text-anchor="middle" font-weight="600">Auth middleware</text>
        <text x="99" y="184" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Token + SWARM groups</text>
        <!-- Git poller -->
        <rect x="193" y="148" width="155" height="50" rx="7" fill="#7C3AED" stroke="#5B21B6" stroke-width="1"/>
        <text x="270" y="169" font-size="11" fill="white" text-anchor="middle" font-weight="600">Git poller / webhook</text>
        <text x="270" y="184" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Detects code changes</text>
        <!-- ROMAN sync -->
        <rect x="364" y="148" width="155" height="50" rx="7" fill="#7C3AED" stroke="#5B21B6" stroke-width="1"/>
        <text x="441" y="169" font-size="11" fill="white" text-anchor="middle" font-weight="600">ROMAN sync service</text>
        <text x="441" y="184" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Polls API, caches catalogue</text>

        <!-- arrows ext → sync -->
        <line x1="93" y1="74" x2="93" y2="148" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>
        <line x1="265" y1="74" x2="265" y2="148" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>
        <line x1="440" y1="74" x2="440" y2="148" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>

        <!-- ── ORCHESTRATOR ── -->
        <text x="22" y="222" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">ORCHESTRATION</text>
        <rect x="22" y="230" width="497" height="48" rx="7" fill="#111827" stroke="#0F1A30" stroke-width="1"/>
        <text x="270" y="250" font-size="11" fill="white" text-anchor="middle" font-weight="600">Orchestrator + two-lane job queue</text>
        <text x="270" y="265" font-size="9" fill="rgba(255,255,255,0.6)" text-anchor="middle">Manual (fast lane) · Auto batch (max 5 concurrent) · Dedup: 1 job per model</text>

        <line x1="99" y1="198" x2="130" y2="230" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>
        <line x1="270" y1="198" x2="270" y2="230" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>
        <line x1="440" y1="198" x2="410" y2="230" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>

        <!-- ── DELTA ENGINE ── -->
        <text x="22" y="300" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">DELTA INGESTION — ONLY RE-PROCESS WHAT CHANGED</text>
        <rect x="22" y="308" width="230" height="56" rx="7" fill="#0D9488" stroke="#0F766E" stroke-width="1"/>
        <text x="137" y="330" font-size="11" fill="white" text-anchor="middle" font-weight="600">Delta diff engine</text>
        <text x="137" y="346" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Doc: section hash · Code: AST diff</text>
        <rect x="270" y="308" width="249" height="56" rx="7" fill="#0D9488" stroke="#0F766E" stroke-width="1"/>
        <text x="394" y="330" font-size="11" fill="white" text-anchor="middle" font-weight="600">Vector DB upsert</text>
        <text x="394" y="346" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Weaviate / Milvus · upsert by chunk ID</text>

        <line x1="270" y1="254" x2="137" y2="308" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>
        <line x1="252" y1="336" x2="270" y2="336" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>

        <!-- ── COMPARISON ENGINE ── -->
        <text x="22" y="384" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">SEMANTIC COMPARISON (CORE)</text>
        <rect x="22" y="392" width="497" height="54" rx="7" fill="#DC2626" stroke="#991B1B" stroke-width="1"/>
        <text x="270" y="413" font-size="11" fill="white" text-anchor="middle" font-weight="600">Comparison engine</text>
        <text x="270" y="429" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Retrieve top-K chunks · LLM judge alignment · Aggregate risk score + findings</text>

        <line x1="270" y1="364" x2="270" y2="392" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>

        <!-- ── RESULTS STORE ── -->
        <text x="22" y="460" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">PERSISTENCE</text>
        <rect x="22" y="468" width="497" height="48" rx="7" fill="#475569" stroke="#334155" stroke-width="1"/>
        <text x="270" y="488" font-size="11" fill="white" text-anchor="middle" font-weight="600">Results store (PostgreSQL)</text>
        <text x="270" y="503" font-size="9" fill="rgba(255,255,255,0.6)" text-anchor="middle">Score · findings · run state · audit log per model run</text>

        <line x1="270" y1="446" x2="270" y2="468" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>

        <!-- ── PORTAL ── -->
        <text x="22" y="530" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">PORTAL (SONARQUBE-STYLE)</text>
        <rect x="18" y="538" width="510" height="88" rx="10" fill="#EFF6FF" stroke="#BFDBFE" stroke-width="1.5"/>
        <rect x="28" y="548" width="155" height="68" rx="7" fill="#2563EB" stroke="#1D4ED8" stroke-width="1"/>
        <text x="105" y="568" font-size="11" fill="white" text-anchor="middle" font-weight="600">Developer view</text>
        <text x="105" y="583" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">My models · Score</text>
        <text x="105" y="596" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Trigger run · Diffs</text>
        <rect x="198" y="548" width="155" height="68" rx="7" fill="#2563EB" stroke="#1D4ED8" stroke-width="1"/>
        <text x="275" y="568" font-size="11" fill="white" text-anchor="middle" font-weight="600">Reviewer view</text>
        <text x="275" y="583" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">All models · Filter</text>
        <text x="275" y="596" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Section diffs · Evidence</text>
        <rect x="368" y="548" width="155" height="68" rx="7" fill="#2563EB" stroke="#1D4ED8" stroke-width="1"/>
        <text x="445" y="568" font-size="11" fill="white" text-anchor="middle" font-weight="600">Owner view</text>
        <text x="445" y="583" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Summary · Trend</text>
        <text x="445" y="596" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Actions · History</text>

        <line x1="270" y1="516" x2="270" y2="538" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>

        <!-- ── ROMAN WRITEBACK ── -->
        <text x="22" y="642" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">ROMAN INTEGRATION</text>
        <rect x="22" y="650" width="497" height="48" rx="7" fill="#7C3AED" stroke="#5B21B6" stroke-width="1"/>
        <text x="270" y="670" font-size="11" fill="white" text-anchor="middle" font-weight="600">ROMAN writeback</text>
        <text x="270" y="685" font-size="9" fill="rgba(255,255,255,0.6)" text-anchor="middle">Attach run report to review record · Update model status + action items</text>
        <line x1="270" y1="626" x2="270" y2="650" stroke="#94A3B8" stroke-width="1" marker-end="url(#arr)"/>

        <!-- ── SHARED INFRA (right side) ── -->
        <rect x="556" y="98" width="290" height="490" rx="12" fill="#FFFBEB" stroke="#FCD34D" stroke-width="1" stroke-dasharray="0"/>
        <text x="568" y="116" font-size="9" fill="#94A3B8" font-weight="600" letter-spacing="1">SHARED ON-PREM INFRA</text>

        <rect x="568" y="124" width="266" height="56" rx="7" fill="#D97706" stroke="#B45309" stroke-width="1"/>
        <text x="701" y="146" font-size="11" fill="white" text-anchor="middle" font-weight="600">Self-hosted LLM (vLLM)</text>
        <text x="701" y="161" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Llama 3 / Mistral · max 8 concurrent</text>

        <rect x="568" y="198" width="126" height="48" rx="7" fill="#059669" stroke="#047857" stroke-width="1"/>
        <text x="631" y="218" font-size="11" fill="white" text-anchor="middle" font-weight="600">Vector DB</text>
        <text x="631" y="233" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Weaviate / Milvus</text>
        <rect x="708" y="198" width="126" height="48" rx="7" fill="#059669" stroke="#047857" stroke-width="1"/>
        <text x="771" y="218" font-size="11" fill="white" text-anchor="middle" font-weight="600">Results DB</text>
        <text x="771" y="233" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">PostgreSQL</text>

        <rect x="568" y="264" width="266" height="48" rx="7" fill="#475569" stroke="#334155" stroke-width="1"/>
        <text x="701" y="284" font-size="11" fill="white" text-anchor="middle" font-weight="600">Notification service</text>
        <text x="701" y="299" font-size="9" fill="rgba(255,255,255,0.6)" text-anchor="middle">Email + Confluence alerts</text>

        <rect x="568" y="330" width="266" height="56" rx="7" fill="#7C3AED" stroke="#5B21B6" stroke-width="1"/>
        <text x="701" y="352" font-size="11" fill="white" text-anchor="middle" font-weight="600">ROMAN writeback API</text>
        <text x="701" y="367" font-size="9" fill="rgba(255,255,255,0.7)" text-anchor="middle">Attach reports to review records</text>

        <rect x="568" y="404" width="266" height="48" rx="7" fill="#111827" stroke="#0F1A30" stroke-width="1"/>
        <text x="701" y="424" font-size="11" fill="white" text-anchor="middle" font-weight="600">Auth / SSO layer</text>
        <text x="701" y="439" font-size="9" fill="rgba(255,255,255,0.6)" text-anchor="middle">Role from SWARM groups at login</text>

        <rect x="568" y="470" width="266" height="48" rx="7" fill="#DC2626" stroke="#991B1B" stroke-width="1"/>
        <text x="701" y="490" font-size="11" fill="white" text-anchor="middle" font-weight="600">Job queue (Redis + BullMQ)</text>
        <text x="701" y="505" font-size="9" fill="rgba(255,255,255,0.6)" text-anchor="middle">Two lanes · Dedup · Priority</text>

        <!-- dashed arrows system → infra -->
        <line x1="519" y1="419" x2="556" y2="152" stroke="#94A3B8" stroke-width="1" stroke-dasharray="4 3" marker-end="url(#arr)"/>
        <line x1="519" y1="492" x2="556" y2="222" stroke="#94A3B8" stroke-width="1" stroke-dasharray="4 3" marker-end="url(#arr)"/>
        <line x1="519" y1="674" x2="556" y2="358" stroke="#94A3B8" stroke-width="1" stroke-dasharray="4 3" marker-end="url(#arr)"/>

        <!-- ── LEGEND ── -->
        <rect x="16" y="716" width="820" height="36" rx="6" fill="#F1F5F9" stroke="#E2E8F0" stroke-width="1"/>
        <text x="28" y="736" font-size="10" fill="#475569" font-weight="600">Legend:</text>
        <rect x="85"  y="724" width="12" height="12" rx="2" fill="#7C3AED"/>
        <text x="101" y="735" font-size="10" fill="#475569">Auth / sync</text>
        <rect x="180" y="724" width="12" height="12" rx="2" fill="#0D9488"/>
        <text x="196" y="735" font-size="10" fill="#475569">Ingestion / vector</text>
        <rect x="305" y="724" width="12" height="12" rx="2" fill="#DC2626"/>
        <text x="321" y="735" font-size="10" fill="#475475">Comparison engine</text>
        <rect x="432" y="724" width="12" height="12" rx="2" fill="#2563EB"/>
        <text x="448" y="735" font-size="10" fill="#475569">Portal</text>
        <rect x="494" y="724" width="12" height="12" rx="2" fill="#D97706"/>
        <text x="510" y="735" font-size="10" fill="#475569">LLM infra</text>
        <rect x="571" y="724" width="12" height="12" rx="2" fill="#059669"/>
        <text x="587" y="735" font-size="10" fill="#475569">Storage</text>
        <rect x="637" y="724" width="12" height="12" rx="2" fill="#111827"/>
        <text x="653" y="735" font-size="10" fill="#475569">Orchestration</text>
        <rect x="738" y="724" width="12" height="12" rx="2" fill="#FCD34D" stroke="#D97706" stroke-width="1"/>
        <text x="754" y="735" font-size="10" fill="#475569">Manual compare</text>
      </svg>
    </div>
    <div class="arch-caption">Figure 1 — Model vs Code full system architecture (on-prem)</div>
  </div>
</div>

<!-- §4 AUTOMATED PIPELINE -->
<div class="section" id="s4">
  <div class="section-tag">Section 4</div>
  <div class="section-title"><span class="num">04</span>Automated Pipeline</div>

  <h2>4.1 Trigger layer</h2>
  <p>Two entry points feed a single orchestrator:</p>
  <ul>
    <li><strong>Git webhook (auto-trigger)</strong> — fires on every PR merge or commit to a tracked branch. The webhook payload is inspected to identify the affected model via a model-to-repo registry.</li>
    <li><strong>Portal (manual trigger)</strong> — a reviewer or developer initiates a run from the portal. Manual runs receive priority in the job queue.</li>
  </ul>

  <h2>4.2 Auth &amp; sync layer</h2>
  <ul>
    <li><strong>Auth middleware</strong> — validates the SSO token on every portal request, extracts SWARM group claims, and resolves the user's role. No separate user database is maintained.</li>
    <li><strong>ROMAN sync service</strong> — polls the ROMAN read-only API every 15–30 minutes, caches the model catalogue locally. The portal reads from this cache so availability is decoupled from ROMAN's uptime.</li>
    <li><strong>Git poller</strong> — maintains a registry of model-to-repository mappings and listens for webhook events.</li>
  </ul>

  <h2>4.3 Orchestrator &amp; job queue</h2>
  <p>With 100s of models and frequent changes, the job queue is a critical scaling component:</p>
  <div class="tbl-wrap">
    <table>
      <thead><tr><th>Queue concept</th><th>Detail</th></tr></thead>
      <tbody>
        <tr><td>Fast lane</td><td>Manual reviewer-triggered runs. Max 3 concurrent jobs. Target turnaround under 5 minutes.</td></tr>
        <tr><td>Batch lane</td><td>Auto-triggered runs on code or doc change. Max 5 concurrent jobs.</td></tr>
        <tr><td>Dedup rule</td><td>A model can have at most one job in the queue at a time. A new trigger updates priority but does not add a duplicate.</td></tr>
        <tr><td>Priority order</td><td>Manual &gt; doc-change-triggered &gt; code-change-triggered.</td></tr>
      </tbody>
    </table>
  </div>

  <h2>4.4 Delta ingestion engine</h2>
  <p>With weekly doc changes across 100s of models, full re-ingestion on every change is prohibitively expensive. The delta engine ensures only changed content is re-processed:</p>
  <ul>
    <li><strong>Document side</strong> — each section is hashed on ingest. On a new doc version, section hashes are compared; only sections whose hash changed are re-embedded and upserted into the vector DB.</li>
    <li><strong>Code side</strong> — AST diff between the new and previous commit identifies which functions changed. Only changed function blocks are re-embedded.</li>
    <li><strong>Estimated savings</strong> — a typical change affects 10–20% of total content, reducing embedding compute by ~80%.</li>
  </ul>

  <h2>4.5 Vector store</h2>
  <p>Both document and code chunks are stored as embeddings in an on-prem vector database (Weaviate or Milvus). Each embedding carries metadata: model ID, version, chunk ID, source type (doc/code), and section label. Upsert-by-chunk-ID ensures stale embeddings are evicted on change.</p>

  <h2>4.6 Comparison engine</h2>
  <p>For each code function chunk the engine:</p>
  <ol>
    <li>Retrieves the top-K semantically closest document section chunks from the vector store using cosine similarity.</li>
    <li>Sends the doc-code pair to the self-hosted LLM with a structured prompt: <em>does this code correctly implement what the document describes?</em></li>
    <li>The LLM returns a per-pair judgment with reasoning (Aligned / Partial / Mismatched).</li>
    <li>Findings are aggregated into an overall risk score (0–100), a pass/fail verdict, and a structured list of mismatches with evidence.</li>
  </ol>

  <div class="callout">
    <div class="callout-title">Critical: LLM prompt design</div>
    <p>The prompt sent for each doc-code pair is the most important design decision in the system. It must extract: (1) alignment verdict, (2) specific reasoning, (3) severity assessment. Prompt design, few-shot examples, and output schema will be iterated during the POC phase.</p>
  </div>

  <h2>4.7 Results store &amp; staleness tracking</h2>
  <p>PostgreSQL stores every run with per-model state: <code>queued → running → complete / failed</code>. Each completed run holds the overall score, per-section findings, specific doc paragraph + code function pairs that misaligned, timestamp, and a full audit trail. The portal displays a staleness indicator showing when the last run completed and whether a run is pending.</p>

  <h2>4.8 ROMAN writeback</h2>
  <p>On completion of each run, the system calls ROMAN's writeback endpoint to attach the run report to the corresponding model review record. This updates the model's validation status and raises action items directly in ROMAN — closing the loop without requiring manual re-entry.</p>
</div>

<!-- §5 PORTAL -->
<div class="section" id="s5">
  <div class="section-tag">Section 5</div>
  <div class="section-title"><span class="num">05</span>SonarQube-Style Portal</div>

  <p>The portal is the user-facing surface for both automated pipeline results and manual comparison runs. It follows the same design philosophy as SonarQube: a single authenticated interface showing quality gate status per model, without owning any of the underlying data systems.</p>

  <h2>5.1 Authentication &amp; access control</h2>
  <p>Users log in via SSO. On login, SWARM group memberships from the JWT token determine which models are visible and what role the user has. No separate ACL table is maintained — SWARM is the access control system.</p>

  <h2>5.2 Portal views</h2>
  <div class="tbl-wrap">
    <table>
      <thead><tr><th>Role</th><th>Portal experience</th></tr></thead>
      <tbody>
        <tr><td>Developer</td><td>Sees up to ~10 models (SWARM-filtered). Score badge per model. Staleness indicator and queue position if run is pending. Trigger manual run. View section-level diff findings.</td></tr>
        <tr><td>Model reviewer</td><td>Sees all models in their SWARM group. Search + filter by risk level (Red/Amber/Green). Sort by score, last run date, team. Paginated — 20 per page. Full section diff + evidence per finding.</td></tr>
        <tr><td>Model owner</td><td>Business-facing view. Summary of models' alignment status. Trend over releases. Action items raised against their models. Run history per model version.</td></tr>
      </tbody>
    </table>
  </div>

  <h2>5.3 Scale considerations</h2>
  <p>The developer view (under 10 models) needs no search or pagination. The reviewer view (100s of models) requires server-side pagination from day one — a "load all and filter client-side" approach will not scale beyond ~50 records.</p>
</div>

<!-- §6 MANUAL COMPARISON MVP -->
<div class="section" id="s6">
  <div class="section-tag">Section 6</div>
  <div class="section-title"><span class="num">06</span>Manual Comparison Portal (MVP)</div>

  <p>The manual comparison portal is a standalone interface allowing any authorised user to run a one-off comparison between a model document and a codebase — without requiring a ROMAN model record or a configured pipeline. This is the MVP deliverable.</p>

  <h2>6.1 Three-screen user flow</h2>
  <div class="screens">
    <div class="screen-card">
      <div class="screen-header">Screen 1 — Upload &amp; configure</div>
      <div class="screen-body">
        <ul>
          <li>Upload PDF or Word model document</li>
          <li>GitLab repository URL + file path</li>
          <li>Branch selection</li>
          <li>Optional comparison notes</li>
          <li>Section tags unlock after doc upload</li>
        </ul>
      </div>
    </div>
    <div class="screen-card">
      <div class="screen-header">Screen 2 — Review sections</div>
      <div class="screen-body">
        <ul>
          <li>AI parses doc → extracts sections</li>
          <li>User selects sections to include</li>
          <li>AI maps each section to code function(s)</li>
          <li>Confidence shown: High / Review suggested</li>
          <li>User can remove mappings before run</li>
        </ul>
      </div>
    </div>
    <div class="screen-card">
      <div class="screen-header">Screen 3 — Results</div>
      <div class="screen-body">
        <ul>
          <li>Risk score ring (0–100, RAG colour)</li>
          <li>Aligned / Partial / Mismatched counts</li>
          <li>Section findings — expandable</li>
          <li>Doc quote vs code diff side-by-side</li>
          <li>Export PDF · Ask AI about results</li>
        </ul>
      </div>
    </div>
  </div>

  <h2>6.2 Section selection design</h2>
  <p>The AI parses the uploaded document and surfaces the sections it finds — methodology, inputs, outputs, formulas, edge cases, business rules, data transformations. The user selects which sections to include before running. Sections where the AI's mapping confidence is lower are flagged for review before the run commits.</p>

  <div class="callout">
    <div class="callout-title">Design decision: AI infers, user confirms</div>
    <p>The AI derives comparison parameters from the document itself rather than asking the user to type them in. The user's job is to upload the artifacts and select scope. The AI's job is to figure out what to compare. The section review screen (Screen 2) is the human-in-the-loop checkpoint — uncertainty is surfaced before computation, not buried in results.</p>
  </div>

  <h2>6.3 Repository file path convention</h2>
  <p>To reduce user configuration burden, the system adopts a default file path convention for business logic code:</p>
  <p><code>Default: src/business/model_logic.py</code></p>
  <p>Users can override this path if their repository differs. A model-to-repo registry can pre-populate defaults for known models in the automated pipeline.</p>
</div>

<!-- §7 DESIGN DECISIONS -->
<div class="section" id="s7">
  <div class="section-tag">Section 7</div>
  <div class="section-title"><span class="num">07</span>Key Design Decisions &amp; Risks</div>

  <h2>7.1 Decision log</h2>
  <div class="tbl-wrap">
    <table>
      <thead><tr><th>Decision</th><th>Rationale</th></tr></thead>
      <tbody>
        <tr><td>Delta ingestion over full re-ingest</td><td>With 100s of models changing weekly, full re-embedding is not viable. Section hash comparison and AST diffing reduce re-processing to ~10–20% of content per change.</td></tr>
        <tr><td>SWARM as the only ACL</td><td>Avoids maintaining a shadow access control system. Requires that SWARM group membership accurately reflects model access rights — a governance assumption to validate.</td></tr>
        <tr><td>ROMAN read-only + writeback only</td><td>Respects ROMAN's stability. Writebacks are a single API call per completed run; if writeback fails, results are stored locally and can be retried.</td></tr>
        <tr><td>On-prem LLM (Llama 3 / Mistral)</td><td>No data leaves the perimeter. Trade-off: model quality vs cloud LLMs. Prompt engineering and domain fine-tuning may be needed.</td></tr>
        <tr><td>Manual portal as MVP</td><td>Delivers immediate value while the automated pipeline's open questions are resolved with mentors.</td></tr>
      </tbody>
    </table>
  </div>

  <h2>7.2 Open questions — to resolve with mentors</h2>
  <ul>
    <li><strong>Model-to-repo mapping</strong> — how do we reliably map a Git commit to the correct ROMAN model record? Is there an existing registry, or do we build one?</li>
    <li><strong>ROMAN writeback schema</strong> — what does the writeback API accept? What fields map to our run report structure?</li>
    <li><strong>ROMAN doc storage</strong> — does the read-only API return a direct file path, a Confluence link, or something else for the model document location?</li>
    <li><strong>LLM prompt quality</strong> — the comparison engine's quality is entirely dependent on prompt design. A dedicated prompt engineering spike is needed early in the project.</li>
    <li><strong>SWARM group structure</strong> — do SWARM groups cleanly map to model sets, or is there a many-to-many relationship that needs a translation layer?</li>
  </ul>
</div>

<!-- §8 TECH STACK -->
<div class="section" id="s8">
  <div class="section-tag">Section 8</div>
  <div class="section-title"><span class="num">08</span>Technology Stack</div>

  <div class="tbl-wrap">
    <table>
      <thead><tr><th>Component</th><th>Technology</th></tr></thead>
      <tbody>
        <tr><td>Frontend portal</td><td>React + Vite + TypeScript + Tailwind CSS</td></tr>
        <tr><td>Backend API</td><td>FastAPI (Python) or Node.js / Express</td></tr>
        <tr><td>LLM inference</td><td>vLLM serving Llama 3 8B or Mistral 7B (on-prem GPU)</td></tr>
        <tr><td>Embedding model</td><td>Sentence-transformers (on-prem) — same model for doc and code chunks</td></tr>
        <tr><td>Vector database</td><td>Weaviate or Milvus (on-prem, open-source)</td></tr>
        <tr><td>Relational database</td><td>PostgreSQL — results store, model registry, run state</td></tr>
        <tr><td>Job queue</td><td>Redis + BullMQ or RabbitMQ — two-lane queue with dedup</td></tr>
        <tr><td>Document parsing</td><td>PyMuPDF (PDF) + python-docx (Word) + custom section extractor</td></tr>
        <tr><td>Code parsing</td><td>Python AST module for Python; custom parser for Alteryx</td></tr>
        <tr><td>Auth / SSO</td><td>Existing SSO infrastructure — JWT validation + SWARM group extraction</td></tr>
        <tr><td>Containerisation</td><td>Docker + Kubernetes (Helm charts)</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- §9 DELIVERY PHASES -->
<div class="section" id="s9">
  <div class="section-tag">Section 9</div>
  <div class="section-title"><span class="num">09</span>Delivery Phases</div>

  <div class="phases">
    <div class="phase-card p1">
      <div class="phase-num">Phase 1</div>
      <div class="phase-title">Manual comparison portal (MVP)</div>
      <ul>
        <li>Upload interface: PDF/Word + GitLab URL + section selection</li>
        <li>AI section parser: extracts and maps to code functions</li>
        <li>Comparison engine: embedding + LLM judge + score</li>
        <li>Results dashboard: score ring, findings, diff view</li>
        <li>No ROMAN integration, no SSO — open for demo</li>
      </ul>
    </div>
    <div class="phase-card p2">
      <div class="phase-num">Phase 2</div>
      <div class="phase-title">Auth &amp; ROMAN read integration</div>
      <ul>
        <li>SSO login + SWARM group extraction</li>
        <li>ROMAN sync service: poll catalogue, cache model list</li>
        <li>Portal model list filtered by SWARM groups</li>
        <li>Developer and reviewer views</li>
      </ul>
    </div>
    <div class="phase-card p3">
      <div class="phase-num">Phase 3</div>
      <div class="phase-title">Automated pipeline</div>
      <ul>
        <li>Git webhook integration</li>
        <li>Delta ingestion (section hash + AST diff)</li>
        <li>Two-lane job queue with dedup and rate limiting</li>
        <li>Staleness indicators on portal</li>
        <li>ROMAN writeback on run completion</li>
      </ul>
    </div>
    <div class="phase-card p4">
      <div class="phase-num">Phase 4</div>
      <div class="phase-title">Production hardening</div>
      <ul>
        <li>Model owner view</li>
        <li>Export to PDF / share link</li>
        <li>Notification service (email + Confluence)</li>
        <li>Run history, trend charts, audit log</li>
        <li>Prompt optimisation and embedding model evaluation</li>
      </ul>
    </div>
  </div>

  <div class="callout green">
    <div class="callout-title">Recommended starting point</div>
    <p>Build Phase 1 (manual comparison portal) as a fully self-contained deliverable. It validates the core comparison engine — the hardest technical risk — without requiring any ROMAN or SSO integration. It can be demoed immediately and provides the proof-of-concept foundation for all subsequent phases.</p>
  </div>
</div>

<!-- FOOTER -->
<div style="background:var(--navy);padding:28px 64px;display:flex;justify-content:space-between;align-items:center">
  <div style="font-size:12px;color:rgba(255,255,255,0.3)">Model vs Code — System Design Document · v1.0 · April 2026</div>
  <div style="font-size:12px;color:rgba(255,255,255,0.3)">Confidential — Internal Use Only</div>
</div>

</main>
</div>
</div>

<script>
// Sidebar active state on scroll
const sections = document.querySelectorAll('.section[id], .cover[id], div[id="toc"]');
const navItems = document.querySelectorAll('.nav-item');

const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const id = entry.target.id;
      navItems.forEach(item => {
        item.classList.toggle('active', item.getAttribute('href') === '#' + id);
      });
    }
  });
}, { threshold: 0.3 });

sections.forEach(s => observer.observe(s));
</script>
</body>
</html>
