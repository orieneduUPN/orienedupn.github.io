<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Escala Unidimensional del Burnout Estudiantil</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --cream: #F8F4EE;
    --warm-white: #FDFAF6;
    --ink: #1A1612;
    --ink-mid: #3D3530;
    --ink-light: #7A6E66;
    --accent: #C4451A;
    --accent-light: #F5E8E2;
    --accent-mid: #E07050;
    --teal: #1B6B5A;
    --teal-light: #E1F0EB;
    --amber: #C48A1A;
    --amber-light: #FDF3DC;
    --border: rgba(26,22,18,0.12);
    --border-strong: rgba(26,22,18,0.25);
    --shadow: 0 2px 20px rgba(26,22,18,0.08);
    --shadow-lg: 0 8px 40px rgba(26,22,18,0.14);
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--ink);
    min-height: 100vh;
    font-size: 16px;
    line-height: 1.6;
  }

  /* NAV */
  nav {
    background: var(--warm-white);
    border-bottom: 1px solid var(--border);
    padding: 0 2rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 60px;
    position: sticky;
    top: 0;
    z-index: 100;
  }
  nav .logo {
    font-family: 'Playfair Display', serif;
    font-size: 0.95rem;
    font-weight: 700;
    color: var(--accent);
    letter-spacing: -0.01em;
  }
  nav .logo span { color: var(--ink); }
  #adminBtn {
    font-size: 12px;
    color: var(--ink-light);
    background: none;
    border: 1px solid var(--border);
    padding: 6px 14px;
    border-radius: 20px;
    cursor: pointer;
    font-family: 'DM Sans', sans-serif;
    transition: all 0.2s;
  }
  #adminBtn:hover { border-color: var(--accent); color: var(--accent); }

  /* VIEWS */
  .view { display: none; }
  .view.active { display: block; }

  /* ─── PRESENTACIÓN ─── */
  #presentView {
    min-height: calc(100vh - 60px);
    display: none;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 3rem 1.5rem;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  #presentView.active { display: flex; }

  /* decorative blobs */
  #presentView::before {
    content: '';
    position: absolute;
    top: -80px; right: -80px;
    width: 320px; height: 320px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(196,69,26,0.07) 0%, transparent 70%);
    pointer-events: none;
  }
  #presentView::after {
    content: '';
    position: absolute;
    bottom: -60px; left: -60px;
    width: 260px; height: 260px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(27,107,90,0.07) 0%, transparent 70%);
    pointer-events: none;
  }

  .present-inner {
    max-width: 640px;
    width: 100%;
    animation: fadeUp 0.7s ease both;
  }
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .present-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--accent-light);
    color: var(--accent);
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 6px 16px;
    border-radius: 20px;
    margin-bottom: 2rem;
  }
  .present-badge::before {
    content: '';
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--accent);
    display: inline-block;
  }

  .present-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 5vw, 3.2rem);
    font-weight: 700;
    line-height: 1.15;
    color: var(--ink);
    margin-bottom: 0.5rem;
    letter-spacing: -0.03em;
  }
  .present-title em {
    font-style: italic;
    color: var(--accent);
  }

  .present-acronym {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    color: var(--ink-light);
    margin-bottom: 2rem;
    letter-spacing: 0.12em;
  }

  .present-divider {
    width: 48px;
    height: 2px;
    background: var(--accent);
    margin: 0 auto 2rem;
    border-radius: 2px;
  }

  .present-desc {
    font-size: 1rem;
    color: var(--ink-mid);
    line-height: 1.8;
    margin-bottom: 1.5rem;
    font-weight: 300;
  }

  .present-pills {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
    margin-bottom: 2.5rem;
  }
  .pill {
    display: flex;
    align-items: center;
    gap: 6px;
    background: var(--warm-white);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 6px 14px;
    font-size: 13px;
    color: var(--ink-mid);
  }
  .pill-dot {
    width: 7px; height: 7px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .present-anon {
    background: var(--teal-light);
    border: 1px solid rgba(27,107,90,0.2);
    border-radius: 12px;
    padding: 0.9rem 1.25rem;
    display: inline-flex;
    align-items: center;
    gap: 10px;
    font-size: 13px;
    color: var(--teal);
    margin-bottom: 2.5rem;
    text-align: left;
    max-width: 460px;
  }
  .anon-icon {
    font-size: 1.3rem;
    flex-shrink: 0;
  }

  .btn-siguiente {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    padding: 16px 36px;
    background: var(--accent);
    color: white;
    border: none;
    border-radius: 40px;
    font-size: 16px;
    font-weight: 600;
    font-family: 'DM Sans', sans-serif;
    cursor: pointer;
    transition: all 0.25s;
    letter-spacing: 0.01em;
    box-shadow: 0 4px 24px rgba(196,69,26,0.25);
  }
  .btn-siguiente:hover {
    background: #A33815;
    transform: translateY(-2px);
    box-shadow: 0 8px 32px rgba(196,69,26,0.35);
  }
  .btn-siguiente svg { transition: transform 0.2s; }
  .btn-siguiente:hover svg { transform: translateX(4px); }

  .present-footer {
    margin-top: 2rem;
    font-size: 12px;
    color: var(--ink-light);
  }

  /* ─── SURVEY ─── */
  .hero {
    max-width: 680px;
    margin: 0 auto;
    padding: 3rem 2rem 1.5rem;
    text-align: center;
  }
  .hero h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.4rem, 3vw, 1.9rem);
    font-weight: 700;
    color: var(--ink);
    margin-bottom: 0.5rem;
  }
  .hero p { color: var(--ink-light); font-size: 0.95rem; font-weight: 300; }

  .form-wrap {
    max-width: 720px;
    margin: 0 auto;
    padding: 0 1.5rem 4rem;
  }

  /* GÉNERO */
  .genero-card {
    background: var(--warm-white);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 1.5rem 2rem;
    margin-bottom: 1.5rem;
    box-shadow: var(--shadow);
  }
  .genero-card label.section-label {
    display: block;
    font-size: 13px;
    font-weight: 600;
    color: var(--ink-mid);
    letter-spacing: 0.04em;
    text-transform: uppercase;
    margin-bottom: 1rem;
  }
  .genero-options {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }
  .genero-btn {
    flex: 1;
    min-width: 100px;
    padding: 10px 16px;
    background: var(--cream);
    border: 1.5px solid var(--border-strong);
    border-radius: 10px;
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    font-weight: 500;
    color: var(--ink-mid);
    cursor: pointer;
    transition: all 0.18s;
    text-align: center;
  }
  .genero-btn:hover { border-color: var(--accent); color: var(--accent); background: var(--accent-light); }
  .genero-btn.selected { border-color: var(--accent); background: var(--accent); color: white; }

  /* INSTRUCCIONES */
  .instrucciones {
    background: var(--teal-light);
    border-left: 4px solid var(--teal);
    border-radius: 0 12px 12px 0;
    padding: 1rem 1.5rem;
    margin-bottom: 1.5rem;
    font-size: 14px;
    color: var(--teal);
    line-height: 1.7;
  }

  /* PROGRESS */
  .progress-label {
    font-size: 12px;
    color: var(--ink-light);
    text-align: right;
    margin-bottom: 6px;
  }
  .progress-bar-wrap {
    background: var(--border);
    border-radius: 4px;
    height: 4px;
    margin-bottom: 1rem;
    overflow: hidden;
  }
  .progress-bar-fill {
    background: var(--accent);
    height: 100%;
    border-radius: 4px;
    transition: width 0.4s ease;
    width: 0%;
  }

  /* ITEMS */
  .items-card {
    background: var(--warm-white);
    border: 1px solid var(--border);
    border-radius: 16px;
    overflow: hidden;
    box-shadow: var(--shadow);
    margin-bottom: 1.5rem;
  }
  .header-row {
    display: grid;
    grid-template-columns: 1fr repeat(4, 80px);
    padding: 0.75rem 1.5rem;
    background: var(--ink);
    gap: 8px;
  }
  .header-row span {
    text-align: center;
    font-size: 10px;
    font-weight: 600;
    color: rgba(255,255,255,0.65);
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }
  .header-row span:first-child { text-align: left; color: rgba(255,255,255,0.4); }

  .item-row {
    display: grid;
    grid-template-columns: 1fr repeat(4, 80px);
    align-items: center;
    padding: 1rem 1.5rem;
    border-bottom: 1px solid var(--border);
    gap: 8px;
    transition: background 0.15s;
  }
  .item-row:last-child { border-bottom: none; }
  .item-row:hover { background: var(--cream); }
  .item-row.answered { background: #fafaf8; }

  .item-num {
    font-size: 11px;
    font-weight: 600;
    color: var(--accent);
    display: block;
    margin-bottom: 2px;
  }
  .item-text { font-size: 14px; color: var(--ink-mid); line-height: 1.5; }

  .radio-cell { display: flex; justify-content: center; align-items: center; }
  .radio-cell input[type="radio"] {
    appearance: none;
    -webkit-appearance: none;
    width: 20px; height: 20px;
    border: 2px solid var(--border-strong);
    border-radius: 50%;
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
    flex-shrink: 0;
  }
  .radio-cell input[type="radio"]:checked { border-color: var(--accent); background: var(--accent); }
  .radio-cell input[type="radio"]:checked::after {
    content: '';
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    width: 6px; height: 6px;
    border-radius: 50%;
    background: white;
  }
  .radio-cell input[type="radio"]:hover:not(:checked) { border-color: var(--accent-mid); }

  /* SUBMIT */
  .submit-btn {
    width: 100%;
    padding: 16px 24px;
    background: var(--accent);
    color: white;
    border: none;
    border-radius: 12px;
    font-size: 16px;
    font-weight: 600;
    font-family: 'DM Sans', sans-serif;
    cursor: pointer;
    transition: all 0.2s;
  }
  .submit-btn:hover:not(:disabled) { background: #A33815; transform: translateY(-1px); box-shadow: 0 4px 20px rgba(196,69,26,0.3); }
  .submit-btn:disabled { background: var(--ink-light); cursor: not-allowed; }

  /* ─── RESULT ─── */
  .result-wrap {
    max-width: 600px;
    margin: 0 auto;
    padding: 3rem 1.5rem 4rem;
    text-align: center;
    animation: fadeUp 0.5s ease both;
  }
  .result-icon {
    width: 80px; height: 80px;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 2.2rem;
    margin: 0 auto 1.5rem;
  }
  .result-genero-tag {
    display: inline-block;
    font-size: 12px;
    color: var(--ink-light);
    background: var(--cream);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 4px 12px;
    margin-bottom: 1rem;
  }
  .result-title { font-family: 'Playfair Display', serif; font-size: 2rem; font-weight: 700; margin-bottom: 0.25rem; }
  .result-pct { font-size: 3.5rem; font-weight: 700; font-variant-numeric: tabular-nums; margin: 0.25rem 0; }
  .result-desc { font-size: 15px; color: var(--ink-light); max-width: 440px; margin: 1rem auto 2rem; line-height: 1.7; font-weight: 300; }

  .result-baremo {
    background: var(--warm-white);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 1.5rem;
    margin-bottom: 2rem;
    text-align: left;
  }
  .result-baremo h3 { font-size: 11px; font-weight: 600; color: var(--ink-light); letter-spacing: 0.08em; text-transform: uppercase; margin-bottom: 1rem; }
  .baremo-row { display: flex; justify-content: space-between; align-items: center; padding: 8px 12px; border-radius: 8px; margin-bottom: 4px; font-size: 14px; }
  .nivel-dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; margin-right: 8px; }

  .btn-retry { padding: 12px 28px; background: none; border: 1px solid var(--border-strong); border-radius: 8px; font-family: 'DM Sans', sans-serif; font-size: 14px; color: var(--ink-mid); cursor: pointer; transition: all 0.2s; }
  .btn-retry:hover { background: var(--ink); color: white; border-color: var(--ink); }

  /* ─── ADMIN ─── */
  .admin-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 200; align-items: center; justify-content: center; }
  .admin-overlay.open { display: flex; }
  .admin-modal { background: var(--warm-white); border-radius: 16px; padding: 2rem; width: 100%; max-width: 380px; box-shadow: var(--shadow-lg); margin: 1rem; }
  .admin-modal h2 { font-family: 'Playfair Display', serif; font-size: 1.4rem; margin-bottom: 0.4rem; }
  .admin-modal p { font-size: 13px; color: var(--ink-light); margin-bottom: 1.5rem; }
  .admin-modal input { width: 100%; padding: 10px 14px; border: 1px solid var(--border-strong); border-radius: 8px; font-size: 15px; font-family: 'DM Sans', sans-serif; background: var(--cream); color: var(--ink); outline: none; margin-bottom: 1rem; }
  .admin-modal input:focus { border-color: var(--accent); }
  .modal-btns { display: flex; gap: 10px; }
  .modal-btns button { flex: 1; padding: 10px; border-radius: 8px; font-family: 'DM Sans', sans-serif; font-size: 14px; cursor: pointer; font-weight: 500; }
  .btn-cancel { background: none; border: 1px solid var(--border-strong); color: var(--ink-mid); }
  .btn-enter { background: var(--ink); border: none; color: white; }
  .btn-cancel:hover { background: var(--cream); }
  .btn-enter:hover { background: var(--accent); }
  .error-msg { font-size: 12px; color: var(--accent); margin-bottom: 10px; display: none; }

  #adminView { max-width: 940px; margin: 0 auto; padding: 2rem 1.5rem 4rem; }
  .admin-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 2rem; flex-wrap: wrap; gap: 1rem; }
  .admin-header h1 { font-family: 'Playfair Display', serif; font-size: 1.8rem; }
  .btn-logout { padding: 8px 18px; background: none; border: 1px solid var(--border-strong); border-radius: 8px; font-family: 'DM Sans', sans-serif; font-size: 13px; color: var(--ink-mid); cursor: pointer; }
  .btn-logout:hover { background: var(--accent); color: white; border-color: var(--accent); }

  .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 12px; margin-bottom: 2rem; }
  .stat-card { background: var(--warm-white); border: 1px solid var(--border); border-radius: 12px; padding: 1rem 1.25rem; text-align: center; }
  .stat-label { font-size: 11px; font-weight: 600; color: var(--ink-light); letter-spacing: 0.06em; text-transform: uppercase; margin-bottom: 6px; }
  .stat-value { font-size: 1.8rem; font-weight: 700; color: var(--ink); font-variant-numeric: tabular-nums; }

  .chart-card { background: var(--warm-white); border: 1px solid var(--border); border-radius: 16px; padding: 1.5rem 2rem; margin-bottom: 1.5rem; box-shadow: var(--shadow); }
  .chart-card h2 { font-family: 'Playfair Display', serif; font-size: 1.05rem; margin-bottom: 1.25rem; color: var(--ink); }

  .chart-tabs { display: flex; gap: 8px; margin-bottom: 1.25rem; }
  .chart-tab { padding: 6px 16px; border-radius: 20px; font-size: 13px; font-family: 'DM Sans', sans-serif; cursor: pointer; border: 1px solid var(--border-strong); background: none; color: var(--ink-light); transition: all 0.2s; }
  .chart-tab.active { background: var(--ink); color: white; border-color: var(--ink); }

  .responses-table { background: var(--warm-white); border: 1px solid var(--border); border-radius: 16px; overflow: hidden; box-shadow: var(--shadow); }
  .responses-table h2 { font-family: 'Playfair Display', serif; font-size: 1.05rem; padding: 1.25rem 1.5rem; border-bottom: 1px solid var(--border); }
  table { width: 100%; border-collapse: collapse; font-size: 14px; }
  th { padding: 10px 1.25rem; text-align: left; font-size: 11px; font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase; color: var(--ink-light); background: var(--cream); border-bottom: 1px solid var(--border); }
  td { padding: 11px 1.25rem; border-bottom: 1px solid var(--border); color: var(--ink-mid); }
  tr:last-child td { border-bottom: none; }
  tr:hover td { background: var(--cream); }

  .nivel-badge { display: inline-block; padding: 3px 10px; border-radius: 20px; font-size: 12px; font-weight: 600; }
  .empty-state { text-align: center; padding: 3rem 2rem; color: var(--ink-light); font-size: 15px; }
  .btn-clear { padding: 8px 16px; background: none; border: 1px solid rgba(196,69,26,0.25); color: #A32D2D; border-radius: 8px; font-family: 'DM Sans', sans-serif; font-size: 12px; cursor: pointer; }
  .btn-clear:hover { background: #FCEBEB; }

  @media (max-width: 600px) {
    .item-row, .header-row { grid-template-columns: 1fr repeat(4, 48px); padding: 0.75rem 0.85rem; gap: 3px; }
    .header-row span { font-size: 8px; }
    .item-text { font-size: 13px; }
    .radio-cell input[type="radio"] { width: 18px; height: 18px; }
    .present-title { font-size: 1.8rem; }
  }
</style>
</head>
<body>

<nav>
  <div class="logo">EUBE <span>· Burnout Estudiantil</span></div>
  <button id="adminBtn" onclick="openAdminModal()">Panel administrador</button>
</nav>

<!-- ═══ VISTA PRESENTACIÓN ═══ -->
<div id="presentView" class="view active">
  <div class="present-inner">
    <div class="present-badge">Instrumento psicométrico validado</div>

    <h1 class="present-title">
      Escala Unidimensional del<br>
      <em>Burnout Estudiantil</em>
    </h1>
    <p class="present-acronym">EUBE</p>
    <div class="present-divider"></div>

    <p class="present-desc">
      Esta plataforma tiene como propósito proporcionar de manera <strong>interactiva</strong> la Escala Unidimensional del Burnout Estudiantil (EUBE) con <strong>fines académicos e investigativos</strong>. Permite identificar el nivel de agotamiento relacionado con la vida escolar en estudiantes, a través de un instrumento breve y de fácil aplicación.
    </p>

    <div class="present-pills">
      <div class="pill"><span class="pill-dot" style="background:var(--accent)"></span> 15 ítems de respuesta</div>
      <div class="pill"><span class="pill-dot" style="background:var(--teal)"></span> Resultado inmediato</div>
      <div class="pill"><span class="pill-dot" style="background:var(--amber)"></span> Fines académicos</div>
      <div class="pill"><span class="pill-dot" style="background:var(--ink-light)"></span> Approx. 3–5 minutos</div>
    </div>

    <div class="present-anon">
      <span class="anon-icon">🔒</span>
      <span>Esta escala se responde de manera <strong>anónima</strong>. No se solicita ningún dato personal identificable. Solo se registrará tu género y tus respuestas con fines estadísticos.</span>
    </div>

    <button class="btn-siguiente" onclick="goToSurvey()">
      Comenzar escala
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
    </button>

    <p class="present-footer">Desarrollado con fines de investigación académica · EUBE</p>
  </div>
</div>

<!-- ═══ VISTA ENCUESTA ═══ -->
<div id="surveyView" class="view">
  <div class="hero">
    <h2>Escala EUBE</h2>
    <p>Selecciona la opción que mejor describa tu experiencia para cada afirmación.</p>
  </div>

  <div class="form-wrap">

    <!-- GÉNERO -->
    <div class="genero-card">
      <label class="section-label">¿Con qué género te identificas?</label>
      <div class="genero-options" id="generoOpts">
        <button class="genero-btn" onclick="selectGenero(this,'Masculino')">Masculino</button>
        <button class="genero-btn" onclick="selectGenero(this,'Femenino')">Femenino</button>
        <button class="genero-btn" onclick="selectGenero(this,'No binario')">No binario</button>
        <button class="genero-btn" onclick="selectGenero(this,'Prefiero no decir')">Prefiero no decir</button>
      </div>
    </div>

    <div class="instrucciones">
      <strong>Instrucciones:</strong> Señala la frecuencia con la que sientes o percibes, en tu caso, cada una de las siguientes situaciones. Selecciona <em>Nunca, Algunas veces, Casi siempre</em> o <em>Siempre</em> para cada afirmación.
    </div>

    <div class="progress-label"><span id="progressText">0 de 15 respondidos</span></div>
    <div class="progress-bar-wrap"><div class="progress-bar-fill" id="progressFill"></div></div>

    <div class="items-card">
      <div class="header-row">
        <span>Afirmación</span>
        <span>Nunca</span>
        <span>Algunas veces</span>
        <span>Casi siempre</span>
        <span>Siempre</span>
      </div>
      <div id="itemsContainer"></div>
    </div>

    <button class="submit-btn" id="submitBtn" onclick="submitForm()" disabled>
      Ver mis resultados
    </button>
  </div>
</div>

<!-- ═══ VISTA RESULTADO ═══ -->
<div id="resultView" class="view">
  <div class="result-wrap">
    <div class="result-icon" id="resultIcon"></div>
    <div class="result-genero-tag" id="resultGeneroTag"></div>
    <div class="result-title" id="resultNivel"></div>
    <div class="result-pct" id="resultPct"></div>
    <p class="result-desc" id="resultDesc"></p>

    <div class="result-baremo">
      <h3>Escala de interpretación · Baremo</h3>
      <div class="baremo-row" id="bar0">
        <div><span class="nivel-dot" style="background:#1B6B5A"></span>Sin burnout significativo</div>
        <div style="color:var(--ink-light);font-size:13px">0% – 25%</div>
      </div>
      <div class="baremo-row" id="bar1">
        <div><span class="nivel-dot" style="background:#C48A1A"></span>Burnout leve</div>
        <div style="color:var(--ink-light);font-size:13px">26% – 50%</div>
      </div>
      <div class="baremo-row" id="bar2">
        <div><span class="nivel-dot" style="background:#C4451A"></span>Burnout moderado</div>
        <div style="color:var(--ink-light);font-size:13px">51% – 75%</div>
      </div>
      <div class="baremo-row" id="bar3">
        <div><span class="nivel-dot" style="background:#1A1612"></span>Burnout profundo</div>
        <div style="color:var(--ink-light);font-size:13px">76% – 100%</div>
      </div>
    </div>

    <button class="btn-retry" onclick="resetAll()">Volver al inicio</button>
  </div>
</div>

<!-- ═══ ADMIN VIEW ═══ -->
<div id="adminView" class="view">
  <div class="admin-header">
    <h1>Panel de administrador</h1>
    <button class="btn-logout" onclick="logout()">Cerrar sesión</button>
  </div>

  <div class="stats-grid" id="statsGrid"></div>

  <div class="chart-card">
    <h2>Distribución por nivel de burnout</h2>
    <div class="chart-tabs">
      <button class="chart-tab active" id="tabAll" onclick="filterChart('all',this)">Todos</button>
      <button class="chart-tab" id="tabM" onclick="filterChart('Masculino',this)">Masculino</button>
      <button class="chart-tab" id="tabF" onclick="filterChart('Femenino',this)">Femenino</button>
      <button class="chart-tab" id="tabNB" onclick="filterChart('No binario',this)">No binario</button>
    </div>
    <div style="position:relative;height:280px;">
      <canvas id="barChart" role="img" aria-label="Gráfico de barras con distribución de niveles de burnout"></canvas>
    </div>
  </div>

  <div class="chart-card">
    <h2>Distribución porcentual</h2>
    <div style="display:flex;gap:2rem;align-items:center;flex-wrap:wrap;">
      <div style="position:relative;height:220px;width:220px;flex-shrink:0;">
        <canvas id="pieChart" role="img" aria-label="Gráfico circular de proporciones por nivel de burnout"></canvas>
      </div>
      <div id="pieLegend"></div>
    </div>
  </div>

  <div class="responses-table">
    <h2>Registros individuales</h2>
    <div id="tableContainer"></div>
  </div>

  <div style="text-align:right;padding:0.5rem 1.5rem 1.5rem;">
    <button class="btn-clear" onclick="clearData()">Borrar todos los registros</button>
  </div>
</div>

<!-- ADMIN MODAL -->
<div class="admin-overlay" id="adminOverlay">
  <div class="admin-modal">
    <h2>Acceso administrador</h2>
    <p>Ingresa la contraseña para ver el panel de resultados.</p>
    <p class="error-msg" id="errorMsg">Contraseña incorrecta.</p>
    <input type="password" id="passwordInput" placeholder="Contraseña"
      onkeydown="if(event.key==='Enter')checkPassword()">
    <div class="modal-btns">
      <button class="btn-cancel" onclick="closeAdminModal()">Cancelar</button>
      <button class="btn-enter" onclick="checkPassword()">Entrar</button>
    </div>
  </div>
</div>

<script>
const ITEMS = [
  "El tener que asistir diariamente a clases me cansa",
  "Mis problemas escolares me deprimen fácilmente",
  "Durante las clases me siento somnoliento",
  "Creo que estudiar hace que me sienta agotado",
  "Cada vez me es más difícil concentrarme en las clases",
  "Me desilusionan mis estudios",
  "Antes de terminar mi horario de clases ya me siento cansado",
  "No me interesa asistir a clases",
  "Cada vez me cuesta más trabajo ponerle atención al maestro",
  "El asistir a clases se me hace aburrido",
  "Siento que estudiar me está desgastando físicamente",
  "Cada vez me siento más frustrado por ir a la escuela",
  "No creo terminar con éxito mis estudios",
  "Siento que tengo más problemas para recordar lo que estudio",
  "Creo que estudiar me está desgastando emocionalmente"
];

const NIVELES = [
  { label:"No presenta", min:0, max:25, color:"#1B6B5A", bg:"#E1F0EB", icon:"🌿",
    desc:"No presentas indicadores significativos de burnout. Mantén hábitos saludables de estudio y descanso para seguir así." },
  { label:"Leve", min:26, max:50, color:"#C48A1A", bg:"#FDF3DC", icon:"🌤",
    desc:"Presentas síntomas leves de burnout estudiantil. Revisa tu organización académica, tus tiempos de descanso y busca actividades que te recarguen de energía." },
  { label:"Moderado", min:51, max:75, color:"#C4451A", bg:"#F5E8E2", icon:"⚠️",
    desc:"Tu nivel de burnout es moderado. Es importante que hables con alguien de confianza, reduzcas la carga cuando sea posible y consideres apoyo psicológico o de orientación." },
  { label:"Profundo", min:76, max:100, color:"#1A1612", bg:"#F0EDE8", icon:"🔴",
    desc:"Presentas un nivel profundo de burnout estudiantil. Se recomienda buscar atención psicológica profesional y hablar con tutores o familiares sobre tu situación." }
];

const ADMIN_PASS = "admin2024";
const STORAGE_KEY = "eube_respuestas_v2";

let answers = new Array(15).fill(null);
let generoSeleccionado = null;
let barChartInst = null;
let pieChartInst = null;
let currentFilter = 'all';

// Build items
const container = document.getElementById('itemsContainer');
ITEMS.forEach((text, i) => {
  const row = document.createElement('div');
  row.className = 'item-row';
  row.id = 'row' + i;
  row.innerHTML = `
    <div>
      <span class="item-num">Ítem ${i+1}</span>
      <span class="item-text">${text}</span>
    </div>
    ${[1,2,3,4].map(v => `
      <div class="radio-cell">
        <input type="radio" name="item${i}" value="${v}"
          onchange="onAnswer(${i},${v})"
          aria-label="${['Nunca','Algunas veces','Casi siempre','Siempre'][v-1]}">
      </div>`).join('')}
  `;
  container.appendChild(row);
});

function goToSurvey() {
  showView('surveyView');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function selectGenero(btn, val) {
  document.querySelectorAll('.genero-btn').forEach(b => b.classList.remove('selected'));
  btn.classList.add('selected');
  generoSeleccionado = val;
  updateSubmit();
}

function onAnswer(idx, val) {
  answers[idx] = val;
  document.getElementById('row' + idx).classList.add('answered');
  updateProgress();
}

function updateProgress() {
  const count = answers.filter(a => a !== null).length;
  const pct = Math.round((count / 15) * 100);
  document.getElementById('progressFill').style.width = pct + '%';
  document.getElementById('progressText').textContent = count + ' de 15 respondidos';
  updateSubmit();
}

function updateSubmit() {
  const count = answers.filter(a => a !== null).length;
  document.getElementById('submitBtn').disabled = (count < 10 || !generoSeleccionado);
}

function getNivel(pct) {
  return NIVELES.find(n => pct >= n.min && pct <= n.max) || NIVELES[3];
}

function calcScore() {
  const valid = answers.filter(a => a !== null);
  if (valid.length < 10) return null;
  const mean = valid.reduce((a,b) => a+b, 0) / valid.length;
  return Math.round(mean * 25);
}

function submitForm() {
  const pct = calcScore();
  if (pct === null || !generoSeleccionado) return;
  const nivel = getNivel(pct);

  const registros = getRegistros();
  registros.push({
    genero: generoSeleccionado,
    pct,
    nivel: nivel.label,
    fecha: new Date().toLocaleString('es-MX', { dateStyle:'short', timeStyle:'short' })
  });
  localStorage.setItem(STORAGE_KEY, JSON.stringify(registros));

  document.getElementById('resultIcon').textContent = nivel.icon;
  document.getElementById('resultIcon').style.background = nivel.bg;
  document.getElementById('resultGeneroTag').textContent = 'Género: ' + generoSeleccionado;
  document.getElementById('resultNivel').textContent =
    nivel.label === 'No presenta' ? 'Sin burnout significativo' : 'Burnout ' + nivel.label.toLowerCase();
  document.getElementById('resultNivel').style.color = nivel.color;
  document.getElementById('resultPct').textContent = pct + '%';
  document.getElementById('resultPct').style.color = nivel.color;
  document.getElementById('resultDesc').textContent = nivel.desc;

  ['bar0','bar1','bar2','bar3'].forEach((id,i) => {
    const el = document.getElementById(id);
    el.style.background = '';
    el.style.fontWeight = '';
    el.style.borderRadius = '';
  });
  const nIdx = NIVELES.indexOf(nivel);
  const activeBar = document.getElementById('bar' + nIdx);
  activeBar.style.background = nivel.bg;
  activeBar.style.fontWeight = '600';
  activeBar.style.borderRadius = '8px';

  showView('resultView');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function resetAll() {
  answers = new Array(15).fill(null);
  generoSeleccionado = null;
  document.querySelectorAll('input[type="radio"]').forEach(r => r.checked = false);
  document.querySelectorAll('.item-row').forEach(r => r.classList.remove('answered'));
  document.querySelectorAll('.genero-btn').forEach(b => b.classList.remove('selected'));
  updateProgress();
  showView('presentView');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function showView(id) {
  document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

// Admin
function openAdminModal() {
  document.getElementById('adminOverlay').classList.add('open');
  setTimeout(() => document.getElementById('passwordInput').focus(), 100);
}
function closeAdminModal() {
  document.getElementById('adminOverlay').classList.remove('open');
  document.getElementById('passwordInput').value = '';
  document.getElementById('errorMsg').style.display = 'none';
}
function checkPassword() {
  if (document.getElementById('passwordInput').value === ADMIN_PASS) {
    closeAdminModal();
    showView('adminView');
    currentFilter = 'all';
    renderAdmin();
  } else {
    document.getElementById('errorMsg').style.display = 'block';
    document.getElementById('passwordInput').value = '';
    document.getElementById('passwordInput').focus();
  }
}
function logout() { showView('presentView'); }

function getRegistros() {
  try { return JSON.parse(localStorage.getItem(STORAGE_KEY)) || []; } catch { return []; }
}

function countByNivel(registros) {
  const counts = [0,0,0,0];
  const map = {"No presenta":0,"Leve":1,"Moderado":2,"Profundo":3};
  registros.forEach(r => { const i = map[r.nivel]; if (i !== undefined) counts[i]++; });
  return counts;
}

function filterChart(val, btn) {
  currentFilter = val;
  document.querySelectorAll('.chart-tab').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  const registros = getRegistros();
  const filtered = val === 'all' ? registros : registros.filter(r => r.genero === val);
  const counts = countByNivel(filtered);
  barChartInst.data.datasets[0].data = counts;
  barChartInst.update();
}

function renderAdmin() {
  const registros = getRegistros();
  const total = registros.length;
  const counts = countByNivel(registros);
  const avgPct = total ? Math.round(registros.reduce((a,r) => a+r.pct, 0) / total) : 0;
  const modIdx = counts.indexOf(Math.max(...counts));

  // Gender breakdown
  const gCount = {};
  registros.forEach(r => { gCount[r.genero] = (gCount[r.genero] || 0) + 1; });

  document.getElementById('statsGrid').innerHTML = `
    <div class="stat-card"><div class="stat-label">Total respondentes</div><div class="stat-value">${total}</div></div>
    <div class="stat-card"><div class="stat-label">Promedio general</div><div class="stat-value">${avgPct}%</div></div>
    <div class="stat-card"><div class="stat-label">Nivel más frecuente</div><div class="stat-value" style="font-size:1rem;margin-top:6px">${total ? NIVELES[modIdx].label : '—'}</div></div>
    <div class="stat-card"><div class="stat-label">Moderado + Profundo</div><div class="stat-value">${total ? Math.round(((counts[2]+counts[3])/total)*100) : 0}%</div></div>
  `;

  // Bar chart
  if (barChartInst) barChartInst.destroy();
  const bCtx = document.getElementById('barChart').getContext('2d');
  barChartInst = new Chart(bCtx, {
    type: 'bar',
    data: {
      labels: ['No presenta','Leve','Moderado','Profundo'],
      datasets: [{
        label: 'Personas',
        data: counts,
        backgroundColor: ['#1B6B5A','#C48A1A','#C4451A','#1A1612'],
        borderRadius: 6,
        borderSkipped: false
      }]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { display: false } },
      scales: {
        y: { beginAtZero: true, ticks: { stepSize: 1, color:'#7A6E66', font:{family:'DM Sans',size:12} }, grid:{ color:'rgba(26,22,18,0.06)' } },
        x: { ticks: { color:'#7A6E66', font:{family:'DM Sans',size:12} }, grid:{ display:false } }
      }
    }
  });

  // Pie chart
  if (pieChartInst) pieChartInst.destroy();
  const pCtx = document.getElementById('pieChart').getContext('2d');
  pieChartInst = new Chart(pCtx, {
    type: 'doughnut',
    data: {
      labels: ['No presenta','Leve','Moderado','Profundo'],
      datasets: [{
        data: counts,
        backgroundColor: ['#1B6B5A','#C48A1A','#C4451A','#1A1612'],
        borderWidth: 3,
        borderColor: '#FDFAF6'
      }]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend:{ display:false }, tooltip:{ enabled: total > 0 } },
      cutout: '62%'
    }
  });

  document.getElementById('pieLegend').innerHTML = NIVELES.map((n,i) => `
    <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px;">
      <span style="width:12px;height:12px;border-radius:2px;background:${n.color};display:inline-block;flex-shrink:0;"></span>
      <div>
        <div style="font-size:14px;font-weight:500;color:#3D3530">${n.label}</div>
        <div style="font-size:12px;color:#7A6E66">${counts[i]} personas · ${total ? Math.round((counts[i]/total)*100) : 0}%</div>
      </div>
    </div>`).join('');

  // Table
  const tableContainer = document.getElementById('tableContainer');
  if (total === 0) {
    tableContainer.innerHTML = '<div class="empty-state">Aún no hay registros disponibles.</div>';
    return;
  }
  tableContainer.innerHTML = `
    <table>
      <thead>
        <tr>
          <th>#</th><th>Género</th><th>Porcentaje</th><th>Nivel</th><th>Fecha</th>
        </tr>
      </thead>
      <tbody>
        ${[...registros].reverse().map((r,i) => {
          const niv = NIVELES.find(n => n.label === r.nivel) || NIVELES[0];
          return `<tr>
            <td style="color:var(--ink-light);font-size:13px">${registros.length - i}</td>
            <td style="font-weight:500">${r.genero}</td>
            <td style="font-variant-numeric:tabular-nums;font-weight:700;color:${niv.color}">${r.pct}%</td>
            <td><span class="nivel-badge" style="background:${niv.bg};color:${niv.color}">${r.nivel}</span></td>
            <td style="font-size:13px;color:var(--ink-light)">${r.fecha}</td>
          </tr>`;
        }).join('')}
      </tbody>
    </table>`;
}

function clearData() {
  if (confirm('¿Borrar todos los registros? Esta acción no se puede deshacer.')) {
    localStorage.removeItem(STORAGE_KEY);
    renderAdmin();
  }
}

document.getElementById('adminOverlay').addEventListener('click', function(e) {
  if (e.target === this) closeAdminModal();
});
</script>
</body>
</html>
