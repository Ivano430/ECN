<!DOCTYPE html>

<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="ECN Révision">
<meta name="theme-color" content="#0a0e1a">
<title>ECN Révision Pro</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root{--bg:#0a0e1a;--surface:#111827;--surface2:#1a2235;--border:#1e2d45;--accent:#3b82f6;--accent2:#06b6d4;--gold:#f59e0b;--green:#10b981;--red:#ef4444;--text:#f1f5f9;--muted:#64748b;--safe-top:env(safe-area-inset-top,0px);--safe-bot:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{height:100%;background:var(--bg);color:var(--text);font-family:'DM Sans',sans-serif;overflow:hidden}
#splash{position:fixed;inset:0;background:var(--bg);display:flex;flex-direction:column;align-items:center;justify-content:center;z-index:1000;transition:opacity .5s ease}
#splash.hidden{opacity:0;pointer-events:none}
.splash-logo{font-family:'Syne',sans-serif;font-size:3rem;font-weight:800;letter-spacing:-2px}
.splash-logo span{color:var(--accent)}
.splash-sub{color:var(--muted);font-size:.9rem;margin-top:.5rem;letter-spacing:3px;text-transform:uppercase}
.splash-bar{width:200px;height:3px;background:var(--border);border-radius:9px;margin-top:2.5rem;overflow:hidden}
.splash-fill{height:100%;background:linear-gradient(90deg,var(--accent),var(--accent2));border-radius:9px;animation:fill 1.8s ease forwards}
@keyframes fill{from{width:0}to{width:100%}}
#app{display:none;flex-direction:column;height:100%;padding-top:var(--safe-top);padding-bottom:var(--safe-bot)}
#app.visible{display:flex}
.header{padding:14px 20px 10px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--border);background:var(--bg);z-index:10;flex-shrink:0}
.header-logo{font-family:'Syne',sans-serif;font-size:1.25rem;font-weight:800;letter-spacing:-1px}
.header-logo span{color:var(--accent)}
.score-badge{background:var(--surface2);border:1px solid var(--border);border-radius:20px;padding:4px 12px;font-size:.8rem;font-weight:500}
.score-badge b{color:var(--accent)}
.cfg-btn{background:none;border:none;font-size:1.3rem;cursor:pointer;padding:4px}
.page{display:none;flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;flex-direction:column}
.page.active{display:flex}
.home-hero{padding:28px 20px 20px;background:linear-gradient(180deg,#0d1526 0%,var(--bg) 100%);flex-shrink:0}
.home-greeting{color:var(--muted);font-size:.85rem;text-transform:uppercase;letter-spacing:2px;margin-bottom:6px}
.home-title{font-family:'Syne',sans-serif;font-size:1.7rem;font-weight:800;line-height:1.2}
.home-title em{color:var(--accent);font-style:normal}
.stats-row{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:20px 20px 0;flex-shrink:0}
.stat-card{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:14px 12px;text-align:center}
.stat-num{font-family:'Syne',sans-serif;font-size:1.5rem;font-weight:800;color:var(--accent)}
.stat-lbl{font-size:.7rem;color:var(--muted);margin-top:2px}
.section-title{font-family:'Syne',sans-serif;font-weight:700;font-size:.85rem;padding:20px 20px 12px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;flex-shrink:0}
.session-list{padding:0 20px 20px;display:flex;flex-direction:column;gap:10px}
.session-card{background:var(--surface);border:1.5px solid var(--border);border-radius:16px;padding:16px;cursor:pointer;display:flex;justify-content:space-between;align-items:center;transition:border-color .15s}
.session-card:active{border-color:var(--accent)}
.session-name{font-family:'Syne',sans-serif;font-size:.98rem;font-weight:700}
.session-meta{font-size:.78rem;color:var(--muted);margin-top:4px}
.session-arrow{color:var(--muted);font-size:1.2rem}
.tag-specialty{display:inline-block;padding:3px 10px;border-radius:20px;font-size:.7rem;font-weight:700;margin-top:6px;border:1px solid}
.tag-chir{color:#818cf8;border-color:#818cf8;background:rgba(129,140,248,.1)}
.tag-gynec{color:#f472b6;border-color:#f472b6;background:rgba(244,114,182,.1)}
.tag-custom{color:var(--accent2);border-color:var(--accent2);background:rgba(6,182,212,.1)}
.qcm-header{padding:18px 20px 14px;border-bottom:1px solid var(--border);flex-shrink:0}
.qcm-meta{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px}
.qcm-category{font-size:.75rem;color:var(--accent2);font-weight:600;text-transform:uppercase;letter-spacing:1.5px}
.qcm-counter{font-size:.8rem;color:var(--muted)}
.progress-bar{height:4px;background:var(--border);border-radius:9px;overflow:hidden}
.progress-fill{height:100%;background:linear-gradient(90deg,var(--accent),var(--accent2));border-radius:9px;transition:width .4s ease}
.qcm-scroll{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch}
.qcm-body{padding:20px}
.question-num{font-size:.75rem;color:var(--gold);font-weight:600;text-transform:uppercase;letter-spacing:1px;margin-bottom:10px}
.question-text{font-family:'Syne',sans-serif;font-size:1rem;font-weight:600;line-height:1.55;margin-bottom:22px}
.options-list{display:flex;flex-direction:column;gap:10px}
.option-btn{background:var(--surface);border:1.5px solid var(--border);border-radius:14px;padding:14px 16px;display:flex;align-items:flex-start;gap:12px;cursor:pointer;transition:all .15s;text-align:left;font-family:'DM Sans',sans-serif;font-size:.92rem;color:var(--text);-webkit-appearance:none;width:100%}
.option-btn:active{transform:scale(.98)}
.option-letter{width:28px;height:28px;border-radius:50%;background:var(--surface2);border:1.5px solid var(--border);display:flex;align-items:center;justify-content:center;font-family:'Syne',sans-serif;font-size:.8rem;font-weight:700;flex-shrink:0;margin-top:-1px}
.option-btn.correct{border-color:var(--green);background:rgba(16,185,129,.1)}
.option-btn.correct .option-letter{background:var(--green);border-color:var(--green);color:white}
.option-btn.wrong{border-color:var(--red);background:rgba(239,68,68,.08)}
.option-btn.wrong .option-letter{background:var(--red);border-color:var(--red);color:white}
.explanation-box{margin:16px 0 8px;background:var(--surface2);border:1px solid var(--border);border-left:3px solid var(--accent);border-radius:0 12px 12px 0;padding:14px 16px;display:none;animation:slideIn .3s ease}
.explanation-box.show{display:block}
@keyframes slideIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}
.expl-label{font-size:.7rem;color:var(--accent);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:6px}
.expl-text{font-size:.88rem;line-height:1.6;color:#cbd5e1}
.qcm-actions{padding:12px 20px;display:flex;gap:10px;flex-shrink:0;border-top:1px solid var(--border)}
.btn-primary{flex:1;background:var(--accent);color:white;border:none;border-radius:14px;padding:15px;font-family:'Syne',sans-serif;font-size:.95rem;font-weight:700;cursor:pointer;transition:opacity .15s;-webkit-appearance:none}
.btn-primary:active{opacity:.85}
.btn-primary:disabled{opacity:.4}
.btn-secondary{background:var(--surface);color:var(--text);border:1.5px solid var(--border);border-radius:14px;padding:15px 18px;font-family:'Syne',sans-serif;font-size:.95rem;font-weight:600;cursor:pointer;-webkit-appearance:none;transition:opacity .15s}
.btn-secondary:active{opacity:.75}
.results-wrap{padding:28px 20px;display:flex;flex-direction:column;align-items:center;gap:20px}
.result-circle{width:130px;height:130px;border-radius:50%;border:4px solid var(--accent);display:flex;flex-direction:column;align-items:center;justify-content:center;background:radial-gradient(circle,rgba(59,130,246,.1) 0%,transparent 70%)}
.result-pct{font-family:'Syne',sans-serif;font-size:2.2rem;font-weight:800;color:var(--accent)}
.result-label{font-size:.75rem;color:var(--muted)}
.result-title{font-family:'Syne',sans-serif;font-size:1.4rem;font-weight:800;text-align:center}
.result-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;width:100%}
.rs-card{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:14px;text-align:center}
.rs-num{font-family:'Syne',sans-serif;font-size:1.4rem;font-weight:800}
.rs-num.g{color:var(--green)}.rs-num.r{color:var(--red)}.rs-num.b{color:var(--accent)}
.rs-lbl{font-size:.72rem;color:var(--muted);margin-top:3px}
.results-actions{display:flex;flex-direction:column;gap:10px;width:100%}
.add-header{padding:20px 20px 16px;border-bottom:1px solid var(--border);flex-shrink:0}
.add-title{font-family:'Syne',sans-serif;font-size:1.2rem;font-weight:800}
.add-sub{font-size:.85rem;color:var(--muted);margin-top:4px;line-height:1.5}
.add-body{padding:20px;display:flex;flex-direction:column;gap:18px}
.field-label{font-size:.75rem;color:var(--muted);font-weight:600;text-transform:uppercase;letter-spacing:1px;margin-bottom:8px}
.file-drop{border:2px dashed var(--border);border-radius:16px;padding:28px 20px;display:flex;flex-direction:column;align-items:center;gap:8px;cursor:pointer;transition:border-color .2s;background:var(--surface);text-align:center}
.file-drop.active{border-color:var(--accent);background:rgba(59,130,246,.05)}
.file-drop input{display:none}
.file-drop-icon{font-size:2.2rem}
.file-drop-text{font-family:'Syne',sans-serif;font-size:.95rem;font-weight:700}
.file-drop-sub{font-size:.78rem;color:var(--muted)}
.file-chosen{font-size:.82rem;color:var(--accent);font-weight:600}
.count-row{display:flex;align-items:center;gap:14px}
.count-btn{width:38px;height:38px;border-radius:50%;background:var(--surface2);border:1.5px solid var(--border);font-size:1.2rem;cursor:pointer;display:flex;align-items:center;justify-content:center;color:var(--text);-webkit-appearance:none}
.count-val{font-family:'Syne',sans-serif;font-size:1.3rem;font-weight:800;min-width:32px;text-align:center}
.specialty-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
.spec-chip{background:var(--surface);border:1.5px solid var(--border);border-radius:10px;padding:10px 12px;font-size:.82rem;cursor:pointer;transition:all .15s;-webkit-appearance:none;color:var(--text);font-family:'DM Sans',sans-serif;text-align:left}
.spec-chip.selected{border-color:var(--accent);background:rgba(59,130,246,.12);color:var(--accent);font-weight:600}
.ai-status{background:var(--surface2);border:1px solid var(--border);border-radius:14px;padding:16px;display:none;gap:12px;align-items:flex-start}
.ai-status.show{display:flex}
.ai-spinner{width:20px;height:20px;border:2px solid var(--border);border-top-color:var(--accent);border-radius:50%;animation:spin .8s linear infinite;flex-shrink:0;margin-top:2px}
@keyframes spin{to{transform:rotate(360deg)}}
.ai-status-text{font-size:.88rem;color:var(--muted);line-height:1.5}
.ai-status-text b{color:var(--text)}
.browse-header{padding:18px 20px 14px;border-bottom:1px solid var(--border);flex-shrink:0}
.browse-title{font-family:'Syne',sans-serif;font-size:1.2rem;font-weight:800;margin-bottom:12px}
.search-box{display:flex;align-items:center;gap:10px;background:var(--surface2);border:1.5px solid var(--border);border-radius:12px;padding:10px 14px}
.search-box input{flex:1;background:none;border:none;outline:none;font-size:.92rem;color:var(--text);font-family:'DM Sans',sans-serif}
.filter-row{display:flex;gap:8px;overflow-x:auto;padding:12px 20px;scrollbar-width:none;-ms-overflow-style:none;flex-shrink:0}
.filter-row::-webkit-scrollbar{display:none}
.filter-chip{background:var(--surface);border:1.5px solid var(--border);border-radius:20px;padding:6px 14px;font-size:.8rem;white-space:nowrap;cursor:pointer;-webkit-appearance:none;color:var(--text);font-family:'DM Sans',sans-serif;transition:all .15s}
.filter-chip.active{background:var(--accent);border-color:var(--accent);color:white;font-weight:600}
.qcm-list{padding:0 20px 20px;display:flex;flex-direction:column;gap:10px}
.qcm-item{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:14px 16px;display:flex;align-items:flex-start;gap:12px}
.qcm-item-num{font-family:'Syne',sans-serif;font-size:.72rem;font-weight:800;color:var(--accent2);background:rgba(6,182,212,.1);padding:4px 8px;border-radius:8px;white-space:nowrap;flex-shrink:0}
.qcm-item-text{font-size:.88rem;line-height:1.5;color:#cbd5e1}
.qcm-item-meta{font-size:.73rem;color:var(--muted);margin-top:4px}
.qcm-item-tag{display:inline-block;background:var(--surface2);border:1px solid var(--border);border-radius:6px;padding:2px 8px;font-size:.7rem;color:var(--muted)}
.nav-bar{display:flex;background:var(--surface);border-top:1px solid var(--border);padding:8px 0 calc(8px + var(--safe-bot));flex-shrink:0}
.nav-item{flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;cursor:pointer;padding:6px 0;transition:all .15s}
.nav-icon{font-size:1.4rem}
.nav-label{font-size:.63rem;font-weight:600;text-transform:uppercase;letter-spacing:.5px;color:var(--muted)}
.nav-item.active .nav-label{color:var(--accent)}
.nav-item.active .nav-icon{transform:translateY(-2px)}
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,.8);z-index:500;display:flex;align-items:flex-end;transition:opacity .3s}
.modal-overlay.hidden{opacity:0;pointer-events:none}
.modal-sheet{width:100%;background:var(--surface);border-radius:24px 24px 0 0;padding:24px 24px calc(28px + var(--safe-bot))}
.modal-handle{width:40px;height:4px;background:var(--border);border-radius:2px;margin:0 auto 20px}
.modal-title{font-family:'Syne',sans-serif;font-size:1.2rem;font-weight:800;margin-bottom:6px}
.modal-sub{font-size:.85rem;color:var(--muted);margin-bottom:18px;line-height:1.6}
.steps-box{background:var(--surface2);border:1px solid var(--border);border-radius:12px;padding:14px 16px;margin-bottom:18px}
.step{display:flex;gap:10px;align-items:flex-start;margin-bottom:10px}
.step:last-child{margin-bottom:0}
.step-num{width:22px;height:22px;border-radius:50%;background:var(--accent);color:white;font-size:.72rem;font-weight:800;display:flex;align-items:center;justify-content:center;flex-shrink:0;margin-top:1px}
.step-text{font-size:.82rem;color:#cbd5e1;line-height:1.5}
.step-text a{color:var(--accent2)}
.modal-input{width:100%;background:var(--surface2);border:1.5px solid var(--border);border-radius:12px;padding:14px 16px;font-size:.95rem;color:var(--text);font-family:'DM Sans',sans-serif;outline:none;margin-bottom:16px;transition:border-color .2s}
.modal-input:focus{border-color:var(--accent)}
.toast{position:fixed;bottom:calc(85px + var(--safe-bot));left:50%;transform:translateX(-50%) translateY(20px);background:var(--surface2);border:1px solid var(--border);border-radius:12px;padding:12px 20px;font-size:.88rem;font-weight:500;opacity:0;transition:all .3s;pointer-events:none;white-space:nowrap;z-index:999;box-shadow:0 8px 32px rgba(0,0,0,.4)}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
.toast.success{border-color:var(--green);color:var(--green)}
.toast.error{border-color:var(--red);color:var(--red)}
.empty-state{text-align:center;padding:50px 30px;color:var(--muted)}
.empty-icon{font-size:3rem;margin-bottom:12px}
.empty-text{font-family:'Syne',sans-serif;font-size:1rem;font-weight:700;color:var(--text);margin-bottom:6px}
textarea{width:100%;background:var(--surface);border:1.5px solid var(--border);border-radius:14px;padding:14px;color:var(--text);font-family:'DM Sans',sans-serif;font-size:.9rem;resize:none;height:100px;outline:none}
textarea:focus{border-color:var(--accent)}
</style>
</head>
<body>
<div id="splash">
  <div class="splash-logo">ECN<span>Pro</span></div>
  <div class="splash-sub">Révision Médicale</div>
  <div class="splash-bar"><div class="splash-fill"></div></div>
</div>
<div id="app">
  <div class="header">
    <div class="header-logo">ECN<span>Pro</span></div>
    <div style="display:flex;gap:8px;align-items:center">
      <div class="score-badge">Score : <b id="globalScore">—</b></div>
      <button class="cfg-btn" onclick="showKeyModal()">⚙️</button>
    </div>
  </div>

  <!-- HOME -->

  <div class="page active" id="page-home">
    <div class="home-hero">
      <div class="home-greeting">Tableau de bord</div>
      <div class="home-title">Bienvenue sur<br><em>ECN Révision Pro</em></div>
    </div>
    <div class="stats-row">
      <div class="stat-card"><div class="stat-num" id="statTotal">0</div><div class="stat-lbl">QCM total</div></div>
      <div class="stat-card"><div class="stat-num" id="statDone">0</div><div class="stat-lbl">Répondus</div></div>
      <div class="stat-card"><div class="stat-num" id="statPct">—</div><div class="stat-lbl">Réussite</div></div>
    </div>
    <div class="section-title">Sessions de révision</div>
    <div class="session-list" id="sessionList"></div>
  </div>

  <!-- QCM -->

  <div class="page" id="page-qcm" style="overflow:hidden">
    <div class="qcm-header">
      <div class="qcm-meta">
        <div class="qcm-category" id="qcmCategory">—</div>
        <div class="qcm-counter" id="qcmCounter">1/10</div>
      </div>
      <div class="progress-bar"><div class="progress-fill" id="progressFill" style="width:10%"></div></div>
    </div>
    <div class="qcm-scroll">
      <div class="qcm-body">
        <div class="question-num" id="questionNum">Question 1</div>
        <div class="question-text" id="questionText">Chargement…</div>
        <div class="options-list" id="optionsList"></div>
        <div class="explanation-box" id="explanationBox">
          <div class="expl-label">💡 Explication</div>
          <div class="expl-text" id="explanationText"></div>
        </div>
      </div>
    </div>
    <div class="qcm-actions">
      <button class="btn-secondary" onclick="goHome()">⬅</button>
      <button class="btn-primary" id="nextBtn" onclick="nextQuestion()" disabled>Suivant →</button>
    </div>
  </div>

  <!-- RESULTS -->

  <div class="page" id="page-results">
    <div class="results-wrap">
      <div class="result-circle">
        <div class="result-pct" id="resPct">—</div>
        <div class="result-label">Score</div>
      </div>
      <div class="result-title" id="resTitle">Session terminée !</div>
      <div class="result-stats">
        <div class="rs-card"><div class="rs-num g" id="resCorrect">0</div><div class="rs-lbl">Correctes</div></div>
        <div class="rs-card"><div class="rs-num r" id="resWrong">0</div><div class="rs-lbl">Fausses</div></div>
        <div class="rs-card"><div class="rs-num b" id="resTotal">0</div><div class="rs-lbl">Total</div></div>
      </div>
      <div class="results-actions">
        <button class="btn-primary" onclick="restartSession()">🔄 Recommencer</button>
        <button class="btn-secondary" style="width:100%;text-align:center" onclick="goHome()">🏠 Accueil</button>
      </div>
    </div>
  </div>

  <!-- GÉNERER -->

  <div class="page" id="page-add">
    <div class="add-header">
      <div class="add-title">🤖 Générer des QCM par IA</div>
      <div class="add-sub">Importez un fichier ou collez un texte médical. L'IA (Gemini — gratuit) génère automatiquement des QCM avec explications.</div>
    </div>
    <div class="add-body">
      <div>
        <div class="field-label">📎 Fichier source (.docx ou .txt)</div>
        <label class="file-drop" id="fileDrop">
          <div class="file-drop-icon">📄</div>
          <div class="file-drop-text">Appuyer pour sélectionner</div>
          <div class="file-drop-sub">.docx · .txt acceptés</div>
          <div class="file-chosen" id="fileChosen" style="display:none"></div>
          <input type="file" id="fileInput" accept=".docx,.txt" onchange="fileSelected(this)">
        </label>
      </div>
      <div>
        <div class="field-label">✏️ Ou coller un texte médical</div>
        <textarea id="pasteText" placeholder="Coller ici un cours, dossier clinique ou notes de révision…"></textarea>
      </div>
      <div>
        <div class="field-label">📊 Nombre de QCM à générer</div>
        <div class="count-row">
          <button class="count-btn" onclick="changeCount(-5)">−</button>
          <div class="count-val" id="countVal">10</div>
          <button class="count-btn" onclick="changeCount(5)">+</button>
        </div>
      </div>
      <div>
        <div class="field-label">🏥 Spécialité</div>
        <div class="specialty-grid">
          <button class="spec-chip" onclick="toggleSpec(this,'Chirurgie')">🔪 Chirurgie</button>
          <button class="spec-chip" onclick="toggleSpec(this,'Gynécologie')">👶 Gynécologie</button>
          <button class="spec-chip" onclick="toggleSpec(this,'Anesthésie')">💉 Anesthésie</button>
          <button class="spec-chip" onclick="toggleSpec(this,'Médecine interne')">🩺 Méd. interne</button>
          <button class="spec-chip" onclick="toggleSpec(this,'Cardiologie')">❤️ Cardiologie</button>
          <button class="spec-chip" onclick="toggleSpec(this,'Pédiatrie')">🧒 Pédiatrie</button>
          <button class="spec-chip" onclick="toggleSpec(this,'Neurologie')">🧠 Neurologie</button>
          <button class="spec-chip" onclick="toggleSpec(this,'Autre')">➕ Autre</button>
        </div>
      </div>
      <div class="ai-status" id="aiStatus">
        <div class="ai-spinner"></div>
        <div class="ai-status-text" id="aiStatusText"><b>Analyse en cours…</b><br>L'IA génère vos QCM.</div>
      </div>
      <button class="btn-primary" id="generateBtn" onclick="generateQCM()">✨ Générer les QCM</button>
    </div>
  </div>

  <!-- BROWSE -->

  <div class="page" id="page-browse" style="overflow:hidden">
    <div class="browse-header">
      <div class="browse-title">Toutes les questions</div>
      <div class="search-box">
        <span>🔍</span>
        <input type="text" placeholder="Rechercher…" oninput="filterQuestions(this.value)" id="searchInput">
      </div>
    </div>
    <div class="filter-row">
      <button class="filter-chip active" onclick="setFilter('all',this)">Toutes</button>
      <button class="filter-chip" onclick="setFilter('Chirurgie',this)">Chirurgie</button>
      <button class="filter-chip" onclick="setFilter('Gynécologie',this)">Gynécologie</button>
      <button class="filter-chip" onclick="setFilter('Anesthésie',this)">Anesthésie</button>
    </div>
    <div style="flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch">
      <div class="qcm-list" id="qcmList"></div>
    </div>
  </div>

  <div class="nav-bar">
    <div class="nav-item active" onclick="navigate('home',this)"><div class="nav-icon">🏠</div><div class="nav-label">Accueil</div></div>
    <div class="nav-item" onclick="navigate('browse',this)"><div class="nav-icon">📚</div><div class="nav-label">Questions</div></div>
    <div class="nav-item" onclick="navigate('add',this)"><div class="nav-icon">✨</div><div class="nav-label">Générer</div></div>
  </div>
</div>

<!-- MODAL CLÉ GEMINI -->

<div class="modal-overlay hidden" id="keyModal" onclick="closeModalOutside(event)">
  <div class="modal-sheet">
    <div class="modal-handle"></div>
    <div class="modal-title">🔑 Clé API Gemini (100% gratuit)</div>
    <div class="modal-sub">Nécessaire pour générer des QCM par IA. Aucune carte bancaire — compte Google suffit.</div>
    <div class="steps-box">
      <div class="step"><div class="step-num">1</div><div class="step-text">Aller sur <a href="https://aistudio.google.com/app/apikey" target="_blank">aistudio.google.com/app/apikey</a></div></div>
      <div class="step"><div class="step-num">2</div><div class="step-text">Se connecter avec un compte Google</div></div>
      <div class="step"><div class="step-num">3</div><div class="step-text">Cliquer <b>"Create API key"</b> → copier la clé</div></div>
      <div class="step"><div class="step-num">4</div><div class="step-text">Coller la clé ci-dessous et enregistrer</div></div>
    </div>
    <input type="text" class="modal-input" id="keyInput" placeholder="AIzaSy…" autocomplete="off" spellcheck="false">
    <button class="btn-primary" onclick="saveKey()">✅ Enregistrer la clé</button>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
const SESSIONS_DEFAULT=[
{id:'ecn-chir-2024',name:'ECN Chirurgie & Spécialités',specialty:'Chirurgie',tagClass:'tag-chir',questions:[
{q:"L'hypospadias est associé avec laquelle des propositions suivantes ?",options:["Le déplacement ventral du méat urétral","L'incidence élevée de cryptorchidie","Le degré de l'hypospadias exige la réparation","Toutes les réponses ci-dessus","Aucune des réponses ci-dessus"],answer:3,explanation:"L'hypospadias associe : déplacement ventral du méat urétral (définition), incidence élevée de cryptorchidie (~10%), et la sévérité conditionne l'indication chirurgicale. Toutes ces propositions sont donc correctes (réponse D)."},
{q:"Élargissement du balayage duodénal avec déplacement vers le bas et la droite — diagnostic le plus probable ?",options:["Position anormale de l'estomac","Tumeur de la tête du pancréas","Occlusion partielle du jéjunum","Élargissement du lobe gauche du foie","Toutes les réponses"],answer:1,explanation:"L'élargissement du cadre duodénal (signe du C inversé) avec déplacement inférieur droit est le signe radiologique classique d'une masse céphalopancréatique comprimant le duodénum. Pathognomonique de tumeur de la tête du pancréas."},
{q:"En ligature saphène pour varices, laquelle des veines ne ligaturez-vous PAS ?",options:["Fémorale latérale superficielle","Épigastrique inférieure profonde","Circonflexe iliaque superficielle","Pudendale superficielle externe","Aucune de ces réponses"],answer:1,explanation:"La veine épigastrique inférieure PROFONDE n'est pas ligaturée lors d'une ligature saphéno-fémorale. Seules les branches superficielles confluant à la jonction saphéno-fémorale sont ligaturées pour prévenir les récidives."},
{q:"La cause de l'hématome sous-dural traumatique est souvent :",options:["Une fracture du crâne","Une lésion étendue de la tête","Une lésion sévère OU légère de la tête","Une déchirure de l'artère méningée moyenne","Toutes les réponses"],answer:2,explanation:"L'hématome sous-dural résulte de la rupture des veines-ponts cortico-durales. Il peut survenir après un traumatisme LÉGER ou SÉVÈRE, particulièrement chez les personnes âgées ou sous anticoagulants. Ne pas confondre avec l'HED dû à l'artère méningée moyenne."},
{q:"Homme 78 ans, hernie inguinale réductible. Quelle condition justifie de RETARDER la chirurgie élective ?",options:["Pontage coronarien il y a 3 mois","Antécédent de tabagisme","Distension des veines jugulaires","Hypertension artérielle contrôlée","AIT il y a 3 ans"],answer:2,explanation:"La distension des veines jugulaires signe une insuffisance cardiaque droite ACTIVE = contre-indication formelle à toute chirurgie élective. Un pontage >6 semaines est généralement acceptable. HTA contrôlée et tabagisme ne sont pas des contre-indications."},
{q:"IRA post-op, kaliémie 7,5 mEq/L, ondes T pointues à l'ECG. Quel traitement EN PREMIER ?",options:["Insuline + glucose","Bicarbonate de sodium","Gluconate de calcium","Kayexalate (polystyrène)","Furosémide"],answer:2,explanation:"Le gluconate de calcium est l'URGENCE ABSOLUE : action en 1-3 min, il stabilise la membrane myocardique et prévient la fibrillation ventriculaire. Il n'abaisse pas la kaliémie. L'insuline+glucose et le bicarbonate font entrer K+ dans les cellules (action en 15-30 min)."},
{q:"Oligurie post-op. Quelle valeur oriente vers l'HYPOVOLÉMIE (cause pré-rénale) ?",options:["Natriurie 28 mEq/L","Chlorure urinaire 15 mEq/L","FENa inférieure à 1%","Rapport créatinine U/S égal à 20","Osmolarité urinaire 350 mOsm/kg"],answer:2,explanation:"La FENa < 1% est le marqueur le plus fiable d'une cause pré-rénale : le tubule rénal hyperréabsorbe le sodium pour compenser l'hypovolémie. Natriurie < 20 mEq/L, FENa < 1%, osmolarité > 500 mOsm/kg = tableau pré-rénal."},
{q:"Enfant 4 ans, TCE, sang derrière le tympan gauche. Le scanner montrera probablement :",options:["Hématome sous-dural","Hématome épidural","Hémorragie intra-ventriculaire","Fracture de la base du crâne","Hydrocéphalie"],answer:3,explanation:"L'hémotympan (sang derrière le tympan) est pathognomonique d'une fracture du rocher (os temporal = base du crâne). Triade : hémotympan + signe de Battle (ecchymose mastoïdienne) + otorrhée de LCR. Rechercher une paralysie faciale associée."},
{q:"Adolescente 16 ans, angine récente, état de choc, douleur hypochondre gauche, abdomen rigide. Diagnostic ?",options:["Pyélonéphrite aiguë","Syndrome de Fitz-Hugh-Curtis","Ulcère peptique perforé","Péritonite bactérienne primaire","Rupture de la rate"],answer:4,explanation:"Rupture splénique sur mononucléose infectieuse (MNI / EBV). L'angine à EBV précède la rupture traumatique ou spontanée de la rate. Choc hémorragique + douleur en hypochondre gauche + abdomen rigide = hémopéritoine. Splénectomie ou chirurgie conservatrice en urgence."},
{q:"Quelle douleur abdominale aiguë nécessite TOUJOURS une chirurgie en urgence ?",options:["Pancréatite aiguë","Ischémie mésentérique aiguë","Diverticulite aiguë","Cholécystite aiguë","Maladie de Crohn aiguë"],answer:1,explanation:"L'ischémie mésentérique aiguë = urgence chirurgicale ABSOLUE. Toute ischémie intestinale > 6h aboutit à une nécrose irréversible. Mortalité > 70% si retard. Les autres pathologies peuvent être gérées médicalement en 1ère intention."},
{q:"Iléus biliaire — définition correcte ?",options:["Empierrement cholédocien","Péritonite par perforation vésiculaire","Occlusion inflammatoire du grêle au contact d'une cholécystite","Occlusion mécanique du grêle par un calcul vésiculaire migré","Aucune réponse correcte"],answer:3,explanation:"L'iléus biliaire = occlusion mécanique du grêle par un calcul biliaire migré via une fistule bilio-digestive (cholécysto-duodénale ++). Triade de Rigler (pathognomonique) : pneumobilie + calcul ectopique visible + occlusion du grêle. Sujet âgé, femme ++."},
{q:"Complication que la diverticulose sigmoïdienne NE PROVOQUE PAS ?",options:["Dégénérescence maligne","Hémorragie digestive basse","Abcès périsigmoïdien","Péritonite généralisée par perforation","Fistule sigmoïdo-vésicale"],answer:0,explanation:"La dégénérescence maligne N'EST PAS une complication de la diverticulose colique. Les diverticules sont des pseudodiverticules muqueux non néoplasiques. Complications réelles : hémorragie (20%), diverticulite → abcès → fistule → péritonite → occlusion."}
]},
{id:'ecn-gynec-2024',name:'ECN Gynécologie-Obstétrique',specialty:'Gynécologie',tagClass:'tag-gynec',questions:[
{q:"Agent infectieux impliqué dans la genèse du cancer du col utérin ?",options:["Trichomonas vaginalis","Gonocoque","Chlamydia trachomatis","Papillomavirus humain (HPV)","Mycoplasme"],answer:3,explanation:"Le HPV (souches oncogènes 16 et 18) est responsable de 99% des cancers du col. Mécanisme : intégration virale → inactivation de p53 et Rb → transformation maligne. Prévention : vaccination anti-HPV (Gardasil) + dépistage par frottis."},
{q:"Examen de dépistage systématique recommandé chez la femme ménopausée ?",options:["Dosage de la FSH","Dosage des œstrogènes","Radiographie du rachis lombaire","Mammographie","Hystérographie"],answer:3,explanation:"La mammographie est l'UNIQUE dépistage organisé recommandé chez la femme ménopausée (50-74 ans, tous les 2 ans). Réduction de la mortalité par cancer du sein de 20-30%. Les dosages hormonaux n'ont pas d'indication en dépistage systématique."},
{q:"Examen affirmant l'ÉVOLUTIVITÉ d'une grossesse avec métrorragies à 10 semaines d'aménorrhée ?",options:["HCG urinaire","HCG bêta plasmatique","Progestéronémie plasmatique","Test immunologique de grossesse","Échographie obstétricale"],answer:4,explanation:"Seule l'ÉCHOGRAPHIE affirme l'évolutivité en visualisant l'activité cardiaque embryonnaire (détectable dès 6 SA). L'HCG bêta confirme la grossesse mais pas son évolutivité. Une progestérone < 25 ng/mL oriente vers une grossesse non évolutive mais n'est pas formelle."},
{q:"Prise en charge du nouveau-né de mère AgHBs ET AgHBe positifs ?",options:["Aucun traitement particulier","Immunoglobulines polyvalentes","Vaccination anti-HB seule","Immunoglobulines spécifiques anti-HBs seules","Séro-vaccination (Ig spécifiques + vaccin HB)"],answer:4,explanation:"Séro-vaccination OBLIGATOIRE dans les 12-24h : Immunoglobulines anti-HBs SPÉCIFIQUES (protection passive immédiate) + vaccin HB (protection active durable). AgHBe+ signifie réplication virale active → risque de transmission verticale > 90% sans prévention."},
{q:"Médicament formellement contre-indiqué au 1er trimestre de grossesse ?",options:["Céphalosporines","Anti-Vitamine K (AVK/warfarine)","Paracétamol","Salbutamol","Ampicilline"],answer:1,explanation:"Les AVK sont tératogènes au 1er trimestre (embryopathie warfarinique : hypoplasie nasale, pointillés épiphysaires, RCIU) et hémorragiques aux 2ème-3ème trimestres. Remplacés impérativement par les HBPM pendant toute la grossesse."},
{q:"Principale cause de mortalité dans le syndrome néphrotique idiopathique de l'enfant ?",options:["Péritonite bactérienne spontanée à Pneumocoque","Insuffisance rénale aiguë","Complications hyperlipidémiques","Insuffisance cardiaque congestive","Crise hypertensive"],answer:0,explanation:"La péritonite à Pneumocoque est la 1ère cause de mortalité dans le SNI de l'enfant, liée à la perte urinaire d'IgG et d'opsonines (hypo-immunoglobulinémie). Prévention : vaccination anti-pneumococcique et pénicilline V prophylactique pendant les phases actives."},
{q:"Contraception pour hôtesse de l'air 23 ans avec migraines — méthode la plus appropriée ?",options:["Implant sous-cutané (Nexplanon)","Injection de dépôt progestérone (Depo-Provera)","Pilule œstroprogestative combinée","Spermicide seul","Pilule microprogestative (progestatif seul)"],answer:4,explanation:"La migraine (surtout avec aura) est une CONTRE-INDICATION ABSOLUE aux œstroprogestatifs (risque d'AVC ×3-4, risque thromboembolique). La pilule microprogestative est efficace et sans risque vasculaire. L'implant est aussi excellent mais impose un geste médical."},
{q:"Malformation fœtale la plus fréquemment associée à la présentation de face ?",options:["Prématurité","Placenta praevia","Hydrocéphalie","Anencéphalie","Aucune relation établie"],answer:3,explanation:"L'anencéphalie est la malformation la plus associée à la présentation de face : l'absence de voûte crânienne empêche la flexion normale de la tête. C'est un signe d'appel à rechercher systématiquement en cas de présentation de face découverte à l'échographie."},
{q:"Méthode la plus pratiquée pour confirmer la rupture prématurée des membranes ?",options:["Examen au spéculum stérile seul","Spéculum stérile + Nitrazine Paper Test","Échographie (quantification du LA)","Dosage glucose/fructose vaginal","Fern test (cristallisation en fougère)"],answer:1,explanation:"L'examen au spéculum stérile (visualisation de l'écoulement de LCA) combiné au Nitrazine Test (virage au bleu si pH > 7, car LCA alcalin) est la méthode de confirmation la plus utilisée. L'échographie quantifie le LA mais ne confirme pas la rupture."},
{q:"Effet indésirable des bêta-2-mimétiques (tocolyse) ?",options:["Œdème bilatéral des pieds","Hypertension artérielle","Palpitations et tachycardie","Réduction du champ visuel bitemporale","Bloc de branche gauche"],answer:2,explanation:"Les bêta-2-mimétiques (salbutamol, ritodrine) provoquent : tachycardie maternelle et fœtale, palpitations, tremblements, hypokaliémie et hyperglycémie. L'HTA n'est PAS un effet bêta-2 (plutôt tendance à l'hypotension). Réduction du champ visuel → adénome hypophysaire."}
]}
];

let sessions=[], currentSession=null, currentIndex=0, currentAnswered=false;
let sessionScores={correct:0,wrong:0,total:0};
let generateCount=10, selectedSpec='', currentFilter='all', selectedFile=null;

function init(){
  sessions=[...SESSIONS_DEFAULT];
  try{const s=JSON.parse(localStorage.getItem('ecn_custom')||'[]');s.forEach(x=>{if(!sessions.find(y=>y.id===x.id))sessions.push(x);});}catch(e){}
  renderHome(); renderBrowse(); updateGlobalScore();
  if(!localStorage.getItem('ecn_gemini_key')) setTimeout(showKeyModal,1200);
  setTimeout(()=>{document.getElementById('splash').classList.add('hidden');document.getElementById('app').classList.add('visible');},1900);
}

function navigate(page,el){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  document.getElementById('page-'+page).classList.add('active');
  if(el)el.classList.add('active');
  if(page==='browse')renderBrowse();
}
function goHome(){navigate('home');document.querySelectorAll('.nav-item')[0].classList.add('active');renderHome();updateGlobalScore();}

function renderHome(){
  const total=sessions.reduce((a,s)=>a+s.questions.length,0);
  document.getElementById('statTotal').textContent=total;
  const g=getGlobalStats();
  document.getElementById('statDone').textContent=g.done;
  document.getElementById('statPct').textContent=g.done>0?Math.round(g.correct/g.done*100)+'%':'—';
  document.getElementById('sessionList').innerHTML=sessions.map(s=>`
    <div class="session-card" onclick="startSession('${s.id}')">
      <div>
        <div class="session-name">${s.name}</div>
        <div class="session-meta">${s.questions.length} questions</div>
        <span class="tag-specialty ${s.tagClass}">${s.specialty}</span>
      </div>
      <div class="session-arrow">▶</div>
    </div>`).join('');
}

function startSession(id){
  currentSession=sessions.find(s=>s.id===id);
  if(!currentSession)return;
  currentIndex=0;
  sessionScores={correct:0,wrong:0,total:currentSession.questions.length};
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  document.getElementById('page-qcm').classList.add('active');
  renderQuestion();
}

function renderQuestion(){
  const q=currentSession.questions[currentIndex];
  const total=currentSession.questions.length;
  currentAnswered=false;
  document.getElementById('qcmCategory').textContent=currentSession.specialty;
  document.getElementById('qcmCounter').textContent=(currentIndex+1)+' / '+total;
  document.getElementById('progressFill').style.width=(((currentIndex+1)/total)*100)+'%';
  document.getElementById('questionNum').textContent='Question '+(currentIndex+1);
  document.getElementById('questionText').textContent=q.q;
  document.getElementById('explanationBox').classList.remove('show');
  document.getElementById('nextBtn').disabled=true;
  document.getElementById('nextBtn').textContent=currentIndex<total-1?'Suivant →':'Voir les résultats ✓';
  const L=['A','B','C','D','E','F'];
  document.getElementById('optionsList').innerHTML=q.options.map((o,i)=>`
    <button class="option-btn" onclick="selectAnswer(${i})">
      <div class="option-letter">${L[i]}</div>
      <div>${o.replace(/^[A-Fa-f][.)]\s*/,'')}</div>
    </button>`).join('');
  document.querySelector('.qcm-scroll').scrollTop=0;
}

function selectAnswer(idx){
  if(currentAnswered)return;
  currentAnswered=true;
  const q=currentSession.questions[currentIndex];
  document.querySelectorAll('.option-btn').forEach((b,i)=>{
    if(i===q.answer)b.classList.add('correct');
    else if(i===idx&&i!==q.answer)b.classList.add('wrong');
  });
  if(idx===q.answer)sessionScores.correct++;else sessionScores.wrong++;
  document.getElementById('explanationText').textContent=q.explanation;
  document.getElementById('explanationBox').classList.add('show');
  document.getElementById('nextBtn').disabled=false;
  saveStats();
}

function nextQuestion(){
  currentIndex++;
  if(currentIndex>=currentSession.questions.length)showResults();
  else renderQuestion();
}

function showResults(){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById('page-results').classList.add('active');
  const pct=Math.round(sessionScores.correct/sessionScores.total*100);
  document.getElementById('resPct').textContent=pct+'%';
  document.getElementById('resCorrect').textContent=sessionScores.correct;
  document.getElementById('resWrong').textContent=sessionScores.wrong;
  document.getElementById('resTotal').textContent=sessionScores.total;
  document.getElementById('resTitle').textContent=pct>=80?'🎉 Excellent résultat !':pct>=60?'👍 Bon travail !':'📖 À retravailler';
  updateGlobalScore();
}

function restartSession(){if(currentSession)startSession(currentSession.id);}

function renderBrowse(){filterQuestions(document.getElementById('searchInput')?.value||'');}
function filterQuestions(search){
  let all=[];
  sessions.forEach(s=>s.questions.forEach((q,i)=>all.push({...q,sName:s.name,spec:s.specialty,tag:s.tagClass,idx:i+1})));
  if(currentFilter!=='all')all=all.filter(q=>q.spec===currentFilter);
  if(search)all=all.filter(q=>q.q.toLowerCase().includes(search.toLowerCase()));
  const list=document.getElementById('qcmList');
  if(!all.length){list.innerHTML='<div class="empty-state"><div class="empty-icon">🔍</div><div class="empty-text">Aucune question trouvée</div></div>';return;}
  list.innerHTML=all.map(q=>`
    <div class="qcm-item">
      <div class="qcm-item-num">Q${q.idx}</div>
      <div>
        <div class="qcm-item-text">${q.q}</div>
        <div class="qcm-item-meta"><span class="qcm-item-tag">${q.spec}</span> · ${q.sName}</div>
      </div>
    </div>`).join('');
}
function setFilter(f,el){
  currentFilter=f;
  document.querySelectorAll('.filter-chip').forEach(c=>c.classList.remove('active'));
  el.classList.add('active');
  filterQuestions(document.getElementById('searchInput')?.value||'');
}

function fileSelected(input){
  const file=input.files[0];if(!file)return;
  selectedFile=file;
  const el=document.getElementById('fileChosen');
  el.textContent='✅ '+file.name;el.style.display='block';
  document.getElementById('fileDrop').classList.add('active');
}
function changeCount(d){generateCount=Math.min(20,Math.max(5,generateCount+d));document.getElementById('countVal').textContent=generateCount;}
function toggleSpec(btn,spec){
  document.querySelectorAll('.spec-chip').forEach(c=>c.classList.remove('selected'));
  selectedSpec=selectedSpec===spec?'':spec;
  if(selectedSpec)btn.classList.add('selected');
}
function readFile(file){
  return new Promise((res,rej)=>{
    const r=new FileReader();
    r.onload=e=>{
      let txt=e.target.result;
      if(typeof txt==='string')txt=txt.replace(/<[^>]+>/g,' ').replace(/[^\x20-\x7E\u00C0-\u024F\n\r]/g,' ').replace(/\s+/g,' ').trim();
      res(txt.substring(0,7000));
    };
    r.onerror=rej;
    file.name.endsWith('.txt')?r.readAsText(file,'UTF-8'):r.readAsBinaryString(file);
  });
}

async function generateQCM(){
  const apiKey=localStorage.getItem('ecn_gemini_key');
  if(!apiKey){showKeyModal();return;}
  let text=document.getElementById('pasteText').value.trim();
  if(!text&&selectedFile){try{text=await readFile(selectedFile);}catch(e){toast('Erreur lecture fichier','error');return;}}
  if(!text){toast('Fournissez un fichier ou collez un texte','error');return;}
  const btn=document.getElementById('generateBtn');
  const status=document.getElementById('aiStatus');
  btn.disabled=true;btn.textContent='⏳ Génération en cours…';
  status.classList.add('show');
  document.getElementById('aiStatusText').innerHTML='<b>Analyse du document…</b><br>L\'IA Gemini génère vos QCM.';
  const spec=selectedSpec||'Médecine générale';
  const prompt=`Tu es un expert de l'ECN (Examen Classant National camerounais). Génère exactement ${generateCount} QCM de niveau ECN en ${spec} basés sur ce texte médical.\n\nTEXTE SOURCE :\n${text}\n\nRÈGLES :\n- ${generateCount} QCM variés, cliniques, avec pièges diagnostiques\n- 5 options (A à E), UNE seule bonne réponse\n- Explication détaillée (3-5 phrases) justifiant la bonne réponse\n- Niveau ECN : cas cliniques, raisonnement médical\n\nRÉPONDRE UNIQUEMENT EN JSON (tableau brut, sans markdown) :\n[{"q":"Question ?","options":["Option A","Option B","Option C","Option D","Option E"],"answer":0,"explanation":"Explication."}]`;
  try{
    const url='https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key='+apiKey;
    const resp=await fetch(url,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({contents:[{parts:[{text:prompt}]}],generationConfig:{temperature:0.7,maxOutputTokens:4096}})});
    if(!resp.ok){const e=await resp.json();throw new Error(e.error?.message||'Erreur API Gemini');}
    const data=await resp.json();
    let raw=data.candidates?.[0]?.content?.parts?.[0]?.text||'';
    raw=raw.replace(/```json|```/g,'').trim();
    const s=raw.indexOf('['),e=raw.lastIndexOf(']');
    if(s===-1||e===-1)throw new Error('Format JSON invalide');
    const questions=JSON.parse(raw.substring(s,e+1));
    if(!Array.isArray(questions)||!questions.length)throw new Error('Aucun QCM généré');
    const newSession={id:'ai-'+Date.now(),name:(selectedSpec||'IA')+' — '+new Date().toLocaleDateString('fr-FR'),specialty:selectedSpec||'Personnalisé',tagClass:'tag-custom',questions};
    sessions.push(newSession);
    try{localStorage.setItem('ecn_custom',JSON.stringify(sessions.filter(x=>x.id.startsWith('ai-'))));}catch(e){}
    status.classList.remove('show');btn.disabled=false;btn.textContent='✨ Générer les QCM';
    toast('✅ '+questions.length+' QCM générés !','success');
    document.getElementById('pasteText').value='';
    document.getElementById('fileChosen').style.display='none';
    document.getElementById('fileDrop').classList.remove('active');
    selectedFile=null;document.getElementById('fileInput').value='';
    document.querySelectorAll('.spec-chip').forEach(c=>c.classList.remove('selected'));selectedSpec='';
    setTimeout(()=>goHome(),1000);
  }catch(e){
    status.classList.remove('show');btn.disabled=false;btn.textContent='✨ Générer les QCM';
    toast('Erreur : '+e.message,'error');
  }
}

function saveStats(){
  try{
    const p=JSON.parse(localStorage.getItem('ecn_stats')||'{}');
    const id=currentSession.id;
    if(!p[id])p[id]={correct:0,total:0};
    p[id].total=(p[id].total||0)+1;
    if(sessionScores.correct>0)p[id].correct=(p[id].correct||0)+1;
    localStorage.setItem('ecn_stats',JSON.stringify(p));
  }catch(e){}
}
function getGlobalStats(){
  let done=0,correct=0;
  try{const p=JSON.parse(localStorage.getItem('ecn_stats')||'{}');Object.values(p).forEach(s=>{done+=s.total||0;correct+=s.correct||0;});}catch(e){}
  return{done,correct};
}
function updateGlobalScore(){
  const g=getGlobalStats();
  document.getElementById('globalScore').textContent=g.done>0?Math.round(g.correct/g.done*100)+'%':'—';
}

function showKeyModal(){
  document.getElementById('keyModal').classList.remove('hidden');
  document.getElementById('keyInput').value=localStorage.getItem('ecn_gemini_key')||'';
}
function closeModalOutside(e){if(e.target===document.getElementById('keyModal'))document.getElementById('keyModal').classList.add('hidden');}
function saveKey(){
  const key=document.getElementById('keyInput').value.trim();
  if(!key.startsWith('AIza')){toast('Clé invalide (doit commencer par AIza)','error');return;}
  localStorage.setItem('ecn_gemini_key',key);
  document.getElementById('keyModal').classList.add('hidden');
  toast('✅ Clé Gemini enregistrée','success');
}

let toastTimer;
function toast(msg,type=''){
  const t=document.getElementById('toast');
  t.textContent=msg;t.className='toast show '+type;
  clearTimeout(toastTimer);toastTimer=setTimeout(()=>t.classList.remove('show'),3000);
}
window.onload=init;
</script>

</body>
</html>
