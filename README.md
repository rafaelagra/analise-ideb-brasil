# Análise da Qualidade da Educação no Brasil (IDEB 2005–2021)

## 📌 Visão geral
Este projeto investiga a evolução e as desigualdades do **Índice de Desenvolvimento da Educação Básica (IDEB)** entre estados, regiões, etapas de ensino e redes (pública x privada), com dados do INEP de 2005 a 2021. O trabalho cobre todo o ciclo de análise: tratamento em Python, análise exploratória, dashboard no Looker Studio e recomendações de política educacional.

## 🗂️ Estrutura do repositório
| Arquivo | Conteúdo |
| :--- | :--- |
| `analise_ideb_BR.ipynb` | Notebook com tratamento, integração, análise exploratória e conclusões |
| `base_dados_ideb/` | As 4 tabelas originais do INEP (Brasil, Região, UF, Município) |
| `ideb_uf_tratado.csv` | Base tratada usada no Looker Studio |
| `Dashboard_IDEB_-_Análise_da_Educação_Brasileira.pdf` | Exportação do dashboard |

## 🧹 Tratamento e preparação
| Etapa | O que foi feito |
| :--- | :--- |
| **Duplicatas** | `duplicated().sum()` nas 4 tabelas, por linha inteira e por chave (`ano + UF + rede + etapa`). **Nenhuma duplicata encontrada.** |
| **IDEB nulo** | 24 linhas (0,9%) sem nota divulgada pelo INEP (rede privada do Norte em 2009 e rede estadual de RR) foram **removidas**. |
| **Meta (projeção) nula** | 22% das linhas (2005 é o ano-base e 2021 não tem meta nesta base). **Mantida como vazia, e não como zero.** Com zero, o indicador de metas atingidas ficava inflado em **64,8%**; o valor correto, só com meta real, é **54,6%**. |
| **Padronização** | `ano` como inteiro, colunas numéricas como float, textos sem espaços e em minúsculas, rótulos legíveis (`etapa`, `rede_label`) e validação das faixas (IDEB de 0 a 10). |
| **Sobreposição de redes** | `total` já inclui todas as redes e `estadual` está contida em `publica`. A base foi separada em **`rede = total`** (KPIs, mapa, ranking, evolução) e **pública x privada** (comparação de redes), para não contar a mesma escola duas vezes. |

## 🔗 Integração das tabelas e granularidade
**Granularidade escolhida: UF × ano × etapa × rede**, que permite comparar os 27 estados no mapa e no ranking mantendo a leitura por rede e etapa, com uma base leve (2.649 linhas) para o dashboard.

- **UF + Região**: mapeamento UF → região (IBGE) seguido de `merge` com a tabela de Região (`ano + regiao + rede + ensino + anos_escolares`), trazendo `ideb_regiao`.
- **UF + Brasil**: `merge` com a tabela nacional (`ano + rede + ensino + anos_escolares`), trazendo `ideb_brasil` e `diferenca_vs_brasil`.
- **Município**: com 283 mil linhas, é detalhada demais para o painel. Foi **agregada por UF** para medir a desigualdade interna de cada estado.
- Todos os merges usam `validate='m:1'` e o número de linhas foi conferido antes e depois.

## 🧮 Novas colunas
`diferenca_meta`, `status_meta` (Meta Atingida / Abaixo da Meta / Sem Meta), `meta_atingida_num`, `regiao`, `ideb_regiao`, `ideb_brasil`, `diferenca_vs_brasil`, `diferenca_vs_regiao`, `etapa`, `rede_label` e `uf_iso` (código ISO usado no mapa).

## 🔍 Análise exploratória
1. **Estatística descritiva (`describe()`)**: IDEB médio de 4,2 na rede total (mín. 2,4, máx. 6,7).
2. **Distribuição**: as etapas quase não se sobrepõem. O Ensino Médio nunca passou de 4,8 em nenhuma UF.
3. **Evolução temporal**: Anos Iniciais +2,05, Anos Finais +1,59 e Ensino Médio só **+0,81** (2005–2021), com estagnação entre 2009 e 2015.
4. **Pública x Privada e outliers (IQR)**: a diferença cresce de 1,75 para 2,2 pontos ao longo das etapas. Há 4 outliers, incluindo o Médio público de GO, ES e PR com desempenho excepcional.
5. **Correlação (`corr()`)**: taxa de aprovação x IDEB **r = 0,88**, e nota SAEB padronizada x IDEB **r = 0,95**. Parte da primeira vem da própria fórmula do IDEB (nota × aprovação).
6. **Ranking 2021**: Top 5 com SP, PR, DF, CE e GO; os últimos são BA, MA, RN, PA e AP.
7. **Regiões**: Sul e Sudeste lideram. Nenhuma UF do Norte ficou acima do IDEB nacional em 2021.
8. **Municípios**: no Ceará, a diferença entre o melhor e o pior município chega a 4,8 pontos.

## 📊 Principais indicadores
| Indicador (rede total) | Valor |
| :--- | :--- |
| IDEB médio das UFs em 2021 | **4,85** |
| % de metas atingidas (2007–2019) | **58,7%** (Anos Iniciais 93%, Anos Finais 51%, **Ensino Médio 32%**) |
| Correlação aprovação x IDEB | **r = 0,88** |
| Diferença privada − pública (Ensino Médio) | **2,2 pontos** |

## ✅ O que fazer com isso?
1. **Priorizar o Ensino Médio**: é a etapa que menos cresceu e que menos atingiu as metas (32%). Tempo integral, recomposição de aprendizagem e combate ao abandono.
2. **Replicar o que funciona na rede pública**: estudar o Médio público de GO, ES e PR e o modelo de colaboração do Ceará nos Anos Iniciais.
3. **Focar recursos no Norte e no Nordeste**, começando por AP, PA, RN, MA e BA, com apoio condicionado à melhora de aprendizagem.
4. **Não melhorar o IDEB "pela aprovação"**: metas e incentivos devem acompanhar também a nota SAEB.
5. **Olhar para dentro dos estados**: usar o IDEB municipal para apoiar os municípios da cauda inferior.
6. **Recompor a alfabetização pós-pandemia**: os Anos Iniciais caíram de 5,77 para 5,63 em 2021.

**Limitações:** dados agregados por UF (não por escola); 2021 sem meta nesta base; no Ensino Médio, a rede pública é representada pela rede estadual.

## 📈 Dashboard interativo
Painel com filtros (ano, região, UF, etapa, rede), cartões de KPI, mapa do Brasil por estado, ranking das UFs, evolução por etapa (linha), comparação pública x privada, status das metas e tabela detalhada.

🔗 **[Acesse o dashboard no Looker Studio](https://lookerstudio.google.com/reporting/96678d55-d0c0-445b-85ff-209e62710a6d)**

## 💻 Tecnologias
Python (Pandas, NumPy, Matplotlib, Seaborn) · Google Colab / Jupyter · Looker Studio · GitHub

## ▶️ Como reproduzir
1. Abra `analise_ideb_BR.ipynb` no Google Colab ou no Jupyter.
2. No Colab, envie os 4 arquivos de `base_dados_ideb/` para `/content`. Localmente, o notebook lê a pasta `base_dados_ideb/` automaticamente.
3. Execute todas as células. O arquivo `ideb_uf_tratado.csv` será gerado para o Looker Studio.

---

## 🙋 Autor
**Rafael Agra** · [LinkedIn](https://www.linkedin.com/in/rafael-agra-201005355/)
