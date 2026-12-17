<p align="center"><b>Português</b> · <a href="README.en.md">English</a></p>

# Auditoria do vale-alimentação

<img src="https://img.shields.io/badge/tipo-estudo_de_caso-a371f7?style=flat-square&labelColor=0d1117" alt="tipo: estudo de caso">

> [!NOTE]
> Este repositório é um estudo de caso. O código pertence à organização onde foi desenvolvido; aqui estão escopo, arquitetura e aprendizados, com dados fictícios.

## O problema

O pedido mensal de vale-alimentação é gerado pelo sistema de folha e vai direto para a compra. Faltava uma conferência independente (double check) para pegar erros de cadastro, férias, afastamentos e faltas antes de o dinheiro sair.

## A solução

- Define a competência: mês da compra, mês de uso e mês de referência das faltas
- Aplica as regras do DP, respondidas uma vez numa tela de pendências de regra
- Carrega as extrações CSV do sistema de folha: colaboradores, afastamentos e férias, faltas e atestados, tarifas e o pedido gerado
- Importa os parâmetros de dias-base por escala a partir de planilha ou CSV
- Recalcula os dias de cada colaborador e compara com o pedido e com a compra do mês anterior
- Lista as divergências e quem ficou sem benefício gerado, para o DP corrigir no sistema

## Como funciona

```mermaid
flowchart LR
  A[Extrações CSV do sistema de folha] --> B[Ferramenta local no navegador]
  P[Regras + parâmetros do DP] --> B
  B --> C[Recálculo dos dias]
  C --> D[Divergências]
  M[Compra do mês anterior] --> D
  D --> E{{DP corrige no sistema}}
```

## Resultados

- Conferência independente antes da compra, em vez de confiar só no pedido gerado
- Colaboradores sem benefício identificados antes do crédito
- Rotina mensal repetível, guiada passo a passo

## Privacidade e LGPD

Funciona 100% offline: um arquivo HTML aberto no navegador, sem internet e sem acesso ao sistema de folha. Os dados pessoais das extrações ficam só no computador do DP, e nada é enviado para fora. É LGPD desde o design: o dado não sai porque a ferramenta não tem para onde mandar.

## Telas (dados fictícios)

<img src="docs/01-divergencias.png" width="100%" alt="Painel de conferência com as divergências">

<sub>Painel de conferência com as divergências</sub>

<img src="docs/02-parametros.png" width="100%" alt="Parâmetros, extrações carregadas e regras aplicadas">

<sub>Parâmetros, extrações carregadas e regras aplicadas</sub>

## Stack

`HTML` · `JavaScript` · `CSV` · `Offline`
