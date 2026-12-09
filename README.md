<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Home Assistant · BG-Solutions Tech</title>
<meta name="description" content="Tutoriels Home Assistant par BG-Solutions : scripts, templates, helpers.">
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='16' fill='%230b1220'/%3E%3Cpath d='M32 12 12 30h6v20h28V30h6Z' fill='none' stroke='%2341bdf5' stroke-width='4' stroke-linejoin='round'/%3E%3Ccircle cx='32' cy='36' r='5' fill='%2341bdf5'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;600;800&family=JetBrains+Mono:wght@500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#070b14; --panel:#0e1526; --panel2:#121b30; --line:#1e2a44;
    --txt:#e8eefc; --muted:#8a99b8;
    --ha:#41bdf5; --ha2:#0b7fd1; --acc:#7c5cff; --ok:#3ddc97; --warn:#ffb547;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{
    font-family:'Outfit',system-ui,sans-serif;background:var(--bg);color:var(--txt);
    min-height:100vh;overflow-x:hidden;line-height:1.5;
  }
  /* fond animé */
  .bg{position:fixed;inset:0;z-index:-1;overflow:hidden}
  .bg::before{
    content:"";position:absolute;inset:0;
    background-image:linear-gradient(var(--line) 1px,transparent 1px),linear-gradient(90deg,var(--line) 1px,transparent 1px);
    background-size:48px 48px;opacity:.35;
    mask-image:radial-gradient(ellipse at 50% 0%,#000 20%,transparent 70%);
  }
  .blob{position:absolute;border-radius:50%;filter:blur(90px);opacity:.45;animation:float 18s ease-in-out infinite}
  .b1{width:520px;height:520px;background:var(--ha2);top:-180px;left:-120px}
  .b2{width:420px;height:420px;background:var(--acc);top:120px;right:-140px;animation-delay:-6s}
  .b3{width:360px;height:360px;background:var(--ha);bottom:-160px;left:35%;opacity:.25;animation-delay:-12s}
  @keyframes float{0%,100%{transform:translate(0,0)}50%{transform:translate(40px,30px)}}

  .wrap{max-width:1120px;margin:0 auto;padding:56px 24px 40px}

  /* en-tête */
  header{display:flex;flex-direction:column;align-items:center;text-align:center;gap:22px}
  .brands{display:flex;align-items:center;gap:18px;flex-wrap:wrap;justify-content:center}
  .brands svg{height:64px;width:auto}
  .sep{width:1px;height:44px;background:var(--line)}
  .badge{
    font-family:'JetBrains Mono',monospace;font-size:.78rem;color:var(--ha);
    border:1px solid #1d4d6b;background:#0b2233aa;padding:6px 14px;border-radius:999px;
    display:inline-flex;align-items:center;gap:8px
  }
  .dot{width:8px;height:8px;border-radius:50%;background:var(--ok);box-shadow:0 0 10px var(--ok);animation:pulse 2s infinite}
  @keyframes pulse{50%{opacity:.35}}
  h1{font-size:clamp(2.4rem,6vw,4.4rem);font-weight:800;letter-spacing:-.03em;line-height:1.05}
  h1 span{background:linear-gradient(90deg,var(--ha),var(--acc));-webkit-background-clip:text;background-clip:text;color:transparent}
  .lead{color:var(--muted);max-width:620px;font-size:1.12rem}

  /* hero illustration */
  .hero-ha{margin:8px auto 0;width:120px;height:120px}

  /* sections */
  section{margin-top:64px}
  .sec-head{display:flex;align-items:center;gap:14px;margin-bottom:20px}
  .sec-ico{width:44px;height:44px;border-radius:12px;display:grid;place-items:center;flex-shrink:0}
  .sec-ico svg{width:24px;height:24px}
  .sec-head h2{font-size:1.5rem;font-weight:600}
  .sec-head p{color:var(--muted);font-size:.92rem}
  .count{margin-left:auto;font-family:'JetBrains Mono',monospace;font-size:.75rem;color:var(--muted);border:1px solid var(--line);padding:4px 10px;border-radius:8px}

  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:18px}

  .card{
    position:relative;display:flex;flex-direction:column;gap:12px;
    padding:24px;border-radius:18px;text-decoration:none;color:inherit;
    background:linear-gradient(180deg,var(--panel2),var(--panel));
    border:1px solid var(--line);overflow:hidden;
    transition:transform .25s,border-color .25s,box-shadow .25s;
  }
  .card::before{
    content:"";position:absolute;inset:0;opacity:0;transition:opacity .3s;
    background:radial-gradient(400px circle at var(--mx,50%) var(--my,0%),var(--glow),transparent 45%);
  }
  .card:hover{transform:translateY(-4px);border-color:var(--c);box-shadow:0 18px 40px -18px var(--c)}
  .card:hover::before{opacity:.18}
  .card > *{position:relative}
  .card .top{display:flex;align-items:center;justify-content:space-between}
  .tag{font-family:'JetBrains Mono',monospace;font-size:.72rem;padding:4px 10px;border-radius:6px;color:var(--c);background:color-mix(in srgb,var(--c) 14%,transparent)}
  .arrow{width:34px;height:34px;border-radius:50%;display:grid;place-items:center;border:1px solid var(--line);transition:.25s}
  .card:hover .arrow{background:var(--c);border-color:var(--c);color:#06101c;transform:rotate(-45deg)}
  .card h3{font-size:1.25rem;font-weight:600}
  .card p{color:var(--muted);font-size:.95rem}
  .path{font-family:'JetBrains Mono',monospace;font-size:.72rem;color:#5d6c8c;word-break:break-all;margin-top:auto;padding-top:8px;border-top:1px dashed var(--line)}

  .scripts{--c:var(--ha);--glow:var(--ha)}
  .templates{--c:var(--acc);--glow:var(--acc)}
  .helpers{--c:var(--ok);--glow:var(--ok)}

  .soon{
    display:flex;align-items:center;justify-content:center;text-align:center;
    border:1px dashed var(--line);border-radius:18px;color:#5d6c8c;padding:24px;min-height:150px;font-size:.9rem
  }

  footer{margin-top:80px;padding-top:28px;border-top:1px solid var(--line);display:flex;flex-wrap:wrap;gap:16px;align-items:center;justify-content:space-between;color:var(--muted);font-size:.88rem}
  footer svg{height:34px;width:auto}
  footer a{color:var(--ha);text-decoration:none}

  .reveal{opacity:0;transform:translateY(16px);animation:in .7s forwards}
  @keyframes in{to{opacity:1;transform:none}}
  @media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}.reveal{opacity:1;transform:none}}
  @media (max-width:560px){.brands svg{height:48px}.sep{display:none}}
