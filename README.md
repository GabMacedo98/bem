<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para Você 💕</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --rose: #c9717a;
    --rose-light: #f5e6e8;
    --rose-deep: #8b3a42;
    --gold: #c9a96e;
    --cream: #faf6f1;
    --dark: #2a1a1e;
    --text: #5c3d45;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--text);
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom Cursor */
  .cursor {
    width: 12px; height: 12px;
    background: var(--rose);
    border-radius: 50%;
    position: fixed;
    pointer-events: none;
    z-index: 9999;
    transform: translate(-50%,-50%);
    transition: transform 0.1s, width 0.2s, height 0.2s, opacity 0.2s;
    mix-blend-mode: multiply;
  }
  .cursor-trail {
    width: 30px; height: 30px;
    border: 1.5px solid var(--rose);
    border-radius: 50%;
    position: fixed;
    pointer-events: none;
    z-index: 9998;
    transform: translate(-50%,-50%);
    transition: all 0.15s ease;
    opacity: 0.5;
  }

  /* ─── HERO ─── */
  #hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
    background: linear-gradient(160deg, #fdf0f2 0%, #faf6f1 50%, #f0ece8 100%);
    overflow: hidden;
    text-align: center;
    padding: 2rem;
  }

  .petals-bg {
    position: absolute; inset: 0;
    pointer-events: none;
    overflow: hidden;
  }

  .petal {
    position: absolute;
    width: 8px; height: 12px;
    background: linear-gradient(135deg, #e8a0a8, #d4606c);
    border-radius: 50% 0 50% 0;
    opacity: 0;
    animation: fall linear infinite;
  }

  @keyframes fall {
    0%   { transform: translateY(-20px) rotate(0deg); opacity: 0.7; }
    100% { transform: translateY(110vh) rotate(720deg); opacity: 0; }
  }

  .hero-cross {
    font-size: 1.4rem;
    color: var(--gold);
    letter-spacing: 0.4em;
    text-transform: uppercase;
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 1s 0.3s forwards;
  }

  .hero-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3.5rem, 10vw, 8rem);
    font-weight: 300;
    line-height: 1;
    color: var(--dark);
    opacity: 0;
    animation: fadeUp 1.2s 0.5s forwards;
  }

  .hero-title em {
    display: block;
    color: var(--rose);
    font-style: italic;
    font-weight: 300;
  }

  .hero-subtitle {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1rem, 3vw, 1.4rem);
    font-style: italic;
    color: var(--rose-deep);
    max-width: 480px;
    margin: 1.5rem auto 2.5rem;
    line-height: 1.7;
    opacity: 0;
    animation: fadeUp 1s 0.9s forwards;
  }

  .scroll-cta {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    opacity: 0;
    animation: fadeUp 1s 1.3s forwards;
    cursor: pointer;
  }

  .scroll-cta span {
    font-size: 0.75rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--gold);
  }

  .scroll-line {
    width: 1px; height: 50px;
    background: linear-gradient(to bottom, var(--gold), transparent);
    animation: pulse-line 2s infinite;
  }

  @keyframes pulse-line {
    0%, 100% { transform: scaleY(1); opacity: 1; }
    50% { transform: scaleY(1.3); opacity: 0.5; }
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* ─── SECTIONS ─── */
  section {
    padding: 6rem 2rem;
    max-width: 1100px;
    margin: 0 auto;
  }

  .section-label {
    font-size: 0.7rem;
    letter-spacing: 0.4em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1rem;
    display: flex;
    align-items: center;
    gap: 1rem;
  }

  .section-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: var(--gold);
    opacity: 0.4;
  }

  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.2rem, 5vw, 3.8rem);
    font-weight: 300;
    color: var(--dark);
    line-height: 1.15;
    margin-bottom: 1rem;
  }

  .section-title em {
    color: var(--rose);
    font-style: italic;
  }

  /* ─── VERSÍCULO ─── */
  #versiculo {
    background: linear-gradient(135deg, var(--rose-deep) 0%, #5c2030 100%);
    max-width: 100%;
    padding: 5rem 2rem;
    position: relative;
    overflow: hidden;
  }

  #versiculo::before {
    content: '"';
    position: absolute;
    top: -2rem;
    left: 2rem;
    font-family: 'Cormorant Garamond', serif;
    font-size: 20rem;
    color: rgba(255,255,255,0.04);
    line-height: 1;
    pointer-events: none;
  }

  .verse-inner {
    max-width: 800px;
    margin: 0 auto;
    text-align: center;
  }

  .verse-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.4rem, 4vw, 2.2rem);
    font-style: italic;
    font-weight: 300;
    color: #fdf0f2;
    line-height: 1.7;
    margin-bottom: 1.5rem;
  }

  .verse-ref {
    font-size: 0.8rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--gold);
  }

  /* ─── GALERIA ─── */
  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
    margin-top: 3rem;
  }

  @media (max-width: 640px) {
    .gallery-grid { grid-template-columns: repeat(2, 1fr); }
  }

  .photo-card {
    position: relative;
    aspect-ratio: 3/4;
    overflow: hidden;
    border-radius: 4px;
    cursor: pointer;
    background: #e8d5d8;
  }

  .photo-card:nth-child(2) { margin-top: 2rem; }
  .photo-card:nth-child(5) { margin-top: -2rem; }
  .photo-card:nth-child(8) { margin-top: 1.5rem; }

  .photo-card img {
    width: 100%; height: 100%;
    object-fit: cover;
    transition: transform 0.6s cubic-bezier(0.25,0.46,0.45,0.94);
    display: block;
  }

  .photo-card:hover img { transform: scale(1.06); }

  .photo-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(42,10,15,0.85) 0%, transparent 60%);
    opacity: 0;
    transition: opacity 0.4s;
    display: flex;
    align-items: flex-end;
    padding: 1.2rem;
  }

  .photo-card:hover .photo-overlay { opacity: 1; }

  .photo-caption {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1rem;
    font-style: italic;
    color: #fdf0f2;
    line-height: 1.4;
  }

  /* ─── LIGHTBOX ─── */
  .lightbox {
    position: fixed; inset: 0;
    background: rgba(20,5,8,0.95);
    z-index: 1000;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 2rem;
  }

  .lightbox.open { display: flex; animation: fadeIn 0.3s; }

  @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

  .lightbox-img {
    max-height: 80vh;
    max-width: 90vw;
    object-fit: contain;
    border-radius: 4px;
    animation: zoomIn 0.3s;
  }

  @keyframes zoomIn { from { transform: scale(0.9); } to { transform: scale(1); } }

  .lightbox-close {
    position: fixed;
    top: 1.5rem; right: 2rem;
    color: #fdf0f2;
    font-size: 2rem;
    cursor: pointer;
    background: none;
    border: none;
    line-height: 1;
    opacity: 0.7;
    transition: opacity 0.2s;
  }
  .lightbox-close:hover { opacity: 1; }

  .lightbox-caption {
    position: fixed;
    bottom: 2rem;
    text-align: center;
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 1.2rem;
    color: #fdf0f2;
    padding: 0 2rem;
  }

  /* ─── QUIZ ─── */
  #quiz {
    background: linear-gradient(160deg, #fdf0f2 0%, #faf6f1 100%);
    max-width: 100%;
    padding: 6rem 2rem;
  }

  .quiz-inner { max-width: 700px; margin: 0 auto; }

  .quiz-card {
    background: white;
    border-radius: 16px;
    padding: 2.5rem;
    box-shadow: 0 8px 40px rgba(139,58,66,0.1);
    display: none;
  }

  .quiz-card.active { display: block; animation: fadeUp 0.4s; }

  .quiz-q {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.7rem;
    font-weight: 400;
    color: var(--dark);
    margin-bottom: 2rem;
    line-height: 1.4;
  }

  .quiz-options {
    display: grid;
    gap: 0.8rem;
  }

  .quiz-opt {
    padding: 1rem 1.4rem;
    border: 1.5px solid #e8d5d8;
    border-radius: 10px;
    cursor: pointer;
    text-align: left;
    background: white;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.95rem;
    color: var(--text);
    transition: all 0.2s;
  }

  .quiz-opt:hover { border-color: var(--rose); background: var(--rose-light); color: var(--rose-deep); }
  .quiz-opt.correct { border-color: #6aab6a; background: #edfaed; color: #2d6a2d; }
  .quiz-opt.wrong   { border-color: #c96a6a; background: #faeaea; color: #6a2d2d; }

  .quiz-feedback {
    margin-top: 1.5rem;
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.2rem;
    font-style: italic;
    min-height: 2em;
    color: var(--rose-deep);
  }

  .quiz-progress {
    display: flex;
    gap: 0.4rem;
    margin-bottom: 2rem;
  }

  .quiz-dot {
    flex: 1; height: 3px;
    border-radius: 2px;
    background: #e8d5d8;
    transition: background 0.3s;
  }
  .quiz-dot.done { background: var(--rose); }

  .quiz-result {
    text-align: center;
    display: none;
  }
  .quiz-result.show { display: block; animation: fadeUp 0.5s; }

  .quiz-score-big {
    font-family: 'Cormorant Garamond', serif;
    font-size: 5rem;
    font-weight: 300;
    color: var(--rose);
    line-height: 1;
  }

  /* ─── DECLARAÇÃO ─── */
  #declaracao {
    text-align: center;
    padding: 6rem 2rem;
    max-width: 100%;
    position: relative;
    overflow: hidden;
    background: var(--cream);
  }

  .decl-inner { max-width: 750px; margin: 0 auto; }

  .decl-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.3rem, 3.5vw, 2rem);
    font-weight: 300;
    line-height: 1.9;
    color: var(--text);
    position: relative;
    z-index: 1;
  }

  .decl-text strong {
    color: var(--rose-deep);
    font-weight: 600;
  }

  .decl-text .highlight {
    display: inline-block;
    position: relative;
    color: var(--rose-deep);
    font-style: italic;
  }

  .decl-text .highlight::after {
    content: '';
    position: absolute;
    bottom: 2px; left: 0; right: 0;
    height: 8px;
    background: var(--rose-light);
    z-index: -1;
    border-radius: 4px;
  }

  .cross-deco {
    font-size: 2rem;
    color: var(--gold);
    margin: 2rem 0;
  }

  /* ─── MEMÓRIAS ─── */
  .memories-row {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px,1fr));
    gap: 1.5rem;
    margin-top: 3rem;
  }

  .memory-card {
    background: white;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 4px 20px rgba(139,58,66,0.07);
    transition: transform 0.3s, box-shadow 0.3s;
    cursor: pointer;
  }

  .memory-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 12px 40px rgba(139,58,66,0.15);
  }

  .memory-img {
    width: 100%; height: 220px;
    object-fit: cover;
    display: block;
  }

  .memory-body { padding: 1.4rem; }

  .memory-tag {
    font-size: 0.65rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 0.5rem;
  }

  .memory-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem;
    color: var(--dark);
    margin-bottom: 0.5rem;
  }

  .memory-desc {
    font-size: 0.9rem;
    line-height: 1.6;
    color: #9a7070;
  }

  /* ─── CORAÇÃO SURPRESA ─── */
  .heart-section {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 5rem 2rem;
    background: linear-gradient(135deg, var(--rose-light), #fff0f5);
    max-width: 100%;
    text-align: center;
  }

  .big-heart {
    font-size: 5rem;
    cursor: pointer;
    transition: transform 0.2s;
    user-select: none;
    animation: heartbeat 2s infinite;
    display: inline-block;
  }

  @keyframes heartbeat {
    0%, 100% { transform: scale(1); }
    14% { transform: scale(1.15); }
    28% { transform: scale(1); }
    42% { transform: scale(1.1); }
    56% { transform: scale(1); }
  }

  .heart-hint {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 1.1rem;
    color: var(--rose);
    margin-top: 1rem;
  }

  .heart-messages {
    max-width: 600px;
    margin-top: 2rem;
    min-height: 80px;
  }

  .heart-msg {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.6rem;
    color: var(--rose-deep);
    font-style: italic;
    opacity: 0;
    transform: scale(0.8);
    transition: all 0.4s cubic-bezier(0.34,1.56,0.64,1);
    position: absolute;
    width: 100%;
    left: 0;
  }

  .heart-msg.show {
    opacity: 1;
    transform: scale(1);
    position: relative;
  }

  .heart-messages { position: relative; }

  /* ─── FOOTER ─── */
  footer {
    text-align: center;
    padding: 3rem 2rem;
    background: var(--dark);
    color: rgba(253,240,242,0.5);
    font-size: 0.85rem;
    letter-spacing: 0.1em;
  }

  footer .footer-verse {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 1rem;
    color: var(--gold);
    margin-bottom: 0.5rem;
  }

  /* ─── FLOATING HEARTS ─── */
  .float-heart {
    position: fixed;
    pointer-events: none;
    font-size: 1.5rem;
    animation: floatUp 2.5s ease-out forwards;
    z-index: 999;
  }

  @keyframes floatUp {
    0%   { opacity: 1; transform: translateY(0) scale(1); }
    100% { opacity: 0; transform: translateY(-180px) scale(0.3); }
  }

  /* ─── REVEAL ON SCROLL ─── */
  .reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* ─── MOBILE ─── */
  @media (max-width: 480px) {
    .gallery-grid { gap: 0.6rem; }
    .photo-card { border-radius: 8px; }
  }
</style>
</head>
<body>

<!-- Cursor -->
<div class="cursor" id="cursor"></div>
<div class="cursor-trail" id="cursorTrail"></div>

<!-- ── HERO ── -->
<div id="hero">
  <div class="petals-bg" id="petalsBg"></div>

  <p class="hero-cross">✝ Com amor e fé</p>

  <h1 class="hero-title">
    Pra<br><em>você</em>
  </h1>

  <p class="hero-subtitle">
    "Eu te achei e me perdi em você —<br>
    e nenhum dos dois se arrependeu."
  </p>

  <div class="scroll-cta" onclick="document.getElementById('versiculo').scrollIntoView({behavior:'smooth'})">
    <span>Descer</span>
    <div class="scroll-line"></div>
  </div>
</div>

<!-- ── VERSÍCULO ── -->
<div id="versiculo">
  <div class="verse-inner reveal">
    <p class="verse-text">
      "O amor é paciente, o amor é bondoso.<br>
      Não se orgulha, não é rude,<br>
      não procura seus próprios interesses.<br>
      O amor nunca falha."
    </p>
    <p class="verse-ref">✝ 1 Coríntios 13 : 4–8</p>
  </div>
</div>

<!-- ── GALERIA ── -->
<section>
  <div class="section-label">Nossas Memórias</div>
  <h2 class="section-title">Cada foto é<br><em>um testemunho</em></h2>

  <div class="gallery-grid" id="galleryGrid">
    <!-- preenchido pelo JS -->
  </div>
</section>

<!-- ── LIGHTBOX ── -->
<div class="lightbox" id="lightbox">
  <button class="lightbox-close" onclick="closeLightbox()">✕</button>
  <img class="lightbox-img" id="lightboxImg" src="" alt="">
  <p class="lightbox-caption" id="lightboxCaption"></p>
</div>

<!-- ── DECLARAÇÃO ── -->
<div id="declaracao">
  <div class="decl-inner reveal">
    <div class="cross-deco">✝</div>
    <p class="decl-text">
      Deus não me deu apenas <span class="highlight">você</span>.<br>
      Ele me deu um <strong>lar</strong> dentro de outra pessoa.<br><br>
      Nas suas gargalhadas eu ouço <strong>graça</strong>.<br>
      No seu colo eu encontro <strong>descanso</strong>.<br>
      Nos seus olhos eu vejo o <strong>cuidado de Deus</strong>.<br><br>
      Eu não sei o que fiz pra merecer você —<br>
      mas eu sei que vou <span class="highlight">agradecer pro resto da vida</span>.
    </p>
    <div class="cross-deco">♡</div>
  </div>
</div>

<!-- ── CORAÇÃO SURPRESA ── -->
<div class="heart-section">
  <div class="reveal">
    <div class="big-heart" id="bigHeart" onclick="showNextMessage()">🩷</div>
    <p class="heart-hint">Clique no coração 🌸</p>
    <div class="heart-messages" id="heartMessages">
      <p class="heart-msg" id="heartMsg"></p>
    </div>
  </div>
</div>

<!-- ── QUIZ ── -->
<div id="quiz">
  <div class="quiz-inner">
    <div class="section-label reveal">Quiz do Amor</div>
    <h2 class="section-title reveal">Quanto você me<br><em>conhece?</em></h2>

    <div class="quiz-progress" id="quizProgress"></div>

    <div id="quizCards"></div>

    <div class="quiz-result" id="quizResult">
      <div class="quiz-score-big" id="quizScoreBig"></div>
      <p style="font-family:'Cormorant Garamond',serif;font-size:1.5rem;margin-top:1rem;color:var(--rose-deep);font-style:italic;" id="quizResultMsg"></p>
    </div>
  </div>
</div>

<!-- ── MEMÓRIAS ESPECIAIS ── -->
<section>
  <div class="section-label reveal">Momentos que guardo</div>
  <h2 class="section-title reveal">Nossas <em>histórias</em></h2>
  <div class="memories-row reveal" id="memoriesRow"></div>
</section>

<!-- ── FOOTER ── -->
<footer>
  <p class="footer-verse">"Porque onde você for, irei; onde você morrer, morrerei." — Rute 1:16</p>
  <p>feito com amor infinito ♡</p>
</footer>

<script>
// ── DADOS ──────────────────────────────────────
const photos = [
  { src: 'fotos/foto1.jpg',  caption: 'Na piscina — o sorriso que me conquistou todo dia 🌊' },
  { src: 'fotos/foto2.jpg',  caption: 'Até na academia a gente ri demais 💪' },
  { src: 'fotos/foto3.jpg',  caption: 'Restaurante à beira-mar — um dos nossos dias perfeitos' },
  { src: 'fotos/foto4.jpg',  caption: 'Combinando de azul sem combinar — coincidência? Não acredito 💙' },
  { src: 'fotos/foto5.jpg',  caption: 'Natal com você é diferente ✝🎄' },
  { src: 'fotos/foto6.jpg',  caption: 'Noitinha juntinhos — meu lugar favorito' },
  { src: 'fotos/foto7.jpg',  caption: 'No carro de novo 😂 — a vida é uma viagem com você' },
  { src: 'fotos/foto8.jpg',  caption: 'Você apoiando minha cabeça no seu ombro 🥹' },
  { src: 'fotos/foto9.jpg',  caption: 'Na praia, felizes — como Deus quer a gente' },
  { src: 'fotos/foto10.jpg', caption: 'No balanço se beijando 💋 — foto que vale eternidade' },
  { src: 'fotos/foto11.jpg', caption: 'Camp CR Raiz — crescendo juntos na fé ✝' },
  { src: 'fotos/foto12.jpg', caption: 'Jantar especial — você nunca é menos que incrível' },
  { src: 'fotos/foto13.jpg', caption: 'Olhar de cumplicidade — preto e branco como o clássico que somos' },
  { src: 'fotos/foto14.jpg', caption: 'Pizza e você — programa favorito do universo 🍕' },
  { src: 'fotos/foto15.jpg', caption: 'No escurinho, dois sorrisos iluminando tudo' },
  { src: 'fotos/foto16.jpg', caption: 'No casamento — o casal mais lindo da festa, com certeza' },
  { src: 'fotos/foto17.jpg', caption: 'Você rindo no meu abraço — coisa mais linda do mundo 🌿' },
];

const heartMessages = [
  "Você é a resposta de uma oração que eu nem sabia que tinha feito. 🙏",
  "Cada vez que você ri, eu entendo melhor a graça de Deus. ✨",
  "Você é o meu lar — não importa onde a gente estiver.",
  "Obrigado por ser minha companheira de fé e de vida. ✝",
  "Do balanço na praia à academia — eu quero tudo com você. 💪",
  "Meu coração tem endereço fixo agora, e é você. 🩷",
  "Deus foi muito generoso comigo quando te colocou no meu caminho.",
  "Te amo mais a cada versículo que lemos juntos. 📖",
  "Você é meu maior motivo de gratidão. 🌸",
  "Seja lá o que vier, eu escolho você — sempre. ♾️",
];

const quizQuestions = [
  {
    q: "Qual é a minha comida favorita?",
    opts: ["Pizza 🍕", "Açaí 🍇", "Churrasco 🥩", "Hambúrguer 🍔"],
    correct: 2,
    feedback: "Isso mesmo! Churrasco é sagrado pra mim! 🥩🔥"
  },
  {
    q: "Qual foi nosso primeiro programa juntos?",
    opts: ["Cinema", "Restaurante", "Praia", "Igreja"],
    correct: 1,
    feedback: "Você se lembra de tudo! Esse restaurante ficou marcado. 🥹"
  },
  {
    q: "Qual versículo representa mais nossa história?",
    opts: ["Salmos 23", "1 Coríntios 13", "Jeremias 29:11", "João 3:16"],
    correct: 1,
    feedback: "Amor é paciente, amor é bondoso — é o nosso versículo. ✝"
  },
  {
    q: "Quando eu fico de mau humor, o que mais me acalma?",
    opts: ["Ficar sozinho", "Música", "Seu abraço", "Comer algo"],
    correct: 2,
    feedback: "Seu abraço é literalmente meu reset emocional. 🩷"
  },
  {
    q: "Se pudesse escolher um lugar pra viver com você, qual seria?",
    opts: ["Uma cidade grande", "Praia com coqueiros 🌴", "Interior tranquilo", "Fora do Brasil"],
    correct: 1,
    feedback: "Praia, sol, coco — e você do meu lado. Paraíso. 🌊"
  },
];

const memories = [
  { img: 'fotos/foto10.jpg', tag: 'Amor', title: 'O beijo no balanço', desc: 'Uma foto que parece ter saído de um filme — mas é a nossa história real.' },
  { img: 'fotos/foto5.jpg',  tag: 'Fé ✝', title: 'Natal cristão', desc: 'Comemorando o nascimento de Jesus juntinhos — tradição que quero pra sempre.' },
  { img: 'fotos/foto11.jpg', tag: 'Crescimento', title: 'Camp CR Raiz', desc: 'Crescendo na fé lado a lado. Isso não tem preço.' },
  { img: 'fotos/foto4.jpg',  tag: 'Cumplicidade', title: 'Azul combinando', desc: 'Nem combinamos e saímos iguais. A gente já pensa igual.' },
];

// ── CURSOR ──────────────────────────────────────
const cursor = document.getElementById('cursor');
const trail  = document.getElementById('cursorTrail');
let tx = 0, ty = 0;

document.addEventListener('mousemove', e => {
  cursor.style.left = e.clientX + 'px';
  cursor.style.top  = e.clientY + 'px';
  setTimeout(() => {
    trail.style.left = e.clientX + 'px';
    trail.style.top  = e.clientY + 'px';
  }, 80);
});

// ── PÉTALAS ──────────────────────────────────────
(function createPetals() {
  const bg = document.getElementById('petalsBg');
  for (let i = 0; i < 20; i++) {
    const p = document.createElement('div');
    p.className = 'petal';
    p.style.left = Math.random() * 100 + '%';
    p.style.animationDelay = Math.random() * 8 + 's';
    p.style.animationDuration = (6 + Math.random() * 6) + 's';
    p.style.width  = (5 + Math.random() * 7) + 'px';
    p.style.height = (8 + Math.random() * 10) + 'px';
    p.style.opacity = 0.4 + Math.random() * 0.4;
    bg.appendChild(p);
  }
})();

// ── GALERIA ──────────────────────────────────────
const grid = document.getElementById('galleryGrid');
photos.forEach((p, i) => {
  const card = document.createElement('div');
  card.className = 'photo-card reveal';
  card.style.transitionDelay = (i * 0.05) + 's';
  card.innerHTML = `
    <img src="${p.src}" alt="Foto ${i+1}" loading="lazy">
    <div class="photo-overlay">
      <span class="photo-caption">${p.caption}</span>
    </div>`;
  card.addEventListener('click', () => openLightbox(p.src, p.caption));
  grid.appendChild(card);
});

// ── LIGHTBOX ──────────────────────────────────────
function openLightbox(src, caption) {
  document.getElementById('lightboxImg').src = src;
  document.getElementById('lightboxCaption').textContent = caption;
  document.getElementById('lightbox').classList.add('open');
  document.body.style.overflow = 'hidden';
}
function closeLightbox() {
  document.getElementById('lightbox').classList.remove('open');
  document.body.style.overflow = '';
}
document.getElementById('lightbox').addEventListener('click', e => {
  if (e.target === e.currentTarget) closeLightbox();
});

// ── CORAÇÃO ──────────────────────────────────────
let heartIdx = 0;
const msgEl = document.getElementById('heartMsg');

function showNextMessage() {
  const msg = heartMessages[heartIdx % heartMessages.length];
  heartIdx++;

  msgEl.classList.remove('show');
  setTimeout(() => {
    msgEl.textContent = msg;
    msgEl.classList.add('show');
  }, 150);

  // Float hearts
  for (let i = 0; i < 6; i++) {
    setTimeout(() => spawnHeart(), i * 100);
  }
}

function spawnHeart() {
  const h = document.createElement('div');
  h.className = 'float-heart';
  h.textContent = ['🩷','💕','🌸','💗','✨','🫶'][Math.floor(Math.random()*6)];
  const rect = document.getElementById('bigHeart').getBoundingClientRect();
  h.style.left = (rect.left + rect.width/2 + (Math.random()-0.5)*100) + 'px';
  h.style.top  = rect.top + 'px';
  h.style.fontSize = (1 + Math.random()) + 'rem';
  document.body.appendChild(h);
  setTimeout(() => h.remove(), 2500);
}

// ── QUIZ ──────────────────────────────────────
let quizCurrent = 0, quizScore = 0;

function buildQuiz() {
  const prog = document.getElementById('quizProgress');
  const cards = document.getElementById('quizCards');

  quizQuestions.forEach((_, i) => {
    const dot = document.createElement('div');
    dot.className = 'quiz-dot';
    dot.id = 'dot' + i;
    prog.appendChild(dot);
  });

  quizQuestions.forEach((q, qi) => {
    const card = document.createElement('div');
    card.className = 'quiz-card' + (qi === 0 ? ' active' : '');
    card.id = 'qcard' + qi;

    const opts = q.opts.map((o, oi) =>
      `<button class="quiz-opt" onclick="answerQuiz(${qi},${oi})">${o}</button>`
    ).join('');

    card.innerHTML = `
      <p class="quiz-q">${qi+1}. ${q.q}</p>
      <div class="quiz-options">${opts}</div>
      <p class="quiz-feedback" id="fb${qi}"></p>`;
    cards.appendChild(card);
  });
}

function answerQuiz(qi, oi) {
  const q = quizQuestions[qi];
  const card = document.getElementById('qcard' + qi);
  const opts = card.querySelectorAll('.quiz-opt');
  const fb   = document.getElementById('fb' + qi);

  opts.forEach(b => b.disabled = true);
  opts[q.correct].classList.add('correct');
  if (oi !== q.correct) {
    opts[oi].classList.add('wrong');
  } else {
    quizScore++;
    spawnHeart();
  }

  fb.textContent = q.feedback;
  document.getElementById('dot' + qi).classList.add('done');

  setTimeout(() => {
    card.classList.remove('active');
    if (qi + 1 < quizQuestions.length) {
      document.getElementById('qcard' + (qi+1)).classList.add('active');
    } else {
      showQuizResult();
    }
  }, 2000);
}

function showQuizResult() {
  const result = document.getElementById('quizResult');
  const scoreBig = document.getElementById('quizScoreBig');
  const msg = document.getElementById('quizResultMsg');

  result.classList.add('show');
  scoreBig.textContent = quizScore + '/' + quizQuestions.length;

  const msgs = [
    "Você ainda tem bastante pra descobrir sobre mim 😏",
    "Quase lá! Me chama pra conversar mais 💬",
    "Boa! Você me conhece bem 🥰",
    "Uau! Você já sabe meu coração de cor! 🩷",
    "PERFEITO! Você é literalmente minha alma gêmea! 😭✝",
  ];
  const idx = Math.min(Math.floor((quizScore / quizQuestions.length) * msgs.length), msgs.length - 1);
  msg.textContent = msgs[idx];
  for (let i = 0; i < quizScore * 3; i++) setTimeout(spawnHeart, i * 150);
}

// ── MEMÓRIAS ──────────────────────────────────────
function buildMemories() {
  const row = document.getElementById('memoriesRow');
  memories.forEach(m => {
    const card = document.createElement('div');
    card.className = 'memory-card';
    card.innerHTML = `
      <img class="memory-img" src="${m.img}" alt="${m.title}" loading="lazy">
      <div class="memory-body">
        <p class="memory-tag">${m.tag}</p>
        <h3 class="memory-title">${m.title}</h3>
        <p class="memory-desc">${m.desc}</p>
      </div>`;
    card.addEventListener('click', () => openLightbox(m.img, m.title + ' — ' + m.desc));
    row.appendChild(card);
  });
}

// ── SCROLL REVEAL ──────────────────────────────────────
const io = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('visible');
      io.unobserve(e.target);
    }
  });
}, { threshold: 0.12 });

function observeAll() {
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));
}

// ── INIT ──────────────────────────────────────
buildQuiz();
buildMemories();
setTimeout(observeAll, 100);
</script>
</body>
</html>
