# Brasileirão Série A 2003–2024: integração de fontes

> **Status:** CP1, fontes de dados e primeiro merge validado (Semana 16)

## Tema e pergunta-guia

**Tema:** desempenho dos clubes e vantagem de jogar em casa no Campeonato Brasileiro Série A (2003–2024).

**Pergunta-guia:** *A vantagem do mandante no Brasileirão diminuiu ao longo dos anos? E as estatísticas de jogo (finalizações, posse de bola, escanteios) ajudam a explicar essa vantagem?*

<!-- TODO grupo: ajustar o tema e a pergunta-guia, se necessário, antes de enviar -->

## Integrantes

| Nome | Matrícula | GitHub |
|---|---|---|
| Matheus Sabino Ribeiro | 2313148 | [TheusSabino](https://github.com/TheusSabino) |
| Andre Marcos de Sousa Tavares | 2313280 | [AndreST141](https://github.com/AndreST141) |
| Gabriel Pedro Silva Dutra | 2310154 | [GabrielDutraZ1](https://github.com/GabrielDutraZ1) |
| Guilherme Poloniato Salomao | 2310359 | [GuiPoloniato](https://github.com/GuiPoloniato) |

## Fontes de dados

| # | Fonte | Publicador | Link | Data da coleta | Formato | Papel no projeto |
|---|---|---|---|---|---|---|
| **P** | `brasileirao_limpo.csv`, dataset do trabalho de limpeza (1ª atividade) | Grupo, a partir do *Brasileirao_Dataset* (Adão Duque) | [github.com/adaoduque/Brasileirao_Dataset](https://github.com/adaoduque/Brasileirao_Dataset) | 14/10/2026 (versão limpa) | CSV | **Fonte principal**: 8.785 partidas, 1 linha por jogo |
| **N1** | Pacote `brasileirao`: tabela `matches` | **William Amorim** (publicador diferente da principal) | [github.com/williamorim/brasileirao](https://github.com/williamorim/brasileirao) · [CSV](https://raw.githubusercontent.com/williamorim/brasileirao/master/data-raw/csv/matches.csv) | 02/12/2026 | CSV | **Validação** independente de data e placar (o autor indica como origem o chancedegol.com.br até 2019 e o ge.globo a partir de 2020) |
| **N2** | `campeonato-brasileiro-estatisticas-full.csv` | Adão Duque | [CSV](https://raw.githubusercontent.com/adaoduque/Brasileirao_Dataset/master/campeonato-brasileiro-estatisticas-full.csv) | 02/12/2026 | CSV | **Enriquecimento**: chutes, chutes no alvo, posse, passes, faltas, cartões, impedimentos e escanteios por clube e partida |

**Fontes de referência**, usadas para resolver divergências e não integradas como tabela:
- Súmulas oficiais da CBF: [cbf.com.br](https://www.cbf.com.br/futebol-brasileiro/tabelas/campeonato-brasileiro/serie-a/2024)
- RSSSF Brasil, resultados por rodada: [rsssf.org/tablesb](https://rsssf.org/tablesb/braz2019.html)

## Estrutura do repositório

```
.
├── README.md
├── requirements.txt
├── dados/
│   ├── brutos/                 # arquivos exatamente como foram baixados (não editar)
│   │   ├── brasileirao_limpo.csv
│   │   ├── williamorim_matches.csv
│   │   └── campeonato-brasileiro-estatisticas-full.csv
│   └── processados/            # gerados pelo notebook
│       ├── brasileirao_integrado_cp1.csv
│       ├── divergencias_placar.csv
│       └── divergencias_data.csv
└── notebooks/
    └── 01_extracao_integracao.ipynb
```

## Como reproduzir

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_extracao_integracao.ipynb   # Kernel → Restart & Run All
```

Se faltar algum arquivo em `dados/brutos/`, o próprio notebook baixa as fontes novas a partir dos links acima.

## Resultado do CP1 (resumo)

| Etapa | Linhas | Sem correspondência |
|---|---|---|
| Fonte principal | 8.785 | — |
| N1 após limpeza (recorte 2003–2024, sem jogos não disputados, sem duplicata) | 8.785 | — |
| **Merge 1**: Principal × N1 em `(temporada, mandante, visitante)`, `validate="one_to_one"` | 8.785 | **0** |
| **Merge 2**: resultado × N2 em `ID`, `validate="one_to_one"` | 8.785 | **0** (mas só há estatísticas coletadas de 2015 a 2023) |

- Nenhum merge multiplicou linhas: 8.785 antes e 8.785 depois.
- Sem harmonizar os nomes dos clubes, **3.317 jogos** ficariam sem par.
- A validação de conteúdo encontrou **8 placares** e **89 datas** divergentes entre P e N1. Eles estão listados em `dados/processados/` para conferência nas súmulas.
