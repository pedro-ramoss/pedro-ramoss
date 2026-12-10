<div align="center">

<img width="100%" alt="Pedro Henrique — Engenharia de Dados" src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1220,55:164E7A,100:0891B2&height=250&section=header&text=PEDRO%20HENRIQUE&fontSize=48&fontColor=FFFFFF&animation=fadeIn&fontAlignY=37&desc=DATA%20ENGINEERING%20%7C%20PYTHON%20%7C%20SQL&descAlignY=58&descSize=19&descColor=CDECF5" />

<a href="https://github.com/pedro-ramoss">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3300&pause=1100&color=22D3EE&center=true&vCenter=true&width=700&lines=Ol%C3%A1%2C+eu+sou+o+Pedro!;Engenharia+de+Dados+com+Python+e+SQL;Pipelines+batch+e+streaming+%7C+AWS" alt="Apresentação animada" />
</a>

</div>

### Sobre mim

Formado em Análise e Desenvolvimento de Sistemas (ADS) pela Faculdade Impacta e em transição para Engenharia de Dados. Desde 2023 trabalho conferindo, validando e corrigindo dados fiscais e financeiros. Nos meus projetos, construo pipelines batch e streaming com Python, SQL, dbt, Airflow, Kafka, PySpark e AWS, sempre com testes automatizados.

### Projetos em destaque

**[NASA Space Weather Data Lake](https://github.com/pedro-ramoss/nasa-space-weather-data-lake)**

Coleta eventos de clima espacial da API DONKI da NASA (erupções solares, ejeções de massa coronal e tempestades geomagnéticas) e monta um Data Lake na AWS com camadas Bronze, Silver e Gold. Uma Lambda agendada pelo EventBridge busca os dados novos todo dia e grava no S3, com checkpoint por fonte para retomar de onde parou sem duplicar. O PySpark gera as camadas em Parquet e o Athena consulta tudo pelo Glue Catalog. As permissões são separadas no IAM, com a role da Lambda restrita ao próprio bucket, e os testes rodam com pytest no GitHub Actions.

`Python` `PySpark` `pytest` `AWS S3` `AWS Lambda` `EventBridge` `Glue` `Athena` `IAM` `GitHub Actions`

**[Radar Voos BR](https://github.com/pedro-ramoss/radar-voos-br)**

Lakehouse com todos os voos regulares do Brasil a partir dos dados abertos da ANAC (VRA), para responder perguntas como qual companhia é mais pontual ou qual horário evitar. O pipeline baixa os CSVs mensais, detecta pelo cabeçalho os quatro layouts que a ANAC usou ao longo dos anos e grava em Delta Lake nas camadas Bronze, Silver e Gold. Na Silver, um MERGE por id do voo deixa o reprocessamento idempotente, e registros inválidos vão para uma quarentena com o motivo da rejeição. O Airflow agenda a carga mensal e espera a ANAC publicar o mês; checagens de qualidade entre as camadas bloqueiam a Gold se a conta não fechar, e os testes rodam com pytest no GitHub Actions usando amostras reais.

`Python` `PySpark` `Delta Lake` `Airflow` `Docker Compose` `pytest` `GitHub Actions`

**[E-commerce Analytics Pipeline](https://github.com/pedro-ramoss/ecommerce-analytics-pipeline)**

Usa os dados públicos da Olist para responder perguntas de negócio num painel do Metabase: faturamento, ticket médio, vendas por região, categorias mais vendidas e entregas em atraso. A ingestão detecta mudanças nos arquivos por assinatura SHA-256 e recarrega só o que mudou; o dbt monta as camadas Bronze, Silver e Gold no PostgreSQL sem duplicar vendas entre itens e pagamentos. Orquestrado com Airflow e validado no GitHub Actions com dados sintéticos.

`Python` `PostgreSQL` `dbt` `Airflow` `Docker Compose` `Metabase` `GitHub Actions`

**[Twitch Streaming Pipeline](https://github.com/pedro-ramoss/twitch-streaming)**

Coleta as lives da Twitch pela API Helix e envia cada uma como evento para o Kafka. O PySpark Structured Streaming valida os registros, separa os inválidos numa quarentena e grava os válidos no PostgreSQL; o checkpoint do Spark e o ON CONFLICT no banco garantem que reprocessar não gere duplicados. Prometheus, Alertmanager e Grafana cuidam de métricas, alertas e dashboards, e os testes rodam no GitHub Actions a cada push.

`Python` `Kafka` `PySpark` `PostgreSQL` `Prometheus` `Grafana` `Docker Compose` `GitHub Actions`

### Tecnologias

<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white" alt="SQL" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white" alt="dbt" /> <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white" alt="Airflow" /> <img src="https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white" alt="Kafka" /> <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white" alt="PySpark" /> <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white" alt="AWS" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker" /> <img src="https://img.shields.io/badge/Metabase-509EE3?style=flat&logo=metabase&logoColor=white" alt="Metabase" /> <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white" alt="pytest" /> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions" /> <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git" />
