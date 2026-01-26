# Projeto-data-bricks_lucro

Objetivo
Construir pipelines de dados modernos para um Lakehouse, aplicando boas práticas de engenharia de dados com scripts Python para ingestão de APIs e (opcionalmente) Fivetran para ingestão de bancos de dados, usando Databricks Free Edition integrado ao GitHub para versionamento e governança.


Automatizar e visualizar seus pipelines no Databricks.


Ingestão e Lakehouse (Raw→Bronze)
Ingerir dados de 2 APIs (Bitcoin e commodities) com scripts Python.
Agendar execuções recorrentes (cron/Jobs) a cada 10 minutos.
Persistir dados na camada raw e promover para bronze com DLT.


KPIs e Modelagem
Definir KPIs e métricas de negócio a partir da bronze.
Criar camadas Silver (refino e padronização) e Gold (curadoria e consumo).
Implementar transformações SQL/PySpark, qualidade de dados e partições.
Gerar tabelas agregadas para visualização e consumo analítico.

Agente de Inteligência Artificial
Construir um agente de IA que consome dados da Gold.
Expor consultas/insights com linguagem natural (LLM) e prompts guiados.
Integrar o agente ao pipeline (monitoramento básico e tracing).