# Template: Resultados.html

Este arquivo descreve o layout e o código HTML completo que o agente deve gerar como `Resultados.html`.

## Estrutura Visual

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Resultados da Busca Bibliográfica — [TEMA]</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #0a3d62;
      --accent: #1e88e5;
      --accent2: #e67e22;
      --gold: #f39c12;
      --bg: #f0f4f8;
      --white: #ffffff;
      --ink: #1a2332;
      --muted: #546e7a;
      --line: #cfd8dc;
      --panel: #e8f0fe;
      --success: #1b5e20;
      --tag-bg: #e3f2fd;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Inter', sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.6;
    }
    /* HEADER */
    header {
      background: linear-gradient(135deg, var(--primary) 0%, #1565c0 100%);
      color: white;
      padding: 48px 32px 36px;
      border-bottom: 5px solid var(--gold);
      position: relative;
      overflow: hidden;
    }
    header::before {
      content: '';
      position: absolute;
      top: -50%;
      right: -10%;
      width: 400px;
      height: 400px;
      border-radius: 50%;
      background: rgba(255,255,255,0.04);
    }
    header .badge {
      display: inline-block;
      background: var(--gold);
      color: var(--primary);
      font-weight: 700;
      font-size: 11px;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      padding: 4px 12px;
      border-radius: 20px;
      margin-bottom: 14px;
    }
    header h1 {
      font-size: clamp(22px, 3.5vw, 38px);
      font-weight: 700;
      margin-bottom: 10px;
      letter-spacing: -0.5px;
    }
    header p { color: #b3c8e8; font-size: 15px; max-width: 900px; }
    header .meta { margin-top: 16px; font-size: 13px; color: #8bafd4; }

    /* MÉTRICAS */
    .metrics-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 14px;
      padding: 28px 32px 0;
      max-width: 1400px;
      margin: 0 auto;
    }
    .metric-card {
      background: var(--white);
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 20px 16px;
      text-align: center;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
      transition: transform 0.2s;
    }
    .metric-card:hover { transform: translateY(-3px); }
    .metric-card .num {
      font-size: 36px;
      font-weight: 700;
      color: var(--accent);
      display: block;
    }
    .metric-card .lbl { font-size: 12px; color: var(--muted); margin-top: 4px; }

    /* STRINGS DE BUSCA */
    .search-strings { padding: 28px 32px 0; max-width: 1400px; margin: 0 auto; }
    .search-strings h2 { font-size: 20px; font-weight: 600; margin-bottom: 16px; color: var(--primary); }
    .string-box {
      background: var(--primary);
      color: #e8f4fd;
      border-radius: 10px;
      padding: 14px 18px;
      font-family: 'Courier New', monospace;
      font-size: 13px;
      margin-bottom: 10px;
      border-left: 4px solid var(--gold);
      position: relative;
    }
    .string-box .base-label {
      font-family: 'Inter', sans-serif;
      font-weight: 700;
      font-size: 11px;
      letter-spacing: 1px;
      text-transform: uppercase;
      color: var(--gold);
      display: block;
      margin-bottom: 6px;
    }

    /* SEÇÃO POR BASE */
    main { padding: 28px 32px 60px; max-width: 1400px; margin: 0 auto; }
    .base-section {
      background: var(--white);
      border-radius: 14px;
      border: 1px solid var(--line);
      margin-bottom: 28px;
      overflow: hidden;
      box-shadow: 0 2px 12px rgba(0,0,0,0.06);
    }
    .base-header {
      background: linear-gradient(90deg, var(--primary), #1565c0);
      color: white;
      padding: 16px 22px;
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .base-header h2 { font-size: 18px; font-weight: 600; }
    .base-header .base-url { font-size: 12px; color: #90caf9; margin-left: auto; }
    .base-body { padding: 20px 22px; }

    /* CARD DE ARTIGO */
    .article-card {
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 18px;
      margin-bottom: 16px;
      background: var(--bg);
      position: relative;
      transition: box-shadow 0.2s;
    }
    .article-card:hover { box-shadow: 0 4px 16px rgba(30,136,229,0.12); }
    .article-card.top-cited {
      border-left: 4px solid var(--gold);
      background: linear-gradient(to right, #fffde7, var(--bg));
    }
    .top-badge {
      position: absolute;
      top: 12px; right: 12px;
      background: var(--gold);
      color: #4a2d00;
      font-size: 10px;
      font-weight: 700;
      padding: 3px 10px;
      border-radius: 20px;
      letter-spacing: 0.5px;
    }
    .article-title {
      font-size: 16px;
      font-weight: 600;
      color: var(--accent);
      text-decoration: none;
      display: block;
      margin-bottom: 8px;
      line-height: 1.4;
    }
    .article-title:hover { text-decoration: underline; }
    .article-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 12px;
    }
    .meta-chip {
      background: var(--tag-bg);
      border: 1px solid #90caf9;
      color: var(--primary);
      font-size: 12px;
      font-weight: 500;
      padding: 3px 10px;
      border-radius: 20px;
    }
    .meta-chip.citacoes {
      background: #fff8e1;
      border-color: var(--gold);
      color: #6d4c00;
      font-weight: 700;
    }
    .article-abstract {
      font-size: 13.5px;
      color: #455a64;
      line-height: 1.7;
      margin-bottom: 10px;
    }
    .abnt-ref {
      background: #f5f5f5;
      border-left: 3px solid var(--muted);
      padding: 10px 14px;
      font-size: 12px;
      color: #546e7a;
      border-radius: 4px;
      font-style: italic;
      margin-top: 10px;
    }
    .keywords {
      margin-top: 10px;
      font-size: 12px;
      color: var(--muted);
    }
    .keywords span {
      display: inline-block;
      background: var(--panel);
      padding: 2px 8px;
      border-radius: 12px;
      margin: 2px 2px 0 0;
      color: var(--primary);
      font-weight: 500;
    }

    /* TABELA GERAL */
    .table-section { margin-top: 32px; }
    .table-section h2 { font-size: 20px; font-weight: 600; color: var(--primary); margin-bottom: 14px; }
    .table-wrap { overflow-x: auto; border-radius: 10px; border: 1px solid var(--line); }
    table { width: 100%; border-collapse: collapse; font-size: 13px; min-width: 900px; }
    th {
      background: var(--primary);
      color: white;
      padding: 10px 12px;
      text-align: left;
      font-weight: 600;
      white-space: nowrap;
    }
    td { padding: 9px 12px; border-bottom: 1px solid var(--line); vertical-align: top; }
    tr:nth-child(even) td { background: #f8fafc; }
    tr:hover td { background: var(--panel); }
    td a { color: var(--accent); text-decoration: none; }
    td a:hover { text-decoration: underline; }

    /* REFERÊNCIAS ABNT */
    .abnt-section { margin-top: 32px; }
    .abnt-section h2 { font-size: 20px; font-weight: 600; color: var(--primary); margin-bottom: 14px; }
    .abnt-list { list-style: decimal; padding-left: 22px; }
    .abnt-list li { font-size: 13.5px; line-height: 1.8; margin-bottom: 10px; color: var(--ink); }

    /* FOOTER */
    footer {
      background: var(--primary);
      color: #90a4ae;
      text-align: center;
      padding: 20px;
      font-size: 12px;
      margin-top: 40px;
    }
    footer strong { color: var(--gold); }
  </style>
</head>
<body>
  <header>
    <div class="badge">🔬 Levantamento Bibliográfico Científico</div>
    <h1>Resultados da Busca: [TEMA_EM_PORTUGUES]</h1>
    <p>Busca realizada em [NUMERO_BASES] bases de dados científicas de acesso aberto, com foco nos artigos mais citados.</p>
    <div class="meta">📅 Data da busca: [DATA] &nbsp;|&nbsp; 🔍 Termos: [TERMOS_EM_INGLES] &nbsp;|&nbsp; 🏆 Ordenação: Mais citados primeiro</div>
  </header>

  <div class="metrics-grid">
    <div class="metric-card"><span class="num">[TOTAL_ARTIGOS]</span><div class="lbl">Artigos encontrados</div></div>
    <div class="metric-card"><span class="num">[BASES_CONSULTADAS]</span><div class="lbl">Bases consultadas</div></div>
    <div class="metric-card"><span class="num">[MAIS_CITADO]</span><div class="lbl">Maior nº de citações</div></div>
    <div class="metric-card"><span class="num">[PERIODO]</span><div class="lbl">Período coberto</div></div>
    <div class="metric-card"><span class="num">[IDIOMAS]</span><div class="lbl">Idiomas representados</div></div>
  </div>

  <!-- STRINGS DE BUSCA -->
  <div class="search-strings">
    <h2>🔍 Strings de Busca Utilizados</h2>
    <!-- Para cada base, inserir um .string-box -->
    <div class="string-box">
      <span class="base-label">🔬 PubMed Central (PMC)</span>
      ("[TERMO1]"[Title/Abstract] OR "[SINONIMO1]"[MeSH Terms]) AND ("[TERMO2]"[Title/Abstract]) AND "open access"[Filter]
    </div>
    <!-- Repetir para cada base -->
  </div>

  <main>
    <!-- Para cada base, uma .base-section -->
    <!-- Para cada artigo dentro da seção, um .article-card -->
    <!-- Artigos mais citados recebem class="article-card top-cited" e um .top-badge -->

    <!-- TABELA CONSOLIDADA -->
    <div class="table-section">
      <h2>📊 Visão Geral Consolidada</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Nº</th>
              <th>Título</th>
              <th>Autores</th>
              <th>Ano</th>
              <th>Base</th>
              <th>Citações</th>
              <th>DOI/Link</th>
              <th>Palavras-chave</th>
            </tr>
          </thead>
          <tbody>
            <!-- Linhas geradas dinamicamente -->
          </tbody>
        </table>
      </div>
    </div>

    <!-- REFERÊNCIAS ABNT -->
    <div class="abnt-section">
      <h2>📚 Referências ABNT NBR 6023/2018</h2>
      <ol class="abnt-list">
        <!-- Itens gerados dinamicamente -->
      </ol>
    </div>
  </main>

  <footer>
    Gerado por <strong>BibliAgent</strong> — Skill de Busca Científica &nbsp;|&nbsp;
    Prompt base: <strong>Marcelo Diniz @bibliodados</strong> &nbsp;|&nbsp;
    Data: [DATA]
  </footer>
</body>
</html>
```

## Instruções de preenchimento

1. Substitua `[TEMA_EM_PORTUGUES]` pelo assunto pesquisado em português.
2. Substitua `[TERMOS_EM_INGLES]` pelo string de busca principal.
3. Preencha todas as métricas com os dados reais da busca.
4. Para cada base, crie uma `<div class="base-section">`.
5. Para cada artigo, crie uma `<div class="article-card">`. Se for o mais citado da base, adicione `top-cited` à classe e insira o `<span class="top-badge">🏆 Mais Citado</span>`.
6. Preencha a tabela consolidada com todos os artigos.
7. Preencha as referências ABNT.
