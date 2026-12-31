# Dicionário de dados — Acidentes de Trabalho Brasil & Global

Fonte: extração somente leitura do modelo em 2026-12-31 e páginas de apoio do relatório. Bases brutas não são publicadas neste repositório. O que não foi evidenciado está marcado como não documentado.

## Fontes e períodos

| Fonte | Cobertura documentada |
|---|---|
| CAT/MTE (CAT/INSS no relatório) | 2015–2026, com 2026 parcial |
| AEAT (AEAT/MPS no relatório) | 2016–2024; Região AEAT 2022–2024 |
| OIT/ILOSTAT | 2015–2024 |
| IBGE | citada na extração; cobertura não detalhada |
| Eurostat ESAW | 2015–2024 |
| Benchmark CNAE | 2023–2024 |

Período principal do painel: **2015–2024**. Outras fontes citadas no relatório: SmartLab/MPT-OIT, BLS, HSE, Previdência Social e RAIS.

Regra de leitura: ano fora da cobertura da fonte aparece em branco, nunca como zero. Bases diferentes têm universos diferentes — por exemplo, o total AEAT 2024 (com e sem CAT) não é o mesmo recorte do Operacional (CAT por sexo/corpo).

## Modelo

- **29 tabelas**: 5 dimensões, 23 fatos e tabela `Medidas`
- **172 colunas** no modelo (colunas por tabela: não documentadas)
- **171 medidas DAX** declaradas (fórmulas não exibidas)
- **39 relacionamentos muitos-para-um** (fato → dimensão), filtro em direção única (dimensão filtra fato), sem bidirecional e sem hierarquias declaradas

### Dimensões

| Tabela | Descrição |
|---|---|
| `DimCalendario` | Tempo, 2015–2026 (2026 parcial) |
| `DimSexo` | Sexo; membro em branco documentado |
| `DimUF` | 27 UFs; UF não informada documentada |
| `DimRegiao` | 5 regiões |
| `DimPais` | 103 países; países sem tradução documentados |

### Fatos evidenciados

23 tabelas fato de CAT, AEAT, Global e população. Evidenciados na extração: `FatoCAT_UF`, `FatoCAT_Tipo`, `FatoCAT_Corpo`, `FatoCAT_Idade`, `FatoCAT_Mes`, `FatoCAT_CNAE`, `FatoAEAT_UF`, `FatoGlobal_Pais`, `FatoGlobal_Serie`, `FatoPopulacao_UF` e `FatoPopulacao_Pais`. Os demais fatos não foram nomeados na extração.

## Categorias de medidas DAX

CAT · AEAT · Global · Taxas/Índices · Variação/YoY · Rankings/Participação · Qualidade. Fórmulas: não exibidas — não reproduzidas aqui.

## Regras de qualidade documentadas

- Membro em branco de sexo
- UF não informada
- Países sem tradução
- 2026 parcial (não comparar como ano fechado)
- Divergências CAT × AEAT documentadas no relatório
- Ano fora da cobertura = branco, não zero

## Lacunas não evidenciadas

- Colunas de cada tabela e tipos
- Fórmulas DAX das 171 medidas
- Processo de ETL (ferramenta, etapas, transformações), Power Query, SQL e Python
- Nome dos 12 fatos não listados na extração
