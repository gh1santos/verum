# VERUM — Knowledge Intelligence Platform

**Transforme conhecimento em inteligência.**

Uma plataforma inteligente de gestão de conhecimento corporativo, desenvolvida para centralizar informações, preservar processos internos e tornar o conhecimento organizacional acessível por meio de inteligência artificial.

O VERUM tem como objetivo transformar documentos, procedimentos e informações operacionais em uma base de conhecimento inteligente, permitindo que empresas consultem suas próprias informações utilizando linguagem natural.

---

## Visão do produto

Empresas acumulam conhecimento diariamente, mas grande parte dessas informações permanece fragmentada em documentos, planilhas, conversas e processos não documentados.

Essa fragmentação dificulta o compartilhamento de informações, aumenta a dependência de funcionários específicos e compromete a continuidade operacional.

O VERUM surge para resolver esse problema.

A plataforma oferece um ambiente centralizado no qual organizações podem armazenar, organizar e consultar seu conhecimento interno. Por meio de inteligência artificial e técnicas de RAG (Retrieval-Augmented Generation), o sistema permite que usuários façam perguntas e recebam respostas contextualizadas, fundamentadas nas informações disponibilizadas pela própria empresa.

**O objetivo não é apenas armazenar documentos, mas transformar informações em conhecimento acessível e utilizável.**

## Principais objetivos

- Centralizar documentos e informações corporativas.
- Facilitar o acesso ao conhecimento organizacional.
- Reduzir a perda de conhecimento causada pela rotatividade de funcionários.
- Automatizar a organização e classificação de documentos.
- Permitir consultas inteligentes utilizando linguagem natural.
- Apresentar respostas fundamentadas em fontes internas.
- Identificar lacunas na documentação corporativa.
- Construir uma infraestrutura preparada para atender múltiplas organizações.

---

## Funcionalidades planejadas

### 1. Gestão de organizações

Cada empresa terá seu próprio ambiente dentro da plataforma.

Funcionalidades:
- Cadastro e gerenciamento de organizações.
- Cadastro e gerenciamento de usuários.
- Controle de acesso por organização.
- Definição de permissões e papéis.
- Isolamento dos dados entre organizações.

### 2. Gestão inteligente de documentos

Permitir que organizações adicionem documentos à sua base de conhecimento.

Formatos inicialmente previstos:
- PDF.
- TXT.
- DOCX (evolução futura).

Funcionalidades:
- Upload e armazenamento de documentos.
- Extração automatizada de conteúdo.
- Organização por categorias.
- Identificação de assuntos.
- Controle de versões.
- Acompanhamento do processamento.
- Disponibilidade dos documentos para consultas inteligentes.

### 3. Assistente inteligente (VERUM AI)

Principal funcionalidade da plataforma.

Um assistente baseado em LLMs, responsável por interpretar perguntas dos usuários, consultar a base de conhecimento da organização e gerar respostas contextualizadas.

Exemplo:

**Pergunta:**

"Qual procedimento devemos seguir quando um equipamento retorna pela segunda vez com o mesmo problema?"

**Resposta esperada:**

O assistente consulta os procedimentos cadastrados pela empresa e apresenta as instruções correspondentes, indicando os documentos utilizados como referência.

Funcionalidades:
- Consultas utilizando linguagem natural.
- Recuperação semântica de informações.
- Respostas contextualizadas.
- Referências aos documentos utilizados.
- Histórico de conversas.
- Tratamento de perguntas sem informações suficientes.
- Respostas limitadas ao conhecimento autorizado do usuário.

### 4. Histórico e rastreabilidade

A plataforma deverá manter registros das interações realizadas.

Funcionalidades:
- Histórico de perguntas e respostas.
- Identificação do usuário responsável pela consulta.
- Registro de documentos utilizados como referência.
- Data e horário das interações.
- Monitoramento de consultas sem respostas satisfatórias.

### 5. Identificação de lacunas de conhecimento

Uma funcionalidade que poderá diferenciar o VERUM de ferramentas tradicionais de armazenamento de documentos.

