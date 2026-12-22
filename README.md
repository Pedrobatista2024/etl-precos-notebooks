# ETL de preços de notebooks

Projeto em equipe de coleta e análise de preços de notebooks anunciados no Mercado Livre, com fluxo de ETL em Python e visualização dos resultados em dashboard.

## Objetivo

Coletar anúncios de notebooks, organizar os dados coletados e analisá-los para apoiar a leitura de preços, vendedores e avaliações.

## Como o projeto está organizado

- **Coleta:** web scraping com Scrapy (configuração em `scrapy.cfg` e código na pasta `coleta/`).
- **Tratamento e análise:** Python e Pandas, com os materiais de análise na pasta `análises/`.
- **Armazenamento:** MySQL, conforme a estrutura do projeto.
- **Visualização:** dashboard em Power BI a partir dos dados tratados.

## Tecnologias

- Python
- Scrapy
- Pandas
- MySQL
- Power BI

## Estrutura do repositório

- `coleta/`: código de coleta dos anúncios.
- `análises/`: materiais de tratamento e análise dos dados.
- `scrapy.cfg`: configuração do projeto Scrapy.

## Minha contribuição

Projeto desenvolvido em equipe e um dos meus primeiros projetos de dados. Participei de ponta a ponta: elaboração do web scraping para extrair dados de notebooks do Mercado Livre, tratamento dos dados, armazenamento em MySQL e análise em Python e Power BI.

## Limitações

- O repositório não traz um arquivo de dependências (como `requirements.txt`) nem instruções completas de instalação, então a execução completa exige reconstruir o ambiente a partir das tecnologias listadas.
- A coleta depende da estrutura das páginas do Mercado Livre no momento da execução, que pode mudar ao longo do tempo.
- Os dados coletados refletem os anúncios disponíveis no momento da coleta.
