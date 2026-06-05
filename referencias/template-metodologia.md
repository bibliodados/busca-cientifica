# Template: Metodologia.html

Este arquivo descreve o layout e código HTML que o agente deve gerar como `Metodologia.html`.
Inclui os 14 elementos metodológicos obrigatórios e gráficos via Chart.js.

## Código HTML Completo

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Metodologia da Pesquisa Bibliográfica — [TEMA]</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --primary: #1a237e;
      --accent: #283593;
      --accent2: #e65100;
      --gold: #f9a825;
      --bg: #f3f4f8;
      --white: #ffffff;
      --ink: #1a1a2e;
      --muted: #607d8b;
      --line: #cfd8dc;
      --panel: #e8eaf6;
      --green: #1b5e20;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: 'Inter', sans-serif; background: var(--bg); color: var(--ink); line-height: 1.7; }

    /* HEADER */
    header {
      background: linear-gradient(135deg, var(--primary) 0%, #283593 60%, #1565c0 100%);
      color: white;
      padding: 52px 36px 40px;
      border-bottom: 5px solid var(--gold);
    }
    header .badge {
      background: var(--gold);
      color: var(--primary);
      font-weight: 700;
      font-size: 11px;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      padding: 4px 14px;
      border-radius: 20px;
      display: inline-block;
      margin-bottom: 16px;
    }
    header h1 { font-size: clamp(24px, 3vw, 40px); font-weight: 700; margin-bottom: 12px; }
    header p { color: #c5cae9; font-size: 16px; max-width: 860px; }

    /* NAV */
    nav {
      background: var(--white);
      border-bottom: 2px solid var(--line);
      padding: 0 36px;
      display: flex;
      gap: 0;
      overflow-x: auto;
    }
    nav a {
      display: block;
      padding: 14px 18px;
      text-decoration: none;
      color: var(--muted);
      font-size: 13px;
      font-weight: 500;
      border-bottom: 3px solid transparent;
      white-space: nowrap;
      transition: all 0.2s;
    }
    nav a:hover, nav a.active { color: var(--primary); border-bottom-color: var(--gold); }

    /* LAYOUT */
    .page { max-width: 1300px; margin: 0 auto; padding: 32px 36px 60px; }

    /* SEÇÃO METODOLÓGICA */
    .metod-section {
      background: var(--white);
      border-radius: 14px;
      border: 1px solid var(--line);
      margin-bottom: 24px;
      overflow: hidden;
      box-shadow: 0 2px 10px rgba(0,0,0,0.05);
    }
    .metod-header {
      background: linear-gradient(90deg, var(--primary), #283593);
      color: white;
      padding: 16px 24px;
      display: flex;
      align-items: center;
      gap: 14px;
    }
    .metod-header .num {
      background: var(--gold);
      color: var(--primary);
      font-weight: 800;
      width: 32px;
      height: 32px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      flex-shrink: 0;
    }
    .metod-header h2 { font-size: 17px; font-weight: 600; }
    .metod-body { padding: 22px 24px; font-size: 14.5px; color: #37474f; line-height: 1.8; }
    .metod-body blockquote {
      border-left: 4px solid var(--gold);
      background: var(--panel);
      padding: 14px 18px;
      border-radius: 0 8px 8px 0;
      margin: 12px 0;
      font-style: italic;
      color: var(--primary);
    }
    .string-display {
      background: #0d1b2a;
      color: #80deea;
      font-family: 'Courier New', monospace;
      font-size: 13px;
      padding: 14px 18px;
      border-radius: 8px;
      margin: 10px 0;
      overflow-x: auto;
      border-left: 4px solid var(--gold);
    }
    .criteria-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin-top: 14px;
    }
    .criteria-box {
      padding: 16px;
      border-radius: 10px;
      border: 1px solid var(--line);
    }
    .criteria-box.include { background: #e8f5e9; border-color: #a5d6a7; }
    .criteria-box.exclude { background: #fce4ec; border-color: #f48fb1; }
    .criteria-box h4 { font-size: 13px; font-weight: 700; margin-bottom: 8px; text-transform: uppercase; letter-spacing: 0.5px; }
    .criteria-box.include h4 { color: #1b5e20; }
    .criteria-box.exclude h4 { color: #b71c1c; }
    .criteria-box ul { padding-left: 16px; font-size: 13px; }
    .criteria-box li { margin-bottom: 4px; }

    /* GRÁFICOS */
    .charts-section { margin-top: 36px; }
    .charts-section h2 {
      font-size: 22px;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 24px;
      padding-bottom: 10px;
      border-bottom: 2px solid var(--gold);
    }
    .charts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
      gap: 24px;
    }
    .chart-card {
      background: var(--white);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 24px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.05);
    }
    .chart-card h3 {
      font-size: 15px;
      font-weight: 600;
      color: var(--primary);
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .chart-card.wide { grid-column: 1 / -1; }
    canvas { max-height: 320px; }

    /* FLUXOGRAMA PRISMA */
    .prisma-flow {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0;
      margin: 20px 0;
    }
    .prisma-box {
      background: var(--panel);
      border: 2px solid var(--primary);
      border-radius: 10px;
      padding: 14px 24px;
      text-align: center;
      max-width: 380px;
      width: 100%;
    }
    .prisma-box strong { color: var(--primary); font-size: 22px; display: block; }
    .prisma-box span { font-size: 13px; color: var(--muted); }
    .prisma-arrow { color: var(--gold); font-size: 24px; margin: 4px 0; }

    /* TIMELINE */
    .timeline { position: relative; padding-left: 30px; }
    .timeline::before { content: ''; position: absolute; left: 10px; top: 0; bottom: 0; width: 2px; background: var(--gold); }
    .tl-item { position: relative; margin-bottom: 20px; }
    .tl-dot {
      position: absolute;
      left: -24px;
      top: 4px;
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: var(--gold);
      border: 2px solid var(--primary);
    }
    .tl-item h4 { font-size: 14px; font-weight: 600; color: var(--primary); }
    .tl-item p { font-size: 13px; color: var(--muted); }

    /* FOOTER */
    footer {
      background: var(--primary);
      color: #7986cb;
      text-align: center;
      padding: 22px;
      font-size: 12px;
      margin-top: 40px;
    }
    footer strong { color: var(--gold); }
  </style>
</head>
<body>
  <header>
    <div class="badge">📋 Metodologia da Pesquisa Bibliográfica</div>
    <h1>[TEMA_EM_PORTUGUES]</h1>
    <p>Documentação completa do processo metodológico de levantamento bibliográfico, conforme padrões acadêmicos nacionais e internacionais.</p>
  </header>

  <nav>
    <a href="#tipo" class="active">1. Tipo</a>
    <a href="#delimitacao">2. Delimitação</a>
    <a href="#fontes">3. Fontes</a>
    <a href="#periodo">4. Período</a>
    <a href="#termos">5. Termos</a>
    <a href="#operadores">6. Operadores</a>
    <a href="#inclusao">7. Inclusão</a>
    <a href="#exclusao">8. Exclusão</a>
    <a href="#selecao">9. Seleção</a>
    <a href="#organizacao">10. Organização</a>
    <a href="#analise">11. Análise</a>
    <a href="#sintese">12. Síntese</a>
    <a href="#etica">13. Ética</a>
    <a href="#limitacoes">14. Limitações</a>
    <a href="#graficos">📊 Gráficos</a>
  </nav>

  <div class="page">

    <!-- 1. TIPO DE PESQUISA -->
    <div class="metod-section" id="tipo">
      <div class="metod-header"><div class="num">1</div><h2>Tipo de Pesquisa</h2></div>
      <div class="metod-body">
        <blockquote>
          Esta pesquisa caracteriza-se como bibliográfica, pois se fundamenta no levantamento, seleção, leitura, análise e
          interpretação de publicações científicas já existentes sobre o tema investigado. Trata-se de uma investigação de
          natureza qualitativa, com finalidade exploratória e descritiva, uma vez que busca compreender o estado do conhecimento
          sobre o tema, sem realizar coleta direta de dados empíricos com participantes.
        </blockquote>
      </div>
    </div>

    <!-- 2. DELIMITAÇÃO -->
    <div class="metod-section" id="delimitacao">
      <div class="metod-header"><div class="num">2</div><h2>Delimitação do Tema e do Problema</h2></div>
      <div class="metod-body">
        <blockquote>
          O levantamento bibliográfico foi delimitado ao tema "<strong>[TEMA_EM_PORTUGUES]</strong>",
          orientado pela seguinte questão de pesquisa: [QUESTAO_DE_PESQUISA].
        </blockquote>
      </div>
    </div>

    <!-- 3. FONTES -->
    <div class="metod-section" id="fontes">
      <div class="metod-header"><div class="num">3</div><h2>Fontes de Informação Consultadas</h2></div>
      <div class="metod-body">
        <blockquote>
          As buscas foram realizadas em [NUMERO_BASES] bases de dados científicas, bibliotecas digitais e repositórios
          acadêmicos selecionados pela sua relevância para recuperação de literatura científica nacional e internacional.
        </blockquote>
        <!-- Tabela de bases aqui -->
      </div>
    </div>

    <!-- 4. PERÍODO -->
    <div class="metod-section" id="periodo">
      <div class="metod-header"><div class="num">4</div><h2>Período da Busca</h2></div>
      <div class="metod-body">
        <blockquote>
          Foram considerados estudos publicados entre <strong>[ANO_INICIAL]</strong> e <strong>[ANO_FINAL]</strong>.
          As buscas foram realizadas em <strong>[DATA_BUSCA]</strong>.
        </blockquote>
      </div>
    </div>

    <!-- 5. TERMOS DE BUSCA -->
    <div class="metod-section" id="termos">
      <div class="metod-header"><div class="num">5</div><h2>Termos de Busca, Palavras-chave e Descritores</h2></div>
      <div class="metod-body">
        <blockquote>
          Foram utilizados termos em português, inglês e espanhol, combinados por operadores booleanos.
          Sempre que possível, consultaram-se vocabulários controlados DeCS/MeSH.
        </blockquote>
        <!-- Strings de busca por base -->
        <div class="string-display">[STRING_DE_BUSCA_PRINCIPAL]</div>
      </div>
    </div>

    <!-- 6. OPERADORES BOOLEANOS -->
    <div class="metod-section" id="operadores">
      <div class="metod-header"><div class="num">6</div><h2>Operadores Booleanos e Filtros</h2></div>
      <div class="metod-body">
        <blockquote>
          Foram utilizados operadores booleanos: <strong>AND</strong> para combinar conceitos;
          <strong>OR</strong> para reunir sinônimos; <strong>NOT</strong> para excluir resultados não pertinentes.
          Filtros aplicados: ano de publicação, idioma, tipo de documento e disponibilidade de texto completo.
        </blockquote>
      </div>
    </div>

    <!-- 7. INCLUSÃO -->
    <div class="metod-section" id="inclusao">
      <div class="metod-header"><div class="num">7</div><h2>Critérios de Inclusão</h2></div>
      <div class="metod-body">
        <div class="criteria-grid">
          <div class="criteria-box include">
            <h4>✅ Incluídos</h4>
            <ul>
              <li>Estudos diretamente relacionados ao tema</li>
              <li>Publicados no período definido</li>
              <li>Texto completo disponível</li>
              <li>Em português, inglês ou espanhol</li>
              <li>Artigos, livros, dissertações ou teses</li>
              <li>Relevância teórica, metodológica ou empírica</li>
            </ul>
          </div>
          <div class="criteria-box exclude">
            <h4>❌ Excluídos</h4>
            <ul>
              <li>Trabalhos duplicados</li>
              <li>Sem autoria identificada</li>
              <li>Sem relação direta com o tema</li>
              <li>Materiais opinativos sem fundamentação</li>
              <li>Resumos sem texto completo</li>
              <li>Fora do recorte temporal</li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <!-- 8. EXCLUSÃO -->
    <div class="metod-section" id="exclusao">
      <div class="metod-header"><div class="num">8</div><h2>Critérios de Exclusão</h2></div>
      <div class="metod-body">
        <blockquote>
          Foram excluídos trabalhos duplicados, publicações provenientes de fontes não confiáveis,
          materiais sem revisão editorial científica identificável, e documentos que não apresentavam
          dados, discussão teórica ou contribuição relevante para os objetivos da pesquisa.
        </blockquote>
      </div>
    </div>

    <!-- 9. SELEÇÃO -->
    <div class="metod-section" id="selecao">
      <div class="metod-header"><div class="num">9</div><h2>Processo de Seleção dos Materiais</h2></div>
      <div class="metod-body">
        <div class="timeline">
          <div class="tl-item"><div class="tl-dot"></div><h4>Etapa 1 — Leitura de títulos</h4><p>Exclusão de registros manifestamente irrelevantes.</p></div>
          <div class="tl-item"><div class="tl-dot"></div><h4>Etapa 2 — Leitura de resumos e palavras-chave</h4><p>Verificação de aderência ao tema e objetivos.</p></div>
          <div class="tl-item"><div class="tl-dot"></div><h4>Etapa 3 — Leitura integral</h4><p>Mantidos apenas os textos com contribuição teórica, conceitual ou empírica relevante.</p></div>
        </div>
        <!-- Fluxograma PRISMA simplificado -->
        <div class="prisma-flow" style="margin-top: 24px;">
          <div class="prisma-box"><strong>[TOTAL_RECUPERADOS]</strong><span>Registros recuperados nas bases</span></div>
          <div class="prisma-arrow">▼</div>
          <div class="prisma-box"><strong>[APOS_TITULO]</strong><span>Após leitura de títulos</span></div>
          <div class="prisma-arrow">▼</div>
          <div class="prisma-box"><strong>[APOS_RESUMO]</strong><span>Após leitura de resumos</span></div>
          <div class="prisma-arrow">▼</div>
          <div class="prisma-box" style="border-color: var(--gold); background: #fff8e1;">
            <strong style="color: var(--accent2);">[TOTAL_FINAL]</strong>
            <span>Estudos incluídos na análise</span>
          </div>
        </div>
      </div>
    </div>

    <!-- 10. ORGANIZAÇÃO -->
    <div class="metod-section" id="organizacao">
      <div class="metod-header"><div class="num">10</div><h2>Organização dos Dados Bibliográficos</h2></div>
      <div class="metod-body">
        <blockquote>
          Os materiais selecionados foram organizados contendo: autor, ano, título, tipo de documento,
          periódico ou instituição, base de dados, DOI, resumo, palavras-chave, link de acesso,
          número de citações e indicadores de impacto.
        </blockquote>
      </div>
    </div>

    <!-- 11. ANÁLISE -->
    <div class="metod-section" id="analise">
      <div class="metod-header"><div class="num">11</div><h2>Procedimento de Análise</h2></div>
      <div class="metod-body">
        <blockquote>
          A análise dos materiais foi realizada por meio de leitura crítica e categorização temática.
          Os textos foram examinados considerando objetivos, referenciais teóricos, métodos,
          resultados e contribuições. Identificaram-se categorias analíticas recorrentes para
          organização da discussão em eixos temáticos.
        </blockquote>
      </div>
    </div>

    <!-- 12. SÍNTESE -->
    <div class="metod-section" id="sintese">
      <div class="metod-header"><div class="num">12</div><h2>Síntese e Interpretação dos Resultados</h2></div>
      <div class="metod-body">
        <blockquote>
          A síntese foi construída mediante comparação entre os estudos selecionados, buscando
          identificar convergências, divergências, lacunas e tendências da produção científica.
        </blockquote>
      </div>
    </div>

    <!-- 13. ÉTICA -->
    <div class="metod-section" id="etica">
      <div class="metod-header"><div class="num">13</div><h2>Cuidados Éticos e Integridade Acadêmica</h2></div>
      <div class="metod-body">
        <blockquote>
          Por tratar-se de pesquisa exclusivamente bibliográfica, sem envolvimento direto de seres humanos,
          não houve necessidade de submissão ao Comitê de Ética em Pesquisa. Foram observados os princípios
          de integridade acadêmica, com adequada atribuição de autoria, citação responsável e referências
          conforme ABNT NBR 6023/2018.
        </blockquote>
      </div>
    </div>

    <!-- 14. LIMITAÇÕES -->
    <div class="metod-section" id="limitacoes">
      <div class="metod-header"><div class="num">14</div><h2>Limitações da Pesquisa Bibliográfica</h2></div>
      <div class="metod-body">
        <blockquote>
          A pesquisa bibliográfica depende da disponibilidade, indexação e acessibilidade dos materiais
          nas bases consultadas. A seleção dos estudos pode ser influenciada pelos descritores utilizados,
          pelos filtros aplicados e pelo recorte temporal adotado. Artigos em acesso restrito não foram
          considerados. O número de citações pode variar entre plataformas.
        </blockquote>
      </div>
    </div>

    <!-- GRÁFICOS -->
    <div class="charts-section" id="graficos">
      <h2>📊 Visualizações de Dados</h2>
      <div class="charts-grid">

        <!-- Gráfico 1: Distribuição por base -->
        <div class="chart-card">
          <h3>🗄️ Artigos por Base de Dados</h3>
          <canvas id="chartBases"></canvas>
        </div>

        <!-- Gráfico 2: Artigos por ano -->
        <div class="chart-card">
          <h3>📅 Distribuição Temporal (por ano)</h3>
          <canvas id="chartAnos"></canvas>
        </div>

        <!-- Gráfico 3: Ranking de citações -->
        <div class="chart-card wide">
          <h3>🏆 Ranking de Citações (Top 10)</h3>
          <canvas id="chartCitacoes"></canvas>
        </div>

        <!-- Gráfico 4: Idiomas -->
        <div class="chart-card">
          <h3>🌐 Distribuição por Idioma</h3>
          <canvas id="chartIdiomas"></canvas>
        </div>

        <!-- Gráfico 5: Tipos de documento -->
        <div class="chart-card">
          <h3>📄 Tipos de Documento</h3>
          <canvas id="chartTipos"></canvas>
        </div>

      </div>
    </div>
  </div><!-- .page -->

  <footer>
    Metodologia gerada por <strong>BibliAgent</strong> — Skill de Busca Científica &nbsp;|&nbsp;
    Prompt base: <strong>Marcelo Diniz @bibliodados</strong> &nbsp;|&nbsp; Data: [DATA]
  </footer>

  <script>
    // Paleta de cores
    const colors = [
      '#1565c0','#283593','#1976d2','#0277bd','#00838f',
      '#2e7d32','#558b2f','#f9a825','#e65100','#b71c1c'
    ];
    const colorsAlpha = colors.map(c => c + 'cc');

    // GRÁFICO 1 — Bases
    new Chart(document.getElementById('chartBases'), {
      type: 'pie',
      data: {
        labels: [LABELS_BASES],
        datasets: [{ data: [DADOS_BASES], backgroundColor: colors, borderWidth: 2, borderColor: '#fff' }]
      },
      options: { plugins: { legend: { position: 'bottom', labels: { font: { size: 12 } } } } }
    });

    // GRÁFICO 2 — Anos
    new Chart(document.getElementById('chartAnos'), {
      type: 'bar',
      data: {
        labels: [LABELS_ANOS],
        datasets: [{
          label: 'Artigos',
          data: [DADOS_ANOS],
          backgroundColor: '#1565c0cc',
          borderColor: '#1565c0',
          borderWidth: 1,
          borderRadius: 6
        }]
      },
      options: {
        plugins: { legend: { display: false } },
        scales: { y: { beginAtZero: true, ticks: { stepSize: 1 } } }
      }
    });

    // GRÁFICO 3 — Citações (horizontal)
    new Chart(document.getElementById('chartCitacoes'), {
      type: 'bar',
      data: {
        labels: [LABELS_TOP_ARTIGOS],
        datasets: [{
          label: 'Citações',
          data: [DADOS_CITACOES],
          backgroundColor: colors,
          borderRadius: 6
        }]
      },
      options: {
        indexAxis: 'y',
        plugins: { legend: { display: false } },
        scales: { x: { beginAtZero: true } }
      }
    });

    // GRÁFICO 4 — Idiomas
    new Chart(document.getElementById('chartIdiomas'), {
      type: 'doughnut',
      data: {
        labels: [LABELS_IDIOMAS],
        datasets: [{ data: [DADOS_IDIOMAS], backgroundColor: colors, borderWidth: 2, borderColor: '#fff' }]
      },
      options: { plugins: { legend: { position: 'bottom' } }, cutout: '60%' }
    });

    // GRÁFICO 5 — Tipos de documento
    new Chart(document.getElementById('chartTipos'), {
      type: 'doughnut',
      data: {
        labels: [LABELS_TIPOS],
        datasets: [{ data: [DADOS_TIPOS], backgroundColor: colors, borderWidth: 2, borderColor: '#fff' }]
      },
      options: { plugins: { legend: { position: 'bottom' } }, cutout: '55%' }
    });
  </script>
</body>
</html>
```

## Instruções de preenchimento dos gráficos

Substitua os placeholders no `<script>` com os dados reais:

- `[LABELS_BASES]` → `'PubMed', 'SciELO', 'DOAJ', 'arXiv', 'PLOS', 'BASE', 'OpenAIRE'`
- `[DADOS_BASES]` → ex: `5, 3, 4, 2, 3, 4, 3`
- `[LABELS_ANOS]` → ex: `'2019', '2020', '2021', '2022', '2023', '2024', '2025', '2026'`
- `[DADOS_ANOS]` → contagem por ano
- `[LABELS_TOP_ARTIGOS]` → títulos curtos dos top 10 mais citados (máx 40 chars)
- `[DADOS_CITACOES]` → número de citações de cada artigo
- `[LABELS_IDIOMAS]` → ex: `'Português', 'Inglês', 'Espanhol'`
- `[DADOS_IDIOMAS]` → contagem por idioma
- `[LABELS_TIPOS]` → ex: `'Artigo', 'Dissertação', 'Tese', 'Preprint'`
- `[DADOS_TIPOS]` → contagem por tipo