Quando uma pergunta não encontrar informações suficientes na base de conhecimento, o sistema poderá registrar essa ocorrência e sinalizar ao administrador que determinado assunto precisa ser documentado.

Isso permitirá que as empresas identifiquem quais informações ainda não estão disponíveis ou suficientemente documentadas.

---

## Arquitetura e tecnologias

O projeto será inicialmente desenvolvido utilizando uma arquitetura de monólito modular, priorizando organização, separação de responsabilidades e facilidade de manutenção.

A arquitetura deverá permitir a evolução gradual da aplicação sem introduzir complexidade operacional desnecessária.

### Backend

| Tecnologia | Responsabilidade |
|---|---|
| Java 21+ | Linguagem principal |
| Quarkus | Framework backend |
| Hibernate ORM with Panache | Persistência de dados |
| REST API | Comunicação entre aplicações |
| Jakarta Validation | Validação de dados |
| JWT | Autenticação e autorização |
| LangChain4j | Integração com modelos de IA |
| JUnit 5 | Testes automatizados |
| Mockito | Testes e simulação de dependências |

### Frontend

| Tecnologia | Responsabilidade |
|---|---|
| TypeScript | Linguagem principal |
| Next.js | Framework frontend |
| React | Construção de interfaces |
| Tailwind CSS | Estilização |
| Axios ou Fetch API | Comunicação com backend |

### Banco de dados e armazenamento

| Tecnologia | Responsabilidade |
|---|---|
| PostgreSQL | Banco de dados relacional |
| pgvector | Armazenamento e busca vetorial |
| Object Storage | Armazenamento dos documentos originais |

### Inteligência artificial

| Tecnologia | Responsabilidade |
|---|---|
| LLMs | Interpretação e geração de respostas |
| LangChain4j | Orquestração da integração com IA |
| Embeddings | Representação vetorial de informações |
| RAG | Recuperação de contexto para geração de respostas |
| Vector Search | Recuperação semântica de documentos |

### Infraestrutura

| Tecnologia | Responsabilidade |
|---|---|
| Docker | Containerização |
| Docker Compose | Ambiente local |
| Git / GitHub | Versionamento |
| AWS ou GCP | Infraestrutura em nuvem |
| CI/CD | Automação de integração e entrega |

---

## Arquitetura de alto nível

```mermaid
flowchart TB
    U[Usuário] --> F[Frontend - Next.js / TypeScript]
    F --> API[Backend - Java / Quarkus]

    API --> AUTH[Autenticação e Autorização]
    API --> ORG[Gestão de Organizações]
    API --> DOC[Gestão de Documentos]
    API --> AI[AI Service]

    ORG --> DB[(PostgreSQL)]
    AUTH --> DB
    DOC --> DB
    DOC --> STORAGE[Object Storage]

    DOC --> PROCESS[Processamento de Documentos]
    PROCESS --> EMB[Embeddings]
    EMB --> VECTOR[(PostgreSQL + pgvector)]

    AI --> RETRIEVAL[Retrieval Service]
    RETRIEVAL --> VECTOR
    RETRIEVAL --> LLM[LLM Provider]
    LLM --> AI

    AI --> API
```

**Observação:** arquitetura conceitual planejada. Os componentes serão implementados progressivamente.

---

## Inteligência artificial e RAG

O VERUM utilizará a abordagem RAG (Retrieval-Augmented Generation) para permitir que modelos de linguagem respondam perguntas com base no conhecimento disponibilizado pelas organizações.

O objetivo é reduzir respostas sem fundamentação e permitir que as informações utilizadas sejam rastreáveis.

### Fluxo de processamento de documentos

1. O usuário realiza o upload de um documento.
2. O backend valida o arquivo e registra seus metadados.
3. O documento original é armazenado no Object Storage.
4. Um serviço realiza a extração do conteúdo textual.
5. O conteúdo é dividido em pequenos fragmentos (chunks).
6. São gerados embeddings para cada fragmento.
7. Os embeddings são armazenados no PostgreSQL utilizando pgvector.
8. O documento fica disponível para consultas.

