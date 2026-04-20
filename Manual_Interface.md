<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Model vs Code — Comparison Tool</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet"/>
<style>
  :root {
    --bg: #0d0f12;
    --bg2: #13161b;
    --bg3: #1a1e25;
    --bg4: #21262f;
    --border: rgba(255,255,255,0.07);
    --border-md: rgba(255,255,255,0.12);
    --border-strong: rgba(255,255,255,0.2);
    --text: #e8eaf0;
    --text-2: #8b909e;
    --text-3: #565c6b;
    --accent: #5b7fff;
    --accent-dim: rgba(91,127,255,0.12);
    --accent-border: rgba(91,127,255,0.3);
    --green: #34c47a;
    --green-dim: rgba(52,196,122,0.1);
    --green-border: rgba(52,196,122,0.25);
    --amber: #f5a623;
    --amber-dim: rgba(245,166,35,0.1);
    --amber-border: rgba(245,166,35,0.25);
    --red: #f05252;
    --red-dim: rgba(240,82,82,0.1);
    --red-border: rgba(240,82,82,0.25);
    --radius: 10px;
    --radius-lg: 14px;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    font-size: 14px;
    line-height: 1.6;
  }

  /* ── TOP NAV ── */
  .nav {
    display: flex;
    align-items: center;
    gap: 16px;
    padding: 0 32px;
    height: 52px;
    border-bottom: 1px solid var(--border);
    background: var(--bg);
    position: sticky;
    top: 0;
    z-index: 100;
  }
  .nav-logo {
    font-size: 13px;
    font-weight: 600;
    color: var(--text);
    letter-spacing: 0.02em;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .nav-logo-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--accent);
  }
  .nav-sep { flex: 1; }
  .nav-badge {
    font-size: 11px;
    padding: 3px 10px;
    border-radius: 20px;
    background: var(--accent-dim);
    border: 1px solid var(--accent-border);
    color: var(--accent);
  }
  .nav-user {
    width: 28px; height: 28px;
    border-radius: 50%;
    background: var(--bg4);
    border: 1px solid var(--border-md);
    display: flex; align-items: center; justify-content: center;
    font-size: 11px; font-weight: 600; color: var(--text-2);
  }

  /* ── LAYOUT ── */
  .shell {
    max-width: 860px;
    margin: 0 auto;
    padding: 40px 24px 80px;
  }

  /* ── STEP BAR ── */
  .steps {
    display: flex;
    align-items: center;
    margin-bottom: 36px;
  }
  .step-item {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
    font-weight: 500;
    color: var(--text-3);
    cursor: pointer;
    transition: color .2s;
  }
  .step-item.active { color: var(--text); }
  .step-item.done { color: var(--green); }
  .step-num {
    width: 22px; height: 22px;
    border-radius: 50%;
    border: 1px solid var(--border-md);
    display: flex; align-items: center; justify-content: center;
    font-size: 11px;
    background: var(--bg2);
    color: var(--text-3);
    flex-shrink: 0;
    transition: all .2s;
  }
  .step-item.active .step-num {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
  }
  .step-item.done .step-num {
    background: var(--green-dim);
    border-color: var(--green-border);
    color: var(--green);
  }
  .step-line {
    flex: 1;
    height: 1px;
    background: var(--border);
    margin: 0 12px;
  }

  /* ── SCREEN ── */
  .screen { display: none; }
  .screen.active { display: block; animation: fadeIn .25s ease; }
  @keyframes fadeIn { from { opacity:0; transform:translateY(6px); } to { opacity:1; transform:none; } }

  /* ── SECTION HEADING ── */
  .screen-title {
    font-size: 20px;
    font-weight: 600;
    margin-bottom: 4px;
  }
  .screen-sub {
    font-size: 13px;
    color: var(--text-2);
    margin-bottom: 28px;
  }

  /* ── CARDS ── */
  .card {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 20px 22px;
    margin-bottom: 14px;
  }
  .card-title {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: .06em;
    color: var(--text-3);
    text-transform: uppercase;
    margin-bottom: 14px;
  }

  /* ── TWO-COL ── */
  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 14px; }

  /* ── UPLOAD ZONE ── */
  .upload-zone {
    border: 1px dashed var(--border-md);
    border-radius: var(--radius);
    padding: 28px 20px;
    text-align: center;
    cursor: pointer;
    transition: all .2s;
    background: var(--bg3);
  }
  .upload-zone:hover { border-color: var(--accent); background: var(--accent-dim); }
  .upload-zone.filled {
    border-style: solid;
    border-color: var(--green-border);
    background: var(--green-dim);
  }
  .upload-icon {
    width: 36px; height: 36px;
    margin: 0 auto 10px;
    background: var(--bg4);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    border: 1px solid var(--border-md);
  }
  .upload-zone.filled .upload-icon {
    background: var(--green-dim);
    border-color: var(--green-border);
  }
  .upload-label { font-size: 13px; font-weight: 500; color: var(--text-2); }
  .upload-sub { font-size: 11px; color: var(--text-3); margin-top: 3px; }
  .upload-zone.filled .upload-label { color: var(--green); }
  .upload-zone.filled .upload-sub { color: var(--green); opacity:.7; }

  /* ── INPUTS ── */
  label.field-label {
    display: block;
    font-size: 12px;
    font-weight: 500;
    color: var(--text-2);
    margin-bottom: 6px;
  }
  input[type=text], textarea {
    width: 100%;
    background: var(--bg3);
    border: 1px solid var(--border-md);
    border-radius: var(--radius);
    padding: 9px 12px;
    font-size: 13px;
    font-family: 'DM Sans', sans-serif;
    color: var(--text);
    outline: none;
    transition: border-color .15s;
    margin-bottom: 12px;
  }
  input[type=text]:focus, textarea:focus { border-color: var(--accent); }
  input[type=text]::placeholder, textarea::placeholder { color: var(--text-3); }
  textarea { resize: vertical; height: 72px; }
  .hint { font-size: 11px; color: var(--text-3); margin-top: -8px; margin-bottom: 12px; }

  /* ── SECTION TAGS ── */
  .tag-grid { display: flex; flex-wrap: wrap; gap: 8px; }
  .tag {
    padding: 5px 12px;
    border-radius: 20px;
    border: 1px solid var(--border-md);
    font-size: 12px;
    color: var(--text-2);
    cursor: pointer;
    background: var(--bg3);
    transition: all .15s;
    user-select: none;
  }
  .tag:hover { border-color: var(--border-strong); color: var(--text); }
  .tag.selected {
    background: var(--accent-dim);
    border-color: var(--accent-border);
    color: var(--accent);
  }
  .tags-locked { opacity: .35; pointer-events: none; }

  /* ── BUTTONS ── */
  .btn-row { display: flex; justify-content: flex-end; gap: 10px; margin-top: 8px; }
  .btn {
    padding: 8px 20px;
    border-radius: var(--radius);
    font-size: 13px;
    font-weight: 500;
    font-family: 'DM Sans', sans-serif;
    cursor: pointer;
    border: 1px solid var(--border-md);
    background: var(--bg3);
    color: var(--text-2);
    transition: all .15s;
  }
  .btn:hover { background: var(--bg4); color: var(--text); }
  .btn-primary {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
  }
  .btn-primary:hover { background: #4a6ee0; border-color:#4a6ee0; }
  .btn:disabled { opacity:.4; cursor:not-allowed; }

  /* ── SCREEN 2: MAPPING ── */
  .summary-metrics {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    margin-bottom: 14px;
  }
  .metric-box {
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 14px;
    text-align: center;
  }
  .metric-num { font-size: 22px; font-weight: 600; }
  .metric-lbl { font-size: 11px; color: var(--text-3); margin-top: 2px; }

  .mapping-table-head {
    display: grid;
    grid-template-columns: 1fr 32px 1fr 64px;
    gap: 10px;
    font-size: 11px;
    font-weight: 600;
    letter-spacing: .05em;
    color: var(--text-3);
    text-transform: uppercase;
    padding: 0 0 10px;
    border-bottom: 1px solid var(--border);
    margin-bottom: 2px;
  }
  .mapping-row {
    display: grid;
    grid-template-columns: 1fr 32px 1fr 64px;
    gap: 10px;
    align-items: start;
    padding: 14px 0;
    border-bottom: 1px solid var(--border);
  }
  .mapping-row:last-child { border-bottom: none; }
  .map-doc, .map-code {
    background: var(--bg3);
    border-radius: var(--radius);
    padding: 10px 12px;
    font-size: 12px;
    line-height: 1.55;
  }
  .map-code { font-family: 'DM Mono', monospace; color: var(--text-2); }
  .map-section { font-size: 10px; font-weight: 600; letter-spacing:.05em; color: var(--text-3); text-transform:uppercase; margin-bottom: 4px; }
  .map-arrow { display: flex; align-items: center; justify-content: center; padding-top: 22px; color: var(--text-3); font-size: 14px; }
  .map-action { display: flex; align-items: center; justify-content: center; padding-top: 18px; }

  .conf-badge {
    display: inline-block;
    font-size: 10px;
    font-weight: 600;
    padding: 2px 8px;
    border-radius: 20px;
    margin-top: 6px;
    letter-spacing:.03em;
  }
  .conf-high { background: var(--green-dim); border: 1px solid var(--green-border); color: var(--green); }
  .conf-med { background: var(--amber-dim); border: 1px solid var(--amber-border); color: var(--amber); }

  /* ── SCREEN 3: RESULTS ── */
  .results-top {
    display: grid;
    grid-template-columns: 160px 1fr;
    gap: 24px;
    align-items: center;
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 24px;
    margin-bottom: 14px;
  }
  .score-center { text-align: center; }
  .score-label { font-size: 12px; margin-top: 8px; font-weight: 600; }
  .score-amber { color: var(--amber); }
  .score-green { color: var(--green); }
  .score-red { color: var(--red); }

  .results-meta { font-size: 12px; color: var(--text-3); margin-bottom: 14px; }
  .results-metrics {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 10px;
    margin-bottom: 16px;
  }
  .r-metric {
    background: var(--bg3);
    border-radius: var(--radius);
    padding: 12px;
    text-align: center;
    border: 1px solid var(--border);
  }
  .r-metric-val { font-size: 20px; font-weight: 600; }
  .r-metric-lbl { font-size: 11px; color: var(--text-3); margin-top: 1px; }
  .results-actions { display: flex; gap: 8px; flex-wrap: wrap; }
  .results-actions .btn { font-size: 12px; padding: 6px 14px; }

  /* findings */
  .findings-title {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: .06em;
    color: var(--text-3);
    text-transform: uppercase;
    margin-bottom: 10px;
  }
  .finding {
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    margin-bottom: 8px;
    overflow: hidden;
    transition: border-color .15s;
  }
  .finding:hover { border-color: var(--border-md); }
  .finding-hdr {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 13px 16px;
    cursor: pointer;
    background: var(--bg2);
    transition: background .15s;
    gap: 12px;
  }
  .finding-hdr:hover { background: var(--bg3); }
  .finding-hdr-left { display: flex; align-items: center; gap: 10px; }
  .finding-hdr-right { display: flex; align-items: center; gap: 16px; flex-shrink:0; }
  .finding-title { font-size: 13px; font-weight: 500; }
  .finding-score { font-size: 13px; font-weight: 600; }
  .finding-chevron { color: var(--text-3); font-size: 12px; transition: transform .2s; }
  .finding.open .finding-chevron { transform: rotate(180deg); }

  .finding-body {
    display: none;
    padding: 14px 16px;
    border-top: 1px solid var(--border);
    background: var(--bg3);
  }
  .finding.open .finding-body { display: block; animation: fadeIn .2s ease; }

  .finding-desc { font-size: 13px; color: var(--text-2); margin-bottom: 12px; line-height: 1.6; }
  .diff-cols { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 10px; }
  .diff-box { border-radius: var(--radius); padding: 10px 12px; font-size: 12px; line-height: 1.6; }
  .diff-doc { background: var(--accent-dim); border: 1px solid var(--accent-border); }
  .diff-code { background: var(--bg4); border: 1px solid var(--border-md); font-family: 'DM Mono', monospace; color: var(--text-2); }
  .diff-head { font-size: 10px; font-weight: 600; letter-spacing:.05em; color: var(--text-3); text-transform:uppercase; margin-bottom:6px; }
  .finding-severity { font-size: 11px; color: var(--text-3); }

  /* badges */
  .badge {
    display: inline-flex;
    align-items: center;
    font-size: 11px;
    font-weight: 600;
    padding: 3px 9px;
    border-radius: 20px;
    letter-spacing:.02em;
    flex-shrink:0;
  }
  .badge-pass { background: var(--green-dim); border: 1px solid var(--green-border); color: var(--green); }
  .badge-warn { background: var(--amber-dim); border: 1px solid var(--amber-border); color: var(--amber); }
  .badge-fail { background: var(--red-dim); border: 1px solid var(--red-border); color: var(--red); }

  /* progress bar */
  .bar-wrap { width: 60px; height: 4px; background: var(--bg4); border-radius: 2px; }
  .bar-fill { height: 4px; border-radius: 2px; }

  /* toggle remove btn */
  .remove-btn {
    width: 22px; height: 22px;
    border-radius: 50%;
    border: 1px solid var(--border-md);
    background: var(--bg4);
    color: var(--text-3);
    cursor: pointer;
    font-size: 14px;
    display: flex; align-items: center; justify-content: center;
    transition: all .15s;
    flex-shrink: 0;
  }
  .remove-btn:hover { border-color: var(--red-border); color: var(--red); background: var(--red-dim); }
  .remove-btn.removed { background: var(--bg3); color: var(--border-md); border-color: var(--border); cursor:default; opacity:.5; }

  /* loading overlay */
  .loading-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(13,15,18,0.85);
    z-index: 200;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 16px;
  }
  .loading-overlay.visible { display: flex; }
  .spinner {
    width: 36px; height: 36px;
    border: 2px solid var(--border-md);
    border-top-color: var(--accent);
    border-radius: 50%;
    animation: spin .7s linear infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }
  .loading-text { font-size: 13px; color: var(--text-2); }
  .loading-steps { display:flex; flex-direction:column; gap:6px; margin-top:4px; }
  .loading-step { font-size: 12px; color: var(--text-3); display:flex; align-items:center; gap:8px; }
  .loading-step.done-step { color: var(--green); }
  .loading-step.active-step { color: var(--text-2); }

  code { font-family: 'DM Mono', monospace; font-size: 12px; background: var(--bg4); padding: 1px 5px; border-radius: 4px; color: var(--text-2); }

  @media (max-width: 600px) {
    .two-col { grid-template-columns: 1fr; }
    .results-top { grid-template-columns: 1fr; }
    .diff-cols { grid-template-columns: 1fr; }
    .mapping-table-head, .mapping-row { grid-template-columns: 1fr; }
    .map-arrow, .map-action { display: none; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav class="nav">
  <div class="nav-logo">
    <div class="nav-logo-dot"></div>
    Model vs Code
  </div>
  <div class="nav-sep"></div>
  <div class="nav-badge">Manual Comparison</div>
  <div class="nav-user">AM</div>
</nav>

<!-- LOADING OVERLAY -->
<div class="loading-overlay" id="loading">
  <div class="spinner"></div>
  <div class="loading-text" id="loading-text">Initialising comparison engine...</div>
  <div class="loading-steps">
    <div class="loading-step" id="ls1">Parsing document sections</div>
    <div class="loading-step" id="ls2">Embedding doc chunks into vector store</div>
    <div class="loading-step" id="ls3">Parsing AST from source code</div>
    <div class="loading-step" id="ls4">Running semantic alignment (LLM judge)</div>
    <div class="loading-step" id="ls5">Aggregating scores and findings</div>
  </div>
</div>

<div class="shell">

  <!-- STEP BAR -->
  <div class="steps">
    <div class="step-item active" id="step1-item" onclick="goToScreen(1)">
      <div class="step-num" id="sn1">1</div>
      Upload &amp; configure
    </div>
    <div class="step-line"></div>
    <div class="step-item" id="step2-item" onclick="goToScreen(2)">
      <div class="step-num" id="sn2">2</div>
      Review sections
    </div>
    <div class="step-line"></div>
    <div class="step-item" id="step3-item" onclick="goToScreen(3)">
      <div class="step-num" id="sn3">3</div>
      Results
    </div>
  </div>

  <!-- ════════════════════════════ SCREEN 1 ════════════════════════════ -->
  <div class="screen active" id="screen1">
    <div class="screen-title">New comparison</div>
    <div class="screen-sub">Upload the model documentation and point to the source code — the AI will parse sections for you to review.</div>

    <div class="two-col">
      <!-- Doc upload -->
      <div class="card">
        <div class="card-title">Model document</div>
        <div class="upload-zone" id="doc-zone" onclick="simulateDocUpload()">
          <div class="upload-icon">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#565c6b" stroke-width="1.5"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="12" y1="18" x2="12" y2="12"/><line x1="9" y1="15" x2="15" y2="15"/></svg>
          </div>
          <div class="upload-label" id="doc-label">Drop PDF or Word file here</div>
          <div class="upload-sub" id="doc-sub">or click to browse</div>
        </div>
      </div>

      <!-- Code input -->
      <div class="card">
        <div class="card-title">Source code</div>
        <label class="field-label">GitLab repository URL</label>
        <input type="text" value="https://gitlab.nomura.com/collateral/ir-model" />
        <label class="field-label">Business logic file path</label>
        <input type="text" id="filepath-input" value="src/business/model_logic.py" />
        <div class="hint">Default: <code>src/business/</code> — override per repo convention</div>
        <label class="field-label">Branch</label>
        <input type="text" value="main" style="margin-bottom:0"/>
      </div>
    </div>

    <!-- Section tags — locked until doc uploaded -->
    <div class="card" id="tags-card">
      <div class="card-title">
        Sections to compare
        <span style="font-weight:400;color:var(--text-3);text-transform:none;letter-spacing:0;font-size:11px"> — extracted from your document by AI</span>
      </div>
      <div id="tags-locked-hint" style="font-size:12px;color:var(--text-3);margin-bottom:12px">Upload a document first — the AI will extract sections. Then pick which ones to focus on.</div>
      <div class="tag-grid tags-locked" id="tag-grid">
        <div class="tag selected" onclick="toggleTag(this)">Methodology</div>
        <div class="tag selected" onclick="toggleTag(this)">Inputs &amp; parameters</div>
        <div class="tag selected" onclick="toggleTag(this)">Outputs &amp; expected values</div>
        <div class="tag" onclick="toggleTag(this)">Business rules</div>
        <div class="tag" onclick="toggleTag(this)">Edge case handling</div>
        <div class="tag selected" onclick="toggleTag(this)">Formulas &amp; calculations</div>
        <div class="tag" onclick="toggleTag(this)">Data transformations</div>
      </div>
    </div>

    <!-- Notes -->
    <div class="card" style="background:var(--bg3)">
      <div class="card-title">Comparison notes <span style="font-weight:400;text-transform:none;letter-spacing:0;font-size:11px">(optional)</span></div>
      <textarea placeholder="e.g. Focus on the reserve calculation logic in §4.2 — this was recently updated in the codebase and we want to verify alignment before next release."></textarea>
    </div>

    <div class="btn-row">
      <button class="btn">Save draft</button>
      <button class="btn btn-primary" id="next1-btn" onclick="goScreen1to2()" disabled>Review sections →</button>
    </div>
  </div>

  <!-- ════════════════════════════ SCREEN 2 ════════════════════════════ -->
  <div class="screen" id="screen2">
    <div class="screen-title">Review section mappings</div>
    <div class="screen-sub">The AI parsed your document and mapped 5 sections to code locations. Confirm the mappings — remove any you don't want included — then run the comparison.</div>

    <div class="summary-metrics">
      <div class="metric-box"><div class="metric-num" style="color:var(--text)">5</div><div class="metric-lbl">Sections mapped</div></div>
      <div class="metric-box"><div class="metric-num" style="color:var(--green)">3</div><div class="metric-lbl">High confidence</div></div>
      <div class="metric-box"><div class="metric-num" style="color:var(--amber)">2</div><div class="metric-lbl">Review suggested</div></div>
    </div>

    <div class="card">
      <div class="mapping-table-head">
        <div>Doc section</div>
        <div></div>
        <div>Mapped code</div>
        <div style="text-align:center">Include</div>
      </div>

      <div class="mapping-row" id="mr1">
        <div class="map-doc">
          <div class="map-section">Methodology — §3.1</div>
          Reserve calculation uses a discounted cash flow approach with daily compounding and a model-specific discount rate.
          <div><span class="conf-badge conf-high">High confidence</span></div>
        </div>
        <div class="map-arrow">→</div>
        <div class="map-code">
          <div class="map-section">Function</div>
          calculate_reserve_dcf()<br/>
          <span style="color:var(--text-3)">line 142–189</span>
        </div>
        <div class="map-action"><button class="remove-btn" onclick="toggleRemove(this,'mr1')" title="Remove">×</button></div>
      </div>

      <div class="mapping-row" id="mr2">
        <div class="map-doc">
          <div class="map-section">Inputs &amp; parameters — §2.4</div>
          Model accepts notional, maturity date, discount rate, and collateral haircut as primary inputs.
          <div><span class="conf-badge conf-high">High confidence</span></div>
        </div>
        <div class="map-arrow">→</div>
        <div class="map-code">
          <div class="map-section">Function signature</div>
          def run_model(notional,<br/>  maturity, rate, haircut)<br/>
          <span style="color:var(--text-3)">line 44</span>
        </div>
        <div class="map-action"><button class="remove-btn" onclick="toggleRemove(this,'mr2')" title="Remove">×</button></div>
      </div>

      <div class="mapping-row" id="mr3">
        <div class="map-doc">
          <div class="map-section">Formulas — §3.3</div>
          Haircut adjustment applied post-discount, not pre-discount, per Basel III guidance on margin calculations.
          <div><span class="conf-badge conf-high">High confidence</span></div>
        </div>
        <div class="map-arrow">→</div>
        <div class="map-code">
          <div class="map-section">Function</div>
          apply_haircut_adjustment()<br/>
          <span style="color:var(--text-3)">line 201–218</span>
        </div>
        <div class="map-action"><button class="remove-btn" onclick="toggleRemove(this,'mr3')" title="Remove">×</button></div>
      </div>

      <div class="mapping-row" id="mr4">
        <div class="map-doc">
          <div class="map-section">Edge cases — §4.1</div>
          Zero notional positions should return a reserve of zero without executing the DCF pipeline at all.
          <div><span class="conf-badge conf-med">Review suggested</span></div>
        </div>
        <div class="map-arrow">→</div>
        <div class="map-code">
          <div class="map-section">Possible match</div>
          validate_inputs()<br/>
          <span style="color:var(--amber)">partial match — verify</span>
        </div>
        <div class="map-action"><button class="remove-btn" onclick="toggleRemove(this,'mr4')" title="Remove">×</button></div>
      </div>

      <div class="mapping-row" id="mr5">
        <div class="map-doc">
          <div class="map-section">Outputs — §5.0</div>
          Output is a reserve amount in base currency, rounded to 2dp, accompanied by an audit record.
          <div><span class="conf-badge conf-med">Review suggested</span></div>
        </div>
        <div class="map-arrow">→</div>
        <div class="map-code">
          <div class="map-section">Two functions</div>
          format_output()<br/>write_audit()<br/>
          <span style="color:var(--amber)">confirm scope</span>
        </div>
        <div class="map-action"><button class="remove-btn" onclick="toggleRemove(this,'mr5')" title="Remove">×</button></div>
      </div>
    </div>

    <div class="btn-row">
      <button class="btn" onclick="goToScreen(1)">← Back</button>
      <button class="btn btn-primary" onclick="runComparison()">Run comparison →</button>
    </div>
  </div>

  <!-- ════════════════════════════ SCREEN 3 ════════════════════════════ -->
  <div class="screen" id="screen3">
    <div class="screen-title">Comparison results</div>
    <div class="screen-sub">IR Collateral Model v3 vs <code>model_logic.py</code> — branch: main</div>

    <!-- Score summary -->
    <div class="results-top">
      <div class="score-center">
        <svg width="130" height="130" viewBox="0 0 130 130">
          <circle cx="65" cy="65" r="54" fill="none" stroke="#21262f" stroke-width="9"/>
          <circle cx="65" cy="65" r="54" fill="none" stroke="#f5a623" stroke-width="9"
            stroke-dasharray="339" stroke-dashoffset="119"
            stroke-linecap="round" transform="rotate(-90 65 65)"/>
          <text x="65" y="60" text-anchor="middle" font-size="30" font-weight="600" font-family="DM Sans" fill="#e8eaf0">65</text>
          <text x="65" y="78" text-anchor="middle" font-size="12" font-family="DM Sans" fill="#565c6b">/100</text>
        </svg>
        <div class="score-label score-amber">Amber — needs review</div>
      </div>
      <div>
        <div class="results-meta">5 sections compared &bull; Run completed just now &bull; Doc: IR_Collateral_Model_v3.pdf (68 pages)</div>
        <div class="results-metrics">
          <div class="r-metric"><div class="r-metric-val" style="color:var(--green)">3</div><div class="r-metric-lbl">Aligned</div></div>
          <div class="r-metric"><div class="r-metric-val" style="color:var(--amber)">1</div><div class="r-metric-lbl">Partial</div></div>
          <div class="r-metric"><div class="r-metric-val" style="color:var(--red)">1</div><div class="r-metric-lbl">Mismatched</div></div>
        </div>
        <div class="results-actions">
          <button class="btn">Export PDF report</button>
          <button class="btn">Copy share link</button>
          <button class="btn" onclick="alert('AI context window pre-loaded with these results. In the full system, this opens a side panel for Q&A.')">Ask AI about results</button>
          <button class="btn" onclick="runAgain()">Run again</button>
        </div>
      </div>
    </div>

    <div class="findings-title">Section breakdown — click to expand</div>

    <!-- FINDING 1 — FAIL (pre-open) -->
    <div class="finding open" id="f1">
      <div class="finding-hdr" onclick="toggleFinding('f1')">
        <div class="finding-hdr-left">
          <span class="badge badge-fail">Mismatch</span>
          <span class="finding-title">Formulas §3.3 — Haircut adjustment ordering</span>
        </div>
        <div class="finding-hdr-right">
          <div style="text-align:right">
            <div style="font-size:11px;color:var(--text-3)">Alignment</div>
            <div class="finding-score" style="color:var(--red)">28%</div>
          </div>
          <div class="bar-wrap"><div class="bar-fill" style="width:28%;background:var(--red)"></div></div>
          <div class="finding-chevron">▾</div>
        </div>
      </div>
      <div class="finding-body">
        <div class="finding-desc">The doc specifies haircut is applied <em>post-discount</em> per Basel III. The code applies it <em>pre-discount</em>. This ordering difference materially affects the reserve calculation output — the pre-discount application underestimates reserve in high-haircut scenarios.</div>
        <div class="diff-cols">
          <div class="diff-box diff-doc">
            <div class="diff-head">Doc says — §3.3</div>
            "Haircut adjustment shall be applied after the discounting step to ensure Basel III compliance with post-discount margin calculations."
          </div>
          <div class="diff-box diff-code">
            <div class="diff-head">Code does — line 203</div>
            discounted = apply_haircut(notional, haircut)<br/>reserve = dcf(discounted, rate, maturity)
          </div>
        </div>
        <div class="finding-severity">Severity: <strong>High</strong> &bull; Suggested action: Raise with model owner before next release</div>
      </div>
    </div>

    <!-- FINDING 2 — WARN -->
    <div class="finding" id="f2">
      <div class="finding-hdr" onclick="toggleFinding('f2')">
        <div class="finding-hdr-left">
          <span class="badge badge-warn">Partial</span>
          <span class="finding-title">Edge cases §4.1 — Zero notional handling</span>
        </div>
        <div class="finding-hdr-right">
          <div style="text-align:right">
            <div style="font-size:11px;color:var(--text-3)">Alignment</div>
            <div class="finding-score" style="color:var(--amber)">61%</div>
          </div>
          <div class="bar-wrap"><div class="bar-fill" style="width:61%;background:var(--amber)"></div></div>
          <div class="finding-chevron">▾</div>
        </div>
      </div>
      <div class="finding-body">
        <div class="finding-desc">Doc says zero notional should skip DCF entirely and return zero. Code returns zero correctly but still runs the full validation pipeline before short-circuiting — not a calculation error but a performance and audit trail concern.</div>
        <div class="finding-severity">Severity: <strong>Low</strong> &bull; Suggested action: Confirm intent with developer — may be deliberate for audit completeness</div>
      </div>
    </div>

    <!-- FINDING 3 — PASS -->
    <div class="finding" id="f3">
      <div class="finding-hdr" onclick="toggleFinding('f3')">
        <div class="finding-hdr-left">
          <span class="badge badge-pass">Aligned</span>
          <span class="finding-title">Methodology §3.1 — DCF reserve calculation</span>
        </div>
        <div class="finding-hdr-right">
          <div style="text-align:right">
            <div style="font-size:11px;color:var(--text-3)">Alignment</div>
            <div class="finding-score" style="color:var(--green)">94%</div>
          </div>
          <div class="bar-wrap"><div class="bar-fill" style="width:94%;background:var(--green)"></div></div>
          <div class="finding-chevron">▾</div>
        </div>
      </div>
      <div class="finding-body">
        <div class="finding-desc">Code correctly implements daily compounding DCF as described. Discount factor formula matches the doc exactly. Compounding frequency and rate handling both confirmed.</div>
        <div class="finding-severity">Severity: <strong>None</strong> &bull; No action required</div>
      </div>
    </div>

    <!-- FINDING 4 — PASS -->
    <div class="finding" id="f4">
      <div class="finding-hdr" onclick="toggleFinding('f4')">
        <div class="finding-hdr-left">
          <span class="badge badge-pass">Aligned</span>
          <span class="finding-title">Inputs §2.4 — Parameter signature</span>
        </div>
        <div class="finding-hdr-right">
          <div style="text-align:right">
            <div style="font-size:11px;color:var(--text-3)">Alignment</div>
            <div class="finding-score" style="color:var(--green)">96%</div>
          </div>
          <div class="bar-wrap"><div class="bar-fill" style="width:96%;background:var(--green)"></div></div>
          <div class="finding-chevron">▾</div>
        </div>
      </div>
      <div class="finding-body">
        <div class="finding-desc">All four documented input parameters present and correctly typed. No undocumented parameters found. Minor: <code>haircut</code> parameter lacks a bounds check mentioned in §2.4 footnote — value accepted outside 0–1 range.</div>
        <div class="finding-severity">Severity: <strong>Low</strong> &bull; Suggested action: Add input bounds validation</div>
      </div>
    </div>

    <!-- FINDING 5 — PASS -->
    <div class="finding" id="f5">
      <div class="finding-hdr" onclick="toggleFinding('f5')">
        <div class="finding-hdr-left">
          <span class="badge badge-pass">Aligned</span>
          <span class="finding-title">Outputs §5.0 — Reserve amount + audit record</span>
        </div>
        <div class="finding-hdr-right">
          <div style="text-align:right">
            <div style="font-size:11px;color:var(--text-3)">Alignment</div>
            <div class="finding-score" style="color:var(--green)">88%</div>
          </div>
          <div class="bar-wrap"><div class="bar-fill" style="width:88%;background:var(--green)"></div></div>
          <div class="finding-chevron">▾</div>
        </div>
      </div>
      <div class="finding-body">
        <div class="finding-desc">Output rounding to 2dp confirmed. Audit record written correctly. Minor gap: audit record is missing the <code>doc_version</code> field mentioned in §5.2 — present in doc, absent in <code>write_audit()</code>.</div>
        <div class="finding-severity">Severity: <strong>Low</strong> &bull; Suggested action: Add <code>doc_version</code> to audit record schema</div>
      </div>
    </div>

    <div style="margin-top:28px;display:flex;justify-content:space-between;align-items:center">
      <button class="btn" onclick="goToScreen(1)">← New comparison</button>
      <div style="font-size:11px;color:var(--text-3)">Run ID: MVC-2024-0042 &bull; Saved to history</div>
    </div>
  </div>

</div><!-- /shell -->

<script>
  let docUploaded = false;

  function simulateDocUpload() {
    if (docUploaded) return;
    docUploaded = true;
    const zone = document.getElementById('doc-zone');
    zone.classList.add('filled');
    zone.querySelector('.upload-icon').innerHTML = '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#34c47a" stroke-width="2"><polyline points="20 6 9 17 4 12"/></svg>';
    document.getElementById('doc-label').textContent = 'IR_Collateral_Model_v3.pdf';
    document.getElementById('doc-sub').textContent = '68 pages — click to replace';
    document.getElementById('tags-locked-hint').textContent = 'AI extracted 7 sections from your document. Select which to include:';
    document.getElementById('tag-grid').classList.remove('tags-locked');
    document.getElementById('next1-btn').disabled = false;
  }

  function toggleTag(el) { el.classList.toggle('selected'); }

  function goScreen1to2() { goToScreen(2); }

  function goToScreen(n) {
    [1,2,3].forEach(i => {
      document.getElementById('screen'+i).classList.toggle('active', i===n);
      const item = document.getElementById('step'+i+'-item');
      item.classList.remove('active','done');
      if (i < n) item.classList.add('done');
      else if (i === n) item.classList.add('active');
      const sn = document.getElementById('sn'+i);
      sn.textContent = i < n ? '✓' : i;
    });
    window.scrollTo({top:0, behavior:'smooth'});
  }

  function runComparison() {
    const overlay = document.getElementById('loading');
    overlay.classList.add('visible');
    const steps = ['ls1','ls2','ls3','ls4','ls5'];
    const labels = [
      'Parsing document sections...',
      'Embedding doc chunks...',
      'Parsing AST from source code...',
      'Running LLM semantic judge...',
      'Aggregating scores...'
    ];
    let i = 0;
    function next() {
      if (i > 0) {
        document.getElementById(steps[i-1]).classList.remove('active-step');
        document.getElementById(steps[i-1]).classList.add('done-step');
        document.getElementById(steps[i-1]).textContent = '✓ ' + document.getElementById(steps[i-1]).textContent.replace('✓ ','');
      }
      if (i < steps.length) {
        document.getElementById('loading-text').textContent = labels[i];
        document.getElementById(steps[i]).classList.add('active-step');
        i++;
        setTimeout(next, 900);
      } else {
        setTimeout(() => {
          overlay.classList.remove('visible');
          goToScreen(3);
        }, 400);
      }
    }
    next();
  }

  function toggleFinding(id) {
    document.getElementById(id).classList.toggle('open');
  }

  function toggleRemove(btn, rowId) {
    const row = document.getElementById(rowId);
    if (btn.classList.contains('removed')) return;
    btn.classList.add('removed');
    btn.textContent = '—';
    row.style.opacity = '0.35';
  }

  function runAgain() { goToScreen(1); docUploaded = false; }
</script>
</body>
</html>
