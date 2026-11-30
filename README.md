# Kotoro

> Produce, evolve, conquer! Improve yourself with kotoro, create study sprints, and optimize your development.

Kotoro é uma ferramenta de produtividade com o objetivo de facilitar a organização da rotina diária de estudos, o acompanhamento do desenvolvimento do estudante e a evolução guiada por métricas de desempenho.

Com Kotoro, você poderá adicionar matérias de qualquer área do conhecimento, criar sprints diárias com blocos formados pelas matérias, implementar metas e acompanhar suas conquistas acadêmicas.

## Funcionalidades

- Gerenciamento de matérias
- Montagem de sprints diárias
- Modo de estudo em tempo real
- Gerenciamento de metas
- Acompanhamento de métricas

## Sprints

As sprints são modelos de execução de uma coletânea de blocos de matérias selecionadas pelo estudante.

Nesse caso, o estudante pode fragmentar seu dia de estudos e seus ciclos de estudo por matéria em sprints.

Para exemplificar melhor, imagine que sou um estudante de vestibular. No meu dia atual de estudos, de acordo com meu cronograma, selecionei álgebra, filosofia, cinemática, matemática básica e sociologia.

Para cada matéria, no meu ritmo atual, geralmente separo de 50 minutos a 1 hora por ciclo de aprendizado e organizo a ordem por sinergia entre as matérias ou grau de esforço.

Isso é muito difícil de administrar sem uma plataforma específica. Por isso, Kotoro separa essa rotina em sprints para que o estudante competitivo gerencie e organize seus estudos por meio de um painel de visualização.

O estudante terá blocos de sprint com ciclos de matérias que ele irá selecionar.

Tecnicamente, cada sprint representa o planejamento de um único dia. A sprint possui uma sequência ordenada de blocos, cada bloco referencia uma matéria e pode conter uma lista de tarefas. A execução acontece em ciclos de estudo, e uma mesma sprint pode ser executada em vários ciclos.

Os ciclos podem ser executados em três modos de execução.

### Modo de execução por bloco de matéria

Executa um ciclo associado a um bloco completo da sprint. O tempo é contabilizado para a matéria correspondente ao bloco.

### Modo de execução por tarefa individual

Executa um ciclo associado a uma única tarefa de um bloco.

### Modo de execução de múltiplas tarefas

Executa um ciclo com várias tarefas previamente selecionadas. Cada tarefa pode ser concluída separadamente durante a execução.

## Acompanhamento de desempenho

Quando a sprint finaliza, é aí que a magia acontece.

Os panoramas e dados da execução realizada serão capturados pelo Kotoro e colocados em um painel de visualização para que o estudante possa diagnosticar seu desempenho.

O backend registra os estados e horários relevantes dos ciclos, como início, término e tempo transcorrido. A interface pode atualizar visualmente o cronômetro a partir do horário inicial, sem enviar uma requisição ao servidor a cada segundo. As métricas serão atualizadas de forma assíncrona, admitindo consistência eventual entre a execução da sprint e sua apresentação no painel.

![Visualização das sprints](./docs/assets/kotoro-sprints.png)

## Escopo da primeira entrega

A primeira entrega apresenta um protótipo single-node da API do Kotoro. O escopo implementado concentra-se no módulo de matérias e na demonstração de concorrência local por meio da importação em lote.

### Funcionalidades incluídas

- cadastro individual de matérias;
- listagem de matérias não removidas;
- atualização parcial de nome e cor;
- remoção lógica por meio de `deleted_at`;
- importação em lote de até 100 matérias;
- validação de nome e cor;
- cancelamento propagado por `context.Context`;
- encerramento gracioso da aplicação;
- persistência em PostgreSQL.

### Funcionalidades planejadas para as próximas entregas

- criação e planejamento de sprints diárias;
- blocos de matérias e tarefas;
- ciclos livres e temporizados;
- modos de execução por bloco, tarefa individual e múltiplas tarefas;
- metas, calendário e streak;
- processamento de métricas;
- Transactional Outbox;
- RabbitMQ e consumidores assíncronos.

## Arquitetura da primeira entrega

A primeira entrega utiliza uma aplicação single-node organizada em camadas. A API, as regras de negócio e o mecanismo de concorrência são executados em um único processo Go.

```mermaid
flowchart TD
    Client["Postman ou cliente HTTP"]

    subgraph API["Kotoro API — único processo Go"]
        HTTP["net/http — REST e JSON"]
        Handler["Handlers"]
        Service["Services"]
        Repository["Repositories"]
        Pool["Worker pool de importação"]
    end

    DB[("PostgreSQL")]

    Client -->|"HTTP/JSON"| HTTP
    HTTP --> Handler
    Handler --> Service
    Service --> Repository
    Service --> Pool
    Pool --> Repository
    Repository -->|"SQL"| DB
```

### Responsabilidades das camadas

| Camada | Responsabilidade |
| --- | --- |
| Handler | Receber requisições HTTP, decodificar JSON, validar o formato básico e traduzir resultados para códigos HTTP |
| Service | Aplicar regras de negócio e coordenar casos de uso, incluindo a importação concorrente |
| Repository | Executar consultas SQL e traduzir resultados de persistência |
| PostgreSQL | Manter os dados e garantir restrições de integridade |

As interfaces são declaradas próximas da camada que as consome. O service depende de um contrato de repository, enquanto o handler depende de um contrato de service. Essa separação permite substituir dependências por fakes durante os testes sem criar abstrações globais desnecessárias.

## Arquitetura-alvo

A arquitetura-alvo do Kotoro é orientada a eventos. Ela representa a evolução planejada para as próximas entregas e não deve ser confundida com o protótipo single-node atual.

```mermaid
flowchart TD
    Frontend["Frontend Vite"]
    API["Kotoro API"]
    DB[("PostgreSQL<br/>domínio e outbox")]
    Relay["Outbox Relay"]
    Rabbit["RabbitMQ<br/>topic exchange"]
    Analytics["Kotoro Analytics"]
    ReadModel[("Modelo de leitura analítico")]

    Frontend -->|"HTTPS/REST/JSON"| API
    API -->|"Transação: domínio + evento"| DB
    Relay -->|"Busca eventos pendentes"| DB
    Relay -->|"AMQP 0-9-1"| Rabbit
    Rabbit -->|"Eventos de estudo"| Analytics
    Analytics --> ReadModel
    API -->|"Consulta métricas"| ReadModel
```

Na arquitetura-alvo, a API não publica diretamente no RabbitMQ. A alteração do domínio e o evento correspondente serão gravados na mesma transação do PostgreSQL. O Outbox Relay buscará os eventos pendentes, publicará no RabbitMQ e somente os marcará como publicados após receber a confirmação do broker.

O dashboard não consumirá mensagens do RabbitMQ diretamente. O Kotoro Analytics será o consumidor responsável por processar os eventos e atualizar um modelo de leitura. O frontend continuará consultando dados por meio da API HTTP.

Eventos planejados incluem:

```text
study_cycle.finished
block_task.completed
sprint.finished
sprint.abandoned
goal.completed
```

As métricas serão atualizadas com consistência eventual. Isso significa que a confirmação de uma ação de estudo pode ocorrer antes de sua projeção aparecer no painel.

## Escolhas tecnológicas

| Tecnologia | Utilização | Justificativa |
| --- | --- | --- |
| Go | Implementação da API e dos workers | Possui suporte nativo a concorrência, tipagem estática e compilação para um único binário |
| `net/http` | Servidor e roteamento HTTP | Permite estudar os fundamentos do protocolo e os recursos atuais da biblioteca padrão |
| PostgreSQL | Persistência principal | Oferece transações, restrições, índices e integridade referencial |
| `sqlx` | Acesso ao PostgreSQL | Mantém as consultas SQL explícitas e reduz o código de mapeamento sem introduzir um ORM |
| `pgx` | Driver PostgreSQL | Integra a aplicação Go ao PostgreSQL |
| Goose | Versionamento do banco | Mantém migrations reproduzíveis e reversíveis |
| RabbitMQ | Broker planejado | Permite estudar AMQP, exchanges, filas, routing keys, acknowledgements, retries e dead-letter queues |
| Docker Compose | Ambiente local planejado | Reproduz as dependências de infraestrutura utilizadas pela equipe |

## Protocolos e tratamento de dados

| Comunicação | Protocolo ou formato | Tratamento |
| --- | --- | --- |
| Cliente para API | HTTP/REST e JSON | Validação estrutural no handler e regras de negócio no service |
| API para PostgreSQL | SQL por `sqlx`/`pgx` | Queries parametrizadas, contexto e transações quando necessárias |
| Concorrência dentro da API | Goroutines e channels | Worker pool limitado, sincronização e cancelamento |
| Outbox Relay para RabbitMQ | AMQP 0-9-1 | Publicação futura com publisher confirms |
| RabbitMQ para consumidores | AMQP 0-9-1 | Ack manual, retry, dead-letter queue e idempotência planejados |
| Frontend para métricas | HTTP/REST e JSON | O frontend não acessa diretamente o broker |

### Tratamento de falhas da arquitetura-alvo

| Falha | Comportamento esperado |
| --- | --- |
| Requisição não chegou à API | O backend não possui o dado; uma sincronização offline exigiria persistência local no frontend |
| API persistiu, mas o RabbitMQ está indisponível | O evento permanece na outbox para nova tentativa |
| Relay publicou, mas não recebeu confirmação | A publicação poderá ser repetida e o consumidor deverá ser idempotente |
| Consumidor falhou antes do ack | A mensagem poderá ser reenfileirada |
| Evento falhou repetidamente | O evento será direcionado para uma dead-letter queue |
| Evento foi entregue mais de uma vez | O consumidor verificará o identificador do evento antes de aplicar novamente o efeito |

## Entrega 1: single-node com concorrência local

Para essa entrega, optamos por utilizar concorrência nas importações em lote de matérias.

Nesse caso, se o estudante, ao ter seu primeiro acesso, quiser realizar a adição de múltiplas matérias, em vez de adicionar uma por uma utilizando:

```http
POST /subjects
```

ele poderá utilizar:

```http
POST /subjects/import
Content-Type: application/json
```

Exemplo de requisição:

```json
{
  "subjects": [
    {
      "name": "Matemática",
      "color": "blue"
    },
    {
      "name": "Filosofia",
      "color": "purple"
    },
    {
      "name": "Cinemática",
      "color": "green"
    }
  ]
}
```

O endpoint aceita lotes de até 100 matérias. O service transforma cada item em um trabalho identificado por seu índice original e distribui os trabalhos entre uma quantidade limitada de workers.

```mermaid
flowchart LR
    Request["Lista de matérias"]
    Jobs["Channel de jobs"]
    Workers["4 workers"]
    Results["Channel de resultados"]
    Response["Resposta ordenada"]

    Request --> Jobs
    Jobs --> Workers
    Workers --> Results
    Results --> Response
```

O processamento utiliza:

- uma goroutine produtora para enviar os trabalhos;
- quatro workers executados como goroutines;
- um channel de trabalhos;
- um channel de resultados;
- `sync.WaitGroup` para aguardar o encerramento dos workers;
- `context.Context` para propagação de cancelamento;
- índice original para reconstruir a ordem da resposta.

O limite inicial de quatro workers foi escolhido para demonstrar paralelismo controlado e evitar a criação indiscriminada de goroutines. Esse número não é uma regra universal e deverá permanecer inferior ao limite de conexões disponíveis no PostgreSQL. Em uma evolução posterior, ele poderá ser configurado por variável de ambiente e ajustado com base em testes de carga.

### Riscos de concorrência e sincronização

