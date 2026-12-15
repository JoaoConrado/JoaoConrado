# João Lucas Conrado

Consultor SAP e engenheiro de software em Serra (ES). Trabalho com ABAP RAP, OData e SAP
Cloud Integration, principalmente com integração entre o SAP e outros sistemas seguindo o
modelo Clean Core. Fora do SAP, desenvolvo backend em Python e .NET e soluções com LLMs.

Sou formado em Engenharia da Computação pela UCL (2026) e tenho a certificação
SAP Certified Associate - Backend Developer, SAP Cloud Application Programming Model (06/2024),
[verificável no Credly](https://www.credly.com/badges/7a88f992-5146-4f98-b241-50526a2e0fed/public_url).

Tenho um artigo aceito no ISCAIE 2025 comparando o desempenho preditivo de lógica fuzzy e de
redes neurais artificiais.

## Onde trabalhei

**Coinov** · Consultor SAP / Desenvolvedor ABAP · jul/2023 até hoje

Aplicações ABAP RAP em S/4HANA e HANA dentro do Clean Core, serviços OData (SEGW e RAP) e
integrações pelo SAP CPI. Também mantenho e evoluo ABAP clássico em sintaxe 7.4+, desenho
integrações orientadas a eventos entre o SAP e sistemas externos, com CQRS e cache quando o
volume pede, e versiono tudo com abapGit.

**HAI** (iniciativa da Coinov para demandas fora do ABAP) · Desenvolvedor Python e IA ·
jul/2025 a jan/2026

Bots analíticos com IA integrados ao WhatsApp, rodando no GCP. Uma plataforma e um bot de
Telegram para leilões, com consultas automáticas ao SERPRO e ao SENATRAN, ingestão de dados no
GCP e publicação integrada ao portal da Superbid.

**UNIO Digital** · Analista de Infraestrutura / Desenvolvedor · mar/2022 a jul/2023

No módulo de gestão de contas médicas de um cliente Unimed, implementei a métrica completa do
sistema .NET Core com ElasticSearch e mensageria no Azure Queue.

**Prosystem** · Técnico de Suporte / Estagiário · dez/2019 a mar/2022

Suporte técnico, troubleshooting e manutenção de bancos MySQL.

## No que eu foco

- Integração SAP com sistemas não SAP: OData, RFC/BAPI, SAP Connector (NCo/.NET),
  CPI/Integration Suite e Event Mesh.
- Extensões Clean Core: ABAP Cloud, RAP e extensões side-by-side no SAP BTP.
- Arquitetura orientada a eventos e CQRS: RAP business events, leitura em cache e consistência
  eventual.
- APIs que aguentam falha: idempotência, retry, circuit breaker, OAuth2 e DLQ. Apliquei isso no
  FieldLink, um software meu.

## Projetos de estudo em RAP e CAP

Uma trilha de projetos que montei para praticar ABAP Cloud no BTP. Cada repositório tem um README
com as decisões e um MANUAL com o passo a passo de ativação, e o abaplint roda a cada push.

- [abap-rap-managed-draft](https://github.com/JoaoConrado/abap-rap-managed-draft): BO managed
  com draft, validações, actions e feature control.
- [abap-rap-managed-vs-unmanaged](https://github.com/JoaoConrado/abap-rap-managed-vs-unmanaged):
  o mesmo BO em managed, unmanaged e managed com save próprio sobre um legado.
- [abap-rap-custom-entity-http](https://github.com/JoaoConrado/abap-rap-custom-entity-http):
  custom entity consultando uma API externa, com retry, backoff e cache.
- [abap-rap-business-events](https://github.com/JoaoConrado/abap-rap-business-events): business
  events com callback idempotente pela Web API.
- [sap-cap-event-consumer](https://github.com/JoaoConrado/sap-cap-event-consumer): o consumidor
  desse evento em CAP, com inbox idempotente.
- [abap-cloud-bgpf-application-jobs](https://github.com/JoaoConrado/abap-cloud-bgpf-application-jobs):
  processamento assíncrono com bgPF, polling com delta e reconciliação em Application Jobs.
- [abap-cds-analytical-query](https://github.com/JoaoConrado/abap-cds-analytical-query): modelo
  analítico em CDS com cubo, dimensões e query.

## Stack

### SAP

- ABAP 7.4+ e ABAP Cloud, ABAP RAP (managed, unmanaged, business events), CDS e OData V2/V4
- SAP BTP, SAP CPI/Integration Suite, Event Mesh e SAP CAP
- RFC/BAPI, SAP Connector (NCo/.NET) e abapGit

### Backend

- Python com Django, Flask e FastAPI
- C# com .NET Core e ASP.NET Core
- Node.js e TypeScript
- APIs REST e mensageria (Azure Queue)
- Dart com Flutter para mobile

### Dados

- SAP HANA, PostgreSQL com pgvector, SQL Server e MySQL
- Redis, ElasticSearch, Pinecone e ChromaDB

### IA

- Integração com LLMs (Claude, Gemini), RAG com busca vetorial e agentes
- Python com Pandas, Polars e NumPy para análise de dados

### Cloud e DevOps

- GCP e Azure
- Docker, NGINX, Terraform, GitHub Actions e Azure DevOps

Português nativo, inglês B2 (cursando C1).

Contato: jlucasconrado10@gmail.com
