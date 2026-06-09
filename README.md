# Orbital RPA Mission Desk

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/9luis7/orbital-rpa-mission-desk/blob/main/notebooks/Orbital_RPA_Mission_Desk.ipynb)

POC de RPA com dados espaciais publicos para a Global Solution 2026 da FIAP, disciplina AI for RPA.

O projeto simula um robo de apoio a exploracao espacial. Ele coleta eventos naturais ativos monitorados pela NASA, consulta a posicao atual da Estacao Espacial Internacional, cruza os dados e gera arquivos tecnicos para analise.

## Integrantes

- Luis Fernando de Oliveira Salgado - RM 561401
- Nicolas Lemos Ribeiro - RM 553273
- Murilo de Faria Benhossi - RM 562358

## Objetivo

Transformar dados publicos e dispersos em uma fila priorizada de possiveis alvos de observacao orbital.

A proposta mostra como um fluxo de RPA pode automatizar coleta, tratamento, analise e geracao de documentos sem depender de banco SQL, chaves privadas ou APIs de IA generativa.

## Como o professor pode avaliar

O caminho mais simples e abrir o notebook no Google Colab e executar as celulas em ordem.

Ao final da execucao, o projeto entrega:

- uma planilha com os eventos priorizados;
- um JSON com os dados brutos;
- um log de auditoria com a justificativa das prioridades;
- um relatorio HTML;
- um mapa HTML com os eventos e a posicao da ISS;
- um resumo em Markdown pronto para reaproveitamento.

Mesmo que alguma API publica esteja instavel no momento da apresentacao, o notebook continua funcionando com dados de exemplo para demonstrar o processo completo.

## Execucao rapida

1. Abra o Google Colab.
2. Importe o arquivo `notebooks/Orbital_RPA_Mission_Desk.ipynb`.
3. Execute as celulas em ordem, de cima para baixo.
4. Confira a mensagem final com a quantidade de eventos processados e a origem das fontes.
5. Baixe os arquivos gerados na pasta `outputs`.

## O que observar na saida final

Ao terminar, a celula principal informa:

- quantos eventos foram processados;
- se a EONET foi consultada `online`, por `cache` ou por `sample_offline`;
- se a posicao da ISS veio `online`, por `cache` ou por contingencia;
- quais arquivos foram gerados na pasta `outputs`.

Essa mensagem final ja serve como comprovacao resumida de que o fluxo rodou corretamente.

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
+-- notebooks/
|   +-- Orbital_RPA_Mission_Desk.ipynb
+-- outputs/
|   +-- .gitkeep
+-- .gitignore
+-- README.md
+-- requirements.txt
+-- GS_2026_AI_RPA_1Semestre_260525_113827.pdf
```

### Funcao de cada item

- `notebooks/Orbital_RPA_Mission_Desk.ipynb`: notebook principal da automacao.
- `outputs/`: pasta onde os artefatos da execucao sao gravados.
- `requirements.txt`: dependencias para eventual execucao local.
- `README.md`: guia de leitura e execucao do projeto.
- `GS_2026_AI_RPA_1Semestre_260525_113827.pdf`: enunciado ou material-base da atividade.

## Nota sobre contingencia

Como o projeto depende de fontes publicas em tempo quase real, pode acontecer de alguma API ficar indisponivel no momento da apresentacao.

Se isso ocorrer, o notebook nao para. Ele usa dados ficticios de exemplo para continuar a execucao e demonstrar o fluxo completo do robo.

Leitura da saida:

- `Fonte EONET: online` ou `cache`: dados reais da API ou resposta salva em cache.
- `Fonte EONET: sample_offline`: dados demonstrativos usados por contingencia.
- O mesmo raciocinio vale para outras fontes exibidas na saida final.

Essa abordagem foi escolhida para garantir resiliencia e permitir que o professor avalie o processo inteiro mesmo em caso de falha temporaria de servicos externos.

## Arquivos gerados

Ao executar o notebook, o robo gera:

- `raw_data.json`: dados brutos coletados.
- `orbital_events.xlsx`: planilha com eventos priorizados, posicao da ISS, imagens e resumo.
- `audit_log.json`: justificativas das classificacoes.
- `mission_report.html`: relatorio visual simples.
- `mission_map.html`: mapa com eventos e posicao atual da ISS.
- `ai_ready_brief.md`: documento pronto para ser colado em um chat de IA.

## Resumo do fluxo

1. O notebook coleta eventos abertos na NASA EONET.
2. Consulta a posicao atual da ISS.
3. Normaliza os dados em tabelas.
4. Calcula a distancia aproximada entre cada evento e a ISS.
5. Aplica regras simples de prioridade.
6. Busca imagens publicas relacionadas.
7. Exporta os resultados em formatos tecnicos e visuais.

## Criterios atendidos

### Dominio tecnico e integracao de conceitos

O projeto integra APIs, automacao de processo, analise de dados, documentos, imagens, planilhas e visualizacao.

### Arquitetura de fluxo

O notebook separa coleta, cache, normalizacao, calculo, regras de prioridade e exportacao dos artefatos.

### Inteligencia de dados

A classificacao usa regras auditaveis de score, considerando categoria do evento, distancia ate a ISS e quantidade de fontes associadas.

### Outputs tecnicos

O fluxo gera arquivos estruturados e reutilizaveis, incluindo Excel, JSON, HTML, mapa e Markdown AI-ready.