| Risco identificado | Mitigação |
| --- | --- |
| Criar uma goroutine para cada matéria | Quantidade fixa de workers |
| Saturar o pool de conexões do banco | Limite de workers compatível com `DB_MAX_OPEN_CONNS` |
| Goroutines permanecerem bloqueadas após cancelamento | Producer e workers observam `ctx.Done()` |
| Fechar um channel enquanto ainda existem envios | Cada channel é fechado somente pela goroutine responsável pelo seu ciclo de vida |
| Encerrar a coleta antes dos workers | `sync.WaitGroup` encerra o channel de resultados somente após todos os workers terminarem |
| Resultados chegarem fora de ordem | Cada job transporta o índice original e a resposta é reorganizada por esse índice |
| Duas requisições criarem a mesma matéria | A integridade deve ser garantida por normalização e restrição de unicidade no PostgreSQL |
| Encerramento da aplicação com trabalho em andamento | Graceful shutdown e cancelamento por contexto |

O race detector do Go identifica acessos concorrentes indevidos à memória do processo, mas não detecta conflitos lógicos no PostgreSQL. Por isso, testes com `go test -race` não substituem índices, constraints e transações no banco.

## Graceful shutdown

A aplicação inicia o servidor HTTP em uma goroutine e aguarda, por meio de `select`, um sinal do sistema operacional ou um erro inesperado do servidor. Ao receber `SIGINT` ou `SIGTERM`, deixa de aceitar novas conexões e concede um prazo para que as requisições em andamento sejam finalizadas.

Os contextos de inicialização e encerramento possuem responsabilidades diferentes:

- o contexto de inicialização limita o tempo permitido para estabelecer a conexão com o PostgreSQL;
- o contexto de shutdown limita o tempo concedido ao encerramento do servidor;
- o contexto da requisição é propagado entre handler, service, repository e workers.

Após o encerramento do servidor, a conexão com o banco é fechada. Caso o prazo do graceful shutdown seja excedido, a aplicação força o fechamento e retorna o erro correspondente.

## Endpoints da primeira entrega

| Método | Rota | Responsabilidade |
| --- | --- | --- |
| `GET` | `/healthz` | Verificar se a aplicação está respondendo |
| `POST` | `/subjects` | Criar uma matéria |
| `GET` | `/subjects` | Listar matérias não removidas |
| `PATCH` | `/subjects/{id}` | Atualizar parcialmente uma matéria |
| `DELETE` | `/subjects/{id}` | Realizar a remoção lógica de uma matéria |
| `POST` | `/subjects/import` | Importar matérias usando concorrência local controlada |


## Execução local

Variáveis mínimas de ambiente:

Pode ser visualizada no env.example 

ou

```env
DATABASE_URL=postgres://kotoro_admin:senha@localhost:5432/kotoro_db?sslmode=disable

POSTGRES_DB=nome
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

DB_MAX_OPEN_CONNS=100
DB_MAX_IDLE_CONNS=500
DB_CONN_MAX_LIFETIME=50m
DB_CONN_MAX_IDLE_TIME=50m

GOOSE_DRIVER=postgres
GOOSE_DBSTRING=postgres://admin:admin@localhost:5432/admin_db
GOOSE_MIGRATION_DIR=./migrations
```

Fluxo de inicialização:

1. iniciar o PostgreSQL;
2. configurar as variáveis de ambiente;
3. executar as migrations do Goose;
4. iniciar a API;
5. verificar `GET /healthz`;
6. executar os testes do endpoint individual e da importação em lote.

> As credenciais apresentadas acima são somente ilustrativas. Senhas reais não devem ser versionadas no repositório.

## Estratégia de verificação da primeira entrega

A primeira entrega será verificada por meio da execução do ambiente com Docker Compose e de requisições reais enviadas à API pelo Postman ou `curl`. A demonstração deverá validar os endpoints do módulo de matérias, a persistência no PostgreSQL, a concorrência local da importação em lote e o graceful shutdown.

### Inicialização do ambiente

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f api
```

O nome `api` deve ser substituído caso o serviço possua outro nome no arquivo `compose.yaml`.

O comando `docker compose ps` deverá mostrar a API e o PostgreSQL em execução. Os logs da API deverão confirmar a conexão com o banco e a inicialização do servidor HTTP.

### Verificação dos endpoints

| Caso | Requisição | Resultado esperado |
| --- | --- | --- |
| Health check | `GET /health` ou `GET /healthz` | `200 OK` (`"Healthy!"`) |
| Cadastro individual | `POST /subjects` | `201 Created` |
| Listagem | `GET /subjects` | `200 OK` e matéria cadastrada |
| Atualização válida | `PATCH /subjects/{id}` | `200 OK` |
| Identificador inválido | `PATCH /subjects/id-invalido` | `400 Bad Request` |
| Remoção lógica | `DELETE /subjects/{id}` | `204 No Content` |
| Importação válida | `POST /subjects/import` | `200 OK` e contadores coerentes |
| Lote vazio | `POST /subjects/import` | `400 Bad Request` |
| Lote acima de 100 itens | `POST /subjects/import` | `400 Bad Request` |
| Lote parcialmente inválido | `POST /subjects/import` | Resultado individual para cada matéria |

Exemplo de verificação do health check:

```bash
curl -i http://localhost:8080/healthz
```

Exemplo de cadastro individual:

```bash
curl -i -X POST http://localhost:8080/subjects \
  -H "Content-Type: application/json" \
  -d '{"name":"Matemática","color":"blue"}'
```

Exemplo de importação utilizando um arquivo com o corpo da requisição:

```bash
curl -i -X POST http://localhost:8080/subjects/import \
  -H "Content-Type: application/json" \
  --data-binary @docs/examples/subjects-import-80.json
