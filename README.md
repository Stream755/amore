<!doctype html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#090912">
  <meta name="description" content="NEO Stream — платформа для стрімерів і глядачів: канали, прямі ефіри та підтримка авторів.">
  <title>NEO Stream — стрім починається тут</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
  <style>
    :root{--bg:#090912;--panel:#11111d;--panel2:#171728;--line:#28283d;--muted:#9696ad;--text:#f4f3fb;--purple:#8b5cf6;--pink:#ec4899;--green:#43e6a0;--red:#ff5470}
    *{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(ellipse at 15% 0%,#26134a 0,transparent 34%),radial-gradient(ellipse at 95% 45%,#35132f 0,transparent 28%),var(--bg);color:var(--text);font-family:Inter,system-ui,sans-serif;min-height:100vh}
    button,input,textarea{font:inherit}button{cursor:pointer}.shell{max-width:1240px;margin:auto;padding:0 26px}
    header{position:sticky;top:0;z-index:20;background:#0b0b14df;backdrop-filter:blur(18px);border-bottom:1px solid #ffffff12}
    .nav{height:76px;display:flex;align-items:center;justify-content:space-between;gap:20px}.brand{border:0;background:none;color:white;font-size:25px;font-weight:900;letter-spacing:-1.4px}.brand span{background:linear-gradient(90deg,#a78bfa,#f472b6);color:transparent;background-clip:text}
    .navright{display:flex;align-items:center;gap:10px;flex-wrap:wrap}.userlabel{font-size:13px;color:var(--muted)}
    .btn{border:0;border-radius:12px;padding:11px 17px;color:white;font-weight:700;background:linear-gradient(105deg,var(--purple),var(--pink));box-shadow:0 8px 28px #9b4de52a;transition:.2s}.btn:hover{transform:translateY(-2px);filter:brightness(1.1)}.btn:disabled{opacity:.5;cursor:not-allowed;transform:none}.btn.secondary{background:#1a1a2b;border:1px solid var(--line);box-shadow:none;color:#ddd}.btn.small{padding:8px 12px;font-size:13px}.btn.green{background:linear-gradient(100deg,#16a36b,#35d69a)}
    main{padding:38px 0 70px}.hero{display:grid;grid-template-columns:1.15fr .85fr;gap:34px;align-items:center;padding:38px 0 50px}.eyebrow{display:inline-flex;align-items:center;gap:8px;padding:8px 12px;border:1px solid #a78bfa44;background:#8b5cf61a;border-radius:99px;color:#c4b5fd;font-size:12px;font-weight:800;letter-spacing:.8px;text-transform:uppercase}.pulse{width:7px;height:7px;border-radius:50%;background:var(--green);box-shadow:0 0 12px var(--green)}
    h1{font-size:clamp(42px,6vw,72px);line-height:1.02;letter-spacing:-3.8px;margin:20px 0}.gradient{background:linear-gradient(100deg,#a78bfa 10%,#f472b6 75%);color:transparent;background-clip:text}.hero p{max-width:590px;color:#aaa9bf;line-height:1.75;font-size:16px}.hero-actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:26px}
    .hero-art{min-height:300px;border:1px solid #a78bfa40;border-radius:28px;background:linear-gradient(145deg,#20143a,#17172b 55%,#30162f);position:relative;overflow:hidden;display:grid;place-items:center;box-shadow:0 24px 90px #0008}.hero-art:before,.hero-art:after{content:"";position:absolute;border-radius:50%;filter:blur(2px)}.hero-art:before{width:240px;height:240px;background:#8b5cf655;top:-90px;right:-35px}.hero-art:after{width:190px;height:190px;background:#ec489944;bottom:-90px;left:-35px}.art-core{position:relative;text-align:center;z-index:1}.play{width:92px;height:92px;border-radius:28px;margin:auto auto 18px;display:grid;place-items:center;font-size:36px;background:linear-gradient(135deg,#8b5cf6,#ec4899);box-shadow:0 15px 45px #a855f755}.art-core b{font-size:23px}.art-core small{display:block;color:#b6b2ca;margin-top:8px}
    .section-head{display:flex;align-items:end;justify-content:space-between;gap:16px;margin:22px 0 18px}.section-head h2{font-size:23px;margin:0;letter-spacing:-.7px}.section-head p{margin:6px 0 0;color:var(--muted);font-size:13px}
    .tools{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:18px}.search{flex:1;min-width:200px}.field{width:100%;padding:13px 14px;background:#0c0c16;border:1px solid var(--line);border-radius:12px;color:var(--text);outline:none}.field:focus{border-color:#a78bfa;box-shadow:0 0 0 3px #8b5cf622}textarea.field{resize:vertical;min-height:90px}
    .cards{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:17px}.card{background:linear-gradient(155deg,#171727f2,#10101bf2);border:1px solid var(--line);border-radius:19px;padding:19px;box-shadow:0 12px 34px #0002}.stream-card{cursor:pointer;transition:.22s}.stream-card:hover{transform:translateY(-4px);border-color:#9b6bdb88;box-shadow:0 18px 40px #0005}.cover{height:128px;border-radius:13px;background:radial-gradient(circle at 70% 20%,#ec489955,transparent 38%),linear-gradient(130deg,#302052,#17172c 65%,#3b1d3a);display:flex;align-items:center;justify-content:center;font-size:42px;margin-bottom:15px;position:relative;overflow:hidden}.live{position:absolute;top:11px;left:11px;background:#f0445d;color:white;border-radius:7px;padding:5px 8px;font-size:10px;font-weight:900;letter-spacing:.6px}.avatar{width:45px;height:45px;border-radius:14px;display:grid;place-items:center;font-size:18px;font-weight:900;background:linear-gradient(135deg,#8b5cf6,#ec4899);flex-shrink:0}.streamer-row{display:flex;align-items:center;gap:11px}.streamer-row b{font-size:14px}.streamer-row small{display:block;color:var(--muted);font-size:12px;margin-top:4px}.stream-title{color:#d9d7e6;font-size:13px;margin:14px 0 9px;min-height:18px}.meta{display:flex;justify-content:space-between;color:var(--muted);font-size:12px}.amount{color:var(--green);font-weight:800}
    .empty{padding:42px 20px;text-align:center;color:var(--muted);border:1px dashed var(--line);border-radius:16px;grid-column:1/-1}.layout{display:grid;grid-template-columns:1.15fr .85fr;gap:20px}.stack{display:grid;gap:18px}.card h2{margin:0 0 17px;font-size:19px;letter-spacing:-.5px}.muted{color:var(--muted);font-size:13px;line-height:1.65}.label{display:block;color:#aaa9bd;font-size:12px;font-weight:700;margin:14px 0 7px}.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:17px}.stat{background:#0c0c17;border:1px solid #25253a;border-radius:13px;padding:14px;text-align:center}.stat b{display:block;font-size:21px;color:#e9a5ef}.stat span{font-size:11px;color:var(--muted)}
    .auth-wrap{max-width:470px;margin:25px auto}.tabs{display:flex;background:#0b0b15;padding:5px;border-radius:12px;margin-bottom:18px}.tabs button{flex:1;background:transparent;border:0;color:var(--muted);padding:11px;border-radius:9px;font-weight:700}.tabs button.active{background:#29203f;color:white}.hidden{display:none!important}.msg{font-size:13px;min-height:20px;margin-top:12px;color:var(--muted)}.msg.error{color:#ff8194}.msg.ok{color:var(--green)}
    .screen{aspect-ratio:16/9;border-radius:17px;border:1px solid #a78bfa55;background:radial-gradient(circle at 50% 40%,#38205c,#141426 60%,#0c0c15);display:grid;place-items:center;text-align:center;position:relative;overflow:hidden}.screen .screen-content{padding:20px}.screen .big-avatar{width:84px;height:84px;border-radius:26px;display:grid;place-items:center;margin:0 auto 14px;background:linear-gradient(135deg,#8b5cf6,#ec4899);font-size:35px}.screen h2{margin:0 0 8px}.screen p{color:var(--muted);font-size:13px}.tag{display:inline-block;padding:5px 8px;border-radius:7px;background:#8b5cf622;color:#c4b5fd;font-size:11px;font-weight:800}
    .table-wrap{overflow:auto}table{width:100%;border-collapse:collapse;font-size:13px;min-width:540px}th,td{text-align:left;padding:12px 10px;border-bottom:1px solid #26263a}th{color:var(--muted);font-weight:600}td{color:#ddd}.notice{border:1px solid #9b7a344d;background:#a8791715;color:#e8cf9a;border-radius:12px;padding:13px;font-size:12px;line-height:1.6;margin-top:14px}.toast{position:fixed;bottom:22px;right:22px;z-index:50;padding:14px 18px;border:1px solid #ffffff24;background:#24203a;color:white;border-radius:13px;box-shadow:0 12px 40px #0008;opacity:0;transform:translateY(12px);transition:.25s;pointer-events:none;max-width:min(90vw,420px)}.toast.show{opacity:1;transform:translateY(0)}footer{border-top:1px solid #ffffff12;color:#77768c;padding:22px 0;font-size:12px}
    @media(max-width:850px){.hero{grid-template-columns:1fr}.hero-art{min-height:230px}.cards{grid-template-columns:repeat(2,minmax(0,1fr))}.layout{grid-template-columns:1fr}}
    @media(max-width:560px){.shell{padding:0 15px}.nav{height:auto;min-height:68px;padding:12px 0}.brand{font-size:22px}.navright{gap:6px}.userlabel{display:none}.nav .btn{padding:9px 11px;font-size:12px}.hero{padding:28px 0 35px}h1{letter-spacing:-2px}.cards{grid-template-columns:1fr}.stats{gap:6px}.stat{padding:11px 5px}.stat b{font-size:17px}.section-head{align-items:start;flex-direction:column}}
    .field[type=file]{padding:10px;color:var(--muted);font-size:12px}.field[type=file]::file-selector-button{margin-right:10px;border:1px solid var(--line);border-radius:8px;padding:7px 10px;background:#1a1a2b;color:var(--text);font-weight:700;cursor:pointer}
    .file-hint{font-size:11px;color:var(--muted);margin-top:6px;line-height:1.5}.file-hint.bad{color:#ff8194}.media-preview{max-width:100%;max-height:220px;border-radius:12px;border:1px solid var(--line);margin-top:10px;object-fit:contain;background:#0c0c16}
    .feed-item{padding:14px;border:1px solid #25253a;border-radius:14px;background:#0c0c17}.feed-item+.feed-item{margin-top:10px}.feed-text{color:#cfcde0;font-size:13px;line-height:1.6;margin:12px 0 0}.feed-media{display:block;max-width:100%;max-height:340px;border-radius:12px;border:1px solid var(--line);margin-top:12px;object-fit:contain;background:#0c0c16}.feed-audio{width:100%;margin-top:12px}
    .dash-media{display:flex;flex-direction:column;gap:7px;align-items:flex-start}.dash-thumb{display:block;max-width:150px;max-height:90px;border-radius:8px;border:1px solid var(--line);object-fit:cover;background:#0c0c16}.dash-audio{width:190px;max-width:100%}.dashboard-table{min-width:780px}
    .avatar{position:relative;overflow:hidden}.avatar img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}.cover .live,.cover .tag{z-index:1}.cover-img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}.big-avatar{position:relative;overflow:hidden}.big-avatar img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}.channel-cover{height:210px;border-radius:18px;overflow:hidden;border:1px solid var(--line);margin-bottom:20px;background:#0c0c16}.channel-cover img{display:block;width:100%;height:100%;object-fit:cover}
    .profile-image-preview{display:block;width:100%;max-width:260px;max-height:140px;border-radius:12px;border:1px solid var(--line);object-fit:cover;margin-top:10px;background:#0c0c16}.profile-image-preview.avatar-small{width:80px;height:80px;max-height:none;border-radius:18px}
    .chart{display:grid;grid-template-columns:repeat(7,1fr);gap:8px;margin-top:18px}.chart-day{display:flex;flex-direction:column;align-items:center;gap:6px;font-size:10px;color:var(--muted)}.chart-track{display:flex;align-items:flex-end;width:100%;height:120px;padding:4px;border:1px solid #25253a;border-radius:10px;background:#0c0c17}.chart-bar{width:100%;min-height:3px;border-radius:6px;background:linear-gradient(180deg,#a78bfa,#ec4899)}

    /* NEO Stream — full homepage layout refresh */
    :root{--bg:#100d20;--panel:#211d35;--panel2:#2b2642;--line:#39324f;--muted:#aaa5c0;--text:#f7f5ff}
    body{background:radial-gradient(ellipse at 8% 8%,#5735ad55 0,transparent 34%),radial-gradient(ellipse at 96% 75%,#d02d8750 0,transparent 32%),#100d20;background-attachment:fixed}
    header{background:rgba(17,13,34,.9);border-bottom:1px solid #ffffff18;backdrop-filter:blur(22px)}
    .shell{max-width:1480px}
    .nav{height:78px}
    .brand{font-size:29px}
    main{padding:28px 0 76px}
    .btn{border-radius:13px;background:linear-gradient(110deg,#7653ed,#a34fe0 55%,#ed548e);box-shadow:0 9px 28px #9b4de533}
    .btn.secondary{background:#29243d;border-color:#48405f;color:#eeeaff}
    .field{background:#171427;border-color:#49415f;border-radius:13px;color:#f8f5ff}
    .field::placeholder{color:#827c9d}
    .neo-welcome{display:grid;grid-template-columns:.92fr 1.08fr;gap:34px;align-items:center;padding:25px 0 36px}
    .neo-welcome-copy{padding:18px 0}
    .neo-kicker{display:inline-flex;align-items:center;gap:8px;color:#c6b5ff;font-size:10px;font-weight:900;letter-spacing:1.6px}
    .neo-welcome h1{font-size:clamp(43px,5.2vw,70px);line-height:1.02;letter-spacing:-3.5px;margin:18px 0}
    .neo-welcome-copy>p{max-width:530px;color:#aaa5c0;line-height:1.8;font-size:15px}
    .neo-live-count{display:flex;align-items:center;gap:8px;margin-top:26px;color:#aaa5c0;font-size:12px}
    .neo-live-count b{color:#f7f5ff}
    .neo-live-dot,.neo-online i{width:7px;height:7px;border-radius:50%;background:#45dfaa;box-shadow:0 0 12px #45dfaa;display:inline-block}
    .neo-featured{padding:13px;background:linear-gradient(145deg,#292044,#171427);border:1px solid #9e82ff55;border-radius:25px;box-shadow:0 25px 75px #0007;min-width:0}
    .neo-featured-top,.neo-featured-bottom{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:4px 5px 12px;font-size:10px;color:#aaa5c0;font-weight:800;letter-spacing:.8px}
    .neo-live-pill{background:#f05283;color:white;padding:7px 10px;border-radius:8px;font-size:9px}
    .neo-featured-art{min-height:300px;position:relative;overflow:hidden;border-radius:17px;display:flex;align-items:flex-end;padding:24px;background:radial-gradient(circle at 72% 25%,#a45bdfaa,transparent 32%),radial-gradient(circle at 18% 78%,#ed548e88,transparent 36%),linear-gradient(135deg,#28205a,#17172c 55%,#48204e)}
    .neo-featured-art:before{content:"";position:absolute;inset:0;background:linear-gradient(0deg,#0d0b1bd9,transparent 72%)}
    .neo-game-symbol{position:absolute;right:11%;top:12%;font-size:clamp(90px,14vw,170px);filter:drop-shadow(0 18px 25px #0008);opacity:.85;transform:rotate(-9deg)}
    .neo-featured-caption{position:relative;z-index:1;display:flex;flex-direction:column;gap:7px;max-width:75%}
    .neo-featured-caption small{color:#d6c4ff;font-weight:900;letter-spacing:1.5px;font-size:10px}
    .neo-featured-caption b{font-size:clamp(19px,2.3vw,28px);line-height:1.15}
    .neo-featured-caption span{color:#c0b8d3;font-size:12px}
    .neo-play{position:absolute;z-index:2;right:25px;bottom:28px;width:58px;height:58px;border:0;border-radius:50%;background:linear-gradient(135deg,#8b5cf6,#ef548e);color:white;font-size:21px;box-shadow:0 8px 28px #0006;cursor:pointer}
    .neo-featured-bottom{padding:13px 5px 2px}
    .neo-featured-bottom b{color:#ed7ba8}
    .neo-live-layout{display:grid;grid-template-columns:minmax(0,1fr) 315px;gap:23px;align-items:start}
    .neo-main-column{min-width:0}
    .neo-section-title{display:flex;justify-content:space-between;align-items:end;gap:15px;margin:12px 0 17px}
    .neo-section-title h2{font-size:24px;letter-spacing:-.8px;margin:6px 0}
    .neo-section-title p{margin:0;color:#9690ad;font-size:12px}
    .neo-count{border:1px solid #9e82ff44;background:#8b5cf61c;color:#c9b7ff;border-radius:30px;padding:7px 11px;font-size:10px;font-weight:900;white-space:nowrap}
    .neo-people-row{display:flex;gap:16px;overflow-x:auto;padding:5px 2px 17px}
    .neo-person{position:relative;display:flex;flex-direction:column;align-items:center;gap:8px;min-width:70px;background:none;border:0;color:#e9e4fa;cursor:pointer}
    .neo-person-avatar{width:54px;height:54px;display:grid;place-items:center;border-radius:50%;font-size:21px;font-weight:900;background:linear-gradient(135deg,#7252df,#ec5799);border:3px solid #b69aff;box-shadow:0 0 0 3px #8b5cf622}
    .neo-person i{position:absolute;top:1px;right:8px;width:11px;height:11px;background:#45dfaa;border:2px solid #171329;border-radius:50%}
    .neo-person b{font-size:10px;font-weight:600;max-width:78px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
    .neo-no-live{padding:16px;color:#a9a2bf;font-size:12px}
    .neo-recommend-title{margin-top:22px}
    .neo-tools{margin-bottom:15px}
    .neo-cards{grid-template-columns:repeat(3,minmax(0,1fr));gap:15px}
    .neo-cards .card{background:linear-gradient(145deg,rgba(43,37,66,.97),rgba(27,24,44,.99));border:1px solid #ffffff15;border-radius:18px;padding:15px;box-shadow:0 14px 40px #0003}
    .neo-cards .cover{height:145px;border-radius:13px;background:radial-gradient(circle at 75% 25%,#f05b9b88,transparent 35%),linear-gradient(135deg,#47317b,#252044 58%,#6a285b)}
    .neo-cards .avatar{border-radius:50%;border:2px solid #b69aff}
    .neo-cards .stream-card:hover{border-color:#a78bfa99;transform:translateY(-5px)}
    .neo-chat-card{position:sticky;top:98px;background:linear-gradient(155deg,#2c2742,#1c1930);border:1px solid #ffffff17;border-radius:21px;padding:18px;box-shadow:0 18px 45px #0004}
    .neo-chat-head{display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #ffffff13;padding-bottom:15px}
    .neo-chat-head h3{font-size:17px;margin:5px 0 0}
    .neo-online{font-size:9px;color:#70e5b8;display:flex;align-items:center;gap:6px}
    .neo-chat-messages{display:flex;flex-direction:column;gap:18px;padding:19px 0;min-height:280px}
    .neo-chat-message{display:flex;align-items:flex-start;gap:10px}
    .neo-chat-avatar{width:31px;height:31px;flex:0 0 31px;display:grid;place-items:center;border-radius:50%;background:#51436f;font-size:15px}
    .neo-chat-message b{font-size:11px;color:#eee9ff}
    .neo-chat-message p{font-size:11px;line-height:1.5;color:#c4bdd8;background:#39334f;padding:10px 12px;border-radius:4px 13px 13px 13px;margin:6px 0 0}
    .neo-chat-compose{display:flex;align-items:center;gap:8px;padding:9px;background:#171427;border:1px solid #ffffff15;border-radius:13px}
    .neo-chat-compose>span{color:#b69aff}
    .neo-chat-compose input{width:100%;min-width:0;background:none;border:0;outline:0;color:#eee}
    .neo-chat-compose input::placeholder{color:#77718f}
    .neo-chat-compose button{border:0;border-radius:9px;padding:8px 10px;background:#7452df;color:white}
    .neo-chat-note{text-align:center;color:#817b99;font-size:9px;margin-top:10px}
    footer{border-top-color:#ffffff16;color:#8d86a8}
    @media(max-width:1050px){.neo-live-layout{grid-template-columns:1fr}.neo-chat-card{position:static}.neo-chat-messages{min-height:0;display:grid;grid-template-columns:repeat(2,minmax(0,1fr))}.neo-cards{grid-template-columns:repeat(2,minmax(0,1fr))}}
    @media(max-width:720px){.neo-welcome{grid-template-columns:1fr;gap:20px;padding-top:10px}.neo-featured-art{min-height:235px}.neo-live-layout{gap:18px}.neo-cards{grid-template-columns:1fr}.neo-chat-messages{grid-template-columns:1fr}.neo-section-title h2{font-size:20px}.neo-featured-caption{max-width:80%}.neo-game-symbol{right:5%;top:15%;font-size:100px}}
    @media(max-width:480px){.shell{padding-left:15px;padding-right:15px}.neo-welcome h1{letter-spacing:-2.4px}.neo-featured{padding:9px}.neo-featured-art{padding:17px}.neo-play{width:48px;height:48px;right:15px;bottom:18px}.neo-section-title{align-items:flex-start}.neo-count{font-size:9px}}

  </style>
</head>
<body>
<header><div class="shell nav">
  <button class="brand" onclick="go('home')"><span>NEO⚡</span></button>
  <div class="navright" id="navRight"><button class="btn" onclick="go('login')">Увійти</button></div>
</div></header>
<main class="shell" id="app"><div class="empty">Завантаження NEO Stream…</div></main>
<footer><div class="shell">© 2026 NEO Stream · Створюй. Стрім. Розвивайся.</div></footer>
<div class="toast" id="toast" role="status" aria-live="polite"></div>
<script>
/* Встав свої Supabase URL та anon/publishable key.
   Ніколи не вставляй service_role key у браузерний код. */
const SUPABASE_URL = 'https://hhjvjknyjktrnnyamfer.supabase.co';
const SUPABASE_ANON_KEY = 'sb_publishable_ogD5BN5dd2Ikdigg4kEAug_kT-sqCBQ';
const configured = SUPABASE_URL.startsWith('https://') && SUPABASE_ANON_KEY.length > 20 && !SUPABASE_URL.includes('ВСТАВ') && !SUPABASE_ANON_KEY.includes('ВСТАВ');

let ME = null;
let AUTH_USER = null;
let profileProblem = '';
let onlyLive = false;
let toastTimer = null;
let recoveryMode = false;
const RECOVERY_FLAG_KEY = 'neoStreamRecovery';

// Восстановление пароля: ссылка из письма содержит type=recovery в URL.
// Флаг в sessionStorage переживает перезагрузку до смены пароля.
try {
  if(/[?&#]type=recovery(?:&|$)/.test(location.href)){
    recoveryMode = true;
    sessionStorage.setItem(RECOVERY_FLAG_KEY, '1');
  } else {
    recoveryMode = sessionStorage.getItem(RECOVERY_FLAG_KEY) === '1';
  }
} catch(e) {
  recoveryMode = false;
}

const db = configured && window.supabase ? window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY) : null;

const $ = id => document.getElementById(id);
const esc = value => String(value ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const money = n => (Number(n) || 0).toLocaleString('uk-UA') + ' ₴';
const channelBase = () => location.href.split('#')[0];

const MEDIA_BUCKET = 'donation-media';
const PROFILE_MEDIA_BUCKET = 'profile-media';
const MAX_MEDIA_BYTES = 8 * 1024 * 1024;
const AUDIO_EXTENSIONS = { mp3: 'audio/mpeg', wav: 'audio/wav', ogg: 'audio/ogg', m4a: 'audio/mp4', aac: 'audio/aac', webm: 'audio/webm' };
const IMAGE_EXTENSIONS = { png: 'image/png', jpg: 'image/jpeg', jpeg: 'image/jpeg', webp: 'image/webp', gif: 'image/gif' };
let imagePreviewUrl = '';

function fileExtension(name){
  const match = /\.([a-zA-Z0-9]+)$/.exec(String(name || ''));
  return match ? match[1].toLowerCase() : '';
}

function formatBytes(bytes){
  const value = Number(bytes);
  if(!Number.isFinite(value)) return '';
  const mb = value / (1024 * 1024);
  return mb >= 1 ? mb.toFixed(1) + ' МБ' : Math.max(1, Math.round(value / 1024)) + ' КБ';
}

function localDateKey(date){
  return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')}`;
}

function randomId(){
  if(window.crypto && typeof window.crypto.randomUUID === 'function') return window.crypto.randomUUID();
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, c => {
    const r = Math.random() * 16 | 0;
    const v = c === 'x' ? r : (r & 0x3 | 0x8);
    return v.toString(16);
  });
}

function storagePublicUrl(bucket, path){
  if(!path) return '';
  return `${SUPABASE_URL}/storage/v1/object/public/${bucket}/`
    + String(path).split('/').map(encodeURIComponent).join('/');
}

function mediaUrl(path){ return storagePublicUrl(MEDIA_BUCKET, path); }
function profileMediaUrl(path){ return storagePublicUrl(PROFILE_MEDIA_BUCKET, path); }

function mediaTypeFor(file, kind){
  const table = kind === 'audio' ? AUDIO_EXTENSIONS : IMAGE_EXTENSIONS;
  return table[fileExtension(file && file.name)] || '';
}

function validateMediaFile(file, kind){
  if(!file) return '';
  const label = kind === 'audio' ? 'Музика' : 'Зображення';
  if(!mediaTypeFor(file, kind)) return label + ': непідтримуваний формат.';
  if(!file.size) return label + ': файл порожній.';
  if(file.size > MAX_MEDIA_BYTES) return label + ': файл завеликий (максимум 8 МБ).';
  return '';
}

function releaseImagePreview(){
  if(imagePreviewUrl){
    URL.revokeObjectURL(imagePreviewUrl);
    imagePreviewUrl = '';
  }
}

function updateDonationFileHints(){
  const audioFile = $('dAudio')?.files?.[0] || null;
  const imageFile = $('dImage')?.files?.[0] || null;
  const audioHint = $('audioHint');
  const imageHint = $('imageHint');
  const preview = $('imagePreview');

  if(audioHint){
    audioHint.className = 'file-hint';
    if(audioFile){
      const error = validateMediaFile(audioFile, 'audio');
      audioHint.textContent = error || `Обрано: ${audioFile.name} (${formatBytes(audioFile.size)})`;
      if(error) audioHint.classList.add('bad');
    } else {
      audioHint.textContent = 'MP3, WAV, OGG, M4A, AAC або WEBM · до 8 МБ';
    }
  }

  if(imageHint){
    imageHint.className = 'file-hint';
    if(imageFile){
      const error = validateMediaFile(imageFile, 'image');
      imageHint.textContent = error || `Обрано: ${imageFile.name} (${formatBytes(imageFile.size)})`;
      if(error) imageHint.classList.add('bad');
    } else {
      imageHint.textContent = 'PNG, JPG, WEBP або GIF · до 8 МБ';
    }
  }

  if(preview){
    releaseImagePreview();
    if(imageFile && !validateMediaFile(imageFile, 'image')){
      imagePreviewUrl = URL.createObjectURL(imageFile);
      preview.src = imagePreviewUrl;
      preview.classList.remove('hidden');
    } else {
      preview.removeAttribute('src');
      preview.classList.add('hidden');
    }
  }
}

function updateProfileImageHints(){
  const avatarFile = $('sAvatar')?.files?.[0] || null;
  const coverFile = $('sCover')?.files?.[0] || null;
  const avatarHint = $('avatarHint');
  const coverHint = $('coverHint');

  if(avatarHint){
    avatarHint.className = 'file-hint';
    if(avatarFile){
      const error = validateMediaFile(avatarFile, 'image');
      avatarHint.textContent = error || `Обрано: ${avatarFile.name} (${formatBytes(avatarFile.size)})`;
      if(error) avatarHint.classList.add('bad');
    } else {
      avatarHint.textContent = 'PNG, JPG, WEBP або GIF · до 8 МБ. Зміни збережуться після «Зберегти зміни».';
    }
  }

  if(coverHint){
    coverHint.className = 'file-hint';
    if(coverFile){
      const error = validateMediaFile(coverFile, 'image');
      coverHint.textContent = error || `Обрано: ${coverFile.name} (${formatBytes(coverFile.size)})`;
      if(error) coverHint.classList.add('bad');
    } else {
      coverHint.textContent = 'PNG, JPG, WEBP або GIF · до 8 МБ. Зміни збережуться після «Зберегти зміни».';
    }
  }
}

function friendlyUploadError(error, kind){
  const message = (error && error.message) || '';
  if(/bucket not found/i.test(message)) return 'Сховище для медіа не налаштоване. Виконай SQL-скрипт supabase-setup.sql.';
  if(/row-level security|not authorized|permission/i.test(message)) return 'Завантаження заблоковано політикою доступу. Перевір SQL-скрипт.';
  if(/maximum allowed size|exceeded|too large|payload/i.test(message)) return 'Файл завеликий для сховища (максимум 8 МБ).';
  if(/mime|not supported/i.test(message)) return 'Цей формат файлу не підтримується сховищем.';
  return (kind === 'audio' ? 'Не вдалося завантажити музику' : 'Не вдалося завантажити зображення') + (message ? ': ' + message : '.');
}

async function uploadDonationFile(file, kind){
  const extension = fileExtension(file.name);
  const type = mediaTypeFor(file, kind);
  if(!type) throw new Error('Непідтримуваний формат файлу.');
  const path = `donations/${kind}-${randomId()}.${extension}`;
  const { error } = await db.storage.from(MEDIA_BUCKET).upload(path, file, {
    contentType: type,
    upsert: false,
    cacheControl: '3600'
  });
  if(error) throw error;
  return path;
}

async function uploadProfileImage(file, kind){
  const extension = fileExtension(file.name);
  const type = mediaTypeFor(file, 'image');
  if(!type) throw new Error('Непідтримуваний формат зображення.');
  if(!ME) throw new Error('Потрібно увійти в акаунт.');
  const folder = kind === 'avatar' ? 'avatars' : 'covers';
  const path = `${folder}/${ME.id}/${randomId()}.${extension}`;
  const { error } = await db.storage.from(PROFILE_MEDIA_BUCKET).upload(path, file, {
    contentType: type,
    upsert: false,
    cacheControl: '3600'
  });
  if(error) throw error;
  return path;
}

function toast(message){
  const el = $('toast');
  el.textContent = message;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), 2800);
}

function go(route){
  const current = location.hash.slice(1) || 'home';
  if(current === route) render();
  else location.hash = route;
}

function friendlyAuthError(error){
  const message = (error && error.message) || '';
  if(/invalid login credentials/i.test(message)) return 'Невірний email або пароль.';
  if(/email not confirmed/i.test(message)) return 'Підтвердь email за посиланням у листі.';
  if(/user already registered/i.test(message)) return 'Цей email уже зареєстровано.';
  if(/password should be at least/i.test(message)) return 'Пароль занадто короткий.';
  if(/for security purposes|you can only request this/i.test(message)) return 'Зачекай трохи перед повторною дією.';
  if(/rate limit|too many/i.test(message)) return 'Забагато спроб. Зачекай кілька хвилин.';
  if(/database error saving new user/i.test(message)) return 'Не вдалося створити профіль. Перевір, чи виконано SQL-скрипт.';
  return message || 'Невідома помилка.';
}

async function refreshMe(){
  ME = null;
  AUTH_USER = null;
  profileProblem = '';
  if(!db) return;

  let user = null;
  try {
    const { data } = await db.auth.getUser();
    user = data && data.user;
  } catch(e) {
    profileProblem = 'Немає з\'єднання з Supabase.';
    return;
  }
  if(!user) return;
  AUTH_USER = user;

  const { data: profile, error } = await db.from('profiles').select('*').eq('id', user.id).maybeSingle();
  if(error){ profileProblem = error.message; return; }
  if(profile){ ME = profile; return; }

  // Страховка: якщо профіль не створив тригер під час реєстрації, пробуємо створити його самі.
  // Для цього в SQL-скрипті передбачені insert-політика та колонкові права.
  let username = String((user.user_metadata && user.user_metadata.username) || '')
    .replace(/[^a-zA-Z0-9_]/g, '_').slice(0, 20);
  if(username.length < 3) username = 'user_' + user.id.slice(0, 8);
  const { data: created, error: createError } = await db.from('profiles')
    .insert({ id: user.id, username })
    .select('*')
    .maybeSingle();
  if(createError){ profileProblem = createError.message; return; }
  if(!created){ profileProblem = 'Запис профілю не створено. Перевір SQL-скрипт і RLS-політики.'; return; }
  ME = created;
}

function renderNav(){
  if(ME){
    $('navRight').innerHTML = `<span class="userlabel">@${esc(ME.username || 'user')}</span><button class="btn secondary small" onclick="go('dashboard')">Кабінет</button><button class="btn secondary small" onclick="logout()">Вийти</button>`;
  } else if(AUTH_USER){
    $('navRight').innerHTML = `<button class="btn secondary small" onclick="logout()">Вийти</button>`;
  } else {
    $('navRight').innerHTML = `<button class="btn" onclick="go('login')">Увійти</button>`;
  }
}

function clearRecoveryFlag(){
  recoveryMode = false;
  try { sessionStorage.removeItem(RECOVERY_FLAG_KEY); } catch(e) {}
}

async function render(){
  await refreshMe();
  let route = 'home';
  try { route = decodeURIComponent(location.hash.slice(1) || 'home'); } catch(e) { route = 'home'; }
  renderNav();

  if(!db){ renderSetup(); return; }

  if(recoveryMode){
    if(AUTH_USER){ renderPasswordReset(); return; }
    clearRecoveryFlag();
  }

  if(AUTH_USER && !ME){ renderProfileMissing(); return; }

  if(route === 'login'){
    if(ME){ go('dashboard'); return; }
    renderAuth();
    return;
  }
  if(route === 'dashboard'){ await renderDashboard(); return; }
  if(route.startsWith('stream/')){ await renderStream(route.slice(7)); return; }
  await renderHome();
}

function renderSetup(){
  if(configured){
    $('app').innerHTML = `<section class="auth-wrap card"><div class="eyebrow">Помилка завантаження</div><h1 style="font-size:36px;letter-spacing:-2px">NEO<span class="gradient"> Stream</span></h1><p class="muted">Не вдалося завантажити бібліотеку Supabase з CDN. Перевір інтернет і онови сторінку.</p><div class="notice">Сайт використовує cdn.jsdelivr.net для supabase-js. Якщо мережа блокує цей домен, завантаж бібліотеку локально або зміни CDN.</div></section>`;
    return;
  }
  $('app').innerHTML = `<section class="auth-wrap card"><div class="eyebrow"><i class="pulse"></i> Налаштування платформи</div><h1 style="font-size:38px;letter-spacing:-2px">NEO<span class="gradient"> Stream</span></h1><p class="muted">Інтерфейс готовий. Щоб під'єднати базу даних, відкрий <b>index.html</b> і заповни два значення на початку скрипта: <b>SUPABASE_URL</b> та <b>SUPABASE_ANON_KEY</b>.</p><label class="label">Supabase Project URL</label><input class="field" readonly value="https://your-project.supabase.co"><label class="label">Supabase anon / publishable key</label><input class="field" readonly value="Твій публічний ключ із Supabase"><div class="notice">Використовуй лише anon/publishable key. Не додавай service_role key у HTML. Перед запуском налаштуй RLS-політики в Supabase (див. supabase-setup.sql).</div></section>`;
}

async function renderHome(){
  const { data: streamers, error } = await db.from('profiles')
    .select('*')
    .eq('banned', false)
    .order('is_live', { ascending: false })
    .order('total_donated', { ascending: false })
    .limit(60);

  if(error){
    $('app').innerHTML = `<div class="card"><h2>Не вдалося завантажити стрімерів</h2><p class="muted">${esc(error.message)}</p></div>`;
    return;
  }

  const list = streamers || [];
  const live = list.filter(s => s.is_live);
  const featured = live[0] || list[0] || null;
  onlyLive = false;

  $('app').innerHTML = `
    <section class="neo-welcome">
      <div class="neo-welcome-copy">
        <span class="neo-kicker"><i class="pulse"></i> NEO STREAMING COMMUNITY</span>
        <h1>Дивись. Спілкуйся.<br><span class="gradient">Будь у грі.</span></h1>
        <p>Відкривай трансляції, знаходь улюблених авторів і підтримуй їх на NEO Stream.</p>
        <div class="hero-actions">
          <button class="btn" onclick="document.getElementById('channels').scrollIntoView({behavior:'smooth'})">Знайти трансляцію ↗</button>
          <button class="btn secondary" onclick="go('${ME ? 'dashboard' : 'login'}')">${ME ? 'Мій кабінет' : 'Стати стрімером'}</button>
        </div>
        <div class="neo-live-count"><span class="neo-live-dot"></span><b>${live.length}</b> активних трансляцій <span>·</span> <b>${list.length}</b> каналів</div>
      </div>
      <div class="neo-featured">
        <div class="neo-featured-top"><span class="neo-live-pill">● ${featured && featured.is_live ? 'LIVE ЗАРАЗ' : 'NEO FEATURED'}</span><span class="neo-featured-viewers">✦ NEO COMMUNITY</span></div>
        <div class="neo-featured-art">
          <div class="neo-game-symbol">🎮</div>
          <div class="neo-featured-caption">
            <small>${featured ? esc(featured.game || 'LIVE STREAM') : 'ТВОЯ НАСТУПНА ТРАНСЛЯЦІЯ'}</small>
            <b>${featured ? esc(featured.stream_title || ('Ефір @' + featured.username)) : 'Твоя сцена починається тут'}</b>
            <span>${featured ? '@' + esc(featured.username) : 'Зареєструйся та створи свій канал'}</span>
          </div>
          ${featured ? `<button class="neo-play" aria-label="Відкрити канал" onclick="go('stream/${encodeURIComponent(featured.id)}')">▶</button>` : `<button class="neo-play" aria-label="Створити канал" onclick="go('login')">▶</button>`}
        </div>
        <div class="neo-featured-bottom"><span>NEO STREAM <b>● COMMUNITY LIVE</b></span><span>СТВОРЮЙ СВОЮ ІСТОРІЮ</span></div>
      </div>
    </section>

    <section class="neo-live-layout">
      <div class="neo-main-column">
        <div class="neo-section-title"><div><span class="neo-kicker">ЗАРАЗ В ЕФІРІ</span><h2>Популярні стрімери</h2><p>Канали, які зараз дивляться</p></div><span class="neo-count">${live.length} LIVE</span></div>
        <div class="neo-people-row">
          ${live.length ? live.slice(0,8).map(s => `<button class="neo-person" onclick="go('stream/${encodeURIComponent(s.id)}')" title="@${esc(s.username)}"><span class="neo-person-avatar">${esc(String(s.username || 'N').slice(0,1).toUpperCase())}</span><b>@${esc(s.username)}</b><i></i></button>`).join('') : `<div class="neo-no-live">Поки немає активних ефірів — переглянь канали нижче.</div>`}
        </div>
        <div class="neo-section-title neo-recommend-title" id="channels"><div><span class="neo-kicker">ВИБІР NEO</span><h2>Рекомендовано для тебе</h2><p>Знайди наступний улюблений канал</p></div><span class="neo-count">${list.length} КАНАЛІВ</span></div>
        <div class="tools neo-tools"><input class="field search" id="search" placeholder="⌕  Пошук стрімера, гри або каналу…" oninput="filterCards()"><button class="btn secondary small" id="filterBtn" onclick="toggleLiveFilter()">Усі канали</button></div>
        <div class="cards neo-cards" id="streamCards">${list.length ? list.map(streamCard).join('') : '<div class="empty">Поки немає каналів. Стань першим стрімером!</div>'}</div>
      </div>
      <aside class="neo-chat-card">
        <div class="neo-chat-head"><div><span class="neo-kicker">COMMUNITY</span><h3>Live chat room</h3></div><span class="neo-online"><i></i> ONLINE</span></div>
        <div class="neo-chat-messages">
          <div class="neo-chat-message"><span class="neo-chat-avatar">🎧</span><div><b>NEO Community</b><p>Вітаємо на NEO Stream! 👋</p></div></div>
          <div class="neo-chat-message"><span class="neo-chat-avatar">🕹️</span><div><b>GameFan</b><p>Хто зараз у ефірі?</p></div></div>
          <div class="neo-chat-message"><span class="neo-chat-avatar">✨</span><div><b>StreamLover</b><p>Знайшов тут класні канали!</p></div></div>
          <div class="neo-chat-message"><span class="neo-chat-avatar">🚀</span><div><b>NEO Bot</b><p>Обирай трансляцію та приєднуйся до спільноти.</p></div></div>
        </div>
        <div class="neo-chat-compose"><span>✦</span><input aria-label="Повідомлення" placeholder="Чат скоро тут..." disabled><button disabled>➤</button></div>
        <div class="neo-chat-note">Демо-чат · реальні повідомлення поки не підключені</div>
      </aside>
    </section>`;
}

function streamCard(s){
  const coverUrl = profileMediaUrl(s.cover_path);
  const avatarUrl = profileMediaUrl(s.avatar_path);
  return `<article class="card stream-card" data-search="${esc([s.username, s.game, s.stream_title].filter(Boolean).join(' ').toLowerCase())}" onclick="go('stream/${encodeURIComponent(s.id)}')">
    <div class="cover">🎮${coverUrl ? `<img class="cover-img" loading="lazy" src="${esc(coverUrl)}" alt="" onerror="this.style.display='none'">` : ''}${s.is_live ? '<span class="live">● LIVE</span>' : '<span class="tag" style="position:absolute;top:11px;left:11px">OFFLINE</span>'}</div>
    <div class="streamer-row"><div class="avatar"><span>${esc(String(s.username || 'N').slice(0, 1).toUpperCase())}</span>${avatarUrl ? `<img loading="lazy" src="${esc(avatarUrl)}" alt="" onerror="this.style.display='none'">` : ''}</div><div><b>@${esc(s.username)}</b><small>${esc(s.game || 'Категорію не вказано')}</small></div></div>
    <div class="stream-title">${esc(s.stream_title || 'Без назви')}</div>
    <div class="meta"><span>${s.is_live ? 'Зараз у прямому ефірі' : 'Канал стрімера'}</span><span class="amount">${money(s.total_donated)}</span></div>
  </article>`;
}

function supportFeedItem(d){
  const imageUrl = mediaUrl(d.image_path);
  const audioUrl = mediaUrl(d.audio_path);
  const donor = d.donor_name || 'Глядач';
  return `<article class="feed-item">
    <div class="streamer-row"><div class="avatar">${esc(String(donor).slice(0, 1).toUpperCase())}</div><div><b>${esc(donor)}</b><small>${money(d.amount)} · ${new Date(d.created_at).toLocaleDateString('uk-UA')}</small></div></div>
    ${d.message ? `<p class="feed-text">${esc(d.message)}</p>` : ''}
    ${imageUrl ? `<img class="feed-media" loading="lazy" src="${esc(imageUrl)}" alt="Зображення від ${esc(donor)}" onerror="this.style.display='none'">` : ''}
    ${audioUrl ? `<audio class="feed-audio" controls preload="none" src="${esc(audioUrl)}"></audio>` : ''}
  </article>`;
}

function supportMediaCell(d){
  const imageUrl = mediaUrl(d.image_path);
  const audioUrl = mediaUrl(d.audio_path);
  const image = imageUrl ? `<a href="${esc(imageUrl)}" target="_blank" rel="noopener"><img class="dash-thumb" loading="lazy" src="${esc(imageUrl)}" alt="Зображення" onerror="this.style.display='none'"></a>` : '';
  const audio = audioUrl ? `<audio class="dash-audio" controls preload="none" src="${esc(audioUrl)}"></audio>` : '';
  return image || audio ? `<div class="dash-media">${image}${audio}</div>` : '—';
}

function renderDashboardAnalytics(rows){
  if(!rows.length){
    return '<section class="card"><h2>Аналітика підтримок</h2><div class="empty">Ще немає даних для аналітики.</div></section>';
  }

  const total = rows.reduce((sum, d) => sum + (Number(d.amount) || 0), 0);
  const average = total / rows.length;

  const supporters = new Map();
  for(const d of rows){
    const displayName = String(d.donor_name || 'Глядач').trim() || 'Глядач';
    const key = displayName.toLowerCase();
    const item = supporters.get(key) || { name: displayName, total: 0, count: 0 };
    item.total += Number(d.amount) || 0;
    item.count += 1;
    supporters.set(key, item);
  }
  const top = [...supporters.values()].sort((a, b) => b.total - a.total).slice(0, 5);

  const days = [];
  const today = new Date();
  for(let i = 6; i >= 0; i--){
    const day = new Date(today.getFullYear(), today.getMonth(), today.getDate() - i);
    days.push({
      key: localDateKey(day),
      label: day.toLocaleDateString('uk-UA', { weekday: 'short' }),
      total: 0
    });
  }
  const dayMap = new Map(days.map(d => [d.key, d]));
  for(const d of rows){
    const created = new Date(d.created_at);
    if(Number.isNaN(created.getTime())) continue;
    const bucket = dayMap.get(localDateKey(created));
    if(bucket) bucket.total += Number(d.amount) || 0;
  }
  const maxDay = Math.max(1, ...days.map(d => d.total));

  return `<section class="card"><h2>Аналітика підтримок</h2><p class="muted">За останніми ${rows.length} записами. Діаграма — суми за останні 7 днів.</p>
    <div class="stats"><div class="stat"><b>${money(total)}</b><span>Загалом</span></div><div class="stat"><b>${rows.length}</b><span>Підтримок</span></div><div class="stat"><b>${money(Math.round(average))}</b><span>Середній чек</span></div></div>
    <div class="chart">${days.map(day => `<div class="chart-day"><div class="chart-track"><div class="chart-bar" style="height:${Math.max(3, Math.round(day.total / maxDay * 100))}%" title="${esc(money(day.total))}"></div></div><span>${esc(day.label)}</span></div>`).join('')}</div>
    ${top.length ? `<h2 style="margin:24px 0 10px;font-size:16px">Топ підтримки</h2><div class="table-wrap"><table><thead><tr><th>Глядач</th><th>Сума</th><th>Разів</th></tr></thead><tbody>${top.map(x => `<tr><td>${esc(x.name)}</td><td class="amount">${money(x.total)}</td><td>${x.count}</td></tr>`).join('')}</tbody></table></div>` : ''}
  </section>`;
}

function filterCards(){
  const query = ($('search')?.value || '').toLowerCase();
  document.querySelectorAll('.stream-card').forEach(el => {
    const matchesQuery = (el.dataset.search || '').includes(query);
    const matchesLive = !onlyLive || !!el.querySelector('.live');
    el.style.display = matchesQuery && matchesLive ? '' : 'none';
  });
}

function toggleLiveFilter(){
  onlyLive = !onlyLive;
  const button = $('filterBtn');
  if(button) button.textContent = onlyLive ? '● Лише LIVE' : 'Усі канали';
  filterCards();
}

function renderAuth(){
  $('app').innerHTML = `<section class="auth-wrap card"><div style="text-align:center;margin-bottom:22px"><div class="eyebrow">NEO COMMUNITY</div><h1 style="font-size:38px;letter-spacing:-2px">Раді <span class="gradient">бачити.</span></h1><p class="muted">Увійди або створи свій канал.</p></div>
    <div class="tabs"><button id="loginTab" class="active" onclick="switchAuth('login')">Вхід</button><button id="regTab" onclick="switchAuth('reg')">Реєстрація</button></div>
    <div id="loginForm"><label class="label">Email</label><input class="field" id="loginEmail" type="email" autocomplete="email" placeholder="you@email.com"><label class="label">Пароль</label><input class="field" id="loginPass" type="password" autocomplete="current-password" placeholder="Твій пароль"><button class="btn" id="loginBtn" style="width:100%;margin-top:20px" onclick="doLogin(this)">Увійти →</button><button class="btn secondary" id="forgotBtn" style="width:100%;margin-top:10px" onclick="sendPasswordReset(this)">Забув пароль?</button><div class="msg" id="loginMsg"></div></div>
    <div id="regForm" class="hidden"><label class="label">Нікнейм</label><input class="field" id="regName" maxlength="20" placeholder="NeoPlayer"><label class="label">Email</label><input class="field" id="regEmail" type="email" autocomplete="email" placeholder="you@email.com"><label class="label">Пароль (від 8 символів)</label><input class="field" id="regPass" type="password" autocomplete="new-password" placeholder="Створи надійний пароль"><button class="btn" id="regBtn" style="width:100%;margin-top:20px" onclick="doReg(this)">Створити акаунт →</button><div class="msg" id="regMsg"></div></div>
    <div class="notice">Створюй акаунт лише з дозволу батьків/опікунів, якщо цього вимагають правила сервісу у твоїй країні.</div></section>`;
}

function switchAuth(type){
  $('loginForm').classList.toggle('hidden', type !== 'login');
  $('regForm').classList.toggle('hidden', type !== 'reg');
  $('loginTab').classList.toggle('active', type === 'login');
  $('regTab').classList.toggle('active', type === 'reg');
}

function setMsg(id, text, bad = false){
  const el = $(id);
  if(!el) return;
  el.textContent = text;
  el.className = 'msg ' + (bad ? 'error' : 'ok');
}

async function sendPasswordReset(button){
  const email = $('loginEmail').value.trim();
  if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){
    setMsg('loginMsg', 'Введи коректний email у полі вище.', true);
    return;
  }
  if(button){ button.disabled = true; button.textContent = 'Надсилаємо…'; }
  try {
    const { error } = await db.auth.resetPasswordForEmail(email, { redirectTo: channelBase() });
    if(error){
      if(/user not found/i.test(error.message || '')) setMsg('loginMsg', 'Користувача з таким email не знайдено.', true);
      else setMsg('loginMsg', friendlyAuthError(error), true);
      return;
    }
    setMsg('loginMsg', 'Якщо такий email зареєстровано, ми надіслали лист для зміни пароля. Перевір пошту та спам.');
  } catch(e) {
    setMsg('loginMsg', 'Немає з\'єднання з сервером. Спробуй ще раз.', true);
  } finally {
    if(button){ button.disabled = false; button.textContent = 'Забув пароль?'; }
  }
}

function renderPasswordReset(){
  $('app').innerHTML = `<section class="auth-wrap card"><div style="text-align:center;margin-bottom:22px"><div class="eyebrow">NEO SECURITY</div><h1 style="font-size:38px;letter-spacing:-2px">Новий <span class="gradient">пароль</span></h1><p class="muted">Придумай новий пароль для свого акаунта.</p></div>
    <label class="label">Новий пароль (від 8 символів)</label><input class="field" id="resetPass" type="password" autocomplete="new-password" placeholder="Новий пароль">
    <label class="label">Повтори пароль</label><input class="field" id="resetPass2" type="password" autocomplete="new-password" placeholder="Ще раз">
    <button class="btn" id="resetBtn" style="width:100%;margin-top:20px" onclick="changePassword(this)">Зберегти пароль</button>
    <button class="btn secondary" style="width:100%;margin-top:10px" onclick="cancelPasswordReset()">Скасувати</button>
    <div class="msg" id="resetMsg"></div></section>`;
}

async function changePassword(button){
  const password = $('resetPass').value;
  const password2 = $('resetPass2').value;
  if(password.length < 8){
    setMsg('resetMsg', 'Пароль має містити щонайменше 8 символів.', true);
    return;
  }
  if(password !== password2){
    setMsg('resetMsg', 'Паролі не збігаються.', true);
    return;
  }
  if(button){ button.disabled = true; button.textContent = 'Зберігаємо…'; }
  try {
    const { error } = await db.auth.updateUser({ password });
    if(error){ setMsg('resetMsg', friendlyAuthError(error), true); return; }
    clearRecoveryFlag();
    toast('Пароль оновлено');
    go('dashboard');
  } catch(e) {
    setMsg('resetMsg', 'Немає з\'єднання з сервером. Спробуй ще раз.', true);
  } finally {
    if(button){ button.disabled = false; button.textContent = 'Зберегти пароль'; }
  }
}

async function cancelPasswordReset(){
  clearRecoveryFlag();
  try { await db.auth.signOut(); } catch(e) {}
  toast('Зміну пароля скасовано');
  go('home');
}

async function doLogin(button){
  const email = $('loginEmail').value.trim();
  const password = $('loginPass').value;
  if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){ setMsg('loginMsg', 'Введи коректний email.', true); return; }
  if(!password){ setMsg('loginMsg', 'Заповни email і пароль.', true); return; }

  if(button){ button.disabled = true; button.textContent = 'Входимо…'; }
  try {
    const { error } = await db.auth.signInWithPassword({ email, password });
    if(error){ setMsg('loginMsg', friendlyAuthError(error), true); return; }
    toast('Вхід виконано');
    go('dashboard');
  } catch(e) {
    setMsg('loginMsg', 'Немає з\'єднання з сервером. Спробуй ще раз.', true);
  } finally {
    if(button){ button.disabled = false; button.textContent = 'Увійти →'; }
  }
}

async function doReg(button){
  const username = $('regName').value.trim();
  const email = $('regEmail').value.trim();
  const password = $('regPass').value;
  if(!/^[a-zA-Z0-9_]{3,20}$/.test(username)){ setMsg('regMsg', 'Нік: 3–20 символів, латиниця, цифри або _.', true); return; }
  if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){ setMsg('regMsg', 'Введи коректний email.', true); return; }
  if(password.length < 8){ setMsg('regMsg', 'Перевір email і пароль (мінімум 8 символів).', true); return; }

  if(button){ button.disabled = true; button.textContent = 'Створюємо…'; }
  try {
    // Перевірка ніка. ILIKE тут — лише для звуження вибірки; точне порівняння нижче без урахування регістру.
    const { data: candidates } = await db.from('profiles').select('username').ilike('username', username);
    if((candidates || []).some(p => String(p.username || '').toLowerCase() === username.toLowerCase())){
      setMsg('regMsg', 'Цей нік уже зайнятий. Обери інший.', true);
      return;
    }

    const { data, error } = await db.auth.signUp({
      email,
      password,
      options: { data: { username }, emailRedirectTo: channelBase() }
    });
    if(error){ setMsg('regMsg', friendlyAuthError(error), true); return; }

    if(data.session){
      toast('Акаунт створено');
      go('dashboard');
    } else {
      setMsg('regMsg', 'Акаунт створено. Перевір пошту, підтвердь email за посиланням і повернись на сайт.');
    }
  } catch(e) {
    setMsg('regMsg', 'Немає з\'єднання з сервером. Спробуй ще раз.', true);
  } finally {
    if(button){ button.disabled = false; button.textContent = 'Створити акаунт →'; }
  }
}

async function logout(){
  if(db) await db.auth.signOut();
  ME = null;
  AUTH_USER = null;
  profileProblem = '';
  clearRecoveryFlag();
  toast('Ти вийшов з акаунта');
  go('home');
}

function renderProfileMissing(){
  $('app').innerHTML = `<section class="auth-wrap card"><div class="eyebrow">Потрібне налаштування</div><h1 style="font-size:34px;letter-spacing:-1.5px">Профіль <span class="gradient">не знайдено</span></h1><p class="muted">Ти успішно авторизований, але в таблиці <b>profiles</b> немає запису для цього акаунта. Виконай SQL-скрипт <b>supabase-setup.sql</b> в SQL Editor проєкту Supabase — він створить тригер для нових користувачів. Потім онови сторінку.</p><p class="muted">${esc(profileProblem || 'Причина невідома.')}</p><button class="btn" onclick="logout()">Вийти</button></section>`;
}

async function renderDashboard(){
  if(!ME){ go('login'); return; }
  if(ME.banned){
    $('app').innerHTML = '<div class="card"><h2>Доступ обмежено</h2><p class="muted">Цей акаунт тимчасово заблокований.</p></div>';
    return;
  }

  const { data: donations, error, count: donationCount } = await db.from('donations')
    .select('*', { count: 'exact' })
    .eq('streamer_id', ME.id)
    .order('created_at', { ascending: false })
    .limit(1000);
  if(error){
    $('app').innerHTML = `<div class="card"><h2>Помилка завантаження</h2><p class="muted">${esc(error.message)}</p></div>`;
    return;
  }

  const recent = donations || [];
  const adminHtml = ME.role === 'admin' ? await adminPanel() : '';
  const countLabel = donationCount === null || donationCount === undefined ? recent.length : donationCount;
  const analyticsHtml = renderDashboardAnalytics(recent);

  const avatarPreview = ME.avatar_path
    ? `<img class="profile-image-preview avatar-small" src="${esc(profileMediaUrl(ME.avatar_path))}" alt="Поточний аватар" onerror="this.style.display='none'">`
    : '';
  const coverPreview = ME.cover_path
    ? `<img class="profile-image-preview" src="${esc(profileMediaUrl(ME.cover_path))}" alt="Поточна обкладинка" onerror="this.style.display='none'">`
    : '';
  const profileMediaFields = `
    <label class="label" for="sAvatar">Аватар (необов'язково)</label>
    ${avatarPreview}
    <input class="field" id="sAvatar" type="file" accept=".png,.jpg,.jpeg,.webp,.gif,image/png,image/jpeg,image/webp,image/gif" onchange="updateProfileImageHints()" style="margin-top:10px">
    <div class="file-hint" id="avatarHint">PNG, JPG, WEBP або GIF · до 8 МБ. Зміни збережуться після «Зберегти зміни».</div>
    <label class="label" for="sCover">Обкладинка каналу (необов'язково)</label>
    ${coverPreview}
    <input class="field" id="sCover" type="file" accept=".png,.jpg,.jpeg,.webp,.gif,image/png,image/jpeg,image/webp,image/gif" onchange="updateProfileImageHints()" style="margin-top:10px">
    <div class="file-hint" id="coverHint">PNG, JPG, WEBP або GIF · до 8 МБ. Зміни збережуться після «Зберегти зміни».</div>`;

  $('app').innerHTML = `<div class="section-head"><div><div class="eyebrow">CREATOR STUDIO</div><h2 style="font-size:29px;margin-top:12px">Привіт, ${esc(ME.username)} 👋</h2><p>Керуй каналом і переглядай активність.</p></div><span class="tag">${ME.role === 'admin' ? 'ADMIN' : 'CREATOR'}</span></div>
  <div class="layout"><div class="stack"><section class="card"><h2>Налаштування каналу</h2>${profileMediaFields}<label class="label">Назва трансляції</label><input class="field" id="sTitle" maxlength="60" value="${esc(ME.stream_title || '')}"><label class="label">Категорія / гра</label><input class="field" id="sGame" maxlength="40" value="${esc(ME.game || '')}"><label class="label">Опис каналу</label><textarea class="field" id="sBio" maxlength="300">${esc(ME.bio || '')}</textarea><label class="label"><input type="checkbox" id="sLive" ${ME.is_live ? 'checked' : ''} style="width:auto;accent-color:#ec4899;margin-right:8px">Зараз у прямому ефірі</label><button class="btn" id="saveBtn" style="margin-top:15px" onclick="saveProfile(this)">Зберегти зміни</button></section>
  <section class="card"><h2>Останні підтримки</h2>${recent.length ? `<div class="table-wrap"><table class="dashboard-table"><thead><tr><th>Від кого</th><th>Сума</th><th>Повідомлення</th><th>Медіа</th><th>Дата</th></tr></thead><tbody>${recent.slice(0, 15).map(d => `<tr><td>${esc(d.donor_name)}</td><td class="amount">${money(d.amount)}</td><td>${esc(d.message || '—')}</td><td>${supportMediaCell(d)}</td><td>${new Date(d.created_at).toLocaleDateString('uk-UA')}</td></tr>`).join('')}</tbody></table></div>` : '<div class="empty">Поки немає записів підтримки.</div>'}</section>
  ${analyticsHtml}
  ${adminHtml}</div>
  <aside class="stack"><section class="card"><h2>Твій канал</h2><p class="muted">Поділися посиланням на публічну сторінку.</p><input class="field" id="channelLink" readonly value="${esc(channelBase() + '#stream/' + ME.id)}" style="margin:14px 0"><button class="btn secondary" style="width:100%" onclick="copyChannel()">Скопіювати посилання</button><div class="stats"><div class="stat"><b>${money(ME.total_donated)}</b><span>Зібрано</span></div><div class="stat"><b>${countLabel}</b><span>Записів</span></div><div class="stat"><b>${ME.is_live ? 'LIVE' : 'OFF'}</b><span>Статус</span></div></div></section>
  <section class="card"><h2>Порада для автора</h2><p class="muted">Додай чітку назву ефіру та категорію, щоб глядачам було легше знайти твій канал. Не публікуй особисті дані у відкритому профілі.</p></section></aside></div>`;
}

async function saveProfile(button){
  const patch = {
    stream_title: $('sTitle').value.trim(),
    game: $('sGame').value.trim(),
    bio: $('sBio').value.trim(),
    is_live: $('sLive').checked
  };
  const avatarFile = $('sAvatar')?.files?.[0] || null;
  const coverFile = $('sCover')?.files?.[0] || null;
  const avatarError = validateMediaFile(avatarFile, 'image');
  if(avatarError){ toast(avatarError); return; }
  const coverError = validateMediaFile(coverFile, 'image');
  if(coverError){ toast(coverError); return; }

  if(button){ button.disabled = true; button.textContent = 'Зберігаємо…'; }
  try {
    if(avatarFile){
      try { patch.avatar_path = await uploadProfileImage(avatarFile, 'avatar'); }
      catch(error){ toast(friendlyUploadError(error, 'image')); return; }
    }
    if(coverFile){
      try { patch.cover_path = await uploadProfileImage(coverFile, 'cover'); }
      catch(error){ toast(friendlyUploadError(error, 'image')); return; }
    }

    const { data, error } = await db.from('profiles')
      .update(patch)
      .eq('id', ME.id)
      .select('id')
      .maybeSingle();
    if(error){
      const setupHint = /avatar_path|cover_path|permission denied|row-level security/i.test(error.message || '')
        ? ' Перевір, чи виконано оновлений SQL-скрипт.'
        : '';
      toast('Не вдалося зберегти: ' + error.message + setupHint);
      return;
    }
    if(!data){ toast('Профіль не оновлено. Можливо, акаунт заблоковано або немає прав.'); return; }
    Object.assign(ME, patch);
    toast('Профіль оновлено');
    await renderDashboard();
  } catch(e) {
    toast('Помилка з\'єднання. Спробуй ще раз.');
  } finally {
    if(button){ button.disabled = false; button.textContent = 'Зберегти зміни'; }
  }
}

async function copyChannel(){
  const input = $('channelLink');
  try {
    await navigator.clipboard.writeText(input.value);
    toast('Посилання скопійовано');
  } catch(e) {
    input.focus();
    input.select();
    toast('Виділи посилання та скопіюй його');
  }
}

async function renderStream(id){
  releaseImagePreview();
  const { data: s, error } = await db.from('profiles')
    .select('*')
    .eq('id', id)
    .maybeSingle();

  if(error || !s || s.banned){
    $('app').innerHTML = '<div class="card"><h2>Канал недоступний</h2><p class="muted">Можливо, його не існує або він тимчасово прихований.</p></div>';
    return;
  }

  let supports = [];
  let supportsError = false;
  const { data: supportRows, error: supportQueryError } = await db.from('donations')
    .select('id,donor_name,amount,message,audio_path,image_path,created_at')
    .eq('streamer_id', s.id)
    .eq('has_media', true)
    .order('created_at', { ascending: false })
    .limit(20);
  if(supportQueryError) supportsError = true;
  else supports = supportRows || [];
  const feedHtml = supportsError
    ? '<div class="empty">Не вдалося завантажити медіа-підтримки. Перевір, чи виконано SQL-скрипт.</div>'
    : supports.length
      ? supports.map(supportFeedItem).join('')
      : '<div class="empty">Ще немає підтримок із музикою, зображеннями чи GIF.</div>';

  const coverHtml = s.cover_path
    ? `<div class="channel-cover"><img src="${esc(profileMediaUrl(s.cover_path))}" alt="Обкладинка каналу" onerror="this.parentElement.style.display='none'"></div>`
    : '';
  const avatarHtml = s.avatar_path
    ? `<img src="${esc(profileMediaUrl(s.avatar_path))}" alt="" onerror="this.style.display='none'">`
    : '';

  $('app').innerHTML = `<div class="section-head"><div><div class="eyebrow">${s.is_live ? '<i class="pulse"></i> ПРЯМИЙ ЕФІР' : 'CREATOR CHANNEL'}</div><h2 style="font-size:28px;margin-top:12px">@${esc(s.username)}</h2><p>${esc(s.stream_title || 'Канал NEO Stream')}</p></div><button class="btn secondary" onclick="go('home')">← Усі канали</button></div>
  ${coverHtml}
  <div class="layout"><div class="stack"><div class="screen"><div class="screen-content">${s.is_live ? '<span class="tag">● LIVE</span>' : '<span class="tag">OFFLINE</span>'}<div class="big-avatar"><span>🎮</span>${avatarHtml}</div><h2>${esc(s.stream_title || 'Трансляція')}</h2><p>${esc(s.game || 'Категорію не вказано')}</p><p>Відеопотік можна під'єднати через окремий стримінговий сервіс (Twitch, YouTube тощо).</p></div></div><section class="card"><h2>Про канал</h2><p class="muted">${esc(s.bio || 'Автор ще не додав опис.')}</p><div class="stats"><div class="stat"><b>${money(s.total_donated)}</b><span>Підтримка</span></div><div class="stat"><b>${s.is_live ? 'LIVE' : 'OFF'}</b><span>Статус</span></div><div class="stat"><b>NEO</b><span>Канал</span></div></div></section><section class="card"><h2>Підтримки з музикою, фото та GIF</h2><p class="muted">Останні підтримки, до яких глядачі додали музику, зображення чи GIF. Натисни ▶, щоб послухати музику.</p>${feedHtml}</section></div>
  <aside class="card"><h2>Підтримати автора</h2><p class="muted">Демонстраційна форма. Реальні платежі не підключені.</p><label class="label">Твоє ім'я</label><input class="field" id="dName" maxlength="30" placeholder="Глядач"><label class="label">Сума (₴)</label><input class="field" id="dAmount" type="number" min="10" max="500" step="10" placeholder="100"><label class="label">Повідомлення</label><textarea class="field" id="dMsg" maxlength="120" placeholder="Успіхів на стрімі!"></textarea>
  <label class="label" for="dAudio">Музика (необов'язково)</label><input class="field" id="dAudio" type="file" accept=".mp3,.wav,.ogg,.m4a,.aac,.webm,audio/mpeg,audio/wav,audio/ogg,audio/mp4,audio/aac,audio/webm" onchange="updateDonationFileHints()"><div class="file-hint" id="audioHint">MP3, WAV, OGG, M4A, AAC або WEBM · до 8 МБ</div>
  <label class="label" for="dImage">Картинка або GIF (необов'язково)</label><input class="field" id="dImage" type="file" accept=".png,.jpg,.jpeg,.webp,.gif,image/png,image/jpeg,image/webp,image/gif" onchange="updateDonationFileHints()"><div class="file-hint" id="imageHint">PNG, JPG, WEBP або GIF · до 8 МБ</div>
  <img class="media-preview hidden" id="imagePreview" alt="Прев'ю зображення">
  <button class="btn" id="supportBtn" style="width:100%;margin-top:17px" onclick="sendSupport('${s.id}', this)">Надіслати тестову підтримку</button><div class="notice">Ця версія не списує гроші. Для справжніх платежів потрібен платіжний провайдер, серверна перевірка платежу та відповідність віковим і місцевим вимогам.<br><br>Можна додати одну музику та одну картинку/GIF до 8 МБ. Якщо додати медіа, підтримка (ім'я, сума, повідомлення та файли) стане публічною на сторінці каналу.</div></aside></div>`;
}

async function sendSupport(streamerId, button){
  const name = ($('dName')?.value || '').trim() || 'Глядач';
  const amount = Number($('dAmount')?.value);
  const message = ($('dMsg')?.value || '').trim();
  const audioFile = $('dAudio')?.files?.[0] || null;
  const imageFile = $('dImage')?.files?.[0] || null;
  const hasMedia = !!(audioFile || imageFile);

  if(!Number.isInteger(amount) || amount < 10 || amount > 500){
    toast('Для демо введи цілу суму від 10 до 500 ₴');
    return;
  }
  if(name.length > 30){ toast('Ім\'я задовге (максимум 30 символів)'); return; }
  if(message.length > 120){ toast('Повідомлення задовге (максимум 120 символів)'); return; }

  const audioError = validateMediaFile(audioFile, 'audio');
  if(audioError){ toast(audioError); return; }
  const imageError = validateMediaFile(imageFile, 'image');
  if(imageError){ toast(imageError); return; }

  if(button){ button.disabled = true; button.textContent = hasMedia ? 'Завантажуємо…' : 'Надсилаємо…'; }
  try {
    // Це лише запис тестової події. Гроші не списуються.
    const payload = {
      streamer_id: streamerId,
      donor_name: name,
      amount,
      message
    };

    if(audioFile){
      try {
        payload.audio_path = await uploadDonationFile(audioFile, 'audio');
      } catch(error) {
        toast(friendlyUploadError(error, 'audio'));
        return;
      }
    }
    if(imageFile){
      try {
        payload.image_path = await uploadDonationFile(imageFile, 'image');
      } catch(error) {
        toast(friendlyUploadError(error, 'image'));
        return;
      }
    }
    if(button && hasMedia) button.textContent = 'Надсилаємо…';

    const { error } = await db.from('donations').insert(payload);
    if(error){
      const setupHint = /audio_path|image_path|has_media|permission denied|row-level security/i.test(error.message || '')
        ? ' Перевір, чи виконано оновлений SQL-скрипт.'
        : '';
      toast('Не вдалося зберегти: ' + error.message + setupHint);
      return;
    }
    toast(hasMedia ? 'Підтримку з медіа надіслано. Гроші не списувалися.' : 'Тестову підтримку записано. Гроші не списувалися.');
    await renderStream(streamerId);
  } catch(e) {
    toast('Помилка з\'єднання. Спробуй ще раз.');
  } finally {
    if(button){ button.disabled = false; button.textContent = 'Надіслати тестову підтримку'; }
  }
}

async function adminPanel(){
  // Важливо: цей блок — лише UI. Адмінські операції мають бути захищені RLS/сервером.
  const { data: users, error } = await db.from('profiles')
    .select('id,username,role,is_live,banned,total_donated')
    .order('created_at');
  if(error) return `<section class="card"><h2>Адмін-панель</h2><p class="muted">Немає доступу до списку користувачів.</p></section>`;

  const list = users || [];
  return `<section class="card"><h2>Адміністрування</h2><p class="muted">Огляд профілів. Зміна ролей і блокування тут навмисно не реалізовані на клієнті: їх треба робити через захищені серверні функції.</p>${list.length ? `<div class="table-wrap"><table><thead><tr><th>Користувач</th><th>Роль</th><th>Статус</th><th>Підтримка</th></tr></thead><tbody>${list.map(u => `<tr><td>@${esc(u.username)}</td><td>${esc(u.role || 'creator')}</td><td>${u.banned ? 'Обмежено' : u.is_live ? 'LIVE' : 'Активний'}</td><td>${money(u.total_donated)}</td></tr>`).join('')}</tbody></table></div>` : '<div class="empty">Ще немає користувачів.</div>'}</section>`;
}

if(db){
  db.auth.onAuthStateChange((event) => {
    if(event === 'PASSWORD_RECOVERY'){
      recoveryMode = true;
      try { sessionStorage.setItem(RECOVERY_FLAG_KEY, '1'); } catch(e) {}
      setTimeout(() => { render(); }, 0);
    }
  });
}

window.addEventListener('hashchange', render);
render();
</script>
</body>
</html>