</style>
</head>
<body>
<div class="bg"><div class="blob b1"></div><div class="blob b2"></div><div class="blob b3"></div></div>

<div class="wrap">
  <header>
    <div class="brands reveal">
      <!-- Logo BG-Solutions -->
      <svg viewBox="0 0 310 72" role="img" aria-label="BG-Solutions">
        <defs>
          <linearGradient id="g1" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#41bdf5"/><stop offset="1" stop-color="#7c5cff"/>
          </linearGradient>
        </defs>
        <rect x="2" y="4" width="64" height="64" rx="18" fill="url(#g1)"/>
        <path d="M34 16 16 31v20h36V31Z" fill="none" stroke="#fff" stroke-width="3.5" stroke-linejoin="round"/>
        <text x="34" y="47" text-anchor="middle" font-family="Outfit,sans-serif" font-weight="800" font-size="15" fill="#fff">BG</text>
        <text x="80" y="44" font-family="Outfit,sans-serif" font-weight="800" font-size="28" fill="#e8eefc">BG<tspan fill="#41bdf5">-</tspan>Solutions</text>
      </svg>
      <div class="sep"></div>
      <!-- Logo BG-Solutions Tech -->
      <svg viewBox="0 0 320 72" role="img" aria-label="BG-Solutions Tech">
        <defs>
          <linearGradient id="g2" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#3ddc97"/><stop offset="1" stop-color="#41bdf5"/>
          </linearGradient>
        </defs>
        <rect x="2" y="4" width="64" height="64" rx="18" fill="#0e1526" stroke="url(#g2)" stroke-width="3"/>
        <g stroke="url(#g2)" stroke-width="3" stroke-linecap="round" fill="none">
          <path d="M22 26 14 36l8 10M46 26l8 10-8 10M38 22l-8 28"/>
        </g>
        <text x="80" y="38" font-family="Outfit,sans-serif" font-weight="800" font-size="26" fill="#e8eefc">BG-Solutions</text>
        <text x="81" y="58" font-family="JetBrains Mono,monospace" font-weight="500" font-size="13" letter-spacing="5" fill="#3ddc97">TECH</text>
      </svg>
    </div>

    <!-- Illustration maison connectée -->
    <svg class="hero-ha reveal" style="animation-delay:.1s" viewBox="0 0 120 120" aria-hidden="true">
      <defs>
        <linearGradient id="g3" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0" stop-color="#41bdf5"/><stop offset="1" stop-color="#0b7fd1"/>
        </linearGradient>
      </defs>
      <rect width="120" height="120" rx="30" fill="url(#g3)"/>
      <path d="M60 22 24 54h10v40h52V54h10Z" fill="none" stroke="#fff" stroke-width="5" stroke-linejoin="round"/>
      <g stroke="#fff" stroke-width="3.5" stroke-linecap="round">
        <line x1="60" y1="66" x2="60" y2="94"/>
        <line x1="60" y1="78" x2="46" y2="66"/>
        <line x1="60" y1="74" x2="74" y2="62"/>
      </g>
      <circle cx="60" cy="62" r="5" fill="#fff"/>
      <circle cx="44" cy="63" r="4.5" fill="#fff"/>
      <circle cx="76" cy="59" r="4.5" fill="#fff"/>
    </svg>

    <span class="badge reveal" style="animation-delay:.15s"><span class="dot"></span>bg-solutions-tech.github.io</span>
    <h1 class="reveal" style="animation-delay:.2s">Tutos <span>Home Assistant</span></h1>
    <p class="lead reveal" style="animation-delay:.25s">Scripts, templates et helpers prêts à l'emploi pour rendre ta maison plus intelligente. Choisis un tuto et lance-toi.</p>
  </header>

  <!-- SCRIPTS -->
  <section class="reveal" style="animation-delay:.3s">
    <div class="sec-head">
      <div class="sec-ico" style="background:#0b2233;color:var(--ha)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="4 17 10 11 4 5"/><line x1="12" y1="19" x2="20" y2="19"/></svg>
      </div>
      <div><h2>Scripts</h2><p>Automatiser des actions réutilisables</p></div>
      <span class="count">1 tuto</span>
    </div>
    <div class="grid">
      <a class="card scripts" href="scripts/notifications-scripts/Tuto_notifications.html">
        <div class="top"><span class="tag">script</span><span class="arrow">→</span></div>
        <h3>Notifications par niveau</h3>
        <p>Des scripts de notification avec différents niveaux d'importance, à appeler depuis toutes tes automatisations.</p>
        <span class="path">/scripts/notifications-scripts/</span>
      </a>
      <div class="soon">D'autres scripts arrivent bientôt…</div>
    </div>
  </section>

  <!-- TEMPLATES -->
  <section class="reveal" style="animation-delay:.38s">
    <div class="sec-head">
      <div class="sec-ico" style="background:#1c1640;color:var(--acc)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
      </div>
      <div><h2>Templates</h2><p>Capteurs et tableaux de bord sur mesure</p></div>
      <span class="count">1 tuto</span>
    </div>
    <div class="grid">
      <a class="card templates" href="template/Suivi%20voiture%20Home%20Assistant/">
        <div class="top"><span class="tag">template</span><span class="arrow">→</span></div>
        <h3>Suivi voiture</h3>
        <p>Suis ta voiture dans Home Assistant : position, état et infos utiles réunis dans un seul tableau de bord.</p>
        <span class="path">/template/Suivi voiture Home Assistant/</span>
      </a>
      <div class="soon">D'autres templates arrivent bientôt…</div>
    </div>
  </section>

  <!-- HELPERS -->
  <section class="reveal" style="animation-delay:.46s">
    <div class="sec-head">
      <div class="sec-ico" style="background:#0d2a22;color:var(--ok)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s-8-4.5-8-11.8A8 8 0 0 1 12 2a8 8 0 0 1 8 8.2c0 7.3-8 11.8-8 11.8z"/><circle cx="12" cy="10" r="3"/></svg>
      </div>
      <div><h2>Helpers</h2><p>Entrées et capteurs d'aide</p></div>
      <span class="count">1 tuto</span>
    </div>
    <div class="grid">
      <a class="card helpers" href="Helpers/Tuto%20capteur%20de%20zone.html">
        <div class="top"><span class="tag">helper</span><span class="arrow">→</span></div>
        <h3>Capteur de zone</h3>
        <p>Crée un capteur de zone pour savoir où se trouve chaque membre de la maison et déclencher tes automatisations.</p>
        <span class="path">/Helpers/Tuto capteur de zone</span>
      </a>
      <div class="soon">D'autres helpers arrivent bientôt…</div>
    </div>
  </section>

  <footer>
    <svg viewBox="0 0 310 72" aria-label="BG-Solutions">
      <rect x="2" y="4" width="64" height="64" rx="18" fill="url(#g1)"/>
      <path d="M34 16 16 31v20h36V31Z" fill="none" stroke="#fff" stroke-width="3.5" stroke-linejoin="round"/>
      <text x="34" y="47" text-anchor="middle" font-family="Outfit,sans-serif" font-weight="800" font-size="15" fill="#fff">BG</text>
      <text x="80" y="44" font-family="Outfit,sans-serif" font-weight="800" font-size="28" fill="#e8eefc">BG<tspan fill="#41bdf5">-</tspan>Solutions</text>
    </svg>
    <span>© <span id="y"></span> BG-Solutions Tech · Tutos Home Assistant</span>
    <a href="https://github.com/bg-solutions-tech/Home-Assistant">Voir sur GitHub ↗</a>
  </footer>
</div>

<script>
  document.getElementById('y').textContent = new Date().getFullYear();
  document.querySelectorAll('.card').forEach(c => {
    c.addEventListener('pointermove', e => {
      const r = c.getBoundingClientRect();
      c.style.setProperty('--mx', (e.clientX - r.left) + 'px');
      c.style.setProperty('--my', (e.clientY - r.top) + 'px');
    });
  });
</script>
</body>
</html>