```

### Verificação da concorrência local

Durante a importação, os logs deverão identificar o worker e o item processado. A presença de diferentes identificadores de worker processando índices do mesmo lote demonstra a distribuição dos trabalhos entre as goroutines.

Exemplo de logs esperados:

```text
worker processing subject worker_id=0 index=0 name=Matemática
worker processing subject worker_id=2 index=2 name=Filosofia
worker processing subject worker_id=1 index=1 name=Sociologia
worker processing subject worker_id=3 index=3 name=Física
```

Além da utilização dos quatro workers, deverão ser verificados:

- retorno de um resultado para cada item recebido;
- preservação da ordem original por meio do índice do job;
- contadores `created` e `failed` coerentes;
- continuidade do processamento quando somente um item possuir erro;
- ausência de bloqueio ao finalizar todos os jobs.

Essa demonstração permite visualizar a concorrência local, mas os logs não garantem, isoladamente, a ausência de data races. O uso futuro do race detector permanece recomendado como uma verificação complementar.

### Verificação do graceful shutdown

Com uma requisição em andamento, o serviço da API deverá ser encerrado com:

```bash
docker compose stop -t 30 api
```

O Docker Compose enviará um sinal de encerramento ao processo e aguardará até 30 segundos antes de forçar sua interrupção. Esse prazo deve ser superior aos 25 segundos concedidos pelo contexto de shutdown da aplicação.

Os logs deverão mostrar o recebimento do sinal, a tentativa de conclusão das requisições em andamento e o encerramento do servidor dentro do prazo configurado.

Após a demonstração, o ambiente poderá ser removido com:

```bash
docker compose down
```

Os resultados poderão ser demonstrados ao vivo ou registrados por capturas do Postman e dos logs do Docker. Não devem ser declarados cenários aprovados sem executar as requisições na mesma versão da aplicação apresentada.

## Decisões arquiteturais

### Decisões aceitas

| Decisão | Justificativa |
| --- | --- |
| Monólito modular na primeira entrega | Mantém o escopo compatível com o protótipo single-node e reduz complexidade operacional |
| Desenvolvimento por histórias verticais | Permite concluir handler, service, repository e testes de cada funcionalidade antes de avançar |
| Worker pool limitado | Demonstra concorrência sem criar goroutines ilimitadas nem saturar o banco |
| PostgreSQL como fonte de verdade | Os dados exigem integridade, transações e relacionamentos |
| Soft delete para matérias | Preserva referências e histórico futuro das sprints |
| RabbitMQ na arquitetura-alvo | Permite estudar exchanges, filas, routing keys, acknowledgements, retries e DLQ |
| Transactional Outbox | Evita a inconsistência entre confirmar a transação no banco e falhar ao publicar o evento |
| Kotoro Analytics como consumidor futuro | Separa o processamento assíncrono das requisições principais da API |
| Cronômetro baseado em timestamps | Evita manter uma goroutine permanente para cada usuário e permite recuperação após reinício |

### Decisões rejeitadas ou adiadas

| Decisão | Motivo |
| --- | --- |
| Iniciar o projeto com vários microserviços | Aumentaria a complexidade antes da estabilização do domínio |
| Utilizar GKE no MVP | Não há volume nem requisitos operacionais que justifiquem um cluster Kubernetes |
| Publicar diretamente da API no broker | Poderia confirmar o banco e perder o evento em uma falha de publicação |
| Fazer o dashboard consumir RabbitMQ | O navegador deve acessar dados por HTTP; o broker é uma infraestrutura interna |
| Criar uma goroutine para cada matéria importada | Poderia produzir concorrência sem limite e saturar o banco |
| Manter uma goroutine para cada cronômetro | O estado seria perdido em reinicializações e dificultaria a execução distribuída |
| Publicar dados somente ao finalizar a sprint | Perderia informações de ciclos concluídos, abandono e progresso parcial |
| Implementar multi-tenancy na primeira entrega | Autenticação e isolamento de usuários não são necessários para validar inicialmente o domínio |
| Utilizar Google Pub/Sub nesta etapa | É economicamente adequado para a GCP, mas RabbitMQ oferece mais exposição acadêmica aos mecanismos internos de mensageria |

## Uso de inteligência artificial

A inteligência artificial foi utilizada como ferramenta de apoio para revisão de conceitos, questionamento de decisões e identificação de riscos. As decisões foram discutidas e adaptadas ao domínio do Kotoro; a ferramenta não substituiu a implementação nem o domínio do código pela equipe.

### Prompts relevantes, em ordem cronológica

1. > Quero fazer em dois dias ou uma semana um projeto backend para treinar meus conhecimentos em API REST, banco de dados e Golang com `net/http` e `sqlx`. Um projeto que tenha um planejador de sprints, com matérias para estudo, tarefas por matéria cadastrada na sprint, armazenamento de conjuntos de estudos, calendário, painel de metas e módulo de exercícios. Quero utilizar esse projeto para treinar fundamentos como concorrência, banco de dados, escrita de código e cache. Acha viável o tempo?

2. > Teria que ser multi-tenant?

3. > Devo fazer o backend inteiro primeiro ou intervalar, por história, o backend e o frontend?

4. > Para instalar o `sqlx` e integrar ao Goose, me ensine, faça provocações para melhorar a infraestrutura de configuração e explique os conceitos.

5. > Quero aplicar o graceful shutdown no Kotoro. Porém, ainda existem conceitos que não domino em concorrência em Golang e quero que explique comigo, passo a passo, de acordo com o conteúdo de concorrência, para eu entender as tomadas de decisão e aprender.

6. > A questão agora é adaptar a `main` para inicializar database, rotas e outras configurações do projeto. Como devo fragmentar funções de inicialização, database, agrupamentos de endpoints, controllers, helpers, services, repository e models?

7. > Uma dúvida: existem dois contextos na aplicação, o do banco e o do shutdown. O do shutdown não deveria ser o mesmo do banco?

8. > Migration feita. Esse projeto é recomendado fazer em arquitetura em camadas ou hexagonal? Ou alguma outra? Levante requisitos e vamos discutir, levando em consideração patterns para a linguagem, meu nível de maturidade e o projeto.

9. > Devo fazer os testes em quais camadas? Todas as camadas devem ter testes mesmo?

10. > Para testes de integração no repository, devo para cada teste estruturar um setup de teste? Existe alguma estratégia mais otimizada para realizar esse setup?

11. > Me ensine a estruturar o handler, quais patterns são necessários para aprender, o fluxo de codificação com a biblioteca `net/http` e padrões de teste. Use exemplos práticos.

12. > Nesse projeto, a primeira entrega exige arquitetura e pelo menos uma funcionalidade sem interface com algum padrão de concorrência. Já estou finalizando `subjects`, mas creio que não existe concorrência ainda. Qual funcionalidade do Kotoro pode complementar esse requisito ou existe alguma maneira de tornar `subjects` concorrente?

13. > Os quatro workers são goroutines? Por que manter um número fixo e por que quatro especificamente?

14. > Explique cada trecho desse código do `CreateBatch` e por que a tomada de decisão.

15. > Outbox Publisher não interage com a API, somente com o RabbitMQ? Kotoro Analytics é um microserviço?

16. > Outbox Relay deve estar inicialmente junto à Kotoro API? Pub/Sub é mais recomendado que a fila de eventos do RabbitMQ e ainda mantém a arquitetura orientada a eventos?

17. > Do ponto de vista de mercado, Pub/Sub não é mais indicado quando se tem múltiplos leitores dos eventos? Creio que a fila RabbitMQ daria uma consistência maior, além de somar mais ao meu currículo.

### Influência dos prompts nas decisões

| Tema discutido | Resultado adotado |
| --- | --- |
| Prazo e escopo | Projeto dividido em MVP e evoluções posteriores |
| Multi-tenancy | Adiado até a introdução de autenticação e usuários |
| Fluxo de desenvolvimento | Implementação por histórias verticais, começando por `subjects` |
| Configuração | Conexão com banco isolada, pool configurável e migrations com Goose |
| Concorrência | Graceful shutdown e worker pool limitado no import de matérias |
| Arquitetura interna | Camadas simples organizadas por domínio, evitando hexagonal completa no início |
| Testes | Service e handler com fakes; repository com integração real |
| Sistema distribuído | Evolução futura com outbox, RabbitMQ e consumidor analítico |
| Consistência | Uso futuro de publisher confirms, ack manual, idempotência, retry e DLQ |
| Cronômetros | Persistência por timestamps em vez de goroutines permanentes |

### Uso de inteligência artificial na Entrega 2

Na Entrega 2, a inteligência artificial foi usada como copiloto para discutir alternativas arquiteturais, revisar riscos de concorrência, acelerar testes/documentação e depurar integrações ponta a ponta entre `kotoro-api`, `outbox-relay`, `kotoro-analytics` e `kotoro-web`. O desenvolvedor definiu contratos, avaliou trade-offs, executou experimentos reais e revisou cada alteração.

#### Prompts relevantes da Entrega 2, em ordem cronológica

1. > Como integrar `Play`, `Pause`, `Resume` e `Stop` em `study-cycles` mantendo a arquitetura em camadas e garantindo a emissão do evento na outbox na mesma transação apenas para ciclos finalizados?
2. > Por que a interface `OutboxWriter` deve receber `*sqlx.Tx` do repositório de domínio em vez de abrir sua própria transação?
3. > Como mapear todas as tabelas do banco no `dbdiagram` e estruturar a migration `prepare_outbox_relay` com `locked_until` e índices parciais adequados às consultas de polling?
4. > Por que `locked_at` sozinho não basta para recuperar trabalho abandonado e por que índices parciais em `pending` e `processing` superam um índice geral por `status`?
5. > Como garantir que múltiplas instâncias do `outbox-relay` não reivindiquem o mesmo lote (`FOR UPDATE SKIP LOCKED`) e que um worker lento não sobrescreva um evento já recuperado por outra réplica (`ErrLeaseLost`)?
6. > Por que não manter a transação de `ClaimBatch` aberta enquanto o RabbitMQ confirma a publicação e por que usar um canal AMQP exclusivo por worker em vez de compartilhar um único canal com `sync.Mutex`?
7. > Como implementar o `outbox-relay` preservando os contratos `Store` e `Publisher`, validando a janela mínima de lease em ondas e garantindo backpressure via `FreeCapacity()`, backoff exponencial com jitter, `mandatory=true` e `Publisher Confirms`?
8. > Como separar o serviço de leitura analítica (`analytics-consumer`, `analytics-api` e `postgres-analytics`) seguindo CQRS com migrations Alembic, idempotência via `processed_events`, lock consultivo por usuário (`pg_advisory_xact_lock`) e testes end-to-end contra RabbitMQ e PostgreSQL?
9. > Como medir de forma reproduzível o ganho do paralelismo no `outbox-relay` (`1`, `2`, `4` e `8` workers) e por que o ganho estabiliza entre `4` e `8` workers ou quando `OUTBOX_JOB_BUFFER == OUTBOX_BATCH_SIZE`?
10. > Como auditar o `README.md` e os scripts contra o código real para remover benchmarks não medidos, corrigir as variáveis `RELAY_*` para `OUTBOX_*`, ajustar `./scripts/demo_outbox.sh` com 2 blocos e registrar limitações conhecidas?
11. > Por que as métricas projetadas não estavam aparecendo no frontend, por que `analytics-migrations` encerra com `Exited (0)`, por que as sprints expiravam às 21h no horário de Brasília e por que o contador ficava dessincronizado após a meia-noite?

#### Decisões e rastreabilidade da Entrega 2

| Etapa | Problema discutido | Sugestão / Contribuição da IA | Decisão do desenvolvedor e verificação | Situação | Evidência |
| --- | --- | --- | --- | --- | --- |
| Fronteira transacional | Como evitar perda de evento se o RabbitMQ estiver fora no `Stop`? | Gravar domínio e `outbox_events` na mesma `*sqlx.Tx` em `StudyCycleService.Stop` | A API não publica no broker durante a requisição HTTP; apenas ciclos com `status = finalizado` geram evento | aceita | [`internal/study-cycles/service.go`](./internal/study-cycles/service.go), [`internal/outbox/repository.go`](./internal/outbox/repository.go) |
| Lease e índices parciais | Como recuperar eventos presos sem degradar leitura com histórico `published`? | Substituir índices gerais por `locked_until` + índices parciais para `pending` e `processing` | Migration validada com reversão (`Up`/`Down`/`Up`); `ClaimBatch` e índice compartilham a mesma ordenação | adaptada | [`migrations/20261117121857_prepare_outbox_relay.sql`](./migrations/20261117121857_prepare_outbox_relay.sql) |
| Claim e Fencing | Como coordenar múltiplas réplicas e barrar workers lentos? | `FOR UPDATE SKIP LOCKED` com commit antes de I/O de rede e `WHERE locked_by = $x` | Transações curtas; worker atrasado recebe `ErrLeaseLost` sem sobrescrever nova posse | aceita | [`internal/outbox/relay_store.go`](./internal/outbox/relay_store.go), [`internal/outbox/relay_store_test.go`](./internal/outbox/relay_store_test.go) |
| Canais AMQP no Relay | Compartilhar 1 canal com mutex vs 1 canal por worker? | Criar um `RabbitMQPublisher` e `*amqp091.Channel` exclusivo por worker em modo `Confirm` | Evita contenção de mutex e mistura de confirms concorrentes; sucesso apenas após `ACK` e sem `basic.return` | adaptada | [`internal/messaging/rabbitmq/publisher.go`](./internal/messaging/rabbitmq/publisher.go), [`cmd/outbox-relay/main.go`](./cmd/outbox-relay/main.go) |
| Consumidor Analytics (CQRS) | Como ler métricas sem competir com o banco transacional e sem duplicar eventos? | Serviço `kotoro_analytics` separado (`analytics-consumer` + `analytics-api` + `postgres-analytics`) com `processed_events` e `pg_advisory_xact_lock` | Adotado read-model próprio alimentado por RabbitMQ com `ACK` somente após `COMMIT` e tolerância a eventos fora de ordem | aceita | [`analytics/`](./analytics/), [`analytics/src/kotoro_analytics/infrastructure/database/projections.py`](./analytics/src/kotoro_analytics/infrastructure/database/projections.py) |
| Integração UI e CORS | Por que as métricas projetadas não apareciam no `kotoro-web`? | Diagnosticou ausência de chamadas a `:8001` na UI, falta de `CORSMiddleware` na `analytics-api` e `useMemo` congelando o dia na virada da meia-noite | Adicionado `CORSMiddleware` em FastAPI, conectado `useAnalyticsSummaryQuery` ao `UserGeneralMetricsCard`/`AppShell` e removido `useMemo` | aceita | [`analytics/src/kotoro_analytics/api/main.py`](./analytics/src/kotoro_analytics/api/main.py), [`analytics/tests/api/test_cors.py`](./analytics/tests/api/test_cors.py) |
| Fuso horário nas Sprints | Por que sprints do dia bloqueavam às 21h BRT (`00:00 UTC`)? | Embutir `_ "time/tzdata"`, configurar `TZ=America/Sao_Paulo` e comparar dia civil armazenado contra dia local em `IsPastDateAt` | Impede conversão indevida de colunas `DATE` em UTC para o dia anterior ou expiração precoce às 21h | aceita | [`cmd/api/main.go`](./cmd/api/main.go), [`internal/sprint/service.go`](./internal/sprint/service.go), [`internal/sprint/service_test.go`](./internal/sprint/service_test.go) |
| Benchmarks e Script de Demo | Como evitar números fictícios e falhas na demo ao vivo? | Executar benchmark real contra `./cmd/outbox-relay` e ajustar `./scripts/demo_outbox.sh` com 2 blocos + polling até `analytics-api` | Números antigos não medidos (`482 ms`, `1.840 ms`) foram rejeitados e substituídos por medições reproduzíveis | adaptada | [Avaliação de desempenho](#11-paralelismo-e-desempenho), [`scripts/demo_outbox.sh`](./scripts/demo_outbox.sh) |

#### Sugestões rejeitadas ou adiadas

| Alternativa avaliada | Decisão | Justificativa |
| --- | --- | --- |
| Publicar no RabbitMQ diretamente dentro do handler HTTP | rejeitada | Reintroduz *dual-write* e acopla latência/disponibilidade da API ao broker |
| Usar índice geral por `status` na `outbox_events` | rejeitada | Eventos `published` inflariam o índice operacional de polling |
| Compartilhar um único canal AMQP entre goroutines | rejeitada | Risco de *data race* e serialização artificial das confirmações no `amqp091-go` |
| Reconexão AMQP complexa em runtime no `outbox-relay` e DLQ completa | adiada | Mantido modelo explícito de falha/reinício no relay (`Status = 'failed'` no Postgres); já o `analytics-consumer` usa `connect_robust` |
| Manter estimativas no README sem script executado | rejeitada | Substituído integralmente por medições reais de `200` eventos (Experimentos A e B) |

## Autenticação e Multi-tenancy (`auth`)

A API conta com um módulo completo de autenticação e isolamento de dados por usuário (*multi-tenancy* lógico).

### Modelo de Segurança

- **Hashing de Senha**: Senhas são processadas de forma irreversível utilizando `bcrypt` com custo computacional seguro (custo 12).
- **Tokens JWT**: Sessões *stateless* via tokens assinados com HMAC-SHA256 (`golang-jwt/jwt/v5`), contendo `user_id`, `email` e prazo de expiração (padrão de 24 horas).
- **Middleware de Autenticação**: Valida o cabeçalho HTTP `Authorization: Bearer <token>` e injeta o identificador seguro do usuário (`uuid.UUID`) no `context.Context` de cada requisição.
- **Isolamento de Dados**:
  - Matérias (`subjects`) e sprints (`sprints`) possuem chave estrangeira `user_id` não nula referenciando `users(id)`.
  - Blocos de sprint (`sprint_block`), tarefas (`block_tasks`) e ciclos de estudo (`study_cycles`) são validados contra a posse da sprint pelo usuário autenticado, impedindo acesso indevido ou vazamento de dados entre estudantes.
  - Tentativas de acesso a recursos de outro usuário resultam em `404 Not Found` para evitar enumeração de recursos de outros usuários.

### Endpoints de Autenticação

| Método | Rota | Autenticação | Descrição |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Pública | Cadastra um novo usuário com `name`, `email` e `password` (mínimo 8 caracteres) |
| `POST` | `/auth/login` | Pública | Autentica com `email` e `password`, retornando o token JWT e dados do usuário |
| `GET` | `/auth/me` | Bearer Token | Retorna os dados do usuário autenticado a partir do token |

Exemplo de cadastro (`POST /auth/register`):

```http
POST /auth/register
Content-Type: application/json

