# Guia de reprodução — AWS Glue e arquitetura Medallion

Complemento ao [guia original AWS](GUIA_PASSO_A_PASSO.md). Execução de referência: 03/12/2026. O [notebook revisado](../notebooks/03_analise_churn_aws_glue.ipynb) foi publicado após revisão estática, sem nova execução integral.

## 1. Pré-requisitos
Conclua a criação da conta, MFA, orçamento, bucket privado SSE-S3 e configuração Athena conforme o guia original. Use a região Ohio (us-east-2) ou adapte todos os parâmetros à região escolhida. Cada integrante deve usar seu próprio bucket globalmente único e identidade autorizada. Não compartilhe credenciais nem publique o CSV individual.

## 2. Preparar S3
```text
<SEU_BUCKET>/
  data/Bank Customer Churn Prediction.csv
  athena-results/
  bronze/customers/Bank Customer Churn Prediction.csv
  silver/customers/
  gold/churn/
  glue-temp/
  glue-scripts/
```
Crie os prefixos no S3 e copie o CSV original de data/ para bronze/customers/ sem alterar o conteúdo. SHA-256 esperado: `90f6625c31bdfcb0cde3b94c4f3004e43795e382921d0a5be67c4bd490b38818`. Silver e Gold são produzidas pelo notebook. As escritas sobrescrevem os prefixos do projeto; use ambiente isolado.

## 3. Configurar IAM
Em IAM > Roles > Create role, escolha AWS service > Glue. Na execução de referência foi usada a role AWSGlueServiceRole-BankChurn com a política gerenciada AWSGlueServiceRole e permissões adicionais específicas do projeto. Confirme a relação de confiança com glue.amazonaws.com (sts:AssumeRole).
Autorize leitura do CSV nos dois prefixos, listagem do bucket, leitura/escrita/exclusão de objetos nos prefixos de saída e temporários necessários, e criação/leitura/atualização do banco e tabelas Medallion no Glue Data Catalog. Restrinja recursos ao bucket, catálogo e tabelas autorizados; não conceda acesso público ou AdministratorAccess como atalho.
A identidade que inicia a sessão deve ter as permissões Glue necessárias e iam:PassRole para a role específica, preferencialmente com condição iam:PassedToService = glue.amazonaws.com. Na execução houve AccessDenied de PassRole, corrigido antes da retomada. Verifique o principal indicado no erro; não conceda PassRole indiscriminadamente. As políticas efetivas dependem da conta e não são reproduzidas aqui como políticas auditadas.

## 4. Importar notebook
Baixe o arquivo ipynb pelo GitHub. Abra Glue Studio > Visual ETL/Notebooks > Notebook > Upload Notebook, selecione o arquivo e a role autorizada. Nome de referência: bank-churn-medallion-etl. Execute como notebook interativo, não como job agendado.
Configuração inicial, antes de iniciar Spark:
```python
%glue_version 5.0
%worker_type G.1X
%number_of_workers 2
%idle_timeout 10
%region us-east-2
```
Na célula de inicialização, altere BUCKET e REGION conforme seu ambiente; mantenha FILE e os prefixos consistentes. O banco Medallion é bank_churn_medallion_db. Não use um banco compartilhado com localizações incompatíveis.

## 5. Executar e validar por blocos
1. Inicialização: Spark 3.5.4-amzn-0 na execução de referência.
2. Bronze: comparar bytes e SHA-256, validar cabeçalho e esquema.
3. Silver: tipagem, 10.000 registros e IDs distintos, zero nulos, duplicidades e binários inválidos; gravar Parquet.
4. Análises: executar as 16 consultas Spark SQL e gráficos na ordem; não reinicializar o dicionário results no meio do processamento.
5. Testes: qui-quadrado gênero e score, ponto-bisserial score, Welch salário. Implementações NumPy/math sem SciPy.
6. Auditoria: comparar as 16 consultas com referências agregadas incorporadas ao notebook, por chaves, colunas e valores; 52 linhas, contagens exatas e tolerância absoluta de 0,01 para medidas arredondadas.
7. Gold: gravar 16 tabelas analíticas e dois relatórios em Parquet; conferir leitura de retorno das tabelas analíticas.
8. Catálogo: registrar silver_customers, gold_q01 a gold_q10 (incluindo sufixos complementares), gold_auditoria e gold_testes_estatisticos. Total: 19 tabelas. Sem crawler.
9. Salvar e baixar o notebook. Executar %stop_session como última célula. Confirmar ausência de sessões ativas em Interactive Sessions.

