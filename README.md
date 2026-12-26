<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Do Zero ao ITA v7 — Blocos Rígidos &amp; Player Nativo</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #F4F6F9; --surface: #FFFFFF; --surface-alt: #F8FAFC;
      --border: #E2E8F0; --border-strong: #CBD5E1;
      --text: #0F172A; --text-secondary: #475569; --text-muted: #64748B;
      --primary: #1D4ED8; --primary-hover: #1E40AF; --primary-light: #EFF6FF; --primary-border: #BFDBFE;
      --success: #059669; --success-light: #ECFDF5; --success-border: #A7F3D0;
      --warning: #D97706; --warning-light: #FFFBEB; --warning-border: #FDE68A;
      --danger: #DC2626; --danger-light: #FEF2F2; --danger-border: #FECACA;
      --radius: 10px; --radius-sm: 6px;
      --font-sans: 'Inter', system-ui, -apple-system, sans-serif;
      --font-mono: 'JetBrains Mono', ui-monospace, monospace;
    }
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html, body { min-height: 100%; background: var(--bg); color: var(--text); font-family: var(--font-sans); font-size: 14px; line-height: 1.6; }
    .app { display: grid; grid-template-columns: 300px 1fr; min-height: 100vh; }
    .sidebar { background: var(--surface); border-right: 1px solid var(--border); display: flex; flex-direction: column; position: sticky; top: 0; height: 100vh; overflow-y: auto; }
    .brand { padding: 18px 16px; border-bottom: 1px solid var(--border); display: flex; align-items: center; gap: 12px; }
    .brand-icon { width: 40px; height: 40px; border-radius: 8px; background: var(--primary); color: #fff; font-family: var(--font-mono); font-weight: 700; display: grid; place-items: center; font-size: 13px; flex-shrink: 0; }
    .brand-title { font-weight: 700; font-size: 15px; line-height: 1.2; }
    .brand-sub { font-size: 11px; color: var(--text-muted); margin-top: 2px; }
    .progress-box { padding: 14px 16px; border-bottom: 1px solid var(--border); background: var(--surface-alt); }
    .progress-label { display: flex; justify-content: space-between; font-size: 12px; font-weight: 600; margin-bottom: 6px; }
    .progress-bar { height: 8px; background: var(--border); border-radius: 99px; overflow: hidden; }
    .progress-fill { height: 100%; background: var(--success); transition: width 0.3s ease; width: 0%; }
    .nav-list { padding: 12px 10px; flex: 1; display: flex; flex-direction: column; gap: 6px; }
    .nav-item { display: flex; align-items: center; justify-content: space-between; gap: 8px; padding: 10px 12px; border-radius: var(--radius-sm); border: 1px solid transparent; cursor: pointer; background: transparent; width: 100%; text-align: left; font: inherit; transition: all 0.15s; }
    .nav-item:hover:not(.locked) { background: var(--surface-alt); border-color: var(--border); }
    .nav-item.active { background: var(--primary-light); border-color: var(--primary-border); color: var(--primary); font-weight: 600; }
    .nav-item.locked { opacity: 0.55; cursor: not-allowed; }
    .nav-left { display: flex; align-items: center; gap: 10px; min-width: 0; }
    .nav-num { width: 24px; height: 24px; border-radius: 6px; background: var(--surface-alt); border: 1px solid var(--border); display: grid; place-items: center; font-size: 11px; font-weight: 700; font-family: var(--font-mono); flex-shrink: 0; }
    .nav-item.active .nav-num { background: var(--primary); color: #fff; border-color: var(--primary); }
    .nav-item.done .nav-num { background: var(--success); color: #fff; border-color: var(--success); }
    .nav-title { font-size: 13px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .nav-meta { font-size: 11px; color: var(--text-muted); font-family: var(--font-mono); }
    .badge { font-size: 10px; font-weight: 700; padding: 2px 6px; border-radius: 99px; white-space: nowrap; }
    .badge-ok { background: var(--success-light); color: var(--success); border: 1px solid var(--success-border); }
    .badge-lock { background: var(--surface-alt); color: var(--text-muted); border: 1px solid var(--border); }
    .badge-open { background: var(--primary-light); color: var(--primary); border: 1px solid var(--primary-border); }
    .sidebar-footer { padding: 12px 16px; border-top: 1px solid var(--border); display: flex; flex-direction: column; gap: 8px; }
    .btn { display: inline-flex; align-items: center; justify-content: center; gap: 6px; padding: 8px 14px; border-radius: var(--radius-sm); font: inherit; font-weight: 600; font-size: 13px; cursor: pointer; border: 1px solid var(--border-strong); background: var(--surface); color: var(--text); transition: all 0.15s; }
    .btn:hover { background: var(--surface-alt); }
    .btn-primary { background: var(--primary); color: #fff; border-color: var(--primary); }
    .btn-primary:hover { background: var(--primary-hover); }
    .btn-success { background: var(--success); color: #fff; border-color: var(--success); }
    .btn-danger { color: var(--danger); border-color: var(--danger-border); background: var(--danger-light); }
    .main { padding: 24px 32px; max-width: 1060px; width: 100%; margin: 0 auto; }
    .header-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px 24px; margin-bottom: 20px; }
    .header-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 16px; flex-wrap: wrap; }
    .header-kicker { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.06em; color: var(--primary); font-family: var(--font-mono); margin-bottom: 4px; }
    .header-title { font-size: 24px; font-weight: 700; line-height: 1.25; }
    .header-obj { color: var(--text-secondary); margin-top: 6px; font-size: 14px; }
    .tabs { display: flex; gap: 8px; border-bottom: 1px solid var(--border); margin-bottom: 20px; flex-wrap: wrap; }
    .tab-btn { padding: 10px 16px; background: transparent; border: none; border-bottom: 2px solid transparent; font: inherit; font-weight: 600; color: var(--text-secondary); cursor: pointer; }
    .tab-btn.active { color: var(--primary); border-bottom-color: var(--primary); }
    .card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px; margin-bottom: 16px; }
    .player-shell { background: #0F172A; border-radius: var(--radius); overflow: hidden; border: 1px solid var(--border-strong); }
    .player-frame-wrap { position: relative; width: 100%; padding-top: 56.25%; background: #020617; }
    .player-frame-wrap iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
    .player-toolbar { display: flex; justify-content: space-between; align-items: center; gap: 10px; padding: 12px 16px; background: var(--surface-alt); border-top: 1px solid var(--border); flex-wrap: wrap; }
    .player-status { font-size: 12px; color: var(--text-secondary); }
    .mirror-group { display: flex; gap: 6px; flex-wrap: wrap; }
    .q-card { border: 1px solid var(--border); border-radius: var(--radius); padding: 18px; margin-bottom: 14px; background: var(--surface); }
    .q-header { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 8px; }
    .q-num { font-family: var(--font-mono); font-size: 12px; font-weight: 700; color: var(--primary); }
    .q-src { font-size: 11px; font-weight: 600; padding: 2px 8px; border-radius: 99px; background: var(--surface-alt); border: 1px solid var(--border); color: var(--text-secondary); }
    .q-text { font-weight: 500; margin-bottom: 12px; color: var(--text); }
    .opt-list { display: flex; flex-direction: column; gap: 8px; }
    .opt-btn { display: flex; gap: 10px; align-items: flex-start; text-align: left; padding: 10px 12px; border-radius: var(--radius-sm); border: 1px solid var(--border); background: var(--surface); cursor: pointer; font: inherit; transition: all 0.12s; }
    .opt-btn:hover { background: var(--surface-alt); border-color: var(--border-strong); }
    .opt-btn.selected { border-color: var(--primary); background: var(--primary-light); }
    .opt-btn.correct { border-color: var(--success); background: var(--success-light); color: #065F46; font-weight: 600; }
    .opt-btn.wrong { border-color: var(--danger); background: var(--danger-light); color: #991B1B; }
    .opt-letter { font-family: var(--font-mono); font-weight: 700; flex-shrink: 0; }
    .q-exp { margin-top: 10px; padding: 10px 12px; border-radius: var(--radius-sm); background: var(--surface-alt); border-left: 3px solid var(--primary); font-size: 13px; color: var(--text-secondary); display: none; }
    .q-exp.show { display: block; }
    .result-banner { padding: 16px 20px; border-radius: var(--radius); margin-top: 16px; border: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; }
    .result-pass { background: var(--success-light); border-color: var(--success-border); color: #065F46; }
    .result-fail { background: var(--warning-light); border-color: var(--warning-border); color: #92400E; }
    .summary-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; margin-bottom: 16px; }
    .summary-box { background: var(--surface-alt); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 14px; }
    .summary-box h4 { font-size: 12px; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 6px; }
    .game-box { background: var(--surface-alt); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px; }
    .game-q { font-size: 18px; font-weight: 700; margin: 12px 0; font-family: var(--font-mono); }
    @media (max-width: 860px) {
      .app { grid-template-columns: 1fr; }
      .sidebar { position: relative; height: auto; border-right: none; border-bottom: 1px solid var(--border); }
      .main { padding: 16px; }
    }
  </style>
</head>
<body>
<div class="app">
  <aside class="sidebar">
    <div class="brand">
      <div class="brand-icon">ITA</div>
      <div>
        <div class="brand-title">Do Zero ao ITA v7</div>
        <div class="brand-sub">Blocos Rígidos · 70 Questões</div>
      </div>
    </div>
    <div class="progress-box">
      <div class="progress-label">
        <span>Progresso Geral</span>
        <span id="overallPct">0%</span>
      </div>
      <div class="progress-bar"><div class="progress-fill" id="overallFill"></div></div>
    </div>
    <nav class="nav-list" id="navList"></nav>
    <div class="sidebar-footer">
      <div style="font-size:11px;color:var(--text-muted);">Regra: acerte ≥ 70% (7/10) para liberar o próximo bloco rígido.</div>
      <button class="btn btn-danger" onclick="resetProgress()">Resetar progresso</button>
    </div>
  </aside>

  <main class="main" id="mainContent"></main>
</div>

<script>
const BLOCKS = [
  {
    id: 'portugues',
    num: 1,
    name: 'Português',
    kicker: 'BLOCO RÍGIDO 01 · LINGUAGENS',
    objective: 'Dominar interpretação textual, coesão/coerência, funções da linguagem, figuras de linguagem e estrutura dissertativo-argumentativa.',
    videos: [
      { id: 'VRQtqA3Fbeo', label: 'Aula Principal: Redação & Estrutura' },
      { id: 'UGnRYab1zr8', label: 'Espelho: Maratona Linguagens' }
    ],
    topics: [
      { title: 'Coesão e Coerência', desc: 'Anáfora, catáfora, conectivos argumentativos e progressão temática.' },
      { title: 'Funções da Linguagem', desc: 'Referencial, emotiva, conativa, fática, metalinguística e poética.' },
      { title: 'Figuras de Linguagem', desc: 'Metáfora, metonímia, ironia, antítese, paradoxo e eufemismo.' }
    ],
    questions: [
      { src: 'ENEM', q: 'Quando um texto usa o pronome "isso" para retomar uma ideia inteira já apresentada no parágrafo anterior, ocorre:', opts: ['Catáfora lexical', 'Anáfora referencial', 'Elipse verbal', 'Hipérbato', 'Polissíndeto'], ans: 1, exp: 'A anáfora retoma um termo ou ideia já mencionada anteriormente no texto.' },
      { src: 'ENEM', q: 'A função da linguagem predominante em um manual de instruções técnicas é:', opts: ['Poética', 'Fática', 'Referencial', 'Emotiva', 'Metalinguística'], ans: 2, exp: 'A função referencial (denotativa) prioriza a informação objetiva e impessoal.' },
      { src: 'FUVEST', q: 'Na frase "Li Machado de Assis durante as férias", há exemplo de:', opts: ['Metáfora', 'Metonímia', 'Antítese', 'Paradoxo', 'Pleonasmo'], ans: 1, exp: 'Substituir a obra pelo autor caracteriza metonímia.' },
      { src: 'UNICAMP', q: 'Um anúncio publicitário que diz "Compre agora e mude sua vida!" prioriza a função:', opts: ['Conativa (apelativa)', 'Emotiva', 'Referencial', 'Fática', 'Poética'], ans: 0, exp: 'O uso do imperativo voltado ao interlocutor caracteriza a função conativa.' },
      { src: 'Original / ENEM', q: 'Qual conectivo expressa corretamente uma relação de concessão?', opts: ['Portanto', 'Embora', 'Porque', 'Logo', 'Assim'], ans: 1, exp: '"Embora" introduz uma oração subordinada adverbial concessiva.' },
      { src: 'ITA', q: 'Assinale a alternativa em que há paradoxo (oxímoro):', opts: ['O vento soprou forte.', 'Era uma luz escura que guiava o caminho.', 'Os pássaros cantavam ao amanhecer.', 'Estudou muito, logo passou.', 'Ele é rápido como um raio.'], ans: 1, exp: 'A expressão "luz escura" reúne ideias logicamente contraditórias em um mesmo conceito.' },
      { src: 'ENEM', q: 'Na dissertação-argumentativa do ENEM, a proposta de intervenção deve conter:', opts: ['Apenas opinião pessoal', 'Agente, ação, meio/modo, efeito e detalhamento', 'Citação em latim obrigatória', 'Resumo histórico apenas', 'Título em caixa alta'], ans: 1, exp: 'A Competência 5 avalia os cinco elementos válidos da proposta de intervenção.' },
      { src: 'FUVEST', q: 'O termo "contudo" pode ser substituído sem alteração de sentido por:', opts: ['Por conseguinte', 'Todavia', 'Visto que', 'Conquanto', 'Portanto'], ans: 1, exp: '"Contudo" e "todavia" são conjunções coordenativas adversativas.' },
      { src: 'Original / ITA', q: 'Em "O silêncio gritava naquela sala vazia", ocorre:', opts: ['Prosopopeia (personificação)', 'Eufemismo', 'Assíndeto', 'Anacoluto', 'Zeugma'], ans: 0, exp: 'Atribuir a ação humana de "gritar" ao "silêncio" é personificação/prosopopeia.' },
      { src: 'ENEM', q: 'Quando o código é usado para explicar o próprio código (ex.: um dicionário definindo palavras), tem-se a função:', opts: ['Fática', 'Poética', 'Metalinguística', 'Conativa', 'Emotiva'], ans: 2, exp: 'A metalinguagem ocorre quando a linguagem se volta sobre si mesma.' }
    ]
  },
  {
    id: 'matematica',
    num: 2,
    name: 'Matemática',
    kicker: 'BLOCO RÍGIDO 02 · EXATAS',
    objective: 'Consolidar álgebra, funções, geometria plana/espacial, probabilidade, combinatória e trigonometria para ENEM e ITA.',
    videos: [
      { id: 'NS0GQySyg_0', label: 'Aulão Completo: Revisão Matemática (3h)' }
    ],
    topics: [
      { title: 'Funções e Logaritmos', desc: 'Afim, quadrática, exponencial, logarítmica e estudo do sinal.' },
      { title: 'Combinatória e Probabilidade', desc: 'Princípio fundamental da contagem, arranjos, combinações e eventos independentes.' },
      { title: 'Geometria e Trigonometria', desc: 'Relações métricas no triângulo retângulo, áreas e volumes.' }
    ],
    questions: [
      { src: 'ENEM', q: 'Se f(x) = 2x + 3, qual é o valor de f(5)?', opts: ['10', '11', '12', '13', '15'], ans: 3, exp: 'f(5) = 2·5 + 3 = 10 + 3 = 13.' },
      { src: 'ITA', q: 'Qual é o valor de log₂(32)?', opts: ['3', '4', '5', '6', '8'], ans: 2, exp: 'Como 2⁵ = 32, tem-se log₂(32) = 5.' },
      { src: 'ENEM', q: 'As raízes da equação x² - 5x + 6 = 0 são:', opts: ['1 e 6', '2 e 3', '-2 e -3', '1 e 5', '3 e 4'], ans: 1, exp: 'Soma = 5 e produto = 6, logo as raízes são 2 e 3.' },
      { src: 'Original / ENEM', q: 'Um produto de R$ 200,00 sofre desconto de 15%. Qual o novo preço?', opts: ['R$ 160,00', 'R$ 165,00', 'R$ 170,00', 'R$ 175,00', 'R$ 185,00'], ans: 2, exp: '15% de 200 = 30. Logo, 200 - 30 = R$ 170,00.' },
      { src: 'FUVEST', q: 'De quantas maneiras distintas podemos escolher 2 pessoas de um grupo de 5?', opts: ['5', '8', '10', '15', '20'], ans: 2, exp: 'Combinação C(5,2) = (5 × 4) / 2 = 10.' },
      { src: 'ENEM', q: 'Ao lançar um dado comum de 6 faces, a probabilidade de sair um número par é:', opts: ['1/6', '1/3', '1/2', '2/3', '5/6'], ans: 2, exp: 'Há 3 números pares (2, 4, 6) em 6 possíveis: 3/6 = 1/2.' },
      { src: 'Original / ITA', q: 'Em um triângulo retângulo de catetos 6 cm e 8 cm, a hipotenusa mede:', opts: ['9 cm', '10 cm', '11 cm', '12 cm', '14 cm'], ans: 1, exp: 'Pelo Teorema de Pitágoras: h² = 6² + 8² = 36 + 64 = 100 ⇒ h = 10 cm.' },
      { src: 'ENEM', q: 'Qual é o valor de sen(30°) + cos(60°)?', opts: ['0', '0,5', '1', '1,5', '2'], ans: 2, exp: 'sen(30°) = 1/2 e cos(60°) = 1/2, logo a soma é 1.' },
      { src: 'UNICAMP', q: 'O volume de um cubo de aresta 3 cm é:', opts: ['9 cm³', '18 cm³', '24 cm³', '27 cm³', '36 cm³'], ans: 3, exp: 'V = a³ = 3³ = 27 cm³.' },
      { src: 'Original / ENEM', q: 'A soma dos 5 primeiros termos da PA (2, 4, 6, 8, 10) é:', opts: ['20', '24', '28', '30', '32'], ans: 3, exp: 'S₅ = (2 + 10) × 5 / 2 = 30.' }
    ]
  },
  {
    id: 'historia',
    num: 3,
    name: 'História',
    kicker: 'BLOCO RÍGIDO 03 · HUMANAS',
    objective: 'Compreender Antiguidade, Idade Média, Era Moderna, Revoluções, História do Brasil e Mundo Contemporâneo.',
    videos: [
      { id: 'cuHddXfinDE', label: 'Toda a História do ENEM — Revisão' },
      { id: 'AiY1zt7sXs0', label: 'Espelho: Questões de Humanas' }
    ],
    topics: [
      { title: 'Brasil Colônia e Império', desc: 'Economia açucareira, mineração, vinda da corte e abolição.' },
      { title: 'Revoluções Modernas', desc: 'Revolução Francesa, Revolução Industrial e Iluminismo.' },
      { title: 'Século XX', desc: 'Guerras Mundiais, Guerra Fria e Redemocratização do Brasil.' }
    ],
    questions: [
      { src: 'ENEM', q: 'A Revolução Francesa de 1789 teve como lema central:', opts: ['Paz, Terra e Pão', 'Liberdade, Igualdade e Fraternidade', 'Ordem e Progresso', 'Deus, Pátria e Família', 'Unidade e Trabalho'], ans: 1, exp: 'O lema iluminista da Revolução Francesa foi Liberdade, Igualdade e Fraternidade.' },
      { src: 'ENEM', q: 'Qual lei extinguiu oficialmente a escravidão no Brasil em 13 de maio de 1888?', opts: ['Lei Eusébio de Queirós', 'Lei do Ventre Livre', 'Lei dos Sexagenários', 'Lei Áurea', 'Lei de Terras'], ans: 3, exp: 'A Lei Áurea, assinada pela Princesa Isabel em 1888, aboliu a escravidão no Brasil.' },
      { src: 'FUVEST', q: 'A Primeira Revolução Industrial teve início na segunda metade do século XVIII na:', opts: ['França', 'Alemanha', 'Inglaterra', 'Itália', 'Espanha'], ans: 2, exp: 'A Inglaterra reunia capitais, carvão, ferro, cercamentos e mercado consumidor.' },
      { src: 'Original / ENEM', q: 'O período de 1964 a 1985 na história brasileira é conhecido como:', opts: ['República Velha', 'Era Vargas', 'Ditadura Militar', 'Estado Novo', 'Nova República'], ans: 2, exp: 'O regime militar brasileiro durou de 1964 até a eleição indireta de 1985.' },
      { src: 'UNICAMP', q: 'A Guerra Fria caracterizou-se pela disputa geopolítica entre:', opts: ['Inglaterra e França', 'EUA e URSS', 'China e Japão', 'Alemanha e Rússia', 'Brasil e Argentina'], ans: 1, exp: 'Foi a polarização ideológica, militar e econômica entre EUA e União Soviética.' },
      { src: 'ENEM', q: 'A Proclamação da República no Brasil ocorreu em:', opts: ['7 de setembro de 1822', '13 de maio de 1888', '15 de novembro de 1889', '1º de maio de 1943', '5 de outubro de 1988'], ans: 2, exp: 'Marechal Deodoro da Fonseca proclamou a República em 15 de novembro de 1889.' },
      { src: 'Original / FUVEST', q: 'O Iluminismo defendia principalmente:', opts: ['Absolutismo monárquico', 'Uso da razão e direitos naturais', 'Mercantilismo estatal rígido', 'Servidão feudal', 'Monopólio religioso sobre a ciência'], ans: 1, exp: 'Os pensadores iluministas valorizavam a razão, a liberdade e a separação dos poderes.' },
      { src: 'ENEM', q: 'A Constituição Federal brasileira atualmente em vigor é a de:', opts: ['1891', '1934', '1946', '1967', '1988'], ans: 4, exp: 'A Constituição Cidadã foi promulgada em 5 de outubro de 1988.' },
      { src: 'Original / ENEM', q: 'A economia açucareira no Brasil Colônia baseava-se no sistema de:', opts: ['Minifúndio policultor', 'Plantation', 'Indústria manufatureira', 'Coletivismo agrário', 'Feudalismo europeu'], ans: 1, exp: 'O plantation unia latifúndio, monocultura, trabalho escravizado e exportação.' },
      { src: 'FUVEST', q: 'A queda do Muro de Berlim (1989) é um marco simbólico do fim da:', opts: ['Primeira Guerra Mundial', 'Segunda Guerra Mundial', 'Guerra Fria', 'Revolução Industrial', 'Idade Média'], ans: 2, exp: 'A queda do muro simbolizou o colapso do bloco soviético e o fim da Guerra Fria.' }
    ]
  },
  {
    id: 'filosofia',
    num: 4,
    name: 'Filosofia',
    kicker: 'BLOCO RÍGIDO 04 · HUMANAS',
    objective: 'Analisar Filosofia Antiga, Moderna, Epistemologia, Ética e Filosofia Política com foco em argumentação conceitual.',
    videos: [
      { id: 'AiY1zt7sXs0', label: 'Questões de Humanas que caem todo ano' },
      { id: 'UGnRYab1zr8', label: 'Espelho: Maratona Humanas' }
    ],
    topics: [
      { title: 'Sócrates, Platão e Aristóteles', desc: 'Maiêutica, Mundo das Ideias e Ética da virtude.' },
      { title: 'Racionalismo e Empirismo', desc: 'Descartes, Locke, Hume e a síntese de Kant.' },
      { title: 'Contratualismo e Ética', desc: 'Hobbes, Locke, Rousseau e o Imperativo Categórico.' }
    ],
    questions: [
      { src: 'ENEM', q: 'O método socrático que consiste em formular perguntas para fazer o interlocutor descobrir a verdade chama-se:', opts: ['Dialética hegeliana', 'Maiêutica', 'Indução bacônica', 'Escolástica', 'Positivismo'], ans: 1, exp: 'A maiêutica ("parto das ideias") levava o interlocutor a questionar suas certezas.' },
      { src: 'ENEM', q: 'A frase "Penso, logo existo" (Cogito, ergo sum) é atribuída a:', opts: ['Platão', 'Aristóteles', 'René Descartes', 'John Locke', 'David Hume'], ans: 2, exp: 'Descartes chegou ao cogito por meio da dúvida metódica.' },
      { src: 'Original / ENEM', q: 'Para John Locke, a mente humana ao nascer é uma:', opts: ['Ideia inata perfeita', 'Tábula rasa', 'Alma imutável', 'Cópia do mundo inteligível', 'Estrutura a priori'], ans: 1, exp: 'No empirismo de Locke, o conhecimento deriva da experiência sensorial.' },
      { src: 'FUVEST', q: 'Na Alegoria da Caverna, Platão contrapõe:', opts: ['Ciência e religião', 'Mundo sensível e mundo inteligível', 'Feudalismo e capitalismo', 'Ética e política', 'Razão e fé medieval'], ans: 1, exp: 'As sombras representam as aparências sensíveis; a luz solar representa o conhecimento verdadeiro.' },
      { src: 'ENEM', q: 'Segundo Immanuel Kant, o agir moral deve obedecer ao:', opts: ['Instinto natural', 'Princípio do prazer', 'Imperativo categórico', 'Consenso da maioria apenas', 'Lucro individual'], ans: 2, exp: 'A deontologia kantiana exige agir segundo máximas universalizáveis.' },
      { src: 'UNICAMP', q: 'Qual filósofo escreveu "O Leviatã" e defendeu um Estado forte para evitar a "guerra de todos contra todos"?', opts: ['Jean-Jacques Rousseau', 'Thomas Hobbes', 'Aristóteles', 'Sócrates', 'Montesquieu'], ans: 1, exp: 'Hobbes defendia o contrato social para superar a insegurança do estado de natureza.' },
      { src: 'Original / ENEM', q: 'Para Aristóteles, a felicidade (eudaimonia) é alcançada por meio da:', opts: ['Riqueza material ilimitada', 'Vida virtuosa e uso da razão', 'Renúncia total à sociedade', 'Fama política momentânea', 'Sorte aleatória'], ans: 1, exp: 'A virtude ética encontra-se na justa medida orientada pela prudência.' },
      { src: 'ENEM', q: 'Para Jean-Jacques Rousseau, o que corrompeu a bondade natural do ser humano foi:', opts: ['A linguagem falada', 'A propriedade privada', 'A agricultura simples', 'A família nuclear', 'A música'], ans: 1, exp: 'No Discurso sobre a Origem da Desigualdade, Rousseau aponta a propriedade privada como marco da corrupção.' },
      { src: 'Original / FUVEST', q: 'A filosofia nasceu na Grécia Antiga com a passagem do pensamento:', opts: ['Científico para o mítico', 'Mítico para o racional (logos)', 'Industrial para o agrário', 'Feudal para o burguês', 'Oral para o religioso'], ans: 1, exp: 'Os pré-socráticos buscaram explicações racionais e naturais (arché) para o cosmos.' },
      { src: 'ENEM', q: 'A frase "O inferno são os outros" está associada ao existencialismo de:', opts: ['Jean-Paul Sartre', 'Santo Agostinho', 'Tomás de Aquino', 'Francis Bacon', 'Auguste Comte'], ans: 0, exp: 'Sartre reflete sobre o olhar do outro e a responsabilidade da liberdade humana.' }
    ]
  },
  {
    id: 'sociologia',
    num: 5,
    name: 'Sociologia',
    kicker: 'BLOCO RÍGIDO 05 · HUMANAS',
    objective: 'Entender os clássicos da Sociologia, cultura, indústria cultural, desigualdade social, trabalho e movimentos sociais.',
    videos: [
      { id: 'UGnRYab1zr8', label: 'Maratona ENEM: Humanas & Sociologia' },
      { id: 'AiY1zt7sXs0', label: 'Espelho: Questões de Humanas' }
    ],
    topics: [
      { title: 'Clássicos da Sociologia', desc: 'Durkheim (fato social), Weber (ação social) e Marx (luta de classes).' },
      { title: 'Cultura e Indústria Cultural', desc: 'Etnocentrismo, relativismo cultural e padronização midiática.' },
      { title: 'Trabalho e Cidadania', desc: 'Direitos civis, políticos, sociais e precarização do trabalho.' }
    ],
    questions: [
      { src: 'ENEM', q: 'Segundo Émile Durkheim, o objeto de estudo da Sociologia é o:', opts: ['Inconsciente coletivo', 'Fato social', 'Ação individual isolada', 'Livre-arbítrio absoluto', 'Instinto biológico'], ans: 1, exp: 'O fato social é marcado pela coercitividade, exterioridade e generalidade.' },
      { src: 'ENEM', q: 'O conceito de "etnocentrismo" refere-se a:', opts: ['Valorizar todas as culturas igualmente', 'Julgar outras culturas a partir dos valores da própria cultura', 'Estudar línguas antigas', 'Defender a preservação ambiental', 'Promover o sincretismo'], ans: 1, exp: 'O etnocentrismo coloca a própria cultura como parâmetro superior de avaliação.' },
      { src: 'FUVEST', q: 'A expressão "Indústria Cultural" foi cunhada por:', opts: ['Durkheim e Comte', 'Adorno e Horkheimer', 'Marx e Engels', 'Weber e Bourdieu', 'Foucault e Bauman'], ans: 1, exp: 'Os pensadores da Escola de Frankfurt analisaram a mercantilização da cultura de massa.' },
      { src: 'Original / ENEM', q: 'Para Max Weber, a Sociologia deve compreender o sentido subjetivo da:', opts: ['Ação social', 'Estrutura genética', 'Mais-valia', 'Solidariedade orgânica', 'Luta armada'], ans: 0, exp: 'Weber propôs a Sociologia compreensiva focada na ação social.' },
      { src: 'ENEM', q: 'Na teoria de Karl Marx, o lucro extraído do trabalho não pago ao operário denomina-se:', opts: ['Mais-valia', 'Fato social', 'Habitus', 'Modernidade líquida', 'Anomia'], ans: 0, exp: 'A mais-valia é a diferença entre o valor produzido pelo trabalhador e o salário recebido.' },
      { src: 'Original / ENEM', q: 'O conceito de "modernidade líquida", que destaca a fluidez das relações sociais contemporâneas, é de:', opts: ['Zygmunt Bauman', 'Émile Durkheim', 'Auguste Comte', 'Karl Marx', 'Max Weber'], ans: 0, exp: 'Bauman descreve a instabilidade dos laços, empregos e identidades na contemporaneidade.' },
      { src: 'UNICAMP', q: 'Quando uma sociedade perde suas referências normativas e regras morais, Durkheim chama esse estado de:', opts: ['Anomia', 'Alienação', 'Burocracia', 'Hegemonia', 'Etnocentrismo'], ans: 0, exp: 'A anomia ocorre quando há fraqueza ou ausência de coesão nas normas sociais.' },
      { src: 'ENEM', q: 'A cidadania plena, segundo T. H. Marshall, envolve direitos:', opts: ['Apenas trabalhistas', 'Civis, políticos e sociais', 'Apenas religiosos', 'Apenas militares', 'Exclusivamente privados'], ans: 1, exp: 'Marshall divide a cidadania moderna nessas três dimensões complementares.' },
      { src: 'Original / ENEM', q: 'A divisão de classes em "burguesia" e "proletariado" é central no pensamento de:', opts: ['Max Weber', 'Karl Marx', 'Émile Durkheim', 'Talcott Parsons', 'Pierre Bourdieu'], ans: 1, exp: 'Para Marx, a relação com os meios de produção define as classes sociais.' },
      { src: 'ENEM', q: 'O oposto do etnocentrismo na Antropologia é o:', opts: ['Determinismo geográfico', 'Relativismo cultural', 'Darwinismo social', 'Individualismo extremo', 'Dogmatismo'], ans: 1, exp: 'O relativismo cultural busca compreender cada cultura em seus próprios termos.' }
    ]
  },
  {
    id: 'ingles',
    num: 6,
    name: 'Inglês',
    kicker: 'BLOCO RÍGIDO 06 · LÍNGUA ESTRANGEIRA',
    objective: 'Aplicar skimming, scanning, cognatos, falsos cognatos, tempos verbais e conectivos na leitura de textos em inglês.',
    videos: [
      { id: '0oNeqpLPJjU', label: 'Resumo de Inglês para o ENEM' },
      { id: 'C-Mc6SlvrfM', label: 'Espelho: Técnicas de Leitura (Brasil Escola)' }
    ],
    topics: [
      { title: 'Skimming & Scanning', desc: 'Leitura rápida para ideia geral e localização de dados específicos.' },
      { title: 'Falsos Cognatos', desc: 'Evitar armadilhas como "pretend", "actually", "library" e "push".' },
      { title: 'Conectivos (Linkers)', desc: 'However, therefore, although, despite, in addition e because.' }
    ],
    questions: [
      { src: 'ENEM', q: 'A palavra "actually" em inglês é um falso cognato que significa:', opts: ['Atualmente', 'Na verdade / realmente', 'Atuante', 'Raramente', 'Anteriormente'], ans: 1, exp: '"Atualmente" em inglês é "currently"; "actually" significa "na verdade".' },
      { src: 'ENEM', q: 'O conectivo "however" introduz uma ideia de:', opts: ['Adição', 'Causa', 'Contraste / oposição', 'Conclusão', 'Tempo'], ans: 2, exp: '"However" equivale a "no entanto / contudo".' },
      { src: 'Original / ENEM', q: 'Na frase "She has studied English for five years", o tempo verbal é:', opts: ['Simple Past', 'Present Perfect', 'Future Simple', 'Past Continuous', 'Imperative'], ans: 1, exp: 'A estrutura "has + particípio passado" forma o Present Perfect.' },
      { src: 'ITA', q: 'O falso cognato "pretend" significa em português:', opts: ['Pretender', 'Fingir', 'Prender', 'Aprender', 'Entender'], ans: 1, exp: '"Pretend" significa "fingir"; para "pretender" usa-se "intend".' },
      { src: 'ENEM', q: 'A técnica de leitura rápida usada para captar apenas a ideia geral de um texto chama-se:', opts: ['Translation', 'Skimming', 'Dictation', 'Spelling', 'Paraphrasing'], ans: 1, exp: 'Skimming é a leitura panorâmica; scanning busca informações específicas.' },
      { src: 'Original / ENEM', q: 'Em "If it rains, I will stay home", trata-se de uma:', opts: ['Zero Conditional', 'First Conditional', 'Second Conditional', 'Third Conditional', 'Passive Voice'], ans: 1, exp: 'If + Present Simple + will + verbo base forma a First Conditional.' },
      { src: 'UNICAMP', q: 'A palavra "library" significa:', opts: ['Livraria', 'Biblioteca', 'Laboratório', 'Liberdade', 'Língua'], ans: 1, exp: '"Library" é biblioteca; "bookstore/bookshop" é livraria.' },
      { src: 'ENEM', q: 'O sinônimo mais próximo de "therefore" é:', opts: ['But', 'Thus / consequently', 'Although', 'Or', 'Unless'], ans: 1, exp: '"Therefore" indica conclusão lógica ("portanto").' },
      { src: 'Original / ENEM', q: 'Na placa de uma porta escrita "PUSH", você deve:', opts: ['Puxar', 'Empurrar', 'Fechar', 'Bater', 'Girar'], ans: 1, exp: '"Push" é empurrar; "pull" é puxar.' },
      { src: 'ITA', q: 'Em "The book was written by Orwell", a frase está na:', opts: ['Active Voice', 'Passive Voice', 'Imperative', 'Interrogative', 'Gerund form'], ans: 1, exp: 'O verbo "to be + past participle" indica voz passiva.' }
    ]
  },
  {
    id: 'espanhol',
    num: 7,
    name: 'Espanhol',
    kicker: 'BLOCO RÍGIDO 07 · LÍNGUA ESTRANGEIRA',
    objective: 'Dominar interpretação textual, heterosemânticos (falsos amigos), marcadores discursivos e pronomes em espanhol.',
    videos: [
      { id: 'sxzZphiJkug', label: '5 Dicas de Interpretação em Espanhol' },
      { id: '4hSLNq18IdY', label: 'Espelho: Compreensão Textual ENEM' }
    ],
    topics: [
      { title: 'Falsos Amigos (Heterosemânticos)', desc: 'Atenção a palavras como "exquisito", "embarazada", "oficina" e "taller".' },
      { title: 'Conectores Textuais', desc: 'Sin embargo, por lo tanto, aunque, además e porque.' },
      { title: 'Estratégias de Leitura', desc: 'Inferência contextual e identificação da tese do autor.' }
    ],
    questions: [
      { src: 'ENEM', q: 'Em espanhol, a palavra "exquisito" significa:', opts: ['Estranho / esquisito', 'Delicioso / refinado', 'Caro', 'Pequeno', 'Velho'], ans: 1, exp: 'É um clássico falso amigo: "exquisito" significa saboroso ou requintado.' },
      { src: 'ENEM', q: 'A expressão "sin embargo" tem o mesmo sentido de:', opts: ['Além disso', 'Portanto', 'No entanto / contudo', 'Porque', 'Sempre'], ans: 2, exp: '"Sin embargo" é um conector adversativo.' },
      { src: 'Original / ENEM', q: 'O substantivo "embarazada" refere-se a uma mulher:', opts: ['Envergonhada', 'Grávida', 'Cansada', 'Atrasada', 'Feliz'], ans: 1, exp: '"Embarazada" significa grávida; envergonhada é "avergonzada".' },
      { src: 'FUVEST', q: 'A palavra "oficina" em espanhol significa:', opts: ['Oficina mecânica', 'Escritório', 'Fábrica', 'Escola', 'Hospital'], ans: 1, exp: '"Oficina" significa escritório; oficina mecânica é "taller".' },
      { src: 'ENEM', q: 'O conector "por lo tanto" expressa:', opts: ['Oposição', 'Causa', 'Conclusão', 'Dúvida', 'Alternância'], ans: 2, exp: 'Equivale a "portanto" em português.' },
      { src: 'Original / ENEM', q: 'O falso amigo "apellido" significa:', opts: ['Alcunha / apelido carinhoso', 'Sobrenome', 'Nome do meio', 'Profissão', 'Idade'], ans: 1, exp: '"Apellido" é sobrenome; apelido é "apodo".' },
      { src: 'UNICAMP', q: 'Em espanhol, "todavía" significa:', opts: ['Contudo', 'Ainda', 'Sempre', 'Nunca', 'Antes'], ans: 1, exp: '"Todavía" é advérbio de tempo equivalente a "ainda".' },
      { src: 'ENEM', q: 'O termo "largo" em espanhol significa:', opts: ['Largo / amplo', 'Comprido / longo', 'Curto', 'Baixo', 'Forte'], ans: 1, exp: '"Largo" refere-se a comprimento; largura é "ancho".' },
      { src: 'Original / ENEM', q: 'A palavra "polvo" em espanhol corresponde a:', opts: ['Molusco polvo', 'Poeira / pó', 'Fumaça', 'Vento', 'Água'], ans: 1, exp: '"Polvo" significa pó/poeira; o animal é "pulpo".' },
      { src: 'ENEM', q: 'O conector "además" introduz uma ideia de:', opts: ['Adição', 'Negação', 'Condição', 'Contraste', 'Finalidade'], ans: 0, exp: '"Además" significa "além disso".' }
    ]
  }
];

const STORAGE_KEY = 'dz_ita_v7_state';
let state = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
if (!state.unlocked) state.unlocked = [0];
if (!state.scores) state.scores = {};
if (!state.answers) state.answers = {};
let activeIdx = 0;
let activeTab = 'aula';
let activeMirror = {};

function saveState() { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }

function resetProgress() {
  if (confirm('Deseja resetar todo o progresso dos blocos rígidos?')) {
    state = { unlocked: [0], scores: {}, answers: {} };
    activeIdx = 0;
    activeTab = 'aula';
    saveState();
    render();
  }
}

function selectBlock(idx) {
  if (!state.unlocked.includes(idx)) return;
  activeIdx = idx;
  activeTab = 'aula';
  render();
}

function setTab(tab) { activeTab = tab; render(); }

function setMirror(blockId, idx) { activeMirror[blockId] = idx; render(); }

function chooseAnswer(blockId, qIdx, optIdx) {
  if (!state.answers[blockId]) state.answers[blockId] = {};
  state.answers[blockId][qIdx] = optIdx;
  saveState();
  render();
}

function submitQuiz(blockIdx) {
  const b = BLOCKS[blockIdx];
  const ansMap = state.answers[b.id] || {};
  let hits = 0;
  b.questions.forEach((q, i) => { if (ansMap[i] === q.ans) hits++; });
  const pct = Math.round((hits / b.questions.length) * 100);
  state.scores[b.id] = { hits, total: b.questions.length, pct, passed: pct >= 70 };
  if (pct >= 70 && blockIdx + 1 < BLOCKS.length && !state.unlocked.includes(blockIdx + 1)) {
    state.unlocked.push(blockIdx + 1);
  }
  saveState();
  render();
}

function renderSidebar() {
  const doneCount = BLOCKS.filter(b => state.scores[b.id]?.passed).length;
  const pct = Math.round((doneCount / BLOCKS.length) * 100);
  document.getElementById('overallPct').textContent = doneCount + '/' + BLOCKS.length + ' (' + pct + '%)';
  document.getElementById('overallFill').style.width = pct + '%';

  const nav = document.getElementById('navList');
  nav.innerHTML = BLOCKS.map((b, i) => {
    const unlocked = state.unlocked.includes(i);
    const score = state.scores[b.id];
    const done = score?.passed;
    let badge = '<span class="badge badge-lock">🔒 Bloqueado</span>';
    if (done) badge = '<span class="badge badge-ok">✅ ' + score.hits + '/10</span>';
    else if (unlocked) badge = '<span class="badge badge-open">📖 Aberto</span>';

    return '<button class="nav-item ' + (i === activeIdx ? 'active ' : '') + (done ? 'done ' : '') + (!unlocked ? 'locked' : '') + '" onclick="selectBlock(' + i + ')">' +
      '<div class="nav-left"><div class="nav-num">' + b.num + '</div><div><div class="nav-title">' + b.name + '</div><div class="nav-meta">10 questões</div></div></div>' +
      badge + '</button>';
  }).join('');
}

function buildEmbedUrl(videoId) {
  const origin = (window.location.origin && window.location.origin !== 'null') ? '&origin=' + encodeURIComponent(window.location.origin) : '';
  return 'https://www.youtube-nocookie.com/embed/' + encodeURIComponent(videoId) + '?rel=0&modestbranding=1&playsinline=1&enablejsapi=1' + origin;
}

function renderMain() {
  const b = BLOCKS[activeIdx];
  const score = state.scores[b.id];
  const mirrorIdx = activeMirror[b.id] || 0;
  const video = b.videos[mirrorIdx] || b.videos[0];
  const ansMap = state.answers[b.id] || {};

  let tabHtml = '';
  if (activeTab === 'aula') {
    const mirrors = b.videos.map((v, i) =>
      '<button class="btn ' + (i === mirrorIdx ? 'btn-primary' : '') + '" onclick="setMirror(\'' + b.id + '\',' + i + ')\">' + v.label + '</button>'
    ).join('');
    tabHtml =
      '<div class="card" style="padding:0;overflow:hidden;">' +
        '<div class="player-shell">' +
          '<div class="player-frame-wrap">' +
            '<iframe id="nativePlayer" src="' + buildEmbedUrl(video.id) + '" title="' + video.label + '" referrerpolicy="strict-origin-when-cross-origin" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen loading="eager"></iframe>' +
          '</div>' +
          '<div class="player-toolbar">' +
            '<div class="player-status">Player nativo protegido (youtube-nocookie.com · playsinline=1 · sem redirecionamento externo)</div>' +
            '<div class="mirror-group">' + mirrors + '</div>' +
          '</div>' +
        '</div>' +
      '</div>' +
      '<div class="summary-grid">' +
        b.topics.map(t => '<div class="summary-box"><h4>' + t.title + '</h4><div style="font-size:13px;color:var(--text-secondary);">' + t.desc + '</div></div>').join('') +
      '</div>';
  } else if (activeTab === 'quiz') {
    const qHtml = b.questions.map((q, qi) => {
      const picked = ansMap[qi];
      const showExp = score !== undefined;
      const opts = q.opts.map((opt, oi) => {
        let cls = 'opt-btn';
        if (showExp) {
          if (oi === q.ans) cls += ' correct';
          else if (oi === picked && picked !== q.ans) cls += ' wrong';
        } else if (oi === picked) cls += ' selected';
        return '<button class="' + cls + '" onclick="chooseAnswer(\'' + b.id + '\',' + qi + ',' + oi + ')\"><span class="opt-letter">' + String.fromCharCode(65 + oi) + ')</span><span>' + opt + '</span></button>';
      }).join('');
      return '<div class="q-card">' +
        '<div class="q-header"><span class="q-num">QUESTÃO ' + (qi + 1) + ' DE 10</span><span class="q-src">' + q.src + '</span></div>' +
        '<div class="q-text">' + q.q + '</div>' +
        '<div class="opt-list">' + opts + '</div>' +
        '<div class="q-exp ' + (showExp ? 'show' : '') + '"><strong>Gabarito comentado:</strong> ' + q.exp + '</div>' +
      '</div>';
    }).join('');

    let banner = '';
    if (score) {
      banner = '<div class="result-banner ' + (score.passed ? 'result-pass' : 'result-fail') + '">' +
        '<div><strong>' + (score.passed ? 'Bloco aprovado!' : 'Ainda não atingiu 70%.') + '</strong> Você acertou ' + score.hits + ' de ' + score.total + ' questões (' + score.pct + '%).' +
        (score.passed && activeIdx + 1 < BLOCKS.length ? ' O próximo bloco foi desbloqueado!' : '') + '</div>' +
        (score.passed && activeIdx + 1 < BLOCKS.length ? '<button class="btn btn-success" onclick="selectBlock(' + (activeIdx + 1) + ')">Ir para ' + BLOCKS[activeIdx + 1].name + ' →</button>' : '') +
      '</div>';
    }
    tabHtml = qHtml + '<div style="display:flex;gap:10px;align-items:center;"><button class="btn btn-primary" onclick="submitQuiz(' + activeIdx + ')">Corrigir e verificar liberação (≥ 70%)</button></div>' + banner;
  } else {
    tabHtml = renderGame();
  }

  document.getElementById('mainContent').innerHTML =
    '<div class="header-card">' +
      '<div class="header-top">' +
        '<div><div class="header-kicker">' + b.kicker + '</div><h1 class="header-title">' + b.name + '</h1><p class="header-obj">' + b.objective + '</p></div>' +
        '<span class="badge ' + (score?.passed ? 'badge-ok' : 'badge-open') + '" style="font-size:12px;padding:6px 12px;">' + (score?.passed ? '✅ Aprovado (' + score.pct + '%)' : 'Meta: ≥ 70% (7/10)') + '</span>' +
      '</div>' +
    '</div>' +
    '<div class="tabs">' +
      '<button class="tab-btn ' + (activeTab === 'aula' ? 'active' : '') + '" onclick="setTab(\'aula\')">1. Videoaula Nativa &amp; Resumo</button>' +
      '<button class="tab-btn ' + (activeTab === 'quiz' ? 'active' : '') + '" onclick="setTab(\'quiz\')">2. Quiz Rígido (10 Questões)</button>' +
      '<button class="tab-btn ' + (activeTab === 'game' ? 'active' : '') + '" onclick="setTab(\'game\')">3. Minijogo de Fixação</button>' +
    '</div>' + tabHtml;
}

let mathRound = { a: 7, b: 8, score: 0, msg: '' };
function checkMathGame() {
  const val = parseInt(document.getElementById('mathAns')?.value || '', 10);
  if (val === mathRound.a * mathRound.b) {
    mathRound.score++;
    mathRound.msg = 'Correto! +1 ponto.';
    mathRound.a = 3 + Math.floor(Math.random() * 12);
    mathRound.b = 3 + Math.floor(Math.random() * 12);
  } else {
    mathRound.msg = 'Quase! Tente novamente.';
  }
  renderMain();
}

function renderGame() {
  return '<div class="game-box">' +
    '<h3>Treino Rápido de Cálculo Mental (Integrado)</h3>' +
    '<p style="color:var(--text-secondary);font-size:13px;">Resolva a multiplicação para ganhar velocidade nas provas de Matemática e Exatas.</p>' +
    '<div class="game-q">' + mathRound.a + ' × ' + mathRound.b + ' = ?</div>' +
    '<div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap;">' +
      '<input id="mathAns" type="number" style="padding:8px 12px;border:1px solid var(--border-strong);border-radius:6px;width:120px;font:inherit;" placeholder="Resposta" />' +
      '<button class="btn btn-primary" onclick="checkMathGame()">Verificar</button>' +
      '<span style="font-weight:600;color:var(--primary);">Pontuação: ' + mathRound.score + '</span>' +
    '</div>' +
    (mathRound.msg ? '<div style="margin-top:8px;font-size:13px;color:var(--text-secondary);">' + mathRound.msg + '</div>' : '') +
  '</div>';
}

function render() { renderSidebar(); renderMain(); }
render();
</script>
</body>
</html>