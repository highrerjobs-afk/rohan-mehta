<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rohan Mehta — Product Manager Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --navy:#12213D;
    --navy-deep:#0A1526;
    --paper:#EEEAE0;
    --paper-line:#D6D0BF;
    --gold:#C08829;
    --gold-bright:#DDA23C;
    --teal:#0F6A5C;
    --ink:#171A1F;
    --white:#FBFAF5;
    --muted:#5B5F6B;
    --max:1120px;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;scroll-padding-top:74px;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--ink);
    font-family:'Inter',sans-serif;
    font-size:16px;
    line-height:1.55;
    -webkit-font-smoothing:antialiased;
  }
  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.001ms !important; animation-iteration-count:1 !important; transition-duration:0.001ms !important;}
  }
  h1,h2,h3{font-family:'Space Grotesk',sans-serif; margin:0; letter-spacing:-0.01em;}
  .eyebrow{
    font-family:'IBM Plex Mono',monospace;
    font-size:11.5px;
    letter-spacing:0.14em;
    text-transform:uppercase;
    color:var(--muted);
  }
  a{color:inherit;}
  .wrap{max-width:var(--max); margin:0 auto; padding:0 28px;}
  :focus-visible{outline:2px solid var(--gold); outline-offset:3px;}

  /* ============ TOP NAV ============ */
  .topnav{
    position:sticky; top:0; z-index:50;
    background:var(--navy-deep);
    border-bottom:1px solid rgba(255,255,255,0.12);
  }
  .topnav-inner{
    display:flex; align-items:center; justify-content:space-between;
    gap:20px; padding:14px 28px; max-width:var(--max); margin:0 auto;
  }
  .topnav-brand{
    font-family:'Space Grotesk',sans-serif; font-weight:700; font-size:15px;
    color:var(--white); text-decoration:none; letter-spacing:0.01em; white-space:nowrap;
  }
  .topnav-links{
    display:flex; gap:22px; list-style:none; margin:0; padding:0;
    font-family:'IBM Plex Mono',monospace; font-size:11.5px; letter-spacing:0.06em; text-transform:uppercase;
  }
  .topnav-links a{
    color:rgba(251,250,245,0.65); text-decoration:none; padding:4px 0;
    border-bottom:1px solid transparent;
  }
  .topnav-links a:hover{color:var(--gold-bright); border-bottom-color:var(--gold-bright);}
  .topnav-actions{display:flex; gap:10px; flex:0 0 auto;}
  .navbtn{
    font-family:'IBM Plex Mono',monospace; font-size:11px; letter-spacing:0.04em;
    padding:8px 12px; border-radius:3px; text-decoration:none;
    border:1px solid rgba(251,250,245,0.25); color:var(--white);
    white-space:nowrap; transition:background 0.15s, border-color 0.15s, color 0.15s;
  }
  .navbtn:hover{border-color:var(--gold-bright); color:var(--gold-bright);}
  .navbtn.primary{background:var(--gold); border-color:var(--gold); color:var(--navy-deep); font-weight:600;}
  .navbtn.primary:hover{background:var(--gold-bright); color:var(--navy-deep);}
  .nav-toggle{display:none;}
  @media (max-width:860px){
    .topnav-links{display:none;}
    .nav-toggle{
      display:inline-flex; align-items:center; justify-content:center;
      width:34px; height:34px; border:1px solid rgba(251,250,245,0.25); border-radius:3px;
      background:none; color:var(--white); cursor:pointer;
    }
    .topnav-links.open{
      display:flex; flex-direction:column; gap:0;
      position:absolute; top:100%; left:0; right:0;
      background:var(--navy-deep); border-bottom:1px solid rgba(255,255,255,0.12);
      padding:6px 28px 14px;
    }
    .topnav-links.open a{padding:10px 0; border-bottom:1px solid rgba(255,255,255,0.08);}
  }

  /* ============ CTA BUTTON ROW (hero) ============ */
  .cta-row{display:flex; gap:12px; flex-wrap:wrap; margin-top:22px;}
  .cta-btn{
    display:inline-flex; align-items:center; gap:9px;
    font-family:'IBM Plex Mono',monospace; font-size:12.5px; letter-spacing:0.04em;
    padding:11px 18px; border-radius:3px; text-decoration:none;
    border:1px solid rgba(251,250,245,0.3); color:var(--white);
    transition:background 0.15s, border-color 0.15s, color 0.15s, transform 0.15s;
  }
  .cta-btn:hover{transform:translateY(-1px); border-color:var(--gold-bright); color:var(--gold-bright);}
  .cta-btn.primary{background:var(--gold); border-color:var(--gold); color:var(--navy-deep); font-weight:600;}
  .cta-btn.primary:hover{background:var(--gold-bright); border-color:var(--gold-bright); color:var(--navy-deep);}
  .cta-btn svg{width:15px; height:15px; flex:0 0 auto;}

  /* ============ HERO / BOARDING PASS HEADER ============ */
  .hero{
    background:
      radial-gradient(circle at 78% 12%, rgba(221,162,60,.11), transparent 30%),
      radial-gradient(circle at 15% 92%, rgba(15,106,92,.13), transparent 32%),
      linear-gradient(145deg, #182b4b 0%, var(--navy) 46%, var(--navy-deep) 100%);
    color:var(--white);
    padding:56px 0 0;
    position:relative;
    overflow:hidden;
  }
  .hero::after{
    content:"";
    position:absolute;
    inset:0;
    pointer-events:none;
    opacity:.9;
    background:
      radial-gradient(ellipse 520px 300px at 82% 18%, rgba(221,162,60,.16), transparent 68%),
      radial-gradient(ellipse 460px 340px at 18% 82%, rgba(15,106,92,.20), transparent 70%),
      linear-gradient(125deg, rgba(255,255,255,.035), transparent 42%, rgba(255,255,255,.02));
  }
  .hero::before{
    content:"";
    position:absolute;
    width:420px;
    height:420px;
    right:-170px;
    top:80px;
    border:1px solid rgba(221,162,60,.18);
    border-radius:50%;
    box-shadow:
      0 0 0 42px rgba(221,162,60,.035),
      0 0 0 84px rgba(221,162,60,.025);
    pointer-events:none;
  }
.hero-inner{
    position:relative;
    z-index:1;
  }
  .hero-top > div:first-child{
    max-width:760px;
  }
  .hero h1{
    text-shadow:0 10px 30px rgba(0,0,0,.20);
  }
  .hero-role{
    display:inline-block;
    padding-top:8px;
    border-top:1px solid rgba(221,162,60,.45);
  }
  .hero-top{
    display:flex; justify-content:space-between; align-items:flex-start; gap:24px; flex-wrap:wrap;
    padding-bottom:36px;
    border-bottom:1px dashed rgba(255,255,255,0.25);
  }
  .hero-eyebrow{color:var(--gold-bright); margin-bottom:14px;}
  .hero h1{font-size:clamp(34px,5vw,54px); font-weight:700; margin-bottom:8px;}
  .hero-role{font-size:17px; color:rgba(251,250,245,0.82); font-weight:500;}
  .hero-loc{margin-top:14px; font-family:'IBM Plex Mono',monospace; font-size:13px; color:rgba(251,250,245,0.6);}

  .meta-row{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:0;
    padding:26px 0 34px;
  }
  .meta-cell{padding-right:20px; border-right:1px solid rgba(255,255,255,0.14);}
  .meta-cell:last-child{border-right:none;}
  .meta-label{font-family:'IBM Plex Mono',monospace; font-size:10.5px; letter-spacing:0.12em; text-transform:uppercase; color:rgba(251,250,245,0.5); margin-bottom:6px;}
  .meta-value{font-size:16px; font-weight:600; font-family:'Space Grotesk',sans-serif;}

  .headline-stats{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    border-top:1px dashed rgba(255,255,255,0.25);
  }
  .hstat{
    padding:26px 4px;
    text-align:left;
    border-right:1px dashed rgba(255,255,255,0.25);
  }
  .hstat:last-child{border-right:none;}
  .hstat .num{font-family:'IBM Plex Mono',monospace; font-size:clamp(26px,4vw,38px); font-weight:600; color:var(--gold-bright); line-height:1;}
  .hstat .lbl{margin-top:8px; font-size:12.5px; color:rgba(251,250,245,0.65);}

  /* ============ SECTION SCAFFOLDING ============ */
  section{padding:64px 0;}
  .section-head{margin-bottom:34px; display:flex; align-items:baseline; gap:14px;}
  .section-head h2{font-size:26px;}
  .section-head .eyebrow{white-space:nowrap;}
  .rule{flex:1; height:1px; background:var(--paper-line);}

  /* ============ ABOUT ============ */
  .about-block{
    background:var(--white);
    border:1px solid var(--paper-line);
    padding:34px 38px;
    font-size:16.5px;
    color:#2B2E36;
    max-width:820px;
  }
  .about-block strong{color:var(--navy);}

  /* ============ COMPETENCIES — LEDGER TABLE ============ */
  .ledger{
    width:100%;
    border-collapse:collapse;
    background:var(--white);
    border:1px solid var(--paper-line);
  }
  .ledger tr{border-bottom:1px solid var(--paper-line);}
  .ledger tr:last-child{border-bottom:none;}
  .ledger td{padding:16px 22px; vertical-align:top;}
  .ledger td:first-child{
    width:220px;
    font-family:'IBM Plex Mono',monospace;
    font-size:12.5px;
    letter-spacing:0.06em;
    text-transform:uppercase;
    color:var(--teal);
    font-weight:600;
    border-right:1px dashed var(--paper-line);
  }
  .ledger td:last-child{color:#2B2E36; font-size:15px;}

  /* ============ CASE STUDIES — TICKET STUBS ============ */
  .ticket{
    display:grid;
    grid-template-columns: 1fr 0 216px;
    background:var(--white);
    border:1px solid var(--paper-line);
    margin-bottom:30px;
    opacity:0;
    transform:translateY(14px);
    animation:stamp-in 0.6s ease forwards;
  }
  @keyframes stamp-in{ to{opacity:1; transform:translateY(0);} }
  .ticket-main{padding:30px 34px;}
  .ticket-top{
    display:flex; justify-content:space-between; align-items:flex-start; gap:16px; flex-wrap:wrap;
    margin-bottom:18px; padding-bottom:16px; border-bottom:1px solid var(--paper-line);
  }
  .ticket-num{font-family:'IBM Plex Mono',monospace; font-size:11px; color:var(--gold); letter-spacing:0.1em;}
  .ticket-title{font-size:20px; margin-top:4px; color:var(--navy);}
  .ticket-org{text-align:right; font-family:'IBM Plex Mono',monospace; font-size:12px; color:var(--muted); line-height:1.5;}
  .ticket-org b{display:block; color:var(--ink); font-family:'Inter',sans-serif; font-size:13.5px; font-weight:600;}
  .field{margin-bottom:14px;}
  .field:last-child{margin-bottom:0;}
  .field-label{font-family:'IBM Plex Mono',monospace; font-size:10.5px; letter-spacing:0.1em; text-transform:uppercase; color:var(--teal); margin-bottom:5px;}
  .field p{margin:0; font-size:15px; color:#2B2E36;}

  .ticket-perf{
    position:relative;
    border-left:2px dashed var(--paper-line);
  }
  .ticket-perf::before,.ticket-perf::after{
    content:""; position:absolute; left:-9px; width:18px; height:18px;
    background:var(--paper); border-radius:50%; border:1px solid var(--paper-line);
  }
  .ticket-perf::before{top:-1px;}
  .ticket-perf::after{bottom:-1px;}

  .ticket-stub{
    background:var(--navy);
    color:var(--white);
    padding:26px 22px;
    display:flex; flex-direction:column; justify-content:space-between;
  }
  .stub-label{font-family:'IBM Plex Mono',monospace; font-size:10px; letter-spacing:0.14em; text-transform:uppercase; color:rgba(251,250,245,0.55); margin-bottom:14px;}
  .stub-metrics{display:flex; flex-direction:column; gap:14px;}
  .stub-metric .num{font-family:'IBM Plex Mono',monospace; font-size:26px; font-weight:600; color:var(--gold-bright); line-height:1;}
  .stub-metric .lbl{font-size:11.5px; color:rgba(251,250,245,0.75); margin-top:4px;}
  .barcode{
    margin-top:18px;
    height:26px;
    background: repeating-linear-gradient(90deg, rgba(255,255,255,0.85) 0 2px, transparent 2px 5px, rgba(255,255,255,0.4) 5px 6px, transparent 6px 9px);
    opacity:0.55;
  }

  @media (max-width:760px){
    .ticket{grid-template-columns:1fr;}
    .ticket-perf{display:none;}
    .ticket-stub{flex-direction:row; flex-wrap:wrap; gap:18px;}
    .stub-metrics{flex-direction:row; flex-wrap:wrap;}
    .headline-stats{grid-template-columns:1fr;}
    .hstat{border-right:none; border-bottom:1px dashed rgba(255,255,255,0.25);}
    .meta-row{grid-template-columns:repeat(2,1fr); row-gap:18px;}
    .meta-cell:nth-child(2n){border-right:none;}
  }

  /* ============ ADDITIONAL PROJECTS — PUNCH LIST ============ */
  .punch-list{list-style:none; margin:0; padding:0; background:var(--white); border:1px solid var(--paper-line);}
  .punch-list li{
    display:flex; gap:16px; padding:18px 24px;
    border-bottom:1px solid var(--paper-line);
    font-size:15px; color:#2B2E36;
  }
  .punch-list li:last-child{border-bottom:none;}
  .punch-dot{
    flex:0 0 auto; width:9px; height:9px; border-radius:50%;
    border:1.5px solid var(--gold); margin-top:6px;
  }
  .punch-list b{color:var(--navy);}

  /* ============ EXPERIENCE / EDUCATION ============ */
  .track{border-left:2px solid var(--paper-line); margin-left:6px;}
  .track-item{position:relative; padding:0 0 30px 28px;}
  .track-item:last-child{padding-bottom:0;}
  .track-item::before{
    content:""; position:absolute; left:-7px; top:3px;
    width:12px; height:12px; border-radius:50%;
    background:var(--paper); border:2px solid var(--gold);
  }
  .track-role{font-size:17px; font-weight:600; font-family:'Space Grotesk',sans-serif; color:var(--navy);}
  .track-meta{font-family:'IBM Plex Mono',monospace; font-size:12px; color:var(--muted); margin:4px 0 8px;}
  .track-desc{font-size:15px; color:#2B2E36; max-width:620px;}

  .edu-grid{display:grid; grid-template-columns:1fr 1fr; gap:22px;}
  .edu-card{background:var(--white); border:1px solid var(--paper-line); padding:24px 26px;}
  .edu-degree{font-family:'Space Grotesk',sans-serif; font-size:16px; font-weight:600; color:var(--navy);}
  .edu-school{font-size:14px; color:#2B2E36; margin-top:4px;}
  .edu-year{font-family:'IBM Plex Mono',monospace; font-size:12px; color:var(--gold); margin-top:8px;}
  @media (max-width:640px){.edu-grid{grid-template-columns:1fr;}}

  /* ============ FOOTER ============ */
  footer{
    background:var(--navy-deep); color:rgba(251,250,245,0.75);
    padding:44px 0 26px; margin-top:20px;
  }
  .footer-top{
    display:flex; justify-content:space-between; align-items:flex-start; flex-wrap:wrap; gap:28px;
    padding-bottom:28px; border-bottom:1px dashed rgba(255,255,255,0.2);
  }
  .footer-name{font-family:'Space Grotesk',sans-serif; color:var(--white); font-weight:700; font-size:18px;}
  .footer-tag{font-size:13px; color:rgba(251,250,245,0.5); margin-top:6px; max-width:280px;}
  .footer-col-label{font-family:'IBM Plex Mono',monospace; font-size:10.5px; letter-spacing:0.12em; text-transform:uppercase; color:rgba(251,250,245,0.45); margin-bottom:12px;}
  .footer-links{list-style:none; margin:0; padding:0; display:flex; flex-direction:column; gap:9px;}
  .footer-links a{color:rgba(251,250,245,0.75); text-decoration:none; font-size:13.5px;}
  .footer-links a:hover{color:var(--gold-bright);}
  .footer-cta-row{display:flex; flex-direction:column; gap:10px;}
  .footer-row{
    display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:14px;
    padding-top:22px; font-family:'IBM Plex Mono',monospace; font-size:12px; color:rgba(251,250,245,0.5);
  }
  .footer-row a{text-decoration:none; color:rgba(251,250,245,0.5);}
  .footer-row a:hover{color:var(--gold-bright);}
  .back-top{
    font-family:'IBM Plex Mono',monospace; font-size:11.5px; text-decoration:none;
    color:rgba(251,250,245,0.6); border:1px solid rgba(251,250,245,0.25); border-radius:3px;
    padding:7px 12px;
  }
  .back-top:hover{color:var(--gold-bright); border-color:var(--gold-bright);}


  /* Premium visual refresh */
  main.wrap{
    position:relative;
  }
  main.wrap::before{
    content:"";
    position:absolute;
    top:70px;
    right:-180px;
    width:320px;
    height:320px;
    border-radius:50%;
    background:radial-gradient(circle, rgba(15,106,92,.08), transparent 68%);
    pointer-events:none;
    z-index:-1;
  }
  .section-head h2{
    color:var(--navy);
  }
  .about-block,
  .ledger,
  .ticket,
  .punch-list,
  .edu-card{
    box-shadow:0 10px 30px rgba(18,33,61,.055);
  }
  .about-block{
    border-left:4px solid var(--gold);
  }
  .ticket-stub{
    background:
      radial-gradient(circle at 85% 12%, rgba(221,162,60,.12), transparent 32%),
      linear-gradient(160deg,#142947 0%,var(--navy-deep) 100%);
  }
  .edu-card{
    position:relative;
    overflow:hidden;
  }
  .edu-card::after{
    content:"";
    position:absolute;
    width:90px;
    height:90px;
    right:-35px;
    bottom:-35px;
    border:1px solid rgba(192,136,41,.18);
    border-radius:50%;
  }

  /* ============ RESPONSIVE POLISH ============ */
  :root{
    --shadow-sm:0 8px 24px rgba(10,21,38,.06);
    --shadow-md:0 18px 50px rgba(10,21,38,.10);
  }

  body{overflow-x:hidden;}
  .topnav-inner{min-height:62px;}
  .topnav-brand{display:inline-flex;align-items:center;}
  .hero{isolation:isolate;}
  .hero-top{min-height:210px;}
  .about-block,.ledger,.ticket,.punch-list,.edu-card{
    box-shadow:var(--shadow-sm);
  }
  .ticket{
    border-radius:6px;
    overflow:hidden;
    transition:transform .2s ease, box-shadow .2s ease;
  }
  .ticket:hover{
    transform:translateY(-3px);
    box-shadow:var(--shadow-md);
  }
  .about-block{border-radius:6px;}
  .ledger{border-radius:6px;overflow:hidden;}
  .edu-card{border-radius:6px;}
  .punch-list{border-radius:6px;overflow:hidden;}
  .cta-btn,.navbtn,.back-top{min-height:40px;}
  .nav-toggle{font-size:18px;line-height:1;}

  @media (max-width: 1100px){
    .wrap{padding-left:24px;padding-right:24px;}
    .topnav-inner{padding-left:24px;padding-right:24px;}
    .topnav-links{gap:15px;}
    .topnav-actions .navbtn{padding-left:10px;padding-right:10px;}
  }

  @media (max-width: 860px){
    .topnav-inner{position:relative;gap:12px;}
    .topnav-actions{margin-left:auto;}
    .topnav-actions .navbtn{display:none;}
    .nav-toggle{display:inline-flex;order:4;}
    .topnav-links.open{padding-left:24px;padding-right:24px;}
    .hero{padding-top:42px;}
    .hero-top{padding-bottom:30px;}
    .hero h1{font-size:clamp(38px,9vw,52px);}
    .hero-role{font-size:16px;max-width:520px;}
    section{padding:54px 0;}
  }

  @media (max-width: 760px){
    .wrap{padding-left:18px;padding-right:18px;}
    .topnav-inner{padding:10px 18px;}
    .topnav-links.open{padding-left:18px;padding-right:18px;}
    .hero{padding-top:34px;}
    .hero-top{min-height:0;gap:18px;}
    .hero h1{font-size:clamp(36px,11vw,48px);line-height:1.02;}
    .hero-role{line-height:1.4;}
    .hero-loc{font-size:12px;}
    .cta-row{display:grid;grid-template-columns:1fr;gap:9px;margin-top:18px;}
    .cta-btn{width:100%;justify-content:center;padding:12px 16px;}
    .meta-row{grid-template-columns:1fr 1fr;gap:0;padding:20px 0 24px;}
    .meta-cell{padding:14px 12px 14px 0;border-right:1px solid rgba(255,255,255,.14);}
    .meta-cell:nth-child(2n){padding-left:12px;}
    .meta-cell:nth-child(n+3){border-top:1px solid rgba(255,255,255,.10);}
    .meta-cell:nth-child(3){border-right:1px solid rgba(255,255,255,.14);}
    .meta-value{font-size:14px;line-height:1.35;}
    .headline-stats{grid-template-columns:1fr;}
    .hstat{padding:20px 0;display:grid;grid-template-columns:82px 1fr;align-items:center;gap:12px;}
    .hstat .num{font-size:30px;}
    .hstat .lbl{margin-top:0;line-height:1.35;}
    .section-head{margin-bottom:22px;gap:10px;flex-wrap:wrap;}
    .section-head h2{font-size:22px;}
    .section-head .rule{order:3;flex-basis:100%;margin-top:2px;}
    .section-head .eyebrow{font-size:10px;margin-left:auto;}
    .about-block{padding:22px 20px;font-size:15.5px;line-height:1.65;}
    .ledger{display:block;}
    .ledger tbody,.ledger tr{display:block;}
    .ledger tr{padding:0;}
    .ledger td{display:block;width:auto !important;border-right:0 !important;padding:14px 18px;}
    .ledger td:first-child{
      padding-bottom:6px;
      border-bottom:0;
      font-size:11px;
      letter-spacing:.08em;
    }
    .ledger td:last-child{padding-top:0;padding-bottom:16px;font-size:14px;line-height:1.55;}
    .ticket{grid-template-columns:1fr;margin-bottom:22px;}
    .ticket-main{padding:22px 20px;}
    .ticket-top{display:block;margin-bottom:15px;padding-bottom:14px;}
    .ticket-org{text-align:left;margin-top:10px;font-size:11px;}
    .ticket-title{font-size:19px;line-height:1.25;}
    .field{margin-bottom:13px;}
    .field p{font-size:14px;line-height:1.6;}
    .ticket-stub{padding:18px 20px;gap:16px;}
    .stub-label{width:100%;margin-bottom:0;}
    .stub-metrics{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px 16px;width:100%;}
    .stub-metric .num{font-size:23px;}
    .stub-metric .lbl{font-size:11px;line-height:1.35;}
    .barcode{width:100%;margin-top:2px;}
    .punch-list li{padding:15px 17px;gap:12px;font-size:14px;line-height:1.55;}
    .track{margin-left:4px;}
    .track-item{padding-left:22px;padding-bottom:26px;}
    .track-role{font-size:16px;line-height:1.35;}
    .track-meta{font-size:11px;}
    .track-desc{font-size:14px;line-height:1.55;}
    .edu-grid{gap:14px;}
    .edu-card{padding:20px;}
    footer{padding-top:34px;}
    .footer-top{display:grid;grid-template-columns:1fr;gap:26px;}
    .footer-cta-row{display:grid;grid-template-columns:1fr;gap:9px;}
    .footer-row{align-items:flex-start;flex-direction:column;}
    .back-top{align-self:flex-start;}
  }

  @media (max-width: 420px){
    .hero h1{font-size:36px;}
    .meta-row{grid-template-columns:1fr;}
    .meta-cell,.meta-cell:nth-child(2n){border-right:0;padding-left:0;padding-right:0;}
    .meta-cell:nth-child(n+2){border-top:1px solid rgba(255,255,255,.10);}
    .meta-value{font-size:15px;}
    .hstat{grid-template-columns:76px 1fr;}
    .stub-metrics{grid-template-columns:1fr 1fr;}
    .ticket-main{padding:20px 17px;}
    .ticket-stub{padding:17px;}
  }

  @media (hover:none){
    .ticket:hover{transform:none;box-shadow:var(--shadow-sm);}
  }

</style>
</head>
<body>

<nav class="topnav">
  <div class="topnav-inner">
    <a href="#top" class="topnav-brand">R. MEHTA</a>
    <ul class="topnav-links" id="topnavLinks">
      <li><a href="#about">About</a></li>
      <li><a href="#competencies">Skills</a></li>
      <li><a href="#case-studies">Case Studies</a></li>
      <li><a href="#additional">Projects</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#education">Education</a></li>
    </ul>
    <div class="topnav-actions">
      <a class="navbtn" href="tel:+919988766554">Call</a>
      <a class="navbtn" href="mailto:rohan.mehta.product@email.com">Email</a>
      <a class="navbtn primary" href="https://linkedin.com/in/rohanmehta-po" target="_blank" rel="noopener">LinkedIn</a>
      <button class="nav-toggle" id="navToggle" aria-label="Open navigation menu" aria-expanded="false" aria-controls="topnavLinks">☰</button>
    </div>
  </div>
</nav>

<header class="hero" id="top">
  <div class="wrap hero-inner">
    <div class="hero-top">
      <div>
        <div class="eyebrow hero-eyebrow">Boarding Pass · Product Manager</div>
        <h1>Rohan Mehta</h1>
        <div class="hero-role">Payments, Loyalty &amp; Travel Platforms</div>
        <div class="hero-loc">Bengaluru, Karnataka, India</div>
        <div class="cta-row">
          <a class="cta-btn primary" href="mailto:rohan.mehta.product@email.com">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 4h16v16H4z"/><path d="m4 6 8 7 8-7"/></svg>
            Email Me
          </a>
          <a class="cta-btn" href="tel:+919988766554">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3 19.5 19.5 0 0 1-6-6 19.8 19.8 0 0 1-3-8.7A2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.1 1 .3 2 .7 3a2 2 0 0 1-.4 2.1L8 10.3a16 16 0 0 0 6 6l1.5-1.4a2 2 0 0 1 2.1-.4c1 .4 2 .6 3 .7a2 2 0 0 1 1.7 2Z"/></svg>
            Call Me
          </a>
          <a class="cta-btn" href="https://linkedin.com/in/rohanmehta-po" target="_blank" rel="noopener">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-4 0v7h-4v-7a6 6 0 0 1 6-6Z"/><path d="M2 9h4v12H2z"/><circle cx="4" cy="4" r="2"/></svg>
            LinkedIn
          </a>
        </div>
      </div>
    </div>

    <div class="meta-row">
      <div class="meta-cell">
        <div class="meta-label">Passenger</div>
        <div class="meta-value">R. Mehta</div>
      </div>
      <div class="meta-cell">
        <div class="meta-label">Route</div>
        <div class="meta-value">Payments → Loyalty → Travel</div>
      </div>
      <div class="meta-cell">
        <div class="meta-label">Class</div>
        <div class="meta-value">5+ Years Product</div>
      </div>
      <div class="meta-cell">
        <div class="meta-label">Status</div>
        <div class="meta-value">Open to Roles</div>
      </div>
    </div>

    <div class="headline-stats">
      <div class="hstat"><div class="num">$1M+</div><div class="lbl">ARR platform built 0→1</div></div>
      <div class="hstat"><div class="num">15K</div><div class="lbl">Users in a 2-month launch</div></div>
      <div class="hstat"><div class="num">6</div><div class="lbl">Shipped platforms across two markets</div></div>
    </div>
  </div>
</header>

<main class="wrap">

  <section id="about">
    <div class="section-head"><h2>About</h2><div class="rule"></div><div class="eyebrow">01 / Profile</div></div>
    <div class="about-block">
      I build payments, loyalty, and travel-booking products for banking and travel clients. My strongest work sits at the
      intersection of <strong>0→1 platform building</strong> and hard-nosed operational metrics — I care as much about a
      40% cut in manual processing time as I do about a clean roadmap. Over five-plus years I've taken a single-client
      loyalty tool to an <strong>8-client, $1M+ ARR multi-tenant platform</strong>, redesigned checkout and redemption
      flows that measurably reduced support load, and shipped mobile experiences that reached
      <strong>15,000 users within two months</strong> of launch.
    </div>
  </section>

  <section id="competencies">
    <div class="section-head"><h2>Core Competencies</h2><div class="rule"></div><div class="eyebrow">02 / Skills</div></div>
    <table class="ledger">
      <tr><td>Product Strategy</td><td>Roadmap prioritization, 0→1 development, multi-tenant SaaS platforms, MVP planning</td></tr>
      <tr><td>Domain Expertise</td><td>Payment gateway integration, loyalty &amp; rewards programs, airline/travel booking, digital banking</td></tr>
      <tr><td>Tools &amp; Technical</td><td>Postman (API testing), Jira, Figma (review), SQL (basic), REST APIs</td></tr>
      <tr><td>Delivery &amp; Stakeholders</td><td>Cross-functional collaboration, client onboarding, agile delivery, vendor negotiation</td></tr>
    </table>
  </section>

  <section id="case-studies">
    <div class="section-head"><h2>Featured Case Studies</h2><div class="rule"></div><div class="eyebrow">03 / Six Boarded</div></div>

    <div class="ticket" style="animation-delay:0.02s">
      <div class="ticket-main">
        <div class="ticket-top">
          <div>
            <div class="ticket-num">CS 01 — 0→1 PLATFORM</div>
            <h3 class="ticket-title">Multi-Tenant Rewards Fulfillment Platform</h3>
          </div>
          <div class="ticket-org">Associate Product Manager<b>Finfactor</b>Oct 2021 – Aug 2024</div>
        </div>
        <div class="field"><div class="field-label">Problem</div><p>Each new client came with a bespoke, redundantly-built rewards fulfillment system. Engineering effort duplicated across clients, onboarding was slow, and the cost structure didn't scale.</p></div>
        <div class="field"><div class="field-label">Approach</div><p>Led the ground-up design of a single configurable rewards platform serving multiple clients from one codebase — defining the multi-tenant data model, the client-configuration layer, and a migration path with zero disruption to existing clients.</p></div>
        <div class="field"><div class="field-label">Result</div><p>Scaled to 8 clients across Southeast Asia, now generating over $1M in annual recurring revenue — turning a cost center into a repeatable, sellable product line.</p></div>
      </div>
      <div class="ticket-perf"></div>
      <div class="ticket-stub">
        <div class="stub-label">The Result</div>
        <div class="stub-metrics">
          <div class="stub-metric"><div class="num">8</div><div class="lbl">SEA clients onboarded</div></div>
          <div class="stub-metric"><div class="num">$1M+</div><div class="lbl">Annual recurring revenue</div></div>
          <div class="stub-metric"><div class="num">0→1</div><div class="lbl">Built from scratch</div></div>
        </div>
        <div class="barcode"></div>
      </div>
    </div>

    <div class="ticket" style="animation-delay:0.06s">
      <div class="ticket-main">
        <div class="ticket-top">
          <div>
            <div class="ticket-num">CS 02 — PAYMENTS INFRA</div>
            <h3 class="ticket-title">Automated Refund Workflows on the Payment Gateway</h3>
          </div>
          <div class="ticket-org">Product Manager<b>R360 Group</b>Sep 2024 – Present</div>
        </div>
        <div class="field"><div class="field-label">Problem</div><p>Failed payments and cancellations required manual refund processing, creating delays that frustrated customers and generated a steady stream of contact-centre queries.</p></div>
        <div class="field"><div class="field-label">Approach</div><p>Drove the payment gateway API integration needed for instant, automated refunds on payment failures and cancellations, plus proactive status updates so customers weren't left guessing.</p></div>
        <div class="field"><div class="field-label">Result</div><p>CSAT improved and refund-related contact-centre queries dropped sharply, freeing up support capacity for higher-value issues.</p></div>
      </div>
      <div class="ticket-perf"></div>
      <div class="ticket-stub">
        <div class="stub-label">The Result</div>
        <div class="stub-metrics">
          <div class="stub-metric"><div class="num">+15%</div><div class="lbl">CSAT improvement</div></div>
          <div class="stub-metric"><div class="num">-25%</div><div class="lbl">Contact-centre queries</div></div>
          <div class="stub-metric"><div class="num">Instant</div><div class="lbl">Automated refund time</div></div>
        </div>
        <div class="barcode"></div>
      </div>
    </div>

    <div class="ticket" style="animation-delay:0.1s">
      <div class="ticket-main">
        <div class="ticket-top">
          <div>
            <div class="ticket-num">CS 03 — MOBILE UX</div>
            <h3 class="ticket-title">Flight Booking Checkout Redesign &amp; Ancillary Upsell</h3>
          </div>
          <div class="ticket-org">Product Manager<b>R360 Group</b>Sep 2024 – Present</div>
        </div>
        <div class="field"><div class="field-label">Problem</div><p>The mobile checkout flow for flight bookings had friction that suppressed conversion, and ancillary services — baggage, meals, seats — weren't well surfaced during booking.</p></div>
        <div class="field"><div class="field-label">Approach</div><p>Redesigned checkout end-to-end, optimized the mobile UI, and integrated ancillary services directly into the booking path so upsell felt native rather than bolted on.</p></div>
        <div class="field"><div class="field-label">Result</div><p>Search-to-booking conversion and ancillary revenue both rose measurably following launch.</p></div>
      </div>
      <div class="ticket-perf"></div>
      <div class="ticket-stub">
        <div class="stub-label">The Result</div>
        <div class="stub-metrics">
          <div class="stub-metric"><div class="num">+11%</div><div class="lbl">Search-to-booking conversion</div></div>
          <div class="stub-metric"><div class="num">+8%</div><div class="lbl">Ancillary revenue</div></div>
        </div>
        <div class="barcode"></div>
      </div>
    </div>

    <div class="ticket" style="animation-delay:0.14s">
      <div class="ticket-main">
        <div class="ticket-top">
          <div>
            <div class="ticket-num">CS 04 — AUTOMATION</div>
            <h3 class="ticket-title">Accelerated Reward-Points Computation Engine</h3>
          </div>
          <div class="ticket-org">Product Manager<b>R360 Group</b>Sep 2024 – Present</div>
        </div>
        <div class="field"><div class="field-label">Problem</div><p>Reward-points calculation was a manual process spanning order management, payment gateway, and bank systems — slow, error-prone, and hard to audit.</p></div>
        <div class="field"><div class="field-label">Approach</div><p>Specified and drove automation of the iShop points-computation engine, integrating three source systems and encoding the business logic as rule-based, capped calculations.</p></div>
        <div class="field"><div class="field-label">Result</div><p>Manual processing time dropped sharply, giving downstream teams a consistent, auditable source of truth for point awards.</p></div>
      </div>
      <div class="ticket-perf"></div>
      <div class="ticket-stub">
        <div class="stub-label">The Result</div>
        <div class="stub-metrics">
          <div class="stub-metric"><div class="num">-40%</div><div class="lbl">Manual processing time</div></div>
          <div class="stub-metric"><div class="num">3</div><div class="lbl">Systems integrated</div></div>
        </div>
        <div class="barcode"></div>
      </div>
    </div>

    <div class="ticket" style="animation-delay:0.18s">
      <div class="ticket-main">
        <div class="ticket-top">
          <div>
            <div class="ticket-num">CS 05 — MOBILE LAUNCH</div>
            <h3 class="ticket-title">Loyalty Mobile App — 11-Feature Launch</h3>
          </div>
          <div class="ticket-org">Associate Product Manager<b>Finfactor</b>Oct 2021 – Aug 2024</div>
        </div>
        <div class="field"><div class="field-label">Problem</div><p>Loyalty engagement was tied almost entirely to physical airport visits, capping how often and how deeply customers could interact with the program.</p></div>
        <div class="field"><div class="field-label">Approach</div><p>Scoped and designed an 11-feature mobile app extending loyalty engagement beyond the airport — covering points tracking, redemption, and spend-driving features — and led it through soft launch.</p></div>
        <div class="field"><div class="field-label">Result</div><p>The app opened a channel that didn't previously exist, reaching a strong registration base within two months of soft launch.</p></div>
      </div>
      <div class="ticket-perf"></div>
      <div class="ticket-stub">
        <div class="stub-label">The Result</div>
        <div class="stub-metrics">
          <div class="stub-metric"><div class="num">11</div><div class="lbl">Features shipped</div></div>
          <div class="stub-metric"><div class="num">15,000</div><div class="lbl">Registrations in 2 months</div></div>
        </div>
        <div class="barcode"></div>
      </div>
    </div>

    <div class="ticket" style="animation-delay:0.22s">
      <div class="ticket-main">
        <div class="ticket-top">
          <div>
            <div class="ticket-num">CS 06 — UX + PAYMENTS</div>
            <h3 class="ticket-title">Points-Redemption UX Overhaul &amp; Saved-Cards Checkout</h3>
          </div>
          <div class="ticket-org">Redemption UX: R360 Group<b>Payment Integration: Finfactor</b></div>
        </div>
        <div class="field"><div class="field-label">Problem</div><p>The points-redemption payment page was slow to complete and generated a high volume of support queries; separately, returning customers had to re-enter card details on every checkout.</p></div>
        <div class="field"><div class="field-label">Approach</div><p>Optimized the redemption payment page UX to remove friction from the completion flow, and implemented saved-cards functionality through a seamless payment gateway integration for repeat checkouts.</p></div>
        <div class="field"><div class="field-label">Result</div><p>Payment completion got faster with fewer related queries, and repeat checkout time fell for returning customers.</p></div>
      </div>
      <div class="ticket-perf"></div>
      <div class="ticket-stub">
        <div class="stub-label">The Result</div>
        <div class="stub-metrics">
          <div class="stub-metric"><div class="num">-20%</div><div class="lbl">Payment completion time</div></div>
          <div class="stub-metric"><div class="num">-30%</div><div class="lbl">Redemption queries</div></div>
          <div class="stub-metric"><div class="num">-25%</div><div class="lbl">Repeat checkout time</div></div>
        </div>
        <div class="barcode"></div>
      </div>
    </div>
  </section>

  <section id="additional">
    <div class="section-head"><h2>Additional Projects</h2><div class="rule"></div><div class="eyebrow">04 / Standby</div></div>
    <ul class="punch-list">
      <li><span class="punch-dot"></span><span>iShop opened to public browsing for non-customers — grew registered users <b>12%</b> and created a new bank-customer acquisition funnel <em>(R360 Group)</em>.</span></li>
      <li><span class="punch-dot"></span><span>Loyalty system integrated with a centralized payment gateway across airport merchants — enabled real-time points earn/redeem, drove <b>1,000+ daily transactions</b>, and grew registered users <b>40%</b> in one month <em>(Finfactor)</em>.</span></li>
      <li><span class="punch-dot"></span><span>Led roadmap prioritization that transformed an airport-specific loyalty system into a scalable multi-client product — <b>14+ features</b> shipped, <b>3 new clients</b> onboarded <em>(Finfactor)</em>.</span></li>
      <li><span class="punch-dot"></span><span>Led MVP planning for an offers marketplace with an external tech provider — negotiated <b>30% cost savings</b> and delivered within two months <em>(TalentServe)</em>.</span></li>
      <li><span class="punch-dot"></span><span>Tested <b>20+ reward APIs</b> via Postman to validate platform integration and prevent system issues <em>(TalentServe)</em>.</span></li>
      <li><span class="punch-dot"></span><span>Led an internal bug-bounty program for the bank's rewards portal, coordinating teams to resolve <b>40+ critical issues</b> <em>(TalentServe)</em>.</span></li>
    </ul>
  </section>

  <section id="experience">
    <div class="section-head"><h2>Professional Experience</h2><div class="rule"></div><div class="eyebrow">05 / Career</div></div>
    <div class="track">
      <div class="track-item">
        <div class="track-role">Product Manager — R360 Group, Bengaluru</div>
        <div class="track-meta">Sep 2024 – Present</div>
        <div class="track-desc">Payments, refunds, checkout, and rewards automation for a digital banking and travel client — see Case Studies 2, 3, 4, and 6.</div>
      </div>
      <div class="track-item">
        <div class="track-role">Associate Product Manager — Finfactor</div>
        <div class="track-meta">Oct 2021 – Aug 2024</div>
        <div class="track-desc">0→1 multi-tenant rewards platform, loyalty-payment gateway integration, and mobile app launch — see Case Studies 1 and 5.</div>
      </div>
      <div class="track-item">
        <div class="track-role">Management Trainee — TalentServe</div>
        <div class="track-meta">Jul 2021 – Sep 2021</div>
        <div class="track-desc">MVP planning, API validation, and a bug-bounty program for a bank's rewards portal — see Additional Projects.</div>
      </div>
    </div>
  </section>

  <section id="education">
    <div class="section-head"><h2>Education</h2><div class="rule"></div><div class="eyebrow">06 / Origin</div></div>
    <div class="edu-grid">
      <div class="edu-card">
        <div class="edu-degree">MBA</div>
        <div class="edu-school">Indian Institute of Management, Kashipur</div>
        <div class="edu-year">2019 – 2021</div>
      </div>
      <div class="edu-card">
        <div class="edu-degree">B.Tech, Information &amp; Communication Technology</div>
        <div class="edu-school">Dhirubhai Ambani University</div>
        <div class="edu-year">2014 – 2018</div>
      </div>
    </div>
  </section>

</main>

<footer>
  <div class="wrap">
    <div class="footer-top">
      <div>
        <div class="footer-name">Rohan Mehta</div>
        <div class="footer-tag">Product Manager building payments, loyalty &amp; travel platforms out of Bengaluru.</div>
      </div>

      <div>
        <div class="footer-col-label">Navigate</div>
        <ul class="footer-links">
          <li><a href="#about">About</a></li>
          <li><a href="#case-studies">Case Studies</a></li>
          <li><a href="#experience">Experience</a></li>
          <li><a href="#education">Education</a></li>
        </ul>
      </div>

      <div>
        <div class="footer-col-label">Get in Touch</div>
        <div class="footer-cta-row">
          <a class="cta-btn primary" href="mailto:rohan.mehta.product@email.com">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 4h16v16H4z"/><path d="m4 6 8 7 8-7"/></svg>
            Email Me
          </a>
          <a class="cta-btn" href="tel:+919988766554">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3 19.5 19.5 0 0 1-6-6 19.8 19.8 0 0 1-3-8.7A2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.1 1 .3 2 .7 3a2 2 0 0 1-.4 2.1L8 10.3a16 16 0 0 0 6 6l1.5-1.4a2 2 0 0 1 2.1-.4c1 .4 2 .6 3 .7a2 2 0 0 1 1.7 2Z"/></svg>
            Call Me
          </a>
          <a class="cta-btn" href="https://linkedin.com/in/rohanmehta-po" target="_blank" rel="noopener">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-4 0v7h-4v-7a6 6 0 0 1 6-6Z"/><path d="M2 9h4v12H2z"/><circle cx="4" cy="4" r="2"/></svg>
            LinkedIn
          </a>
        </div>
      </div>
    </div>

    <div class="footer-row">
      <span>rohan.mehta.product@email.com · +91 99887 66554</span>
      <a class="back-top" href="#top">↑ Back to top</a>
    </div>
  </div>
</footer>

<script>
  (function(){
    var toggle = document.getElementById('navToggle');
    var links = document.getElementById('topnavLinks');
    if(!toggle || !links) return;

    function closeMenu(){
      links.classList.remove('open');
      toggle.setAttribute('aria-expanded','false');
      toggle.setAttribute('aria-label','Open navigation menu');
    }

    toggle.addEventListener('click', function(){
      var isOpen = links.classList.toggle('open');
      toggle.setAttribute('aria-expanded', String(isOpen));
      toggle.setAttribute('aria-label', isOpen ? 'Close navigation menu' : 'Open navigation menu');
    });

    links.querySelectorAll('a').forEach(function(a){
      a.addEventListener('click', closeMenu);
    });

    document.addEventListener('click', function(e){
      if(window.innerWidth <= 860 && !e.target.closest('.topnav-inner')) closeMenu();
    });

    window.addEventListener('resize', function(){
      if(window.innerWidth > 860) closeMenu();
    });
  })();
</script>

</body>
</html>