## 6. Validar no Athena
Abra Query editor na região correta, workgroup primary, AwsDataCatalog e banco bank_churn_medallion_db. Execute cada consulta separadamente (não no notebook Python):
```sql
SHOW TABLES IN bank_churn_medallion_db;
```
```sql
SELECT COUNT(*) AS total_registros, COUNT(DISTINCT customer_id) AS total_clientes,
       SUM(churn) AS clientes_churn,
       SUM(CASE WHEN churn=0 THEN 1 ELSE 0 END) AS clientes_retidos,
       ROUND(100.0*AVG(churn),2) AS taxa_churn_pct
FROM bank_churn_medallion_db.silver_customers;
```
```sql
SELECT * FROM bank_churn_medallion_db.gold_q02;
```
```sql
SELECT * FROM bank_churn_medallion_db.gold_auditoria ORDER BY consulta;
```
```sql
SELECT * FROM bank_churn_medallion_db.gold_testes_estatisticos ORDER BY teste;
```
Esperado: 19 tabelas, 10.000 clientes, 2.037 churn, 7.963 retidos, 20,37%; 16 registros de auditoria OK somando 52 linhas e quatro testes com validado=true. O Athena não precisa de sessão Spark ativa.

## 7. Solução de problemas
| Sintoma | Ação |
|---|---|
| Role ausente | Conferir confiança Glue e permissões da identidade. |
| iam:PassRole negado | Conferir principal e autorização restrita à role. |
| IPython ausente | Preservar fallback display do notebook. |
| SciPy ausente | Usar implementações alternativas já incorporadas. |
| Gráfico não aparece | Usar kernel Glue PySpark e %matplot plt conforme notebook; não executar %matplotlib inline no kernel local. |
| Sessão expirada | Reiniciar e executar sequencialmente desde a inicialização; não presumir que variáveis persistiram. |
| Erro ao salvar job | Baixar notebook antes de fechar a página; tentar salvar novamente após verificar conflito S3. |
| SyntaxError em SHOW TABLES | Executar SQL no Athena; encerrar eventual sessão Glue iniciada inadvertidamente. |

## 8. Custos e encerramento
Na execução de referência, duas sessões encerradas (Stopped e Timeout), consumo estimado 2,256 DPU-h e US$ 0,99 antes de créditos, usando tarifa de referência de US$ 0,44/DPU-h. Cost Explorer exibiu US$ 0,00 e painel Free Plan US$ 120 em créditos; faturamento pode atrasar. Não são garantias para outras contas. Conferência final do orçamento específico ficou pendente. Não migrar para plano pago sem necessidade. Preserve S3 e catálogo até entrega; armazenamento pode continuar consumindo créditos. Após entrega, remova apenas recursos próprios autorizados.

## 9. Checklist
- [ ] Conta, orçamento, região e IAM conferidos.
- [ ] Bronze idêntica ao original.
- [ ] Silver validada.
- [ ] 16 consultas e quatro testes aprovados.
- [ ] Gold gravada e 19 tabelas catalogadas.
- [ ] Cinco verificações Athena aprovadas.
- [ ] Notebook salvo e sessão encerrada.
- [ ] Custos conferidos.

Não são exigidas novas capturas para esta extensão conforme decisão do grupo; preserve evidências anteriores. Apresentação Medallion publicada: [PDF](../docs/apresentacao/Tech_Challenge_Fase3_Medallion.pdf) | [PPTX](../docs/apresentacao/Tech_Challenge_Fase3_Medallion.pptx). Vídeo permanece pendente.
