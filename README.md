<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI-CX Intelligence | 智能營運中樞 | Telexpress 網訊電通</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700;800;900&family=Noto+Sans+TC:wght@300;400;500;700;900&family=JetBrains+Mono:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            /* 網訊品牌主色系 Teal & Navy */
            --teal:       #00b4b4;
            --teal-dark:  #007f8a;
            --teal-light: #e0f7f7;
            --teal-mid:   #b2ebeb;
            --navy:       #2d4a5a;
            --navy-dark:  #1a2f3a;
            --white:      #ffffff;
            --bg:         #f5fafa;
            --bg2:        #eaf5f5;
            --text:       #1a2f3a;
            --text-muted: #5a7a8a;
            --text-light: #8aaabb;
            --border:     rgba(0,180,180,0.15);
            --border-strong: rgba(0,180,180,0.35);
            --shadow:     0 4px 24px rgba(0,130,140,0.08);
            --shadow-lg:  0 16px 48px rgba(0,130,140,0.14);
        }

        *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
        html { scroll-behavior: smooth; }

        body {
            background: var(--white);
            color: var(--text);
            font-family: 'Noto Sans TC', 'PingFang TC', 'Microsoft JhengHei', sans-serif;
            font-weight: 400;
            overflow-x: hidden;
            line-height: 1.7;
        }

        /* 科技感標題字體共用設定 */
        .tech-font { font-family: 'Montserrat', sans-serif; }
        .mono-font { font-family: 'JetBrains Mono', monospace; }

        /* ─── HEADER ─── */
        header {
            position: fixed; top: 0; width: 100%; z-index: 1000;
            padding: 1rem 5%;
            display: flex; justify-content: space-between; align-items: center;
            background: rgba(255,255,255,0.92);
            backdrop-filter: blur(16px);
            border-bottom: 1px solid var(--border);
            box-shadow: 0 2px 16px rgba(0,130,140,0.06);
        }

        .logo {
            font-weight: 900;
            font-size: 1.25rem;
            color: var(--navy);
            display: flex; align-items: center; gap: 10px;
        }

        .logo svg { color: var(--teal); }

        .logo-divider { width: 1px; height: 18px; background: var(--teal-mid); }

        .logo-sub {
            font-size: 0.7rem;
            font-weight: 700;
            color: var(--teal-dark);
            letter-spacing: 0.12em;
        }

        .nav-live {
            display: flex; align-items: center; gap: 6px;
            font-size: 0.65rem;
            color: var(--teal-dark);
            letter-spacing: 0.1em;
            background: var(--teal-light);
            border: 1px solid var(--border-strong);
            border-radius: 20px;
            padding: 4px 12px;
        }

        .nav-live::before {
            content: ''; width: 6px; height: 6px; border-radius: 50%;
            background: var(--teal); animation: blink 2s infinite;
        }

        @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }

        .btn-cta {
            font-family: 'Noto Sans TC', sans-serif;
            font-weight: 700; font-size: 0.9rem; color: var(--white);
            background: linear-gradient(135deg, var(--teal) 0%, var(--teal-dark) 100%);
            border: none; padding: 10px 24px; border-radius: 6px;
            cursor: pointer; transition: all 0.25s;
            box-shadow: 0 4px 16px rgba(0,180,180,0.25);
        }

        .btn-cta:hover {
            transform: translateY(-2px); box-shadow: 0 8px 24px rgba(0,180,180,0.35);
        }

        /* ─── HERO ─── */
        .hero {
            min-height: 100vh;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
            text-align: center; padding: 8rem 5% 5rem; position: relative; overflow: hidden;
            background: var(--white);
        }

        .hero-bg-shape1 {
            position: absolute; top: -120px; left: -120px; width: 500px; height: 500px;
            border-radius: 50%; background: radial-gradient(circle, rgba(0,180,180,0.12) 0%, transparent 70%);
            pointer-events: none;
        }

        .hero-bg-shape2 {
            position: absolute; bottom: -80px; right: -80px; width: 400px; height: 400px;
            border-radius: 50%; background: radial-gradient(circle, rgba(0,130,140,0.08) 0%, transparent 70%);
            pointer-events: none;
        }

        .hero-dotgrid {
            position: absolute; inset: 0;
            background-image: radial-gradient(circle, rgba(0,180,180,0.12) 1px, transparent 1px);
            background-size: 36px 36px; pointer-events: none;
            mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 30%, transparent 100%);
            -webkit-mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 30%, transparent 100%);
        }

        .hero-eyebrow {
            position: relative; display: inline-flex; align-items: center; gap: 10px;
            font-size: 0.7rem; font-weight: 700; letter-spacing: 0.15em;
            color: var(--teal-dark); text-transform: uppercase; margin-bottom: 2rem;
            background: var(--teal-light); border: 1px solid var(--border-strong);
            border-radius: 20px; padding: 6px 16px;
        }

        .hero h1 {
            position: relative; font-weight: 800; font-size: clamp(2.6rem, 5.5vw, 4.5rem);
            line-height: 1.2; letter-spacing: -0.02em; color: var(--navy);
            margin-bottom: 1.8rem; max-width: 900px;
        }

        .hero h1 .accent { color: var(--teal); }

        .hero-sub {
            position: relative; font-size: 1.15rem; font-weight: 400; color: var(--text-muted);
            max-width: 700px; margin-bottom: 3rem; line-height: 1.8;
        }

        .hero-actions { position: relative; display: flex; gap: 16px; align-items: center; }

        .btn-primary {
            font-weight: 700; font-size: 1rem; color: var(--white);
            background: linear-gradient(135deg, var(--teal) 0%, var(--teal-dark) 100%);
            border: none; padding: 15px 40px; border-radius: 6px; cursor: pointer;
            transition: all 0.25s; box-shadow: 0 6px 20px rgba(0,180,180,0.3);
        }

        .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 12px 32px rgba(0,180,180,0.4); }

        .btn-outline {
            font-weight: 700; font-size: 1rem; color: var(--teal-dark);
            background: transparent; border: 2px solid var(--teal);
            padding: 13px 40px; border-radius: 6px; cursor: pointer; transition: all 0.25s;
        }

        .btn-outline:hover { background: var(--teal-light); }

        /* ─── STATS BAR ─── */
        .stats-bar {
            background: var(--navy); padding: 0 5%; display: grid; grid-template-columns: repeat(4, 1fr);
        }

        .stat-item {
            padding: 3rem 2rem; border-right: 1px solid rgba(255,255,255,0.1); text-align: center;
        }

        .stat-item:last-child { border-right: none; }

        .stat-num {
            font-weight: 800; font-size: 3rem; color: var(--teal);
            letter-spacing: -0.02em; line-height: 1; margin-bottom: 10px;
        }

        .stat-label { font-size: 0.9rem; font-weight: 400; color: rgba(255,255,255,0.6); letter-spacing: 0.05em; }

        /* ─── PAIN SECTION ─── */
        .pain-section {
            padding: 9rem 5%; background: var(--bg);
            border-top: 1px solid var(--border); border-bottom: 1px solid var(--border);
        }

        .section-header { text-align: center; margin-bottom: 5rem; }

        .section-label {
            display: inline-block; font-size: 0.7rem; font-weight: 700; letter-spacing: 0.15em;
            color: var(--teal-dark); text-transform: uppercase; background: var(--teal-light);
            border: 1px solid var(--border-strong); border-radius: 4px; padding: 6px 16px; margin-bottom: 1.5rem;
        }

        .section-title {
            font-weight: 800; font-size: clamp(2rem, 3.5vw, 2.8rem); line-height: 1.3;
            letter-spacing: -0.02em; color: var(--navy);
        }

        .section-title .dim { color: var(--text-light); }

        .pain-grid {
            display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; max-width: 1200px; margin: 0 auto;
        }

        .pain-card {
            background: var(--white); border: 1px solid var(--border); border-radius: 12px;
            padding: 3rem 2.5rem; position: relative; overflow: hidden;
            box-shadow: var(--shadow); transition: transform 0.3s, box-shadow 0.3s;
        }

        .pain-card:hover { transform: translateY(-5px); box-shadow: var(--shadow-lg); }

        /* 湖水綠流動線動畫 */
        .pain-card::before {
            content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 4px;
            background: linear-gradient(90deg, transparent, var(--teal), var(--teal-dark), transparent);
            border-radius: 12px 12px 0 0;
            animation: flowTealLine 3s linear infinite;
        }

        @keyframes flowTealLine {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }

        .pain-num {
            font-weight: 900; font-size: 3.5rem; color: var(--teal-light); line-height: 1;
            margin-bottom: 1.5rem; letter-spacing: -0.04em;
        }

        .pain-card h3 { font-weight: 700; font-size: 1.25rem; color: var(--navy); margin-bottom: 1.2rem; }
        .pain-card p { font-size: 1rem; color: var(--text-muted); line-height: 1.7; }

        /* ─── SOLUTION SECTION ─── */
        .solution-section { padding: 9rem 5%; background: var(--white); }
        .solution-inner { max-width: 1200px; margin: 0 auto; }

        .solution-block { display: grid; grid-template-columns: 1.1fr 1fr; gap: 6rem; align-items: center; margin-bottom: 9rem; }
        .solution-block:last-child { margin-bottom: 0; }
        .solution-block.reverse { direction: rtl; }
        .solution-block.reverse > * { direction: ltr; }

        .sol-step {
            display: inline-flex; align-items: center; gap: 10px; font-size: 0.75rem; font-weight: 700;
            letter-spacing: 0.15em; color: var(--teal-dark); text-transform: uppercase; margin-bottom: 1.5rem;
        }

        .sol-step-num {
            background: var(--teal); color: var(--white); font-weight: 800;
            width: 26px; height: 26px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center;
        }

        .sol-title { font-weight: 800; font-size: 2.2rem; line-height: 1.3; color: var(--navy); margin-bottom: 1.5rem; }
        .sol-body { font-size: 1.05rem; color: var(--text-muted); line-height: 1.8; margin-bottom: 2.5rem; }

        .sol-metric {
            display: inline-flex; align-items: center; gap: 12px; background: var(--teal-light);
            border: 1px solid var(--border-strong); border-left: 5px solid var(--teal);
            border-radius: 0 6px 6px 0; padding: 16px 24px;
        }

        .sol-metric-num { font-weight: 900; font-size: 2rem; color: var(--teal-dark); line-height: 1;}
        .sol-metric-label { font-size: 0.9rem; font-weight: 500; color: var(--text-muted); }

        /* ─── DEMO PANEL (UI Mockups) ─── */
        .demo-panel {
            background: var(--white); border: 1px solid var(--border); border-radius: 12px;
            overflow: hidden; box-shadow: var(--shadow-lg);
        }

        .demo-header {
            background: var(--navy); padding: 14px 20px; display: flex; align-items: center; gap: 12px;
        }

        .demo-dots { display: flex; gap: 6px; }
        .demo-dot { width: 10px; height: 10px; border-radius: 50%; background: rgba(255,255,255,0.2); }
        .demo-title { font-size: 0.65rem; font-weight: 700; color: rgba(255,255,255,0.6); letter-spacing: 0.15em; }

        .demo-body { padding: 1.8rem; display: flex; flex-direction: column; gap: 12px; min-height: 300px; }

        /* QA rows */
        .qa-row {
            display: flex; align-items: center; gap: 12px; padding: 12px 16px; background: var(--bg);
            border-radius: 6px; border-left: 4px solid transparent; font-size: 0.85rem; font-weight: 500;
            overflow-wrap: break-word;
        }
        .qa-row.ok   { border-left-color: #22c55e; }
        .qa-row.warn { border-left-color: #f59e0b; }
        .qa-row.risk { border-left-color: #ef4444; }

        .qa-badge { font-size: 0.65rem; font-weight: 700; padding: 4px 8px; border-radius: 4px; letter-spacing: 0.05em; flex-shrink: 0; }
        .qa-badge.ok   { background: #dcfce7; color: #15803d; }
        .qa-badge.warn { background: #fef9c3; color: #a16207; }
        .qa-badge.risk { background: #fee2e2; color: #b91c1c; }

        .qa-label { flex: 1; color: var(--navy-dark); font-size: 0.85rem; line-height: 1.4; }
        .qa-score { font-weight: 800; font-size: 1rem; color: var(--navy); flex-shrink: 0; }

        /* Chat bubbles */
        .chat-wrap { display: flex; flex-direction: column; gap: 14px; }
        .chat-bubble { 
            padding: 12px 18px; border-radius: 8px; font-size: 0.9rem; line-height: 1.6; 
            max-width: 85%; font-weight: 500; overflow-wrap: break-word; 
        }
        .chat-bubble.user { background: var(--bg); border: 1px solid var(--border); color: var(--navy-dark); align-self: flex-end; }
        .chat-bubble.ai { background: var(--teal-light); border: 1px solid var(--border-strong); color: var(--navy); }
        
        .ai-tip {
            background: #f0fdf4; border: 1px solid #bbf7d0; border-left: 4px solid #22c55e;
            border-radius: 0 6px 6px 0; padding: 14px; font-size: 0.85rem; color: #15803d; line-height: 1.6;
        }
        .ai-tip-label { font-size: 0.65rem; font-weight: 700; letter-spacing: 0.1em; color: #16a34a; margin-bottom: 6px; }

        /* Chart */
        .monitor-kpi { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-bottom: 16px; }
        .kpi-card { background: var(--bg); border-radius: 8px; padding: 14px; text-align: center; border: 1px solid var(--border); }
        .kpi-val { font-weight: 900; font-size: 1.6rem; color: var(--teal-dark); line-height: 1.2; }
        .kpi-val.warn { color: #d97706; }
        .kpi-label { font-size: 0.7rem; font-weight: 700; color: var(--text-muted); margin-top: 4px; letter-spacing: 0.05em; }
        
        .chart-area { flex: 1; position: relative; min-height: 120px; }
        .chart-area svg { width: 100%; height: 100%; display: block; overflow: visible; }
        
        .alert-row {
            background: #fff7ed; border: 1px solid #fed7aa; border-left: 4px solid #f59e0b;
            border-radius: 0 6px 6px 0; padding: 12px 16px; font-size: 0.85rem; color: #92400e;
            display: flex; align-items: center; gap: 10px; font-weight: 500; margin-top: 10px;
        }
        .alert-dot { width: 8px; height: 8px; border-radius: 50%; background: #f59e0b; animation: blink 1.5s infinite; flex-shrink: 0; }

        /* ─── CTA ─── */
        .cta-section {
            padding: 10rem 5%; background: linear-gradient(135deg, var(--navy) 0%, var(--navy-dark) 100%);
            text-align: center; position: relative; overflow: hidden;
        }

        .cta-section::before {
            content: ''; position: absolute; top: -200px; left: 50%; transform: translateX(-50%);
            width: 800px; height: 800px; border-radius: 50%;
            background: radial-gradient(circle, rgba(0,180,180,0.15) 0%, transparent 65%); pointer-events: none;
        }

        .cta-label {
            display: inline-block; font-size: 0.75rem; font-weight: 700; letter-spacing: 0.2em;
            color: var(--teal); text-transform: uppercase; background: rgba(0,180,180,0.1);
            border: 1px solid rgba(0,180,180,0.3); border-radius: 6px; padding: 6px 16px; margin-bottom: 2rem;
        }

        .cta-title {
            position: relative; font-weight: 800; font-size: clamp(2rem, 4vw, 3rem); line-height: 1.35;
            letter-spacing: -0.02em; color: var(--white); max-width: 800px; margin: 0 auto 1.5rem;
        }

        .cta-title .accent { color: var(--teal); }

        .cta-sub {
            font-size: 1.15rem; color: rgba(255,255,255,0.7); max-width: 650px; margin: 0 auto 3.5rem; line-height: 1.8;
        }

        .btn-light {
            font-weight: 800; font-size: 1.05rem; color: var(--navy); background: var(--white);
            border: none; padding: 18px 48px; border-radius: 6px; cursor: pointer;
            transition: all 0.25s; box-shadow: 0 8px 30px rgba(0,0,0,0.25);
        }

        .btn-light:hover { transform: translateY(-3px); box-shadow: 0 15px 40px rgba(0,0,0,0.35); }

        /* ─── FOOTER ─── */
        footer {
            background: var(--navy-dark); border-top: 1px solid rgba(255,255,255,0.06);
            padding: 2.5rem 5%; display: flex; justify-content: space-between; align-items: center;
        }

        .footer-logo { font-weight: 900; font-size: 1rem; color: rgba(255,255,255,0.6); }
        .footer-copy { font-size: 0.85rem; color: rgba(255,255,255,0.4); }

        @media (max-width: 900px) {
            .pain-grid { grid-template-columns: 1fr; }
            .stats-bar { grid-template-columns: repeat(2, 1fr); }
            .stats-bar .stat-item:nth-child(2) { border-right: none; }
            .solution-block { grid-template-columns: 1fr; gap: 4rem; }
            .solution-block.reverse { direction: ltr; }
        }

        @media (max-width: 600px) {
            .stats-bar { grid-template-columns: 1fr; }
            .stat-item { border-right: none; border-bottom: 1px solid rgba(255,255,255,0.1); padding: 2rem; }
            .hero-actions { flex-direction: column; width: 100%; }
            .hero-actions button { width: 100%; }
            footer { flex-direction: column; gap: 1rem; text-align: center; }
            .nav-live { display: none; }
        }
    </style>
</head>
<body>

<header>
    <div class="logo tech-font">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/>
            <polyline points="3.27 6.96 12 12.01 20.73 6.96"/>
            <line x1="12" y1="22.08" x2="12" y2="12"/>
        </svg>
        Telexpress
        <div class="logo-divider"></div>
        <span class="logo-sub tech-font">AI-CX INTELLIGENCE</span>
    </div>
    <div style="display:flex;align-items:center;gap:20px;">
        <div class="nav-live tech-font">SYSTEM LIVE</div>
        <button class="btn-cta">聯繫顧問團隊</button>
    </div>
</header>

<section class="hero">
    <div class="hero-bg-shape1"></div>
    <div class="hero-bg-shape2"></div>
    <div class="hero-dotgrid"></div>

    <div class="hero-eyebrow tech-font">AI-CX Intelligence Platform · 25 年標竿服務經驗</div>
    <h1 class="tech-font">
        告別無止盡的客服招募<br>
        讓 AI 鑄造您的<span class="accent">戰略營運大腦</span>
    </h1>
    <p class="hero-sub">以 COPC 國際標準演繹 AI 最可靠的樣貌，交付「高效運作、精準不漏接」的智能部隊，全天候守護品牌形象。</p>
    <div class="hero-actions">
        <button class="btn-primary">申請企業戰略評估</button>
        <button class="btn-outline">觀看系統展示</button>
    </div>
</section>

<div class="stats-bar">
    <div class="stat-item">
        <div class="stat-num tech-font">100%</div>
        <div class="stat-label">全量服務品質覆蓋</div>
    </div>
    <div class="stat-item">
        <div class="stat-num tech-font">40%+</div>
        <div class="stat-label">流程處理效率提升</div>
    </div>
    <div class="stat-item">
        <div class="stat-num tech-font">30%</div>
        <div class="stat-label">營運與客訴成本削減</div>
    </div>
    <div class="stat-item">
        <div class="stat-num tech-font">25<span style="font-size: 1.5rem;">yr</span></div>
        <div class="stat-label">國際標竿服務歷練</div>
    </div>
</div>

<section class="pain-section">
    <div class="section-header">
        <div class="section-label tech-font">OPERATIONAL CHALLENGES</div>
        <h2 class="section-title">
            過時的營運模式<br>
            <span class="dim">正在成為企業升級的絆腳石</span>
        </h2>
    </div>
    <div class="pain-grid">
        <div class="pain-card">
            <div class="pain-num tech-font">01</div>
            <h3>抽檢侷限：1% 的品質賭注</h3>
            <p>傳統人工 QA 僅能抽檢 1%-3% 的服務。剩下的 97% 潛藏未知風險，一旦出現不當用語，可能引發難以挽回的公關危機。</p>
        </div>
        <div class="pain-card">
            <div class="pain-num tech-font">02</div>
            <h3>培訓斷層：SOP 難以跟上變化</h3>
            <p>大促銷、新規定頻繁上線，主管重複教學，新人仍易給出不精準答覆。人員流動更讓寶貴的服務經驗難以有效傳承。</p>
        </div>
        <div class="pain-card">
            <div class="pain-num tech-font">03</div>
            <h3>數據孤島：落後的決策時效</h3>
            <p>每月整理客訴與滿意度報表，往往流於「事後檢討」。缺乏營運當下的即時追蹤與預警，難以在問題擴大前主動介入。</p>
        </div>
    </div>
</section>

<section class="solution-section">
    <div class="solution-inner">

        <div class="solution-block">
            <div class="solution-text">
                <div class="sol-step tech-font"><span class="sol-step-num">1</span> 徹底突破抽樣盲點</div>
                <h2 class="sol-title">100% 全量智能質檢<br>即時風險預警攔截</h2>
                <p class="sol-body">網訊 AI 引擎全時轉錄並分析每一通語音與文字對話，精準偵測負面情緒與不當用語。一旦識別潛在合規風險，立即發出預警並給予管理引導，將危機扼殺在搖籃裡。</p>
                <div class="sol-metric">
                    <span class="sol-metric-num tech-font">100%</span>
                    <span class="sol-metric-label">品牌服務一致性保障</span>
                </div>
            </div>
            <div class="demo-panel">
                <div class="demo-header">
                    <div class="demo-dots"><div class="demo-dot"></div><div class="demo-dot"></div><div class="demo-dot"></div></div>
                    <div class="demo-title tech-font">QA INTELLIGENCE · LIVE MONITOR</div>
                </div>
                <div class="demo-body">
                    <div class="qa-row ok">
                        <span class="qa-badge ok tech-font">PASS</span>
                        <span class="qa-label">Agent #A-042 · 退換貨查詢</span>
                        <span class="qa-score tech-font">98.4</span>
                    </div>
                    <div class="qa-row ok">
                        <span class="qa-badge ok tech-font">PASS</span>
                        <span class="qa-label">Agent #B-017 · 帳單爭議處理</span>
                        <span class="qa-score tech-font">96.1</span>
                    </div>
                    <div class="qa-row warn">
                        <span class="qa-badge warn tech-font">WARN</span>
                        <span class="qa-label">Agent #C-009 · 技術問題排查</span>
                        <span class="qa-score tech-font">71.2</span>
                    </div>
                    <div class="qa-row risk">
                        <span class="qa-badge risk tech-font">RISK</span>
                        <span class="qa-label">Agent #A-031 · 客訴升級 ⚠</span>
                        <span class="qa-score tech-font">44.7</span>
                    </div>
                    <div class="qa-row ok">
                        <span class="qa-badge ok tech-font">PASS</span>
                        <span class="qa-label">Agent #D-055 · 一般產品諮詢</span>
                        <span class="qa-score tech-font">99.0</span>
                    </div>
                </div>
            </div>
        </div>

        <div class="solution-block reverse">
            <div class="solution-text">
                <div class="sol-step tech-font"><span class="sol-step-num">2</span> 即時戰力賦能</div>
                <h2 class="sol-title">AI 輔助引導決策<br>新人上線即是專家</h2>
                <p class="sol-body">在服務當下，AI 主動「提詞」給客服人員。系統即時跳出最優應答話術與 SOP 流程，透過人機無縫協作，大幅降低新人出錯率，確保每一次互動都符合 COPC 最高標準。</p>
                <div class="sol-metric">
                    <span class="sol-metric-num tech-font">40%+</span>
                    <span class="sol-metric-label">流程處理效率躍升</span>
                </div>
            </div>
            <div class="demo-panel">
                <div class="demo-header">
                    <div class="demo-dots"><div class="demo-dot"></div><div class="demo-dot"></div><div class="demo-dot"></div></div>
                    <div class="demo-title tech-font">AI ASSIST · AGENT WORKBENCH</div>
                </div>
                <div class="demo-body chat-wrap">
                    <div class="chat-bubble user">「我的包裹超過 15 天還沒收到，我要退款！」</div>
                    <div class="chat-bubble ai">您好，非常抱歉造成您的不便。讓我立刻為您查詢目前物流狀態並協助處理退款申請...</div>
                    <div class="ai-tip">
                        <div class="ai-tip-label">▸ AI 建議話術</div>
                        超過 14 工作日未到，依政策可申請全額退款或補寄。情緒偵測：焦慮不滿，建議主動致歉並提供快速補償方案。
                    </div>
                    <div class="ai-tip" style="background:#eff6ff;border-color:#bfdbfe;border-left-color:#3b82f6;color:#1e40af;">
                        <div class="ai-tip-label" style="color:#2563eb">▸ SOP 流程導航</div>
                        Step 3/5：查詢物流 → 確認超時 → <strong>主動啟動退款</strong> → 補償金審核 → 結案
                    </div>
                </div>
            </div>
        </div>

        <div class="solution-block">
            <div class="solution-text">
                <div class="sol-step tech-font"><span class="sol-step-num">3</span> 預防勝於治療</div>
                <h2 class="sol-title">戰情監控主動預警<br>行動導向數據驅動</h2>
                <p class="sol-body">建立超越傳統的營運監控框架。當指標偏離正常值時，系統將主動輸出 Action 行動建議，讓管理層能在第一時間調度資源、防患未然，實現真正意義上的數據驅動營運。</p>
                <div class="sol-metric">
                    <span class="sol-metric-num tech-font">30%</span>
                    <span class="sol-metric-label">客訴處理成本削減</span>
                </div>
            </div>
            <div class="demo-panel">
                <div class="demo-header">
                    <div class="demo-dots"><div class="demo-dot"></div><div class="demo-dot"></div><div class="demo-dot"></div></div>
                    <div class="demo-title tech-font">WAR ROOM · PREDICTIVE MONITOR</div>
                </div>
                <div class="monitor-body">
                    <div class="monitor-kpi">
                        <div class="kpi-card">
                            <div class="kpi-val tech-font">94.2</div>
                            <div class="kpi-label tech-font">CSAT SCORE</div>
                        </div>
                        <div class="kpi-card">
                            <div class="kpi-val warn tech-font">+12%</div>
                            <div class="kpi-label tech-font">COMPLAINT ↑</div>
                        </div>
                        <div class="kpi-card">
                            <div class="kpi-val tech-font">2.1m</div>
                            <div class="kpi-label tech-font">AVG HANDLE</div>
                        </div>
                    </div>
                    
                    <div class="chart-area">
                        <svg viewBox="0 0 340 100" preserveAspectRatio="none">
                            <defs>
                                <linearGradient id="g1" x1="0" y1="0" x2="0" y2="1">
                                    <stop offset="0%" stop-color="#00b4b4" stop-opacity="0.4"/>
                                    <stop offset="100%" stop-color="#00b4b4" stop-opacity="0"/>
                                </linearGradient>
                            </defs>
                            <line x1="0" y1="20" x2="340" y2="20" stroke="#e0f7f7" stroke-width="1"/>
                            <line x1="0" y1="50" x2="340" y2="50" stroke="#e0f7f7" stroke-width="1"/>
                            <line x1="0" y1="80" x2="340" y2="80" stroke="#e0f7f7" stroke-width="1"/>
                            <path d="M0,80 C40,75 80,85 120,60 C160,35 180,80 200,70 C220,60 230,10 250,15 C270,20 290,60 340,55 L340,100 L0,100Z" fill="url(#g1)"/>
                            <path d="M0,80 C40,75 80,85 120,60 C160,35 180,80 200,70 C220,60 230,10 250,15 C270,20 290,60 340,55" fill="none" stroke="#00b4b4" stroke-width="3"/>
                            
                            <circle cx="250" cy="15" r="6" fill="#f59e0b" stroke="#fff" stroke-width="2"/>
                            <line x1="250" y1="15" x2="250" y2="100" stroke="#f59e0b" stroke-width="1.5" stroke-dasharray="4,4"/>
                            <text x="258" y="22" fill="#f59e0b" font-size="10" font-weight="800">趨勢異常</text>
                        </svg>
                    </div>
                    
                    <div class="alert-row">
                        <div class="alert-dot"></div>
                        <span>主動預警：「退貨」相關意圖激增 12%，建議即刻啟動專案應對流程。</span>
                    </div>
                </div>
            </div>
        </div>

    </div>
</section>

<section class="cta-section">
    <div style="position:relative;z-index:1;">
        <div class="cta-label tech-font">THE FUTURE OF BPO</div>
        <h2 class="cta-title tech-font">
            智慧客服，決策大腦：<br>
            企業 <span class="accent">AI-CX 智慧轉型</span>
        </h2>
        <p class="cta-sub">為您量身打造專屬的 AI 智能營運中樞，提升客戶滿意度的同時，實現營運成本的實質下降與品牌價值的長期治理。</p>
        <button class="btn-light">預約高階主管專屬展示與效益評估</button>
    </div>
</section>

<footer>
    <div class="footer-logo tech-font">TELEXPRESS 網訊電通</div>
    <div class="footer-copy">© 2026 Telexpress 網訊電通股份有限公司 · 企業級 AI-CX 客服智慧轉型</div>
</footer>

</body>
</html>
```
