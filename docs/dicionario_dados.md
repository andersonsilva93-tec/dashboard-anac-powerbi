# Dicionário de dados — Dashboard ANAC 2000–2024

Fonte: extração somente leitura do modelo em 2026-12-31 e relatório publicado. Bases brutas não são publicadas neste repositório. O que não foi evidenciado está marcado como não documentado.

## Fonte e período

| Item | Descrição |
|---|---|
| Fonte | ANAC — dados estatísticos do transporte aéreo |
| Período analítico | 2000–2024 |
| Regra de qualidade | 2025 excluído das tendências por truncamento (declarado na capa e nos rodapés) |
| Referências citadas no relatório | CENIPA, DECEA e INFRAERO |

## Modelo semântico

- **6 tabelas** e **1 relacionamento muitos-para-um** de `FatoANAC` para a dimensão anual
- Relacionamentos adicionais: não evidenciados

| Tabela | Papel evidenciado |
|---|---|
| `FatoANAC` | Tabela fato do transporte aéreo |
| Tabela anual/calendário | Dimensão anual (nome exato não confirmado na extração) |
| `Aeroportos` | Leitura por aeroportos |
| `Empresas` | Leitura por empresas aéreas |
| `Qualidade` | Qualidade dos dados |
| `Rotas` | Leitura por rotas |

Colunas de cada tabela: não documentadas.

## Indicadores exibidos

| Categoria | Indicadores |
|---|---|
| Demanda | Passageiros, carga + correio, RPK |
| Oferta | Decolagens, ASK |
| Eficiência | Load factor (RPK/ASK) |
| Comparativos | Variação vs. 2019, variação anual, índice de recuperação (XP) |

Valores de abertura 2024 exibidos no relatório: passageiros 121,4 milhões (−0,24% vs. 2019; +5,2% vs. 2023); carga + correio 1,52 milhão de toneladas (+17,6% vs. 2019; +9,4% vs. 2023); decolagens 944 mil (−1,2% vs. 2019; +1,7% vs. 2023); load factor 84,0% (+0,4 p.p. vs. 2019); recuperação (XP) 99,8%.

Fórmulas DAX: não exibidas — não reproduzidas aqui.

## Páginas

Capa, Central de Missões, Visão executiva, Evolução e operação, Empresas, Aeroportos e rotas, Qualidade dos dados e Mapa Interativo. A extração do modelo também citou nomes equivalentes de passageiros/mercado, carga/correio e eficiência/qualidade — conferir nome exato antes de publicar.

## Lacunas não evidenciadas

- Nome exato da tabela anual/calendário e colunas de todas as tabelas
- Fórmulas DAX e contagem de medidas
- Processo de ETL, Power Query, SQL e Python
