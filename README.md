# Nexus Propriedades — Dashboard de Tráfego Pago

Dashboard de performance das campanhas de Meta/Instagram Ads da **Nexus Propriedades** (CRECI 28189 J).

🔗 **Link ao vivo:** _(GitHub Pages — ver Settings → Pages)_

## O que mostra

- **KPIs consolidados:** investimento, impressões, cliques, CTR, conversas iniciadas (leads), CPM, CPC e custo por conversa (CPL).
- **Funil de conversão:** Impressões → Cliques → Conversas, com taxas de cada etapa.
- **Ranking de imóveis:** cards clicáveis + gráficos de conversas e custo por conversa por imóvel.
- **Ranking de criativos:** performance por anúncio (post do Instagram), com link direto pro post.
- **Tabela completa:** todos os dados dia a dia, ordenáveis.
- **Filtros:** período (presets + intervalo customizado) e por imóvel/campanha.

## Identidade visual

Tema dark com a marca Nexus (gradiente laranja `#FF4D00 → #FF9100`) e o símbolo da casa. Sem fontes serif, layout limpo e responsivo.

## Atualizar os dados

Os dados vêm da planilha do cliente. Para sincronizar:

```bash
# baixa a versão mais recente da planilha como CSV
curl -sL "https://docs.google.com/spreadsheets/d/1CidirPhuReZvW3CL7fgJ6jTDnRVyGrMqKx9vPX4Ezpw/export?format=csv&gid=0" -o assets/data.csv
```

Depois cole o conteúdo de `assets/data.csv` na constante `CSV` dentro de `index.html` (bloco `DATASET`), commit e push. O GitHub Pages republica automaticamente.

## Stack

Single-file HTML + Chart.js (via CDN). Sem build, sem dependências. Roda em qualquer hospedagem estática.
