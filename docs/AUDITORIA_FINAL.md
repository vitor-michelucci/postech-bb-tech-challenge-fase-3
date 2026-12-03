# Auditoria final de integridade — 03/12/2026

Escopo: 16 exportações Athena (52 linhas), dois relatórios de auditoria e duas apresentações Medallion. Os hashes Git blob SHA-1 foram recalculados sobre os bytes locais dos ZIPs originais e das apresentações e comparados aos identificadores dos arquivos recuperados do GitHub na auditoria final. Método: SHA-1 do cabeçalho `blob <tamanho em bytes>` seguido de byte NUL e conteúdo original. Resultado: 20/20 coincidentes. Os 16 CSVs também coincidem textualmente com as referências incorporadas no notebook Glue.

| Arquivo | Git blob SHA-1 (local e remoto) |
|---|---|
| `results/tables/athena_q01.csv` | `9a9109939d2e849e9dfe374cbdbf5340ac36bd80` |
| `results/tables/athena_q02.csv` | `4e85582f77a8e5076910bcf576ef9dc6011fa641` |
| `results/tables/athena_q03.csv` | `f5a9b752e1b48663ce0bfa37eab6853b17373d2b` |
| `results/tables/athena_q04.csv` | `112af952b302ec3fb0489059e4173d9f005b2c9e` |
| `results/tables/athena_q04_contingencia.csv` | `cb03d4db2198629e355294c5af5e416968d5b40e` |
| `results/tables/athena_q05.csv` | `d7463889ea5a6ead16dcb38e5a6657b21b37f4a5` |
| `results/tables/athena_q05_complementar.csv` | `fb8c676711b04e8a6d8e99842ad2122b0ddd4cf2` |
| `results/tables/athena_q06a.csv` | `bc435de1a7642cd819663a954db118a785ed4037` |
| `results/tables/athena_q06b.csv` | `1619b13ade955b17cef676cb7dd68bc426162b46` |
| `results/tables/athena_q06c.csv` | `492039ec33a97166e11f8aa87ac26d6d673a93e6` |
| `results/tables/athena_q07.csv` | `60516b6403cb94f054e84678b77daf690ccf7aee` |
| `results/tables/athena_q08.csv` | `1d8954959c3f965ebf571642f24e60743e48a04d` |
| `results/tables/athena_q08_complementar.csv` | `4e5e0924a08f35ea05d8d1557619aeb15a7ea6e7` |
| `results/tables/athena_q09a.csv` | `5c2ce6b8a5460f738472417aa57e80e0bf49bb76` |
| `results/tables/athena_q09b.csv` | `4d2d7a581c2d3683e02881ccf5e85bb9631467de` |
| `results/tables/athena_q10.csv` | `9869b45c53cba38500cfac2ad21f1ad02b0ec8aa` |
| `results/audit/auditoria_athena_duckdb.csv` | `f9e9dfd9f11fdb736c023693c42b6ced1d6f478e` |
| `results/audit/divergencias_athena_duckdb.csv` | `f6d38f8043e4df8a3ef79f28f7c65b5042219425` |
| `docs/apresentacao/Tech_Challenge_Fase3_Medallion.pptx` | `854e1109e01bd305cf0f85b56b31827067a606ee` |
| `docs/apresentacao/Tech_Challenge_Fase3_Medallion.pdf` | `a2784bca7247fdba977208b77f04ce61aea4a808` |

## Limites e encerramento
A igualdade de bytes não substitui validação de execução. A execução original Glue reportou 16 consultas reconciliadas, quatro testes aprovados e 19 tabelas catalogadas. O notebook revisado foi validado estaticamente, sem nova execução integral. A versão executada deve ser preservada localmente pelo grupo; não foi publicada nesta etapa. As evidências históricas não foram reavaliadas individualmente. Não houve nova execução AWS. Conferência específica do orçamento e vídeo de até cinco minutos permanecem pendentes; o vídeo é obrigatório para a entrega acadêmica completa. Desenvolvimento técnico encerrado, sem afirmar entrega na plataforma FIAP.
