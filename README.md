<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:071d38,50:0b3560,100:f5a300&text=Acidentes%20de%20Trabalho&fontColor=ffffff&fontSize=44&fontAlignY=38&desc=Brasil%20e%20Global%20%7C%20Power%20BI%20%7C%2056%20p%C3%A1ginas&descAlignY=60&descSize=18" width="100%" alt="Dashboard de Acidentes de Trabalho Brasil e Global em Power BI" />

<br/>

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-171%20medidas-0b3560?style=for-the-badge)
![Modelagem](https://img.shields.io/badge/Modelagem-Modelo%20Estrela-f5a300?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portf%C3%B3lio-0b3560?style=for-the-badge)

<br/><br/>

**Séries oficiais, corpo e lesões, setores, pessoas e o Brasil no mundo: um painel de segurança do trabalho que cruza bases brasileiras e globais sem misturar o que não é comparável.**

<img src="images/capa.png" width="100%" alt="Capa do dashboard de Acidentes de Trabalho Brasil e Global" />

</div>

---

## 🎬 Funcionamento do dashboard

<img src="images/funcionamento-video.gif" width="100%" alt="Funcionamento do dashboard de Acidentes de Trabalho" />

---

## 📌 Visão geral

O **Dashboard de Acidentes de Trabalho — Brasil & Global** é um relatório interativo em **Power BI** com **56 páginas**, que organiza dados oficiais de acidentes e doenças do trabalho em análises operacionais, analíticas, territoriais e globais.

O diferencial do projeto é a **governança de comparabilidade**: bases diferentes têm coberturas e universos diferentes, e o painel declara isso na tela — por exemplo, o total AEAT 2024 (com e sem CAT) não é o mesmo recorte do Operacional (CAT por sexo/corpo). Quem lê sabe exatamente o que cada número representa.

> Pergunta central do projeto: **onde, em quem e em quais setores o trabalho adoece e mata no Brasil — e como o país se compara ao mundo?**

### Números de abertura (2024)

| Indicador | Valor | Base |
|---|---|---|
| Acidentes no Brasil | **834.048** | total oficial AEAT 2024 |
| Óbitos | **3.394** | liquidados (AEAT) |
| Taxa fatal do Brasil | **6,87 por 100 mil** | OIT 2024 |
| Fatais na UE-27 | **3.367 casos** | Eurostat ESAW 2024 |

---

## 🎯 Objetivo do projeto

- Consolidar **bases oficiais brasileiras e globais** em uma leitura única e auditável
- Responder **onde** (UF, região, setor), **em quem** (sexo, idade, ocupação, parte do corpo) e **como** (tipo, gravidade, lesão)
- Comparar o **Brasil com o mundo** usando taxas padronizadas, não só contagens
- Oferecer um **modo empresa**: aplicar o recorte da própria empresa e comparar com a seção CNAE no Brasil e com o índice global (OIT)
- Documentar o modelo dentro do próprio relatório, com páginas de **apoio técnico**

---

## 📁 Estrutura do repositório

```text
dashboard-acidentes-trabalho-powerbi/
│
├── background/      # Referências do layout e da identidade visual
├── docs/            # Dicionário de dados e de indicadores
│   ├── dicionario_dados.md
│   └── dicionario-de-indicadores.md
├── images/          # Capturas reais das páginas do dashboard
├── powerbi/         # Referências do relatório e do modelo semântico
└── README.md        # Apresentação do projeto
```

> Sem pasta `data/` pública: por governança, bases brutas e o arquivo interno do relatório não são publicados. O dicionário em `docs/` descreve fontes, tabelas e regras sem expor base bruta.

---

## 🎨 Design e prototipação

- 🟦🟧 **Identidade de segurança**: azul-marinho com laranja de sinalização e faixa zebrada
- 🧭 **Menu lateral por pergunta** (Operacional, Analítico, Brasil, Global, Corpo & Lesões, Pessoas, Empresa)
- 🏷️ **Cards de análise numerados**, cada um com o recorte declarado antes do clique
- ⚠️ **Governança visível**: base, cobertura e universo escritos na página, não escondidos em nota técnica
- 🔗 **LinkedIn e assinatura do autor** integrados à navegação

---

## 🏗️ Arquitetura da solução

### 1. Camada de dados — ETL

- Fontes evidenciadas na extração do modelo: **CAT/MTE, AEAT, OIT/ILOSTAT e IBGE**
- Fontes também citadas no próprio relatório: **SmartLab/MPT-OIT, AEAT/MPS, CAT/INSS, OIT/ILOSTAT, Eurostat (ESAW), BLS e HSE**, além de referências como Previdência Social, IBGE e RAIS
- Período principal **2015–2024**; `DimCalendario` cobre **2015–2026**, com 2026 parcial
- Cobertura por fonte, documentada na página de apoio do modelo:
  - **CAT/INSS:** 2015–2026 (2026 parcial)
  - **AEAT/MPS:** 2016–2024 · Região AEAT 2022–2024
  - **ILOSTAT/OIT:** 2015–2024 · **Eurostat ESAW:** 2015–2024
  - **Benchmark CNAE:** 2023–2024
  - Regra do painel: **ano fora da cobertura aparece em branco, nunca como zero**
- Processo de ETL (ferramenta, etapas e transformações): **não documentado** na extração — não afirmado aqui

### 2. Camada analítica — modelagem + DAX

- **Modelo estrela** com **29 tabelas**: 5 dimensões, 23 fatos e tabela `Medidas`
- **172 colunas** no modelo e **171 medidas DAX** declaradas
- **39 relacionamentos muitos-para-um** (fato → dimensão), filtro em direção única (dimensão filtra fato), sem bidirecional e sem hierarquias declaradas
- Medidas agrupadas em CAT, AEAT, Global, Taxas/Índices, Variação/YoY, Rankings/Participação e Qualidade — fórmulas não exibidas na extração

### 3. Camada visual — dashboard

- Storytelling por **pergunta de gestão**: operação → tendência → território → mundo → corpo → pessoas → empresa
- **Modo empresa** com cruzamento CNAE e plano de mitigação, ligando o dado público à decisão privada
- Documentos SST preenchíveis para imprimir, fechando o ciclo **dado → documento → ação**
- Páginas de apoio técnico documentam dimensões, fatos, medidas DAX, modelo estrela e relacionamentos dentro do próprio relatório

---

## 🗂️ Estrutura de dados

### Tabelas dimensão

| Tabela | Descrição |
|---|---|
| `DimCalendario` | Dimensão de tempo, 2015–2026 (2026 parcial) |
| `DimSexo` | Sexo, com membro em branco documentado |
| `DimUF` | Unidades da federação — 27 UFs, com UF não informada documentada |
| `DimRegiao` | Regiões do Brasil — 5 regiões |
| `DimPais` | Países da comparação global — 103 países, com países sem tradução documentados |

### Tabelas fato

23 tabelas fato de CAT, AEAT, Global e população. Fatos evidenciados na extração:

| Fato | Tema |
|---|---|
| `FatoCAT_UF` | CAT por UF |
| `FatoCAT_Tipo` | CAT por tipo |
| `FatoCAT_Corpo` | CAT por parte do corpo |
| `FatoCAT_Idade` | CAT por idade |
| `FatoCAT_Mes` | CAT por mês |
| `FatoCAT_CNAE` | CAT por CNAE |
| `FatoAEAT_UF` | AEAT por UF |
| `FatoGlobal_Pais` | Global por país |
| `FatoGlobal_Serie` | Série global |
| `FatoPopulacao_UF` | População por UF |
| `FatoPopulacao_Pais` | População por país |

Além dos fatos, o modelo tem a tabela `Medidas`. Colunas de cada tabela: **não documentadas** na extração (total do modelo: 172 colunas).

---

## ⭐ Modelagem dimensional

Modelo estrela com 5 dimensões filtrando 23 fatos por 39 relacionamentos muitos-para-um, filtro em direção única (dimensão → fato), sem relacionamento bidirecional e sem hierarquias declaradas. A separação por base (CAT, AEAT, Global, população) é o ponto de governança: universos diferentes não são somados como se fossem o mesmo recorte, e as divergências CAT × AEAT são documentadas no relatório.

<img src="images/modelo-estrela.png" width="100%" alt="Página de apoio do modelo estrela" />

<img src="images/relacionamentos.png" width="100%" alt="Página de apoio de relacionamentos do modelo" />

---

## 📐 Métricas criadas (DAX)

**171 medidas DAX** declaradas, agrupadas nas categorias abaixo. As fórmulas não foram exibidas na extração, por isso não são reproduzidas aqui.

| Categoria | O que agrupa |
|---|---|
| CAT | Medidas sobre a base CAT |
| AEAT | Medidas sobre a base AEAT |
| Global | Medidas da comparação internacional |
| Taxas/Índices | Taxas e índices padronizados |
| Variação/YoY | Variações e comparativos ano a ano |
| Rankings/Participação | Rankings e participações |
| Qualidade | Medidas de qualidade e cobertura dos dados |

<img src="images/medidas-dax.png" width="100%" alt="Página de apoio de medidas DAX" />

---

## 🧭 Estrutura do dashboard

As **56 páginas** incluem Painel Operacional, Analítico, Brasil, Global, Corpo & Lesões, Pessoas, Empresa, Plano/Mitigação, Apoio, Metodologia & Fontes, planos NR e documentos SST, além de visões executiva, analítica, operacional e detalhada, ranking de estados, correlações e insights, mapa geoespacial, perfil de risco, setores econômicos e gravidade e impacto.

| Área | O que o usuário encontra |
|---|---|
| 🏠 **Capa** | Identidade, fontes oficiais e entrada da análise |
| 🗂️ **Central de Indicadores** | KPIs de abertura e mapa das análises |
| ⚙️ **Operacional** | Setores, corpo M/F, lesões e Pareto por CBO |
| 📈 **Analítico / Tendências** | Séries anual e mensal, tipo, sexo e idade |
| 🇧🇷 **Brasil** | UF, região e setor econômico |
| 🌍 **Global / Mundo** | Países e taxas OIT, Brasil no contexto |
| 🩹 **Corpo & Lesões** | Parte do corpo, natureza e fonte da lesão |
| 👥 **Pessoas** | Sexo, idade e ocupação |
| 🏢 **Empresa** | Modo empresa, cruzamento CNAE e plano de mitigação |
| 📄 **Documentos SST** | Documentos preenchíveis para imprimir |
| 🔬 **Metodologia** | Fontes, dicionário, auditoria e guia de navegação |
| 🧩 **Apoio técnico** | Dimensões, fatos, medidas DAX, modelo estrela, relacionamentos, fontes e dicionário |

### Central de Indicadores

**Indicadores:** KPIs do Brasil e do mundo lado a lado.
**Objetivo:** abrir o painel com a regra de comparabilidade declarada no rodapé da própria página.

<img src="images/central.png" width="100%" alt="Central de Indicadores do dashboard de Acidentes de Trabalho" />

### Brasil por UF e região

**Objetivo:** leitura territorial dos acidentes por UF e região.

<img src="images/brasil-uf-regiao.png" width="100%" alt="Análise de acidentes de trabalho por UF e região" />

### Comparação global

**Objetivo:** posicionar o Brasil entre os países com taxas comparáveis.

<img src="images/comparacao-global.png" width="100%" alt="Comparação global de acidentes de trabalho" />

### Apoio — Modelo estrela, Relacionamentos e Medidas DAX

**Objetivo:** documentar o modelo dentro do relatório (imagens nas seções de modelagem e métricas acima).

---

### Painel Operacional

**Objetivo:** leitura operacional de setores, corpo e lesões para priorização.

<img src="images/painel-operacional.png" width="100%" alt="Painel Operacional de Acidentes de Trabalho" />

### Painel Operacional F

**Objetivo:** recorte operacional feminino, com a mesma regra de comparabilidade declarada.

<img src="images/painel-operacional-f.png" width="100%" alt="Painel Operacional F de Acidentes de Trabalho" />

### Corpo & Lesões

**Objetivo:** parte do corpo, natureza e fonte da lesão.

<img src="images/corpo-lesoes.png" width="100%" alt="Página Corpo e Lesões" />

### Pessoas

**Objetivo:** sexo, idade e ocupação das pessoas acidentadas.

<img src="images/pessoas.png" width="100%" alt="Página Pessoas" />

### Metodologia & Fontes

**Objetivo:** fontes, coberturas e regras de comparabilidade entre bases.

<img src="images/metodologia-fontes.png" width="100%" alt="Página Metodologia e Fontes" />

---

### Operacional 3D — Masculino

<img src="images/operacional-3d-masculino-video.png" width="100%" alt="Operacional 3D masculino" />

### Operacional 3D — Feminino

<img src="images/operacional-3d-feminino-video.png" width="100%" alt="Operacional 3D feminino" />

### Dados

<img src="images/dados.png" width="100%" alt="Página de Dados" />

### Apoio

<img src="images/apoio.png" width="100%" alt="Página de Apoio" />

### Detalhe Operacional M

<img src="images/detalhe-operacional-m.png" width="100%" alt="Detalhe Operacional M" />

### Detalhe Operacional F

<img src="images/detalhe-operacional-f.png" width="100%" alt="Detalhe Operacional F" />

---

## 🔍 Principais análises possibilitadas

✅ Priorizar **setores e ocupações** por frequência e gravidade, com Pareto
✅ Cruzar **parte do corpo, natureza da lesão, sexo e idade** sem perder a base declarada
✅ Comparar **UFs e regiões** em contagem e em taxa
✅ Posicionar o **Brasil no mundo** com taxas OIT/Eurostat comparáveis
✅ Simular a **própria empresa** contra o CNAE nacional e o índice global
✅ Auditar **cobertura de cada fonte** antes de concluir qualquer tendência

---

## 🔗 Acesso ao Dashboard

➡️ **[Abrir o dashboard publicado no Power BI](https://app.powerbi.com/view?r=eyJrIjoiNDM1MjU3M2ItMmFmNC00YmVhLWIwYTUtYTJjZDIxZWE3Njg4IiwidCI6ImExNDk1MDI5LThjYjAtNGM3YS1hNWVjLWE3OTQ1NTRlODQzMCJ9)**

---

## 🧰 Stack

**Stack:** Power BI · DAX (171 medidas) · modelagem dimensional (modelo estrela, 29 tabelas) · bases oficiais CAT/AEAT/OIT/IBGE

---

## 🛠️ Tecnologias utilizadas

- **Power BI** — relatório, modelo semântico, navegação e publicação
- **DAX** — 171 medidas de KPI, taxas, comparativos e rankings
- **Modelagem dimensional** — modelo estrela com 5 dimensões, 23 fatos e 39 relacionamentos M:1
- **Design de dashboards** — identidade visual, menu por pergunta e governança na tela
- **Git e GitHub** — versionamento e apresentação do portfólio

---

## 🚀 Roadmap

- [ ] Publicar capturas das visões executiva, operacional e detalhada
- [ ] Documentar colunas de cada tabela e fórmulas das medidas de referência
- [ ] Registrar regras de validação das medidas DAX
- [ ] Atualizar as séries conforme AEAT, CAT e ILOSTAT fecharem novos anos

---

## 👤 Autor

**Anderson Eduardo da Silva**
Engenheiro Polímata em transição para Data Science, Inteligência Artificial e Analytics
Engenheiro de Segurança do Trabalho

🔗 [LinkedIn](https://www.linkedin.com/in/anderson-eduardo-da-silva-tec/) · 🐙 [GitHub](https://github.com/andersonsilva93-tec)

---

## 📄 Licença

Licença do autor **Anderson Eduardo da Silva**. Projeto de portfólio publicado para apresentação do trabalho do autor. Reprodução do conteúdo permitida com atribuição e autorização do autor, inclusive para uso comercial. Reprodução sem atribuição ou sem autorização do autor configura plágio e violação de direitos autorais, nos termos da Lei nº 9.610/1998.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:f5a300,50:0b3560,100:071d38&section=footer" width="100%" alt="" />

*Segurança do trabalho com dado oficial, modelo auditável e decisão na tela.*

</div>
