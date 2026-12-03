# POSTECH – BB | Tech Challenge – Fase 3

## Objetivo
Analisar churn bancário com SQL e Python e reproduzir as análises na AWS. Projeto acadêmico, sem dados internos do Banco do Brasil.

## Arquitetura original — referência de validação
- CSV → Pandas → DuckDB → SQL/Python no Colab.
- CSV → Amazon S3 → AWS Glue Data Catalog → Amazon Athena → resultados agregados.
- Resultados Athena × DuckDB → reconciliação das 16 consultas.

## Indicadores
| Indicador | Valor |
|---|---:|
| Clientes | 10.000 |
| Churn | 2.037 |
| Retidos | 7.963 |
| Taxa de churn | 20,37% |
| Consultas reconciliadas (execução reportada) | 16/16 |

## Reprodução do fluxo original
1. Abra o [notebook de análise](https://colab.research.google.com/github/vitor-michelucci/postech-bb-tech-challenge-fase-3/blob/main/notebooks/01_analise_churn_colab.ipynb) e carregue o CSV original.
2. Siga o [roteiro AWS](aws/README.md) e execute os [scripts SQL](sql/).
3. Exporte os resultados originais do Athena e execute o [notebook de auditoria](https://colab.research.google.com/github/vitor-michelucci/postech-bb-tech-challenge-fase-3/blob/main/notebooks/02_auditoria_athena_duckdb.ipynb) com o CSV e o ZIP de resultados.
4. Confira os relatórios gerados. A execução reportada apresentou 100% de equivalência.

## Entregáveis acadêmicos
- [Apresentação executiva Medallion (PDF)](docs/apresentacao/Tech_Challenge_Fase3_Medallion.pdf)
- [Apresentação Medallion editável (PPTX)](docs/apresentacao/Tech_Challenge_Fase3_Medallion.pptx)
- Versão anterior: [PDF](docs/apresentacao/Tech_Challenge_Fase3_Executiva.pdf) | [PPTX](docs/apresentacao/Tech_Challenge_Fase3_Executiva.pptx).
- Vídeo demonstrativo: pendente para conclusão pelo grupo.

## Navegação
- [Guia passo a passo AWS — da criação da conta aos resultados](aws/GUIA_PASSO_A_PASSO.md)
- [Resultados e interpretações](results/README.md)
- [Tabelas agregadas](results/tables/)
- [Registros de auditoria](results/audit/)
- [Documentação e evidências](docs/README.md)
- [Implementação AWS](aws/README.md)

## Limitações
Análise exploratória bivariada, sem inferência causal. Período e moeda não informados; segmentos pequenos e testes sem ajuste por multiplicidade. Não usar associações como regras automáticas de decisão.

## Publicação
O repositório é público. Não inclui o CSV individual. A auditoria final confirmou identidade por hash Git blob dos 16 CSVs Athena, dois relatórios de auditoria e duas apresentações Medallion (20/20). Consulte o [registro de integridade](docs/AUDITORIA_FINAL.md). As 11 imagens de evidências foram localizadas no repositório.

## Evolução do projeto — Medallion (03/12/2026)
A implementação principal passou a utilizar AWS Glue 5.0 / PySpark e S3 em três camadas, preservando o fluxo original como referência independente.

```mermaid
flowchart LR
 A[CSV original] --> B[Bronze CSV]
 B -->|Glue PySpark| C[Silver Parquet]
 C -->|Spark SQL e Python| D[Gold Parquet]
 C --> E[Glue Data Catalog]
 D --> E
 E --> F[Athena]
 G[Referências Athena e DuckDB] -->|Reconciliação| D
```

- [Notebook AWS Glue revisado](notebooks/03_analise_churn_aws_glue.ipynb)
- [Guia de reprodução Medallion](aws/GUIA_GLUE_MEDALLION.md)
- Bronze: CSV original com SHA-256 verificado; Silver: 10.000 clientes tipados; Gold: 16 análises e dois relatórios.
- Validação reportada: 16/16 consultas, 52 linhas, quatro testes estatísticos, 19 tabelas catalogadas e cinco verificações Athena aprovadas.
- Banco separado: bank_churn_medallion_db. O banco original bank_churn_db permanece preservado.
- Notebook revisado após execução, sem nova execução integral. Apresentação Medallion publicada em PDF e PPTX; versão anterior preservada; vídeo pendente.

## Encerramento técnico
Desenvolvimento técnico concluído em 03/12/2026. [Auditoria final](docs/AUDITORIA_FINAL.md) | [Ambientes de execução registrados](docs/AMBIENTES_EXECUCAO.md). Vídeo obrigatório reservado ao grupo; conferência específica do orçamento pendente. Não houve nova execução AWS nem submissão à FIAP nesta etapa.
