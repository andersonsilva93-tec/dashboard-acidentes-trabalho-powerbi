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

<img src="images/funcionamento.gif" width="100%" alt="Funcionamento do dashboard de Acidentes de Trabalho" />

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

## 🧭 Estrutura do dashboard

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

Além das páginas principais, o relatório traz **visões executiva, analítica, operacional e detalhada**, ranking de estados, correlações e insights, mapa geoespacial, perfil de risco, setores econômicos e gravidade e impacto.

---

## 📸 Páginas em destaque

### Central de Indicadores

KPIs do Brasil e do mundo lado a lado, com a regra de comparabilidade declarada no rodapé da própria página.

<img src="images/central.png" width="100%" alt="Central de Indicadores do dashboard de Acidentes de Trabalho" />

### Brasil por UF e região

<img src="images/brasil-uf-regiao.png" width="100%" alt="Análise de acidentes de trabalho por UF e região" />

### Comparação global

<img src="images/comparacao-global.png" width="100%" alt="Comparação global de acidentes de trabalho" />

---

## 🎨 Design

- 🟦🟧 **Identidade de segurança**: azul-marinho com laranja de sinalização e faixa zebrada
- 🧭 **Menu lateral por pergunta** (Operacional, Analítico, Brasil, Global, Corpo & Lesões, Pessoas, Empresa)
- 🏷️ **Cards de análise numerados**, cada um com o recorte declarado antes do clique
- ⚠️ **Governança visível**: base, cobertura e universo escritos na página, não escondidos em nota técnica
- 🔗 **LinkedIn e assinatura do autor** integrados à navegação

---

## 🏗️ Arquitetura da solução

### 1. Camada de dados — fontes oficiais

Fontes citadas no próprio relatório: **SmartLab/MPT-OIT, AEAT/MPS, CAT/INSS, OIT/ILOSTAT, Eurostat (ESAW), BLS e HSE**, além de referências como Previdência Social, IBGE e RAIS.

Cobertura por fonte, documentada na página de apoio do modelo:

- **CAT/INSS:** 2015–2026 (2026 parcial)
- **AEAT/MPS:** 2016–2024 · Região AEAT 2022–2024
- **ILOSTAT/OIT:** 2015–2024 · **Eurostat ESAW:** 2015–2024
- **Benchmark CNAE:** 2023–2024
- Regra do painel: **ano fora da cobertura aparece em branco, nunca como zero**

### 2. Camada analítica — modelo estrela + DAX

O modelo é documentado dentro do próprio relatório, nas páginas de apoio:

| Componente | Evidência no relatório |
|---|---|
| Tabelas | **29** (166 colunas) |
| Dimensões | **5** — DimCalendario, DimSexo, DimUF, DimRegiao, DimPais |
| Fatos | **20** tabelas fato + empresa e benchmark CNAE |
| Medidas DAX | **171** medidas, sem colunas calculadas DAX |
| Relacionamentos | **39** ligações muitos-para-um, filtro único (Single) |
| Regra de filtro | Dimensão filtra fato; fato **não** filtra dimensão |

<img src="images/modelo-estrela.png" width="100%" alt="Página de apoio do modelo estrela" />

<img src="images/relacionamentos.png" width="100%" alt="Página de apoio de relacionamentos do modelo" />

<img src="images/medidas-dax.png" width="100%" alt="Página de apoio de medidas DAX" />

### 3. Camada visual — experiência

- Storytelling por **pergunta de gestão**: operação → tendência → território → mundo → corpo → pessoas → empresa
- **Modo empresa** com cruzamento CNAE e plano de mitigação, ligando o dado público à decisão privada
- Documentos SST preenchíveis para imprimir, fechando o ciclo **dado → documento → ação**

---

## 📁 Estrutura deste repositório

```text
dashboard-acidentes-trabalho-powerbi/
│
├── images/          # Capturas reais das páginas do dashboard
├── docs/            # Dicionário de indicadores e notas de metodologia
├── background/      # Referências do layout e da identidade visual
├── powerbi/         # Referências do relatório e do modelo semântico
└── README.md        # Apresentação do projeto
```

> Por governança, bases brutas e o arquivo interno do relatório não são publicados neste repositório. Aqui fica a **apresentação do projeto**: problema, arquitetura, design, páginas e aprendizados.

---

## 🔍 Principais análises possibilitadas

✅ Priorizar **setores e ocupações** por frequência e gravidade, com Pareto  
✅ Cruzar **parte do corpo, natureza da lesão, sexo e idade** sem perder a base declarada  
✅ Comparar **UFs e regiões** em contagem e em taxa  
✅ Posicionar o **Brasil no mundo** com taxas OIT/Eurostat comparáveis  
✅ Simular a **própria empresa** contra o CNAE nacional e o índice global  
✅ Auditar **cobertura de cada fonte** antes de concluir qualquer tendência  

---

## 🛠️ Tecnologias utilizadas

- **Power BI** — relatório, modelo semântico, navegação e publicação
- **DAX** — 171 medidas de KPI, taxas, comparativos e rankings
- **Modelagem dimensional** — modelo estrela com 5 dimensões, 20 fatos e 39 relacionamentos M:1
- **Design de dashboards** — identidade visual, menu por pergunta e governança na tela
- **Git e GitHub** — versionamento e apresentação do portfólio

---

## 🚀 Roadmap

- [ ] Publicar capturas das visões executiva, operacional e detalhada
- [ ] Documentar o dicionário completo de indicadores em `docs/`
- [ ] Registrar medidas DAX de referência e regras de validação
- [ ] Atualizar as séries conforme AEAT, CAT e ILOSTAT fecharem novos anos

---

## 👤 Autor

**Anderson Eduardo da Silva**
Engenheiro Polímata em transição para Data Science, Inteligência Artificial e Analytics
Engenheiro de Segurança do Trabalho

🔗 [LinkedIn](https://www.linkedin.com/in/anderson-eduardo-da-silva-tec/) · 🐙 [GitHub](https://github.com/andersonsilva93-tec)

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:f5a300,50:0b3560,100:071d38&section=footer" width="100%" alt="" />

*Segurança do trabalho com dado oficial, modelo auditável e decisão na tela.*

</div>
