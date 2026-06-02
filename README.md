# Orbital RPA Mission Desk

POC de RPA com dados espaciais publicos para a Global Solution 2026 da FIAP, disciplina AI for RPA.

O projeto simula um robo de apoio a exploracao espacial. Ele coleta eventos naturais ativos monitorados pela NASA, consulta a posicao atual da Estacao Espacial Internacional, cruza os dados e gera arquivos tecnicos para analise.

## Integrantes

- Luis Fernando de Oliveira Salgado - RM 561401
- Nícolas Lemos Ribeiro - RM 553273
- Murilo de Faria Benhossi - RM 562358

## Objetivo

Transformar dados publicos e dispersos em uma fila priorizada de possiveis alvos de observacao orbital.

A proposta mostra como um fluxo de RPA pode automatizar coleta, tratamento, analise e geracao de documentos sem depender de banco SQL, chaves privadas ou APIs de IA generativa.

## Principais funcionalidades

- Coleta eventos naturais ativos pela NASA EONET.
- Consulta a posicao atual da ISS.
- Calcula a distancia aproximada entre a ISS e cada evento.
- Classifica prioridade com regras simples e explicaveis.
- Busca imagens e metadados publicos na NASA Image and Video Library.
- Gera planilha, JSON, relatorio HTML, mapa HTML e documento AI-ready.
- Mantem log de auditoria com a justificativa de cada classificacao.

## Tecnologias

- Python
- Google Colab
- requests
- pandas
- openpyxl
- folium
- JSON
- Excel
- HTML
- Markdown

## Fontes de dados

As fontes usadas nao exigem chave de API.

- NASA EONET: eventos naturais em tempo quase real.
- Where the ISS at: posicao atual da ISS.
- NASA Image and Video Library: imagens e metadados publicos.

## Estrutura do repositorio

```txt
.
├── notebooks/
│   └── Orbital_RPA_Mission_Desk.ipynb
├── outputs/
│   └── .gitkeep
├── .gitignore
├── README.md
├── requirements.txt
└── GS_2026_AI_RPA_1Semestre_260525_113827.pdf
```

## Como executar no Colab

1. Abra o Google Colab.
2. Importe o arquivo `notebooks/Orbital_RPA_Mission_Desk.ipynb`.
3. Execute as celulas em ordem.
4. Ao final, baixe os arquivos gerados na pasta `outputs`.

O notebook possui dados de exemplo para manter a demonstracao funcionando caso alguma API esteja temporariamente indisponivel.

## Arquivos gerados

Ao executar o notebook, o robo gera:

- `raw_data.json`: dados brutos coletados.
- `orbital_events.xlsx`: planilha com eventos priorizados, posicao da ISS, imagens e resumo.
- `audit_log.json`: justificativas das classificacoes.
- `mission_report.html`: relatorio visual simples.
- `mission_map.html`: mapa com eventos e posicao atual da ISS.
- `ai_ready_brief.md`: documento pronto para ser colado em um chat de IA.

## Criterios atendidos

### Dominio tecnico e integracao de conceitos

O projeto integra APIs, automacao de processo, analise de dados, documentos, imagens, planilhas e visualizacao.

### Arquitetura de fluxo

O notebook separa coleta, cache, normalizacao, calculo, regras de prioridade e exportacao dos artefatos.

### Inteligencia de dados

A classificacao usa regras auditaveis de score, considerando categoria do evento, distancia ate a ISS e quantidade de fontes associadas.

### Outputs tecnicos

O fluxo gera arquivos estruturados e reutilizaveis, incluindo Excel, JSON, HTML, mapa e Markdown AI-ready.

