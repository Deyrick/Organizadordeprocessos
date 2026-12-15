# Organizador de processos

Página para organizar pastas de processos judiciais e administrativos (Receita/CARF). Roda inteira no navegador: os PDFs são lidos no próprio computador, nada é enviado para servidor e não usa crédito de IA.

## Como usar

1. Abra a página e clique em **Escolher pasta** (ou arraste a pasta).
2. A página lê os PDFs e monta:
   - **Visão geral:** processos, clientes, valor em discussão estimado, fase de cada processo e prazos mencionados nas peças.
   - **Clientes:** processos de cada parte, com fase, valor e teses.
   - **Processos:** ficha de cada processo, com trilha de fases, teses, pontos de atenção, valores, peças em ordem cronológica e referências.
   - **Mapa de teses:** matriz de processos × teses tributárias.
   - **Referências:** leis, súmulas e temas citados, com link e as páginas onde aparecem.
   - **Busca no texto:** busca em todos os PDFs, com visualizador que abre na página.
3. **O que mudou:** a página lembra a última leitura no navegador. Ao ler a mesma pasta de novo, mostra sozinha as peças novas, as mudanças de fase e os prazos novos.
4. **Relatório completo:** resumo executivo, panorama, prazos, clientes, mapa de teses, ficha de cada processo e catálogo de referências, pronto para salvar em PDF. Também vai dentro do zip, com links para as páginas dos PDFs.
5. **Baixar pasta organizada (.zip):** uma pasta por processo, com as peças renomeadas por data e tipo, uma ficha HTML por processo e um índice geral com links para a lei e para a página do PDF.

## Limitações

- A leitura é feita por regras (expressões regulares), não por IA. Número do processo, tipo de peça, data, valores, prazos e teses são **estimativas para conferência**: confira sempre na peça (todo item tem link para a página).
- Prazos não são calculados, apenas sinalizados quando mencionados no texto.
- PDFs escaneados e imagens podem ser lidos pelo botão "Ler escaneados" (OCR gratuito no navegador, mais lento). Esse recurso funciona na versão do GitHub Pages.

## Publicação

O site é um único `index.html`. Para publicar no GitHub Pages: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
