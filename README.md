# veloride_spb_to_sortavala
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ладожское кольцо — инфо и опрос</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
<style>
  :root{
    --forest: #1F3A2E;
    --forest-light: #2C4F3D;
    --cream: #F6F2E7;
    --lake: #3B6E8C;
    --amber: #C97A3D;
    --amber-light: #E3A36B;
    --ink: #21241F;
    --grey: #6B6960;
    --line: #D9D2C0;
    --card: #FFFEFA;
    --good: #4C7A55;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    font-family: 'Inter', -apple-system, sans-serif;
    background: var(--cream);
    color: var(--ink);
    line-height: 1.5;
    padding-bottom: 4rem;
  }
  @media (prefers-reduced-motion: reduce){ html{scroll-behavior:auto;} *{animation-duration:0.01ms !important; transition-duration:0.01ms !important;} }
 
  h1,h2,h3,.disp{ font-family: 'Fraunces', Georgia, serif; font-weight:600; letter-spacing:-0.01em; color: var(--forest); }
 
  a{ color: var(--lake); }
  :focus-visible{ outline: 2px solid var(--amber); outline-offset: 2px; }
 
  /* ---------- HERO ---------- */
  .hero{
    background: linear-gradient(165deg, var(--forest) 0%, var(--forest-light) 55%, #244538 100%);
    color: var(--cream);
    padding: 3.2rem 1.5rem 2.6rem;
    position: relative;
    overflow: hidden;
  }
  .hero::after{
    content:"";
    position:absolute; inset:0;
    background-image: radial-gradient(circle at 85% 20%, rgba(201,122,61,0.18), transparent 45%);
    pointer-events:none;
  }
  .hero-inner{ max-width: 880px; margin: 0 auto; position:relative; }
  .eyebrow{
    font-size: 12.5px; text-transform: uppercase; letter-spacing: 0.14em;
    color: var(--amber-light); font-weight:600; margin-bottom: 0.9rem;
    display:flex; align-items:center; gap:0.5rem;
  }
  .eyebrow::before{ content:""; width:18px; height:1px; background: var(--amber-light); display:inline-block; }
  .hero h1{ font-size: clamp(1.9rem, 5vw, 3rem); color: var(--cream); line-height:1.08; margin-bottom: 0.9rem; max-width: 14ch;}
  .hero p{ color: #D7DED2; font-size: 1.02rem; max-width: 46ch; }
  .hero-stats{ display:flex; gap: 1.9rem; margin-top: 1.8rem; flex-wrap: wrap; }
  .hero-stat .num{ font-family:'Fraunces',serif; font-size: 1.6rem; color: var(--cream); display:block; }
  .hero-stat .label{ font-size: 11.5px; text-transform:uppercase; letter-spacing:0.08em; color: #9FB3A4; }
 
  /* ---------- ROUTE STRIP (signature element) ---------- */
  .route-strip{ max-width: 880px; margin: -1.4rem auto 0; padding: 0 1.5rem; position:relative; z-index:2; }
  .strip-card{
    background: var(--card); border-radius: 14px; border:1px solid var(--line);
    box-shadow: 0 14px 30px -18px rgba(31,58,46,0.45);
    padding: 1.2rem 1.3rem 1.4rem;
  }
  .strip-bar{ display:flex; height: 10px; border-radius: 6px; overflow:hidden; margin: 0.9rem 0 0.7rem; }
  .seg{ position:relative; }
  .seg:not(:last-child){ border-right: 2px solid var(--cream); }
  .seg1{ background: var(--amber); }
  .seg2{ background: var(--lake); }
  .seg3{ background: var(--lake); opacity:0.7;}
  .seg4{ background: var(--amber); opacity:0.7;}
  .strip-days{ display:grid; grid-template-columns: repeat(4,1fr); gap:0.6rem; margin-top: 0.6rem;}
  .day-chip{ font-size: 12.5px; color: var(--grey); }
  .day-chip b{ display:block; color: var(--ink); font-size: 13.5px; font-weight:600; margin-bottom:1px;}
 
  /* ---------- SECTION ---------- */
  .section{ max-width: 880px; margin: 0 auto; padding: 3.2rem 1.5rem 0; }
  .section-head{ margin-bottom: 1.4rem; }
  .section-head .tag{ font-size:11.5px; text-transform:uppercase; letter-spacing:0.1em; color:var(--amber); font-weight:700; }
  .section-head h2{ font-size: clamp(1.4rem, 3vw, 1.85rem); margin-top:0.3rem;}
 
  /* ---------- INFO LIST ---------- */
  .info-grid{ display:grid; grid-template-columns: 1fr 1fr; gap: 0.9rem; }
  @media (max-width: 620px){ .info-grid{ grid-template-columns: 1fr; } }
  .info-card{
    background: var(--card); border:1px solid var(--line); border-radius: 12px;
    padding: 1rem 1.1rem;
  }
  .info-card h3{ font-size: 1rem; margin-bottom: 0.4rem; font-family:'Inter'; font-weight:600; color:var(--ink); }
  .info-card p, .info-card li{ font-size: 13.8px; color: var(--grey); }
  .info-card ul{ padding-left: 1.1rem; margin-top:0.3rem;}
  .pill{ display:inline-block; font-size:11px; font-weight:600; padding:2px 9px; border-radius:20px; margin-bottom:0.5rem;}
  .pill-night{ background:#EAE2F4; color:#5B3F8C;}
  .pill-warn{ background:#FBEBD8; color:#8A4F12;}
 
  /* ---------- ACCOMMODATION CARDS ---------- */
  .stay-card{
    background: var(--card); border:1px solid var(--line); border-radius: 14px;
    padding: 1.1rem 1.3rem; margin-bottom: 0.8rem;
    display:flex; justify-content:space-between; align-items:flex-start; gap:1rem; flex-wrap:wrap;
  }
  .stay-name{ font-weight:600; font-size:15px; }
  .stay-meta{ font-size:13px; color:var(--grey); margin-top:2px; }
  .stay-price{ font-family:'Fraunces',serif; font-size:1.25rem; color:var(--forest); white-space:nowrap; }
  .stay-price small{ font-family:'Inter'; font-size:11.5px; color:var(--grey); font-weight:500; display:block; }
 
  /* ---------- POLL ---------- */
  .poll-wrap{
    background: var(--forest); border-radius: 18px; padding: 2rem 1.6rem 2.2rem;
    color: var(--cream); margin-top: 1rem;
  }
  .poll-wrap .section-head .tag{ color: var(--amber-light); }
  .poll-wrap h2{ color: var(--cream); }
  .poll-sub{ color:#C7D2C5; font-size:14px; max-width: 50ch; margin-top:0.4rem; }
  .anon-note{
    display:flex; align-items:center; gap:0.5rem; margin-top:1rem; padding: 0.6rem 0.85rem;
    background: rgba(255,255,255,0.07); border:1px solid rgba(255,255,255,0.12); border-radius:10px;
    font-size: 12.5px; color:#C7D2C5;
  }
  .amount-row{ display:flex; gap:0.6rem; flex-wrap:wrap; margin: 1.3rem 0 1rem; }
  .amt-btn{
    background: rgba(255,255,255,0.06); border:1px solid rgba(255,255,255,0.2); color: var(--cream);
    padding: 0.55rem 1rem; border-radius: 999px; font-size: 13.5px; cursor:pointer; font-weight:500;
    transition: background 0.15s, border-color 0.15s;
  }
  .amt-btn:hover{ background: rgba(255,255,255,0.13); }
  .amt-btn.selected{ background: var(--amber); border-color: var(--amber); color: #2A1606; font-weight:700; }
  .custom-row{ display:flex; gap:0.6rem; align-items:center; margin-bottom:1.3rem; flex-wrap:wrap;}
  .custom-row input[type=number]{
    background: rgba(255,255,255,0.07); border:1px solid rgba(255,255,255,0.2); color:var(--cream);
    padding:0.55rem 0.8rem; border-radius:8px; font-size:14px; width:140px; font-family:'Inter';
  }
  .custom-row input::placeholder{ color:#9FB3A4; }
  .custom-row label{ font-size:13px; color:#C7D2C5;}
  .name-row{ margin-bottom: 1.4rem; }
  .name-row input[type=text]{
    background: rgba(255,255,255,0.07); border:1px solid rgba(255,255,255,0.2); color:var(--cream);
    padding:0.6rem 0.9rem; border-radius:8px; font-size:14px; width:100%; max-width:320px; font-family:'Inter';
  }
  .name-row .hint{ font-size:12px; color:#9FB3A4; margin-top:0.35rem; }
  .submit-btn{
    background: var(--amber); color:#2A1606; border:none; padding:0.75rem 1.6rem; border-radius:999px;
    font-size:14.5px; font-weight:700; cursor:pointer; font-family:'Inter';
    transition: transform 0.12s, background 0.15s;
  }
  .submit-btn:hover{ background: var(--amber-light); transform: translateY(-1px); }
  .submit-btn:disabled{ opacity:0.5; cursor:not-allowed; transform:none; }
  .status-msg{ font-size:13px; margin-top:0.8rem; color: #BFE3C6; min-height: 18px; }
 
  .results{ margin-top: 2rem; padding-top: 1.6rem; border-top: 1px solid rgba(255,255,255,0.15); }
  .results-head{ display:flex; justify-content:space-between; align-items:baseline; margin-bottom:1rem; flex-wrap:wrap; gap:0.5rem;}
  .results-head h3{ font-family:'Inter'; font-size:14px; text-transform:uppercase; letter-spacing:0.06em; color:#C7D2C5; font-weight:600;}
  .results-stats{ display:flex; gap:1.6rem; flex-wrap:wrap; margin-bottom:1.2rem;}
  .rstat .num{ font-family:'Fraunces',serif; font-size:1.5rem; color:var(--amber-light); }
  .rstat .label{ font-size:11px; color:#9FB3A4; text-transform:uppercase; letter-spacing:0.06em;}
  .bars{ display:flex; flex-direction:column; gap:0.55rem; }
  .bar-row{ display:flex; align-items:center; gap:0.7rem; font-size:12.5px; }
  .bar-label{ width:90px; flex-shrink:0; color:#C7D2C5; }
  .bar-track{ flex:1; height:9px; background:rgba(255,255,255,0.1); border-radius:5px; overflow:hidden;}
  .bar-fill{ height:100%; background: linear-gradient(90deg, var(--amber), var(--amber-light)); border-radius:5px; transition: width 0.5s ease; }
  .bar-count{ width:24px; text-align:right; color:#9FB3A4; flex-shrink:0; }
  .votes-list{ margin-top:1.4rem; font-size:12.5px; color:#9FB3A4; }
  .votes-list .who{ color:#C7D2C5; font-weight:500; }
 
  .footer-note{ max-width:880px; margin: 3rem auto 0; padding: 0 1.5rem; font-size:12.5px; color: var(--grey); text-align:center; }
 
  /* ---------- MAP ---------- */
  .map-card{
    background: var(--card); border:1px solid var(--line); border-radius: 14px;
    overflow: hidden;
  }
  #routeMap{ height: 440px; width: 100%; background: #E4DFCF; }
  .map-legend{ display:flex; gap:1.4rem; flex-wrap:wrap; padding: 0.9rem 1.2rem; border-top:1px solid var(--line); font-size:12.5px; color:var(--grey); }
  .map-legend-item{ display:flex; align-items:center; gap:0.45rem; }
  .map-legend-swatch{ width:18px; height:3px; border-radius:2px; display:inline-block; }
  .leaflet-popup-content{ font-family:'Inter'; font-size:13px; }
  @media (max-width: 620px){ #routeMap{ height: 340px; } }
</style>
</head>
<body>
 
<header class="hero">
  <div class="hero-inner">
    <div class="eyebrow">Велопоход · июль 2026</div>
    <h1>Ладожское кольцо: СПб — Сортавала — СПб</h1>
    <p>Вся информация о маршруте, ночёвках и дозаправках — в одном месте.</p>
    <div class="hero-stats">
      <div class="hero-stat"><span class="num">~590 км</span><span class="label">за 4 дня</span></div>
      <div class="hero-stat"><span class="num">6–10</span><span class="label">человек</span></div>
      <div class="hero-stat"><span class="num">3</span><span class="label">ночёвки</span></div>
    </div>
  </div>
</header>
 
<div class="route-strip">
  <div class="strip-card">
    <div class="disp" style="font-size:14px; font-weight:600;">Маршрут по дням</div>
    <div class="strip-bar">
      <div class="seg seg1" style="width:25%"></div>
      <div class="seg seg2" style="width:22%"></div>
      <div class="seg seg3" style="width:22%"></div>
      <div class="seg seg4" style="width:22%"></div>
    </div>
    <div class="strip-days">
      <div class="day-chip"><b>День 1 · 145 км</b>СПб → Приозерск<br>через Белоостров</div>
      <div class="day-chip"><b>День 2 · 130 км</b>Приозерск → Сортавала<br>через Заозёрное</div>
      <div class="day-chip"><b>День 3 · 130 км</b>Сортавала → Приозерск<br>по А-121</div>
      <div class="day-chip"><b>День 4 · 130 км</b>Приозерск → СПб<br>через Васкелово</div>
    </div>
  </div>
</div>
 
<section class="section">
  <div class="section-head">
    <div class="tag">Карта</div>
    <h2>Трек маршрута</h2>
  </div>
  <div class="map-card">
    <div id="routeMap"></div>
    <div class="map-legend">
      <div class="map-legend-item"><span class="map-legend-swatch" style="background:#C97A3D;"></span>Туда — 275 км</div>
      <div class="map-legend-item"><span class="map-legend-swatch" style="background:#3B6E8C;"></span>Обратно — 260 км</div>
      <div class="map-legend-item"><span class="map-legend-swatch" style="background:#1D9E75; border-radius:50%; width:9px; height:9px;"></span>🛒 магазины по пути</div>
      <div class="map-legend-item"><span class="map-legend-swatch" style="background:#534AB7; border-radius:50%; width:9px; height:9px;"></span>Ночёвки</div>
    </div>
  </div>
</section>
 
<section class="section">
  <div class="section-head">
    <div class="tag">Дозаправки</div>
    <h2>Где пополняем запасы по дням</h2>
  </div>
  <div class="info-grid">
    <div class="info-card">
      <h3>День 1 · СПб → Приозерск</h3>
      <ul>
        <li>Первомайское — Магнит, + заправки по дороге</li>
        <li>Мичуринское — кафе «Вкусик» + Пятёрочка</li>
        <li>Лосево — Пятёрочка + перекусить (кафе/шаурма)</li>
      </ul>
    </div>
    <div class="info-card">
      <h3>День 2 · Приозерск → Сортавала</h3>
      <ul>
        <li>Кузнечное — опционально, при необходимости</li>
        <li>Лахденпохья — Пятёрочка + еда</li>
      </ul>
    </div>
    <div class="info-card">
      <h3>День 3 · Сортавала → Приозерск</h3>
      <p>Та же схема в обратную сторону: Лахденпохья → Кузнечное (если нужно).</p>
    </div>
    <div class="info-card">
      <h3>День 4 · Приозерск → СПб</h3>
      <ul>
        <li>Лосево</li>
        <li>Агалатово — Пятёрочка + перекусить</li>
      </ul>
    </div>
  </div>
</section>
 
<section class="section">
  <div class="section-head">
    <div class="tag">Ночёвки</div>
    <h2>Где останавливаемся</h2>
    <p style="font-size:13.5px; color:var(--grey); margin-top:0.5rem;">Ночи 1–2 — только велосипедная группа (6 чел). На ночь 3 в Приозерске присоединяется машина сопровождения — вместе становится 10 человек.</p>
  </div>
 
  <div class="stay-card">
    <div>
      <span class="pill pill-night">Ночь 1 · 3→4 июля</span>
      <div class="stay-name">«Дача на Тихой», Приозерск</div>
      <div class="stay-meta">Бригадное пос., Хвойная ул. 23 · дом у реки, 40 м², 2 спальни, 4 кровати · баня, мангал, беседка, рыбалка с берега · только велосипедисты (6 чел)</div>
    </div>
    <div class="stay-price">2 000 ₽<small>с человека / сутки</small></div>
  </div>
 
  <div class="stay-card">
    <div>
      <span class="pill pill-night">Ночь 2 · 4→5 июля</span>
      <div class="stay-name">«Уютный домик», Сортавала</div>
      <div class="stay-meta">Калевальская ул. 20 · частный дом, 50 м², 1 спальня, 4 кровати · кухня-гостиная, 2 этажа · вокзал, магазины, аптека рядом · только велосипедисты (6 чел)</div>
    </div>
    <div class="stay-price">1 800 ₽<small>с человека / сутки</small></div>
  </div>
 
  <div class="stay-card">
    <div>
      <span class="pill pill-night">Ночь 3 · 5→6 июля</span>
      <div class="stay-name">«Ладожские дюны», Ларионово</div>
      <div class="stay-meta">СНТ Риф, территория 1 · дом 70 м², 3 спальни, 6+2 спальных мест, сауна включена · 20 мин от Ладоги, рядом тёплое Снетковское озеро · присоединяется машина сопровождения — все вместе (10 чел)</div>
    </div>
    <div class="stay-price">1 500 ₽<small>с человека / сутки</small></div>
  </div>
 
  <p style="font-size:13px; color:var(--grey); margin-top:0.6rem;">💡 Есть и более бюджетный вариант — снять квартиры посуточно вместо домов/гостевых, получится в районе <b>~1 000 ₽ с человека за ночь</b>. Можно держать в уме как запасной план, если нужно урезать бюджет.</p>
</section>
 
<section class="section">
  <div class="poll-wrap">
    <div class="section-head">
      <div class="tag">Опрос · анонимно</div>
      <h2>Сколько вы готовы отдать за жильё?</h2>
      <p class="poll-sub">Чтобы было понятно, на какую сумму ориентироваться — дешевле или дороже сейчас закладываем.</p>
    </div>
 
    <div style="margin-top:1.4rem;">
      <div class="amount-row" id="amountRow">
        <button class="amt-btn" data-amt="3000">до 3 000 ₽</button>
        <button class="amt-btn" data-amt="5500">5 000–6 000 ₽</button>
        <button class="amt-btn" data-amt="7000">больше 6 000 ₽</button>
      </div>
      <div class="name-row">
        <textarea id="commentInput" placeholder="Комментарий или предложение (необязательно)" rows="2" style="background: rgba(255,255,255,0.07); border:1px solid rgba(255,255,255,0.2); color:var(--cream); padding:0.6rem 0.9rem; border-radius:8px; font-size:14px; width:100%; max-width:420px; font-family:'Inter'; resize:vertical;"></textarea>
      </div>
      <button class="submit-btn" id="submitBtn">Отправить</button>
      <div class="status-msg" id="statusMsg"></div>
    </div>
 
    <div class="results" id="resultsBlock" style="display:none;">
      <div class="results-head">
        <h3>Результаты опроса</h3>
      </div>
      <div class="results-stats">
        <div class="rstat"><span class="num" id="rCount">0</span><span class="label">голосов</span></div>
      </div>
      <div class="bars" id="barsBlock"></div>
      <div class="votes-list" id="votesList"></div>
    </div>
  </div>
</section>
 
<p class="footer-note">Маршрут проверен по Strava heatmap. Обновляется по ходу подготовки к поездке.</p>
 
<script>
// ---------- ROUTE MAP ----------
const FORWARD_TRACK = [[60.06666,30.29885],[60.09321,30.25674],[60.12583,30.22786],[60.15588,30.19001],[60.17886,30.14472],[60.19343,30.07894],[60.19829,30.00784],[60.20829,29.94052],[60.23625,29.9018],[60.25676,29.84423],[60.2875,29.81012],[60.31234,29.79192],[60.34598,29.77402],[60.37081,29.75515],[60.39681,29.79596],[60.41533,29.84994],[60.43298,29.90459],[60.46526,29.89281],[60.49641,29.88294],[60.52557,29.85726],[60.55746,29.84079],[60.57065,29.8974],[60.57849,29.96299],[60.60389,30.00849],[60.61898,29.96337],[60.6355,29.98404],[60.65848,30.03192],[60.68284,29.99261],[60.71175,29.97507],[60.71425,30.0452],[60.73715,30.09667],[60.7662,30.13573],[60.80025,30.12735],[60.83519,30.12229],[60.86413,30.15898],[60.89948,30.15988],[60.93406,30.15588],[60.96429,30.19382],[60.99899,30.18276],[61.0214,30.13084],[61.05472,30.11171],[61.07229,30.05741],[61.0968,30.01243],[61.11156,29.96136],[61.13431,29.90597],[61.16057,29.86431],[61.18564,29.81433],[61.21566,29.7783],[61.24908,29.76025],[61.28327,29.7538],[61.3124,29.78892],[61.33567,29.84297],[61.36047,29.89254],[61.38306,29.94893],[61.41511,29.96275],[61.44726,29.99232],[61.48208,30.00799],[61.50712,30.05621],[61.51439,30.12316],[61.5215,30.19088],[61.54228,30.2449],[61.55001,30.30203],[61.57166,30.35336],[61.56609,30.42171],[61.58931,30.46589],[61.59619,30.53322],[61.62112,30.56605],[61.64876,30.5934],[61.661,30.65618],[61.69313,30.6755],[61.70466,30.69442]];
 
const BACK_TRACK = [[61.70084,30.68625],[61.67175,30.6541],[61.65499,30.61623],[61.64097,30.56261],[61.64604,30.50276],[61.63885,30.44903],[61.62499,30.40526],[61.59739,30.39212],[61.58383,30.44092],[61.56569,30.4191],[61.57189,30.35437],[61.55015,30.30736],[61.54331,30.25334],[61.52519,30.20124],[61.5164,30.14146],[61.51193,30.07668],[61.49415,30.01876],[61.46206,29.9995],[61.4312,29.97268],[61.39826,29.96719],[61.37466,29.92382],[61.34903,29.87954],[61.33067,29.82199],[61.30299,29.78527],[61.27582,29.75218],[61.24439,29.76708],[61.21157,29.77905],[61.18387,29.81769],[61.16035,29.86535],[61.13461,29.90474],[61.11369,29.95741],[61.09022,30.00239],[61.06787,30.05223],[61.05242,30.1075],[61.02225,30.12998],[61.00134,30.18148],[60.96824,30.19349],[60.9397,30.16104],[60.90755,30.15987],[60.87426,30.16246],[60.84429,30.13662],[60.81442,30.12628],[60.78132,30.13564],[60.75033,30.11974],[60.72796,30.07117],[60.71393,30.01643],[60.70104,29.97221],[60.67783,30.00887],[60.66625,30.05473],[60.66266,30.12198],[60.64055,30.16502],[60.60916,30.18504],[60.57818,30.17524],[60.54761,30.19272],[60.51723,30.19973],[60.48823,30.23188],[60.45567,30.2445],[60.42684,30.24584],[60.40209,30.27868],[60.36945,30.27947],[60.33722,30.2728],[60.30899,30.25211],[60.27821,30.2306],[60.24693,30.25016],[60.22001,30.28571],[60.1931,30.31235],[60.16563,30.3155],[60.14433,30.26865],[60.11469,30.26295],[60.08689,30.26129],[60.08138,30.26041]];
 
const STOPS = [
  { name: 'Старт — СПб', desc: 'Выезд через Белоостров', coord: [60.06666,30.29885], color: '#1F3A2E' },
  { name: 'Первомайское', desc: '🛒 Магнит + заправки, день 1', coord: [60.300,29.780], color: '#1D9E75' },
  { name: 'Мичуринское', desc: '🛒 кафе «Вкусик» + Пятёрочка, день 1', coord: [60.420,29.862], color: '#1D9E75' },
  { name: 'Лосево', desc: '🛒 Пятёрочка + еда, день 1 и день 4', coord: [60.749,29.913], color: '#1D9E75' },
  { name: 'Приозерск', desc: 'Ночь 1 · «Дача на Тихой»', coord: [61.0352,30.1144], color: '#534AB7' },
  { name: 'Кузнечное', desc: '🛒 опционально, дни 2–3', coord: [60.742,30.111], color: '#BA7517' },
  { name: 'Лахденпохья', desc: '🛒 Пятёрочка + еда, дни 2–3', coord: [61.5199,30.1974], color: '#1D9E75' },
  { name: 'Сортавала', desc: 'Ночь 2 · «Уютный домик»', coord: [61.7047,30.6944], color: '#534AB7' },
  { name: 'Ларионово', desc: 'Ночь 3 · «Ладожские дюны» (вся группа, 10 чел)', coord: [61.060,30.245], color: '#534AB7' },
  { name: 'Агалатово', desc: '🛒 Пятёрочка + еда, день 4', coord: [60.170,30.421], color: '#1D9E75' },
];
 
function initMap(){
  const map = L.map('routeMap', { scrollWheelZoom: false }).setView([61.0, 30.2], 8);
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; OpenStreetMap',
    maxZoom: 17
  }).addTo(map);
 
  L.polyline(FORWARD_TRACK, { color: '#C97A3D', weight: 4, opacity: 0.9 }).addTo(map);
  L.polyline(BACK_TRACK, { color: '#3B6E8C', weight: 4, opacity: 0.85, dashArray: '1,8', lineCap:'round' }).addTo(map);
 
  STOPS.forEach(s => {
    const marker = L.circleMarker(s.coord, {
      radius: 7, fillColor: s.color, color: '#FFFEFA', weight: 2, fillOpacity: 1
    }).addTo(map);
    marker.bindPopup(`<b>${s.name}</b><br>${s.desc}`);
  });
 
  const bounds = L.latLngBounds(FORWARD_TRACK.concat(BACK_TRACK));
  map.fitBounds(bounds, { padding: [24,24] });
}
 
if (typeof L !== 'undefined') {
  initMap();
} else {
  window.addEventListener('load', initMap);
}
 
// ---------- BUDGET POLL ----------
const STORAGE_KEY = 'ladoga-budget-votes';
let selectedAmt = null;
 
const amountRow = document.getElementById('amountRow');
const commentInput = document.getElementById('commentInput');
const submitBtn = document.getElementById('submitBtn');
const statusMsg = document.getElementById('statusMsg');
 
amountRow.querySelectorAll('.amt-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    amountRow.querySelectorAll('.amt-btn').forEach(b => b.classList.remove('selected'));
    btn.classList.add('selected');
    selectedAmt = Number(btn.dataset.amt);
  });
});
 
async function loadVotes() {
  try {
    const res = await window.storage.get(STORAGE_KEY, true);
    return res && res.value ? JSON.parse(res.value) : [];
  } catch (e) {
    return [];
  }
}
 
async function saveVotes(votes) {
  try {
    await window.storage.set(STORAGE_KEY, JSON.stringify(votes), true);
    return true;
  } catch (e) {
    return false;
  }
}
 
function renderResults(votes) {
  const block = document.getElementById('resultsBlock');
  if (!votes.length) { block.style.display = 'none'; return; }
  block.style.display = 'block';
 
  const amounts = votes.map(v => v.amount);
  document.getElementById('rCount').textContent = amounts.length;
 
  const buckets = [
    { label: 'до 3 тыс', min: 0, max: 3000 },
    { label: '5–6 тыс', min: 4000, max: 6000 },
    { label: 'больше 6 тыс', min: 6000, max: Infinity },
  ];
  const counts = buckets.map(b => amounts.filter(a => a > b.min - 0.01 && a <= b.max).length);
  const maxCount = Math.max(...counts, 1);
 
  const barsBlock = document.getElementById('barsBlock');
  barsBlock.innerHTML = buckets.map((b, i) => `
    <div class="bar-row">
      <div class="bar-label">${b.label}</div>
      <div class="bar-track"><div class="bar-fill" style="width:${(counts[i]/maxCount*100).toFixed(0)}%"></div></div>
      <div class="bar-count">${counts[i]}</div>
    </div>
  `).join('');
 
  const comments = votes.filter(v => v.comment && v.comment.trim());
  const votesList = document.getElementById('votesList');
  if (comments.length) {
    votesList.innerHTML = '<div style="margin-bottom:6px; color:#C7D2C5;">Комментарии:</div>' +
      comments.map(v => `<div style="margin-bottom:4px;">— ${escapeHtml(v.comment)}</div>`).join('');
  } else {
    votesList.innerHTML = '';
  }
}
 
function escapeHtml(str){
  const d = document.createElement('div');
  d.textContent = str;
  return d.innerHTML;
}
 
submitBtn.addEventListener('click', async () => {
  if (selectedAmt === null || isNaN(selectedAmt) || selectedAmt <= 0) {
    statusMsg.style.color = '#E3A36B';
    statusMsg.textContent = 'Выберите вариант суммы.';
    return;
  }
  submitBtn.disabled = true;
  statusMsg.style.color = '#BFE3C6';
  statusMsg.textContent = 'Отправляю...';
 
  const votes = await loadVotes();
  votes.push({ amount: selectedAmt, comment: commentInput.value.trim(), ts: Date.now() });
  const ok = await saveVotes(votes);
 
  if (ok) {
    statusMsg.textContent = '✓ Учтено, спасибо!';
    renderResults(votes);
  } else {
    statusMsg.style.color = '#E3A36B';
    statusMsg.textContent = 'Не удалось сохранить, попробуйте ещё раз.';
  }
  submitBtn.disabled = false;
});
 
// initial load
loadVotes().then(renderResults);
</script>
 
</body>
</html>
