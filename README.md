<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:062b4f,50:0b4f7a,100:0ea5c8&text=Transporte%20A%C3%A9reo%20Brasileiro&fontColor=ffffff&fontSize=42&fontAlignY=38&desc=Dashboard%20ANAC%20em%20Power%20BI%20%7C%202000%E2%80%932024%20%7C%208%20p%C3%A1ginas&descAlignY=60&descSize=18" width="100%" alt="Dashboard ANAC em Power BI" />

<br/>

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Medidas%20%26%20KPIs-0b4f7a?style=for-the-badge)
![Modelagem](https://img.shields.io/badge/Modelagem-Anal%C3%ADtica-062b4f?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portf%C3%B3lio-0ea5c8?style=for-the-badge)

<br/><br/>

**Passageiros, carga, oferta, demanda e eficiência operacional da aviação civil brasileira em 25 anos de dados estatísticos — com a pergunta central: o transporte aéreo já se recuperou do choque de 2020?**

<img src="images/capa.png" width="100%" alt="Capa do dashboard ANAC — Transporte aéreo brasileiro em dados" />

</div>

---

## 🎬 Funcionamento do dashboard

<img src="images/funcionamento-lento.gif" width="100%" alt="Funcionamento do dashboard ANAC" />

---

## 📌 Visão geral

O **Dashboard ANAC — Transporte Aéreo Brasileiro em Dados** é um relatório interativo em **Power BI** com **8 páginas**, construído sobre os dados estatísticos da **ANAC (Agência Nacional de Aviação Civil)** para o período **2000–2024**. O ano de 2025 é excluído das tendências por truncamento — regra de qualidade explicitada na própria capa e no rodapé das páginas.

A leitura é organizada como uma **missão**: cada página responde a uma pergunta, com conclusão no título e evidência no gráfico.

> Pergunta central do projeto: **como está a recuperação do transporte aéreo brasileiro depois de 2020 — em passageiros, carga, decolagens e ocupação?**

### Números de abertura (2024)

| Indicador | Valor | Leitura |
|---|---|---|
| Passageiros | **121,4 milhões** | −0,24% vs. 2019 · +5,2% vs. 2023 |
| Carga + correio | **1,52 milhão de toneladas** | +17,6% vs. 2019 · +9,4% vs. 2023 |
| Decolagens | **944 mil** | −1,2% vs. 2019 · +1,7% vs. 2023 |
| Load factor | **84,0%** | RPK/ASK de 84,0% · +0,4 p.p. vs. 2019 |
| Recuperação (XP) | **99,8%** | faltam 0,24% para o patamar de 2019 em passageiros |

---

## 🎯 Objetivo do projeto

- Medir a **recuperação pós-2020** da aviação civil brasileira com indicadores comparáveis
- Acompanhar **passageiros, carga, decolagens e load factor** em série longa (2000–2024)
- Comparar **empresas, aeroportos e rotas** em páginas dedicadas
- Explicitar **qualidade dos dados**: cobertura, truncamento de 2025 e fontes
- Demonstrar em portfólio o ciclo **fonte oficial → modelo → indicadores → design → conclusão**

---

## 📁 Estrutura do repositório

```text
dashboard-anac-powerbi/
│
├── background/      # Referências do layout e da identidade visual
├── docs/            # Dicionário de dados e de indicadores
│   ├── dicionario_dados.md
│   └── dicionario-de-indicadores.md
├── images/          # Capturas reais das páginas do dashboard
├── powerbi/         # Referências do relatório e do modelo semântico
└── README.md        # Apresentação do projeto
```

> Sem pasta `data/` pública: por governança, bases brutas e o arquivo interno do relatório não são publicados. O dicionário em `docs/` descreve fonte, tabelas e regras sem expor base bruta.

---

## 🎨 Design e prototipação

- 🔵 **Identidade azul aeronáutica** com amarelo de sinalização, herdada do universo ANAC
- 🧭 **Navegação numerada** (01–08) sempre visível na lateral
- 🏷️ **Conclusão no título**: cada página declara o achado antes do gráfico
- 📐 **KPIs com contexto**: valor, variação vs. 2019 e variação anual no mesmo card
- ⚠️ **Regra de qualidade visível**: “2025 excluído das tendências por truncamento” na capa e nos rodapés

---

## 🏗️ Arquitetura da solução

### 1. Camada de dados — ETL

- **Fonte oficial:** ANAC, dados estatísticos do transporte aéreo **2000–2024**, com referências do setor citadas no relatório (CENIPA, DECEA e INFRAERO)
- Período analítico **2000–2024**, com 2025 tratado como truncado e fora das tendências
- Indicadores de **demanda** (passageiros, RPK), **oferta** (ASK, decolagens) e **eficiência** (load factor)
- Processo de ETL (ferramenta, etapas e transformações), Power Query, SQL e Python: **não documentados** na extração — não afirmados aqui

### 2. Camada analítica — modelagem + DAX

- Modelo semântico com **6 tabelas** e **1 relacionamento muitos-para-um** de `FatoANAC` para a dimensão anual
- Tabelas evidenciadas: `FatoANAC`, tabela anual/calendário, `Aeroportos`, `Empresas`, `Qualidade` e `Rotas`
- Comparativos exibidos no relatório: **vs. 2019** (base pré-pandemia), **variação anual** e **índice de recuperação** — fórmulas DAX não exibidas na extração

### 3. Camada visual — dashboard

- Storytelling em formato de **missões**: pergunta → evidência → conclusão
- Hierarquia clara de KPIs, séries e mapa, com navegação orientada à investigação

---

## 🗂️ Estrutura de dados

| Tabela | Papel evidenciado |
|---|---|
| `FatoANAC` | Tabela fato do transporte aéreo |
| Tabela anual/calendário | Dimensão anual ligada à `FatoANAC` (nome exato não confirmado na extração) |
| `Aeroportos` | Leitura por aeroportos |
| `Empresas` | Leitura por empresas aéreas |
| `Qualidade` | Qualidade dos dados |
| `Rotas` | Leitura por rotas |

Colunas de cada tabela: **não documentadas** na extração.

---

## ⭐ Modelagem dimensional

Modelo semântico enxuto, com 6 tabelas e 1 relacionamento muitos-para-um de `FatoANAC` para a dimensão anual. As demais tabelas (`Aeroportos`, `Empresas`, `Qualidade`, `Rotas`) sustentam as leituras por tema do relatório; relacionamentos adicionais não foram evidenciados na extração e não são afirmados aqui.

---

## 📐 Métricas criadas (DAX)

Indicadores exibidos no relatório, agrupados por tema. As fórmulas DAX não foram exibidas na extração, por isso não são reproduzidas aqui.

| Categoria | Indicadores exibidos |
|---|---|
| Demanda | Passageiros, carga + correio, RPK |
| Oferta | Decolagens, ASK |
| Eficiência | Load factor (RPK/ASK) |
| Comparativos | Variação vs. 2019, variação anual, índice de recuperação (XP) |

---

## 🧭 Estrutura do dashboard

As **8 páginas** do relatório: Capa, Central de Missões, Visão executiva, Evolução e operação, Empresas, Aeroportos e rotas, Qualidade dos dados e Mapa Interativo.

| Página | O que o usuário encontra |
|---|---|
| 🏠 **Capa** | Identidade do projeto, período, fonte e KPI de abertura |
| 🎯 **Central de Missões** | Mapa de navegação pelas perguntas do relatório |
| 📊 **Visão executiva** | KPIs de 2024, séries 2000–2024 e a missão de recuperação |
| 📈 **Evolução e operação** | Trajetória histórica e operação ao longo do tempo |
| 🏢 **Empresas** | Leitura por companhias aéreas |
| 🛫 **Aeroportos e rotas** | Leitura territorial da malha aérea |
| ✅ **Qualidade dos dados** | Cobertura, regras e limitações das bases |
| 🗺️ **Mapa Interativo** | Exploração geográfica da operação |

### Central de Missões

**Objetivo:** navegar pelas perguntas do relatório a partir de um mapa único.

<img src="images/central-de-missoes.png" width="100%" alt="Central de Missões do dashboard ANAC" />

### Visão executiva — recuperação quase completa

**Indicadores:** passageiros a apenas **0,24% de 2019**, carga **+17,6% acima de 2019** e load factor de **84,0%**.
**Objetivo:** resumir 2024 e a trajetória 2000–2024 em quatro KPIs e duas séries.

<img src="images/visao-executiva.png" width="100%" alt="Visão executiva do dashboard ANAC" />

### Mapa Interativo

**Objetivo:** explorar geograficamente a operação do transporte aéreo.

<img src="images/mapa-interativo.png" width="100%" alt="Mapa interativo do dashboard ANAC" />

---

### Evolução e operação

**Objetivo:** séries de passageiros, carga e decolagens ao longo de 2000–2024.

<img src="images/evolucao-operacao.png" width="100%" alt="Página Evolução e operação do dashboard ANAC" />

### Aeroportos e rotas

**Objetivo:** leitura territorial de aeroportos e rotas do transporte aéreo brasileiro.

<img src="images/aeroportos-rotas.png" width="100%" alt="Página Aeroportos e rotas do dashboard ANAC" />

### Qualidade dos dados

**Objetivo:** cobertura, truncamento e regras de qualidade da série ANAC.

<img src="images/qualidade-dados.png" width="100%" alt="Página Qualidade dos dados do dashboard ANAC" />

---

### Empresas

**Objetivo:** ranking e participação das empresas aéreas.

<img src="images/empresas.png" width="100%" alt="Página Empresas do dashboard ANAC" />

---

## 🔍 Principais análises possibilitadas

✅ Medir a **recuperação pós-pandemia** contra a base de 2019, não só contra o ano anterior
✅ Separar **demanda** (passageiros/carga) de **oferta** (decolagens/ASK) e de **eficiência** (load factor)
✅ Ler **25 anos de série** sem perder o choque de 2020 de vista
✅ Comparar **empresas, aeroportos e rotas** dentro do mesmo padrão de KPI
✅ Auditar **cobertura e truncamento** antes de concluir qualquer tendência

---

## 🔗 Acesso ao Dashboard

➡️ **[Abrir o dashboard publicado no Power BI](https://app.powerbi.com/view?r=eyJrIjoiYjY5OTQyNmQtYzQ5OS00ODU1LThkZGYtN2MzZWJhY2Y0OTVjIiwidCI6ImExNDk1MDI5LThjYjAtNGM3YS1hNWVjLWE3OTQ1NTRlODQzMCJ9)**

---

## 🧰 Stack

**Stack:** Power BI · DAX · modelagem analítica (FatoANAC) · dados estatísticos ANAC 2000–2024

---

## 🛠️ Tecnologias utilizadas

- **Power BI** — relatório, modelo semântico, navegação e publicação
- **Modelagem analítica** — modelo semântico de 6 tabelas com relacionamento fato → dimensão anual
- **Design de dashboards** — identidade visual, cards de KPI e storytelling
- **Git e GitHub** — versionamento e apresentação do portfólio

---

## 🚀 Roadmap

- [ ] Publicar capturas das páginas de Evolução, Empresas e Aeroportos e rotas
- [ ] Confirmar nome exato da tabela anual/calendário e documentar colunas
- [ ] Registrar as medidas DAX de referência e suas regras de validação
- [ ] Atualizar a série quando 2025 fechar sem truncamento

---

## 👤 Autor

**Anderson Eduardo da Silva**
Engenheiro Polímata em transição para Data Science, Inteligência Artificial e Analytics

🔗 [LinkedIn](https://www.linkedin.com/in/anderson-eduardo-da-silva-tec/) · 🐙 [GitHub](https://github.com/andersonsilva93-tec)

---

## 📄 Licença

Licença do autor **Anderson Eduardo da Silva**. Projeto de portfólio publicado para apresentação do trabalho do autor. Reprodução do conteúdo permitida com atribuição e autorização do autor, inclusive para uso comercial. Reprodução sem atribuição ou sem autorização do autor configura plágio e violação de direitos autorais, nos termos da Lei nº 9.610/1998.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:0ea5c8,50:0b4f7a,100:062b4f&section=footer" width="100%" alt="" />

*O céu brasileiro em dados: demanda, oferta e eficiência a serviço da decisão.*

</div>