### Fluxo de consulta inteligente

1. O usuário envia uma pergunta.
2. O backend identifica a organização e as permissões do usuário.
3. A pergunta é convertida em embedding.
4. O sistema realiza uma busca semântica na base vetorial autorizada.
5. Os fragmentos relevantes são recuperados.
6. O contexto é enviado ao modelo de linguagem.
7. O LLM gera uma resposta fundamentada nas informações recuperadas.
8. O backend retorna a resposta e suas respectivas fontes.

### Princípios de implementação da IA

- Respostas fundamentadas em documentos disponíveis.
- Respeito às permissões de acesso.
- Separação do conhecimento entre organizações.
- Identificação das fontes utilizadas.
- Tratamento de ausência de contexto relevante.
- Controle de consumo e custos de modelos.
- Possibilidade de utilizar diferentes provedores de LLM.

---

## Organização dos módulos backend

A estrutura inicial deverá seguir uma organização por domínio, evitando o acoplamento desnecessário entre funcionalidades.

```text
verum-backend/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/verum/
│   │   │       │
│   │   │       ├── organization/
│   │   │       │   ├── resource/
│   │   │       │   ├── service/
│   │   │       │   ├── repository/
│   │   │       │   ├── entity/
│   │   │       │   └── dto/
│   │   │       │
│   │   │       ├── user/
│   │   │       ├── security/
│   │   │       ├── document/
│   │   │       ├── knowledge/
│   │   │       ├── ai/
│   │   │       ├── conversation/
│   │   │       ├── audit/
│   │   │       │
│   │   │       └── shared/
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── docker-compose.yml
├── pom.xml
└── README.md
```

### Responsabilidade dos módulos

| Módulo | Responsabilidade |
|---|---|
| Organization | Gestão das organizações |
| User | Gerenciamento de usuários |
| Security | Autenticação e autorização |
| Document | Upload e gerenciamento de documentos |
| Knowledge | Processamento e recuperação de conhecimento |
| AI | Integração com LLMs e embeddings |
| Conversation | Histórico de conversas |
| Audit | Rastreabilidade das operações |
| Shared | Componentes compartilhados |

A estrutura poderá ser ajustada conforme as necessidades identificadas durante o desenvolvimento.

---

## Modelo de domínio inicial

As principais entidades previstas são:

| Entidade | Responsabilidade |
|---|---|
| Organization | Representa uma empresa cadastrada |
| User | Representa um usuário da plataforma |
| Role | Define o papel e as permissões do usuário |
| Document | Armazena informações sobre documentos |
| DocumentChunk | Representa fragmentos extraídos dos documentos |
| KnowledgeCategory | Organiza o conhecimento por categorias |
| Conversation | Representa uma conversa |
| Message | Armazena perguntas e respostas |
| SourceReference | Identifica as fontes utilizadas nas respostas |
| AuditLog | Registra operações importantes |

### Relacionamentos conceituais

- Uma Organization possui vários Users.
- Uma Organization possui vários Documents.
- Um Document possui vários DocumentChunks.
- Uma Organization possui várias KnowledgeCategories.
- Um User pode possuir várias Conversations.
- Uma Conversation possui várias Messages.
- Uma Message pode possuir várias SourceReferences.

**Importante:** toda consulta e operação sobre dados corporativos deverá respeitar o contexto da organização e as permissões do usuário.

---

## API REST — Endpoints planejados

Os endpoints abaixo representam uma proposta inicial de contrato da API.

### Autenticação

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/v1/auth/register` | Cadastro de usuário |
| POST | `/api/v1/auth/login` | Autenticação |
| POST | `/api/v1/auth/refresh` | Renovação de token |

### Organizações

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/v1/organizations` | Criar organização |
| GET | `/api/v1/organizations/me` | Consultar organização |
| PUT | `/api/v1/organizations/me` | Atualizar organização |