{
  "name": "Lucas Menezes",
  "email": "lucas@example.com",
  "password": "senhaSegura123"
}
```

Resposta (`201 Created`):

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "c379a04a-8745-42d4-a7fc-2e6b7fc5ef02",
    "name": "Lucas Menezes",
    "email": "lucas@example.com",
    "created_at": "2026-11-04T12:00:00Z",
    "updated_at": "2026-11-04T12:00:00Z"
  }
}
```

Exemplo de login (`POST /auth/login`):

```http
POST /auth/login
Content-Type: application/json

{
  "email": "lucas@example.com",
  "password": "senhaSegura123"
}
```

Para acessar qualquer endpoint protegido da aplicação, inclua o cabeçalho:

```http
Authorization: Bearer <token>
```

---

## Execução de ciclos de estudo (`study-cycles`)

A fase de execução de uma sprint ocorre por meio de ciclos de estudo (`study_cycles`), que controlam o tempo efetivamente estudado em cada bloco ou conjunto de tarefas sem manter goroutines ou timers em memória por sessão.

### Máquina de estados do ciclo

Status possíveis (`status`):

- `em_andamento`
- `pausado`
- `finalizado`
- `cancelado`

Motivos terminais de encerramento (`cycle_stop_reason`):

- `concluido` → `finalizado`
- `tempo_esgotado` → `finalizado`
- `cancelado` → `cancelado`

```mermaid
stateDiagram-v2
    [*] --> em_andamento: Play
    em_andamento --> pausado: Pause
    pausado --> em_andamento: Resume
    em_andamento --> finalizado: Stop (concluido | tempo_esgotado)
    pausado --> finalizado: Stop (concluido | tempo_esgotado)
    em_andamento --> cancelado: Stop (cancelado)
    pausado --> cancelado: Stop (cancelado)
```

Pausar (`pause`) não é um motivo terminal de parada: o ciclo permanece aberto com status `pausado` para posterior retomada (`resume`) mantendo o mesmo `sequence_number`.

### Modelo de tempo

Os timestamps em UTC no PostgreSQL são a fonte de verdade:

- `started_at`: instante em que o ciclo foi iniciado pela primeira vez;
- `running_since`: início do segmento em execução atual (`null` quando pausado ou encerrado);
- `paused_at`: instante da pausa mais recente (`null` quando em execução);
- `ended_at`: instante de encerramento terminal (`finalizado` ou `cancelado`);
- `elapsed_seconds`: soma consolidada dos intervalos já executados;
- `planned_duration_seconds`: duração configurada quando `timer_type = temporizado`;
- `server_now`: horário atual do servidor retornado nas respostas HTTP para sincronização visual no frontend.

### Fronteiras transacionais e concorrência

| Operação | Estratégia de persistência e sincronização |
| --- | --- |
| `Play` | Transação curta (`BEGIN ... COMMIT`): bloqueia a sprint (`SELECT ... FOR UPDATE`), valida status `in_progress`, verifica inexistência de ciclo ativo, seleciona e bloqueia o bloco elegível por `position`, calcula `sequence_number`, insere o ciclo, associa `study_cycle_tasks` e atualiza o bloco de `pendente` para `em andamento`. Protegido também pelos índices únicos `uq_study_cycles_active_sprint` e `uq_study_cycles_sprint_sequence`. |
| `Pause` | Atualização condicional atômica (`UPDATE study_cycles ... WHERE id = $1 AND status = 'em_andamento' RETURNING ...`), consolidando `elapsed_seconds` sem abrir transação explícita. |
| `Resume` | Atualização condicional atômica (`UPDATE study_cycles ... WHERE id = $1 AND status = 'pausado' RETURNING ...`), preservando `started_at` e `elapsed_seconds`. |
| `Stop` | Transação curta (`BEGIN ... COMMIT`): bloqueia o ciclo (`FOR UPDATE`), consolida o último intervalo se estava `em_andamento`, aplica o status terminal e, quando `reason = concluido`, conclui as tarefas selecionadas (`feita`) e finaliza o bloco (`finalizado`) quando todas as tarefas ativas atingem estado terminal. |

### Endpoints de execução de ciclos

| Método | Rota | Status de sucesso | Descrição |
| --- | --- | --- | --- |
| `POST` | `/sprints/{sprintID}/study-cycles/play` | `201 Created` | Inicia um novo ciclo de estudos |
| `POST` | `/study-cycles/{cycleID}/pause` | `200 OK` | Pausa um ciclo em andamento |
| `POST` | `/study-cycles/{cycleID}/resume` | `200 OK` | Retoma um ciclo pausado |
| `POST` | `/study-cycles/{cycleID}/stop` | `200 OK` | Encerra um ciclo (`concluido`, `tempo_esgotado`, `cancelado`) |
| `GET` | `/sprints/{sprintID}/study-cycles/active` | `200 OK` / `204 No Content` | Recupera o ciclo ativo (`em_andamento` ou `pausado`) da sprint |
| `GET` | `/sprints/{sprintID}/study-cycles` | `200 OK` | Lista todos os ciclos da sprint por número de sequência |

Exemplo de recuperação de ciclo ativo (`GET /sprints/{sprintID}/study-cycles/active`):

Retorna `200 OK` com o objeto `StudyCycleResponse` quando existe um ciclo `em_andamento` ou `pausado` (incluindo `elapsed_seconds`, `running_since`, `status` e `server_now`), ou `204 No Content` com corpo vazio quando não há ciclo ativo na sprint.

Exemplo de início de ciclo (`Play`):

```http
POST /sprints/{sprintID}/study-cycles/play
Content-Type: application/json

{
  "execution_mode": "bloco_materia",
  "timer_type": "cronometro_livre",
  "planned_duration_seconds": null,
  "block_task_ids": []
}
```

Exemplo de encerramento de ciclo (`Stop`):

```http
POST /study-cycles/{cycleID}/stop
Content-Type: application/json

{
  "reason": "concluido"
}
```

---

## Integração com Canvas e Replanejamento Contínuo

Para suportar a experiência interativa do frontend (Workspace Canvas 2D e replanejamento ágil em tempo de execução):

### 1. Edição de blocos futuros durante a sprint (`in_progress`)

Quando uma sprint está em andamento (`sprint.status = 'in_progress'`):
- **Blocos pendentes (`pendente`)**: permanecem totalmente editáveis, reorganizáveis, excluíveis e podem receber novas tarefas. Isso permite replanejar a rotina sem interromper o fluxo de estudos.
- **Blocos em andamento ou finalizados (`em andamento`, `finalizado`)**: ficam protegidos contra mutações estruturais (retornando `409 Conflict`), garantindo integridade histórica e consistência métrica.

### 2. Coordenadas Espaciais no Canvas (`PUT /sprints/{sprintID}/canvas-layout`)

A tabela `sprint_blocks` armazena as coordenadas `x` e `y` (`DOUBLE PRECISION NOT NULL DEFAULT 0`) para posicionamento bidimensional livre no painel de visualização / Canvas.

O endpoint atômico de layout atualiza posições e coordenadas espaciais em lote numa única transação:

```http
PUT /sprints/{sprintID}/canvas-layout
Content-Type: application/json

{
  "items": [
    { "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "position": 1, "x": 120.5, "y": 240.0 },
    { "id": "7ca24e12-4211-4190-b1ee-1d842b11ef91", "position": 2, "x": 380.0, "y": 240.0 }
  ]
}
```

Resposta: `204 No Content`.

*Regras de validação*:
- Quando a sprint está em `creating`, qualquer bloco pode ter `position`, `x` e `y` alterados.
- Quando a sprint está em `in_progress`, coordenadas `x` e `y` podem ser ajustadas livremente em qualquer bloco no Canvas, enquanto a ordem de execução (`position`) é alterável apenas para blocos pendentes.
- A transação utiliza deslocamento temporário de posições, prevenindo colisões da constraint única `uq_sprint_blocks_sprint_position`.

### 3. Conclusão autônoma de tarefas no meio do ciclo (`mid-cycle`)

Tarefas podem ser marcadas como concluídas individualmente em tempo real durante o ciclo de estudos, sem necessidade de encerrar o timer:

```http
PATCH /sprints/{sprintID}/blocks/{blockID}/tasks/{taskID}
Content-Type: application/json

{
  "status": "feita"
}
```

- Enviar `"status": "feita"` define atomicamente `completed_at = now()`.
- Enviar `"status": "pendente"` reabre a tarefa e define `completed_at = null`.
- Esta alteração de status é permitida tanto em blocos `pendente` quanto no bloco `em andamento` ativo, permitindo riscar tarefas conforme o progresso do estudante.

---

### Integração com Transactional Outbox

A transação de `Stop` em [`internal/study-cycles/service.go`](./internal/study-cycles/service.go) delimita a fronteira atômica onde o evento `study_cycle.finished` (versão 1, contrato em [`docs/events/study_cycle.finished.v1.md`](./docs/events/study_cycle.finished.v1.md)) é gravado na tabela `outbox_events` na mesma transação SQL que finaliza o ciclo de estudos. Demais eventos previstos no contrato (como `block_task.completed` e `sprint.finished`) permanecem planejados para evoluções futuras.

---

## Entrega 2: Sistema Distribuído, Outbox Relay e Kotoro Analytics

### 1. Escopo da Entrega 2

Em relação à Entrega 1 (protótipo *single-node* focado em `subjects`), a Entrega 2 evolui o Kotoro para uma **arquitetura distribuída orientada a eventos** seguindo CQRS (separando o núcleo transacional em Go da leitura analítica em Python/FastAPI), composta por processos e bancos independentes orquestrados via Docker Compose e integrados ao frontend Web (`kotoro-web`):

