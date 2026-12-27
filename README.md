<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dengue Hazard Classification &amp; Climate Analytics (Academic Submission)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    /* Civic analytics design tokens: neutral authority without official state impersonation */
    :root {
      --navy: #0b2545;
      --navy-2: #13315c;
      --sky: #38bdf8;
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --border: #cbd5e1;
      --warn-bg: #fffbeb;
      --warn-border: #d97706;
      --ok: #0f766e;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      font-family: "Inter", system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      overflow-x: hidden;
    }

    header {
      background: linear-gradient(135deg, var(--navy), var(--navy-2));
      color: #ffffff;
      padding: 22px 24px;
      border-bottom: 3px solid var(--sky);
    }

    .header-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      justify-content: space-between;
      align-items: center;
    }

    .brand-row {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .brand-icon {
      width: 44px;
      height: 44px;
      border-radius: 10px;
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.24);
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }

    .badge-pill {
      display: inline-block;
      font-size: 11px;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      font-weight: 700;
      color: #bae6fd;
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(186, 230, 253, 0.35);
      padding: 2px 8px;
      border-radius: 999px;
    }

    .header-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }

    .tool-badge {
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.25);
      padding: 8px 12px;
      border-radius: 8px;
      font-size: 12.5px;
      line-height: 1.3;
    }

    button {
      background: #ffffff;
      color: var(--navy);
      border: none;
      padding: 10px 14px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 13px;
      cursor: pointer;
      transition: transform 0.12s ease, opacity 0.15s ease;
    }

    button:hover {
      opacity: 0.94;
      transform: translateY(-1px);
    }

    button.secondary {
      background: var(--sky);
      color: #062033;
    }

    /* Wrapping top navigation prevents horizontal scrollbars on narrow screens */
    nav {
      background: #ffffff;
      border-bottom: 1px solid var(--border);
      padding: 10px 24px;
      position: sticky;
      top: 0;
      z-index: 20;
    }

    .nav-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      gap: 8px 18px;
      font-size: 14px;
      font-weight: 600;
    }

    .nav-inner a {
      color: var(--navy-2);
      text-decoration: none;
      padding: 4px 6px;
      border-radius: 6px;
    }

    .nav-inner a:hover {
      background: #f1f5f9;
      color: var(--navy);
    }

    main {
      max-width: 1200px;
      margin: 22px auto 52px;
      padding: 0 24px;
      display: grid;
      gap: 18px;
    }

    .banner {
      background: var(--warn-bg);
      border: 1px solid var(--warn-border);
      border-left: 5px solid var(--warn-border);
      border-radius: 8px;
      padding: 14px 16px;
      font-size: 14px;
      color: #334155;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(225px, 1fr));
      gap: 14px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 16px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
      gap: 16px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 18px;
      box-shadow: 0 1px 2px rgba(15, 23, 42, 0.04);
    }

    .card h2 {
      margin: 0 0 8px;
      font-size: 18px;
      color: var(--navy);
    }

    .muted-note {
      font-size: 12.5px;
      color: var(--muted);
      margin: 0;
    }

    .kpi-val {
      font-size: 28px;
      font-weight: 800;
      color: var(--navy);
      margin-top: 4px;
    }

    .kpi-sub {
      font-size: 13px;
      color: var(--muted);
    }

    .table-wrap {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 14px;
    }

    th,
    td {
      padding: 11px 12px;
      border-bottom: 1px solid var(--border);
      text-align: left;
      vertical-align: top;
    }

    th {
      background: #f8fafc;
      color: var(--navy);
      font-weight: 700;
    }

    .bar-wrap {
      background: #e2e8f0;
      border-radius: 999px;
      height: 10px;
      overflow: hidden;
      margin-top: 4px;
    }

    .bar {
      height: 100%;
      background: linear-gradient(90deg, var(--navy), #0284c7);
      border-radius: 999px;
    }

    .pipeline {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(195px, 1fr));
      gap: 10px;
      margin-top: 12px;
    }

    .step {
      border: 1px solid var(--border);
      border-left: 4px solid var(--ok);
      border-radius: 8px;
      padding: 13px;
      background: #f8fafc;
      font-size: 13.5px;
    }

    .step-tag {
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--ok);
      letter-spacing: 0.04em;
      margin-bottom: 4px;
    }

    ul.sources {
      margin: 10px 0 0;
      padding-left: 20px;
      display: grid;
      gap: 8px;
      font-size: 14px;
    }

    a {
      color: #0369a1;
    }

    code {
      background: #f1f5f9;
      padding: 2px 6px;
      border-radius: 4px;
      font-size: 12.5px;
      color: #0f172a;
    }

    .toast {
      margin-top: 12px;
      font-size: 13px;
      color: var(--ok);
      font-weight: 600;
      min-height: 20px;
    }

    @media print {
      .header-actions,
      nav {
        display: none;
      }
      body {
        background: #ffffff;
      }
      .card,
      .banner {
        box-shadow: none;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="header-inner">
      <div class="brand-row">
        <div class="brand-icon" aria-hidden="true">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#bae6fd" stroke-width="2">
            <path d="M3 3v18h18" />
            <path d="M7 14l4-4 3 3 5-6" />
          </svg>
        </div>
        <div>
          <span class="badge-pill">Academic Competition Prototype</span>
          <h1 style="margin:6px 0 3px;font-size:23px;line-height:1.25;">
            Dengue Hazard Classification &amp; Climate Analytics (Academic Submission)
          </h1>
          <div style="font-size:13.5px;opacity:0.9;">
            Civic analytics UI · RapidMiner Auto Model benchmarks, climate infographics &amp; illustrative risk simulator
          </div>
        </div>
      </div>

      <div class="header-actions">
        <div class="tool-badge">
          <strong>MODELING TOOL</strong><br />
          RapidMiner AI Studio 2609
        </div>
        <button type="button" onclick="downloadSamplePreviewCSV()">Download Sample CSV</button>
        <button type="button" class="secondary" onclick="window.print()">Print Report</button>
      </div>
    </div>
  </header>

  <nav aria-label="Dashboard sections">
    <div class="nav-inner">
      <a href="#metrics">Key Metrics</a>
      <a href="#about">About &amp; Solution</a>
      <a href="#infographics">Infographics</a>
      <a href="#models">Model Results &amp; Role</a>
      <a href="#pipeline">3-Branch Pipeline</a>
      <a href="#sources">Datasets &amp; Sources</a>
      <a href="#simulator">Quick Risk Simulator</a>
    </div>
  </nav>

  <main>
    <div class="banner" role="note">
      <strong>Academic Non-Affiliation Note:</strong> Independent competition submission; not affiliated with or endorsed
      by any government agency. Public reference sources are NASA POWER (weather) and OpenDengue (dengue context);
      local/derived modeling artifacts are presented for research evaluation rather than clinical reporting.
    </div>

    <!-- 1. KPI Strip -->
    <section id="metrics" class="grid-4" aria-label="Key Metrics">
      <div class="card">
        <div class="kpi-sub">Random Forest (Champion)</div>
        <div class="kpi-val">97.4%</div>
        <div class="kpi-sub">2.6% error · Gains 102</div>
      </div>
      <div class="card">
        <div class="kpi-sub">Multi-Target GBT</div>
        <div class="kpi-val">96.8%</div>
        <div class="kpi-sub">Cases &amp; deaths branches · Gains 98</div>
      </div>
      <div class="card">
        <div class="kpi-sub">Modeling Ledger Scope</div>
        <div class="kpi-val">528 rows</div>
        <div class="kpi-sub">District-level merged observations</div>
      </div>
      <div class="card">
        <div class="kpi-sub">Engineered Climate Feature</div>
        <div class="kpi-val">rain_temp_index</div>
        <div class="kpi-sub">Non-linear thermal-moisture index</div>
      </div>
    </section>

    <!-- 2. About, Problem & Proposed Solution -->
    <section id="about" class="card" aria-label="About, Problem and Proposed Solution">
      <h2>About, Problem Statement &amp; Proposed Solution</h2>
      <p class="muted-note">
        This prototype documents how lagged meteorological signals and multi-target machine learning support earlier
        dengue risk screening and post-hoc auditability.
      </p>
      <div class="grid-3" style="margin-top:14px;">
        <div class="step" style="border-left-color:var(--navy);">
          <div class="step-tag" style="color:var(--navy);">Problem</div>
          <strong>Delayed Breeding Thresholds</strong><br />
          Case reports lag mosquito proliferation, while static linear thresholds miss bimodal heat-dry and
          monsoon-humidity risk regimes.
        </div>
        <div class="step">
          <div class="step-tag">Proposed Solution</div>
          <strong>46-Feature Workflow &amp; 3-Branch AI</strong><br />
          Aligns <code>rain_lag1-4</code>, <code>temp_lag1-4</code>, <code>humidity_lag1-4</code>, <code>rain_28d</code>,
          and <code>month_sin/cos</code> across hazard, GBT cases, and GBT deaths branches.
        </div>
        <div class="step" style="border-left-color:#0284c7;">
          <div class="step-tag" style="color:#0284c7;">Anomaly Auditing</div>
          <strong>Residual &amp; Spike Review</strong><br />
          Combines ensemble hazard predictions with anomaly flags (<code>anomalies_dl_final.csv</code>) to surface
          unexpected surges and reporting artifacts.
        </div>
      </div>
    </section>

    <!-- 3. Offline-Safe Inline SVG Infographics -->
    <section id="infographics" class="grid-2" aria-label="Infographics">
      <div class="card">
        <h2>Accuracy vs. Error Bars</h2>
        <p class="muted-note">Auto Model accuracy (%) and classification error (%) across benchmarked models.</p>
        <svg viewBox="0 0 460 225" width="100%" role="img" aria-label="Accuracy vs Error bars" style="margin-top:10px;">
          <rect x="0" y="0" width="460" height="225" fill="#f8fafc" rx="8" stroke="#e2e8f0" />
          <text x="16" y="24" font-size="11.5" fill="#0b2545" font-weight="700">Accuracy vs. Error (%)</text>
          <rect x="295" y="14" width="10" height="10" fill="#0b2545" rx="2" /><text x="310" y="23" font-size="10.5" fill="#334155">Acc</text>
          <rect x="362" y="14" width="10" height="10" fill="#d97706" rx="2" /><text x="377" y="23" font-size="10.5" fill="#334155">Err</text>

          <text x="16" y="56" font-size="11.5" fill="#0f172a" font-weight="600">Random Forest</text>
          <rect x="148" y="44" width="214" height="13" fill="#0b2545" rx="3" />
          <rect x="362" y="44" width="12" height="13" fill="#d97706" rx="2" />
          <text x="380" y="55" font-size="11" fill="#0f172a" font-weight="700">97.4% / 2.6%</text>

          <text x="16" y="88" font-size="11.5" fill="#0f172a" font-weight="600">GBT Multi-Target</text>
          <rect x="148" y="76" width="212" height="13" fill="#13315c" rx="3" />
          <rect x="360" y="76" width="14" height="13" fill="#d97706" rx="2" />
          <text x="380" y="87" font-size="11" fill="#0f172a" font-weight="700">96.8% / 3.2%</text>

          <text x="16" y="120" font-size="11.5" fill="#0f172a" font-weight="600">Logistic Reg.</text>
          <rect x="148" y="108" width="212" height="13" fill="#0f766e" rx="3" />
          <rect x="360" y="108" width="14" height="13" fill="#d97706" rx="2" />
          <text x="380" y="119" font-size="11" fill="#0f172a" font-weight="700">96.7% / 3.3%</text>

          <text x="16" y="152" font-size="11.5" fill="#0f172a" font-weight="600">Fast Large Margin</text>
          <rect x="148" y="140" width="145" height="13" fill="#0284c7" rx="3" />
          <rect x="293" y="140" width="75" height="13" fill="#d97706" rx="2" />
          <text x="374" y="151" font-size="11" fill="#0f172a" font-weight="700">66.0% / 34.0%</text>

          <text x="16" y="184" font-size="11.5" fill="#0f172a" font-weight="600">SVM</text>
          <rect x="148" y="172" width="75" height="13" fill="#64748b" rx="3" />
          <rect x="223" y="172" width="145" height="13" fill="#d97706" rx="2" />
          <text x="374" y="183" font-size="11" fill="#0f172a" font-weight="700">34.0% / 66.0%</text>
        </svg>
      </div>

      <div class="card">
        <h2>Runtime &amp; Gains</h2>
        <p class="muted-note">Execution runtime (ms) annotated with cumulative gains (RF +102, GBT +98, LR +86).</p>
        <svg viewBox="0 0 460 225" width="100%" role="img" aria-label="Runtime and Gains" style="margin-top:10px;">
          <rect x="0" y="0" width="460" height="225" fill="#f8fafc" rx="8" stroke="#e2e8f0" />
          <line x1="56" y1="176" x2="432" y2="176" stroke="#94a3b8" stroke-width="1.2" />

          <rect x="74" y="42" width="44" height="134" fill="#0b2545" rx="4" />
          <text x="96" y="36" text-anchor="middle" font-size="10.5" fill="#0b2545" font-weight="700">5,425ms</text>
          <text x="96" y="194" text-anchor="middle" font-size="10" fill="#334155">RF (+102)</text>

          <rect x="150" y="74" width="44" height="102" fill="#13315c" rx="4" />
          <text x="172" y="68" text-anchor="middle" font-size="10.5" fill="#13315c" font-weight="700">4,180ms</text>
          <text x="172" y="194" text-anchor="middle" font-size="10" fill="#334155">GBT (+98)</text>

          <rect x="226" y="80" width="44" height="96" fill="#64748b" rx="4" />
          <text x="248" y="74" text-anchor="middle" font-size="10.5" fill="#475569" font-weight="700">3,897ms</text>
          <text x="248" y="194" text-anchor="middle" font-size="10" fill="#334155">SVM (-96)</text>

          <rect x="302" y="120" width="44" height="56" fill="#0284c7" rx="4" />
          <text x="324" y="114" text-anchor="middle" font-size="10.5" fill="#0284c7" font-weight="700">2,291ms</text>
          <text x="324" y="194" text-anchor="middle" font-size="10" fill="#334155">FLM (+4)</text>

          <rect x="378" y="139" width="44" height="37" fill="#0f766e" rx="4" />
          <text x="400" y="133" text-anchor="middle" font-size="10.5" fill="#0f766e" font-weight="700">1,490ms</text>
          <text x="400" y="194" text-anchor="middle" font-size="10" fill="#334155">LR (+86)</text>
        </svg>
      </div>

      <div class="card">
        <h2>Wk -4 to Wk 0 Climate-to-Outbreak Lag Timeline</h2>
        <p class="muted-note">Sequential buildup of lagged rainfall, humidity, and outbreak risk signals.</p>
        <svg viewBox="0 0 460 215" width="100%" role="img" aria-label="Climate to outbreak lag timeline" style="margin-top:10px;">
          <rect x="0" y="0" width="460" height="215" fill="#f8fafc" rx="8" stroke="#e2e8f0" />
          <polyline fill="none" stroke="#0284c7" stroke-width="3" points="56,145 145,92 234,76 323,110 412,126" />
          <polyline fill="none" stroke="#0f766e" stroke-width="2.5" stroke-dasharray="5 3" points="56,138 145,118 234,88 323,78 412,84" />
          <polyline fill="none" stroke="#d97706" stroke-width="3" points="56,162 145,142 234,112 323,74 412,48" />
          <circle cx="56" cy="145" r="4" fill="#0284c7" /><circle cx="145" cy="92" r="4" fill="#0284c7" />
          <circle cx="234" cy="76" r="4" fill="#0284c7" /><circle cx="323" cy="110" r="4" fill="#0284c7" />
          <circle cx="412" cy="48" r="5" fill="#d97706" />
          <text x="56" y="198" text-anchor="middle" font-size="11" fill="#334155">Wk -4</text>
          <text x="145" y="198" text-anchor="middle" font-size="11" fill="#334155">Wk -3</text>
          <text x="234" y="198" text-anchor="middle" font-size="11" fill="#334155">Wk -2</text>
          <text x="323" y="198" text-anchor="middle" font-size="11" fill="#334155">Wk -1</text>
          <text x="412" y="198" text-anchor="middle" font-size="11" fill="#0b2545" font-weight="700">Wk 0</text>
          <text x="18" y="24" font-size="10.5" fill="#0284c7" font-weight="700">— Rain Lag</text>
          <text x="95" y="24" font-size="10.5" fill="#0f766e" font-weight="700">-- Humidity</text>
          <text x="175" y="24" font-size="10.5" fill="#d97706" font-weight="700">— Outbreak Risk</text>
        </svg>
      </div>

      <div class="card">
        <h2>Class Balance Donut (528 rows)</h2>
        <p class="muted-note">Distribution of target classes across the merged modeling ledger.</p>
        <div style="display:grid;grid-template-columns:150px 1fr;gap:14px;align-items:center;margin-top:10px;">
          <svg viewBox="0 0 140 140" width="140" role="img" aria-label="Class balance donut">
            <circle cx="70" cy="70" r="46" fill="none" stroke="#e2e8f0" stroke-width="18" />
            <circle cx="70" cy="70" r="46" fill="none" stroke="#0b2545" stroke-width="18"
              stroke-dasharray="191 290" transform="rotate(-90 70 70)" />
            <circle cx="70" cy="70" r="46" fill="none" stroke="#d97706" stroke-width="18"
              stroke-dasharray="99 290" stroke-dashoffset="-191" transform="rotate(-90 70 70)" />
            <text x="70" y="67" text-anchor="middle" font-size="14" font-weight="800" fill="#0b2545">528</text>
            <text x="70" y="83" text-anchor="middle" font-size="10" fill="#475569">rows</text>
          </svg>
          <div style="font-size:13px;display:grid;gap:8px;">
            <div><strong>Not_Hazardous:</strong> 65.9% (348 rows)</div>
            <div><strong>Hazardous:</strong> 34.1% (180 rows)</div>
            <div class="bar-wrap"><div class="bar" style="width:65.9%;"></div></div>
          </div>
        </div>
      </div>

      <div class="card" style="grid-column:1 / -1;">
        <h2>District Risk Index (Ahmednagar, Beed, Ernakulam, Pune)</h2>
        <p class="muted-note">Illustrative <code>rain_temp_index</code> comparison across sampled districts.</p>
        <svg viewBox="0 0 760 215" width="100%" role="img" aria-label="District Risk Index" style="margin-top:10px;">
          <rect x="0" y="0" width="760" height="215" fill="#f8fafc" rx="8" stroke="#e2e8f0" />
          <text x="18" y="64" font-size="12.5" fill="#334155">Ahmednagar</text>
          <rect x="145" y="51" width="435" height="17" fill="#0b2545" rx="4" />
          <text x="588" y="64" font-size="12.5" fill="#0b2545" font-weight="700">7.40</text>

          <text x="18" y="98" font-size="12.5" fill="#334155">Beed</text>
          <rect x="145" y="85" width="505" height="17" fill="#13315c" rx="4" />
          <text x="658" y="98" font-size="12.5" fill="#0b2545" font-weight="700">8.60</text>

          <text x="18" y="132" font-size="12.5" fill="#334155">Ernakulam</text>
          <rect x="145" y="119" width="318" height="17" fill="#0f766e" rx="4" />
          <text x="471" y="132" font-size="12.5" fill="#0b2545" font-weight="700">5.40</text>

          <text x="18" y="166" font-size="12.5" fill="#334155">Pune</text>
          <rect x="145" y="153" width="382" height="17" fill="#0284c7" rx="4" />
          <text x="535" y="166" font-size="12.5" fill="#0b2545" font-weight="700">6.50</text>
        </svg>
      </div>
    </section>

    <!-- 4. Model Results & Dedicated Role Column -->
    <section id="models" class="card" aria-label="Model Results and What Each Model Does">
      <h2>Model Results &amp; What Each Model Does</h2>
      <p class="muted-note">Auto Model benchmark results paired with a dedicated role column for each algorithm.</p>
      <div class="table-wrap" style="margin-top:12px;">
        <table>
          <thead>
            <tr>
              <th>Model</th>
              <th>Accuracy / Error / Gains</th>
              <th>What This Model Does (Role)</th>
            </tr>
          </thead>
          <tbody id="model-rows"></tbody>
        </table>
      </div>
    </section>

    <!-- 5. 5-Stage RapidMiner 3-Branch Pipeline -->
    <section id="pipeline" class="card" aria-label="RapidMiner 3-Branch Pipeline">
      <h2>5-Stage RapidMiner 3-Branch Pipeline</h2>
      <p class="muted-note">Relational ingestion through parallel multi-target scoring and anomaly consolidation.</p>
      <div class="pipeline">
        <div class="step">
          <div class="step-tag">Stage 1 · Ingest &amp; Join</div>
          <strong>Weather + Dengue + Pop</strong><br />
          Joins source tables and fans out via <code>Multiply Train</code> / <code>Multiply Sample</code>.
        </div>
        <div class="step">
          <div class="step-tag">Stage 2 · Hazard Branch</div>
          <strong>Hazard Classification</strong><br />
          Predicts <code>is_hazardous</code> classes and confidence scores.
        </div>
        <div class="step">
          <div class="step-tag">Stage 3 · Cases Branch</div>
          <strong>GBT Cases</strong><br />
          Forecasts expected dengue case volume across target windows.
        </div>
        <div class="step">
          <div class="step-tag">Stage 4 · Deaths Branch</div>
          <strong>GBT Deaths</strong><br />
          Estimates mortality burden prior to prediction joins.
        </div>
        <div class="step" style="border-left-color:#d97706;">
          <div class="step-tag" style="color:#d97706;">Stage 5 · Join Pred 1 &amp; 2 / Anomaly</div>
          <strong>Anomaly Output</strong><br />
          Merges predictions into <code>anomalies_dl_final.csv</code> for audit.
        </div>
      </div>
    </section>

    <!-- 6. Datasets & Sources -->
    <section id="sources" class="card" aria-label="Datasets and Sources">
      <h2>Datasets &amp; Sources</h2>
      <ul class="sources">
        <li>
          <strong>Weather (<code>weather_daily.csv</code>):</strong>
          <a href="https://registry.opendata.aws/nasa-power/" target="_blank" rel="noopener noreferrer">https://registry.opendata.aws/nasa-power/</a>
          — NASA POWER daily meteorological data.
        </li>
        <li>
          <strong>Dengue Reference:</strong>
          <a href="https://opendengue.org/data.html" target="_blank" rel="noopener noreferrer">https://opendengue.org/data.html</a>
          — OpenDengue public dengue dataset reference.
        </li>
        <li>
          <strong>Unlinked Local / Derived Artifacts:</strong>
          dengue_events.csv / Final_data, studio_98.csv, merged_final.csv, dengue_rm_acc_97.csv, anomalies_dl_final.csv.
        </li>
      </ul>
    </section>

    <!-- 7. Interactive Quick Risk Simulator -->
    <section id="simulator" class="card" aria-label="Quick Risk Simulator">
      <h2>Quick Risk Simulator</h2>
      <p class="muted-note">Illustrative client-side calculator for sensitivity exploration (not a live model endpoint).</p>
      <div class="grid-2" style="margin-top:14px;align-items:center;">
        <div style="display:grid;gap:14px;">
          <label style="font-size:14px;font-weight:600;">
            28-Day Rainfall (mm): <strong id="rain-out">160</strong>
            <input id="rain" type="range" min="10" max="350" value="160" oninput="calcRisk()" style="width:100%;margin-top:6px;" />
          </label>
          <label style="font-size:14px;font-weight:600;">
            Lagged Temperature (°C): <strong id="temp-out">30.5</strong>
            <input id="temp" type="range" min="20" max="38" step="0.5" value="30.5" oninput="calcRisk()" style="width:100%;margin-top:6px;" />
          </label>
        </div>
        <div class="step" style="border-left-color:var(--navy);">
          <div><strong>Illustrative Index:</strong> <span id="idx-out">5.24</span></div>
          <div style="margin-top:4px;"><strong>Risk Tier:</strong> <span id="tier-out">Elevated</span></div>
        </div>
      </div>
      <div id="export-status" class="toast" role="status" aria-live="polite"></div>
    </section>
  </main>

  <script>
    const models = [
      {
        name: "Random Forest",
        metric: "97.4% · 2.6% err · Gains 102",
        role: "Primary ensemble classifier; captures non-linear lagged climate interactions and leads Auto Model gains."
      },
      {
        name: "GBT Multi-Target",
        metric: "96.8% · 3.2% err · Gains 98",
        role: "Gradient boosted trees driving the cases and deaths branches to reduce residual error."
      },
      {
        name: "Logistic Regression",
        metric: "96.7% · 3.3% err · Gains 86",
        role: "Interpretable linear baseline supplying calibrated hazard probabilities."
      },
      {
        name: "Fast Large Margin",
        metric: "66.0% · 34.0% err",
        role: "Linear margin benchmark illustrating separation limits across multi-regime climate windows."
      },
      {
        name: "Support Vector Machine",
        metric: "34.0% · 66.0% err",
        role: "Kernel margin control retained for ablation comparison against tree ensembles."
      }
    ];

    (function renderModels() {
      const rowsEl = document.getElementById("model-rows");
      models.forEach((m) => {
        const tr = document.createElement("tr");
        tr.innerHTML = `<td><strong>${m.name}</strong></td><td>${m.metric}</td><td>${m.role}</td>`;
        rowsEl.appendChild(tr);
      });
    })();

    function calcRisk() {
      const rain = parseFloat(document.getElementById("rain").value);
      const temp = parseFloat(document.getElementById("temp").value);
      document.getElementById("rain-out").textContent = rain.toFixed(0);
      document.getElementById("temp-out").textContent = temp.toFixed(1);

      const idx = (rain / 350) * 6 + ((temp - 20) / 18) * 4;
      document.getElementById("idx-out").textContent = idx.toFixed(2);

      const tierEl = document.getElementById("tier-out");
      if (idx >= 6.5) {
        tierEl.textContent = "High (illustrative escalation tier)";
      } else if (idx >= 4.0) {
        tierEl.textContent = "Elevated (illustrative watch tier)";
      } else {
        tierEl.textContent = "Baseline (illustrative routine tier)";
      }
    }

    function downloadSamplePreviewCSV() {
      const lines = [
        "note,district,rain_28d,temp_lag1,rain_temp_index,is_hazardous",
        "sample_preview_3_rows,Ahmednagar,180.4,30.2,7.40,Hazardous",
        "sample_preview_3_rows,Beed,220.1,31.5,8.60,Hazardous",
        "sample_preview_3_rows,Ernakulam,115.0,27.8,5.40,Not_Hazardous"
      ];
      const blob = new Blob([lines.join("\n")], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "dengue_sample_preview.csv";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      document.getElementById("export-status").textContent =
        "Exported dengue_sample_preview.csv (3-row preview only).";
    }

    calcRisk();
  </script>
</body>
</html>
