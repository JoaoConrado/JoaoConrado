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

## Estudando agora

Uma trilha de seis projetos RAP no SAP BTP ABAP Environment, cada um cobrindo um tema:

- [rap-01-diario-snote](https://github.com/JoaoConrado/rap-01-diario-snote): managed com draft,
  actions, validações, feature control e DCL
- [rap-02-managed-vs-unmanaged](https://github.com/JoaoConrado/rap-02-managed-vs-unmanaged): o
  mesmo BO em managed, unmanaged e managed with unmanaged save
- [rap-03-consulta-cnpj](https://github.com/JoaoConrado/rap-03-consulta-cnpj): custom entity com
  chamada HTTP, retry com backoff e cache
- [rap-04-event-driven](https://github.com/JoaoConrado/rap-04-event-driven): business events e
  callback idempotente
- [rap-05-async-polling](https://github.com/JoaoConrado/rap-05-async-polling): bgPF, polling com
  delta e reconciliação em jobs
- [rap-06-analitico](https://github.com/JoaoConrado/rap-06-analitico): dimensões, cubo e query
  analítica

## Ferramentas

- Linguagens: ABAP, Python, C#, Dart, SQL, JavaScript
- SAP: ABAP RAP, SAP CAP (CDS), CPI/Integration Suite, SAP BTP, OData
- Frameworks: .NET Core / ASP.NET Core, Django, Flutter
- Bancos e busca: SAP HANA, PostgreSQL (com pgvector), SQL Server, MySQL, Pinecone,
  ElasticSearch
- Cloud e DevOps: GCP, Azure, GitHub, abapGit, Azure DevOps
- IA: integração com LLMs (Claude, Gemini), RAG com busca vetorial e fluxos analíticos

Português nativo, inglês B2 (cursando C1).

Contato: jlucasconrado10@gmail.com
