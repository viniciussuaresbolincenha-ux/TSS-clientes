1 de 86
Site oficial da The Sites Services — arquivo index.html
Caixa de entrada

Encomu Evade
Anexos
22:51 (há 0 minuto)
para mim

Segue em anexo o index.html do site oficial da The Sites Services.

É o site inteiro em um arquivo só: abre direto no navegador, sem instalar nada. Para publicar no GitHub Pages, basta subir esse arquivo com o nome index.html na raiz do repositório.

O que tem nele:
- Serviços, planos com preços, etapas do processo e dúvidas
- Contato por TikTok, Discord e e-mail
- Dúvida sobre hospedagem e servidor, deixando claro o que é responsabilidade do cliente
- Painel "Personalizar" no rodapé, para mudar textos, cores, tema, contatos e planos
- Visual de Natal: neve na tela e pisca-pisca, com botão para desligar a neve

The Sites Services
TikTok @vinlumexz00 · Discord vinlumexz00
 1 anexo
  •  Verificados pelo Gmail
index.html
100%
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>The Sites Services</title>
<meta name="claude:search" content="Site oficial da The Sites Services, empresa que cria e vende sites sob encomenda. Visual acolhedor de Natal: neve caindo na tela, pisca-pisca no topo, verde pinheiro, vermelho e mel, cantos arredondados e uma cena desenhada de quarto numa noite de neve, com arvore, abajur e caneca. Traz servicos, planos com precos em reais, etapas do processo, duvidas (inclusive quem responde pela hospedagem e pelo servidor) e contato por TikTok, Discord e e-mail. Tem painel Personalizar que muda nome, textos, cor, tema, contatos e planos, salvo no navegador.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700&family=Karla:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* Sala de estar: fundo aveia com luz quente no topo, blocos macios e largos, nada de fio duro */
:root{--paper:#F4F1EA;--card:#FFFDF9;--ink:#26221E;--ink2:#6B655B;--line:#E4DCCB;--accent:#2F5A43;--onacc:#FFF;--mel:#E3B068;--berry:#B0463F;
--display:'Fraunces',Georgia,serif;--body:'Karla',system-ui,sans-serif;--r:22px;--sh:0 18px 40px -28px rgba(70,54,32,.55);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--paper:#15181A;--card:#1E2225;--ink:#EFEADF;--ink2:#A3A096;--line:#2C3135;--sh:0 18px 40px -26px rgba(0,0,0,.7);color-scheme:dark}}
:root[data-theme="dark"]{--paper:#15181A;--card:#1E2225;--ink:#EFEADF;--ink2:#A3A096;--line:#2C3135;--sh:0 18px 40px -26px rgba(0,0,0,.7);color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--paper);color:var(--ink);font-family:var(--body);font-size:17px;line-height:1.7;-webkit-font-smoothing:antialiased;position:relative}
body::before{content:"";position:fixed;inset:0;pointer-events:none;z-index:0;background:radial-gradient(900px 420px at 50% -120px,color-mix(in oklab,var(--mel) 30%,transparent),transparent 70%)}
h1,h2,h3{font-family:var(--display);font-weight:600;line-height:1.12;letter-spacing:-.015em;text-wrap:balance;margin:0}
a{color:inherit}
.wrap{width:min(1120px,100% - 40px);margin-inline:auto;position:relative;z-index:2}
.lbl{font-size:13px;letter-spacing:.08em;text-transform:uppercase;color:var(--accent);font-weight:600}
button,input,select,textarea{font:inherit;color:inherit}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<canvas id="snow" aria-hidden="true"></canvas>
<style>#snow{position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:1}</style>

<!-- ===== TOPO ===== -->
<style>
.bar{position:sticky;top:0;z-index:40;background:color-mix(in oklab,var(--paper) 86%,transparent);backdrop-filter:blur(12px)}
.lights{position:absolute;left:0;right:0;bottom:-9px;display:flex;justify-content:space-between;padding:0 14px;pointer-events:none}
.lights i{width:7px;height:7px;border-radius:50%;animation:tw 3.4s ease-in-out infinite}
@keyframes tw{0%,100%{opacity:.45;transform:scale(.9)}50%{opacity:1;transform:scale(1.12)}}
.snowbtn[aria-pressed="false"]{color:var(--ink2);opacity:.6}
.bar .wrap{display:flex;align-items:center;gap:18px;height:74px}
.mark{display:flex;align-items:center;gap:11px;text-decoration:none}
.mark .dot{width:30px;height:30px;border-radius:50%;background:var(--accent);display:grid;place-items:center;flex:none;box-shadow:0 0 0 5px color-mix(in oklab,var(--accent) 14%,transparent)}
.mark .dot span{width:11px;height:11px;border-radius:3px;background:var(--mel)}
.mark .n{font-family:var(--display);font-size:20px;font-weight:600}
.nav{margin-left:auto;display:flex;gap:6px}
.nav a{text-decoration:none;color:var(--ink2);font-size:15px;padding:8px 14px;border-radius:999px;transition:background .3s ease,color .3s ease}
.nav a:hover{background:var(--card);color:var(--ink)}
.btn{border:1px solid transparent;background:var(--accent);color:var(--onacc);padding:11px 22px;border-radius:999px;font-size:15px;font-weight:600;text-decoration:none;cursor:pointer;white-space:nowrap;display:inline-block;transition:transform .3s cubic-bezier(.2,.8,.3,1),box-shadow .3s ease,background .3s ease}
.btn:hover{transform:translateY(-2px);box-shadow:0 12px 24px -14px color-mix(in oklab,var(--accent) 80%,black)}
.btn.soft{background:var(--card);color:var(--ink);border-color:var(--line)}
.btn.soft:hover{border-color:var(--accent);color:var(--accent)}
.icobtn{width:42px;height:42px;border-radius:50%;border:1px solid var(--line);background:var(--card);display:grid;place-items:center;cursor:pointer;flex:none;transition:transform .35s ease,border-color .3s}
.icobtn:hover{transform:rotate(90deg);border-color:var(--accent)}
@media(max-width:920px){.nav{display:none}}
</style>
<header class="bar">
  <div class="wrap">
    <a class="mark" href="#topo"><span class="dot"><span></span></span><span class="n" id="markName">The Sites Services</span></a>
    <nav class="nav"><a href="#servicos">O que fazemos</a><a href="#planos">Planos</a><a href="#processo">Como é</a><a href="#contato">Conversar</a></nav>
        <button class="icobtn snowbtn" id="snowBtn" aria-pressed="true" title="Ligar ou desligar a neve" aria-label="Ligar ou desligar a neve">❄</button>
    <a class="btn" href="#contato">Quero um site</a>
  </div>
  <div class="lights" id="lights" aria-hidden="true"></div>
</header>

<!-- ===== HERO ===== -->
<style>
.hero{padding:56px 0 80px}
.hero .grid{display:grid;grid-template-columns:1.02fr .98fr;gap:52px;align-items:center}
.hero h1{font-size:clamp(38px,5.6vw,62px);font-weight:600}
.hero h1 i{font-style:italic;color:var(--accent)}
.hero .hi{display:inline-flex;align-items:center;gap:8px;background:var(--card);border:1px solid var(--line);padding:7px 16px;border-radius:999px;font-size:14.5px;color:var(--ink2);margin-bottom:22px;animation:up .8s ease .05s backwards}
.hero .hi b{color:var(--accent);font-weight:600}
.hero h1,.hero .lede,.hero .acts,.hero .warm{animation:up .9s cubic-bezier(.2,.8,.3,1) backwards}
.hero h1{animation-delay:.14s}
.hero .lede{animation-delay:.26s}
.hero .acts{animation-delay:.36s}
.hero .warm{animation-delay:.46s}
@keyframes up{from{opacity:0;transform:translateY(16px)}}
.lede{font-size:18.5px;color:var(--ink2);max-width:52ch;margin:20px 0 28px}
.acts{display:flex;gap:12px;flex-wrap:wrap;align-items:center}
.acts .small{font-size:14.5px;color:var(--ink2)}
.warm{display:flex;gap:10px;flex-wrap:wrap;margin-top:34px}
.warm span{background:var(--card);border:1px solid var(--line);border-radius:999px;padding:8px 16px;font-size:14px;color:var(--ink2)}
/* cena: mesa, abajur e janela */
.scene{background:var(--card);border:1px solid var(--line);border-radius:30px;padding:18px;box-shadow:var(--sh);animation:up 1s cubic-bezier(.2,.8,.3,1) .3s backwards}
.scene svg{width:100%;height:auto;display:block;border-radius:18px}
.glow{animation:breathe 5.5s ease-in-out infinite}
@keyframes breathe{0%,100%{opacity:.55}50%{opacity:.9}}
.tw1{animation:tw 3.2s ease-in-out infinite}
.tw2{animation:tw 3.2s ease-in-out .9s infinite}
.steam{animation:steam 4.5s ease-in-out infinite}
@keyframes steam{0%{opacity:0;transform:translateY(2px)}40%{opacity:.7}100%{opacity:0;transform:translateY(-10px)}}
@media(max-width:920px){.hero .grid{grid-template-columns:1fr;gap:36px}.hero{padding:34px 0 56px}}
</style>
<section class="hero" id="topo">
  <div class="wrap grid">
    <div>
      <span class="hi">🎄 <b>Entra, tem chocolate quente</b></span>
      <h1 id="headline">Seu site feito com <i>calma</i>, do jeito que você imaginou.</h1>
      <p class="lede" id="subline">A The Sites Services é uma empresa que cria e vende sites. A gente senta junto, entende o que você precisa e constrói — página de vendas, loja, painel ou sistema — sem pressa e sem termo técnico que ninguém entende.</p>
      <div class="acts">
        <a class="btn" href="#contato">Conversar sobre meu site</a>
        <a class="btn soft" href="#planos">Ver os planos</a>
      </div>
      <div class="warm">
        <span>❄️ Primeira entrega em 5 dias</span>
        <span>🤝 Ajustes conversados, sem briga</span>
        <span>🔑 Os arquivos ficam com você</span>
      </div>
    </div>
    <figure class="scene" style="margin:0">
      <svg viewBox="0 0 420 300" role="img" aria-label="Desenho de um quarto aquecido numa noite de neve: janela com pinheiros nevados, pisca-pisca, arvore de natal na mesa, abajur aceso e uma caneca fumegando">
        <defs>
          <linearGradient id="night" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0" stop-color="#2C3A55"/><stop offset="1" stop-color="#4A5E7C"/>
          </linearGradient>
          <radialGradient id="lamp" cx=".5" cy=".2" r=".8">
            <stop offset="0" stop-color="#F6D08A" stop-opacity=".95"/><stop offset="1" stop-color="#F6D08A" stop-opacity="0"/>
          </radialGradient>
        </defs>
        <rect x="0" y="0" width="420" height="300" rx="16" fill="#EFE6D4"/>
        <!-- janela de noite nevada -->
        <rect x="36" y="30" width="150" height="120" rx="12" fill="url(#night)"/>
        <circle cx="158" cy="58" r="13" fill="#F7F1DC"/>
        <circle cx="153" cy="54" r="13" fill="url(#night)"/>
        <g fill="#FFF">
          <circle class="tw1" cx="60" cy="52" r="2.2"/><circle class="tw2" cx="92" cy="40" r="1.8"/>
          <circle class="tw1" cx="120" cy="66" r="2"/><circle class="tw2" cx="74" cy="86" r="1.6"/>
          <circle class="tw1" cx="140" cy="98" r="2.1"/><circle class="tw2" cx="104" cy="104" r="1.7"/>
          <circle class="tw1" cx="52" cy="112" r="1.8"/><circle class="tw2" cx="166" cy="78" r="1.7"/>
        </g>
        <path d="M66 128l14-30 14 30z" fill="#2B4B3C"/><path d="M70 130l10-18 10 18z" fill="#F3F6F8" opacity=".55"/>
        <path d="M104 132l17-36 17 36z" fill="#244134"/><path d="M109 134l12-22 12 22z" fill="#F3F6F8" opacity=".5"/>
        <path d="M142 130l13-26 13 26z" fill="#2B4B3C"/>
        <path d="M36 130c26-8 44 6 70 4s48-10 80-2v6a12 12 0 0 1-12 12H48a12 12 0 0 1-12-12z" fill="#F3F6F8"/>
        <rect x="36" y="30" width="150" height="120" rx="12" fill="none" stroke="#C8A273" stroke-width="5"/>
        <line x1="111" y1="30" x2="111" y2="150" stroke="#C8A273" stroke-width="4"/>
        <!-- pisca-pisca na janela -->
        <path d="M40 36c24 16 48 16 72 4s48-10 70 2" fill="none" stroke="#8A6A45" stroke-width="2"/>
        <circle class="tw1" cx="58" cy="44" r="3.4" fill="#E3B068"/>
        <circle class="tw2" cx="82" cy="47" r="3.4" fill="#B0463F"/>
        <circle class="tw1" cx="106" cy="45" r="3.4" fill="#F3F6F8"/>
        <circle class="tw2" cx="130" cy="40" r="3.4" fill="#4F8A5F"/>
        <circle class="tw1" cx="154" cy="38" r="3.4" fill="#E3B068"/>
        <!-- arvore de natal na mesa -->
        <rect x="227" y="138" width="8" height="10" fill="#8A6A45"/>
        <path d="M231 112l-22 28h44z" fill="#2B4B3C"/>
        <path d="M231 98l-18 22h36z" fill="#346049"/>
        <path d="M231 86l-13 18h26z" fill="#2B4B3C"/>
        <path class="tw1" d="M231 74l2.6 5.4 5.9.8-4.3 4.1 1 5.8-5.2-2.7-5.2 2.7 1-5.8-4.3-4.1 5.9-.8z" fill="#E3B068"/>
        <circle class="tw2" cx="223" cy="132" r="3" fill="#B0463F"/>
        <circle class="tw1" cx="239" cy="126" r="3" fill="#E3B068"/>
        <circle class="tw2" cx="231" cy="116" r="3" fill="#F3F6F8"/>
        <circle class="tw1" cx="225" cy="107" r="2.6" fill="#B0463F"/>
        <!-- abajur -->
        <ellipse class="glow" cx="340" cy="120" rx="76" ry="62" fill="url(#lamp)"/>
        <path d="M318 96h44l12 26h-68z" fill="#D9A05B"/>
        <rect x="337" y="122" width="6" height="40" fill="#8A6A45"/>
        <rect x="324" y="160" width="32" height="7" rx="3.5" fill="#8A6A45"/>
        <!-- mesa -->
        <rect x="0" y="186" width="420" height="114" fill="#C58C5C"/>
        <rect x="0" y="186" width="420" height="10" fill="#B07B4E"/>
        <!-- computador -->
        <rect x="96" y="112" width="112" height="74" rx="8" fill="#3B3630"/>
        <rect x="103" y="119" width="98" height="60" rx="5" fill="#FFFDF9"/>
        <rect x="110" y="126" width="42" height="7" rx="3.5" fill="#2F5A43"/>
        <rect x="110" y="139" width="84" height="5" rx="2.5" fill="#D8CDB8"/>
        <rect x="110" y="149" width="68" height="5" rx="2.5" fill="#D8CDB8"/>
        <rect x="110" y="162" width="34" height="11" rx="5.5" fill="#B0463F"/>
        <rect x="128" y="186" width="48" height="6" rx="3" fill="#2F2A25"/>
        <!-- caneca de chocolate quente -->
        <path class="steam" d="M250 170c6-6-4-10 2-16" stroke="#FFF" stroke-width="3" fill="none" stroke-linecap="round" opacity=".7"/>
        <path class="steam" d="M262 172c6-6-4-10 2-16" stroke="#FFF" stroke-width="3" fill="none" stroke-linecap="round" opacity=".7" style="animation-delay:1.4s"/>
        <path d="M240 178h34v12a10 10 0 0 1-10 10h-14a10 10 0 0 1-10-10z" fill="#FFFDF9"/>
        <path d="M274 182h7a7 7 0 0 1 0 14h-7" fill="none" stroke="#FFFDF9" stroke-width="5"/>
        <path d="M240 178h34v4h-34z" fill="#B0463F"/>
        <!-- presentinho -->
        <rect x="300" y="174" width="34" height="18" rx="3" fill="#B0463F"/>
        <rect x="313" y="174" width="8" height="18" fill="#E3B068"/>
        <rect x="300" y="180" width="34" height="5" fill="#E3B068"/>
        <!-- neve na borda da mesa -->
        <path d="M0 186h420v6c-60 4-110-6-170-2s-110 8-170 2-80 0-80 0z" fill="#F3F6F8" opacity=".35"/>
      </svg>
    </figure>
  </div>
</section>

<!-- ===== ONDA ===== -->
<style>
.wave{display:block;width:100%;height:46px}
.wave path{fill:var(--card)}
.wave{position:relative;z-index:2}
.band{background:var(--card)}
</style>
<svg class="wave" viewBox="0 0 1440 46" preserveAspectRatio="none" aria-hidden="true"><path d="M0 24c160-26 320 22 480 22s320-44 480-44 240 30 480 24v24H0z"/></svg>

<!-- ===== SERVIÇOS ===== -->
<style>
.sec{padding:74px 0}
.sec h2{font-size:clamp(28px,4vw,44px);margin-bottom:12px}
.sec h2 i{font-style:italic;color:var(--accent)}
.sec .intro{color:var(--ink2);max-width:58ch;margin:0}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:40px}
.c{background:var(--paper);border:1px solid var(--line);border-radius:var(--r);padding:26px;transition:transform .4s cubic-bezier(.2,.8,.3,1),box-shadow .4s ease}
.band .c{background:var(--paper)}
.c:hover{transform:translateY(-5px);box-shadow:var(--sh)}
.c .em{font-size:26px;display:block;margin-bottom:12px}
.c h3{font-size:20px;margin-bottom:6px}
.c p{margin:0;color:var(--ink2);font-size:15.5px;line-height:1.65}
@media(max-width:940px){.cards{grid-template-columns:1fr 1fr}}
@media(max-width:640px){.cards{grid-template-columns:1fr}.sec{padding:52px 0}}
</style>
<section class="sec band" id="servicos">
  <div class="wrap">
    <span class="lbl">O que fazemos</span>
    <h2>Tem um lugar aqui pro seu <i>projeto</i></h2>
    <p class="intro">Tudo escrito em código, do zero, com o visual que combina com você. No fim, os arquivos são seus.</p>
    <div class="cards">
      <article class="c"><span class="em">🏡</span><h3>Página de vendas</h3><p>Uma página só, acolhedora e direta: quem você é, o que oferece, quanto custa e como falar com você.</p></article>
      <article class="c"><span class="em">🏢</span><h3>Site da empresa</h3><p>Várias páginas: início, serviços, trabalhos feitos e contato. O endereço fixo do seu negócio na internet.</p></article>
      <article class="c"><span class="em">🛍️</span><h3>Loja e marketplace</h3><p>Catálogo, carrinho, lista de desejos e painel do vendedor, ligado ao meio de pagamento que você já usa.</p></article>
      <article class="c"><span class="em">🗂️</span><h3>Painéis e sistemas</h3><p>Área interna com login, controle de projetos, clientes e relatórios. A parte que só a sua equipe vê.</p></article>
      <article class="c"><span class="em">🎮</span><h3>Sites de jogos e servidores</h3><p>Loja de scripts, página de servidor de FiveM, hub de Roblox: venda, planos e suporte no mesmo lugar.</p></article>
      <article class="c"><span class="em">🧰</span><h3>Cuidar do que já existe</h3><p>Conserto, páginas novas, troca de visual e deixar o site mais rápido. Dá pra arrumar sem começar de novo.</p></article>
    </div>
  </div>
</section>
<svg class="wave" viewBox="0 0 1440 46" preserveAspectRatio="none" aria-hidden="true" style="transform:rotate(180deg)"><path d="M0 24c160-26 320 22 480 22s320-44 480-44 240 30 480 24v24H0z"/></svg>

<!-- ===== PLANOS ===== -->
<style>
.plans{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:40px;align-items:start}
.plan{background:var(--card);border:1px solid var(--line);border-radius:26px;padding:30px 28px;display:flex;flex-direction:column;gap:16px;position:relative;transition:transform .4s cubic-bezier(.2,.8,.3,1),box-shadow .4s ease}
.plan:hover{transform:translateY(-6px);box-shadow:var(--sh)}
.plan.best{border-color:color-mix(in oklab,var(--accent) 55%,var(--line));box-shadow:var(--sh)}
.plan .tagx{position:absolute;top:-13px;left:28px;background:var(--mel);color:#3A2A14;font-size:13px;font-weight:600;padding:4px 14px;border-radius:999px}
.plan h3{font-size:24px}
.plan .price{font-family:var(--display);font-size:44px;font-weight:600;letter-spacing:-.03em;line-height:1;font-variant-numeric:tabular-nums}
.plan .price small{display:block;font-family:var(--body);font-size:14px;font-weight:400;color:var(--ink2);margin-top:8px;letter-spacing:0}
.plan .desc{margin:0;color:var(--ink2);font-size:15.5px}
.plan ul{list-style:none;margin:0;padding:0;display:grid;gap:11px;font-size:15.5px;border-top:1px solid var(--line);padding-top:18px}
.plan li{display:grid;grid-template-columns:20px 1fr;gap:9px}
.plan li::before{content:"✓";color:var(--accent);font-weight:600}
.plan .btn{margin-top:auto;text-align:center}
.note{margin-top:24px;font-size:15px;color:var(--ink2)}
@media(max-width:940px){.plans{grid-template-columns:1fr}}
</style>
<section class="sec" id="planos">
  <div class="wrap">
    <span class="lbl">Planos</span>
    <h2>Preço combinado <i>antes</i>, sem susto depois</h2>
    <p class="intro">Escolhe o que faz sentido e me chama. A gente confirma tudo por escrito antes de qualquer pagamento.</p>
    <div class="plans" id="planList"></div>
    <p class="note">Seu caso é diferente de todos esses? Conta mesmo assim — a gente monta um orçamento só pra ele.</p>
  </div>
</section>

<!-- ===== PROCESSO ===== -->
<style>
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:18px;margin-top:40px}
.st{background:var(--paper);border:1px solid var(--line);border-radius:var(--r);padding:24px;position:relative}
.band .st{background:var(--paper)}
.st b{width:34px;height:34px;border-radius:50%;background:var(--accent);color:var(--onacc);display:grid;place-items:center;font-size:15px;font-weight:600;margin-bottom:14px}
.st h3{font-size:18px;margin-bottom:6px}
.st p{margin:0;color:var(--ink2);font-size:15px;line-height:1.6}
@media(max-width:940px){.steps{grid-template-columns:1fr 1fr}}
@media(max-width:620px){.steps{grid-template-columns:1fr}}
</style>
<svg class="wave" viewBox="0 0 1440 46" preserveAspectRatio="none" aria-hidden="true"><path d="M0 24c160-26 320 22 480 22s320-44 480-44 240 30 480 24v24H0z"/></svg>
<section class="sec band" id="processo">
  <div class="wrap">
    <span class="lbl">Como é</span>
    <h2>Do primeiro "oi" até o site <i>no ar</i></h2>
    <div class="steps">
      <div class="st"><b>1</b><h3>A gente conversa</h3><p>Você conta o que precisa, pra quem é e o que te agrada. Sem formulário gigante.</p></div>
      <div class="st"><b>2</b><h3>Combinamos tudo</h3><p>Respondo com o que entra, o prazo e o valor final. Só começa quando você disser sim.</p></div>
      <div class="st"><b>3</b><h3>Construção</h3><p>Desenho as telas, programo e te mando uma prévia pra você ver crescendo e pedir ajustes.</p></div>
      <div class="st"><b>4</b><h3>Entrega</h3><p>Site publicado, arquivos na sua mão e suporte durante o período do plano.</p></div>
    </div>
  </div>
</section>
<svg class="wave" viewBox="0 0 1440 46" preserveAspectRatio="none" aria-hidden="true" style="transform:rotate(180deg)"><path d="M0 24c160-26 320 22 480 22s320-44 480-44 240 30 480 24v24H0z"/></svg>

<!-- ===== CONTATO ===== -->
<style>
.contacts{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:40px}
.ct{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:26px;display:grid;gap:10px;align-content:start;transition:transform .4s cubic-bezier(.2,.8,.3,1),box-shadow .4s ease}
.ct:hover{transform:translateY(-5px);box-shadow:var(--sh)}
.ct .em{font-size:24px}
.ct .handle{font-family:var(--display);font-weight:600;font-size:clamp(20px,2.4vw,26px);letter-spacing:-.02em;line-height:1.2;word-break:break-word;text-decoration:none;justify-self:start;border-bottom:2px solid transparent;transition:border-color .3s,color .3s}
a.handle:hover{color:var(--accent);border-bottom-color:var(--mel)}
.ct p{margin:0;color:var(--ink2);font-size:14.5px}
.ct .acts{display:flex;gap:9px;flex-wrap:wrap;margin-top:6px}
.ct .btn{padding:8px 16px;font-size:14px}
@media(max-width:940px){.contacts{grid-template-columns:1fr}}
</style>
<section class="sec" id="contato">
  <div class="wrap">
    <span class="lbl">Conversar</span>
    <h2>Conta o que você <i>precisa</i></h2>
    <p class="intro">Manda uma mensagem do jeito que for mais fácil pra você. Pode chegar sem saber direito o que quer — a gente descobre junto.</p>
    <div class="contacts">
      <article class="ct">
        <span class="em">🎵</span><span class="lbl">TikTok</span>
        <a class="handle" id="tiktokHandle" href="https://www.tiktok.com/@vinlumexz00" rel="noopener">@vinlumexz00</a>
        <p>Abre direto no perfil.</p>
        <div class="acts"><a class="btn" id="tiktokOpen" href="https://www.tiktok.com/@vinlumexz00" rel="noopener">Abrir</a><button class="btn soft" type="button" data-copy="tiktokHandle">Copiar</button></div>
      </article>
      <article class="ct">
        <span class="em">💬</span><span class="lbl">Discord</span>
        <a class="handle" id="discordHandle">vinlumexz00</a>
        <p>Copia o usuário e me adiciona.</p>
        <div class="acts"><a class="btn" id="discordOpen" rel="noopener" style="display:none">Abrir</a><button class="btn soft" type="button" data-copy="discordHandle">Copiar</button></div>
      </article>
      <article class="ct">
        <span class="em">✉️</span><span class="lbl">E-mail</span>
        <a class="handle" id="mailHandle" href="mailto:vinlumexz@gmail.com" style="font-size:clamp(16px,1.9vw,19px)">vinlumexz@gmail.com</a>
        <p>Pra orçamento escrito e arquivos.</p>
        <div class="acts"><button class="btn soft" type="button" data-copy="mailHandle">Copiar</button></div>
      </article>
    </div>
  </div>
</section>

<!-- ===== DÚVIDAS + RODAPÉ ===== -->
<style>
.faq{max-width:780px;margin-top:34px}
.faq details{background:var(--paper);border:1px solid var(--line);border-radius:16px;margin-bottom:12px;overflow:hidden;transition:border-color .3s}
.band .faq details{background:var(--paper)}
.faq details[open]{border-color:color-mix(in oklab,var(--accent) 40%,var(--line))}
.faq summary{cursor:pointer;font-family:var(--display);font-weight:600;font-size:18px;list-style:none;display:flex;justify-content:space-between;gap:16px;padding:18px 22px}
.faq summary::-webkit-details-marker{display:none}
.faq summary::after{content:"＋";color:var(--accent);transition:transform .35s cubic-bezier(.2,.8,.3,1)}
.faq details[open] summary::after{transform:rotate(135deg)}
.faq .ans{animation:open .4s ease}
@keyframes open{from{opacity:0;transform:translateY(-6px)}}
.faq p{color:var(--ink2);margin:0;padding:0 22px 20px;font-size:15.5px}
footer{padding:60px 0;text-align:center}
footer .n{font-family:var(--display);font-size:clamp(26px,4.4vw,40px);font-weight:600}
footer .t{display:block;color:var(--ink2);font-size:15px;margin:8px 0 22px}
footer .r{display:flex;gap:12px;justify-content:center;flex-wrap:wrap}
</style>
<svg class="wave" viewBox="0 0 1440 46" preserveAspectRatio="none" aria-hidden="true"><path d="M0 24c160-26 320 22 480 22s320-44 480-44 240 30 480 24v24H0z"/></svg>
<section class="sec band" id="duvidas">
  <div class="wrap">
    <span class="lbl">Dúvidas</span>
    <h2>O que todo mundo <i>pergunta</i></h2>
    <div class="faq">
      <details open><summary>O site fica no meu nome?</summary><div class="ans"><p>Fica. Os arquivos são seus e são entregues no fim do projeto. Se você já tem domínio e hospedagem, publicamos lá; se não tem, publicamos num endereço gratuito e você troca quando quiser.</p></div></details>
      <details><summary>Como funciona o pagamento?</summary><div class="ans"><p>Primeiro a gente fecha o que entra e o valor, por escrito. O pagamento é combinado direto com você, pelo meio que preferir, antes do início e na entrega.</p></div></details>
      <details><summary>E se eu não gostar do resultado?</summary><div class="ans"><p>Por isso existe a prévia no meio do caminho: você vê antes de estar pronto e pede mudança. Cada plano inclui rodadas de ajuste justamente pra isso.</p></div></details>
      <details><summary>Quanto tempo leva?</summary><div class="ans"><p>Uma página simples sai a partir de 5 dias úteis. Site completo costuma levar de 10 a 15 dias. Sistema com login e banco de dados depende do que ele precisa fazer.</p></div></details>
      <details><summary>Fazem site para servidor de jogo?</summary><div class="ans"><p>Fazemos, e é o que mais entregamos: loja de scripts, página de servidor e hub com planos e suporte.</p></div></details>
      <details><summary>Quem responde pela hospedagem e pelo servidor?</summary><div class="ans"><p>A ativação, a renovação e o pagamento do servidor, do domínio e da hospedagem são responsabilidade do cliente. A gente entrega o site pronto, ajuda a publicar e explica o passo a passo, mas não nos responsabilizamos por servidor fora do ar, plano vencido, suspensão ou bloqueio pelo provedor, perda de domínio, queda de serviço de terceiros nem pelos custos desses serviços. Defeito de programação no código que a gente escreveu é outra história: isso é com a gente e tem conserto sem custo durante o período de suporte do plano.</p></div></details>
    </div>
  </div>
</section>
<footer>
  <div class="wrap">
    <span class="n" id="footName">The Sites Services</span>
    <span class="t">Empresa de criação e venda de sites. Chega quando quiser — e boas festas. 🎄</span>
    <div class="r"><a class="btn" href="#contato">Falar com a gente</a><button class="btn soft" id="openPanel2" type="button">Personalizar este site</button></div>
  </div>
</footer>

<!-- ===== PAINEL ===== -->
<style>
.scrim{position:fixed;inset:0;background:rgba(43,32,18,.45);opacity:0;pointer-events:none;transition:opacity .35s;z-index:50;backdrop-filter:blur(2px)}
.scrim.on{opacity:1;pointer-events:auto}
.panel{position:fixed;top:12px;right:12px;bottom:12px;width:min(420px,calc(100% - 24px));background:var(--paper);border:1px solid var(--line);border-radius:24px;z-index:60;transform:translateX(calc(100% + 20px));transition:transform .45s cubic-bezier(.2,.8,.3,1);overflow-y:auto;padding:26px;box-shadow:var(--sh)}
.panel.on{transform:none}
.panel h3{font-size:26px;margin-bottom:4px}
.panel .hint{color:var(--ink2);font-size:14px;margin:0 0 18px;max-width:40ch}
.panel fieldset{border:1px solid var(--line);border-radius:16px;padding:14px 16px;margin:0 0 12px;background:var(--card)}
.panel legend{font-size:12.5px;letter-spacing:.06em;text-transform:uppercase;color:var(--accent);font-weight:600;padding:0 6px}
.panel label{font-size:13px;color:var(--ink2);display:block;margin:11px 0 5px}
.panel input,.panel textarea,.panel select{width:100%;background:var(--paper);border:1px solid var(--line);border-radius:10px;padding:9px 11px;font-size:15px;transition:border-color .3s}
.panel input:focus,.panel textarea:focus,.panel select:focus{border-color:var(--accent);outline:0}
.panel textarea{min-height:62px;resize:vertical}
.swatches{display:flex;gap:9px;margin-top:10px;flex-wrap:wrap}
.swatches button{width:26px;height:26px;border-radius:50%;border:2px solid var(--line);cursor:pointer;transition:transform .3s}
.swatches button:hover{transform:scale(1.2)}
.planedit{border:1px dashed var(--line);border-radius:12px;padding:12px;margin-top:12px}
.planedit .mini{display:flex;justify-content:space-between;align-items:center;gap:10px}
.planedit .mini strong{font-size:14px}
.panel .acts{display:flex;gap:9px;flex-wrap:wrap;margin-top:12px}
.panel .btn{padding:8px 15px;font-size:13.5px}
.panel .close{position:absolute;top:22px;right:22px}
.tiny{font-size:13px;color:var(--accent);margin:10px 0 0;min-height:17px}
</style>
<div class="scrim" id="scrim"></div>
<aside class="panel" id="panel" aria-label="Personalizar o site">
  <button class="icobtn close" id="closePanel" aria-label="Fechar">✕</button>
  <h3>Personalizar</h3>
  <p class="hint">Muda na hora e fica salvo neste navegador. Pra valer pra todo mundo, copia o JSON e me manda.</p>

  <fieldset><legend>Identidade</legend>
    <label for="p-brand">Nome da empresa</label><input id="p-brand">
    <label for="p-tag">Selo de boas-vindas</label><input id="p-tag">
    <label for="p-head">Título principal (use *palavra* pra destacar)</label><textarea id="p-head"></textarea>
    <label for="p-sub">Texto de apoio</label><textarea id="p-sub"></textarea>
  </fieldset>

  <fieldset><legend>Visual</legend>
    <label for="p-accent">Cor principal</label><input type="color" id="p-accent" style="height:42px;padding:3px">
    <div class="swatches" id="swatches"></div>
    <label for="p-theme">Tema</label>
    <select id="p-theme"><option value="auto">Automático (segue o aparelho)</option><option value="light">Claro</option><option value="dark">Escuro (aconchego noturno)</option></select>
  </fieldset>

  <fieldset><legend>Contato</legend>
    <label for="p-tiktok">TikTok</label><input id="p-tiktok" placeholder="@seuusuario">
    <label for="p-discord">Discord</label><input id="p-discord" placeholder="seuusuario">
    <label for="p-dlink">Link do Discord (ID numérico ou convite do servidor)</label><input id="p-dlink" placeholder="https://discord.gg/seuconvite">
    <label for="p-mail">E-mail</label><input id="p-mail" type="email" placeholder="voce@gmail.com">
  </fieldset>

  <fieldset><legend>Planos</legend>
    <div id="planEditor"></div>
    <div class="acts"><button class="btn soft" id="addPlan" type="button">Adicionar plano</button></div>
  </fieldset>

  <fieldset><legend>Salvar e transferir</legend>
    <div class="acts">
      <button class="btn soft" id="exportBtn" type="button">Copiar JSON</button>
      <button class="btn soft" id="importBtn" type="button">Colar JSON</button>
      <button class="btn soft" id="resetBtn" type="button">Padrão</button>
    </div>
    <textarea id="jsonBox" style="display:none;margin-top:10px" spellcheck="false"></textarea>
    <p class="tiny" id="saveMsg"></p>
  </fieldset>
</aside>

<script>
(function(){
  "use strict";
  var KEY='tss-site-v1';
  var OLD_ACCENTS=['#2347F0','#8C6A3F','#4F6B52'];
  var DEFAULTS={
    brand:'The Sites Services',
    tag:'Entra, tem chocolate quente',
    head:'Seu site feito com *calma*, do jeito que você imaginou.',
    sub:'A The Sites Services é uma empresa que cria e vende sites. A gente senta junto, entende o que você precisa e constrói — página de vendas, loja, painel ou sistema — sem pressa e sem termo técnico que ninguém entende.',
    accent:'#2F5A43', theme:'auto', snow:true,
    tiktok:'@vinlumexz00', discord:'vinlumexz00', dlink:'', mail:'vinlumexz@gmail.com',
    plans:[
      {name:'Essencial', price:'R$ 149', unit:'por projeto', desc:'Uma página acolhedora pra apresentar e vender.', best:false,
       items:['Até 5 seções em uma página','Fica bonito no celular','Botão de contato direto','1 rodada de ajustes','Entrega em 5 dias úteis']},
      {name:'Profissional', price:'R$ 349', unit:'por projeto', desc:'O site completo da sua empresa, com várias páginas.', best:true,
       items:['Até 6 páginas','Visual e animações sob medida','Formulário de contato','Aparecer no Google (básico)','3 rodadas de ajustes','Entrega em 10 dias úteis']},
      {name:'Sob medida', price:'R$ 790', unit:'a partir de', desc:'Loja, painel ou sistema com login e banco de dados.', best:false,
       items:['Catálogo, carrinho ou painel interno','Login e níveis de acesso','Ligado ao seu meio de pagamento','Área de administração','Prazo e escopo combinados','30 dias de suporte']}
    ]
  };
  var S=load();

  function load(){ try{var r=localStorage.getItem(KEY); if(r) return merge(JSON.parse(r));}catch(e){} return merge({}); }
  function merge(o){
    var out=JSON.parse(JSON.stringify(DEFAULTS));
    for(var k in o){ if(o[k]!==undefined&&o[k]!==null) out[k]=o[k]; }
    if(!Array.isArray(out.plans)||!out.plans.length) out.plans=JSON.parse(JSON.stringify(DEFAULTS.plans));
    if(OLD_ACCENTS.indexOf(String(out.accent).toUpperCase())>-1) out.accent=DEFAULTS.accent;
    return out;
  }
  function save(){ try{localStorage.setItem(KEY,JSON.stringify(S)); msg('Salvo neste navegador.');}catch(e){ msg('Não deu pra salvar aqui; vale até fechar a página.'); } }
  function msg(t){ var m=$('saveMsg'); if(m){ m.textContent=t; clearTimeout(msg._t); msg._t=setTimeout(function(){m.textContent='';},2600);} }
  function esc(s){ return String(s==null?'':s).replace(/[&<>"]/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c];}); }
  function $(id){ return document.getElementById(id); }

  function apply(){
    document.documentElement.style.setProperty('--accent',S.accent);
    if(S.theme==='auto') document.documentElement.removeAttribute('data-theme');
    else document.documentElement.setAttribute('data-theme',S.theme);
    $('markName').textContent=S.brand; $('footName').textContent=S.brand;
    document.querySelector('.hero .hi b').textContent=S.tag;
    $('headline').innerHTML=esc(S.head).replace(/\*(.+?)\*/g,'<i>$1</i>');
    $('subline').textContent=S.sub;
    document.title=S.brand;
    renderPlans(); renderContact();
    if(window.tssSnow) window.tssSnow();
  }

  function renderPlans(){
    var box=$('planList'); box.innerHTML='';
    S.plans.forEach(function(p){
      var el=document.createElement('article');
      el.className='plan'+(p.best?' best':'');
      el.innerHTML=(p.best?'<span class="tagx">Mais pedido</span>':'')+
        '<h3>'+esc(p.name)+'</h3>'+
        '<div class="price">'+esc(p.price)+'<small>'+esc(p.unit||'')+'</small></div>'+
        '<p class="desc">'+esc(p.desc)+'</p>'+
        '<ul>'+(p.items||[]).map(function(it){return '<li>'+esc(it)+'</li>';}).join('')+'</ul>'+
        '<a class="btn'+(p.best?'':' soft')+'" href="#contato">Quero o '+esc(p.name)+'</a>';
      box.appendChild(el);
    });
  }

  function tiktokUrl(h){
    var u=String(h||'').trim();
    if(/^https?:\/\//i.test(u)) return u;
    u=u.replace(/^@+/,'').replace(/\s+/g,'');
    return u?'https://www.tiktok.com/@'+encodeURIComponent(u):'';
  }
  function discordUrl(link){
    var u=String(link||'').trim();
    if(/^https?:\/\//i.test(u)) return u;
    if(/^\d{15,22}$/.test(u)) return 'https://discord.com/users/'+u;
    return '';
  }
  function setLink(hid,oid,text,url,label){
    var h=$(hid), o=$(oid);
    h.textContent=text||'—';
    if(url){ h.setAttribute('href',url); o.setAttribute('href',url); o.style.display=''; }
    else { h.removeAttribute('href'); o.removeAttribute('href'); o.style.display='none'; }
    if(label) o.textContent=label;
  }
  function renderContact(){
    setLink('tiktokHandle','tiktokOpen',S.tiktok,tiktokUrl(S.tiktok),'Abrir');
    setLink('discordHandle','discordOpen',S.discord,discordUrl(S.dlink),
      /^https?:\/\/(www\.)?discord\.(gg|com\/invite)/i.test(String(S.dlink||''))?'Entrar no servidor':'Abrir');
    var m=$('mailHandle'), card=m.closest('.ct');
    if(S.mail){ m.textContent=S.mail; m.setAttribute('href','mailto:'+S.mail); card.style.display=''; }
    else card.style.display='none';
  }

  document.querySelectorAll('[data-copy]').forEach(function(b){
    var label=b.textContent;
    b.addEventListener('click',function(){
      var el=$(b.getAttribute('data-copy')), txt=el?el.textContent:'';
      function done(){ b.textContent='Copiado ✓'; setTimeout(function(){b.textContent=label;},1600); }
      function fb(){ var ta=document.createElement('textarea'); ta.value=txt; document.body.appendChild(ta); ta.select();
        try{ document.execCommand('copy'); done(); }catch(_){ b.textContent='Copie na mão'; setTimeout(function(){b.textContent=label;},1800); }
        document.body.removeChild(ta); }
      try{ navigator.clipboard.writeText(txt).then(done,fb); }catch(e){ fb(); }
    });
  });

  function openP(){ $('panel').classList.add('on'); $('scrim').classList.add('on'); fillPanel(); }
  function closeP(){ $('panel').classList.remove('on'); $('scrim').classList.remove('on'); }
  if($('openPanel')) $('openPanel').addEventListener('click',openP);
  $('openPanel2').addEventListener('click',openP);
  $('closePanel').addEventListener('click',closeP);
  $('scrim').addEventListener('click',closeP);
  document.addEventListener('keydown',function(e){ if(e.key==='Escape') closeP(); });

  function fillPanel(){
    $('p-brand').value=S.brand; $('p-tag').value=S.tag; $('p-head').value=S.head; $('p-sub').value=S.sub;
    $('p-accent').value=S.accent; $('p-theme').value=S.theme;
    $('p-tiktok').value=S.tiktok; $('p-discord').value=S.discord; $('p-dlink').value=S.dlink||''; $('p-mail').value=S.mail||'';
    renderPlanEditor();
  }
  [['p-brand','brand'],['p-tag','tag'],['p-head','head'],['p-sub','sub'],['p-accent','accent'],
   ['p-tiktok','tiktok'],['p-discord','discord'],['p-dlink','dlink'],['p-mail','mail']].forEach(function(pr){
    $(pr[0]).addEventListener('input',function(){ S[pr[1]]=this.value; apply(); save(); });
  });
  $('p-theme').addEventListener('change',function(){ S.theme=this.value; apply(); save(); });

  ['#2F5A43','#B0463F','#8C5A3C','#2F5D6B','#6B6134','#3E4A3A'].forEach(function(c){
    var b=document.createElement('button'); b.type='button'; b.style.background=c; b.title=c; b.setAttribute('aria-label','Cor '+c);
    b.addEventListener('click',function(){ S.accent=c; $('p-accent').value=c; apply(); save(); });
    $('swatches').appendChild(b);
  });

  function renderPlanEditor(){
    var box=$('planEditor'); box.innerHTML='';
    S.plans.forEach(function(p,i){
      var d=document.createElement('div'); d.className='planedit';
      d.innerHTML='<div class="mini"><strong>Plano '+(i+1)+'</strong><button class="btn soft" type="button" data-del="1">Remover</button></div>'+
        '<label>Nome</label><input data-k="name" value="'+esc(p.name)+'">'+
        '<label>Preço</label><input data-k="price" value="'+esc(p.price)+'">'+
        '<label>Observação do preço</label><input data-k="unit" value="'+esc(p.unit||'')+'">'+
        '<label>Descrição</label><input data-k="desc" value="'+esc(p.desc)+'">'+
        '<label>Itens (um por linha)</label><textarea data-k="items">'+esc((p.items||[]).join('\n'))+'</textarea>'+
        '<label><input type="checkbox" data-k="best" style="width:auto;margin-right:8px">Marcar como "Mais pedido"</label>';
      var cb=d.querySelector('[data-k="best"]'); if(p.best) cb.checked=true;
      d.querySelectorAll('[data-k]').forEach(function(inp){
        inp.addEventListener('input',function(){
          var k=inp.getAttribute('data-k');
          if(k==='items') S.plans[i].items=inp.value.split('\n').filter(function(x){return x.trim();});
          else if(k==='best'){ if(inp.checked){ S.plans.forEach(function(q){q.best=false;}); S.plans[i].best=true; } else S.plans[i].best=false; }
          else S.plans[i][k]=inp.value;
          apply(); save();
          if(k==='best') renderPlanEditor();
        });
      });
      d.querySelector('[data-del]').addEventListener('click',function(){
        if(S.plans.length<=1){ msg('Deixe pelo menos um plano.'); return; }
        S.plans.splice(i,1); apply(); save(); renderPlanEditor();
      });
      box.appendChild(d);
    });
  }
  $('addPlan').addEventListener('click',function(){
    S.plans.push({name:'Novo plano',price:'R$ 0',unit:'por projeto',desc:'Descreva este plano.',best:false,items:['Primeiro item']});
    apply(); save(); renderPlanEditor();
  });

  $('exportBtn').addEventListener('click',function(){
    var box=$('jsonBox'); box.style.display='block'; box.value=JSON.stringify(S,null,2); box.select();
    try{ navigator.clipboard.writeText(box.value).then(function(){msg('JSON copiado.');},function(){msg('Copie o texto da caixa.');}); }
    catch(e){ msg('Copie o texto da caixa.'); }
  });
  $('importBtn').addEventListener('click',function(){
    var box=$('jsonBox');
    if(box.style.display==='none'||!box.value.trim()){ box.style.display='block'; box.value=''; box.placeholder='Cole o JSON aqui e clique de novo.'; box.focus(); return; }
    try{ S=merge(JSON.parse(box.value)); apply(); save(); fillPanel(); msg('Pronto, aplicado.'); }
    catch(e){ msg('Esse JSON não é válido.'); }
  });
  $('resetBtn').addEventListener('click',function(){ S=merge({}); apply(); save(); fillPanel(); msg('Voltou ao padrão.'); });

  /* pisca-pisca */
  (function(){
    var box=$('lights'); if(!box) return;
    var cols=['var(--mel)','var(--berry)','#F3F6F8','#4F8A5F'];
    for(var i=0;i<26;i++){
      var d=document.createElement('i');
      d.style.background=cols[i%4];
      d.style.boxShadow='0 0 9px '+cols[i%4];
      d.style.animationDelay=(i*0.19).toFixed(2)+'s';
      box.appendChild(d);
    }
  })();

  /* neve */
  (function(){
    var cv=$('snow'); if(!cv) return;
    var ctx=cv.getContext('2d'); if(!ctx) return;
    var flakes=[], raf=null, still=false;
    try{ still=window.matchMedia('(prefers-reduced-motion: reduce)').matches; }catch(e){}
    function on(){ return S.snow!==false; }
    function size(){
      var d=Math.min(window.devicePixelRatio||1,2);
      cv.width=Math.floor(innerWidth*d); cv.height=Math.floor(innerHeight*d);
      ctx.setTransform(d,0,0,d,0,0);
    }
    function seed(){
      flakes=[];
      var n=Math.round(Math.max(28,Math.min(90,innerWidth/15)));
      for(var i=0;i<n;i++) flakes.push({x:Math.random()*innerWidth,y:Math.random()*innerHeight,
        r:Math.random()*2.1+0.9,s:Math.random()*0.45+0.22,d:Math.random()*6.28});
    }
    function color(){
      var bg=getComputedStyle(document.body).backgroundColor||'';
      var m=bg.match(/\d+/g);
      var lum=m?(0.299*+m[0]+0.587*+m[1]+0.114*+m[2]):240;
      return lum>150?'rgba(120,146,170,':'rgba(255,255,255,';
    }
    var base=color();
    function draw(){
      ctx.clearRect(0,0,innerWidth,innerHeight);
      for(var i=0;i<flakes.length;i++){
        var f=flakes[i];
        ctx.fillStyle=base+(0.3+f.r/7).toFixed(2)+')';
        ctx.beginPath(); ctx.arc(f.x,f.y,f.r,0,6.283); ctx.fill();
      }
    }
    function step(){
      for(var i=0;i<flakes.length;i++){
        var f=flakes[i];
        f.y+=f.s; f.d+=0.009; f.x+=Math.sin(f.d)*0.32;
        if(f.y>innerHeight+5){ f.y=-5; f.x=Math.random()*innerWidth; }
        if(f.x<-5) f.x=innerWidth+5; else if(f.x>innerWidth+5) f.x=-5;
      }
      draw(); raf=requestAnimationFrame(step);
    }
    function start(){
      if(raf) cancelAnimationFrame(raf); raf=null;
      size(); if(!flakes.length) seed();
      if(!on()){ ctx.clearRect(0,0,innerWidth,innerHeight); return; }
      base=color();
      if(still) draw(); else raf=requestAnimationFrame(step);
    }
    var t=null;
    window.addEventListener('resize',function(){ clearTimeout(t); t=setTimeout(function(){ seed(); start(); },220);},{passive:true});
    var btn=$('snowBtn');
    function label(){ btn.setAttribute('aria-pressed',on()?'true':'false'); btn.title=on()?'Desligar a neve':'Ligar a neve'; }
    btn.addEventListener('click',function(){ S.snow=!on(); save(); label(); start(); });
    label(); start();
    window.tssSnow=start;
  })();

  apply();
})();
</script>
</body>
</html>
