<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#650c25" />
  <title>Merry Christmas, My Love ❤️</title>
  <style>
    :root {
      --wine: #4b071d;
      --red: #8f1238;
      --red-light: #b6254b;
      --gold: #f7d58a;
      --cream: #fff7e9;
      --green: #14513d;
      --text: #65253a;
    }

    * { box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      min-height: 100vh;
      overflow-x: hidden;
      color: var(--cream);
      font-family: Georgia, "Times New Roman", serif;
      background:
        radial-gradient(circle at 50% 35%, rgba(190, 35, 74, .72), transparent 42%),
        linear-gradient(145deg, #390516 0%, #710d2b 48%, #3e0619 100%);
    }

    button { font: inherit; }

    .snow-layer {
      position: fixed;
      inset: 0;
      z-index: 10;
      overflow: hidden;
      pointer-events: none;
    }

    .snowflake {
      position: absolute;
      top: -25px;
      color: rgba(255,255,255,.88);
      text-shadow: 0 0 8px rgba(255,255,255,.8);
      animation: snowFall linear infinite;
      user-select: none;
    }

    @keyframes snowFall {
      0% { transform: translate3d(0, -5vh, 0) rotate(0deg); opacity: 0; }
      12% { opacity: .9; }
      88% { opacity: .85; }
      100% { transform: translate3d(45px, 108vh, 0) rotate(300deg); opacity: 0; }
    }

    .hero {
      position: relative;
      z-index: 1;
      min-height: 100svh;
      padding: 28px 18px 34px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      isolation: isolate;
    }

    .hero::before,
    .hero::after {
      content: "";
      position: absolute;
      z-index: -1;
      width: 230px;
      height: 230px;
      border: 1px solid rgba(247,213,138,.17);
      border-radius: 50%;
      filter: blur(.2px);
    }
    .hero::before { top: 8%; left: -125px; }
    .hero::after { right: -125px; bottom: 8%; }

    .top-garland {
      position: absolute;
      top: 12px;
      left: 0;
      right: 0;
      display: flex;
      justify-content: space-between;
      padding: 0 18px;
      color: var(--gold);
      font-size: clamp(28px, 6vw, 54px);
      opacity: .88;
      pointer-events: none;
    }

    .eyebrow {
      margin: 18px 0 3px;
      color: #ffe6b4;
      letter-spacing: .28em;
      text-transform: uppercase;
      font: 600 11px/1.5 Arial, sans-serif;
    }

    .hero h1 {
      margin: 0;
      color: #ffe2a0;
      font-size: clamp(43px, 8vw, 76px);
      line-height: 1.03;
      font-weight: 500;
      text-shadow: 0 0 16px rgba(255,197,96,.38), 0 4px 22px rgba(0,0,0,.4);
    }

    .hero-subtitle {
      margin: 12px 0 0;
      color: #fff0d5;
      font: 15px/1.7 Arial, sans-serif;
      letter-spacing: .04em;
    }

    .tree-wrap {
      position: relative;
      width: min(86vw, 440px);
      margin: 2px auto -2px;
      filter: drop-shadow(0 18px 22px rgba(0,0,0,.25));
      animation: treeAppear 1.7s ease both;
    }

    @keyframes treeAppear {
      from { opacity: 0; transform: translateY(24px) scale(.94); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    .tree-svg { display: block; width: 100%; height: auto; overflow: visible; }

    .tree-star {
      transform-origin: 210px 48px;
      animation: starGlow 2.2s ease-in-out infinite;
    }

    @keyframes starGlow {
      0%, 100% { opacity: .9; filter: drop-shadow(0 0 7px #ffe18a); transform: scale(1); }
      50% { opacity: 1; filter: drop-shadow(0 0 20px #fff0b8); transform: scale(1.08); }
    }

    .bulb { animation: blink 1.8s ease-in-out infinite; transform-box: fill-box; transform-origin: center; }
    .bulb:nth-of-type(3n) { animation-delay: .5s; }
    .bulb:nth-of-type(4n) { animation-delay: 1s; }
    @keyframes blink { 0%, 100% { opacity: .55; } 50% { opacity: 1; filter: drop-shadow(0 0 6px currentColor); } }

    .gifts {
      display: flex;
      justify-content: center;
      align-items: end;
      gap: 9px;
      margin-top: -18px;
      position: relative;
      z-index: 2;
    }

    .gift {
      position: relative;
      width: 72px;
      height: 59px;
      border: 0;
      border-radius: 3px;
      cursor: pointer;
      color: #fff1d7;
      background: linear-gradient(135deg, #c62e4d, #82152d);
      box-shadow: 0 8px 16px rgba(0,0,0,.28), inset 0 2px 3px rgba(255,255,255,.2);
      transition: transform .2s ease, filter .2s ease;
    }
    .gift:hover, .gift:focus-visible { transform: translateY(-8px) rotate(-2deg); filter: brightness(1.12); outline: 2px solid #ffe1a0; outline-offset: 4px; }
    .gift::before { content: ""; position: absolute; top: 0; bottom: 0; left: 43%; width: 14%; background: #f5d28a; }
    .gift::after { content: ""; position: absolute; top: -12px; left: 27%; width: 46%; height: 15px; border: 5px solid #f5d28a; border-radius: 50% 50% 0 50%; transform: rotate(-8deg); }
    .gift .ribbon { position: absolute; top: 0; bottom: 0; left: 43%; width: 14%; background: #f5d28a; }
    .gift.small { width: 57px; height: 47px; background: linear-gradient(135deg, #e0b76e, #9a672c); }
    .gift.small::before, .gift.small .ribbon { background: #a92843; }
    .gift.small::after { border-color: #a92843; }
    .gift.tall { width: 81px; height: 70px; }

    .open-btn, .gold-btn {
      border: 1px solid rgba(255,230,174,.75);
      border-radius: 999px;
      padding: 13px 24px;
      color: #5c1028;
      background: linear-gradient(135deg, #ffe7ad, #dcae5b);
      box-shadow: 0 8px 22px rgba(0,0,0,.24), inset 0 1px rgba(255,255,255,.7);
      cursor: pointer;
      font: 700 14px/1.2 Arial, sans-serif;
      letter-spacing: .02em;
      transition: transform .2s ease, box-shadow .2s ease;
    }
    .open-btn { margin-top: 24px; }
    .open-btn:hover, .gold-btn:hover { transform: translateY(-3px); box-shadow: 0 12px 27px rgba(0,0,0,.28); }

    .hint {
      margin: 11px 0 0;
      color: rgba(255,239,216,.76);
      font: 11px/1.5 Arial, sans-serif;
      letter-spacing: .04em;
    }

    /* Modals / interactive pages */
    .overlay {
      position: fixed;
      inset: 0;
      z-index: 30;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 22px 14px;
      overflow-y: auto;
      background: rgba(25, 2, 10, .78);
      backdrop-filter: blur(8px);
    }
    .overlay.show { display: flex; animation: overlayIn .35s ease both; }
    @keyframes overlayIn { from { opacity: 0; } to { opacity: 1; } }

    .letter {
      position: relative;
      width: min(940px, 100%);
      padding: clamp(22px, 4vw, 42px);
      border: 1px solid #e7cda7;
      border-radius: 8px;
      color: var(--text);
      background:
        radial-gradient(circle at 10% 10%, rgba(230,190,135,.16), transparent 22%),
        linear-gradient(135deg, #fffaf0, #f6e7d5);
      box-shadow: 0 24px 70px rgba(0,0,0,.4);
    }
    .letter::before { content: "✦  ❄  ✦"; position: absolute; top: 12px; left: 17px; color: #bd8c53; letter-spacing: .4em; font-size: 14px; }
    .close-btn {
      position: absolute;
      top: 12px;
      right: 13px;
      width: 36px;
      height: 36px;
      border: 1px solid rgba(115,49,66,.18);
      border-radius: 50%;
      color: #793449;
      background: rgba(255,255,255,.7);
      cursor: pointer;
      font-size: 21px;
      line-height: 1;
    }
    .letter-heading { margin: 15px 0 20px; text-align: center; color: #8c233f; }
    .letter-heading .small-title { font: 700 10px Arial, sans-serif; letter-spacing: .3em; text-transform: uppercase; color: #b17a50; }
    .letter-heading h2 { margin: 7px 0 0; font-size: clamp(27px, 5vw, 39px); font-weight: 500; }
    .letter-grid { display: grid; grid-template-columns: .9fr 1.1fr; gap: 26px; align-items: center; }
    .memory-pictures { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .polaroid {
      margin: 0;
      padding: 8px 8px 15px;
      background: #fff;
      box-shadow: 0 5px 16px rgba(80,36,38,.16);
      transform: rotate(-3deg);
    }
    .polaroid:nth-child(2) { transform: rotate(3deg); margin-top: 20px; }
    .polaroid img { display: block; width: 100%; height: 190px; object-fit: cover; background: #f1d6d7; }
    .polaroid figcaption { padding-top: 9px; text-align: center; font: italic 14px Georgia, serif; color: #875063; }
    .letter-copy {
    font-family: "Segoe UI", Tahoma, Arial, sans-serif;
    font-size: 16px;
    font-weight: 400;
    line-height: 1.9;
    color: #704050;
    letter-spacing: 0;
    word-spacing: normal;
}
    .letter-copy p { margin: 0 0 13px; }
    .letter-copy .signature { margin-top: 18px; color: #a52d50; font-size: 22px; font-style: italic; }
    .letter-actions { display: flex; justify-content: center; gap: 12px; flex-wrap: wrap; margin-top: 24px; }
    .soft-btn {
      border: 1px solid #c18a77;
      border-radius: 999px;
      padding: 12px 20px;
      color: #81364b;
      background: rgba(255,255,255,.55);
      cursor: pointer;
      font: 700 13px Arial, sans-serif;
    }

    .gallery-overlay { background: rgba(30,2,12,.91); }
    .gallery-page {
      position: relative;
      width: min(1050px, 100%);
      min-height: min(760px, 90vh);
      padding: 42px 25px 35px;
      border: 1px solid rgba(255,223,169,.55);
      border-radius: 12px;
      overflow: hidden;
      background:
        radial-gradient(circle at 50% 0%, rgba(194,39,71,.8), transparent 55%),
        linear-gradient(145deg, #a41439, #5d0b27 65%, #390518);
      box-shadow: 0 24px 70px rgba(0,0,0,.45);
    }
    .wall-words { position: absolute; inset: 0; display: grid; grid-template-columns: repeat(3, 1fr); align-content: space-around; gap: 25px; padding: 25px; pointer-events: none; opacity: .19; transform: rotate(-8deg) scale(1.15); }
    .wall-words span { color: #fff0d9; font: 700 17px Arial, sans-serif; white-space: nowrap; }
    .gallery-content { position: relative; z-index: 1; }
    .gallery-title { margin: 0 0 7px; color: #ffe1a0; text-align: center; font-size: clamp(30px, 5vw, 46px); font-weight: 500; text-shadow: 0 2px 12px rgba(0,0,0,.3); }
    .gallery-subtitle { margin: 0 0 28px; color: #ffe9d3; text-align: center; font: 13px Arial, sans-serif; letter-spacing: .12em; }
    .gallery-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 18px; align-items: start; }
    .gallery-card {
      padding: 9px 9px 14px;
      color: #704255;
      background: #fff8ed;
      box-shadow: 0 12px 26px rgba(0,0,0,.3);
      transform: rotate(-2deg);
    }
    .gallery-card:nth-child(2n) { transform: rotate(2.5deg) translateY(13px); }
    .gallery-card:nth-child(3n) { transform: rotate(-1deg) translateY(5px); }
    .gallery-card img { width: 100%; height: 205px; object-fit: cover; display: block; background: #e7c7c9; }
    .gallery-card p { margin: 9px 2px 0; text-align: center; font: italic 14px Georgia, serif; }
    .gallery-card.optional { display: none; }
    .gallery-close { display: block; margin: 35px auto 0; }

    @media (max-width: 700px) {
      .hero { min-height: 100svh; padding-top: 52px; }
      .tree-wrap { width: min(92vw, 390px); }
      .gifts { margin-top: -10px; }
      .gift { width: 61px; height: 51px; }
      .gift.tall { width: 70px; height: 60px; }
      .letter-grid { grid-template-columns: 1fr; gap: 20px; }
      .memory-pictures { max-width: 420px; margin: auto; }
      .polaroid img { height: 165px; }
      .letter-copy { font-size: 15px; }
      .gallery-page { padding: 48px 14px 25px; }
      .gallery-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
      .gallery-card img { height: 150px; }
      .gallery-card p { font-size: 12px; }
    }

    @media (max-width: 390px) {
      .hero h1 { font-size: 42px; }
      .hero-subtitle { font-size: 13px; }
      .gift { width: 53px; height: 46px; }
      .gift.tall { width: 63px; height: 55px; }
      .gallery-grid { grid-template-columns: 1fr 1fr; }
      .gallery-card img { height: 125px; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; scroll-behavior: auto !important; }
    }
  </style>
</head>
<body>
  <div class="snow-layer" id="snowLayer" aria-hidden="true"></div>

  <!-- Màn hình mở đầu: cây thông, tuyết rơi và những hộp quà -->
  <main class="hero">
    <div class="top-garland" aria-hidden="true"><span>🌿 ✨</span><span>✨ 🌿</span></div>
    <p class="eyebrow">A little Christmas surprise for you</p>
    <h1>Merry Christmas</h1>
    <p class="hero-subtitle">Giáng sinh an lành · Ấm áp · Ngập tràn yêu thương ❤️</p>

    <div class="tree-wrap">
      <svg class="tree-svg" viewBox="0 0 420 500" role="img" aria-label="Cây thông Noel trang trí đèn và quả châu">
        <defs>
          <linearGradient id="treeGreen" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#287653" />
            <stop offset=".5" stop-color="#14513d" />
            <stop offset="1" stop-color="#082f29" />
          </linearGradient>
          <linearGradient id="snow" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0" stop-color="#fffefa" />
            <stop offset="1" stop-color="#b7d8d0" />
          </linearGradient>
          <radialGradient id="goldOrb">
            <stop offset="0" stop-color="#fff2ba" />
            <stop offset=".55" stop-color="#f4ca70" />
            <stop offset="1" stop-color="#a76a2b" />
          </radialGradient>
          <filter id="softGlow"><feGaussianBlur stdDeviation="4" result="blur"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
        </defs>

        <!-- Ngôi sao trên đỉnh -->
        <g class="tree-star" filter="url(#softGlow)">
          <path d="M210 15 L220 39 L246 41 L226 57 L232 82 L210 68 L188 82 L194 57 L174 41 L200 39 Z" fill="#ffe49a" stroke="#fff5cb" stroke-width="2" />
          <circle cx="210" cy="49" r="7" fill="#fffdf0" />
        </g>

        <!-- Tán cây -->
        <path d="M210 77 L153 173 L177 169 L119 259 L151 253 L78 360 L342 360 L269 253 L301 259 L243 169 L267 173 Z" fill="url(#treeGreen)" stroke="#8db69a" stroke-width="2" />
        <path d="M210 91 L165 174 L189 170 L137 253 L169 249 L101 345" fill="none" stroke="url(#snow)" stroke-width="8" stroke-linecap="round" opacity=".88" />
        <path d="M210 91 L255 174 L231 170 L283 253 L251 249 L319 345" fill="none" stroke="url(#snow)" stroke-width="8" stroke-linecap="round" opacity=".88" />
        <path d="M177 169 Q210 189 243 169 M151 253 Q210 279 269 253 M105 345 Q210 380 315 345" fill="none" stroke="#d9eee4" stroke-width="5" stroke-linecap="round" opacity=".72" />

        <!-- Dây kim tuyến -->
        <path d="M174 158 C235 178 264 199 178 225 C112 247 153 276 254 296 C303 306 287 329 155 347" fill="none" stroke="#e9be66" stroke-width="5" stroke-linecap="round" opacity=".95" />
        <path d="M174 158 C235 178 264 199 178 225 C112 247 153 276 254 296 C303 306 287 329 155 347" fill="none" stroke="#fff0bc" stroke-width="1.5" stroke-dasharray="3 9" />

        <!-- Đèn nhấp nháy -->
        <g filter="url(#softGlow)">
          <circle class="bulb" cx="191" cy="130" r="4" fill="#ffe58d" />
          <circle class="bulb" cx="235" cy="183" r="4" fill="#ff6e72" />
          <circle class="bulb" cx="158" cy="220" r="4" fill="#fff2bc" />
          <circle class="bulb" cx="273" cy="264" r="4" fill="#ff6e72" />
          <circle class="bulb" cx="145" cy="287" r="4" fill="#ffe58d" />
          <circle class="bulb" cx="217" cy="318" r="4" fill="#fff2bc" />
          <circle class="bulb" cx="300" cy="330" r="4" fill="#ff6e72" />
          <circle class="bulb" cx="206" cy="220" r="4" fill="#ff6e72" />
        </g>

        <!-- Quả châu -->
        <g stroke="#f9e6b7" stroke-width="1.5">
          <circle cx="210" cy="154" r="8" fill="#c92e4b" />
          <circle cx="172" cy="194" r="7" fill="url(#goldOrb)" />
          <circle cx="245" cy="218" r="9" fill="#bd2948" />
          <circle cx="126" cy="277" r="8" fill="url(#goldOrb)" />
          <circle cx="291" cy="282" r="8" fill="#bd2948" />
          <circle cx="190" cy="280" r="9" fill="url(#goldOrb)" />
          <circle cx="245" cy="337" r="8" fill="#bd2948" />
          <circle cx="164" cy="330" r="7" fill="#e6b85e" />
        </g>

        <!-- Thân cây và nền tuyết -->
        <rect x="193" y="350" width="34" height="51" rx="4" fill="#704021" />
        <path d="M69 398 Q140 380 210 395 Q291 380 351 398 L368 421 L52 421 Z" fill="#e9f2e9" opacity=".96" />
        <path d="M95 405 Q165 392 211 405 Q274 393 328 405" fill="none" stroke="#fff" stroke-width="5" stroke-linecap="round" />
        <g fill="#fff8e5" opacity=".85">
          <circle cx="102" cy="390" r="3"/><circle cx="320" cy="388" r="4"/><circle cx="270" cy="405" r="2.5"/><circle cx="148" cy="401" r="2"/>
        </g>
      </svg>
    </div>

    <div class="gifts" aria-label="Những món quà Giáng sinh">
      <button class="gift small" type="button" aria-label="Mở món quà nhỏ" onclick="openLetter()"><span class="ribbon"></span></button>
      <button class="gift tall" type="button" aria-label="Mở món quà lớn" onclick="openLetter()"><span class="ribbon"></span></button>
      <button class="gift" type="button" aria-label="Mở món quà" onclick="openLetter()"><span class="ribbon"></span></button>
    </div>

    <button class="open-btn" type="button" onclick="openLetter()">🎁 MỞ MÓN QUÀ GIÁNG SINH</button>
    <p class="hint">Chạm vào hộp quà hoặc nút phía trên để mở bất ngờ nhé</p>
  </main>

  <!-- Lá thư xuất hiện khi nhấn vào món quà -->
  <section class="overlay" id="letterOverlay" role="dialog" aria-modal="true" aria-labelledby="letterTitle">
    <div class="letter">
      <button class="close-btn" type="button" aria-label="Đóng thư" onclick="closeLetter()">×</button>
      <header class="letter-heading">
        <div class="small-title">A little note for my favorite person</div>
        <h2 id="letterTitle">Một chút yêu thương đêm Noel 💗</h2>
      </header>

      <div class="letter-grid">
        <div class="memory-pictures">
          <figure class="polaroid">
            <img src="anh.jpg" alt="Ảnh của anh" />
            <figcaption>My favorite person</figcaption>
          </figure>
          <figure class="polaroid">
            <img src="em.jpg" alt="Ảnh của em" />
            <figcaption>My sweetest love</figcaption>
          </figure>
        </div>

        <div class="letter-copy">
    <p>
        Giữa hàng tỷ người trên thế giới, thật may mắn vì chúng mình
        đã tìm thấy nhau. Mong rằng chúng ta sẽ mãi mãi nắm tay nhau
        đi đến cuối đoạn đường đời. ❤️
    </p>

    <p>
        Chúc em một mùa Giáng Sinh thật ấm áp, bình an và ngập tràn
        niềm vui. Mong rằng những điều dịu dàng nhất sẽ đến với em,
        hôm nay và cả những ngày sau nữa.
    </p>

    <p>
        Dù đôi lúc chúng mình không thể ở cạnh nhau, anh vẫn luôn mong
        hai trái tim luôn hướng về nhau, cùng nhau đi qua mọi khoảng
        cách và chờ đón những mùa Noel thật hạnh phúc.

        Trong khoảng thời gian vừa rồi, dù có nhiều khó khăn,
        những giận hờn và những lúc không vui, đó thực sự là
        khoảng thời gian không dễ dàng với chúng mình, em ha.

        Nhưng anh tin rằng dù có khó khăn đến mấy, dù có ở cách xa,
        hai trái tim vẫn luôn hướng về nhau và cùng chung một nhịp đập.

        Anh yêu bé Tình của anh rất rất nhiều! ❤️❤️❤️
    </p>

    <p class="signature">
        Merry Christmas, my love! 🎄
    </p>
</div>
      </div>

      <div class="letter-actions">
        <button class="soft-btn" type="button" onclick="closeLetter()">Đóng lá thư</button>
        <button class="gold-btn" type="button" onclick="openGallery()">📸 Xem album của chúng mình</button>
      </div>
    </div>
  </section>

  <!-- Album ảnh kiểu scrapbook / polaroid giống phần cuối video -->
  <section class="overlay gallery-overlay" id="galleryOverlay" role="dialog" aria-modal="true" aria-labelledby="galleryTitle">
    <div class="gallery-page">
      <button class="close-btn" type="button" aria-label="Đóng album" onclick="closeGallery()">×</button>
      <div class="wall-words" aria-hidden="true">
        <span>Giáng sinh an lành</span><span>Merry Christmas</span><span>Yêu thương</span>
        <span>Noel thật ấm áp</span><span>My love</span><span>Hạnh phúc nhé</span>
        <span>Giáng sinh an lành</span><span>Merry Christmas</span><span>Ôm em thật lâu</span>
      </div>
      <div class="gallery-content">
        <h2 class="gallery-title" id="galleryTitle">Our Christmas Memories</h2>
        <p class="gallery-subtitle">NHỮNG KHOẢNH KHẮC MÌNH MUỐN GIỮ MÃI ❤️</p>

        <div class="gallery-grid">
          <figure class="gallery-card">
            <img src="anh1.jpg" alt="Kỷ niệm của anh" />
            <p>Một nửa yêu thương</p>
          </figure>
          <figure class="gallery-card">
            <img src="em1.jpg" alt="Kỷ niệm của em" />
            <p>Nụ cười anh thương</p>
          </figure>
          <figure class="gallery-card">
            <img src="anh2.jpg" alt="Kỷ niệm 3" />
            <p>Our little moment</p>
          </figure>
          <figure class="gallery-card">
            <img src="em2.jpg" alt="Kỷ niệm 4" />
            <p>Sweet memories</p>
          </figure>
          <figure class="gallery-card">
            <img src="anh3.jpg" alt="Kỷ niệm 5" />
            <p>Carrying love on shoulders</p>
          </figure>
          <figure class="gallery-card">
            <img src="em3.jpg" alt="Kỷ niệm 6" />
            <p>Forever us</p>
          </figure>
        </div>

        <button class="gold-btn gallery-close" type="button" onclick="closeGallery()">↩ Quay lại cây thông Noel</button>
      </div>
    </div>
  </section>

  <script>
    // Tạo tuyết rơi nhẹ nhàng trên toàn bộ trang.
    const snowLayer = document.getElementById("snowLayer");
    const snowSymbols = ["❄", "❅", "·", "✦"];

    function makeSnowflake() {
      const flake = document.createElement("span");
      flake.className = "snowflake";
      flake.textContent = snowSymbols[Math.floor(Math.random() * snowSymbols.length)];
      flake.style.left = Math.random() * 100 + "vw";
      flake.style.fontSize = (8 + Math.random() * 15) + "px";
      flake.style.opacity = (0.35 + Math.random() * 0.6).toString();
      flake.style.animationDuration = (7 + Math.random() * 9) + "s";
      flake.style.animationDelay = (Math.random() * 5) + "s";
      snowLayer.appendChild(flake);
      flake.addEventListener("animationend", () => flake.remove());
    }

    for (let i = 0; i < 48; i++) makeSnowflake();
    setInterval(makeSnowflake, 350);

    const letterOverlay = document.getElementById("letterOverlay");
    const galleryOverlay = document.getElementById("galleryOverlay");

    function openLetter() {
      letterOverlay.classList.add("show");
      document.body.style.overflow = "hidden";
    }

    function closeLetter() {
      letterOverlay.classList.remove("show");
      document.body.style.overflow = "";
    }

    function openGallery() {
      closeLetter();
      galleryOverlay.classList.add("show");
      document.body.style.overflow = "hidden";
    }

    function closeGallery() {
      galleryOverlay.classList.remove("show");
      document.body.style.overflow = "";
    }

    // Tự ẩn các khung ảnh bổ sung nếu bạn chưa upload ảnh tương ứng.
    document.querySelectorAll(".gallery-card.optional img").forEach((img) => {
      img.addEventListener("error", () => img.closest(".gallery-card").remove());
    });

    // Nhấn ra ngoài tấm thiệp để đóng.
    letterOverlay.addEventListener("click", (event) => {
      if (event.target === letterOverlay) closeLetter();
    });
    galleryOverlay.addEventListener("click", (event) => {
      if (event.target === galleryOverlay) closeGallery();
    });

    // Phím Escape để đóng cửa sổ đang mở.
    document.addEventListener("keydown", (event) => {
      if (event.key === "Escape") {
        closeLetter();
        closeGallery();
      }
    });
  </script>
</body>
</html>
