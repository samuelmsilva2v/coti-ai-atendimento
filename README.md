# COTI AI Atendimento
[🇺🇸 Read in English](#coti-ai-atendimento-1)

Atendimento com IA que responde perguntas de alunos usando só a base de conhecimento cadastrada (RAG). A busca na base é feita por uma ferramenta MCP. Quando não há evidência suficiente, a API devolve uma mensagem padrão em vez de inventar uma resposta.

| Serviço | Porta | Papel |
|---|---|---|
| `api-conhecimento` | 8081 | Cadastra conteúdos, divide em chunks, gera embeddings, grava no pgvector e expõe a busca como MCP Server |
| `api-atendimentos` | 8082 | Recebe a pergunta, busca os trechos como MCP Client e gera a resposta com a OpenAI. Não acessa o banco |

## Tecnologias
Java 21, Spring Boot 4.1.2, Spring AI 2.0.1 (OpenAI, MCP Server e MCP Client), PostgreSQL 16 + pgvector, Flyway, springdoc-openapi, Testcontainers, ArchUnit, Docker Compose

## Como funciona
```mermaid
sequenceDiagram
    actor Aluno
    participant A as api-atendimentos
    participant C as api-conhecimento
    participant V as PostgreSQL + pgvector
    participant O as OpenAI

    Aluno->>A: POST /api/atendimentos/perguntar
    A->>C: MCP: buscar_conhecimento
    C->>O: gera o embedding da pergunta
    O-->>C: vetor
    C->>V: busca por similaridade de cosseno
    V-->>C: trechos acima do limiar
    C-->>A: trechos e metadados
    alt nenhum trecho encontrado
        A-->>Aluno: mensagem de fallback, sem chamar o modelo
    else há trechos
        A->>O: prompt com os trechos e a pergunta
        O-->>A: resposta e ids dos trechos usados
        A->>A: confere fontes, valores e vazamento do prompt
        A-->>Aluno: resposta com fontes ou fallback
    end
```

- A busca acontece sempre antes da geração. A ferramenta MCP não é entregue ao modelo.
- As fontes vêm dos trechos recuperados, não do texto gerado.
- Preços, percentuais, datas e horários que não aparecem nos trechos citados levam ao fallback.
- Se a base ou o modelo estiver fora do ar, a API responde `503`, e não o fallback.

## Estrutura
```
api-conhecimento/   # base de conhecimento, embeddings e MCP Server
api-atendimentos/   # API de perguntas, MCP Client e geração da resposta
infra/              # Docker Compose do PostgreSQL com pgvector
specs/              # requisitos, arquitetura, contratos e plano de testes
skills/             # guias para agentes de codificação
```

## Endpoints

### `api-atendimentos` (8082)
| Rota | Acesso | Descrição |
|---|---|---|
| `POST /api/atendimentos/perguntar` | Público | Responde uma pergunta de até 1.000 caracteres |

```bash
curl -X POST http://localhost:8082/api/atendimentos/perguntar \
  -H "Content-Type: application/json" \
  -d '{"pergunta": "Quais tecnologias o curso Java Web Developer ensina?"}'
```

Resposta (valores ilustrativos):
```json
{
  "correlationId": "8d2f9a4e-6b1c-4f3a-9e7d-2c5b8a1f0e34",
  "resposta": "O curso ensina Java 21, Spring Boot, Spring Data JPA e APIs REST.",
  "respondida": true,
  "fallback": false,
  "fontes": [
    {
      "chunkId": "c1e4a7b2-9d3f-4c8e-a6b1-2f7d9e3c5a18",
      "documentoId": "5a0d7c3e-2b9f-4e61-8a4d-1c7f3e9b2a60",
      "titulo": "Curso Java Web Developer",
      "fonte": "https://www.cotiinformatica.com.br/cursos/java-web-developer",
      "categoria": "CURSO",
      "similaridade": 0.7312
    }
  ],
  "respondidoEm": "2026-10-25T18:30:00Z"
}
```
No fallback, `respondida` é `false`, `fallback` é `true` e `fontes` vem vazia.

### `api-conhecimento` (8081)
Todas as rotas REST exigem o cabeçalho `X-Admin-Token`, com o valor de `ADMIN_API_TOKEN`.

| Rota | Descrição |
|---|---|
| `POST /api/conhecimentos` | Cadastra um conteúdo e gera os embeddings |
| `GET /api/conhecimentos` | Lista paginada (`pagina`, `tamanho` e `categoria` opcionais) |
| `GET /api/conhecimentos/{id}` | Detalhes de um conteúdo |
| `POST /api/conhecimentos/busca` | Busca semântica para diagnóstico (`{ "pergunta", "limite" }`) |

```bash
curl -X POST http://localhost:8081/api/conhecimentos \
  -H "Content-Type: application/json" \
  -H "X-Admin-Token: <seu-token>" \
  -d '{
    "titulo": "Curso Java Web Developer",
    "conteudo": "O curso Java Web Developer ensina Java 21, Spring Boot, Spring Data JPA e APIs REST.",
    "categoria": "CURSO",
    "fonte": "https://www.cotiinformatica.com.br/cursos/java-web-developer",
    "tags": ["java", "spring"]
  }'
```
A resposta é `201`, com o conteúdo cadastrado, `id`, `quantidadeChunks`, `tamanhoConteudo` e `criadoEm`.

Categorias: `CURSO`, `PROGRAMA`, `TECNOLOGIA`, `MODALIDADE`, `PRE_REQUISITO`, `INSTITUCIONAL`.

O MCP Server fica em `/mcp` (Streamable HTTP), com a ferramenta `buscar_conhecimento`. Esse endpoint não usa o token; por padrão, os dois serviços só escutam em `127.0.0.1`.

Os dois serviços têm Swagger em `/swagger-ui/index.html` e health check em `/actuator/health`. Os erros seguem o formato Problem Details; os códigos estão em [`specs/06-api-contracts.md`](specs/06-api-contracts.md).

## Variáveis de ambiente
O modelo é o [`.env.example`](.env.example).

| Uso | Variáveis |
|---|---|
| Obrigatórias | `OPENAI_API_KEY`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `ADMIN_API_TOKEN` (mínimo de 16 caracteres), `MCP_CONHECIMENTO_URL` |
| OpenAI | `OPENAI_CHAT_MODEL`, `OPENAI_CHAT_TIMEOUT`, `OPENAI_EMBEDDING_MODEL`, `OPENAI_EMBEDDING_TIMEOUT` |
| Banco | `POSTGRES_HOST`, `POSTGRES_PORT` |
| RAG | `CHUNK_SIZE`, `CHUNK_OVERLAP`, `RAG_SIMILARITY_THRESHOLD`, `RAG_TOP_K`, `RAG_CONTEXTO_MAX_CARACTERES` |
| Atendimento | `MCP_REQUEST_TIMEOUT`, `ATENDIMENTO_MENSAGEM_FALLBACK` |
| Ambos os serviços | `SERVER_ADDRESS`, `LOG_FORMAT` |

## Pré-requisitos
- Java 21
- Docker em execução
- Chave da API da OpenAI (o uso é cobrado pela OpenAI)

## Como executar
Rode tudo a partir da raiz do repositório. No Linux e no macOS, execute antes `chmod +x mvnw`.

**1. Clone e crie o `.env`**
```bash
git clone https://github.com/samuelmsilva2v/coti-ai-atendimento.git
cd coti-ai-atendimento
cp .env.example .env
```
Preencha `OPENAI_API_KEY`, `POSTGRES_PASSWORD` e `ADMIN_API_TOKEN`. O `.env` está no `.gitignore`.

**2. Suba o banco**
```bash
docker compose -f infra/docker-compose.yml --env-file .env up -d
```

**3. Carregue o `.env` em cada terminal dos passos 4 e 5**

O Spring Boot não lê o arquivo sozinho.
```bash
# Bash
set -a; source .env; set +a
```
```powershell
# PowerShell
Get-Content .env | Where-Object { $_ -match '^\w+=' } | ForEach-Object { $nome, $valor = $_ -split '=', 2; Set-Item "env:$nome" $valor }
```

**4. Suba a `api-conhecimento`** (as migrações do Flyway rodam na inicialização)
```bash
./mvnw -pl api-conhecimento spring-boot:run
```

**5. Em outro terminal, suba a `api-atendimentos`**
```bash
./mvnw -pl api-atendimentos spring-boot:run
```

**6.** Cadastre um conteúdo e depois faça uma pergunta, com os exemplos acima (os comandos `curl` são para Bash) ou pelo Swagger.

## Testes
```bash
./mvnw verify
```
Roda os testes unitários, de arquitetura, de contrato e de integração dos dois serviços. O Docker precisa estar ativo, porque a `api-conhecimento` usa Testcontainers. A OpenAI não é chamada: os modelos são substituídos por versões de teste.

Sem Docker, `./mvnw test` roda só os testes que não são de integração.

## Documentação
O projeto foi desenvolvido a partir de especificações, em [`specs/`](specs/):
- [Requisitos](specs/02-requirements.md)
- [Arquitetura e decisões](specs/03-architecture.md)
- [Contratos REST e MCP](specs/06-api-contracts.md)
- [Plano de testes](specs/07-test-plan.md)

As regras para agentes de codificação estão em [`AGENTS.md`](AGENTS.md).

---

# COTI AI Atendimento
[🇧🇷 Leia em Português](#coti-ai-atendimento)

AI-powered support that answers student questions using only the registered knowledge base (RAG). The knowledge base is searched through an MCP tool. When there is not enough evidence, the API returns a default message instead of making up an answer.

| Service | Port | Role |
|---|---|---|
| `api-conhecimento` | 8081 | Registers content, splits it into chunks, generates embeddings, stores them in pgvector and exposes the search as an MCP Server |
| `api-atendimentos` | 8082 | Receives the question, fetches the excerpts as an MCP Client and generates the answer with OpenAI. It does not access the database |

## Technologies
Java 21, Spring Boot 4.1.2, Spring AI 2.0.1 (OpenAI, MCP Server and MCP Client), PostgreSQL 16 + pgvector, Flyway, springdoc-openapi, Testcontainers, ArchUnit, Docker Compose

## How it works
```mermaid
sequenceDiagram
    actor Student
    participant A as api-atendimentos
    participant C as api-conhecimento
    participant V as PostgreSQL + pgvector
    participant O as OpenAI

    Student->>A: POST /api/atendimentos/perguntar
    A->>C: MCP: buscar_conhecimento
    C->>O: generates the question embedding
    O-->>C: vector
    C->>V: cosine similarity search
    V-->>C: excerpts above the threshold
    C-->>A: excerpts and metadata
    alt no excerpt found
        A-->>Student: fallback message, without calling the model
    else excerpts found
        A->>O: prompt with the excerpts and the question
        O-->>A: answer and ids of the excerpts used
        A->>A: checks sources, values and prompt leakage
        A-->>Student: answer with sources or fallback
    end
```

- The search always runs before generation. The MCP tool is not handed to the model.
- Sources come from the retrieved excerpts, not from the generated text.
- Prices, percentages, dates and times that do not appear in the cited excerpts trigger the fallback.
- If the knowledge base or the model is unavailable, the API returns `503`, not the fallback.

## Structure
```
api-conhecimento/   # knowledge base, embeddings and MCP Server
api-atendimentos/   # question API, MCP Client and answer generation
infra/              # Docker Compose for PostgreSQL with pgvector
specs/              # requirements, architecture, contracts and test plan
skills/             # guides for coding agents
```

## Endpoints

### `api-atendimentos` (8082)
| Route | Access | Description |
|---|---|---|
| `POST /api/atendimentos/perguntar` | Public | Answers a question of up to 1,000 characters |

```bash
curl -X POST http://localhost:8082/api/atendimentos/perguntar \
  -H "Content-Type: application/json" \
  -d '{"pergunta": "Quais tecnologias o curso Java Web Developer ensina?"}'
```

Response (illustrative values):
```json
{
  "correlationId": "8d2f9a4e-6b1c-4f3a-9e7d-2c5b8a1f0e34",
  "resposta": "O curso ensina Java 21, Spring Boot, Spring Data JPA e APIs REST.",
  "respondida": true,
  "fallback": false,
  "fontes": [
    {
      "chunkId": "c1e4a7b2-9d3f-4c8e-a6b1-2f7d9e3c5a18",
      "documentoId": "5a0d7c3e-2b9f-4e61-8a4d-1c7f3e9b2a60",
      "titulo": "Curso Java Web Developer",
      "fonte": "https://www.cotiinformatica.com.br/cursos/java-web-developer",
      "categoria": "CURSO",
      "similaridade": 0.7312
    }
  ],
  "respondidoEm": "2026-10-25T18:30:00Z"
}
```
On fallback, `respondida` is `false`, `fallback` is `true` and `fontes` is empty. Answers are always in Brazilian Portuguese.

### `api-conhecimento` (8081)
All REST routes require the `X-Admin-Token` header, with the value of `ADMIN_API_TOKEN`.

| Route | Description |
|---|---|
| `POST /api/conhecimentos` | Registers content and generates its embeddings |
| `GET /api/conhecimentos` | Paginated list (optional `pagina`, `tamanho` and `categoria`) |
| `GET /api/conhecimentos/{id}` | Content details |
| `POST /api/conhecimentos/busca` | Semantic search for diagnostics (`{ "pergunta", "limite" }`) |

```bash
curl -X POST http://localhost:8081/api/conhecimentos \
  -H "Content-Type: application/json" \
  -H "X-Admin-Token: <your-token>" \
  -d '{
    "titulo": "Curso Java Web Developer",
    "conteudo": "O curso Java Web Developer ensina Java 21, Spring Boot, Spring Data JPA e APIs REST.",
    "categoria": "CURSO",
    "fonte": "https://www.cotiinformatica.com.br/cursos/java-web-developer",
    "tags": ["java", "spring"]
  }'
```
It returns `201` with the registered content, `id`, `quantidadeChunks`, `tamanhoConteudo` and `criadoEm`.

Categories: `CURSO`, `PROGRAMA`, `TECNOLOGIA`, `MODALIDADE`, `PRE_REQUISITO`, `INSTITUCIONAL`.

The MCP Server is available at `/mcp` (Streamable HTTP), with the `buscar_conhecimento` tool. This endpoint does not use the token; by default, both services only listen on `127.0.0.1`.

Both services have Swagger at `/swagger-ui/index.html` and a health check at `/actuator/health`. Errors follow the Problem Details format; the codes are listed in [`specs/06-api-contracts.md`](specs/06-api-contracts.md).

## Environment variables
The template is [`.env.example`](.env.example).

| Purpose | Variables |
|---|---|
| Required | `OPENAI_API_KEY`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `ADMIN_API_TOKEN` (at least 16 characters), `MCP_CONHECIMENTO_URL` |
| OpenAI | `OPENAI_CHAT_MODEL`, `OPENAI_CHAT_TIMEOUT`, `OPENAI_EMBEDDING_MODEL`, `OPENAI_EMBEDDING_TIMEOUT` |
| Database | `POSTGRES_HOST`, `POSTGRES_PORT` |
| RAG | `CHUNK_SIZE`, `CHUNK_OVERLAP`, `RAG_SIMILARITY_THRESHOLD`, `RAG_TOP_K`, `RAG_CONTEXTO_MAX_CARACTERES` |
| Support API | `MCP_REQUEST_TIMEOUT`, `ATENDIMENTO_MENSAGEM_FALLBACK` |
| Both services | `SERVER_ADDRESS`, `LOG_FORMAT` |

## Prerequisites
- Java 21
- Docker running
- An OpenAI API key (usage is billed by OpenAI)

## How to run
Run everything from the repository root. On Linux and macOS, run `chmod +x mvnw` first.

**1. Clone and create the `.env`**
```bash
git clone https://github.com/samuelmsilva2v/coti-ai-atendimento.git
cd coti-ai-atendimento
cp .env.example .env
```
Fill in `OPENAI_API_KEY`, `POSTGRES_PASSWORD` and `ADMIN_API_TOKEN`. The `.env` file is in `.gitignore`.

**2. Start the database**
```bash
docker compose -f infra/docker-compose.yml --env-file .env up -d
```

**3. Load the `.env` in each terminal used in steps 4 and 5**

Spring Boot does not read the file on its own.
```bash
# Bash
set -a; source .env; set +a
```
```powershell
# PowerShell
Get-Content .env | Where-Object { $_ -match '^\w+=' } | ForEach-Object { $name, $value = $_ -split '=', 2; Set-Item "env:$name" $value }
```

**4. Start `api-conhecimento`** (Flyway migrations run on startup)
```bash
./mvnw -pl api-conhecimento spring-boot:run
```

**5. In another terminal, start `api-atendimentos`**
```bash
./mvnw -pl api-atendimentos spring-boot:run
```

**6.** Register some content and then ask a question, using the examples above (the `curl` commands are for Bash) or Swagger.

## Tests
```bash
./mvnw verify
```
Runs the unit, architecture, contract and integration tests of both services. Docker must be running, because `api-conhecimento` uses Testcontainers. OpenAI is not called: the models are replaced by test versions.

Without Docker, `./mvnw test` runs only the non-integration tests.

## Documentation
The project was built from specifications, in [`specs/`](specs/) (in Portuguese):
- [Requirements](specs/02-requirements.md)
- [Architecture and decisions](specs/03-architecture.md)
- [REST and MCP contracts](specs/06-api-contracts.md)
- [Test plan](specs/07-test-plan.md)

The rules for coding agents are in [`AGENTS.md`](AGENTS.md).
