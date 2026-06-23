<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>LeetCode Interview Questions — All Companies</title>
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700;800&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg:        #0D1117;
      --surface:   #161B22;
      --border:    #21262D;
      --blue:      #58A6FF;
      --green:     #3FB950;
      --amber:     #D29922;
      --red:       #F85149;
      --purple:    #BC8CFF;
      --text:      #E6EDF3;
      --muted:     #8B949E;
      --card-bg:   rgba(22, 27, 34, 0.85);
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'Inter', sans-serif;
      line-height: 1.6;
      min-height: 100vh;
    }

    /* ─── HERO ─────────────────────────────────────── */
    .hero {
      position: relative;
      overflow: hidden;
      padding: 80px 24px 64px;
      text-align: center;
      background:
        radial-gradient(ellipse 80% 50% at 50% -10%, rgba(88,166,255,.18) 0%, transparent 70%),
        var(--bg);
    }

    .hero::before {
      content: '';
      position: absolute;
      inset: 0;
      background-image:
        linear-gradient(rgba(88,166,255,.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(88,166,255,.04) 1px, transparent 1px);
      background-size: 40px 40px;
      pointer-events: none;
    }

    .badge-row {
      display: flex;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 28px;
    }

    .badge {
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      padding: 4px 12px;
      border-radius: 20px;
      border: 1px solid;
      font-weight: 700;
      letter-spacing: .04em;
      text-transform: uppercase;
    }
    .badge-blue  { color: var(--blue);   border-color: rgba(88,166,255,.4);  background: rgba(88,166,255,.08); }
    .badge-green { color: var(--green);  border-color: rgba(63,185,80,.4);   background: rgba(63,185,80,.08); }
    .badge-amber { color: var(--amber);  border-color: rgba(210,153,34,.4);  background: rgba(210,153,34,.08); }

    .hero-title {
      font-family: 'JetBrains Mono', monospace;
      font-size: clamp(2rem, 6vw, 3.6rem);
      font-weight: 800;
      line-height: 1.1;
      letter-spacing: -.02em;
      margin-bottom: 20px;
    }

    .hero-title .accent { color: var(--blue); }
    .hero-title .cursor {
      display: inline-block;
      width: 3px;
      height: 1em;
      background: var(--blue);
      margin-left: 4px;
      vertical-align: text-bottom;
      animation: blink 1s step-end infinite;
    }
    @keyframes blink { 50% { opacity: 0; } }

    .hero-sub {
      color: var(--muted);
      font-size: 1.05rem;
      max-width: 520px;
      margin: 0 auto 36px;
    }

    .cta-row {
      display: flex;
      justify-content: center;
      gap: 14px;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 12px 24px;
      border-radius: 8px;
      font-size: .92rem;
      font-weight: 600;
      text-decoration: none;
      transition: transform .15s, box-shadow .15s;
      cursor: pointer;
    }
    .btn:hover { transform: translateY(-2px); }

    .btn-primary {
      background: var(--blue);
      color: #0D1117;
      box-shadow: 0 0 20px rgba(88,166,255,.35);
    }
    .btn-primary:hover { box-shadow: 0 0 32px rgba(88,166,255,.55); }

    .btn-outline {
      border: 1px solid var(--border);
      color: var(--text);
      background: var(--surface);
    }
    .btn-outline:hover { border-color: var(--blue); color: var(--blue); }

    /* ─── STATS BAR ─────────────────────────────────── */
    .stats-bar {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 0;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      background: var(--surface);
    }

    .stat-item {
      flex: 1 1 140px;
      padding: 28px 20px;
      text-align: center;
      border-right: 1px solid var(--border);
      position: relative;
    }
    .stat-item:last-child { border-right: none; }

    .stat-num {
      font-family: 'JetBrains Mono', monospace;
      font-size: 2.2rem;
      font-weight: 800;
      line-height: 1;
      display: block;
    }
    .stat-label {
      font-size: .75rem;
      color: var(--muted);
      margin-top: 6px;
      text-transform: uppercase;
      letter-spacing: .08em;
    }

    .num-blue   { color: var(--blue); }
    .num-green  { color: var(--green); }
    .num-amber  { color: var(--amber); }
    .num-red    { color: var(--red); }
    .num-purple { color: var(--purple); }

    /* ─── SECTIONS ──────────────────────────────────── */
    .section {
      max-width: 1100px;
      margin: 0 auto;
      padding: 64px 24px;
    }

    .section-header {
      display: flex;
      align-items: center;
      gap: 14px;
      margin-bottom: 36px;
    }

    .section-icon {
      width: 40px;
      height: 40px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.2rem;
      flex-shrink: 0;
    }

    .section-title {
      font-family: 'JetBrains Mono', monospace;
      font-size: 1.3rem;
      font-weight: 700;
    }

    .section-desc {
      color: var(--muted);
      font-size: .85rem;
      margin-top: 2px;
    }

    /* ─── COMPANY GRID ───────────────────────────────── */
    .company-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 14px;
    }

    .company-card {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px 18px;
      display: flex;
      align-items: center;
      gap: 14px;
      cursor: pointer;
      transition: border-color .2s, transform .2s, box-shadow .2s;
      text-decoration: none;
      color: inherit;
      position: relative;
      overflow: hidden;
    }
    .company-card::before {
      content: '';
      position: absolute;
      inset: 0;
      opacity: 0;
      transition: opacity .2s;
    }
    .company-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 8px 24px rgba(0,0,0,.4);
    }

    .company-logo {
      width: 40px;
      height: 40px;
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.3rem;
      flex-shrink: 0;
    }

    .company-name {
      font-weight: 600;
      font-size: .95rem;
    }

    .company-count {
      font-family: 'JetBrains Mono', monospace;
      font-size: .78rem;
      color: var(--muted);
      margin-top: 2px;
    }

    /* company accent colors */
    .c-google  { border-color: rgba(66,133,244,.4);  } .c-google:hover  { border-color: #4285F4; box-shadow: 0 8px 24px rgba(66,133,244,.2); }
    .c-amazon  { border-color: rgba(255,153,0,.4);   } .c-amazon:hover  { border-color: #FF9900; box-shadow: 0 8px 24px rgba(255,153,0,.2); }
    .c-meta    { border-color: rgba(24,119,242,.4);  } .c-meta:hover    { border-color: #1877F2; box-shadow: 0 8px 24px rgba(24,119,242,.2); }
    .c-apple   { border-color: rgba(200,200,200,.3); } .c-apple:hover   { border-color: #ccc;    box-shadow: 0 8px 24px rgba(200,200,200,.1); }
    .c-netflix { border-color: rgba(229,9,20,.4);    } .c-netflix:hover { border-color: #E50914; box-shadow: 0 8px 24px rgba(229,9,20,.2); }
    .c-ms      { border-color: rgba(0,164,239,.4);   } .c-ms:hover      { border-color: #00A4EF; box-shadow: 0 8px 24px rgba(0,164,239,.2); }
    .c-uber    { border-color: rgba(255,255,255,.2); } .c-uber:hover    { border-color: #fff;    box-shadow: 0 8px 24px rgba(255,255,255,.1); }
    .c-adobe   { border-color: rgba(255,0,0,.3);     } .c-adobe:hover   { border-color: #FF0000; box-shadow: 0 8px 24px rgba(255,0,0,.15); }
    .c-airbnb  { border-color: rgba(255,90,95,.4);   } .c-airbnb:hover  { border-color: #FF5A5F; box-shadow: 0 8px 24px rgba(255,90,95,.2); }
    .c-linked  { border-color: rgba(0,119,181,.4);   } .c-linked:hover  { border-color: #0077B5; box-shadow: 0 8px 24px rgba(0,119,181,.2); }
    .c-oracle  { border-color: rgba(248,0,0,.3);     } .c-oracle:hover  { border-color: #F80000; box-shadow: 0 8px 24px rgba(248,0,0,.15); }
    .c-twit    { border-color: rgba(29,161,242,.4);  } .c-twit:hover    { border-color: #1DA1F2; box-shadow: 0 8px 24px rgba(29,161,242,.2); }

    /* ─── DIFFICULTY ─────────────────────────────────── */
    .diff-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 16px;
    }

    .diff-card {
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 28px 24px;
      background: var(--surface);
      position: relative;
      overflow: hidden;
    }
    .diff-card::after {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
      border-radius: 14px 14px 0 0;
    }
    .diff-easy::after  { background: var(--green); }
    .diff-med::after   { background: var(--amber); }
    .diff-hard::after  { background: var(--red); }

    .diff-label {
      font-family: 'JetBrains Mono', monospace;
      font-size: .8rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: .1em;
      margin-bottom: 8px;
    }
    .diff-easy  .diff-label { color: var(--green); }
    .diff-med   .diff-label { color: var(--amber); }
    .diff-hard  .diff-label { color: var(--red); }

    .diff-num {
      font-family: 'JetBrains Mono', monospace;
      font-size: 3rem;
      font-weight: 800;
      line-height: 1;
    }
    .diff-easy  .diff-num { color: var(--green); }
    .diff-med   .diff-num { color: var(--amber); }
    .diff-hard  .diff-num { color: var(--red); }

    .diff-bar-wrap {
      margin-top: 18px;
      height: 6px;
      background: var(--border);
      border-radius: 99px;
      overflow: hidden;
    }
    .diff-bar-fill {
      height: 100%;
      border-radius: 99px;
      transition: width 1s ease;
    }
    .diff-easy  .diff-bar-fill { background: var(--green); width: 38%; }
    .diff-med   .diff-bar-fill { background: var(--amber); width: 45%; }
    .diff-hard  .diff-bar-fill { background: var(--red);   width: 17%; }

    .diff-topics {
      margin-top: 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .topic-chip {
      font-size: .72rem;
      padding: 3px 10px;
      border-radius: 20px;
      border: 1px solid var(--border);
      color: var(--muted);
      background: rgba(255,255,255,.03);
    }

    /* ─── TOPICS TABLE ───────────────────────────────── */
    .topic-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 10px;
    }

    .topic-item {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 14px 16px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: var(--surface);
      transition: border-color .15s;
      cursor: pointer;
    }
    .topic-item:hover { border-color: var(--blue); }

    .topic-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .topic-name {
      font-size: .9rem;
      font-weight: 500;
      flex: 1;
    }

    .topic-n {
      font-family: 'JetBrains Mono', monospace;
      font-size: .8rem;
      color: var(--muted);
    }

    /* ─── HOW TO USE ─────────────────────────────────── */
    .steps {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
      gap: 14px;
    }

    .step-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 24px 20px;
      background: var(--surface);
    }

    .step-num {
      font-family: 'JetBrains Mono', monospace;
      font-size: 2rem;
      font-weight: 800;
      color: var(--blue);
      opacity: .5;
      line-height: 1;
    }

    .step-title {
      font-weight: 600;
      margin: 10px 0 6px;
    }

    .step-desc {
      font-size: .85rem;
      color: var(--muted);
      line-height: 1.5;
    }

    /* ─── TERMINAL BLOCK ─────────────────────────────── */
    .terminal {
      background: #010409;
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      font-family: 'JetBrains Mono', monospace;
      font-size: .88rem;
    }

    .term-header {
      background: var(--surface);
      padding: 10px 16px;
      display: flex;
      align-items: center;
      gap: 8px;
      border-bottom: 1px solid var(--border);
    }

    .dot { width: 12px; height: 12px; border-radius: 50%; }
    .dot-red  { background: #FF5F57; }
    .dot-amber{ background: #FFBD2E; }
    .dot-green{ background: #28CA41; }
    .term-name { color: var(--muted); font-size: .8rem; margin-left: 8px; }

    .term-body { padding: 20px 24px; line-height: 2; }
    .term-prompt { color: var(--green); }
    .term-cmd    { color: var(--text); }
    .term-out    { color: var(--muted); }
    .term-hi     { color: var(--blue); }

    /* ─── FOOTER ─────────────────────────────────────── */
    footer {
      border-top: 1px solid var(--border);
      padding: 40px 24px;
      text-align: center;
      color: var(--muted);
      font-size: .85rem;
    }

    footer a { color: var(--blue); text-decoration: none; }
    footer a:hover { text-decoration: underline; }

    .footer-star {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 16px;
      margin-top: 16px;
      color: var(--text);
      font-size: .85rem;
      transition: border-color .15s;
      cursor: pointer;
    }
    .footer-star:hover { border-color: var(--amber); color: var(--amber); }

    /* ─── DIVIDER ─────────────────────────────────────── */
    .divider {
      border: none;
      border-top: 1px solid var(--border);
    }

    @media (max-width: 600px) {
      .stat-item { flex: 1 1 120px; padding: 20px 12px; }
      .stat-num  { font-size: 1.6rem; }
    }
  </style>
</head>
<body>

  <!-- ── HERO ── -->
  <header class="hero">
    <div class="badge-row">
      <span class="badge badge-blue">⭐ Open Source</span>
      <span class="badge badge-green">✅ Updated 2025</span>
      <span class="badge badge-amber">🏢 50+ Companies</span>
    </div>
    <h1 class="hero-title">
      <span class="accent">LeetCode</span> Interview<br/>
      Questions Repo<span class="cursor"></span>
    </h1>
    <p class="hero-sub">
      Har badi company ke real interview questions ek jagah — 
      topic-wise, company-wise, aur difficulty-wise sorted.
    </p>
    <div class="cta-row">
      <a href="#companies" class="btn btn-primary">🏢 Browse Companies</a>
      <a href="#topics"    class="btn btn-outline">📚 By Topic</a>
      <a href="#howto"     class="btn btn-outline">🚀 Get Started</a>
    </div>
  </header>

  <!-- ── STATS BAR ── -->
  <div class="stats-bar">
    <div class="stat-item">
      <span class="stat-num num-blue">1800+</span>
      <span class="stat-label">Total Questions</span>
    </div>
    <div class="stat-item">
      <span class="stat-num num-green">50+</span>
      <span class="stat-label">Companies</span>
    </div>
    <div class="stat-item">
      <span class="stat-num num-amber">25+</span>
      <span class="stat-label">Topics</span>
    </div>
    <div class="stat-item">
      <span class="stat-num num-red">Daily</span>
      <span class="stat-label">Updated</span>
    </div>
    <div class="stat-item">
      <span class="stat-num num-purple">Free</span>
      <span class="stat-label">Forever</span>
    </div>
  </div>

  <!-- ── COMPANIES ── -->
  <section class="section" id="companies">
    <div class="section-header">
      <div class="section-icon" style="background:rgba(88,166,255,.12);">🏢</div>
      <div>
        <div class="section-title">Company-wise Questions</div>
        <div class="section-desc">Real interview rounds se directly collected</div>
      </div>
    </div>

    <div class="company-grid">

      <a href="#" class="company-card c-google">
        <div class="company-logo" style="background:rgba(66,133,244,.15);">🔵</div>
        <div>
          <div class="company-name">Google</div>
          <div class="company-count">320 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-amazon">
        <div class="company-logo" style="background:rgba(255,153,0,.15);">📦</div>
        <div>
          <div class="company-name">Amazon</div>
          <div class="company-count">280 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-meta">
        <div class="company-logo" style="background:rgba(24,119,242,.15);">🔗</div>
        <div>
          <div class="company-name">Meta</div>
          <div class="company-count">210 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-ms">
        <div class="company-logo" style="background:rgba(0,164,239,.15);">🪟</div>
        <div>
          <div class="company-name">Microsoft</div>
          <div class="company-count">195 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-apple">
        <div class="company-logo" style="background:rgba(200,200,200,.1);">🍎</div>
        <div>
          <div class="company-name">Apple</div>
          <div class="company-count">160 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-netflix">
        <div class="company-logo" style="background:rgba(229,9,20,.15);">📺</div>
        <div>
          <div class="company-name">Netflix</div>
          <div class="company-count">95 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-uber">
        <div class="company-logo" style="background:rgba(255,255,255,.08);">🚗</div>
        <div>
          <div class="company-name">Uber</div>
          <div class="company-count">110 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-adobe">
        <div class="company-logo" style="background:rgba(255,0,0,.12);">🎨</div>
        <div>
          <div class="company-name">Adobe</div>
          <div class="company-count">88 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-airbnb">
        <div class="company-logo" style="background:rgba(255,90,95,.15);">🏠</div>
        <div>
          <div class="company-name">Airbnb</div>
          <div class="company-count">72 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-linked">
        <div class="company-logo" style="background:rgba(0,119,181,.15);">💼</div>
        <div>
          <div class="company-name">LinkedIn</div>
          <div class="company-count">84 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-oracle">
        <div class="company-logo" style="background:rgba(248,0,0,.12);">🗄️</div>
        <div>
          <div class="company-name">Oracle</div>
          <div class="company-count">66 questions</div>
        </div>
      </a>

      <a href="#" class="company-card c-twit">
        <div class="company-logo" style="background:rgba(29,161,242,.15);">🐦</div>
        <div>
          <div class="company-name">Twitter / X</div>
          <div class="company-count">58 questions</div>
        </div>
      </a>

    </div>
  </section>

  <hr class="divider"/>

  <!-- ── DIFFICULTY ── -->
  <section class="section">
    <div class="section-header">
      <div class="section-icon" style="background:rgba(63,185,80,.12);">📊</div>
      <div>
        <div class="section-title">Difficulty Breakdown</div>
        <div class="section-desc">Apni level ke hisaab se shuru karo</div>
      </div>
    </div>

    <div class="diff-grid">

      <div class="diff-card diff-easy">
        <div class="diff-label">🟢 Easy</div>
        <div class="diff-num">684</div>
        <div class="diff-bar-wrap"><div class="diff-bar-fill"></div></div>
        <div class="diff-topics">
          <span class="topic-chip">Arrays</span>
          <span class="topic-chip">Strings</span>
          <span class="topic-chip">HashMap</span>
          <span class="topic-chip">Two Pointer</span>
          <span class="topic-chip">Stack</span>
        </div>
      </div>

      <div class="diff-card diff-med">
        <div class="diff-label">🟡 Medium</div>
        <div class="diff-num">810</div>
        <div class="diff-bar-wrap"><div class="diff-bar-fill"></div></div>
        <div class="diff-topics">
          <span class="topic-chip">DP</span>
          <span class="topic-chip">Trees</span>
          <span class="topic-chip">Graphs</span>
          <span class="topic-chip">Backtracking</span>
          <span class="topic-chip">BFS/DFS</span>
        </div>
      </div>

      <div class="diff-card diff-hard">
        <div class="diff-label">🔴 Hard</div>
        <div class="diff-num">306</div>
        <div class="diff-bar-wrap"><div class="diff-bar-fill"></div></div>
        <div class="diff-topics">
          <span class="topic-chip">Segment Tree</span>
          <span class="topic-chip">Trie</span>
          <span class="topic-chip">Min-Heap</span>
          <span class="topic-chip">Advanced DP</span>
        </div>
      </div>

    </div>
  </section>

  <hr class="divider"/>

  <!-- ── TOPICS ── -->
  <section class="section" id="topics">
    <div class="section-header">
      <div class="section-icon" style="background:rgba(188,140,255,.12);">📚</div>
      <div>
        <div class="section-title">Topics Covered</div>
        <div class="section-desc">Sare important DSA patterns included hain</div>
      </div>
    </div>

    <div class="topic-grid">
      <div class="topic-item"><span class="topic-dot" style="background:#58A6FF"></span><span class="topic-name">Arrays & Strings</span><span class="topic-n">215</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#3FB950"></span><span class="topic-name">Dynamic Programming</span><span class="topic-n">180</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#D29922"></span><span class="topic-name">Trees & BST</span><span class="topic-n">160</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#F85149"></span><span class="topic-name">Graphs</span><span class="topic-n">145</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#BC8CFF"></span><span class="topic-name">Linked Lists</span><span class="topic-n">110</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#58A6FF"></span><span class="topic-name">Binary Search</span><span class="topic-n">95</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#3FB950"></span><span class="topic-name">Sliding Window</span><span class="topic-n">80</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#D29922"></span><span class="topic-name">Backtracking</span><span class="topic-n">75</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#F85149"></span><span class="topic-name">Stack & Queue</span><span class="topic-n">90</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#BC8CFF"></span><span class="topic-name">Heap / Priority Queue</span><span class="topic-n">65</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#58A6FF"></span><span class="topic-name">Tries</span><span class="topic-n">40</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#3FB950"></span><span class="topic-name">Bit Manipulation</span><span class="topic-n">55</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#D29922"></span><span class="topic-name">Greedy</span><span class="topic-n">70</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#F85149"></span><span class="topic-name">Hashing</span><span class="topic-n">100</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#BC8CFF"></span><span class="topic-name">Two Pointers</span><span class="topic-n">85</span></div>
      <div class="topic-item"><span class="topic-dot" style="background:#58A6FF"></span><span class="topic-name">Math & Number Theory</span><span class="topic-n">45</span></div>
    </div>
  </section>

  <hr class="divider"/>

  <!-- ── HOW TO USE ── -->
  <section class="section" id="howto">
    <div class="section-header">
      <div class="section-icon" style="background:rgba(63,185,80,.12);">🚀</div>
      <div>
        <div class="section-title">Kaise Use Karein</div>
        <div class="section-desc">Setup aur practice guide</div>
      </div>
    </div>

    <!-- Terminal -->
    <div class="terminal" style="margin-bottom:32px;">
      <div class="term-header">
        <span class="dot dot-red"></span>
        <span class="dot dot-amber"></span>
        <span class="dot dot-green"></span>
        <span class="term-name">bash — leetcode-interviews</span>
      </div>
      <div class="term-body">
        <div><span class="term-prompt">➜ ~</span> <span class="term-cmd">git clone https://github.com/your-username/leetcode-interview-questions</span></div>
        <div><span class="term-out">Cloning into 'leetcode-interview-questions'...</span></div>
        <div><span class="term-out">remote: Enumerating objects: </span><span class="term-hi">2400</span><span class="term-out">, done.</span></div>
        <div><span class="term-prompt">➜ ~</span> <span class="term-cmd">cd leetcode-interview-questions</span></div>
        <div><span class="term-prompt">➜ leetcode-interview-questions</span> <span class="term-cmd">ls</span></div>
        <div><span class="term-hi">Companies/&nbsp;&nbsp; Topics/&nbsp;&nbsp; Solutions/&nbsp;&nbsp; README.md</span></div>
      </div>
    </div>

    <div class="steps">
      <div class="step-card">
        <div class="step-num">01</div>
        <div class="step-title">Repo Clone Karo</div>
        <div class="step-desc">Upar diya hua command run karo ya ZIP download karo GitHub se.</div>
      </div>
      <div class="step-card">
        <div class="step-num">02</div>
        <div class="step-title">Company Choose Karo</div>
        <div class="step-desc"><code style="color:var(--blue)">Companies/</code> folder mein jao aur jis company mein apply karna hai uska folder kholo.</div>
      </div>
      <div class="step-card">
        <div class="step-num">03</div>
        <div class="step-title">Questions Practice Karo</div>
        <div class="step-desc">Har file mein question link, difficulty aur hint diya gaya hai.</div>
      </div>
      <div class="step-card">
        <div class="step-num">04</div>
        <div class="step-title">Solutions Check Karo</div>
        <div class="step-desc"><code style="color:var(--blue)">Solutions/</code> mein multiple language mein solutions available hain.</div>
      </div>
    </div>
  </section>

  <!-- ── FOOTER ── -->
  <footer>
    <p>Made with ❤️ for the DSA community &nbsp;·&nbsp; <a href="#">Contribute on GitHub</a> &nbsp;·&nbsp; <a href="#">Report Issue</a></p>
    <p style="margin-top:8px;">
      Agar yeh repo helpful laga toh ⭐ zaroor do!
    </p>
    <div>
      <span class="footer-star">⭐ Star this repo on GitHub</span>
    </div>
    <p style="margin-top:24px; font-size:.75rem; color:#444c56;">
      © 2025 LeetCode Interview Questions · MIT License
    </p>
  </footer>

</body>
</html>
