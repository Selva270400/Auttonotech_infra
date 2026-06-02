<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Auttonotech Infrastructure Division — Building Tomorrow's Infrastructure</title>
<meta name="description" content="Auttonotech Infrastructure Division. EPC contracting, civil construction, renewable energy, industrial and government infrastructure across India." />
  <link rel="icon" type="image/x-icon" href="assets/favicon.ico">
  <link rel="icon" type="image/png" sizes="32x32" href="assets/favicon-32.png">
  <link rel="apple-touch-icon" href="assets/favicon-180.png">
  <meta property="og:type" content="website">
  <meta property="og:title" content="Auttonotech Infrastructure Division">
  <meta property="og:description" content="EPC contracting, civil construction, renewable energy, industrial and government infrastructure across India.">
  <meta property="og:image" content="assets/og-image.png">
  <meta property="og:url" content="https://auttonotech.com/">
  <meta name="twitter:card" content="summary_large_image">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Saira+Condensed:wght@500;600;700;800&family=Saira:wght@400;500;600;700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#0c0e12;
    --ink-2:#13161d;
    --surface:#1a1e26;
    --surface-2:#21262f;
    --line:rgba(255,255,255,0.09);
    --line-strong:rgba(255,255,255,0.16);
    --steel:#8b939e;
    --steel-light:#c3c9d1;
    --white:#f3f5f8;
    --concrete:#e8e5de;
    --concrete-2:#dcd8cf;
    --concrete-ink:#16181d;
    --amber:#27aae1;
    --amber-2:#54c2ec;
    --amber-soft:rgba(39,170,225,0.12);
    --grid:rgba(255,255,255,0.035);
    --maxw:1280px;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    background:var(--ink);
    color:var(--white);
    font-family:'IBM Plex Sans',sans-serif;
    font-size:17px;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }
  ::selection{background:var(--amber);color:#0c0e12}
  a{color:inherit;text-decoration:none}
  img{max-width:100%;display:block}

  .wrap{max-width:var(--maxw);margin:0 auto;padding:0 32px}
  .mono{font-family:'IBM Plex Mono',monospace;letter-spacing:.05em}
  .label{
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;letter-spacing:.22em;text-transform:uppercase;
    color:var(--amber);font-weight:500;
  }
  .label .dim{color:var(--steel)}
  h1,h2,h3{font-family:'Saira Condensed',sans-serif;line-height:.96;letter-spacing:-.01em;text-transform:uppercase;font-weight:700}
  .eyebrow{display:flex;align-items:center;gap:14px;margin-bottom:22px}
  .eyebrow::before{content:"";width:34px;height:2px;background:var(--amber)}

  /* ====== HEADER ====== */
  header{
    position:fixed;top:0;left:0;right:0;z-index:100;
    transition:background .35s ease, border-color .35s ease, backdrop-filter .35s ease;
    border-bottom:1px solid transparent;
  }
  header.solid{
    background:rgba(12,14,18,.82);
    backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line);
  }
  .nav{display:flex;align-items:center;justify-content:space-between;height:74px}
  .brand{display:flex;align-items:center;gap:13px;font-family:'Saira',sans-serif;font-weight:700}
  .brand{gap:15px}
  .brand .logo-img{height:38px;width:auto;display:block}
  .brand .sub-div{font-family:'IBM Plex Mono',monospace;font-size:9.5px;letter-spacing:.2em;color:var(--steel-light);text-transform:uppercase;line-height:1.35;padding-left:14px;border-left:1px solid var(--line-strong)}
  nav ul{display:flex;align-items:center;gap:30px;list-style:none}
  nav ul a{
    font-family:'Saira',sans-serif;font-weight:500;font-size:14px;
    letter-spacing:.04em;color:var(--steel-light);text-transform:uppercase;
    position:relative;padding:6px 0;transition:color .2s;
  }
  nav ul a::after{content:"";position:absolute;left:0;bottom:0;height:2px;width:0;background:var(--amber);transition:width .25s}
  nav ul a:hover{color:var(--white)}
  nav ul a:hover::after{width:100%}
  .btn{
    font-family:'Saira',sans-serif;font-weight:600;font-size:14px;letter-spacing:.05em;text-transform:uppercase;
    background:var(--amber);color:#0c0e12;padding:13px 22px;display:inline-flex;align-items:center;gap:9px;
    border:none;cursor:pointer;transition:transform .2s, background .2s;clip-path:polygon(0 0,100% 0,100% 100%,9px 100%);
  }
  .btn:hover{background:var(--amber-2);transform:translateY(-2px)}
  .btn.ghost{background:transparent;color:var(--white);border:1px solid var(--line-strong);clip-path:none}
  .btn.ghost:hover{border-color:var(--amber);color:var(--amber);background:transparent}
  .nav-cta{display:flex;align-items:center;gap:18px}
  .burger{display:none;flex-direction:column;gap:5px;background:none;border:none;cursor:pointer;padding:8px}
  .burger span{width:24px;height:2px;background:var(--white);transition:.3s}

  /* ====== HERO ====== */
  .hero{position:relative;min-height:100vh;display:flex;align-items:flex-end;padding:120px 0 0;overflow:hidden}
  .hero-bg{position:absolute;inset:0;z-index:0}
  .hero-bg::before{
    content:"";position:absolute;inset:0;
    background-image:linear-gradient(var(--grid) 1px,transparent 1px),linear-gradient(90deg,var(--grid) 1px,transparent 1px);
    background-size:54px 54px;mask-image:radial-gradient(circle at 70% 30%,#000 0%,transparent 78%);
  }
  .hero-bg::after{
    content:"";position:absolute;inset:0;
    background:radial-gradient(ellipse 80% 60% at 78% 18%,rgba(39,170,225,.18),transparent 60%),
               linear-gradient(180deg,transparent 40%,var(--ink) 96%);
  }
  #truss{position:absolute;inset:0;width:100%;height:100%;z-index:1;opacity:.5}
  .hero-inner{position:relative;z-index:3;width:100%;padding-bottom:60px}
  .hero-meta{display:flex;gap:28px;flex-wrap:wrap;margin-bottom:30px}
  .hero-meta div{font-family:'IBM Plex Mono',monospace;font-size:12px;letter-spacing:.12em;color:var(--steel)}
  .hero-meta b{color:var(--amber)}
  h1.hero-title{
    font-size:clamp(52px,9.4vw,148px);
    color:var(--white);max-width:14ch;margin-bottom:30px;
  }
  h1.hero-title .o{color:var(--amber)}
  h1.hero-title .ln{display:block;overflow:hidden}
  h1.hero-title .ln span{display:block;transform:translateY(110%);animation:rise .9s cubic-bezier(.16,1,.3,1) forwards}
  h1.hero-title .ln:nth-child(2) span{animation-delay:.12s}
  h1.hero-title .ln:nth-child(3) span{animation-delay:.24s}
  @keyframes rise{to{transform:translateY(0)}}
  .hero-sub{max-width:560px;color:var(--steel-light);font-size:18px;margin-bottom:36px;opacity:0;animation:fade .8s ease .5s forwards}
  .hero-actions{display:flex;gap:16px;flex-wrap:wrap;opacity:0;animation:fade .8s ease .65s forwards}
  @keyframes fade{to{opacity:1}}

  /* stat ticker */
  .stat-strip{
    position:relative;z-index:3;border-top:1px solid var(--line);
    display:grid;grid-template-columns:repeat(4,1fr);
  }
  .stat-strip .s{padding:26px 32px;border-right:1px solid var(--line)}
  .stat-strip .s:last-child{border-right:none}
  .stat-strip .num{font-family:'Saira Condensed',sans-serif;font-weight:700;font-size:46px;line-height:1;color:var(--white)}
  .stat-strip .num .u{color:var(--amber);font-size:30px}
  .stat-strip .cap{font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:.16em;text-transform:uppercase;color:var(--steel);margin-top:8px}

  /* ====== SECTIONS ====== */
  section{position:relative}
  .sec-head{display:flex;justify-content:space-between;align-items:flex-end;gap:30px;margin-bottom:54px;flex-wrap:wrap}
  .sec-head h2{font-size:clamp(34px,5vw,64px);color:var(--white);max-width:16ch}
  .sec-head .idx{font-family:'IBM Plex Mono',monospace;font-size:13px;color:var(--steel);letter-spacing:.1em;white-space:nowrap}
  .pad{padding:120px 0}

  /* marquee */
  .marquee{border-top:1px solid var(--line);border-bottom:1px solid var(--line);overflow:hidden;background:var(--ink-2);padding:18px 0}
  .marquee-track{display:flex;gap:48px;white-space:nowrap;animation:scroll 32s linear infinite;width:max-content}
  .marquee-track span{font-family:'Saira Condensed',sans-serif;font-weight:700;font-size:22px;text-transform:uppercase;letter-spacing:.04em;color:var(--steel);display:flex;align-items:center;gap:48px}
  .marquee-track span::after{content:"";width:7px;height:7px;background:var(--amber);transform:rotate(45deg);display:inline-block}
  @keyframes scroll{to{transform:translateX(-50%)}}

  /* sectors grid */
  .sectors{background:var(--ink-2)}
  .grid-sec{display:grid;grid-template-columns:repeat(3,1fr);border-top:1px solid var(--line);border-left:1px solid var(--line)}
  .scard{position:relative;padding:42px 34px 38px;border-right:1px solid var(--line);border-bottom:1px solid var(--line);overflow:hidden;transition:background .3s}
  .scard::before{content:"";position:absolute;left:0;top:0;height:3px;width:0;background:var(--amber);transition:width .4s}
  .scard:hover{background:var(--surface)}
  .scard:hover::before{width:100%}
  .scard .n{font-family:'IBM Plex Mono',monospace;font-size:12px;color:var(--amber);letter-spacing:.1em}
  .scard h3{font-size:27px;color:var(--white);margin:18px 0 14px}
  .scard ul{list-style:none}
  .scard ul li{font-size:14.5px;color:var(--steel-light);padding:5px 0 5px 18px;position:relative}
  .scard ul li::before{content:"";position:absolute;left:0;top:13px;width:6px;height:1px;background:var(--amber)}
  .scard .ico{position:absolute;right:30px;top:38px;color:var(--line-strong);transition:color .3s}
  .scard:hover .ico{color:var(--amber)}

  /* services list */
  .services{background:var(--ink)}
  .srow{
    display:grid;grid-template-columns:90px 1fr auto;align-items:center;gap:30px;
    padding:30px 0;border-bottom:1px solid var(--line);cursor:default;transition:padding-left .3s,background .3s;
  }
  .srow:first-of-type{border-top:1px solid var(--line)}
  .srow:hover{padding-left:18px;background:linear-gradient(90deg,var(--amber-soft),transparent)}
  .srow .sn{font-family:'IBM Plex Mono',monospace;font-size:15px;color:var(--steel)}
  .srow:hover .sn{color:var(--amber)}
  .srow h3{font-size:clamp(24px,3vw,38px);color:var(--white)}
  .srow .sd{color:var(--steel);font-size:14.5px;max-width:42ch;text-align:right}
  @media(max-width:760px){.srow{grid-template-columns:60px 1fr}.srow .sd{display:none}}

  /* why - feature cards */
  .why{background:var(--concrete);color:var(--concrete-ink)}
  .why .label{color:#0c6f96}
  .why .eyebrow::before{background:#0c6f96}
  .why .sec-head h2{color:var(--concrete-ink)}
  .why .sec-head .idx{color:#6c6960}
  .whygrid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:rgba(0,0,0,.12)}
  .wcard{background:var(--concrete);padding:38px 30px;transition:transform .3s,background .3s}
  .wcard:hover{background:var(--concrete-2)}
  .wcard .wnum{font-family:'Saira Condensed',sans-serif;font-weight:800;font-size:42px;color:#0c6f96;line-height:1}
  .wcard h3{font-size:23px;margin:14px 0 10px;color:#16181d}
  .wcard p{font-size:15px;color:#4f4d47;line-height:1.55}

  /* pipeline / projects */
  .pipeline{background:var(--ink-2)}
  .pipe-grid{display:grid;grid-template-columns:1.1fr 1fr;gap:60px;align-items:start}
  .pipe-note{border-left:2px solid var(--amber);padding:4px 0 4px 22px;margin-bottom:34px;color:var(--steel-light);font-size:15.5px}
  .phase{border:1px solid var(--line);padding:26px 28px;margin-bottom:16px;position:relative;transition:border-color .3s,background .3s}
  .phase:hover{border-color:var(--line-strong);background:var(--surface)}
  .phase .pt{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px}
  .phase h3{font-size:24px;color:var(--white)}
  .phase .tag{font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:.12em;text-transform:uppercase;padding:4px 10px;border:1px solid var(--line-strong);color:var(--amber)}
  .phase p{font-size:14.5px;color:var(--steel)}
  .regions{border:1px solid var(--line);padding:34px 30px;background:var(--surface)}
  .regions h3{font-size:22px;margin-bottom:24px;color:var(--white);display:flex;align-items:center;gap:12px}
  .regions h3 .dot{width:9px;height:9px;background:var(--amber);border-radius:50%;box-shadow:0 0 0 4px var(--amber-soft)}
  .rstate{margin-bottom:22px}
  .rstate b{font-family:'Saira',sans-serif;font-size:15px;letter-spacing:.06em;text-transform:uppercase;color:var(--steel-light);display:block;margin-bottom:10px}
  .chips{display:flex;flex-wrap:wrap;gap:8px}
  .chip{font-family:'IBM Plex Mono',monospace;font-size:12px;padding:7px 13px;border:1px solid var(--line);color:var(--steel-light);transition:.25s}
  .chip:hover{border-color:var(--amber);color:var(--amber)}

  /* leadership */
  .lead{background:var(--ink)}
  .lead-card{
    display:grid;grid-template-columns:auto 1fr;gap:44px;align-items:center;
    border:1px solid var(--line);padding:50px;background:linear-gradient(135deg,var(--surface),var(--ink-2));position:relative;overflow:hidden;
  }
  .lead-card::after{content:"";position:absolute;right:-60px;top:-60px;width:240px;height:240px;border:1px solid var(--line);transform:rotate(45deg)}
  .lead-photo{
    width:170px;height:170px;flex:none;border:2px solid var(--amber);position:relative;
    display:grid;place-items:center;background:var(--ink-2);
  }
  .lead-photo .initials{font-family:'Saira Condensed',sans-serif;font-weight:800;font-size:60px;color:var(--amber);letter-spacing:.02em}
  .lead-photo .corner{position:absolute;width:14px;height:14px;border:2px solid var(--white)}
  .lead-photo .c1{top:-2px;left:-2px;border-right:none;border-bottom:none}
  .lead-photo .c2{bottom:-2px;right:-2px;border-left:none;border-top:none}
  .lead-info .role{color:var(--amber);font-family:'IBM Plex Mono',monospace;font-size:12px;letter-spacing:.16em;text-transform:uppercase;margin-bottom:10px}
  .lead-info h3{font-size:44px;color:var(--white);margin-bottom:14px}
  .lead-info p{color:var(--steel-light);max-width:60ch;font-size:15.5px;margin-bottom:20px}
  .resp{display:flex;flex-wrap:wrap;gap:8px}
  .resp span{font-family:'IBM Plex Mono',monospace;font-size:11.5px;padding:6px 12px;border:1px solid var(--line);color:var(--steel)}

  /* CTA band */
  .cta-band{background:var(--amber);color:#0c0e12;position:relative;overflow:hidden}
  .cta-band::before{content:"";position:absolute;inset:0;background-image:linear-gradient(rgba(0,0,0,.05) 1px,transparent 1px),linear-gradient(90deg,rgba(0,0,0,.05) 1px,transparent 1px);background-size:40px 40px}
  .cta-inner{position:relative;padding:84px 0;display:flex;justify-content:space-between;align-items:center;gap:40px;flex-wrap:wrap}
  .cta-inner h2{font-size:clamp(34px,5vw,62px);color:#0c0e12;max-width:18ch}
  .cta-inner .btn{background:#0c0e12;color:var(--amber)}
  .cta-inner .btn:hover{background:#1a1e26}

  /* contact */
  .contact{background:var(--ink-2)}
  .cgrid{display:grid;grid-template-columns:1fr 1fr;gap:64px}
  .cinfo .blk{padding:24px 0;border-bottom:1px solid var(--line)}
  .cinfo .blk:first-child{border-top:1px solid var(--line)}
  .cinfo .blk .k{font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:.16em;text-transform:uppercase;color:var(--amber);margin-bottom:8px}
  .cinfo .blk .v{font-size:16px;color:var(--steel-light);line-height:1.5}
  form .fr{margin-bottom:18px}
  form label{display:block;font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:var(--steel);margin-bottom:8px}
  form input,form textarea,form select{
    width:100%;background:var(--surface);border:1px solid var(--line);color:var(--white);
    padding:14px 16px;font-family:'IBM Plex Sans',sans-serif;font-size:15px;transition:border-color .25s;
  }
  form input:focus,form textarea:focus,form select:focus{outline:none;border-color:var(--amber)}
  form .row2{display:grid;grid-template-columns:1fr 1fr;gap:16px}
  form .btn{width:100%;justify-content:center;margin-top:8px;clip-path:none}
  .form-note{font-size:12.5px;color:var(--steel);margin-top:14px;text-align:center}

  /* footer */
  footer{background:var(--ink);border-top:1px solid var(--line);padding:64px 0 30px}
  .fgrid{display:grid;grid-template-columns:2fr 1fr 1fr;gap:50px;margin-bottom:50px}
  .fbrand p{color:var(--steel);font-size:14px;max-width:40ch;margin-top:18px;line-height:1.6}
  .parent-tag{display:inline-block;margin-top:18px;font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:.1em;color:var(--steel-light);border:1px solid var(--line);padding:8px 12px}
  .fcol h4{font-family:'Saira',sans-serif;font-size:13px;letter-spacing:.1em;text-transform:uppercase;color:var(--white);margin-bottom:18px}
  .fcol a{display:block;color:var(--steel);font-size:14px;padding:6px 0;transition:color .2s}
  .fcol a:hover{color:var(--amber)}
  .fbottom{border-top:1px solid var(--line);padding-top:26px;display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap;align-items:center}
  .fbottom p{font-family:'IBM Plex Mono',monospace;font-size:11.5px;color:var(--steel);letter-spacing:.06em}
  .fbottom .cin{color:var(--steel-light)}

  /* reveal */
  .reveal{opacity:0;transform:translateY(28px);transition:opacity .8s cubic-bezier(.16,1,.3,1),transform .8s cubic-bezier(.16,1,.3,1)}
  .reveal.in{opacity:1;transform:none}

  /* responsive */
  @media(max-width:980px){
    .grid-sec{grid-template-columns:repeat(2,1fr)}
    .whygrid{grid-template-columns:repeat(2,1fr)}
    .pipe-grid{grid-template-columns:1fr;gap:40px}
    .cgrid{grid-template-columns:1fr;gap:44px}
    .fgrid{grid-template-columns:1fr 1fr;gap:36px}
    .lead-card{grid-template-columns:1fr;gap:30px;padding:36px}
  }
  @media(max-width:760px){
    .wrap{padding:0 22px}
    .brand .sub-div{display:none}
    .brand .logo-img{height:32px}
    nav ul{display:none}
    .nav-cta .btn:not(.menu-only){display:none}
    .burger{display:flex}
    .stat-strip{grid-template-columns:repeat(2,1fr)}
    .stat-strip .s:nth-child(2){border-right:none}
    .stat-strip .s:nth-child(1),.stat-strip .s:nth-child(2){border-bottom:1px solid var(--line)}
    .grid-sec{grid-template-columns:1fr}
    .whygrid{grid-template-columns:1fr}
    .pad{padding:80px 0}
    .lead-info h3{font-size:34px}
    .fgrid{grid-template-columns:1fr}
    .mobile-menu.open{display:flex}
  }
  .mobile-menu{display:none;position:fixed;inset:0;z-index:99;background:var(--ink);flex-direction:column;justify-content:center;padding:40px;gap:8px}
  .mobile-menu a{font-family:'Saira Condensed',sans-serif;font-weight:700;font-size:38px;text-transform:uppercase;color:var(--white);padding:8px 0;border-bottom:1px solid var(--line)}
  .mobile-menu a:hover{color:var(--amber)}
  .mclose{position:absolute;top:26px;right:26px;background:none;border:none;color:var(--white);font-size:34px;cursor:pointer;font-family:'Saira',sans-serif}
</style>
</head>
<body>

<!-- HEADER -->
<header id="hdr">
  <div class="wrap nav">
    <a class="brand" href="#top">
      <img class="logo-img" src="assets/logo-white.png" alt="AUTTONO TECH — In Pursuit of Engineering Excellence" />
          <span class="sub-div">Infrastructure<br>Division</span>
    </a>
    <nav>
      <ul>
        <li><a href="#sectors">Sectors</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#why">Why Us</a></li>
        <li><a href="#pipeline">Projects</a></li>
        <li><a href="#leadership">Leadership</a></li>
      </ul>
    </nav>
    <div class="nav-cta">
      <a href="#contact" class="btn">Start a Project</a>
      <button class="burger" id="burger" aria-label="Menu"><span></span><span></span><span></span></button>
    </div>
  </div>
</header>

<div class="mobile-menu" id="mobileMenu">
  <button class="mclose" id="mclose">&times;</button>
  <a href="#sectors">Sectors</a>
  <a href="#services">Services</a>
  <a href="#why">Why Us</a>
  <a href="#pipeline">Projects</a>
  <a href="#leadership">Leadership</a>
  <a href="#contact">Contact</a>
</div>

<!-- HERO -->
<section class="hero" id="top">
  <div class="hero-bg"></div>
  <canvas id="truss"></canvas>
  <div class="hero-inner">
    <div class="wrap">
      <div class="hero-meta">
        <div>EST. <b>2025</b> — BANGALORE</div>
        <div>INFRA DIVISION <b>MAY 2026</b></div>
        <div>EPC · CIVIL · ENERGY</div>
      </div>
      <h1 class="hero-title">
        <span class="ln"><span>Building</span></span>
        <span class="ln"><span>Tomorrow's</span></span>
        <span class="ln"><span><span class="o">Infrastructure.</span></span></span>
      </h1>
      <p class="hero-sub">The Infrastructure Division of Auttonotech Solutions Pvt Ltd delivers EPC, civil construction, renewable energy, industrial and government projects across India with engineering precision, safety, and execution discipline.</p>
      <div class="hero-actions">
        <a href="#contact" class="btn">Discuss Your Project</a>
        <a href="#sectors" class="btn ghost">View Capabilities</a>
      </div>
    </div>
  </div>
  <div class="wrap" style="position:relative;z-index:3;">
    <div class="stat-strip">
      <div class="s"><div class="num" data-count="8">0</div><div class="cap">Core Sectors</div></div>
      <div class="s"><div class="num" data-count="8">0</div><div class="cap">Service Lines</div></div>
      <div class="s"><div class="num" data-count="2">0</div><div class="cap">States Focused</div></div>
      <div class="s"><div class="num"><span class="u">∞</span></div><div class="cap">Zero-Compromise Safety</div></div>
    </div>
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee">
  <div class="marquee-track">
    <span>EPC Contracting</span><span>Civil Construction</span><span>Solar Power Plants</span><span>Substation Works</span><span>Smart City Projects</span><span>Industrial Plants</span><span>HT / LT Electrical</span><span>Water &amp; Drainage</span>
    <span>EPC Contracting</span><span>Civil Construction</span><span>Solar Power Plants</span><span>Substation Works</span><span>Smart City Projects</span><span>Industrial Plants</span><span>HT / LT Electrical</span><span>Water &amp; Drainage</span>
  </div>
</div>

<!-- SECTORS -->
<section class="sectors pad" id="sectors">
  <div class="wrap">
    <div class="sec-head reveal">
      <div>
        <div class="eyebrow"><span class="label">01 — Core Business Areas</span></div>
        <h2>Six Sectors.<br>One Engineering Standard.</h2>
      </div>
      <div class="idx">// CAPABILITY&nbsp;MATRIX</div>
    </div>

    <div class="grid-sec reveal">
      <div class="scard">
        <div class="ico" aria-hidden="true"><svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M3 21h18M5 21V8l7-4 7 4v13M9 21v-6h6v6"/></svg></div>
        <div class="n">/01</div><h3>Civil Construction</h3>
        <ul><li>Commercial &amp; institutional buildings</li><li>Industrial buildings &amp; warehouses</li><li>Manufacturing facilities</li></ul>
      </div>
      <div class="scard">
        <div class="ico" aria-hidden="true"><svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><circle cx="12" cy="12" r="4"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M5 5l2 2M17 17l2 2M19 5l-2 2M7 17l-2 2"/></svg></div>
        <div class="n">/02</div><h3>Renewable Energy</h3>
        <ul><li>Ground-mounted solar plants</li><li>Rooftop solar installations</li><li>Transmission &amp; substation works</li></ul>
      </div>
      <div class="scard">
        <div class="ico" aria-hidden="true"><svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M3 9l9-6 9 6v11H3z"/><path d="M9 20v-6h6v6"/><path d="M12 3v4"/></svg></div>
        <div class="n">/03</div><h3>Government Infrastructure</h3>
        <ul><li>Smart city &amp; rural projects</li><li>Water supply &amp; drainage systems</li><li>Public utility infrastructure</li></ul>
      </div>
      <div class="scard">
        <div class="ico" aria-hidden="true"><svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M13 2L4 14h7l-1 8 9-12h-7z"/></svg></div>
        <div class="n">/04</div><h3>Electrical Infrastructure</h3>
        <ul><li>HT / LT electrical works</li><li>Substations &amp; power distribution</li><li>Industrial electrical installations</li></ul>
      </div>
      <div class="scard">
        <div class="ico" aria-hidden="true"><svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M2 20h20M4 20V9l5-3v14M14 20V4l6 3v13M7 12v0M7 15v0"/></svg></div>
        <div class="n">/05</div><h3>Industrial Projects</h3>
        <ul><li>Factory infrastructure</li><li>Process &amp; utility facilities</li><li>Plant development</li></ul>
      </div>
      <div class="scard">
        <div class="ico" aria-hidden="true"><svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M9 11l3 3 8-8M4 4h7M4 9h5M4 14h5M4 19h9"/></svg></div>
        <div class="n">/06</div><h3>Project Management</h3>
        <ul><li>EPC &amp; construction management</li><li>QA/QC &amp; cost control</li><li>Procurement &amp; site supervision</li></ul>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="services pad" id="services">
  <div class="wrap">
    <div class="sec-head reveal">
      <div>
        <div class="eyebrow"><span class="label">02 — Service Lines</span></div>
        <h2>End-to-End Delivery,<br>From Tender to Handover.</h2>
      </div>
      <div class="idx">// 08&nbsp;CAPABILITIES</div>
    </div>

    <div class="reveal">
      <div class="srow"><div class="sn">01</div><h3>EPC Contracting</h3><div class="sd">Engineering, procurement and construction under single-point responsibility.</div></div>
      <div class="srow"><div class="sn">02</div><h3>Civil Construction</h3><div class="sd">Commercial, industrial and institutional structures built to standard.</div></div>
      <div class="srow"><div class="sn">03</div><h3>Renewable Energy</h3><div class="sd">Utility-scale and rooftop solar, transmission and substation works.</div></div>
      <div class="srow"><div class="sn">04</div><h3>Industrial Infrastructure</h3><div class="sd">Factories, process facilities, plant utilities and systems.</div></div>
      <div class="srow"><div class="sn">05</div><h3>Government Projects</h3><div class="sd">Smart city, rural, water, drainage and public utility works.</div></div>
      <div class="srow"><div class="sn">06</div><h3>Project Management Consultancy</h3><div class="sd">Programme controls, scheduling and execution oversight.</div></div>
      <div class="srow"><div class="sn">07</div><h3>QA / QC Services</h3><div class="sd">Quality assurance and control across the project lifecycle.</div></div>
      <div class="srow"><div class="sn">08</div><h3>Procurement &amp; Supply Chain</h3><div class="sd">Vendor development, sourcing and material management.</div></div>
    </div>
  </div>
</section>

<!-- WHY -->
<section class="why pad" id="why">
  <div class="wrap">
    <div class="sec-head reveal">
      <div>
        <div class="eyebrow"><span class="label">03 — Why Auttonotech</span></div>
        <h2>Built On Capability,<br>Discipline &amp; Trust.</h2>
      </div>
      <div class="idx">// THE&nbsp;DIFFERENCE</div>
    </div>

    <div class="whygrid reveal">
      <div class="wcard"><div class="wnum">01</div><h3>Experienced Leadership</h3><p>A leadership team with depth in engineering, operations, project management and field execution.</p></div>
      <div class="wcard"><div class="wnum">02</div><h3>Multi-Domain Capability</h3><p>Technology, operations, project controls and engineering expertise combined under one roof.</p></div>
      <div class="wcard"><div class="wnum">03</div><h3>Strong Vendor Network</h3><p>Access to contractors, suppliers, consultants and specialised technical resources.</p></div>
      <div class="wcard"><div class="wnum">04</div><h3>Quality Focus</h3><p>Commitment to industry standards and rigorous quality assurance processes throughout.</p></div>
      <div class="wcard"><div class="wnum">05</div><h3>Safety First</h3><p>Strict adherence to workplace safety standards and full regulatory compliance.</p></div>
      <div class="wcard"><div class="wnum">06</div><h3>Backed By A Parent</h3><p>The strength and continuity of Auttonotech Solutions Pvt Ltd behind every engagement.</p></div>
    </div>
  </div>
</section>

<!-- PIPELINE / PROJECTS -->
<section class="pipeline pad" id="pipeline">
  <div class="wrap">
    <div class="sec-head reveal">
      <div>
        <div class="eyebrow"><span class="label">04 — Projects &amp; Pipeline</span></div>
        <h2>Where We're<br>Building Next.</h2>
      </div>
      <div class="idx">// FY&nbsp;2026 ONWARD</div>
    </div>

    <div class="pipe-grid reveal">
      <div>
        <div class="pipe-note">The Infrastructure Division was established by Board Resolution in May 2026. The pipeline below reflects our active focus and the project types we are mobilising for. Project specifics are shared with prospective clients on request.</div>
        <div class="phase">
          <div class="pt"><h3>Civil &amp; Industrial Build</h3><span class="tag">Mobilising</span></div>
          <p>Commercial, institutional and industrial structures across the Tamil Nadu and Karnataka focus belts.</p>
        </div>
        <div class="phase">
          <div class="pt"><h3>Renewable Energy</h3><span class="tag">Pipeline</span></div>
          <p>Ground-mounted and rooftop solar with associated substation and transmission scope.</p>
        </div>
        <div class="phase">
          <div class="pt"><h3>Government &amp; Utility</h3><span class="tag">Tendering</span></div>
          <p>Water supply, drainage and public utility works through competitive government tenders.</p>
        </div>
      </div>

      <div class="regions">
        <h3><span class="dot"></span>Current Focus Regions</h3>
        <div class="rstate">
          <b>Tamil Nadu</b>
          <div class="chips">
            <span class="chip">Nagapattinam</span><span class="chip">Karaikal</span><span class="chip">Chennai</span>
            <span class="chip">Trichy</span><span class="chip">Salem</span><span class="chip">Coimbatore</span>
          </div>
        </div>
        <div class="rstate">
          <b>Karnataka</b>
          <div class="chips">
            <span class="chip">Bangalore</span><span class="chip">Hosur Industrial Belt</span>
          </div>
        </div>
        <div class="rstate" style="margin-bottom:0;">
          <b>Expansion Outlook</b>
          <p style="color:var(--steel);font-size:14px;">National scaling across infrastructure, renewable, industrial and government sectors.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- LEADERSHIP -->
<section class="lead pad" id="leadership">
  <div class="wrap">
    <div class="sec-head reveal">
      <div>
        <div class="eyebrow"><span class="label">05 — Leadership</span></div>
        <h2>The People<br>Behind Execution.</h2>
      </div>
      <div class="idx">// BOARD&nbsp;APPOINTED</div>
    </div>

    <div class="lead-card reveal">
      <div class="lead-photo">
        <span class="corner c1"></span><span class="corner c2"></span>
        <span class="initials">BS</span>
      </div>
      <div class="lead-info">
        <div class="role">Vice President — Infrastructure Projects</div>
        <h3>Bharani Shankar M</h3>
        <p>Appointed directly by Board Resolution dated 28 May 2026, Bharani leads the Infrastructure Division across project development, EPC delivery and execution. He owns the division's project strategy, partnerships and on-site delivery discipline.</p>
        <div class="resp">
          <span>Infrastructure Development</span><span>EPC Management</span><span>Government Tenders</span>
          <span>Renewable Energy</span><span>Industrial Construction</span><span>Vendor Development</span>
          <span>Strategic Partnerships</span><span>Site Execution</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CTA BAND -->
<section class="cta-band">
  <div class="wrap cta-inner">
    <h2>Have a project? Let's engineer it.</h2>
    <a href="#contact" class="btn">Request a Consultation</a>
  </div>
</section>

<!-- CONTACT -->
<section class="contact pad" id="contact">
  <div class="wrap">
    <div class="sec-head reveal">
      <div>
        <div class="eyebrow"><span class="label">06 — Contact</span></div>
        <h2>Start The<br>Conversation.</h2>
      </div>
      <div class="idx">// HSR&nbsp;LAYOUT, BLR</div>
    </div>

    <div class="cgrid reveal">
      <div class="cinfo">
        <div class="blk"><div class="k">Registered Office</div><div class="v">#677, 140A, 27th Main, 13th Cross,<br>Sector 1, HSR Layout, Bangalore — 560102, India</div></div>
        <div class="blk"><div class="k">Corporate Identity Number</div><div class="v">U63110KA2025PTC197715</div></div>
        <div class="blk"><div class="k">Parent Company</div><div class="v">Auttonotech Solutions Pvt Ltd</div></div>
        <div class="blk"><div class="k">Project Enquiries</div><div class="v">Civil · EPC · Renewable · Industrial · Government</div></div>
        <div class="blk"><div class="k">Focus States</div><div class="v">Tamil Nadu &amp; Karnataka — expanding nationally</div></div>
      </div>

      <div>
        <form id="enquiry" onsubmit="return false;">
          <div class="row2">
            <div class="fr"><label for="name">Name</label><input id="name" type="text" placeholder="Your name" required></div>
            <div class="fr"><label for="org">Organisation</label><input id="org" type="text" placeholder="Company"></div>
          </div>
          <div class="row2">
            <div class="fr"><label for="email">Email</label><input id="email" type="email" placeholder="you@company.com" required></div>
            <div class="fr"><label for="phone">Phone</label><input id="phone" type="tel" placeholder="+91"></div>
          </div>
          <div class="fr">
            <label for="sector">Project Sector</label>
            <select id="sector">
              <option>EPC Contracting</option><option>Civil Construction</option><option>Renewable Energy</option>
              <option>Industrial Infrastructure</option><option>Government Projects</option><option>Project Management Consultancy</option>
            </select>
          </div>
          <div class="fr"><label for="msg">Project Details</label><textarea id="msg" rows="4" placeholder="Tell us about your project, location and timeline."></textarea></div>
          <button class="btn" id="submitBtn" type="button">Submit Enquiry &nbsp;→</button>
          <div class="form-note" id="formNote">Your enquiry routes to the Infrastructure Division team.</div>
        </form>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="wrap">
    <div class="fgrid">
      <div class="fbrand">
        <a class="brand" href="#top">
          <img class="logo-img" src="assets/logo-white.png" alt="AUTTONO TECH — In Pursuit of Engineering Excellence" />
          <span class="sub-div">Infrastructure<br>Division</span>
        </a>
        <p>In pursuit of engineering excellence across EPC, civil, renewable energy, industrial and government infrastructure in India.</p>
        <span class="parent-tag">A division of Auttonotech Solutions Pvt Ltd</span>
      </div>
      <div class="fcol">
        <h4>Sectors</h4>
        <a href="#sectors">Civil Construction</a>
        <a href="#sectors">Renewable Energy</a>
        <a href="#sectors">Government Infrastructure</a>
        <a href="#sectors">Electrical Infrastructure</a>
        <a href="#sectors">Industrial Projects</a>
      </div>
      <div class="fcol">
        <h4>Company</h4>
        <a href="#why">Why Us</a>
        <a href="#pipeline">Projects</a>
        <a href="#leadership">Leadership</a>
        <a href="#contact">Careers</a>
        <a href="#contact">Contact</a>
      </div>
    </div>
    <div class="fbottom">
      <p>© 2026 Auttonotech Solutions Pvt Ltd. All rights reserved.</p>
      <p class="cin">CIN: U63110KA2025PTC197715 · HSR Layout, Bangalore</p>
    </div>
  </div>
</footer>

<script>
  // Header solid on scroll
  const hdr=document.getElementById('hdr');
  const onScroll=()=>{hdr.classList.toggle('solid',window.scrollY>30)};
  window.addEventListener('scroll',onScroll);onScroll();

  // Mobile menu
  const mm=document.getElementById('mobileMenu');
  document.getElementById('burger').addEventListener('click',()=>mm.classList.add('open'));
  document.getElementById('mclose').addEventListener('click',()=>mm.classList.remove('open'));
  mm.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>mm.classList.remove('open')));

  // Reveal on scroll
  const io=new IntersectionObserver((entries)=>{
    entries.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target);}});
  },{threshold:.14});
  document.querySelectorAll('.reveal').forEach(el=>io.observe(el));

  // Counters
  const counted=new Set();
  const cio=new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting && !counted.has(e.target)){
        counted.add(e.target);
        const el=e.target,target=+el.dataset.count;let cur=0;
        const step=Math.max(1,Math.ceil(target/30));
        const t=setInterval(()=>{cur+=step;if(cur>=target){cur=target;clearInterval(t);}el.textContent=cur;},34);
      }
    });
  },{threshold:.5});
  document.querySelectorAll('.num[data-count]').forEach(el=>cio.observe(el));

  // Form feedback
  document.getElementById('submitBtn').addEventListener('click',()=>{
    const name=document.getElementById('name').value.trim();
    const email=document.getElementById('email').value.trim();
    const note=document.getElementById('formNote');
    if(!name||!email){note.textContent='Please add your name and email to submit.';note.style.color='#54c2ec';return;}
    note.textContent='Thank you, '+name.split(' ')[0]+'. The Infrastructure Division team will be in touch.';
    note.style.color='#54c2ec';
    document.getElementById('enquiry').reset();
  });

  // Hero structural truss animation
  const canvas=document.getElementById('truss');
  const ctx=canvas.getContext('2d');
  let W,H,t=0;
  function resize(){W=canvas.width=canvas.offsetWidth*devicePixelRatio;H=canvas.height=canvas.offsetHeight*devicePixelRatio;}
  resize();window.addEventListener('resize',resize);
  function draw(){
    ctx.clearRect(0,0,W,H);
    const cols=14, baseY=H*0.86, topY=H*0.40;
    const span=W/cols;
    ctx.lineWidth=1*devicePixelRatio;
    // truss bottom + top chords + diagonals
    ctx.strokeStyle='rgba(39,170,225,0.36)';
    ctx.beginPath();
    for(let i=0;i<=cols;i++){
      const x=i*span;
      const wob=Math.sin((i*0.6)+t*0.012)*10*devicePixelRatio;
      // top chord
      if(i===0)ctx.moveTo(x,topY+wob);else ctx.lineTo(x,topY+wob);
    }
    ctx.stroke();
    ctx.beginPath();
    for(let i=0;i<=cols;i++){const x=i*span;if(i===0)ctx.moveTo(x,baseY);else ctx.lineTo(x,baseY);}
    ctx.stroke();
    // verticals + diagonals
    ctx.strokeStyle='rgba(255,255,255,0.10)';
    for(let i=0;i<=cols;i++){
      const x=i*span;const wob=Math.sin((i*0.6)+t*0.012)*10*devicePixelRatio;
      ctx.beginPath();ctx.moveTo(x,topY+wob);ctx.lineTo(x,baseY);ctx.stroke();
      if(i<cols){
        const x2=(i+1)*span;const wob2=Math.sin(((i+1)*0.6)+t*0.012)*10*devicePixelRatio;
        ctx.beginPath();
        if(i%2===0){ctx.moveTo(x,baseY);ctx.lineTo(x2,topY+wob2);}
        else{ctx.moveTo(x,topY+wob);ctx.lineTo(x2,baseY);}
        ctx.stroke();
      }
      // node dots
      ctx.fillStyle='rgba(39,170,225,0.62)';
      ctx.beginPath();ctx.arc(x,topY+wob,2*devicePixelRatio,0,7);ctx.fill();
    }
    t++;requestAnimationFrame(draw);
  }
  draw();
</script>
</body>
</html>