### Documentos

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/v1/documents` | Realizar upload |
| GET | `/api/v1/documents` | Listar documentos |
| GET | `/api/v1/documents/{id}` | Consultar documento |
| DELETE | `/api/v1/documents/{id}` | Remover documento |
| GET | `/api/v1/documents/{id}/status` | Consultar processamento |

### Assistente inteligente

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/v1/ai/chat` | Enviar pergunta ao assistente |
| GET | `/api/v1/conversations` | Listar conversas |
| GET | `/api/v1/conversations/{id}` | Consultar conversa |
| DELETE | `/api/v1/conversations/{id}` | Excluir conversa |

### Categorias

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/v1/categories` | Criar categoria |
| GET | `/api/v1/categories` | Listar categorias |
| PUT | `/api/v1/categories/{id}` | Atualizar categoria |
| DELETE | `/api/v1/categories/{id}` | Remover categoria |

---

## Segurança e isolamento de dados

Como o VERUM será uma plataforma SaaS multi-tenant, segurança e isolamento de dados serão requisitos fundamentais.

Princípios previstos:

- Autenticação baseada em tokens.
- Autorização por papéis e permissões.
- Isolamento lógico dos dados por organização.
- Validação de propriedade dos recursos.
- Proteção de documentos e arquivos armazenados.
- Controle de acesso aos fragmentos vetoriais.
- Proteção de informações sensíveis.
- Registro de operações relevantes.
- Gerenciamento seguro de credenciais e variáveis de ambiente.

**Regra fundamental:** uma organização nunca poderá consultar documentos, conversas ou informações pertencentes a outra organização.

O isolamento deverá ser aplicado também durante a recuperação semântica do RAG, não apenas nas consultas relacionais.

---

## Roadmap de desenvolvimento

O desenvolvimento será dividido em etapas incrementais, priorizando a entrega de funcionalidades utilizáveis antes da implementação de recursos mais avançados.

### Fase 1 — Fundação do projeto

- [ ] Configuração do projeto Quarkus.
- [ ] Configuração do PostgreSQL.
- [ ] Configuração do Docker Compose.
- [ ] Organização dos módulos backend.
- [ ] Implementação das entidades iniciais.
- [ ] Implementação dos repositórios.
- [ ] Implementação das APIs REST.
- [ ] Configuração do frontend Next.js.
- [ ] Integração inicial entre frontend e backend.

### Fase 2 — Autenticação e organizações

- [ ] Cadastro de usuários.
- [ ] Cadastro de organizações.
- [ ] Autenticação com JWT.
- [ ] Autorização baseada em papéis.
- [ ] Isolamento multi-tenant.
- [ ] Testes unitários e de integração.

### Fase 3 — Gestão de documentos

- [ ] Upload de documentos.
- [ ] Armazenamento de arquivos.
- [ ] Extração de conteúdo textual.
- [ ] Processamento de documentos.
- [ ] Divisão em chunks.
- [ ] Organização por categorias.
- [ ] Controle de status do processamento.

### Fase 4 — Inteligência artificial

- [ ] Integração com LangChain4j.
- [ ] Integração com provedor de LLM.
- [ ] Implementação de embeddings.
- [ ] Configuração do PostgreSQL com pgvector.
- [ ] Implementação de busca semântica.
- [ ] Implementação do fluxo RAG.
- [ ] Respostas com referências às fontes.
- [ ] Tratamento de perguntas sem contexto suficiente.

### Fase 5 — Plataforma e experiência do usuário

- [ ] Dashboard administrativo.
- [ ] Interface de gerenciamento de documentos.
- [ ] Interface do assistente inteligente.
- [ ] Histórico de conversas.
- [ ] Gerenciamento de usuários.
- [ ] Indicadores de utilização.
- [ ] Identificação de lacunas de conhecimento.

### Fase 6 — Evolução e escalabilidade

- [ ] Processamento assíncrono de documentos.
- [ ] Controle de consumo de IA por organização.
- [ ] Sistema de planos e assinaturas.
- [ ] Integrações externas.
- [ ] Monitoramento e observabilidade.
- [ ] Pipeline CI/CD.
- [ ] Deploy em cloud.
- [ ] Otimização de custos e desempenho.

---

## Escalabilidade e evolução arquitetural

O VERUM começará com uma arquitetura de monólito modular.

Essa decisão permite concentrar os esforços na construção do produto, mantendo os custos operacionais e a complexidade de infraestrutura sob controle.

A arquitetura deverá permitir evoluções futuras, como:

- Separação do processamento de documentos em workers independentes.
- Filas para processamento assíncrono.
- Cache de consultas recorrentes.
- Integração com diferentes provedores de IA.
- Serviços independentes para funcionalidades que justifiquem essa separação.
- Estratégias de armazenamento e recuperação vetorial em maior escala.
- Observabilidade e monitoramento distribuído.

A adoção de microsserviços, mensageria e infraestrutura distribuída será considerada conforme a necessidade real de escala.

**Escalabilidade será tratada como uma evolução arquitetural orientada pelo crescimento do produto, não como complexidade antecipada.**

---

## Modelo de negócio

O VERUM possui potencial para evoluir como uma plataforma SaaS B2B.

A proposta comercial poderá ser baseada em assinaturas recorrentes, com planos definidos conforme a necessidade de cada organização.

Possíveis critérios de monetização:

- Quantidade de usuários.
- Espaço disponível para documentos.
- Volume de consultas à IA.
- Quantidade de organizações ou unidades.
- Recursos administrativos.
- Integrações externas.
- Recursos avançados de segurança.

### Público-alvo inicial

- Pequenas e médias empresas.
- Escritórios administrativos.
- Empresas de tecnologia.
- Agências e consultorias.
- Assistências técnicas.
- Empresas com processos operacionais documentados.

A estratégia inicial será validar o produto em um segmento específico, compreender as necessidades dos usuários e evoluir a plataforma com base em problemas reais.

---

## Estrutura do repositório

A organização inicial do projeto poderá seguir esta estrutura:

```text
verum/
│
├── verum-backend/
│   ├── src/
│   ├── pom.xml
│   └── README.md
│
├── verum-frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── infrastructure/
│   ├── docker/
│   └── configurations/
│
├── docs/
│   ├── architecture/
│   ├── api/
│   └── decisions/
│
├── docker-compose.yml
└── README.md
```

---

## Execução local

Os comandos e configurações definitivos serão documentados conforme a implementação dos módulos.

Pré-requisitos planejados:

- Java 21 ou superior.
- Maven.
- Node.js.
- PostgreSQL com suporte ao pgvector.
- Docker e Docker Compose.
- Credenciais de um provedor de IA.

As credenciais e configurações sensíveis deverão ser fornecidas por variáveis de ambiente, sem armazenamento de segredos no repositório.

---

## Filosofia de desenvolvimento

O VERUM será desenvolvido seguindo alguns princípios:

1. **Simplicidade arquitetural:** utilizar a solução mais simples que atenda aos requisitos atuais.
2. **Separação de responsabilidades:** manter os módulos independentes e organizados por domínio.
3. **Segurança desde o início:** proteger os dados e garantir isolamento entre organizações.
4. **IA com propósito:** utilizar inteligência artificial para resolver problemas reais, não apenas como recurso demonstrativo.
5. **Rastreabilidade:** permitir identificar a origem das informações utilizadas nas respostas.
6. **Testabilidade:** desenvolver componentes com responsabilidades claras e cobertura de testes.
7. **Evolução contínua:** construir uma base sólida que permita incorporar novas funcionalidades sem comprometer a manutenção.

---

## Status do projeto

**Em fase de planejamento e desenvolvimento inicial.**

O roadmap representa a visão de evolução do produto. As funcionalidades descritas são objetivos planejados e não devem ser consideradas implementadas até que estejam efetivamente desenvolvidas e testadas.

---

## Autor

Desenvolvido por **Guilherme Henrique**.

Projeto pessoal com foco em engenharia de software, desenvolvimento backend com Java, arquitetura de sistemas e aplicações de inteligência artificial.

**VERUM — Transformando conhecimento em inteligência.**
