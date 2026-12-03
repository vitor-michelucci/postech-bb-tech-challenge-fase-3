# Evidências e entregáveis

## Índice de evidências
- evidencias/01_s3/: criação do bucket, prefixos, dataset, bloqueio público e criptografia.
- evidencias/02_athena/: configuração, banco/tabela, estrutura, integração S3 e histórico.
- evidencias/03_validacao/: captura da auditoria Athena × DuckDB.

As 11 imagens foram localizadas no GitHub.

## Entregáveis
- Scripts SQL: [sql/](../sql/).
- Resultados agregados: [results/tables/](../results/tables/).
- Registros de auditoria: [results/audit/](../results/audit/).
- Apresentação executiva Medallion: [PowerPoint](apresentacao/Tech_Challenge_Fase3_Medallion.pptx) | [PDF](apresentacao/Tech_Challenge_Fase3_Medallion.pdf).
- Versão anterior: [PowerPoint](apresentacao/Tech_Challenge_Fase3_Executiva.pptx) | [PDF](apresentacao/Tech_Challenge_Fase3_Executiva.pdf).
- Vídeo demonstrativo de até cinco minutos: pendente para conclusão pelo grupo.

Não publicar credenciais, identificadores desnecessários ou registros individuais.

## Extensão Medallion — dezembro de 2026
- [Notebook AWS Glue revisado](../notebooks/03_analise_churn_aws_glue.ipynb).
- [Guia de reprodução e validação](../aws/GUIA_GLUE_MEDALLION.md).
- Execução reportada: Bronze, Silver e Gold, 19 tabelas, 16 consultas reconciliadas e quatro testes validados; sessões encerradas.
- Evidências originais preservadas. Por decisão do grupo, não foram solicitadas novas capturas para esta extensão.
- A apresentação Medallion está publicada nos dois formatos acima; vídeo ainda pendente.

## Encerramento técnico
- [Auditoria final de integridade (20 arquivos)](AUDITORIA_FINAL.md).
- [Ambientes e versões registrados](AMBIENTES_EXECUCAO.md).
- Desenvolvimento técnico concluído; vídeo obrigatório reservado ao grupo. Sem nova execução AWS.
