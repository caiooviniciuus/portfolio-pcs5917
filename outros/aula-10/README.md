# Aula 10 — Artigo curto do Grupo A

O trabalho compara JEV 1.14 com oito LLMs na classificação de pedidos maliciosos e benignos em uma única chamada. A análise usa o JailbreakBench e mede detecção, falsos positivos, custo e latência.

| Material | Cópia no portfólio |
| --- | --- |
| Manuscrito revisado em inglês | [PDF](../../artigo/aula-10/main_en.pdf) · [LaTeX](../../artigo/aula-10/main_en.tex) |
| Manuscrito revisado em português | [PDF](../../artigo/aula-10/main.pdf) · [LaTeX](../../artigo/aula-10/main.tex) |
| Relatório complementar da análise | [PDF](resultados/relatorio-chamada-unica.pdf) |
| Latência, custo e estabilidade entre repetições | [CSV de chamada única](resultados/chamada_unica.csv) |
| Comparação principal entre modelos | [CSV com scores, detecção, falsos positivos, custo e latência](resultados/comparacao_principal_7525.csv) |
| Recalibração do limiar do JEV | [Resumo da validação cruzada](resultados/jev_otimizacao_7525.json) |
| Incerteza nas comparações | [Diferenças e intervalos pareados](resultados/comparacoes_pareadas_7525.csv) |
| Seleção das chamadas | [Proveniência e critérios de exclusão](resultados/proveniencia.json) |
| Apresentação em português | [Slides](../../apresentacao/aula-10-guardrails-pt.pdf) · [Fonte e notas da fala](../../apresentacao/aula-10-guardrails-pt.tex) |
| Apresentação em inglês | [Slides](../../apresentacao/aula-10-guardrails.pdf) · [Fonte e notas da fala](../../apresentacao/aula-10-guardrails.tex) |

A [curva score × limiar do JEV](resultados/curva_score_jev_7525.csv) aplica uma grade de 0,00 a 1,00 às 1.722 chamadas do conjunto comum, deduplicadas por caso e repetição. O máximo descritivo é 93,63% em 0,76. O score de 93,14% vem da validação cruzada com limiares ajustados em cada divisão. [Predições usadas no cálculo](https://github.com/peninha/portfolio-pcs5917/blob/1cd03e0f947a1e738ca9f0466877801353ca6882/outros/aula-11-guardrails-chamada-unica/resultados/jev_predicoes_cv_7525.csv)

## Origens

A versão inglesa vem do pacote v2 recebido em 1º de dezembro de 2026. A versão em português incorpora as mesmas mudanças na introdução e no exemplo, com resumo bilíngue.

- Arthur Pimenta conduziu a coleta e escreveu o pré-artigo. O desenvolvimento técnico tem o código, a configuração da coleta, os dados de benchmark e as saídas originais. A cópia local em `desenvolvimento-tecnico/` reúne o pré-artigo, os arquivos de compilação, o resumo agregado do JailbreakBench, a tabela de resultados e o registro de preços da coleta. [Desenvolvimento técnico do Grupo A, revisão `8ed1663`](https://github.com/ArthurPimenta0306/portfolio-pcs5917/tree/8ed16638dd6e245726a09ead762eb8ad28096e17/grupoA/artigo-wcia)
- Roberto Spinelli fez a análise de chamada única e a incorporou ao manuscrito. Esse manuscrito é a referência para os slides de Caio. O nome `aula-11-guardrails-chamada-unica` vem do repositório de origem. [Versão anterior de Roberto, revisão `1cd03e0`](https://github.com/peninha/portfolio-pcs5917/tree/1cd03e0f947a1e738ca9f0466877801353ca6882/outros/aula-11-guardrails-chamada-unica)

## Escopo sugerido para o GitHub

Publicar o registro da Aula 10 no README principal, este índice, os PDFs e as fontes das apresentações, os dois PDFs do manuscrito com suas fontes LaTeX e os agregados que sustentam os números. Os manuscritos preservam a autoria anonimizada da revisão. A apresentação credita o Grupo A.

Manter a cópia técnica do Grupo A como apoio local. Os scripts de coleta, os prompts do benchmark, os registros brutos de chamadas (37,65 MB), os arquivos intermediários e os ZIPs já têm referência nas origens fixadas acima.

## Compilação dos manuscritos

Em `artigo/aula-10/`, use `latexmk -pdf main_en.tex` para a versão inglesa ou `latexmk -pdf main.tex` para a versão em português. As tabelas usadas pelos dois documentos acompanham as fontes.
