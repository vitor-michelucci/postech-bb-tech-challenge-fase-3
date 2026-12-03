# Implementação AWS

**[Guia completo passo a passo — da criação da conta aos resultados](GUIA_PASSO_A_PASSO.md)**

## Ambiente implementado
- Região: us-east-2 (Ohio).
- Amazon S3: bucket privado, bloqueio de acesso público, criptografia SSE-S3.
- Prefixos: data/ (CSV) e athena-results/ (resultados).
- Athena: workgroup primary, catálogo AwsDataCatalog.
- Banco: bank_churn_db; tabela externa: customers.
- Orçamento configurado: US$ 1 (alerta, não limite rígido).

## Reprodução
1. Configure conta, MFA, permissões mínimas e orçamento.
2. Crie bucket privado e os dois prefixos.
3. Envie o CSV original para data/.
4. Configure a localização de resultados do Athena em athena-results/.
5. Execute os scripts 01 e 02 em [sql/](../sql/), adaptando o nome do bucket e a localização ao ambiente.
6. Execute as instruções de validação do script 05 e as consultas dos scripts 03 e 04 separadamente.
7. Exporte os 16 resultados e execute o notebook de reconciliação.

## Validação reportada
10.000 registros e clientes distintos, 2.037 churn, 7.963 retidos, 20,37% de churn. Sem nulos, IDs duplicados ou valores binários inválidos. As 16 consultas apresentaram equivalência com DuckDB na execução reportada.

## Encerramento
Revise custos e remova recursos desnecessários após a entrega. Não publique credenciais ou dados individuais. Consulte o [índice de evidências](../docs/README.md).

## Extensão principal: AWS Glue / Medallion
Consulte o [guia detalhado](GUIA_GLUE_MEDALLION.md) e o [notebook revisado](../notebooks/03_analise_churn_aws_glue.ipynb).

| Camada | Localização relativa S3 | Formato |
|---|---|---|
| Bronze | bronze/customers/ | CSV |
| Silver | silver/customers/ | Parquet |
| Gold | gold/churn/ | Parquet |

Glue 5.0, dois workers G.1X, idle timeout 10 minutos, Ohio. Role de referência AWSGlueServiceRole-BankChurn. Catálogo separado bank_churn_medallion_db: uma tabela Silver, 16 analíticas Gold e dois relatórios. Sem crawler. Os prefixos data/ e athena-results/ e o banco original permanecem intactos.

Em 03/12/2026, a validação reportada no Athena confirmou as 19 tabelas, os indicadores Silver e Gold, a auditoria e os testes estatísticos. Sessões encerradas; custo estimado Glue US$ 0,99 antes de créditos, sujeito a faturamento posterior. O notebook revisado não foi reexecutado integralmente. Conferência específica final do orçamento pendente.

## Registro final
[Versões dos ambientes](../docs/AMBIENTES_EXECUCAO.md) e [auditoria de integridade](../docs/AUDITORIA_FINAL.md). Encerramento documental sem nova execução ou alteração da infraestrutura. Preserve os recursos até a entrega e confira o orçamento específico.
