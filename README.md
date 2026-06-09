# Relatório de Tráfego — Unopar Itaberaba

Dashboard de performance de **Meta Ads** da Unopar Anhanguera Itaberaba (franquia),
cobrindo todo o período de operação (**07/11/2025 – 30/05/2026**). Página estática única, sem build.

## Recursos
- **Seletor de datas estilo Meta** — atalhos (Toda a veiculação · Últimos 30 dias · Mês passado · Ciclo anterior) + calendário para período personalizado
- **KPIs** com contagem animada, **gráficos** (Chart.js), **tabela mensal** e **ranking de campanhas** — tudo recalculado no navegador conforme o período
- Tema claro/escuro · responsivo · animações respeitando `prefers-reduced-motion`

## Stack
HTML + CSS + JavaScript puro · Chart.js 4 (CDN) · Design System XSeven (tokens inline).

## Uso
Abra `index.html` no navegador — não precisa de servidor. Os dados são embutidos no próprio
arquivo (exportados do Gerenciador de Anúncios Meta).

---
**XSeven Marketing Digital**