| Capacidade / Componente | Classificação de estado | Evidência principal |
| --- | --- | --- |
| Infraestrutura distribuída (`api`, `outbox-relay`, `postgres`, `rabbitmq`, `postgres-analytics`, `analytics-migrations`, `analytics-consumer`, `analytics-api`) | Implementada e verificada | [`docker-compose.yml`](./docker-compose.yml), [`dockerfile`](./dockerfile), [`analytics/Dockerfile`](./analytics/Dockerfile) |
| Emissão atômica de `study_cycle.finished.v1` na tabela `outbox_events` | Implementada e verificada | [`internal/study-cycles/service.go`](./internal/study-cycles/service.go), [`internal/outbox/repository.go`](./internal/outbox/repository.go) |
| `ClaimBatch` transacional (`FOR UPDATE SKIP LOCKED`), *leases* e *fencing* por `locked_by` | Demonstrada por teste automatizado | [`internal/outbox/relay_store.go`](./internal/outbox/relay_store.go), [`internal/outbox/relay_store_test.go`](./internal/outbox/relay_store_test.go) |
| Concorrência interna do relay (`Dispatcher`, canal limitado, `WorkerPool`, *adaptive polling*) | Implementada e verificada | [`internal/outbox-relay/dispatcher.go`](./internal/outbox-relay/dispatcher.go), [`internal/outbox-relay/worker_pool.go`](./internal/outbox-relay/worker_pool.go) |
| Publicação AMQP 0-9-1 com *publisher confirms*, `mandatory=true` e mensagens persistentes | Implementada e verificada | [`internal/messaging/rabbitmq/publisher.go`](./internal/messaging/rabbitmq/publisher.go), [`internal/messaging/rabbitmq/publisher_test.go`](./internal/messaging/rabbitmq/publisher_test.go) |
| Consumidor assíncrono (`analytics-consumer`) com `ACK` manual pós-`COMMIT`, inbox idempotente (`processed_events`) e lock consultivo por usuário | Implementado e verificado | [`analytics/src/kotoro_analytics/consumer/runner.py`](./analytics/src/kotoro_analytics/consumer/runner.py), [`analytics/src/kotoro_analytics/infrastructure/database/projections.py`](./analytics/src/kotoro_analytics/infrastructure/database/projections.py) |
| API analítica de leitura (`analytics-api`, FastAPI `:8001`) com JWT compartilhado e CORS + integração no `kotoro-web` | Implementada e verificada | [`analytics/src/kotoro_analytics/api/main.py`](./analytics/src/kotoro_analytics/api/main.py), [`analytics/src/kotoro_analytics/api/routers/dashboard.py`](./analytics/src/kotoro_analytics/api/routers/dashboard.py) |
| Tolerância a falhas com queda do RabbitMQ e recuperação ponta a ponta até o `analytics-api` | Demonstrada manualmente e por teste automatizado | [`internal/outbox-relay/delivery_recovery_test.go`](./internal/outbox-relay/delivery_recovery_test.go), [`scripts/demo_outbox.sh`](./scripts/demo_outbox.sh) |
| Benchmark sequencial vs paralelo do `outbox-relay` (1, 2, 4 e 8 workers) | Demonstrada manualmente (medição real) | [Seção 11](#11-paralelismo-e-desempenho) |
| Dead-Letter Queue (DLQ) no RabbitMQ e reconexão AMQP automática no `outbox-relay` | Planejada / limitação conhecida | Falhas terminais ficam em `outbox_events` (`status = 'failed'`) e payloads inválidos no consumer são rejeitados com log |
| Demais eventos de domínio (`block_task.completed`, `sprint.finished`, `sprint.abandoned`) | Planejada / limitação conhecida | Constantes em [`internal/outbox/model.go`](./internal/outbox/model.go), sem emissores |

---

### 2. Arquitetura distribuída

```mermaid
flowchart TD
    Client["Frontend Vite (kotoro-web :5173) / Cliente HTTP"]

    subgraph API_Node["Container: api (Go ./kotoro-api :8080)"]
        HTTP["net/http + Auth JWT + CORS"]
        CycleSvc["StudyCycleService.Stop"]
    end

    subgraph DB_Node["Container: postgres (postgres:16-alpine :5432)"]
        Domain[("Tabelas de domínio<br/>users, subjects, sprints,<br/>sprint_block, block_tasks, study_cycles")]
        Outbox[("Tabela outbox_events<br/>status: pending | processing | published | failed")]
    end

    subgraph Relay_Node["Container: outbox-relay (Go ./outbox-relay)"]
        Disp["Dispatcher único<br/>Adaptive Polling + FreeCapacity()"]
        Chan["Canal limitado (chan OutboxEvent)<br/>capacidade padrão: 8"]
        Pool["WorkerPool fixo (padrão: 4 goroutines)"]
        Pub["1 RabbitMQPublisher / canal AMQP por worker"]
    end

    subgraph Broker_Node["Container: rabbitmq (rabbitmq:3.13-management-alpine :5672/:15672)"]
        Ex{{"Topic Exchange durável<br/>kotoro.domain-events"}}
        Q[("Fila durável<br/>kotoro.analytics.events")]
    end

    subgraph Analytics_Consumer_Node["Container: analytics-consumer (Python)"]
        Cons["aio_pika connect_robust (prefetch=10)<br/>ACK após COMMIT / NACK requeue"]
        Proj["Projector: pg_advisory_xact_lock(user_id)<br/>processed_events + upserts aditivos"]
    end

    subgraph Analytics_DB_Node["Container: postgres-analytics (postgres:16-alpine :5433)"]
        ReadModel[("Read Model Analítico (Alembic)<br/>processed_events, study_cycle_facts,<br/>user_daily_metrics, user_subject_metrics,<br/>sprint_summaries, user_streaks")]
    end

    subgraph Analytics_API_Node["Container: analytics-api (Python/FastAPI :8001)"]
        FastAPI["/api/v1/analytics/{summary,daily,subjects,sprints}<br/>JWT compartilhado + CORS + /healthz /readyz"]
    end

    Client -->|"1. HTTP/REST + Bearer JWT"| HTTP
    Client -->|"8. GET /api/v1/analytics/summary + JWT"| FastAPI
    HTTP --> CycleSvc
    CycleSvc -->|"2. Transação SQL atômica<br/>(domínio + outbox_events)"| DB_Node

    Disp -->|"3. ClaimBatch: FOR UPDATE SKIP LOCKED<br/>(lease de 60s)"| Outbox
    Disp -->|"4. Backpressure"| Chan
    Chan --> Pool
    Pool --> Pub
    Pub -->|"5. AMQP 0-9-1 (mandatory=true, persistent)<br/>Publisher Confirms (ACK/NACK)"| Ex
    Ex -->|"Binding: study_cycle.finished.v1"| Q
    Pool -->|"6. MarkPublished / ScheduleRetry / MarkFailed<br/>(fencing por locked_by)"| Outbox

    Q -->|"7. Consume + ACK manual pós-COMMIT"| Cons
    Cons --> Proj
    Proj -->|"Upsert transacional idempotente"| ReadModel
    FastAPI -->|"Consultas read-only por período/usuário"| ReadModel
```

#### Responsabilidades e justificativa da separação

| Serviço (`docker-compose.yml`) | Binário / Imagem | Responsabilidade | Motivo para existir separado |
| --- | --- | --- | --- |
| `api` | `./kotoro-api` (`:8080`) | Atender requisições HTTP/REST, autenticar usuários via JWT, executar regras de domínio e gravar eventos na outbox na mesma transação | Evita *dual-write* (banco comita e broker cai) e mantém latência HTTP baixa sem depender da rede/disponibilidade do RabbitMQ ou do Analytics |
| `postgres` | `postgres:16-alpine` (`:5432`) | Persistência transacional ACID do núcleo operacional e buffer durável da tabela `outbox_events` | Garante atomicidade local entre domínio e outbox e coordenação concorrente via `FOR UPDATE SKIP LOCKED` |
| `outbox-relay` | `./outbox-relay` | Polling adaptativo em `outbox_events`, gestão de *leases* e publicação paralela com *publisher confirms* no RabbitMQ | Isola CPU, pool do PostgreSQL (`WorkerCount + 4`) e canais AMQP da API HTTP; permite reiniciar ou escalar réplicas sem derrubar a API |
| `rabbitmq` | `rabbitmq:3.13-management-alpine` (`:5672` / `:15672`) | Roteamento assíncrono em *Topic Exchange* e fila durável entre produtor e consumidores | Desacopla emissão e projeção analítica, absorvendo rajadas e tolerando quedas temporárias de consumidores |
| `analytics-migrations` | `analytics/Dockerfile` (`alembic upgrade head`) | Aplicar migrations Alembic no `postgres-analytics` antes da subida do consumidor e da API analítica e encerrar (`Exited 0`) | Separa evolução de schema de leitura do ciclo de vida das instâncias stateless da API/consumidor |
| `analytics-consumer` | `python -m kotoro_analytics.consumer` | Consumir `study_cycle.finished.v1`, desduplicar por `processed_events` e atualizar tabelas analíticas | Isola o processamento contínuo de fila (e eventuais retries/backoffs de banco) das consultas HTTP do dashboard |
| `postgres-analytics` | `postgres:16-alpine` (`:5433`) | Banco dedicado ao modelo de leitura (*CQRS read model*) | Consultas analíticas agregadas e recalculo de streak não competem com locks nem conexões das transações de estudo |
| `analytics-api` | `uvicorn kotoro_analytics.api.main:app` (`:8001`) | Servir endpoints *read-only* (`/api/v1/analytics/*`) com autenticação JWT compartilhada e CORS | Escala leituras do dashboard de forma independente da escrita transacional e nunca consulta `postgres` nem RabbitMQ |

#### Fluxo completo de um evento `study_cycle.finished`

1. O estudante finaliza um ciclo via `POST /study-cycles/{cycleID}/stop` com `{"reason": "concluido"}` (ou `"tempo_esgotado"`), autenticado por JWT.
2. `StudyCycleService.Stop` ([`internal/study-cycles/service.go`](./internal/study-cycles/service.go)) executa em transação curta (`WithinTransaction`): consolida `elapsed_seconds`, atualiza ciclo/tarefas/bloco e insere `StudyCycleFinishedEventV1` na `outbox_events` (`status = 'pending'`) na mesma `*sqlx.Tx`. A API retorna `200 OK` imediatamente após o `COMMIT`.
3. O `outbox-relay` faz `ClaimBatch` transacional (`FOR UPDATE SKIP LOCKED`, `lease = 60s`, `attempts + 1`), envia o evento ao `WorkerPool` respeitando `FreeCapacity()` e publica via canal AMQP dedicado na exchange `kotoro.domain-events` com *routing key* `study_cycle.finished.v1`, `DeliveryMode = Persistent` e `mandatory = true`.
4. Ao receber o *Publisher Confirm* (`ACK`) do RabbitMQ, o worker executa `MarkPublished` (`WHERE id = $2 AND status = 'processing' AND locked_by = $3`), liberando o lease.
5. O `analytics-consumer` consome da fila `kotoro.analytics.events` (`prefetch = 10`), adquire `pg_advisory_xact_lock` por `user_id`, grava `processed_events` (`ON CONFLICT DO NOTHING`) + `study_cycle_facts` + upserts aditivos em `user_daily_metrics`, `user_subject_metrics`, `sprint_summaries` e recalcula `user_streaks` na mesma transação no `postgres-analytics`. Só após o `COMMIT` envia `basic_ack` ao RabbitMQ.
6. O frontend `kotoro-web` consulta `GET http://localhost:8001/api/v1/analytics/summary` com o mesmo token JWT emitido por `api` (`:8080`), exibindo tempo estudado, ciclos concluídos, tarefas concluídas, dias ativos e sequência na interface.

---

### 3. Como executar

#### Pré-requisitos

- **Docker** e **Docker Compose** (validado com Docker `29.6.2`);
- **Go `1.26+`** (`go 1.26.5` em [`go.mod`](./go.mod)) para executar testes Go locais;
- **Python `3.12` + `uv`** (opcional, para rodar os testes locais de `analytics/`);
- **Node.js + `pnpm`** (para subir o frontend [`kotoro-web`](https://github.com/Lucasmenezes08/kotoro-web));
- **`curl`** e **`jq`** para consultas de verificação e uso do script `./scripts/demo_outbox.sh`.

#### Configuração do `.env`

Crie o `.env` na raiz do repositório a partir de [`.env.example`](./.env.example):

```bash
cp .env.example .env
```

##### Variáveis de ambiente reais do código

As tabelas abaixo refletem diretamente [`cmd/api/main.go`](./cmd/api/main.go), [`internal/app/app.go`](./internal/app/app.go), [`cmd/outbox-relay/main.go`](./cmd/outbox-relay/main.go), [`internal/outbox-relay/config.go`](./internal/outbox-relay/config.go), [`analytics/src/kotoro_analytics/config.py`](./analytics/src/kotoro_analytics/config.py) e [`docker-compose.yml`](./docker-compose.yml):

**Infraestrutura e API Go (`docker-compose.yml` / `cmd/api`):**

| Variável | Padrão | Onde é lida | Descrição |
| --- | --- | --- | --- |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | *obrigatórias no Compose* | `docker-compose.yml` | Banco transacional principal |
| `DATABASE_URL` | *obrigatória* | `cmd/api`, `cmd/outbox-relay` | DSN PostgreSQL principal (no Compose usa `postgres:5432`) |
| `DB_MAX_OPEN_CONNS` / `DB_MAX_IDLE_CONNS` | `10` / `5` (`.env.example`: `100` / `500`) | `cmd/api/main.go` | Pool de conexões da API Go |
| `JWT_SECRET` | `kotoro-local-development-jwt-secret-0001` | `internal/app/app.go`, `analytics-api` | Segredo HMAC-SHA256 compartilhado entre `api` e `analytics-api` |
| `TZ` | `America/Sao_Paulo` (`ANALYTICS_METRICS_TIMEZONE`) | `docker-compose.yml` (`api`) | Fuso horário local usado nas validações de dia civil das sprints |

**Outbox Relay (`internal/outbox-relay/config.go` e `cmd/outbox-relay/main.go`):**

| Variável | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- |
| `DATABASE_URL` | — | Sim | URL de conexão PostgreSQL |
| `RABBITMQ_URL` | — | Sim | URL AMQP 0-9-1 (no Compose usa `rabbitmq:5672`) |
| `OUTBOX_EXCHANGE` | `kotoro.domain-events` | Não | Nome da exchange *topic* no RabbitMQ |
| `OUTBOX_RELAY_ID` | `<hostname>-<8 chars UUID>` | Não | Identificador da instância para *lease* e *fencing* (no Compose: `relay-compose-1`) |
| `OUTBOX_WORKER_COUNT` | `4` | Não | Número de goroutines do `WorkerPool` (e de canais AMQP de publicação) |
| `OUTBOX_BATCH_SIZE` | `8` | Não | Limite máximo de eventos reivindicados por chamada a `ClaimBatch` |
| `OUTBOX_JOB_BUFFER` | `8` | Não | Capacidade do canal limitado entre `Dispatcher` e `WorkerPool` |
| `OUTBOX_POLL_INTERVAL` | `250ms` | Não | Intervalo mínimo de polling quando há eventos |
| `OUTBOX_MAX_POLL_INTERVAL` | `5s` | Não | Teto do polling adaptativo quando não há eventos |
| `OUTBOX_LEASE_DURATION` | `60s` | Não | Duração do *lease* (`locked_until`); deve exceder estritamente a janela máxima em ondas |
| `OUTBOX_PUBLISH_TIMEOUT` | `10s` | Não | Timeout por tentativa de publicação + confirmação no RabbitMQ |
| `OUTBOX_MAX_ATTEMPTS` | `10` | Não | Tentativas máximas antes de transicionar o evento para `failed` |
| `OUTBOX_RETRY_BASE_DELAY` / `OUTBOX_MAX_RETRY_DELAY` | `1s` / `5m` | Não | Limites do backoff exponencial de retry (+0% a +20% de jitter) |

> **Regra de validação do *lease* mínimo ([`config.go`](./internal/outbox-relay/config.go#L175-L183)):** no startup, `Config.Validate()` calcula `maxInFlight = WorkerCount + JobBuffer`, `waves = ceil(maxInFlight / WorkerCount)` e `minimumProcessingWindow = waves * PublishTimeout`, encerrando o processo (*fail fast*) se `OUTBOX_LEASE_DURATION <= minimumProcessingWindow`. Com os padrões (`4` workers, buffer `8`, timeout `10s`), `waves = 3` e a janela mínima é `30s`; por isso `60s` mantém margem de segurança.

**Kotoro Analytics (`analytics/src/kotoro_analytics/config.py`):**

| Variável | Padrão | Onde é usada | Descrição |
| --- | --- | --- | --- |
| `ANALYTICS_POSTGRES_DB`, `ANALYTICS_POSTGRES_USER`, `ANALYTICS_POSTGRES_PASSWORD` | `kotoro_analytics` / `analytics` / `analytics` | `postgres-analytics` | Banco analítico dedicado |
| `ANALYTICS_DATABASE_URL` | `postgresql+asyncpg://.../postgres-analytics:5432/kotoro_analytics` | `analytics-migrations`, `analytics-consumer`, `analytics-api` | DSN SQLAlchemy assíncrono |
| `ANALYTICS_RABBITMQ_URL` | `amqp://guest:guest@rabbitmq:5672/` | `analytics-consumer` | Broker AMQP consumido pelo worker Python |
| `ANALYTICS_RABBITMQ_EXCHANGE` / `ANALYTICS_RABBITMQ_QUEUE` | `kotoro.domain-events` / `kotoro.analytics.events` | `analytics-consumer` | Exchange e fila durável |
| `ANALYTICS_RABBITMQ_PREFETCH` | `10` | `analytics-consumer` | Limite de mensagens *in-flight* no canal do consumidor |
| `ANALYTICS_CONSUMER_RETRY_DELAY_SECONDS` | `5` | `analytics-consumer` | Atraso antes de `nack(requeue=True)` quando o banco está indisponível |
| `ANALYTICS_METRICS_TIMEZONE` | `America/Sao_Paulo` | `analytics-consumer`, `analytics-api` | Zona IANA para agrupar `metric_date` e períodos `from..to` |
| `ANALYTICS_JWT_SECRET` / `ANALYTICS_JWT_ISSUER` | `JWT_SECRET` / `kotoro-api` | `analytics-api` | Validação de Bearer JWT emitidos pela API Go |
| `ANALYTICS_CORS_ALLOWED_ORIGINS` | `["http://localhost:5173", ...]` | `analytics-api` | Origens liberadas via `CORSMiddleware` |

#### Migrations

- **Banco principal (`postgres`):** migrations SQL embarcadas via `embed.FS` ([`migrations/`](./migrations/)) e aplicadas automaticamente pelo Goose durante a inicialização de `api` e `outbox-relay`.
- **Banco analítico (`postgres-analytics`):** migrations Alembic em [`analytics/migrations/`](./analytics/migrations/) executadas automaticamente pelo serviço *one-shot* `analytics-migrations` antes de `analytics-api` e `analytics-consumer` iniciarem (ao terminar, `analytics-migrations` encerra normalmente com `Exited (0)`).

#### Comandos de inicialização, verificação e encerramento

```bash
# 1. Validar o arquivo Compose e subir todos os serviços (API Go, Outbox Relay, Postgres, RabbitMQ, Analytics Consumer/API/DB)
docker compose config
docker compose up --build -d

# 2. Verificar status e healthchecks
docker compose ps -a
# Esperado: api, outbox-relay, postgres, rabbitmq, postgres-analytics, analytics-api e analytics-consumer ativos/healthy;
# analytics-migrations com status Exited (0).

# 3. Testar endpoints de saúde das APIs e fila RabbitMQ
curl -i http://localhost:8080/health      # 200 OK -> "Healthy!"
curl -i http://localhost:8001/readyz      # 200 OK -> readiness da analytics-api + postgres-analytics
curl -s -u guest:guest http://localhost:15672/api/queues/%2F/kotoro.analytics.events | jq '{name, durable, messages, consumers}'

# 4. Acompanhar logs em tempo real
docker compose logs -f api outbox-relay analytics-consumer analytics-api

# 5. Subir o frontend Web (repositório kotoro-web, se estiver executando a UI completa)
# No diretório kotoro-web, garanta no .env:
#   VITE_API_BASE_URL=http://localhost:8080
#   VITE_ANALYTICS_API_BASE_URL=http://localhost:8001
pnpm install && pnpm dev

# 6. Encerrar containers (use -v apenas se quiser apagar os volumes de banco e fila)
docker compose down
```

**Portas expostas no host:** API Go `8080`, Analytics API `8001`, PostgreSQL principal `5432`, PostgreSQL Analytics `5433`, RabbitMQ AMQP `5672`, RabbitMQ Management UI `15672` (`guest`/`guest`), Frontend Vite `5173`.

---

### 4. Transactional Outbox

#### O problema de *dual-write*

Publicar diretamente no RabbitMQ dentro do handler ou service da API envolve dois sistemas independentes sem transação distribuída:
- se o `COMMIT` no PostgreSQL ocorre e a publicação no RabbitMQ falha (queda de rede ou broker fora do ar), o evento de domínio é perdido;
- se a publicação no RabbitMQ ocorre antes do `COMMIT` e o banco sofre `ROLLBACK`, publica-se um evento fantasma referente a um estado que nunca existiu.

O padrão **Transactional Outbox** elimina esse problema gravando o estado do domínio e o registro do evento na mesma transação local do PostgreSQL. Em [`internal/outbox/repository.go`](./internal/outbox/repository.go), a interface `OutboxWriter` recebe explicitamente `*sqlx.Tx` do repositório de domínio e não abre nem comita transações próprias — a fronteira atômica pertence exclusivamente a `StudyCycleRepository.WithinTransaction`.

#### Estados e colunas de controle

Definidos nas migrations [`20261106183000_add_outbox_events.sql`](./migrations/20261106183000_add_outbox_events.sql) e [`20261117121857_prepare_outbox_relay.sql`](./migrations/20261117121857_prepare_outbox_relay.sql):

- **Estados (`outbox_event_status`):** `pending` (elegível ou aguardando retry), `processing` (sob *lease* de uma instância do `outbox-relay`), `published` (confirmado pelo RabbitMQ via `ACK`) e `failed` (atingiu `OUTBOX_MAX_ATTEMPTS`).
- **Colunas operacionais:** `available_at`, `attempts`, `locked_at`, `locked_until`, `locked_by`, `last_error` (truncada em `2048` caracteres em `sanitizeLastError`) e `published_at`.

#### Diferença entre *row lock*, *lease* e *retry* agendado

| Mecanismo | Duração | Onde vive | Finalidade |
| --- | --- | --- | --- |
| **Row lock (`FOR UPDATE`)** | Milissegundos (somente durante a transação de `ClaimBatch`) | Memória de bloqueios do PostgreSQL | Impedir que duas transações concorrentes reivindiquem a mesma linha simultaneamente |
| **Lease (`locked_until`, `locked_by`)** | Segundos (padrão `60s`, persiste após o `COMMIT`) | Colunas persistidas em `outbox_events` | Garantir posse lógica temporária enquanto o relay publica na rede; permite recuperação automática se o processo morrer |
| **Retry agendado (`status = 'pending'`, `available_at > now`)** | Backoff exponencial (`1s` até `5m`) | Colunas persistidas em `outbox_events` | Adiar uma nova tentativa após erro de publicação sem manter o evento preso em `processing` |

#### Índices parciais e justificativas

Na migration [`20261117121857_prepare_outbox_relay.sql`](./migrations/20261117121857_prepare_outbox_relay.sql), os índices iniciais foram substituídos por dois índices parciais alinhados aos predicados e à ordenação do `ClaimBatch`:

1. `idx_outbox_events_pending_available ON outbox_events (available_at, occurred_at, id) WHERE status = 'pending'`: acelera a busca de eventos prontos (`available_at <= CURRENT_TIMESTAMP`) ignorando eventos `published` e `failed`.
2. `idx_outbox_events_processing_lease ON outbox_events (locked_until, id) WHERE status = 'processing'`: acelera a recuperação de eventos abandonados com *lease* expirado (`locked_until <= CURRENT_TIMESTAMP`).

---

### 5. ClaimBatch e concorrência distribuída

Implementado em [`internal/outbox/relay_store.go`](./internal/outbox/relay_store.go):

- **Transação curta e commit antes da publicação:** `ClaimBatch` abre uma transação (`BeginTxx`), executa uma única CTE (`WITH selected AS (...) UPDATE ... RETURNING ...`) e executa `Commit()` imediatamente antes de qualquer I/O de rede no RabbitMQ.
- **`SELECT ... FOR UPDATE SKIP LOCKED`:** múltiplas instâncias de `outbox-relay` reivindicam lotes disjuntos em paralelo sem contenção nem duplicação de *claim* (verificado em `dois_claimers_concorrentes_nao_recebem_o_mesmo_ID`).
- **Relógio do PostgreSQL (`CURRENT_TIMESTAMP`):** elegibilidade e cálculo de `locked_until` usam o relógio único do PostgreSQL, evitando problemas de *clock skew* entre nós.
- **Incremento de `attempts` no *claim*:** impede loops infinitos caso um evento cause queda do processo antes da transição de falha (*poison pill*).
- **Recuperação de *lease* expirado e *Fencing* por `locked_by`:** todas as transições (`MarkPublished`, `ScheduleRetry`, `MarkFailed`) impõem `WHERE id = $2 AND status = 'processing' AND locked_by = $3`. Se um worker lento voltar após outro relay assumir o evento vencido, a operação afeta `0` linhas e retorna `outbox.ErrLeaseLost` (verificado em `worker_atrasado_nao_altera_evento_recuperado_por_outro_relay`).

---

### 6. Concorrência interna

No `outbox-relay`:
1. **Um único `Dispatcher` ([`dispatcher.go`](./internal/outbox-relay/dispatcher.go)):** centraliza as chamadas a `ClaimBatch`, fechando o canal de jobs uma única vez com `sync.Once`.
2. **Canal limitado (`OUTBOX_JOB_BUFFER = 8`) e `FreeCapacity()`:** só busca no banco até `min(batchSize, cap(jobs) - len(jobs))`, aplicando *backpressure* preventivo.
3. ***Adaptive polling*:** dobra o intervalo em fila vazia (`250ms → 500ms → 1s → 2s → 4s → 5s`, com jitter até +20%), reseta para `250ms` ao encontrar eventos e faz nova rodada imediata sem dormir enquanto `count > 0 && FreeCapacity() > 0`.
4. **`WorkerPool` fixo (`OUTBOX_WORKER_COUNT = 4`, [`worker_pool.go`](./internal/outbox-relay/worker_pool.go)):** goroutines coordenadas por `sync.WaitGroup`, cada uma com seu próprio `RabbitMQPublisher` / `*amqp091.Channel` exclusivo em modo `Confirm` ([`cmd/outbox-relay/main.go`](./cmd/outbox-relay/main.go)).
5. ***Graceful shutdown*:** ao receber `SIGINT`/`SIGTERM`, para o `Dispatcher`, drena workers em andamento por até `25s`, fecha publishers, conexão AMQP e pool SQL.

No `analytics-consumer`:
- Usa `prefetch_count = 10` (`ANALYTICS_RABBITMQ_PREFETCH`) para processar entregas concorrentemente por evento via `asyncio`, serializando por `user_id` apenas dentro da transação SQL no `postgres-analytics` com `pg_advisory_xact_lock`.

---

### 7. RabbitMQ

Implementado em [`internal/messaging/rabbitmq/publisher.go`](./internal/messaging/rabbitmq/publisher.go), [`internal/messaging/rabbitmq/envelope.go`](./internal/messaging/rabbitmq/envelope.go) e [`analytics/src/kotoro_analytics/consumer/runner.py`](./analytics/src/kotoro_analytics/consumer/runner.py):

- **Exchange:** `kotoro.domain-events` (`topic`, `durable = true`, `auto-delete = false`).
- **Fila e bindings:** `kotoro.analytics.events` (`durable = true`), com bindings `study_cycle.finished.v1` e `*.v*` (auto-declarados tanto pelo relay no startup quanto por `declare_topology` no `analytics-consumer`).
- **Publicação confiável:** `DeliveryMode: amqp091.Persistent`, `MessageId: event.ID.String()`, `ContentType: "application/json"`, `mandatory = true` e `ch.Confirm(false)` tratando `ACK`, `NACK` (`ErrBrokerNack`), retorno sem rota (`ErrMessageUnroutable`, `312 NO_ROUTE`), fechamento de canal (`ErrChannelClosed`) e timeout (`OUTBOX_PUBLISH_TIMEOUT`).
- **Confirmação em duas etapas:** o *Publisher Confirm* confirma persistência na fila do broker para o `outbox-relay`; o *Consumer ACK* (`await message.ack()`) só é enviado pelo `analytics-consumer` após o `COMMIT` idempotente no `postgres-analytics`. Mensagens inválidas recebem `reject(requeue=False)`; indisponibilidade temporária do banco analítico resulta em `sleep(5s)` + `nack(requeue=True)`.

---

### 8. Garantia de entrega

O sistema combina **entrega *at-least-once*** no transporte com **processamento *effectively-once*** no consumidor analítico:

1. **Sem perda:** a transação do `Stop` grava o evento na `outbox_events` antes de responder `200 OK`; o relay só chama `MarkPublished` após `ACK` do broker; o `analytics-consumer` só envia `basic_ack` após `COMMIT` da projeção.
2. **Janela de duplicação (`at-least-once`):** se o `outbox-relay` cair após receber o *Publisher Confirm* do RabbitMQ e antes de concluir `MarkPublished` no PostgreSQL, o lease expira e outro relay republica a mensagem (cenário coberto no teste `cenario_13_e_14` em [`internal/outbox-relay/delivery_recovery_test.go`](./internal/outbox-relay/delivery_recovery_test.go)).
3. **Deduplicação idempotente no consumidor:** em [`projections.py`](./analytics/src/kotoro_analytics/infrastructure/database/projections.py), `StudyCycleFinishedProjector.apply` insere `event.id` em `processed_events` (`ON CONFLICT DO NOTHING`) e verifica `cycle_id` em `study_cycle_facts` na mesma transação. Reentregas repetidas retornam `False`, não alteram métricas acumuladas e recebem `ACK`.

---

### 9. Retry e falhas

- **No `outbox-relay` ([`processor.go`](./internal/outbox-relay/processor.go)):** erros de publicação com `Attempts < OUTBOX_MAX_ATTEMPTS` (`10`) chamam `ScheduleRetry` com backoff exponencial limitado (`min(5m, 1s * 2^(attempt-1))`) + jitter criptográfico de `+0%` a `+20%`. Ao atingir o limite, `MarkFailed` marca `status = 'failed'` mantendo `last_error`.
- **Queda do RabbitMQ:** a API continua respondendo `200 OK` e persistindo ciclos/outbox; o relay registra falhas e agenda retries; como `RabbitMQPublisher` não reconecta automaticamente o canal AMQP em runtime, após restaurar o broker é necessário reiniciar o processo/container (`docker compose restart outbox-relay`). Já o `analytics-consumer` usa `aio_pika.connect_robust` e se reconecta automaticamente quando o RabbitMQ volta.
- **Queda do `analytics-consumer`:** mensagens continuam acumuladas na fila durável `kotoro.analytics.events` até o consumidor voltar e projetá-las sem perda nem duplicação.
- **Queda do `postgres-analytics` ou `analytics-api`:** o consumidor segura e reencaminha mensagens (`nack(requeue=True)` após `5s`); no `kotoro-web`, o card `UserGeneralMetricsCard` degrada isoladamente exibindo `analytics indisponível` enquanto Sprints Finalizadas continua funcionando.

---

### 10. Consistência

O sistema adota um **modelo híbrido de consistência**:

1. **Consistência forte (ACID) no núcleo operacional (`postgres`):**
   - Usuários, sprints, blocos, tarefas, ciclos de estudo e a inserção em `outbox_events` rodam em `Read Committed` com `SELECT ... FOR UPDATE` e constraints únicas (`uq_study_cycles_active_sprint`, `uq_study_cycles_sprint_sequence`, `idx_users_active_email`).
   - Dois `Play` concorrentes na mesma sprint resultam em exatamente 1 ciclo ativo e erro de conflito na segunda chamada (testado em [`internal/study-cycles/repository_test.go`](./internal/study-cycles/repository_test.go)).
   - Dois `outbox-relay` concorrentes recebem lotes disjuntos via `FOR UPDATE SKIP LOCKED`, e workers atrasados sofrem *optimistic fencing* via `ErrLeaseLost` (testado em [`internal/outbox/relay_store_test.go`](./internal/outbox/relay_store_test.go)).
2. **Consistência eventual até o Analytics (`postgres-analytics` / `analytics-api` / `kotoro-web`):**
   - Entre o `COMMIT` de `Stop` na API Go (`:8080`) e a visibilidade em `GET /api/v1/analytics/summary` (`:8001`), há atraso típico da janela de polling + publicação + consumo.
   - Concorrência entre entregas paralelas ou fora de ordem no consumidor é tratada por `pg_advisory_xact_lock` por `user_id`, inbox `processed_events`, upserts aditivos, `LEAST`/`GREATEST` em `sprint_summaries` e recálculo determinístico de `user_streaks` pelos dias ativos persistidos em `ANALYTICS_METRICS_TIMEZONE`.

---

### 11. Paralelismo e desempenho

#### Tarefa pesada paralelizada

A tarefa pesada paralelizada avaliada na Entrega 2 é a **drenagem concorrente da tabela `outbox_events` com publicação persistente no RabbitMQ aguardando *Publisher Confirm* e atualização `MarkPublished` no PostgreSQL**, executada pelo `WorkerPool` do binário real `./outbox-relay` com canais AMQP dedicados por worker.

> **Nota sobre `POST /subjects/import` (Entrega 1):** a importação em lote de matérias utiliza um worker pool interno com constante fixa `maxWorkerPools = 4` em [`internal/subject/service.go`](./internal/subject/service.go#L21). Como essa constante não é parametrizável em runtime para comparar `1` vs `4` vs `8` sem alterar o código-fonte, não reportamos números inventados para esse endpoint.

#### Metodologia do benchmark real

- **Ambiente medido:** Apple M5 (10 núcleos, `arm64`), `24 GiB` RAM, macOS (Darwin `25.6.0`), Go `1.26.5 darwin/arm64`, Docker `29.6.2`, containers `postgres:16-alpine` e `rabbitmq:3.13-management-alpine` executando localmente.
- **Binário avaliado:** `./cmd/outbox-relay` compilado sem modificações no código-fonte (`go build ./cmd/outbox-relay`).
- **Volume por rodada:** `200` eventos `study_cycle.finished` (v1) inseridos em lote na `outbox_events` para um usuário isolado de teste (removido ao fim do experimento, com a fila `kotoro.analytics.events` limpa entre rodadas).
- **Warm-up e repetições:** `1` rodada de warm-up descartada + `5` repetições medidas por configuração de `OUTBOX_WORKER_COUNT` (`1`, `2`, `4`, `8`).
- **Configuração de polling fixada:** `OUTBOX_POLL_INTERVAL=25ms`, `OUTBOX_MAX_POLL_INTERVAL=50ms`, `OUTBOX_PUBLISH_TIMEOUT=10s`, mantendo o binário já conectado antes da inserção do lote para isolar a drenagem sem tempo de startup.
- **Métricas coletadas:** *wall-clock* ponta a ponta da inserção até `200/200` `status = 'published'` (mediana, média, mínimo e máximo) e *span* interno no PostgreSQL (`EXTRACT(EPOCH FROM (MAX(published_at) - MIN(published_at))) * 1000`), além de vazão e speedup em relação a `OUTBOX_WORKER_COUNT=1`.

#### Resultados reais — Experimento A (`OUTBOX_BATCH_SIZE=8`, `OUTBOX_JOB_BUFFER=8`, `OUTBOX_LEASE_DURATION=120s`)

Configuração com o lote e buffer padrão (`batch=8`, `buffer=8`), elevando `OUTBOX_LEASE_DURATION` para `120s` apenas para passar na validação de janela mínima com `1` worker (`waves = 9`, janela mínima `90s`):

| `OUTBOX_WORKER_COUNT` | Wall-clock Mediana | Wall-clock Média (Min–Max) | Vazão (Wall) | Speedup (Wall) | Span DB Mediana | Vazão (Span DB) | Speedup (Span DB) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `1` (sequencial) | `729,7 ms` | `731,8 ms` (`721,8–742,8`) | `274,1 ev/s` | `1,00x` | `682,4 ms` | `293,1 ev/s` | `1,00x` |
| `2` | `670,3 ms` | `654,0 ms` (`602,2–674,5`) | `298,4 ev/s` | `1,09x` | `601,4 ms` | `332,5 ev/s` | `1,13x` |
| `4` (padrão) | `582,3 ms` | `580,1 ms` (`540,0–618,7`) | `343,5 ev/s` | `1,25x` | `521,5 ms` | `383,5 ev/s` | `1,31x` |
| `8` | `476,1 ms` | `465,9 ms` (`425,9–494,5`) | `420,1 ev/s` | `1,53x` | `395,4 ms` | `505,8 ev/s` | `1,73x` |

#### Resultados reais — Experimento B (`OUTBOX_BATCH_SIZE=16`, `OUTBOX_JOB_BUFFER=32`, `OUTBOX_LEASE_DURATION=400s`)

Com `JobBuffer > BatchSize` (`32 > 16`), `FreeCapacity()` permanece positivo entre lotes consecutivos:

| `OUTBOX_WORKER_COUNT` | Wall-clock Mediana | Wall-clock Média (Min–Max) | Vazão (Wall) | Speedup (Wall) | Span DB Mediana | Vazão (Span DB) | Speedup (Span DB) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `1` (sequencial) | `333,6 ms` | `341,7 ms` (`309,7–383,7`) | `599,5 ev/s` | `1,00x` | `311,0 ms` | `643,0 ev/s` | `1,00x` |
| `2` | `276,0 ms` | `285,1 ms` (`265,0–329,2`) | `724,6 ev/s` | `1,21x` | `219,5 ms` | `911,1 ev/s` | `1,42x` |
| `4` | `216,4 ms` | `227,8 ms` (`211,7–273,7`) | `924,1 ev/s` | `1,54x` | `174,1 ms` | `1.148,8 ev/s` | `1,79x` |
| `8` | `211,4 ms` | `195,2 ms` (`142,8–215,3`) | `946,2 ev/s` | `1,58x` | `114,4 ms` | `1.747,8 ev/s` | `2,72x` |

#### Interpretação e gargalos identificados

1. **Ganho real de paralelismo:** múltiplos workers com canais AMQP dedicados sobrepõem a espera de *Publisher Confirm* no RabbitMQ e `UPDATE MarkPublished` no PostgreSQL. No Experimento B, o *span* interno caiu de `311,0 ms` (`1` worker) para `114,4 ms` (`8` workers, **`2,72x`** mais rápido, subindo de `643,0 ev/s` para `1.747,8 ev/s`).
2. **Gargalo 1 — Pausa de polling quando `OUTBOX_JOB_BUFFER == OUTBOX_BATCH_SIZE`:** em [`dispatcher.go`](./internal/outbox-relay/dispatcher.go#L198-L202), o dispatcher só repete o `ClaimBatch` imediatamente se `count > 0 && d.FreeCapacity() > 0`. Quando `batch=8` e `buffer=8` (Experimento A), enviar um lote zera momentaneamente `FreeCapacity()`, inserindo sleeps de `25ms + jitter`; ao ajustar `buffer > batch` (Experimento B), a mediana de `4` workers caiu de `582,3 ms` para `216,4 ms`.
3. **Gargalo 2 — Parcela sequencial (Lei de Amdahl) e I/O em nó único:** entre `4` e `8` workers no Experimento B, o *wall-clock* estabilizou (`216,4 ms` → `211,4 ms`) porque a espera inicial de polling, `ClaimBatch` sequencial no dispatcher único e disputa pelos mesmos discos/containers locais passam a limitar o ganho.
4. **Limitação:** containers rodaram na mesma máquina via loopback (sem latência de rede entre nós); o script auxiliar usado na medição foi temporário e não está versionado como código de produção.

---

### 12. Tolerância a falhas e demonstração ponta a ponta

#### Script automatizado (`./scripts/demo_outbox.sh`)

Com os containers em execução (`docker compose up -d`), execute:

```bash
./scripts/demo_outbox.sh
```

O script executa e valida automaticamente:
1. Saúde da API Go (`:8080/health`) e RabbitMQ Management (`:15672`);
2. Cadastro de estudante, autenticação JWT, criação de matéria, sprint na data atual e **2 blocos** (`position: 1` e `position: 2`), transicionando a sprint para `in_progress`;
3. Execução normal do 1º ciclo (`Play` → `3s` → `Stop concluido`), aguarda publicação pelo `outbox-relay`, verifica consumo pelo `analytics-consumer` e consulta `GET http://localhost:8001/api/v1/analytics/summary` (`completed_cycles: 1`, `studied_seconds: 3`);
4. **Simulação de falha (`docker compose stop rabbitmq`):** executa o 2º ciclo (Bloco 2) com o broker fora do ar — a API responde `200 OK`, persiste na `outbox_events` e o `outbox-relay` registra tentativas com backoff exponencial (`attempts=1`, `attempts=2`);
5. **Recuperação:** executa `docker compose start rabbitmq`, aguarda `healthy`, reinicia `outbox-relay`, confirma publicação do evento represado, reconexão automática do `analytics-consumer` e atualização final na `analytics-api` (`completed_cycles: 2`, `studied_seconds: 4`).

Também está disponível a demonstração focada no pipeline analítico em Python:

```bash
python analytics/scripts/demo_end_to_end.py
```

#### Evidência real observada na execução de `./scripts/demo_outbox.sh`

```text
outbox-relay-1  | 2026/11/29 18:37:29 INFO event published to rabbitmq relay_id=relay-compose-1 event_id=d4c23d3c-2d2f-4271-b830-800d5859d5d2 event_type=study_cycle.finished
... [docker compose stop rabbitmq] ...
outbox-relay-1  | 2026/11/29 18:37:32 WARN publish failed; retry scheduled relay_id=relay-compose-1 event_id=49469a7f-60c8-4b73-9200-ae4869a79cc3 attempts=1 backoff=1.001686808s error="amqp publish: Exception (504) Reason: \"channel/connection is not open\""
outbox-relay-1  | 2026/11/29 18:37:34 WARN publish failed; retry scheduled relay_id=relay-compose-1 event_id=49469a7f-60c8-4b73-9200-ae4869a79cc3 attempts=2 backoff=2.14968954s error="amqp publish: Exception (504) Reason: \"channel/connection is not open\""
... [docker compose start rabbitmq && docker compose restart outbox-relay] ...
outbox-relay-1  | 2026/11/29 18:37:44 INFO event published to rabbitmq relay_id=relay-compose-1 event_id=49469a7f-60c8-4b73-9200-ae4869a79cc3 event_type=study_cycle.finished
[INFO] Resumo atualizado na Analytics API após recuperação:
{"studied_seconds": 4, "completed_cycles": 2, "active_days": 1, "streak": {"current_days": 1, "longest_days": 1, "last_active_date": "2026-11-29"}}
```

---

### 13. Estratégia de testes

#### Testes Go (`api`, `outbox`, `outbox-relay`, `rabbitmq` e domínio)

| Pacote / Suíte | Tipo | Dependência externa | Comportamento |
| --- | --- | --- | --- |
| `internal/outbox-relay` (`config_test.go`, `processor_test.go`, `worker_pool_test.go`, `dispatcher_test.go`) | Unitário | Nenhuma | Sem skip |
| `internal/messaging/rabbitmq` (`publisher_test.go`) | Unitário (`mockAMQPChannel`) | Nenhuma | Sem skip |
| `internal/outbox` (`TestRelayStoreClaimBatchIntegration`, `TestRelayStoreTransitionsIntegration`) | Integração real | PostgreSQL | Faz `t.Skip` se PostgreSQL não estiver acessível |
| `internal/outbox-relay` (`TestEndToEndDeliveryAndRecovery`) | Integração real | PostgreSQL + RabbitMQ | Faz `t.Skip` se Postgres ou RabbitMQ estiverem inacessíveis |
| `internal/study-cycles` (`TestStudyCycleRepositoryPostgresIntegration`) | Integração real | PostgreSQL | Requer `TEST_DATABASE_URL` ou `DATABASE_URL` exportado; caso contrário faz `t.Skip` |
| Demais pacotes (`sprint`, `sprint-blocks`, `block-tasks`, `study-cycles`, `auth`, etc.) | Unitário | Nenhuma | Sem skip |

> **Importante:** pare temporariamente `outbox-relay` (`docker compose stop outbox-relay`) antes de rodar os testes de integração Go para evitar competição pelos registros de teste na `outbox_events`.

#### Testes Python (`analytics/`) e Frontend (`kotoro-web`)

- **Analytics Python (`analytics/`):** suíte unitária e de API (`uv run pytest tests/api tests/unit` — `181` testes passando, incluindo `test_cors.py`, endpoints `/summary`, `/daily`, `/subjects`, `/sprints/{id}`, handler/projector e segurança JWT — além de `uv run ruff check` e suíte de integração contra PostgreSQL real em `tests/integration`).
- **Frontend (`kotoro-web`):** checagem de tipos (`npm run typecheck`), lint (`npm run lint`) e testes unitários/MSW (`npx vitest run` — `25` arquivos / `117` testes passando, cobrindo `userMetricsApi`, `UserGeneralMetricsCard` e `PerformancePage`).

---

### 14. Limitações conhecidas

- **Dead-Letter Queue (DLQ):** ainda não configurada no RabbitMQ; no `outbox-relay`, eventos que excedem `OUTBOX_MAX_ATTEMPTS` ficam auditáveis na tabela `outbox_events` (`status = 'failed'`), e no `analytics-consumer`, mensagens malformadas ou que falham após redelivery são rejeitadas sem requeue com registro em log estruturado.
- **Reconexão AMQP automática em runtime no `outbox-relay`:** após parada e retorno do RabbitMQ, o `outbox-relay` requer reinício do container (`docker compose restart outbox-relay`), diferentemente do `analytics-consumer` que já utiliza `aio_pika.connect_robust`.
- **Cobertura de eventos e endpoints legados:** apenas `study_cycle.finished` (v1) é emitido pela API atualmente; os endpoints `GET /analytics/subjects` e `GET /analytics/streak` na API Go (`:8080`) seguem ativos para compatibilidade dos widgets da Home enquanto o resumo geral de desempenho no `kotoro-web` já consome a `analytics-api` (`:8001/api/v1/analytics/summary`).
- **Worker pool de `POST /subjects/import`:** permanece fixo em `maxWorkerPools = 4` no código, sem parametrização em runtime.
- **Operação offline e disponibilidade do banco:** a escrita síncrona exige PostgreSQL disponível e não há fila offline no navegador.
