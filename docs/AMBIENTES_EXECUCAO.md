# Ambientes de execução registrados

Versões extraídas das saídas dos notebooks executados fornecidos pelo grupo, não de uma nova instalação.

| Componente | Colab (análise original) | AWS Glue (03/12/2026) |
|---|---|---|
| Python | 3.13.18 | 3.11.18 |
| pandas | 2.2.3 | 2.2.2 |
| NumPy | 2.4.6 | 1.26.4 |
| DuckDB | 1.3.2 | Não utilizado |
| Spark | Não utilizado | 3.5.4-amzn-0 |
| Matplotlib | 3.10.0 | 3.9.0 |
| Seaborn | 0.13.2 | 0.13.2 |
| SciPy | 1.16.3 | Não utilizado (NumPy/math) |
| Glue | Não aplicável | 5.0 |

IPython: versão não registrada no Colab; fallback de display no Glue. Athena: versão do motor não registrada. O requirements.txt permanece como lista de dependências diretas do fluxo local, não como lockfile. Não instalar as versões Colab sobre o runtime gerenciado Glue. As versões acima documentam a execução observada, não certificam uma instalação nova. O notebook Glue revisado não foi reexecutado integralmente.

Consulte o [guia Glue](../aws/GUIA_GLUE_MEDALLION.md) para configuração de bucket, região e sessão. Preserve a versão executada localmente; a versão revisada é a publicada para reprodução.
