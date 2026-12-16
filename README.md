# Satisfação dos formandos @ CESAE Digital

Projeto final do curso **Data Analyst** (CESAE Digital, 2026), desenvolvido pela **Team D**: Diogo Gomes (Team Leader), Kelly Pitella e Lucas Rocha.

> **In English:** Final project of the CESAE Digital Data Analyst course. We combined training-satisfaction surveys with academic results, classified open-ended comments with a multilingual BERT sentiment model in Python, and built a 6-page Power BI dashboard. All data is synthetic.

> ⚠️ **Dados sintéticos.** Todos os registos foram criados pela equipa para o projeto. Os resultados não representam formandos, formadores nem cursos reais do CESAE Digital.

## O desafio

O cliente (CESAE Digital) pediu-nos para:

- consolidar os questionários de satisfação sobre formadores, módulos e logística;
- cruzá-los com os resultados académicos (nota final e assiduidade);
- classificar o sentimento dos comentários abertos em Python;
- construir um dashboard interativo para apoiar decisões pedagógicas.

**Pergunta central:** como usar as avaliações e os comentários para identificar o que pode ser melhorado na formação?

## Dados

| | |
|---|---|
| Questionários elegíveis | 3 420 (2 572 respondidos) |
| Inscrições | 480, em 8 cursos e 24 turmas |
| Comentários escritos | 5 019 |
| Período | módulos terminados entre fev. 2021 e jul. 2025 |
| Escala de satisfação | 1 a 5 (formador, módulo, logística) |

Todos os registos têm `Origem_Dados = SINTETICO`. Os identificadores usam o prefixo `SIM-` e os formadores aparecem como "Docente fictício NN". Os dados foram criados pela equipa para o projeto e o script gerador não está incluído neste repositório.

## Como trabalhámos

`Excel` (exploração e verificação) → `Python` (análise de sentimento) → `DAX` (indicadores) → `Power BI` (dashboard)

### Análise de sentimento (Python)

O script [`src/analise_sentimento.py`](src/analise_sentimento.py):

1. lê os dados, remove colunas pessoais e valida as colunas obrigatórias;
2. desdobra cada questionário numa linha por dimensão (formador, módulo, logística);
3. classifica os comentários com o modelo [`nlptown/bert-base-multilingual-uncased-sentiment`](https://huggingface.co/nlptown/bert-base-multilingual-uncased-sentiment) (1–2 estrelas = negativo, 3 = neutro, 4–5 = positivo), com cache para não reclassificar textos já vistos;
4. exporta um CSV pronto para o Power BI;
5. responde às perguntas de análise: adesão aos comentários, sentimento por dimensão e nota média por sentimento.

### Dashboard (Power BI)

Seis páginas: **Visão geral e participação**, **Avaliações (síntese e detalhe)**, **Resultados académicos (relações e grupos)** e **Comentários e sentimento**.

![Visão geral e participação](images/01_visao_geral.png)

<details>
<summary>Ver as restantes páginas</summary>

**Avaliações: síntese**
![Avaliações: síntese](images/02_avaliacoes_sintese.png)

**Avaliações: análise detalhada**
![Avaliações: análise detalhada](images/03_avaliacoes_detalhe.png)

**Resultados académicos: relações**
![Resultados académicos: relações](images/04_resultados_relacoes.png)

**Resultados académicos: por grupo**
![Resultados académicos: por grupo](images/05_resultados_grupos.png)

**Comentários e sentimento**
![Comentários e sentimento](images/06_comentarios_sentimento.png)

</details>

## Principais resultados

- Satisfação média de **3,50/5**; taxa de resposta de **75,2%**.
- Formadores com a média mais alta (**3,59**); logística com a mais baixa (**3,43**).
- **15,4%** das avaliações têm pontuação 1 ou 2.
- **52,7%** dos comentários classificados como positivos pelo modelo.
- Correlações entre satisfação, nota final e assiduidade próximas de zero.
- Cenário analisado em detalhe: no Percurso de Marketing Digital a logística desce para **2,86/5**, com destaque para a turma SIM-08-02; os comentários negativos sobre logística falam de acesso, computadores e plataforma.

O sentimento é uma previsão de um modelo, não validada com anotação humana: deve ser lido como indicação.

## Estrutura do repositório

```
├── data/
│   ├── dados_projeto.csv          # dados sintéticos de entrada (3 420 questionários)
│   └── powerbi_sentimento.csv     # saída do Python usada no Power BI
├── src/
│   └── analise_sentimento.py      # análise de sentimento
├── powerbi/
│   └── CESAE_Analise_Sentimento.pbix
├── docs/
│   └── analise_dashboard_marketing_digital.pdf
├── images/                        # capturas das 6 páginas do dashboard
└── requirements.txt
```

## Como executar

```bash
pip install -r requirements.txt
python src/analise_sentimento.py --dados data/dados_projeto.csv --saida output
```

Na primeira execução o modelo é descarregado do Hugging Face (algumas centenas de MB). O script grava `output/powerbi_sentimento_v4.csv`; o ficheiro usado no dashboard é `data/powerbi_sentimento.csv`. A opção `--validar` precisa de uma amostra anotada pela equipa, que não está incluída.

O ficheiro `.pbix` abre-se no Power BI Desktop. Os dados já vêm no modelo; para atualizar, aponte a origem para `data/powerbi_sentimento.csv` em *Transformar dados → Definições da origem de dados*.

## O meu contributo (Lucas Rocha)

- Script de análise de sentimento em Python (perguntas 5, 6 e 7: adesão aos comentários, sentimento por dimensão, sentimento vs. nota).
- Página **Comentários e sentimento** do dashboard.
- Apresentação da parte de Python e demonstração do dashboard na apresentação final.

## Equipa

Diogo Gomes · Kelly Pitella · Lucas Rocha — com o acompanhamento de Bruno Santos (CESAE Digital).
