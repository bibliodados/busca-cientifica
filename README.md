# Busca Científica de Alto Impacto (BibliAgent)

**BibliAgent** é uma skill/agente especialista em levantamento bibliográfico científico, focado em bases de acesso aberto e artigos de alto índice de impacto.

## 🚀 Funcionalidades

- **Busca Avançada**: Traduz o assunto e constrói strings de busca booleanas adaptadas para diversas bases de dados.
- **Bases de Acesso Aberto**: Suporte nativo para PubMed, SciELO, DOAJ, arXiv, PLOS, BASE e OpenAIRE, com mais de 60 bases complementares.
- **Formatação ABNT**: Resultados formatados com referência ABNT NBR 6023/2018.
- **Tradução Automática**: Títulos, resumos e palavras-chave traduzidos para o português do Brasil (mínimo 200 palavras no resumo).
- **Geração de Relatórios**: Gera arquivos HTML (`Resultados.html` e `Metodologia.html`) contendo gráficos interativos de métricas usando Chart.js (distribuição por base, artigos por ano, ranking de citações, etc).

## 📂 Estrutura

- `SKILL.md`: O prompt principal e instruções detalhadas do agente.
- `referencias/`: Templates HTML para geração de relatórios e documentação complementar metodológica.
- `assets/`: Recursos estáticos e dependências da skill.

## 💡 Como Usar

A skill é ativada automaticamente quando se solicita termos como "pesquisar artigos", "revisão sistemática", ou "levantamento bibliográfico". O agente perguntará o assunto, traduzirá para o inglês técnico (usando DeCS/MeSH), criará sub-agentes paralelos para pesquisar nas bases e consolidará os resultados.

## 🎓 Créditos

Prompt base criado por **Marcelo Diniz — @bibliodados**
Skill expandida e automatizada por BibliAgent.
