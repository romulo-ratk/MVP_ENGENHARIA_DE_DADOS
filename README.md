# MVP — Análise de Dados e Boas Práticas

**Fundos imobiliários diante do IFIX, do IDIV e dos ciclos da Selic (2021–2025)**

Autor: Rômulo A. T. Kohler — Pós-graduação em Ciência de Dados e Analytics (PUC-Rio), disciplina Análise de Dados e Boas Práticas

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/romulo-ratk/MVP_ANALISE_DADOS_FIIS/blob/main/Romulo_Kohler_MVP_Analise_Dados_FII.ipynb)

## Objetivo

Análise exploratória e pré-processamento de dados públicos de fundos imobiliários (FIIs) negociados na B3, para responder a duas perguntas:

- **H1:** entre 2021 e 2025, houve FIIs negociados na B3 com retorno total maior que o IFIX e que o IDIV no mesmo intervalo? Em que proporção?
- **H2:** quais tipos e segmentos de FII tiveram o maior dividend yield nas fases de alta e nas fases de queda da Selic?

A unidade de observação é um fundo em um mês de referência. O trabalho é descritivo: não há treinamento de modelo.

## Principais resultados

- **H1:** dos 267 fundos analisados, 112 (41,9%) tiveram retorno total maior que o IFIX no mesmo intervalo, e 28 (10,5%) superaram também o IDIV. O fundo típico ficou abaixo dos dois índices: mediana de −5,9 p.p. em relação ao IFIX e de −35,8 p.p. em relação ao IDIV.
- **H2:** os fundos de papel tiveram o maior dividend yield mediano nas duas fases (1,04% ao mês na alta e 0,93% na queda). Os de tijolo ficaram perto de 0,55% em todas as fases.
- O tipo e o segmento do fundo pesaram mais no dividend yield do que a fase da Selic, e o rendimento dos fundos de papel também acompanhou a inflação (IPCA).

## Estrutura do notebook

| Seção | Conteúdo |
|---|---|
| 1. Problema e perguntas | Contexto, hipóteses H1 e H2, premissas e limites da análise |
| 2. Fonte e significado dos dados | Proveniência, versão dos dados e dicionário das variáveis |
| 3. Ambiente e carregamento | Bibliotecas e carga dos arquivos |
| 4. Análise exploratória | Qualidade dos dados, estatísticas descritivas e Figuras 1 a 5 |
| 5. Pré-processamento e decisões | Visões analíticas e decisões D1 a D3, com comparação de alternativas |
| 6. Respostas e conclusão | Resultados da H1 e da H2, Figuras 6 e 7 e considerações finais |
| Final | Referências, declaração de uso de IA e checklist de entrega |

Decisões do pré-processamento:

- **D1:** tipo do fundo (papel, tijolo ou fundo de fundos) pela composição da carteira, e não pelo segmento declarado.
- **D2:** dividend yield fora da faixa de 0% a 5% ao mês tratado como ausente.
- **D3:** na H1, exclusão dos fundos com meses suspeitos e dos fundos com menos de 120 pregões com negócio por ano.

## Conteúdo do repositório

| Caminho | Descrição |
|---|---|
| `Romulo_Kohler_MVP_Analise_Dados_FII.ipynb` | Notebook do MVP: problema, dados, análise exploratória, pré-processamento e respostas às hipóteses |
| `dados/` | Cópia congelada dos dados usados, em Parquet, lida automaticamente pelo notebook |

Arquivos em `dados/`:

| Arquivo | Fonte | Conteúdo |
|---|---|---|
| `cvm_inf_mensal_fii_geral_2021_2025.parquet` | CVM — Informe Mensal Estruturado de FII | Cadastro mensal dos fundos |
| `cvm_inf_mensal_fii_complemento_2021_2025.parquet` | CVM — Informe Mensal Estruturado de FII | Patrimônio, cotas, dividend yield e amortização |
| `cvm_inf_mensal_fii_ativo_passivo_2021_2025.parquet` | CVM — Informe Mensal Estruturado de FII | Composição da carteira |
| `b3_cotahist_fii_2020_2025.parquet` | B3 — COTAHIST | Pregões de FII no mercado à vista (dez/2020 a dez/2025) |
| `b3_indices_ifix_idiv_2020_2025.parquet` | B3 — estatísticas históricas dos índices | Fechamentos diários do IFIX e do IDIV |
| `bcb_sgs_selic_meta_2020_2025.parquet` | Banco Central — SGS, série 432 | Meta da taxa Selic |

**Versão dos dados:** arquivos obtidos nas fontes oficiais em 03/12/2026 e congelados em Parquet (cerca de 16 MB). A CVM republica os informes toda semana, e baixar as fontes em outra data pode trazer valores diferentes.

## Como executar

1. Abra o notebook no Colab pelo botão acima.
2. Execute todas as células (**Ambiente de execução → Executar tudo**).

A carga procura cada arquivo nesta ordem: pasta `dados/` local, cópia desta pasta no GitHub e, por último, a fonte oficial (CVM, B3 ou Banco Central). Nenhuma etapa exige login ou credenciais. Não há operações aleatórias, então não há sementes a fixar.

Durante a execução, os dados preparados (`painel_fii_mes.parquet`, `h1_fundos.parquet` e `fases_selic.parquet`) são gravados em `dados/preparados/`, no ambiente do Colab. Essa pasta não fica no repositório.

**Dependências** (versões da execução no Colab em 09/12/2026): Python 3.13, pandas 2.2.3, numpy 2.4.6, matplotlib 3.10.0, requests 2.34.2 e pyarrow 23.0.1. Todas já vêm instaladas no Colab.

## Fontes e condições de uso

- CVM: Portal de Dados Abertos, Open Database License (ODbL) — https://dados.cvm.gov.br/dataset/fii-doc-inf_mensal
- B3: cotações históricas e estatísticas históricas dos índices, dados divulgados publicamente, usados para fins acadêmicos — https://www.b3.com.br
- Banco Central do Brasil: dados abertos do SGS — https://dadosabertos.bcb.gov.br

A declaração de uso de IA está no fim do notebook, antes do checklist.
