# Microserviço de Administração do Catálogo de Vídeo do Sistema Codeflix

### apresentacao do projeto
- Aplicação backend administrativa do catálogo de vídeos do sistema Codeflix (inspirado na Netflix).
  - <details>
    <summary><strong>termos</strong> </summary>

    <ul>
      <li><strong>Backend:</strong> processa regras de negócio e dados, fornecendo APIs e serviços para outros sistemas.</li>
      <li><strong>Administrativo:</strong> relacionado à administração e ao gerenciamento de atividades e recursos.</li>
      <li><strong>Gerenciamento:</strong> organização e controle de recursos ou tarefas para alcançar um objetivo.</li>
      <li><strong>Catálogo:</strong> conjunto organizado de itens que podem ser consultados ou escolhidos.</li>
    </ul>
  </details>
- Construído durante o curso Full Cycle 3.

- Principais tecnologias: TypeScript, NestJS, MySQL/SQLite, Sequelize(ORM), RabbitMQ(mensageria), Docker, Jest e Google Cloud Storage.

---

### sumario
- Problema e domínio
  - [apresentacao do projeto](#apresentacao-do-projeto)
  - [event storming](#event-storming)
- decisões arquiteturais
  - [c4](#c4)
  - [domain-driven design](#domain-driven-design)
  - [Estilos e padroes arquiteturais](#estilos-e-padroes-arquiteturais)
  - [Arquitetura orientada a eventos](#arquitetura-orientada-a-eventos)
  - [Mensageria - comunicacao assincrona e processamento assincrono](#mensageria---comunicacao-assincrona-e-processamento-assincrono) 
- design do código
  - [Princípios de design](#principios-de-design)
  - [Patterns of Enterprise Application Architecture](#livro-patterns-of-enterprise-application-architecture-de-martin-fowler-2002)
  - [Design Patterns: Elements of Reusable Object-Oriented Software](#livro-design-patterns-elements-of-reusable-object-oriented-software-da-gang-of-four-gof)
- [Persistence layer](#persistence-layer)
- [Framework: NestJS](#framework-nestjs)
- qualidade e segurança
  - [Autenticação e autorização](#autenticacao-e-autorizacao)
  - [Lançar, capturar e tratar exceções](#lancar-capturar-e-tratar-excecoes)
  - [Validações](#validações)
  - [Configurações de qualidade](#configuracoes-de-qualidade)
  - [Testes](#testes)
  - [OWASP Top 10:2025](#owasp-top-102025)
- práticas e padrões operacionais
  - [Configuração: variáveis de ambiente e `.env`](#configuracao-variaveis-de-ambiente-e-env)
  - [Observabilidade, instrumentação e monitoramento](#observabilidade-instrumentacao-monitoramento)
  - [Docker](#docker)
  - [CI, CDEL e CDEP](#ci-cdel-cdep)
  - [The Twelve-Factor App](#the-twelve-factor-app)
- execução e referência
  - [Como rodar o projeto](#como-rodar-o-projeto)
  - [Comandos](#comandos)

---

### event storming

- Técnica de modelagem colaborativa para entender processos de negócio e domínio
<details>
  <summary>
    diagrama event storming<br>
    Domínio: streaming de vídeo<br>
    <small>Imagem (clique para expandir)</small><br>
  </summary>
  <img src="docs/event-storming-contextos.png" alt="Contextos Event Storming" style="max-width:100%; margin-top:10px;">
</details>  
<a href="https://whimsical.com/felipy-s-workspace/event-storming-RYPkBfeTH251u5Fk4e7JQV@6HYTAunKLgTX1VPDZZjEEoTC6AqBfhF1vnb4Yo2fTv8r31o" target="_blank">Diagrama interativo no Whimsical</a><br>

---

### c4
- Utilizado para descrever a arquitetura do sistema em diferentes níveis de detalhe visual.
<details>
  <summary>
    <strong>Diagrama C4</strong> (níveis de container e contexto)<br/>
    <small>Imagem (clique para expandir)</small><br>
  </summary>
  <img src="docs/c4-model-baixa-amplitude.png" alt="Diagrama C4 - Baixa Amplitude" style="max-width:100%; margin-top:10px;">
  <img src="docs/c4-model-ampla.png" alt="Diagrama C4 - Ampla" style="max-width:100%; margin-top:10px;">
</details>
<br>

---

### domain-driven design

**Domain-Driven Design (DDD)**
  - é uma abordagem de desenvolvimento de software, baseada em um conjunto de princípios, que organiza o projeto em torno das regras e necessidades do negócio, colocando o modelo do domínio no centro. A ideia é entender bem o domínio e representar seus conceitos de forma coerente no código — por exemplo, em um sistema de catálogo de vídeos, conceitos como vídeo, categoria e publicação.
  - Esse modelo é uma abstração seletiva do conhecimento do negócio, construída e refinada em colaboração entre especialistas do domínio e desenvolvedores. Assim, as decisões de desenvolvimento são guiadas pelo domínio, em vez de a tecnologia definir a estrutura do sistema.
  - abordagem, principios, modelagem rica
  - Conceitos usados para representar as regras e os conceitos do negócio.
    - como você representou as regras do negócio no código?

**divisoes do dominio**

| Domínio | Classificação |
|---|---|
| Administração de vídeos | Auxiliar |
| Catálogo de vídeos | Principal |
| Gestão de planos e assinaturas | Auxiliar |
| Pagamentos | Genérico |
| Conversão de vídeos | Genérico |

- **Domínio principal:** representa a área central do negócio, que diferencia o produto no mercado.
- **Domínio auxiliar:** oferece funcionalidades necessárias para o negócio principal, mas não representa seu diferencial competitivo.
- **Domínio genérico:** representa funcionalidades comuns a diferentes tipos de negócios, que podem ser resolvidas com soluções existentes no mercado.

No contexto de DDD (Domain-Driven Design), essa classificação ajuda a decidir onde concentrar esforços de desenvolvimento e quais partes podem utilizar soluções prontas.


**Alguns elementos comuns do DDD:**

- Linguagem ubíqua: linguagem compartilhada entre desenvolvedores e especialistas do negócio, usando os mesmos termos e significados para representar o domínio do sistema.
  - Ubíqua: algo que está presente em todos os lugares ou aparece em muitos contextos.
- Regras de negócio no domínio: ficam próximas aos objetos e processos que elas governam, em vez de espalhadas pela aplicação.

- DDD tático: blocos do modelo de domínio (The Building Blocks of a Model-Driven Design)
  - São padrões usados para representar o domínio no código.
    - Tático: voltado à execução prática de uma estratégia.
      - Prática é aquilo que se faz ou aplica na realidade, em vez de ficar só na teoria.
    - Bloco: parte que, junto de outras, forma algo maior.
    - Modelo: representação simplificada de algo real.
    - Domínio: área do problema ou negócio que o sistema atende.
    - Padrão: solução recorrente para um problema comum.
  - Entidades e agregados
    - representam conceitos e regras do domínio.
    - Category: agrupa conteúdos pela natureza ou tipo geral — por exemplo, filme, documentário ou infantil.
    - Cast Member: pessoa que participa de uma produção, como ator, atriz ou diretor.
    - Genre: agrupa conteúdos pelo estilo ou padrão — por exemplo, terror, comédia, ação ou drama.
      - Estilo é o modo particular de fazer, expressar ou apresentar algo, caracterizado por traços distintivos que diferenciam um autor, obra, período ou grupo.
    - Video: representa o conteúdo audiovisual do sistema.
      - significa registro ou exibição de imagens em movimento, geralmente acompanhado de som.
    - Observação: um agregado é um conjunto de objetos do domínio tratado como uma unidade, com uma entidade principal que protege suas regras.
  - Objetos de valor
    - Representam valores do domínio sem identidade própria e, em geral, são imutáveis.
    - Exemplos: Uuid, Rating, SearchParams, SearchResult, CastMemberType, ImageMedia — banner, thumbnail e thumbnail-half — e AudioVideoMedia — vídeo principal e trailer.
    - Rating expressa uma classificação atribuída ao conteúdo; a faixa etária indica o intervalo ou limite de idade relacionado a essa classificação.
  - Repositórios
    - Oferecem operações para recuperar e persistir agregados, abstraindo os detalhes de armazenamento.
    - Exemplos no projeto: repositórios de Category e CastMember.
  - Eventos
    - Eventos de domínio representam algo relevante que aconteceu dentro do domínio.
    - Eventos de integração comunicam acontecimentos entre contextos ou serviços.
    - Exemplo de arquivo: src/core/video/domain/domain-events/video-audio-media-replaced.event.ts. 

- Princípios de modelagem e implementação
  - Encapsulamento: as regras de validação e o estado crítico ficam protegidos dentro do domínio. Entidades e objetos de valor mantêm seus invariantes usando validadores e classes-base como Entity e ValueObject.
    - Regra de negócio: condição ou critério que define como o negócio funciona.
    - Invariante: condição que precisa continuar verdadeira em determinado estado do sistema.
    - Exemplos: src/core/cast-member/domain e src/core/video/domain/video.aggregate.ts.
  - Imutabilidade: um objeto de valor não é alterado depois de criado. Para representar outro valor, cria-se outro objeto. Isso ajuda a evitar alterações inesperadas em outros pontos do sistema.
    - Exemplo: src/core/cast-member/domain/cast-member-type.vo.ts.
    - Outros exemplos de objetos de valor no projeto: Uuid, Rating, Banner e AudioVideoMedia.
  - Validação: verifica se os dados e estados respeitam os critérios definidos pelo domínio.
    - src/core/shared/domain/validators/validator-fields-interface.ts
    - src/core/shared/domain/validators/class-validator-fields.ts — adapta a biblioteca class-validator.
    - src/core/video/domain/video.validator.ts
    - src/core/video/domain/video.aggregate.ts

- Organização do modelo
  - Shared Kernel: parte do modelo compartilhada por diferentes módulos do contexto.
    - Exemplo: src/core/shared.
  - Bounded Context: limite dentro do qual o modelo e a linguagem têm um significado definido. Não é uma pasta específica, nem apenas src/core/category ou tudo que está em core.
    - Neste repositório, o contexto é a administração do catálogo de conteúdo. A API, o core e a camada Nest fazem parte desse contexto.
    - Os módulos em src/core são partes do modelo dentro desse contexto.
    - Outros contextos possíveis no Codeflix: processamento de mídia/encoder, catálogo de exibição...

---

### estilos e padroes arquiteturais
- forma de organizar os componentes de um sistema e as relações entre eles, seguindo determinadas características estruturais
  - desacoplar, atualizar componentes, separar complexidades/responsabilidade
  - como o sistema foi organizado e como suas partes se comunicam?
  - microserviços
- arquitetura em camadas
- Arquitetura Hexagonal (Ports and Adapters)
  - ![Arquitetura Hexagonal](docs/porta-and-adapters.png)
  - organiza o sistema inteiro, isolando o núcleo da aplicação (regras de negócio) de agentes externos como bancos de dados, interfaces gráficas e APIs por meio de portas (ports) e adaptadores (adapters).
  - core
    - src/core
  - Driver (esquerda / quem dispara)
    - controller api rest
      - adapter de entrada (Nest/REST)
      - port é o use case
  - Driven (direita / o core dispara) 
    - repository
      - port: ICategoryRepository, repository-interface.ts
      - adapter: CategorySequelizeRepository, CategoryInMemoryRepository
      - usado no usecase
      - O repositório concreto é um adaptador driven: a aplicação o aciona para persistir ou buscar dados. Ele pode usar o ORM, que usa o driver do PostgreSQL para se comunicar com o banco.
        - Fluxo: aplicação → repositório → ORM → driver PostgreSQL → banco.
    - validação
      - port: validator-fields-interface.ts
      - adapter: 
        - src/core/shared/domain/validators/class-validator-fields.ts
          - src/core/cast-member/domain/cast-member.validator.ts
      - validate domain
    - storage
      - port: src/core/shared/application/storage.interface.ts
      - adapter: src/core/shared/infra/storage/google-cloud.storage.ts
      - usado no usecase
- clean architecture
  - ![clean-architecture](docs/clean-architecture.jpg)
  - organiza o software em camadas, mantendo as regras de negócio independentes de detalhes externos, como bancos de dados, interfaces gráficas e frameworks.
  - construir o nucleo primeiro e deixar o mais puro possivel
    - mantivel ao longo do tempo e independente de tecnologia
    - consigo trocar os frameworks com essa estrategia, ex: nestjs, express, banco
    - uncle bob - framework é detalhe
  - enterprise business rules
    - São regras essenciais para o próprio negócio, que continuariam existindo mesmo que não houvesse um sistema computacional para automatizá-las.
    - entities
      - src/core/cast-member/domain
      - ddd
  - application business rules
    - São regras que definem e restringem como um sistema automatizado deve funcionar
    - usecases
      - conceito 
        - executa uma operação da aplicação, coordenando regras de negócio e dependências para atender a uma intenção, como criar, consultar ou atualizar um vídeo.
        - intenções do usuário
        - orquestração
      - category
        - Create: Criação de uma nova categoria.
        - Update: Atualização de uma categoria existente.
        - Delete: Remoção de uma categoria.
        - Get: Recuperação de uma categoria específica.
        - Search/List: Listagem e busca de categorias.
    - Handler
      - operações em resposta a um evento — por exemplo, publicar um evento no RabbitMQ ou consumir a mensagem e chamar o use case.
    - application service
      - é um auxiliar para consolidação das regras de negocio na camada de aplicação
      - disparar os eventos do dominio e integracao
      - orquestra unit of work e domainEventMediator
  - interface adapters
    - presenters
      - categoryOuput
        - src/nest-modules/categories-module/categories.presenter.ts
        - collection, pagination, data, metadata
        - class-transform
    - controllers
      - api rest
        - category
          - src/nest-modules/categories-module/categories.controller.ts
      - consumer rabbitmq
        - src/nest-modules/videos-module/videos.consumers.ts
    - gateways
      - repository
        - src/core/video/domain/video.repository.ts
        - src/core/video/infra/db/sequelize/video-sequelize.repository.ts
        - src/nest-modules/videos-module/videos.providers.ts
      - storage gcp
        - src/core/shared/application/storage.interface.ts
        - src/core/shared/infra/storage/google-cloud.storage.ts
        - src/nest-modules/shared-module/shared.module.ts
      - message broker
        - src/core/shared/application/message-broker.interface.ts
        - src/core/shared/infra/message-broker/rabbitmq-message-broker.ts
        - src/nest-modules/rabbitmq-module/rabbitmq.module.ts
  - dependencias apontam para o centro
    - camada interna não conhece a camada mais externa
    - a camada interage com a camada diretamente ao lado
  - tipos de duplicação
    - essencial, acidental
      - src/core/video/application/use-cases/upload-audio-video-medias/upload-audio-video-medias.use-case.ts
- cqrs
  - separa totalmente os modelos de leitura e escrita,  handlers/use cases, bancos ou fluxos separados. leva essa separação para arquitetura.
  - src/core/video/application/create-video/create-video.use-case.ts
  - src/core/video/application/get-video/get-video.use-case.ts
  - src/nest-modules/videos-module/videos.controller.ts
- arquitetura orientada a eventos
  - ver secao dela mais abaixo

---

### arquitetura orientada a eventos
- A arquitetura orientada a eventos organiza a comunicação em torno de acontecimentos: um componente publica que algo ocorreu, e outros componentes interessados reagem. Isso desacopla os componentes, pois quem publica o evento não precisa conhecer diretamente quem vai tratá-lo.
  - Desacoplar significa reduzir a dependência entre partes de um sistema, para que uma possa mudar ou funcionar sem exigir mudanças na outra.
- **contextualizando: uma das formas de utilização dos eventos neste projeto é o processamento assíncrono de mídias.**
  - O frontend precisa conseguir iniciar a reprodução antes que o vídeo inteiro seja baixado. Por isso, após receber o MP4 enviado pelo administrador, o encoder prepara o conteúdo para streaming MPEG-DASH: divide a mídia em segmentos e gera um manifesto MPD, que descreve as representações e os segmentos disponíveis para o player.
    - O MP4 costuma ser usado como formato de entrada por ser comum e prático para quem envia vídeos, por exemplo, a partir de ferramentas de gravação e edição.
    - MPEG-DASH é um padrão de streaming adaptativo: descreve como dividir e entregar o vídeo em segmentos via HTTP, permitindo ao player alternar entre qualidades.
  - Quando um administrador envia uma mídia MP4, o arquivo é armazenado no GCS. O caso de uso atualiza o agregado Video, que registra um evento de domínio; o repositório adiciona o agregado ao UnitOfWork. O ApplicationService usa o DomainEventMediator para despachar os eventos. Após o commit, o evento de domínio gera um evento de integração, que um handler publica no RabbitMQ. O serviço de encoding consome esse evento, processa a mídia — por exemplo, convertendo MP4 para MPEG-DASH — e publica o resultado. O consumidor recebe o resultado e atualiza o vídeo. Quando todas as mídias obrigatórias foram processadas, o agregado pode marcá-lo como publicado.
- **tipos de eventos no DDD**
  - evento de domínio (Domain Event):
    - representa um acontecimento relevante dentro do próprio bounded context (contexto delimitado).
    - comunica mudanças ou acontecimentos relevantes dentro do contexto de negócio.
    - exemplo: `VideoAudioMediaReplaced`.
    - arquivo: `src/core/video/domain/domain-events/video-audio-media-replaced.event.ts`
  - evento de integração (Integration Event):
    - representa um acontecimento que precisa ser comunicado a outros bounded contexts ou sistemas.
    - neste projeto, o evento de domínio `VideoAudioMediaReplaced` gera, por meio de `getIntegrationEvent()`, o evento de integração `VideoAudioMediaUploadedIntegrationEvent`.
    - esse evento é publicado no RabbitMQ para comunicar ao microserviço responsável pelo encoding que uma nova mídia precisa ser processada.
  - diferença:
    - evento de domínio: comunica um acontecimento dentro do contexto de negócio.
    - evento de integração: comunica um acontecimento relevante para outros contextos ou sistemas.
- **propagando eventos de domínio dentro do próprio agregado e disponibilizando-os para a camada superior**
  - exemplo: agregado `Video`
    1. Para tornar o vídeo visível no catálogo (frontend), suas mídias obrigatórias, como vídeo e trailer, precisam estar com o status `completed`.
    2. Os handlers locais são registrados durante a instanciação do agregado `Video`.
    3. A criação do vídeo ou a substituição de uma mídia dispara eventos locais, recebidos pelos handlers dentro do próprio agregado.
       - handlers locais:
         - `onVideoCreated`
         - `onAudioVideoMediaReplaced`
       - eventos:
         - `VideoCreatedEvent`
         - `VideoAudioMediaReplaced`
    4. Quando os eventos são disparados, os handlers tentam executar `.tryPublished()`, que verifica se todas as condições necessárias para publicação foram atendidas.
  - arquivos úteis:
    - `src/core/video/domain/video.aggregate.ts`
    - `src/core/shared/domain/events/domain-event.interface.ts`
    - `src/core/shared/domain/aggregate-root.ts`
- **orquestração dos eventos na camada de aplicação**
  - a camada de aplicação coordena a propagação dos eventos produzidos pelos agregados, tanto dentro do próprio contexto quanto para outros sistemas.
  - exemplo: caso de uso de upload de vídeo
    1. O caso de uso recebe os dados do upload.
    2. O agregado `Video` realiza as operações de domínio e registra os eventos correspondentes.
    3. O repositório adiciona o agregado ao `UnitOfWork`.
    4. O `ApplicationService` coordena o despacho dos eventos dos agregados.
    5. Os handlers registrados recebem os eventos correspondentes.
    6. Os eventos de integração são publicados no RabbitMQ.
  - dois momentos diferentes de despacho:
    - despacho local no agregado:
      - os handlers locais são chamados imediatamente por `applyEvent`, dentro do próprio agregado.
      - exemplo: ao substituir uma mídia, o handler local executa `.tryPublished()`.
    - despacho na camada de aplicação:
      - o `ApplicationService` coordena o despacho dos eventos registrados nos agregados.
      - os eventos de domínio são encaminhados ao `DomainEventMediator`.
      - o `UnitOfWork` realiza o commit da transação.
      - após o commit, os eventos de integração são publicados.
  - observação sobre consistência e entrega:
    - a publicação dos eventos de integração acontece depois do commit do banco de dados.
    - não existe, nesse fluxo, garantia de entrega atômica entre o banco de dados e o RabbitMQ.
      - se a aplicação falhar depois do commit e antes da publicação, a alteração será persistida, mas o evento poderá não ser enviado.
      - o padrão Transactional Outbox é uma alternativa para resolver esse problema: registra o evento na mesma transação da alteração dos dados e realiza sua publicação posteriormente.
      - Consistência é quando as partes de algo combinam entre si e não entram em conflito. Por exemplo, em um sistema, os dados são consistentes quando não se contradizem.
  - arquivos úteis:
    - caso de uso de upload:
      - `src/core/video/application/use-cases/upload-audio-video-medias/upload-audio-video-medias.use-case.ts`
    - `ApplicationService`:
      - `src/core/shared/application/application.service.ts`
    - `DomainEventMediator`:
      - `src/core/shared/domain/events/domain-event-mediator.ts`
    - repositório:
      - `src/core/video/infra/db/sequelize/video-sequelize.repository.ts`
- **integração dos eventos com NestJS**
  - o NestJS é utilizado para registrar eventos, handlers e suas dependências por meio de injeção de dependência.
  - passo a passo:
    1. Registrar o `EventEmitter2` por meio do `EventEmitterModule`, disponibilizando-o globalmente no container de dependências.
    2. Registrar o `DomainEventMediator` com o `EventEmitter2`.
    3. Criar handlers na camada de aplicação e associá-los aos eventos por meio de decorators.
    4. Registrar os handlers no arquivo `videos.providers.ts`.
    5. Registrar o `ApplicationService` com suas dependências, incluindo `UnitOfWork` e `DomainEventMediator`.
    6. Registrar o consumidor responsável pelos eventos externos no módulo de vídeos.
  - acoplamento ao framework:
    - o projeto utiliza mecanismos do NestJS e do `EventEmitter2` na implementação da infraestrutura de eventos.
    - trade-off arquitetural: há acoplamento do mecanismo de eventos ao framework, inclusive no uso de `EventEmitter2` dentro do `AggregateRoot` e de `@OnEvent` nos handlers.
    - benefício: aproveitar os mecanismos de registro, descoberta e injeção de dependências oferecidos pelo NestJS.
    - custo: reduzir a independência do domínio em relação ao framework.
  - arquivos úteis:
    - registro do `EventEmitter2` e `DomainEventMediator`:
      - `src/nest-modules/event-module/event.module.ts`
    - handler da camada de aplicação:
      - `src/core/video/application/handlers/publish-video-media-replaced-in-queue.handler.ts`
    - registro dos handlers:
      - `src/nest-modules/videos-module/videos.providers.ts`
    - registro do `ApplicationService` com `UnitOfWork` e `DomainEventMediator`:
      - `src/nest-modules/use-case-module/use-case.module.ts`
    - consumidor responsável pelos eventos externos:
      - `src/nest-modules/videos-module/videos.consumers.ts`
- **resumo rápido por camada**
  - Domain:
    - `src/core/shared/domain/events/domain-event.interface.ts`
      - define o contrato dos eventos de domínio e de integração.
    - `src/core/video/domain/domain-events/video-created.event.ts`
      - define o evento de criação do vídeo.
    - `src/core/video/domain/video.aggregate.ts`
      - gera eventos de domínio.
      - registra e executa handlers locais.
      - verifica as condições necessárias para publicação do vídeo.
    - `src/core/shared/domain/aggregate-root.ts`
      - gerencia os eventos e handlers associados ao agregado.
  - Application:
    - Domain Event Handler:
      - `src/core/shared/application/domain-event-handler.interface.ts`
      - define o contrato para handlers de eventos de domínio.
      - não há implementação de `DomainEventHandler` nesse bounded context para ações como envio de e-mail, comunicação entre agregados ou atualização de cache.
    - Integration Event Handler:
      - `src/core/video/application/handlers/publish-video-media-replaced-in-queue.handler.ts`
      - implementa o tratamento do evento de integração.
      - publica o evento no RabbitMQ.
    - `DomainEventMediator`:
      - `src/core/shared/domain/events/domain-event-mediator.ts`
      - gerencia a publicação e o despacho dos eventos na camada de aplicação.
      - utiliza o `EventEmitter2` como mecanismo de comunicação.
    - `ApplicationService`:
      - `src/core/shared/application/application.service.ts`
      - auxilia na coordenação das operações da camada de aplicação.
      - coordena o `UnitOfWork` e o `DomainEventMediator`.
      - participa do despacho dos eventos de domínio e de integração.
    - caso de uso:
      - executa o fluxo de upload da mídia.
        - `src/core/video/application/use-cases/upload-audio-video-medias/upload-audio-video-medias.use-case.ts`
      - utiliza o repositório para adicionar o agregado ao `UnitOfWork`.
        - `src/core/video/infra/db/sequelize/video-sequelize.repository.ts`
  - Framework — NestJS:
    - registro do `EventEmitter2` e `DomainEventMediator`:
      - `src/nest-modules/event-module/event.module.ts`
    - handler da camada de aplicação:
      - `src/core/video/application/handlers/publish-video-media-replaced-in-queue.handler.ts`
    - registro dos handlers:
      - `src/nest-modules/videos-module/videos.providers.ts`
    - registro do `ApplicationService`:
      - `src/nest-modules/use-case-module/use-case.module.ts`
    - consumidor responsável pelos eventos externos:
      - `src/nest-modules/videos-module/videos.consumers.ts`
- **observações adicionais**
  - não há implementação de `DomainEventHandler` nesse bounded context para comunicação entre agregados, envio de e-mails ou atualização de cache.
  - o projeto utiliza principalmente `IntegrationEventHandler` para encaminhar eventos ao RabbitMQ.
  - os handlers locais do agregado são diferentes dos handlers registrados na camada de aplicação:
    - os handlers locais reagem imediatamente aos eventos dentro do agregado.
    - os handlers da aplicação participam da propagação dos eventos na aplicação.
---

### mensageria - comunicacao assincrona e processamento assincrono
O fluxo de negócio e a origem dos eventos estão descritos na seção [arquitetura orientada a eventos](#arquitetura-orientada-a-eventos).  

Utilizei RabbitMQ para transportar mensagens e desacoplar o serviço administrativo do microserviço responsável pelo encoding.

Implementei uma abstração chamada IMessageBroker na camada de aplicação e um adaptador RabbitMQMessageBroker na infraestrutura. Dessa maneira, a aplicação depende de um contrato, não diretamente da implementação do RabbitMQ.

A comunicação utiliza exchanges, filas, routing keys, produtores e consumidores.

Também implementei mecanismos de tratamento de falhas, com retry e Dead Letter Queue (DLQ), para permitir o reprocessamento de mensagens quando ocorrem erros recuperáveis e encaminhar mensagens que não podem ser processadas para um fluxo separado.

- Desacoplamento: abstração IMessageBroker e adaptador RabbitMQ.
- Resiliência: retry limitado a três tentativas, atraso de cinco segundos e DLQ.
- Escalabilidade: possibilidade de executar os consumidores em processos separados da API HTTP.

resumo do fluxo:  
gestao de conteudo -> usecase -> agregado -> evento -> dispatcher -> listener -> producer -> mensagem -> rabbitmq -> consumer -> microservico-go -> mp4 -> codificar -> segmentos + manifesto MPD (MPEG-DASH) -> bucket -> producer -> rabbitmq -> consumer -> gestao de conteudo -> encoded_location 

**Modelos de mensageria**
- Message Queue: mensagens vão para uma fila e são distribuídas entre os consumidores dessa fila; cada mensagem é processada por um deles.
- Publish/Subscribe: publicação de mensagens em exchanges, distribuídas para filas conforme bindings e routing keys.
- Event Stream: não implementado neste fluxo. O RabbitMQ é utilizado para entrega de mensagens por filas, sem histórico de eventos consultável e relível pelos consumidores.  

**explicacao da implementacao na aplicacao:**
- port IMessageBroker
  - src/core/shared/application/message-broker.interface.ts
  - contrato, interface, port
  - usado pelo produtor
    - src/core/video/application/handlers/publish-video-media-replaced-in-queue.handler.ts
- adaptador RabbitMQMessageBroker
  - src/core/shared/infra/message-broker/rabbitmq-message-broker.ts
  - adaptador - driven(conduzido) - é acionado pelo sistema, como banco de dados, RabbitMQ ou GCS.
  - tem um catalogo do destino dos eventos
  - usado pelo PublishVideoMediaReplacedInQueueHandler
  - usado pelo RabbitmqConsumeErrorFilter
- produtor do pedido de encoding | handler,listener - PublishVideoMediaReplacedInQueueHandler | event - VideoAudioMediaUploadedIntegrationEvent
  - src/core/video/application/handlers/publish-video-media-replaced-in-queue.handler.ts 
  - escuta o event VideoAudioMediaUploadedIntegrationEvent da aplicacao
  - publica na fila do rabbitmq
  - configuracao - produtor - micro-videos/admin
    - exchange: amq.direct
    - routing-key: nome_do_evento_de_integracao
    - Binding do evento de encoding: o serviço administrativo publica `VideoAudioMediaUploadedIntegrationEvent` no exchange `amq.direct`. O serviço consumidor deve vincular sua fila a esse exchange usando essa mesma routing key.
  - videos-module registra ele
  - event-module registra o eventEmmitter2 e o domainEventMediator com eventEmitter2
  - utilizo o eventEmitter2 dentro do Mediator para disparar os eventos dos agregados
- consumidor do resultado do encoding | event,driver,controller - onProcessVideo | handler,listener,usecase - ProcessAudioVideoMediasUseCase
  - src/nest-modules/videos-module/videos.consumers.ts
  - monitora a fila do rabbitmq
  - configuracao - consumidor - micro-videos/admin
    - onProcessVideo
    - exchange: direct.delayed
      - rabbitmq-module cria a fila
    - routingKey: videos.convert
    - queue: micros-videos/admin
    - dead letter exchange: dlx.exchange
      - routing key dl: videos.convert
      - rabbitmq-module cria a fila e queue dead letter e faz o bind
  - resiliencia - tratamento de falhas
    - dead letter queue
    - retry
      - rabbitmq-module cria a exchange delayed usada pelo consumidor
      - Producer publicá na exchange direct.delayed, com routing key videos.convert.
      - reprocessamento de mensagens
        - src/nest-modules/rabbitmq-module/rabbitmq-consume-error/rabbitmq-consume-error.filter.ts
        - erros não reprocessáveis (`NotFoundError`, `EntityValidationError` e `UnprocessableEntityException`):
          - o filtro rejeita a mensagem sem requeue (`Nack(false)`).
          - a fila `micro-videos/admin` está configurada para encaminhar mensagens rejeitadas ao dead-letter exchange `dlx.exchange`, usando a routing key `videos.convert`.
          - o exchange `dlx.exchange` é do tipo `topic`; a configuração associa a ele a fila `dlx.queue` com a routing key `#`.
        - erros reprocessaveis
          - o filtro republica a mensagem no exchange `direct.delayed`, usando a mesma routing key.
          - adiciona o header `x-retry-count` e define um atraso de 5 segundos (`x-delay`).
          - são feitas até três tentativas de retry. Ao atingir o limite, o filtro rejeita a mensagem sem requeue, encaminhando-a para o fluxo de dead letter.
          - o exchange `direct.delayed` usa o tipo `x-delayed-message`, configurado como `direct`. O atraso depende do plugin `rabbitmq-delayed-message-exchange`, instalado pela imagem Docker do RabbitMQ.
- agregado, evento, usecase
  - Video
    - agregado
    - regra de negocio executa, evento é gerado
  - VideoAudioMediaReplaced
    - evento
  - UploadAudioVideoMediasUseCase
    - upload do video
  - ProcessAudioVideoMediasUseCase
    - atualiza video com o video processado
    - domain event mediator, appservice
- nest config
  - src/nest-modules/rabbitmq-module/rabbitmq.module.ts
    - forRoot
      - global
      - init do rabbitmq e da conexao
        - criar dead letter
        - criar exchange e queue para retry
      - exportar AmqpConnection de um submodulo
        - usado pelo adaptador do messageBroker
        - usado pelo RabbitmqConsumeErrorFilter
    - forFeature
      - registrar adaptador - driven - RabbitMQMessageBroker
        - usado pelo handler
          - src/core/video/application/handlers/publish-video-media-replaced-in-queue.handler.ts
  - src/nest-modules/videos-module
    - registrar o handler
      - src/core/video/application/handlers/publish-video-media-replaced-in-queue.handler.ts
    - registra o consumidor
      - adaptador - driver(condutor) - inicia uma ação no sistema, como uma requisição HTTP.
      - src/nest-modules/videos-module/videos.consumers.ts
  - src/app.module.ts
    - importa rabbitmq-module
    - importa videos-module com handler e consumer        
  - @golevelup/nestjs-rabbitmq
    - lib usada para integrar com rabbitmq
    - mais funcionalidades que a implementacao nativa do nest
- simulacao para teste rapido
  - src/rabbitmq-fake
  - src/rabbitmq-fake.consumer.ts
  - src/app.module.ts


**como executar:**
- orientacoes uteis:
  - env
    - RABBITMQ_REGISTER_HANDLERS
      - se true os consumidores sao registrados na aplicacao
      - config da lib '@golevelup/nestjs-rabbitmq'
  - modo standalone
    - http e consumidor em processos separados
  - docker
    - nao foi colocado como tmps, mas poderia
    - instalacao personalizada com plugin
      - plugin rabbitmq_delayed_message
      - docker/.docker/rabbitmq/Dockerfile
  - Entrypoint dos consumidores: `src/cmd/rabbitmq.ts`
- em desenvolvimento
  - 1. HTTP e consumidores juntos: env `RABBITMQ_REGISTER_HANDLERS=true` e `npm run start:dev`. 
    - Um único processo atende HTTP e consome mensagens.
    - No processo HTTP, o Nest mantém um socket HTTP aberto para receber requisições; o módulo RabbitMQ mantém uma conexão AMQP aberta para consumir mensagens. Os dois sockets podem manter o mesmo processo Node ativo.
  - 2. Só HTTP: `RABBITMQ_REGISTER_HANDLERS=false` e `npm run start:dev`. A API inicia sem consumidores.
  - como acessar em desenvolvimento
    - http://localhost:15672/
      - login: admin
- em producao
  - 1. HTTP e consumidores em processos separados
      - Processo HTTP: `RABBITMQ_REGISTER_HANDLERS=false` \+ `npm run start:prod`
      - Processo consumidor: `RABBITMQ_REGISTER_HANDLERS=true` \+ `npm run rabbitmq:consumers:prod`
      - recomendavel para producao
----

### principios de design
- Orientações para tomar decisões e avaliar se uma solução está bem estruturada.
  - por que você organizou o código dessa maneira?
- princípios específicos  
  - cqs: Command Query Separation
    - métodos ou operações devem ser ou comandos (alteram o estado) ou queries (só consultam dados), nunca ambos.
    - insert, findById
      - src/core/video/infra/db/sequelize/video-sequelize.repository.ts
  - ocp: Open Closed Principle (Princípio Aberto-Fechado)
    - componentes devem permitir (extensão) sem alterar seu código original (modificação).
    - composicao
    - heranca
    - ...
  - solid, poo
    - srp
      - uma classe deve ter apenas um motivo para mudar — ou seja, uma única responsabilidade. 
      - usecase, execute 
        - src/core/cast-member/application/use-cases/create-cast-member/create-cast-member.use-case.ts
      - mapper -> tiro do repository
        - src/core/genre/infra/db/sequelize/genre-model-mapper.ts
      - helper -> tiro do teste
        - src/core/shared/infra/testing/helpers.ts
      - .validate -> tiro de dentro da classe dependente a validacao
        - src/core/cast-member/domain/cast-member.validator.ts
        - src/core/cast-member/application/use-cases/create-cast-member/create-cast-member.input.ts
    - open/closed principle (OCP):
      - componentes devem permitir (extensão) sem alterar seu código original (modificação).
      - Composição
        - injeção no construtor que segue contrato
          - src/core/cast-member/application/use-cases/create-cast-member/create-cast-member.use-case.ts
      - heranca
        - InMemorySearchableRepository
          - personalizar o comportamento do filtro e da ordenacao
          - src/core/shared/infra/db/in-memory/in-memory.repository.ts
          - src/core/genre/infra/db/in-memory/genre-in-memory.repository.ts
        - SearchParams -> entrada repository method search
          - filter -> personalizar sanitizacao do filtro
          - src/core/shared/domain/repository/search-params.ts
          - src/core/category/domain/category.repository.ts
          - src/core/category/infra/db/sequelize/category-sequelize.repository.ts
        - config extende NestConfigModule
          - src/nest-modules/config-module/config.module.ts
        - validacao extende ClassValidatorFields
          - src/core/cast-member/domain/cast-member.validator.ts
        - custom error extende BaseValidationError
          - src/core/shared/domain/validators/validation.error.ts 
        - objeto de valor extende ImageMedia
          - src/core/video/domain/banner.vo.ts 
    - liskov substitution principle (LSP):
      - uma implementação deve respeitar o comportamento que o código espera do tipo que ela substitui.
      - Corretude: Manter o funcionamento esperado do sistema sem introduzir erros ou efeitos colaterais.
    - Interface Segregation Principle, ISP
      - uma interface grande deve ser dividida em interfaces menores e específicas, para que clientes não sejam forçados a depender de métodos que não usam.
      - IRepository e ISearchableRepository separados
    - dip: dependency inversion principle (inversão de dependência)
      - ao invés de módulos de alto nível dependerem diretamente de módulos de baixo nível, ambos passam a depender de abstrações.
      - depender de abstrações e não de implementações concretas
      - exemplo:
        - usecase
          - constructor
            - repository
        - repository
          - constructor
            - sequelize
  - modularizacao
    -  organizar o sistema em módulos, agrupando artefatos relacionados e definindo limites e interfaces entre eles.
      - coesao
    - ex
      - /core e /nest-modules
      - /video
      - /video-module
  - inversao de controle
    - Inversão de Controle (IoC): princípio em que um componente deixa de controlar diretamente parte do fluxo ou da criação de dependências; esse controle passa para outro componente ou framework.
      - Nativo do NestJS, injetando serviços, repositórios e casos de uso via construtores e provedores (providers/useFactory).
      - Injeção de Dependência (DI): técnica de IoC em que um objeto recebe suas dependências de fora, por exemplo, pelo construtor.
        - design pattern
      - Inversão de Dependência (DIP): princípio do SOLID: módulos de alto nível e de baixo nível devem depender de abstrações, não diretamente uns dos outros.

--- 

### livro: Patterns of Enterprise Application Architecture, de Martin Fowler (2002).
- Padrões de arquitetura de aplicações empresariais
- Padrões arquiteturais orientam a estrutura maior do sistema e como suas partes se organizam.
- repository
  - separa o acesso e a persistência dos dados das regras de negócio, oferecendo uma interface para buscar e salvar entidades sem expor detalhes do banco ou ORM.
    - abstrair, desacoplar
    - src/core/video/domain/video.repository.ts
    - src/core/shared/domain/repository/repository-interface.ts
- unit of work
  - Mantém uma lista dos objetos afetados por uma transação de negócio, coordena a gravação das alterações e resolve problemas de concorrência.” Martin Fowler — Unit of Work
  - src/core/shared/infra/db/sequelize/unit-of-work-sequelize.ts
    - No projeto, o Unit of Work gerencia a transação do banco: inicia, confirma ou desfaz as alterações, enquanto os repositórios fazem as gravações dentro dela. O IUnitOfWork define o contrato, e o UnitOfWorkSequelize o implementa usando o Sequelize. Assim, a aplicação depende da abstração, não diretamente do ORM. O Unit of Work também registra agregados envolvidos no fluxo de eventos. Seu método do() executa um callback dentro de uma transação. No fluxo com ApplicationService, ele coordena a execução do callback e chama o Unit of Work para iniciar ou encerrar a transação.
    - start, do, commit, rollback
  - conceitos
    - Transação: conjunto de operações tratado como uma unidade.
    - Negócio: atividade que o sistema realiza, como cadastrar um vídeo.
    - Transação de negócio: conjunto de operações que realiza uma atividade do sistema.
    - Atomicidade: garantir que as operações sejam aplicadas por completo ou que nenhuma seja aplicada.
    - Coordena: organiza quando e como as alterações são gravadas no banco.
    - Concorrência: situação em que operações simultâneas tentam alterar os mesmos dados, podendo gerar conflitos
  - extra
    - a implementação usa o nome Unit of Work, mas seu papel principal aqui é controlar a transação do banco e reunir agregados para eventos — não implementar por completo a descrição clássica do Fowler.
    - O Unit of Work aparece em Patterns of Enterprise Application Architecture, de Martin Fowler (2002). Fowler o descreve como um padrão que acompanha as alterações feitas durante uma transação de negócio. Referência do Fowler


--- 

### livro: Design Patterns: Elements of Reusable Object-Oriented Software, da Gang of Four (GoF)
- Soluções reutilizáveis para problemas recorrentes de design no código.
  - qual problema de implementação esse padrão resolve?
  - tratam de soluções em partes menores do software
  - Focam em microdecisões de design
- Padrões GoF (Gang of Four):
  - padrao criacional
    - abstraem o processo de criação de objetos.
    - Factory Pattern
      - centraliza a criação de objetos, escondendo os detalhes de como são construídos.
      - src/core/category/domain/category.aggregate.ts
        - metodo estatico de criacao
      - src/core/category/domain/category-fake.builder.ts
        - builder
        - testes
  - padrao estrutural
    -  tratam da composição de classes e objetos para formar estruturas maiores.
    - adapter
      - componente que faz a conversão entre interfaces incompatíveis, permitindo que dois componentes se comuniquem.
      - src/core/shared/infra/storage/google-cloud.storage.ts
        - Ele implementa a interface IStorage e adapta o SDK do Google Cloud Storage para o formato esperado pela aplicação.
  - padrao comportamental
    - tratam da interação e da distribuição de responsabilidades entre objetos.
    - mediator
      - define um objeto que encapsula como um grupo de objetos interage.
      - envolve objetos se comunicando indiretamente
      - o foco é coordenar interações
      - serve para reduzir o acoplamento entre objetos
      - src/core/shared/domain/events/domain-event-mediator.ts
        - Então, o DomainEventMediator atua como mediador do despacho: o agregado não precisa conhecer os handlers. O EventEmitter2 é o mecanismo que mantém as inscrições e notifica esses handlers — comportamento associado ao Observer.
        - appService, domainEventMediator, unit of work, repository, agregado, events, handlers
        - nestjs usa eventEmitter2 pra registrar eventos e handlers de forma facil
    - observer
      - um objeto publica uma mudança e seus inscritos são notificados.
      - EventEmitter2 permite registrar handlers para eventos e chamá-los quando esses eventos são emitidos.
        - mecanismo
      - é um padrão comportamental

---

### persistence layer
- camada de persistência.
  - É responsável por armazenar, recuperar e gerenciar dados persistentes da aplicação, independentemente do tipo de tecnologia utilizada (bancos, arquivos, filas, caches, buscadores).
  - tipos
    - Database: Armazena dados estruturados ou semi-estruturados para consulta e manipulação (ex: MySQL, PostgreSQL, MongoDB).
    - Storage: Guarda arquivos binários como imagens, vídeos e documentos (ex: Amazon S3, Google Cloud Storage).
    - Cache: Memória temporária para acelerar leituras rápidas (ex: Redis, Memcached).
    - Fila/Mensageria: Gerencia comunicação assíncrona entre sistemas (ex: RabbitMQ, Kafka).
    - Buscador (Search Engine): Permite busca e indexação eficiente de grandes volumes de texto (ex: Elasticsearch).
      - Busca: localizar informações usando critérios, como texto ou filtros.
        - Critério: regra ou condição usada para decidir quais resultados correspondem à busca, como “título contém ação”.
      - Indexação: organizar e registrar informações em um índice para tornar a busca mais rápida.
        - Índice: estrutura organizada com referências aos dados, que ajuda a encontrá-los mais rápido.
- database
  - banco de dados relacional
    - mysq
      - dados estruturados
      - index
        - Um índice é como uma lista ordenada que ajuda o banco a encontrar registros sem verificar cada linha da tabela.
        - o índice também pode acelerar consultas, mas não precisa ser usado explicitamente no código. O banco decide quando aproveitá-lo. 
          - Neste projeto, o repositório filtra mídias por video_id, por exemplo ao excluir as mídias de um vídeo. Como video_id é a primeira coluna do índice composto (video_id, video_related_field), o banco pode usar esse índice nessa consulta.
        - audio-video-media.model.ts (src/core/video/infra/db/sequelize/audio-video-media.model.ts:25): índice único composto em video_id e video_related_field.
        - image-media.model.ts (src/core/video/infra/db/sequelize/image-media.model.ts:24)
      - integridade referencial
        - Integridade referencial é a garantia de que uma referência entre tabelas aponta para um registro existente — por exemplo, que o video_id de uma mídia corresponde a um vídeo cadastrado.
        - No seu caso, isso é garantido pela chave estrangeira (ForeignKey)
      - constrains
    - tabelas
      - videos
      - categories
      - genres
      - cast_members
      - image_medias
      - audio_video_medias
      - category_video — relaciona vídeos e categorias
      - genre_video — relaciona vídeos e gêneros
      - cast_member_video — relaciona vídeos e membros do elenco
      - category_genre — relaciona categorias e gêneros
    - cardinalidade
      - Cardinalidade mostra quantos itens de um grupo podem se ligar a itens de outro grupo.
        | Relação | Cardinalidade no projeto |
        |---|---|
        | Vídeo ↔ Categoria | N:N — um vídeo pode ter várias categorias, e uma categoria pode estar associada a vários vídeos. |
        | Vídeo ↔ Gênero | N:N — um vídeo pode ter vários gêneros, e um gênero pode estar associado a vários vídeos. |
        | Vídeo ↔ Membro do elenco | N:N — um vídeo pode ter várias pessoas no elenco, e uma pessoa pode participar de vários vídeos. |
        | Gênero ↔ Categoria | N:N — um gênero pode estar relacionado a várias categorias, e uma categoria a vários gêneros. |
        | Vídeo → Mídias de imagem | 1:N, com até uma mídia de cada tipo: banner, thumbnail e thumbnail-half. |
        | Vídeo → Mídias de áudio/vídeo | 1:N, com até uma mídia principal e um trailer. |

        Referências no código: 
        VideoModel (src/core/video/infra/db/sequelize/video.model.ts)
        Video aggregate (src/core/video/domain/video.aggregate.ts)
        GenreModel (src/core/genre/infra/db/sequelize/genre-model.ts)
        ImageMediaModel (src/core/video/infra/db/sequelize/image-media.model.ts)AudioVideoMediaModel (src/core/video/infra/db/sequelize/audio-video-media.model.ts).
    - orm
      - ORM significa Object-Relational Mapping (“Mapeamento Objeto-Relacional”): 
        - é uma técnica que permite manipular bancos de dados relacionais usando objetos nas linguagens de programação, facilitando a conversão entre dados do banco e objetos do código.
        - produtividade, portabilidade entre bancos
      - sequelize
      - models
        - src/core/video/infra/db/sequelize/video.model.ts
      - padrao de persistencia
        - Active Record:  
          - os modelos representam registros e oferecem operações de persistência.
          - o objeto sabe persistir a si mesmo
        - Data Mapper: 
          - as entidades do domínio não precisam conter métodos de persistência.
          - essa responsabilidade fica em um componente separado.
    - repository 
      - IRepository
        - crud
        - src/core/video/domain/video.repository.ts
      - ISearchableRepository
        - filter, sort, paginate
        - src/core/video/infra/db/sequelize/video-sequelize.repository.ts
    - mapper
      - src/core/video/infra/db/sequelize/video-model.mapper.ts
        - uma camada que converte dados entre os objetos do dominio e o banco, mantendo-os separados.
          - manter o domínio independente do banco e do Sequelize.
        - toDomain
        - toModel
        - livro é Patterns of Enterprise Application Architecture, de Martin Fowle
    - transaction
      - Transação é um conjunto de operações no banco tratado como uma única unidade.
      - src/core/video/infra/db/sequelize/video-sequelize.repository.ts
        - .update() muda muitas tabelas
      - acid
      - unit of work
        - abstracao para gerenciar na camada de aplicacao
        - start, rollback, commit
    - migration
      - migração é uma mudança versionada no banco de dados.
        - A ideia das migrações é registrar cada mudança em um script versionado e aplicar esse mesmo script nos ambientes.
        - evitar sql manual em diferentes ambientes
        - Martin Fowler — Evolutionary Database Design
      - model vs migration
        - model:  o ORM cria/altera o banco com base nos Models.
          - usado pelos testes
        - migration: você cria arquivos que descrevem cada alteração no 
        banco.
          - usadas em produção e desenvolvimento
      - observacao: 
        - env/.env 
          - mysql
          - DB_AUTO_LOAD_MODELS=false e sem sequelize.sync, evita conflito entre migrations e com o array de models do orm sequelize carregados na inicialização nest
          - recomendado para producao e desenolvimento
        - os testes usam DB_AUTO_LOAD_MODELS=true e sem migrations
        - eu posso mudar o banco via .env* ou nos tests via config-module
          - alguns testes usam a configuração do banco direto, sem env
        - docker
          - para mysql persistente usar o docker-compose.dev.yaml
      - umzug
        - configuração
          - src/core/shared/infra/db/sequelize/migrator.ts
            - cli no core
          - src/migrate.ts
            - no nestjs usando a cli
        - migrations
          - src/core/*/infra/db/sequelize/migrations
        - comando
          ```bash
              # migration umzug
              - mostra as funcionalidades disponiveis do umzug
                - dev
                  - npm run migrate:ts:with-paths
                - produção
                  - npm run migrate:js
              - ver funcionalidades disponiveis do create
                npm run migrate:ts:with-paths create -- --help

              - cria migration
                - dar um nome sugestivo, do que está sendo feito
                - mover para a pasta do modulo correspondente
                npm run migrate:ts:with-paths create -- --name create-categories-table.ts --folder ./src

              - mostra migrations pendentes
                - npm run migrate:ts:with-paths pending
              - aplica migrations pendentes
                - npm run migrate:ts:with-paths up
              - desfaz migrations
                - npm run migrate:ts:with-paths down               # desfaz apenas a última migration
                - npm run migrate:ts:with-paths down -- --step 2   # desfaz as 2 últimas migrations
                - npm run migrate:ts:with-paths down -- --to 0   # desfaz todas as migrations, volta ao estado inicial
            ```
- storage
  - google cloude storage - assets(imagens, videos)
  - caso de uso nesse projeto:
    - upload do video principal, trailer, imagens
    - Processo de Upload e Publicação de Vídeos
      1. Um funcionário ou administrador faz o upload do arquivo de áudio ou vídeo no microserviço de gestão de conteúdo.
      2. O arquivo é armazenado em um bucket (armazenamento na nuvem).
      3. O sistema dispara um evento indicando que o arquivo de áudio/vídeo foi modificado e publica esse evento no RabbitMQ.
      4. O microserviço video-encoder, escrito em Go, consome o evento do RabbitMQ, baixa o arquivo original do Google Cloud Storage e realiza o encoding. Depois, salva o arquivo encodado no bucket e publica um novo evento no RabbitMQ com o caminho do arquivo processado. O microserviço video-admin consome esse evento e atualiza o vídeo correspondente com o novo caminho e o status do processamento.
      5. O microserviço administrativo possui um consumidor do RabbitMQ que lê esse evento, e então atualiza o vídeo correspondente:
        - Atualiza o status e o caminho do arquivo já encodado no value-object: vídeo ou trailer no agregado vídeo.
      6. Se o vídeo atender a todos os critérios necessários (ex: ter os arquivos de vídeo/trailer processados), ele é atualizado para o status de "published" (publicado).
    - arquivos uteis relacionados
      - contrato
        - src/core/shared/application/storage.interface.ts
      - adaptador
        - src/core/shared/infra/storage/google-cloud.storage.ts
      - caso de uso: upload do video ou audio
        - src/core/video/application/use-cases/upload-audio-video-medias
      - caso de uso: lidar com o resultado do encoded
        - src/core/video/application/use-cases/process-audio-video-medias
      - registra IStorage com o adapter GoogleCloudStorageSdk
        - src/nest-modules/shared-module/shared.module.ts
  - extra
    - erro sdk google: token expirado
      - precisei atualizar a data do container, alterando o volume no docker compose
    - o caso de uso de video cria sem upload  
      - src/core/video/application/use-cases/update-video

---

### framework: nestjs
- framework nestjs
  -  nestjs é um framework para criar aplicações server-side eficientes e escaláveis com Node.js. Ele usa TypeScript e, por padrão.
  - Ele fornece uma estrutura para organizar o código em módulos, controllers e services, além de recursos para criar APIs.
  - Express é um framework web para Node.js. Ele recebe requisições HTTP e ajuda a definir como a aplicação responde a elas.
  - detalhes
    - versão da cli: @nestjs/cli@10.1.17
    - comandos
      - inicializa um novo projeto
        - nest new nest
          - select: npm
      - novo modulo
        - npx nest g module shared
- api rest sobre o http
  - API: interface para sistemas se comunicarem.
  - REST: estilo de arquitetura para organizar essa comunicação.
  - HTTP: protocolo usado para enviar as requisições e respostas.
- recursos, funcionalidades nestjs
  - controllers
    - rest
      - recursos
        - categories
        - genres
        - cast members
        - videos
        - src/nest-modules
        - níveis de maturidade REST costumam ser apresentados pelo Modelo de Richardson:
          1. Nível 0 — um endpoint: usa HTTP como transporte, mas concentra as operações em um único endpoint, muitas vezes enviando comandos no corpo da requisição.
          2. Nível 1 — recursos: organiza a API em URLs para recursos, como /videos e /categorias.
          3. Nível 2 — métodos e códigos HTTP: usa métodos como GET, POST, PUT e DELETE, além de códigos de resposta adequados.
          4. Nível 3 — hypermedia (HATEOAS): as respostas incluem links que indicam ações ou recursos relacionados disponíveis.
      - teste manual com client rest
        - api.http
  - pipe
    - ParseUUIDPipe
      - src/nest-modules/videos-module/videos.controller.ts
    - ValidationPipe configurado globalmente
      - class-validator
        - validação do dto, parametros
      - class-transform 
        - transformacao do body para o formato do dto do usecase
      - src/nest-modules/videos-module/videos.controller.ts
  - interceptor
    - WrapperDataInterceptor
      - envolver saida do category get com a propriedade data
    - ClassSerializerInterceptor
      - class-transform para transformar a data para toIsoString
      - src/nest-modules/shared-module/collection.presenter.ts
      - src/nest-modules/shared-module/pagination.presenter.ts
      - src/nest-modules/genres-module/genres.presenter.ts
  - filter
    - capturar execeções do dominio
      - not found id no usecase, repository update
  - injeção de dependencia
    - Injeção de dependência é quando uma classe recebe de fora os objetos ou serviços de que precisa, em vez de criá-los por conta própria.
      - Por exemplo, um caso de uso precisa de um repositório. O NestJS pode fornecer esse repositório ao caso de uso. Isso facilita trocar implementações e testar cada parte separadamente.
    - scope.request
      - appService
      - unit of work
      - src/nest-modules/shared-module/shared.module.ts
  - global pipes, interceptors, filters
    - src/nest-modules/global-config.ts
- libs compativeis
  - class-transformer
    - usado na serialização do output do controller
      - wrapper de dados
      - transformacao de dados
  - class-validator
    - usado no core e no controller para validar entradas
- nest-modules/shared-module
  - Pasta com recursos compartilhados da camada Nest: storage, presenters genéricos, filters, interceptor e helpers de teste.
  - O SharedModule em si registra globalmente apenas o serviço de storage.
- upload de arquivo
  - decorator, interceptor, multer, express, content-type: multipart/data-form
  - src/nest-modules/videos-module/videos.controller.ts
- eventos
  - framework
    - events, handlers
    - integrar os eventos do dominio com nest
      - usa @nestjs/event-emitter para configurar e integrar o emissor de eventos ao NestJS. 
        - Por baixo, ele usa eventemitter2
    - nest tem decorator pra registrar evento e handler
    - nest implementa o pattern observer com eventEmitter2
    - ao carregar o eventEmitter2 do pacote nest, ele registra o servico de forma global no container de servicos
  - aplicacao
    - O DomainEventMediator recebe o eventEmitter2 do Nest injetado que é a instância fornecida por @nestjs/event-emitter.
- Observable
  - No RxJS é um tipo que representa um fluxo de valores ao longo do tempo.

----

### autenticacao e autorizacao
- conceito
  - identificação: Ação de informar qual usuário você é.
  - Autenticação: Processo de verificar se a identidade informada por um usuário é legítima.
  - Autorização: concessão ou verificação de direitos para acessar recursos ou executar ações.
    - Keycloak emite o access token: concede ao cliente um token para acessar recursos conforme as configurações e permissões aplicáveis. Isso é autorização no contexto do OAuth.
    - CheckIsAdminGuard verifica admin-catalog: decide se o usuário pode executar aquela ação. Isso é autorização de acesso à rota.
  - Permissão é o direito concedido: por exemplo, poder editar vídeos.
  - SSO: se o usuário entra uma vez no Keycloak e depois acessa outras aplicações sem fazer login novamente, isso é Single Sign-On. O Keycloak mantém uma sessão que pode ser usada por vários clientes.
  - seguranca
- keycloak
  - uma solução de gerenciamento de identidade e acesso (Identity and Access Management, IAM). Ele centraliza o login dos usuários e ajuda aplicações e serviços a controlar o acesso a recursos protegidos
    - O Keycloak ajuda a controlar esse acesso por meio de autenticação e autorização.
    - acesso: inclui administrar permissões e decidir se um acesso será permitido.
    - tem os clients, users, roles, rbac, OAuth + OIDC
  - usado para testar o fluxo de autenticacao e autorizacao com a aplicacao backend, quem vai usar ele vai ser o frontend
  - OAuth 2.0 (Autorização)
    - OAuth 2.0 tem vários fluxos, e todos são formas de obter um access token — isto é, uma autorização para acessar recursos. Mas isso não significa que em todos o usuário veja uma tela para conceder permissões.
  - OpenID Connect - OIDC (Autenticação)
    - Adiciona uma camada de identidade e autenticação sobre o OAuth 2.0.
    - É construído em cima do OAuth 2.0 e emite um ID token (geralmente no formato JWT) que confirma quem é o usuário. Também oferece um endpoint UserInfo para buscar dados do perfil.
  - gerar token jwt
  - roles
    - admin-catalog
      - gestao de videos no micro-admin-videos
    - assinante
  - config
    - docker 
      - docker compose -f ./docker/docker-compose.keycloak.yaml up
          - sudo chmod -R 777 docker/.docker/keycloak_data
            - fazer isso se necessario
      - extra_hosts
        - permite criar um apelido de endereço para um host dentro do contêiner.
        - usei para a aplicacao micro-video conseguir acessar o keycloak 
          atraves do host.docker.internal no api.http
          - docker/docker-compose.yaml
      - localhost:8080
        - admin
        - admin
      - mapeia o volume keycloak, talvez quando iniciar nao precisar criar o realm, client, user
        - versionei o banco do keycloak, estrutura ja esta montada
        - realm custom, client, user, realm role, role associada ao user
- fluxo OAuth — Resource Owner Password Credentials, Password Grant (keycloak - Direct Access Grant):
  1. O cliente envia username e password ao endpoint de tokens do Keycloak.
  2. O Keycloak autentica o usuário e retorna um access_token.
  3. O cliente envia esse token ao backend no header Authorization: Bearer ....
  4. O AuthGuard valida o token e coloca seu conteúdo em request.user.
  5. O CheckIsAdminGuard verifica se o usuário tem a role admin-catalog.
  6. Se as verificações passarem, o controller executa a operação e retorna a resposta.
  - ![oi](docs/digrama-mermaid-autenticacao-autorizacao.png)
- nest
  - guard
    - src/nest-modules/auth-module/auth.module.ts
    - autenticacao
      - verificar os tokens jwt com a chave publica 
        - import { JwtModule } from '@nestjs/jwt';
      - UnauthorizedException, 401
      - src/nest-modules/auth-module/auth.guard.ts
    - autorizacao
      - src/nest-modules/auth-module/check-is-admin.guard.ts
      - verificar se tem a permissao admin-catalog
      - 401, 403, nestExceptions 
    - testar authGuard 
      - src/nest-modules/categories-module/categories.controller.ts
  - criptografia 
    - assinatura digital
        - rsa256
          - Ele é um algoritmo de criptografia assimétrica projetado especificamente para criptografar dados e gerar assinaturas digitais, enquanto a criação de hashes depende de funções matemáticas unidirecionais como o SHA-256.
          - Para assinar um documento com RSA, o sistema primeiro usa um algoritmo externo para gerar o hash da mensagem. Em seguida, o RSA aplica sua chave privada sobre esse resumo para criar uma assinatura que qualquer pessoa pode validar usando a chave pública.
            - criptografia: esconder
            - hash: validar a integridade do arquivo
        - chave publica e privada
    - config .env
      - JWT_PUBLIC_KEY
        - vem do keycloak
          - endpoints
            - olhar api.http
            - xc5
              - chave publica
      - JWT_PRIVATE_KEY
        - esta no keycloak
  - testar autenticacao e autorizacao se caso eu nao usasse keycloak
    - src/nest-modules/auth-module/auth.controller.ts
    - src/nest-modules/auth-module/auth.service.ts
- scripts
  - usar para 
    - teste e2e
    - gerar chave e token para testar fluxo sem o keycloak
  - script para criar chave publica e privada com rs256
    - lib nativa crypto do node
    - atualizar env
  - script para gerar token jwt assinado com a chave privada
    - lib jsonwebtoken 
  - /crypto
    - pasta com os scripts
    - node crypto/create-rsa.js
      - colar no env
    - node crypto/generate-token.js

----

### lancar, capturar e tratar excecoes
- conceitos
  - Defeito (defect): imperfeição em um artefato do software (código, projeto ou requisito) que pode provocar um comportamento incorreto.
    - Exemplo: a validação da idade não verifica se o valor é negativo.
  - Erro (error): ação humana equivocada ou estado interno incorreto produzido por essa ação.
    - Exemplo: o desenvolvedor implementa uma condição de validação incorreta.
  - Falha (failure): comportamento observável do sistema que não corresponde ao comportamento esperado.
    - Exemplo: a aplicação aceita e grava uma idade negativa no banco.
  - Exceção (exception): mecanismo da linguagem ou do programa para representar e sinalizar uma situação excepcional durante a execução.
    - Exemplo: a validação lança ValidationError quando recebe uma idade negativa.
    - exceção não é necessariamente consequência de uma falha. Ela também pode ser utilizada corretamente para impedir que uma falha aconteça.
  - Notification Pattern: É um padrão de design de software usado para coletar e acumular múltiplos erros de validação em um único objeto durante um processo, sem interromper a execução a cada problema encontrado.
    - Na prática: Substitui o lançamento repetido de exceções por uma lista única de pendências entregue de uma só vez ao final da verificação.
- exceptions
  - core
    - src/core/shared/domain/errors/not-found.error.ts
    - src/core/shared/domain/validators/validation.error.ts
      - EntityValidationError
      - SearchValidationError
      - LoadEntityError
    - src/core/cast-member/domain/cast-member-type.vo.ts
  - nest framework
    - BadRequestException | 400 | Requisição ou dados inválidos |
    - UnauthorizedException | 401 | Usuário não autenticado ou token inválido |
      - src/nest-modules/auth-module/auth.guard.ts
    - ForbiddenException | 403 | Usuário autenticado, mas sem permissão |
      - src/nest-modules/auth-module/check-is-admin.guard.ts
    - NotFoundException | 404 | Recurso não encontrado |  
      - src/nest-modules/shared-module/filters/not-found-error.filter.ts
    - ConflictException | 409 | Conflito, como tentar cadastrar algo duplicado |
    - UnprocessableEntityException | 422 | Dados entendidos, mas rejeitados por validação ou regra |
      - src/nest-modules/shared-module/filters/entity-validation-error.filter.ts
    - filter
      - capturar/tratar exceptions 
      - src/nest-modules/global-config.ts
- mecanismos, patterns de tratamento de erros
  - throw sinaliza o problema interrompendo o fluxo atual.
  - try/catch captura a exceção para tratá-la, convertê-la ou relançá-la.
  - either
    - Either é um tipo que representa um valor de uma entre duas alternativas possíveis, geralmente um erro (Left) ou um resultado bem-sucedido (Right).
      - evitar lancar excecao, interromper o fluxo com throw
    - exemplos
      - src/core/cast-member/application/validations/cast-members-ids-exists-in-database.
      validator.ts
      - src/core/cast-member/domain/cast-member-type.vo.ts
      - src/core/cast-member/domain/cast-member.repository.ts
      - src/core/genre/application/validations/genres-ids-exists-in-database.validator.ts
      - src/core/video/application/use-cases/create-video/create-video.use-case.ts
      - src/core/shared/domain/validators/media-file.validator.ts
      - src/core/video/domain/banner.vo.ts
  - notification
    - acumular erros na entidade e no final fazer algo no usecase
    - acumular vários problemas de validação sem interromper imediatamente o processamento.
    - exemplos
      - src/core/cast-member/application/use-cases/create-cast-member/create-cast-member.use-case.ts
      - src/core/shared/domain/validators/notification.ts

---

### validações
- validações
  - separação das validações de dominio(regras de dominio) vs validações de sintaxe
  - validacoes em diferentes camadas
    - entidade valida regra de negocio
      - src/core/genre/domain/genre.aggregate.ts
      - src/core/genre/domain/genre.validator.ts
    - dto do usecase valida a sintaxe
      - src/core/genre/application/use-cases/create-genre/create-genre.input.ts
      - src/core/genre/application/use-cases/create-genre/create-genre.use-case.ts
    - controller dto
      - src/nest-modules/genres-module/genres.controller.ts
      - pipeGlobal
    - mapper, hidratacao
      - src/core/cast-member/infra/db/sequelize/cast-member-sequelize.ts
  - class-validator
    - categoryRules
    - CastMemberRules
  - joy validator
    - configModule - variaveis de ambiente
    - src/nest-modules/config-module/config.module.ts
---

### configuracoes de qualidade
- Configuração de Qualidade (QA)
  - Configurações de qualidade são os ajustes e as regras das ferramentas que verificam se o código atende aos critérios do projeto, como tipagem correta, testes e formatação consistente.
    - como você garante qualidade, integridade do codigo, execução consistente e manutenção?
  - conceito
    - configuracao
      - Configuração é o ajuste ou a definição de como algo deve funcionar.
      - Nesse título, são as definições das ferramentas: por exemplo, configurar o Jest para exigir pelo menos 80% de cobertura de testes.
    - qualidade
      - “grau de perfeição, precisão ou conformidade a certo padrão”.
      - qualidade é o grau em que o código atende aos critérios esperados pelo projeto — como tipagem correta, testes passando, regras do ESLint respeitadas e formatação consistente.
        - No seu exemplo, o padrão é definido por critérios como tipagem correta, testes e regras de código. “Qualidade” é o quanto o código atende a esses critérios.
- typescript (tipagem)
  - Criado um script NPM chamado tsc:check que execute o compilador do TypeScript apenas para verificação (sem gerar build), garantindo que não existam erros de tipagem no projeto.
- eslint (regras de código)
- prettier (formatação automatica baseada nas regras)
- cobertura de testes
  - Configurado o Jest para que a execução falhe caso a cobertura de código (code coverage) seja inferior a 80%.
  - foi usado apenas para o teste de integração e unidade
  - npm run test:cov
---

### testes
  - Esta seção apresenta os testes, eles sao usados para verificar o comportamento da aplicação, encontrar problemas e aumentar a confiança nas alterações do código.
  - piramidade de testes
    - A pirâmide de testes representa uma estratégia de testes em camadas:
      - Base — testes unitários: muitos; verificam partes pequenas e isoladas do código.
      - Meio — testes de integração: verificam se partes, como serviço e banco, funcionam juntas.
      - Topo — testes end-to-end (E2E): poucos; simulam o uso da aplicação de ponta a ponta.
      - A ideia é ter mais testes rápidos e isolados e menos testes amplos, que tendem a ser mais lentos e custosos.
    - A pirâmide de testes ficou conhecida por meio do livro Succeeding with Agile: Software Development Using Scrum, de Mike Cohn, publicado em 2009.
    - unidade, integracao, e2e 
      - unitário
        - src/core/cast-member/application/use-cases/create-cast-member/__tests__/create-cast-member.use-case.spec.ts
      - integração
        - src/core/cast-member/application/use-cases/create-cast-member/__tests__/create-cast-member.use-case.int-spec.ts
      - e2e
        - test/cast-members
    - Estratégias e práticas de teste
  - tdd(test driven development)
    - (Test-Driven Development, desenvolvimento orientado a testes), é uma prática em que se escreve um teste antes do código, implementa-se o necessário para fazê-lo passar e depois se melhora o código. O ciclo é: vermelho → verde → refatorar.
     - TDD é uma prática de desenvolvimento
      - Prática: é uma maneira de trabalhar aplicada durante o desenvolvimento.
  - triple aaa(arrange, act, assert)
    - AAA é uma forma de organizar um teste em três etapas:
      - Arrange (preparar): configura os dados e dependências.
      - Act (agir): executa a função testada.
      - Assert (verificar): confere o resultado.
    - Exemplo: preparar uma idade, chamar a validação e verificar se ela rejeita um valor negativo.
    - Organização dos testes
  - padrões e recursos de apoio a testes
    - InMemoryRepository
      - reduzir a quantidade de mocks inline
      - acelerar a velocidade
      - usado nos testes de unidade
      - src/core/video/infra/db/in-memory/video-in-memory.repository.spec.ts
      - src/core/shared/infra/db/in-memory/in-memory.repository.ts
    - mocks
      - objeto falso
    - spy
    - Test Data Builder(Gof - criacional)
      - Test Data Builder é uma técnica para criar dados de teste por meio de um objeto construtor. Ele fornece valores padrão e permite alterar apenas os campos importantes para cada teste.
        - esconder detalhes de criacao do agregado no teste
      - CategoryFakeBuilder
      - fluent pattern
        - CategoryFakeBuilder
        - ValidatorRules
    - fixtures (configuração para teste, arranges)
      - fixture é o conjunto de dados e configurações preparados para um teste. Pode ser reutilizada em vários testes.
        - Arrange é a etapa do teste em que você prepara os dados e as dependências. Uma fixture é um dado ou conjunto de configurações que pode ser usado nessa preparação.
          - Ou seja, a fixture pode ser usada durante o Arrange, mas Arrange é a etapa inteira.
      - src/nest-modules/genres-module/testing/genre-fixture.ts
      - teste de integração, e2e
    - helpers
      - src/core/shared/infra/testing/helpers.ts
        - teste de unidade e integração
        - config para sequelize
      - src/nest-modules/shared-module/testing/helpers.ts
        - teste de integração e e2e
        - config sequelize, aplicacao nest
      - src/nest-modules/shared-module/testing/supertest-extend.ts
        - atalho para autenticar rotas protegidas
        - teste e2e
  - tecnologia
    - jest
      - arquivo de configuracao diferente para unit, integration e e2e
      - jest-setup.ts -> arquivo codigo na inicializacao
    - sqlite
      - acelerar os testes de unidade e integracao
      - em memoria
  - como executar
      - teste de unidade, integração
        - jest, arquivo de configuracao
          - jest.config.ts
        - criar /envs/.env.test com base no .env.test.example
          - sqlite inmemory
        - npm run test
          - se NODE_ENV estiver undefined ou null, o Jest define como 'test'.
          - ![Exemplo de pirâmide de testes – unidade e integração](docs/teste-unidade-integracao.png)
      - teste end-to-end(e2e)
        - jest, arquivo de configuracao
          - test/jest-e2e.config.ts
        - criar /envs/.env.e2e com base no .env.e2e.example
        - usar docker-compose.yaml
          - mysql em memoria
        - npm run test:e2e:runInBand
          - os testes foram projetos para funcionar só de forma sequencial para não dar conflito ao mudar o mesmo schema
          - Para npm run test:e2e:runInBand, o test/jest-setup.ts sobrescreve o valor de NODE_ENV para e2e
            - ![Exemplo de teste E2E – execução e verificação](docs/teste-e2e.png)

----

### configuracao: variaveis de ambiente e env
- conceitos
  - configuração: valores que determinam como a aplicação funciona.
    - configuração: é o arranjo de elementos ou ajustes que define a forma ou o funcionamento de algo. 
  - uma forma de fornecer esses valores à aplicação.
    - Arquivo de configuração: por exemplo, config.json ou config.yaml.
    - Argumentos na inicialização: por exemplo, npm start -- --port=3000.
    - Serviço externo de configuração ou segredos: a aplicação busca os valores ao iniciar.
    - Variáveis de ambiente: são pares de nome e valor fornecidos ao processo da aplicação. Em Node.js, ficam disponíveis em process.env; no NestJS, o ConfigService permite lê-las. 
      - .env
        - Um arquivo .env é uma forma comum de carregá-las durante o desenvolvimento
        - um arquivo que lista variáveis de ambiente, geralmente usado no desenvolvimento local.
  - Separar configurações do código permite usar o mesmo código em diferentes ambientes, trocar valores como a URL do banco e reduzir o risco de expor credenciais no repositório.
- config no projeto
  - desenvolvimento
    - arquivos de configuracao
      - envs/.env
    - core
      - src/core/shared/infra/config.ts
        - usado pelos testes
        - dotenv
          - carregar variveis de ambiente
          - normalmente o dotenv é usado apenas em desenvolvimento para carregar variáveis de ambiente locais, não em produção, onde variáveis já devem estar definidas no ambiente do servidor/container.
    - nest, framework, infraestrutura
      - src/nest-modules/config-module/config.module.ts
        - usado pelas serviços do container de injeção de dependencia e tambem pelos testes e2e
        - criei suportando configurações alem do .env, assim respeitando twelve-factory - chapter 3
      - validação
        - lib joi
---

### observabilidade, instrumentacao, monitoramento
- conceitos
  - Observabilidade → capacidade de entender o estado interno de um sistema a partir dos dados que ele produz.
    - Quando uma requisição falha ou fica lenta, você quer responder: o que aconteceu, onde e por quê? Para isso, a aplicação pode produzir três tipos principais de informação:
      - Logs → registros de acontecimentos.
      - Métricas → medidas agregadas ao longo do tempo, como quantidade de erros por minuto ou duração média das requisições.
      - Traces → -  o caminho de uma operação por diferentes partes do sistema, como API → banco de dados → RabbitMQ, com o tempo gasto em cada etapa.
  - Os componentes têm papéis diferentes:
    | Papel | O que faz | Exemplo |
    |---|---|---|
    | Instrumentação | Observa o que acontece e cria logs, métricas ou traces. | Código da aplicação, bibliotecas ou agentes. |
    | Coletor | Recebe, processa e encaminha esses dados. | Filebeat para logs; OpenTelemetry Collector para telemetria. |
    | Armazenamento e consulta | Guarda os dados e permite pesquisá-los ou agregá-los. | Elasticsearch. |
    | Visualização e análise | Apresenta consultas, dashboards e alertas. | Kibana. |
  - Monitoramento  → Coletar e acompanhar dados para avaliar a saúde do sistema, detectar condições que exigem atenção e gerar alertas.
  - Instrumentação é o modo como o sistema observa o próprio funcionamento e produz dados sobre ele. Pode ser automática, por exemplo, por uma biblioteca que mede a duração das requisições HTTP, ou manual, como um console.log() escrito no código.
  - Telemetria é o conjunto desses dados enviados para fora da aplicação para serem coletados e analisados. Logs são um tipo de dado de telemetria, assim como métricas e traces.
  - tecnologia: Conjunto de processos, métodos, técnicas e ferramentas de uma área.
    - Tecnologia é o conjunto de ferramentas usado: Elastic Stack, Filebeat, Logstash, Elasticsearch e Kibana.
  - mecanismo: Modo de funcionamento de algo.
    - Mecanismo é como essas ferramentas trabalham juntas: a aplicação escreve logs no stdout; o Filebeat os lê e envia ao Logstash; o Logstash os encaminha ao Elasticsearch; e o Kibana permite pesquisá-los e visualizá-los.
- tecnologia
  - Elastic stack
    - elastic Stack → conjunto de componentes para coletar, processar, armazenar e analisar dados.
    - ![exemplo - Arquitetura Elastic Stack](docs/1-elastic-arch.png)
      - Beats: família de agentes leves da Elastic para coletar e enviar dados. Filebeat é o Beat voltado à coleta de logs.
        - Filebeat → é um agente que lê dados de fontes e os envia para um destino.
          - Harvester: componente do Filebeat que lê um arquivo de log por vez e encaminha os dados lidos para o processamento interno.
          - Spooler: etapa que reúne temporariamente eventos antes de enviá-los ao destino. Na documentação atual, o Filebeat descreve essa função como uma fila interna (internal queue), que armazena e agrupa eventos em lotes.
      - Logstash → coleta, transforma e encaminha dados.
      - Elasticsearch → armazena e pesquisa dados.
        - banco de dados nosql que guarda as informacoes
      - Kibana → visualiza e analisa dados armazenados no Elasticsearch.
    - ![exemplo - Arquitetura Elastic Stack](docs/elastic-arch.png)
      - O Filebeat lê arquivos de log. Para cada arquivo, um Harvester acompanha a leitura e coleta os eventos. No diagrama, esses eventos passam pelo Spooler, que os reúne temporariamente em lotes, e então seguem para uma saída configurada, como Elasticsearch, Logstash, Kafka ou Redis.
      - A área marcada Filebeat engloba os componentes que fazem a coleta e o encaminhamento. Os destinos à direita são sistemas externos; o diagrama mostra opções de saída, não que os dados sejam enviados a todos eles ao mesmo tempo.
      - O Logstash consegue fazer transformações e processamento mais complexos nos dados: por exemplo, analisar e reorganizar logs, alterar campos, remover dados e encaminhar eventos com regras diferentes.
      - O Filebeat é mais leve e foca em ler arquivos e encaminhar eventos. Ele pode fazer algumas alterações simples, mas não substitui a capacidade de processamento do Logstash.
- config no projeto
  - integrar nest com elastic stack
  - fluxo
    - stdout processo -> docker arquivo log → Filebeat → Logstash → Elasticsearch → Kibana
  - docker
    - docker/docker-compose.elk.yaml
      - config da elasticstack no /docker + ./docker, .gitignore
      - filebeat
        - container independente
        - le o arquivo de log dos outros containers que tem a label
  - elastic stack
    - filebeat
      - Em filebeat.yml (docker/.docker/elk/filebeat.yml:2), o Filebeat usa o Docker autodiscover e acompanha containers cuja label filebeat_collector contém "true". Ele lê os arquivos de log do container e encaminha os eventos ao Logstash em codeflix-logstash:5044.
      - Se o container também tiver a label decode_log_event_to_json_object: "true", o Filebeat tenta interpretar o conteúdo de message como JSON, incorporando os campos decodificados ao evento. Sem essa label, não aplica essa decodificação. docker-compose.elk.yaml (docker/docker-compose.elk.yaml:38) mostra que o Filebeat lê os arquivos de log do Docker e consulta o socket para obter informações dos containers.
    - logstash
      - Em logstash.conf (docker/.docker/elk/logstash.conf:1), o Logstash recebe eventos do Filebeat. Depois:
      1. O filtro Ruby procura no campo message trechos entre colchetes e os coloca em kv_tags.
      2. O filtro kv interpreta esses trechos como pares chave:valor.
      3. O evento resultante é enviado ao Elasticsearch.

      Por exemplo, a saída:

      [fullcycle:init] xpto

      deve resultar em um campo como fullcycle: init. E:

      [fullcycle:finish] [test:1] xpto

      deve gerar campos como fullcycle: finish e test: 1. O texto original continua em message; os filtros acrescentam campos extraídos para facilitar filtros e agregações no Kibana.

      Na prática: no Kibana, você pode filtrar ou agrupar por esses campos e, assim, construir uma métrica baseada nos eventos. A configuração atual apenas transforma os marcadores do log em campos indexáveis; a métrica é criada depois, na visualização do Kibana.
      [dúvidas sobre Elastic](docs/elastic-duvidas.md)

  - como executar?
    - em desenvolvimento
      - iniciar aplicacao
        - fazer o stdout do start:dev sair no processo principal, para filebeat conseguir ler, pois o start.sh levanta outro processo no pid 1 que não é a aplicação nest. 
        - npm run start:dev &> /proc/1/fd/1
          - log vem com muita formatacao
        - NODE_ENV=production npm run start:dev &> /proc/1/fd/1
          - log simplificado
            - olhar main.ts
      - iniciar o elastic stack
        - docker compose -f ./docker/docker-compose.elk.yaml up --build
      - produzir dados
        - chamar get categories no api.http
        - chave no .env precisa ter assinado o jwtToken do api.http
      - kibana
        - criar index-pattern/data-view
          - menu -> analytics -> discovery
            - logstash-*
            - selecionar @timestamp
        - visualizar dataview
          - menu -> analytics -> discovery
            - filtrar por message
            - exemplo
            - ![kibana](docs/kibana.png) 
        - criar relatorio com metrica
          - menu -> dashboard 
            - na secao filter, adicionar campos ao workspace
            - fullcycle.keyword, test.keyword
            - ![Configuração Data View Kibana](docs/kibana-dashboard-dataview.png)
    - outros
      - log dos containers no so
        - /var/lib/docker/containers
      - ver logs do kibana
        - docker compose -f docker/docker-compose.elk.yaml logs -f codeflix-kibana
      - testar curl
        - docker compose -f docker/docker-compose.elk.yaml exec codeflix-kibana curl http://codeflix-elasticsearch:9200

---

### docker
- Docker é uma plataforma aberta para desenvolver, distribuir e executar aplicações. Ela permite empacotar um aplicativo e suas dependências em uma imagem e executá-lo em um ambiente isolado chamado contêiner.
- config no projeto?
  - desenvolvimento
    - docker-compose.yml
      - usa tmpfs
      - tmpfs
        - util para teste
        - carrega pasta do mysql na memoria ram
    - docker-compose.dev.yml
      - util para desenvolvimento
      - usa volumes em vez de tmpfs, quando reiniciar o container não perde a pasta
      - foi usado pq devcontainer não esta reconhecendo !reset do tmpfs do docker-compose.override.yaml, se reconhece-se era só descomentar .example do override para poder mudar de ambiente.
      - O padrão é usar o docker-compose.yml. O docker-compose.dev.yml só é usado se você especificar explicitamente com a flag -f ou configurar no devcontainer.json.
    - docker-compose.overvire.yaml
      - usaria isso com docker-compose.yml se o devcontainer reconhece-se !reset
    - devcontainer
      - devcontainer.json.example
        - por padrão está configurando para usar docker-compose.yml
    - backing services
      - rabbitmq
        - docker/docker-compose.yaml
        - dockerfile
          - instalacao personalizada com plugin
            - plugin rabbitmq_delayed_message
            - docker/.docker/rabbitmq/Dockerfile
        - ler a secao "mensageria - comunicacao assincrona e processamento assincrono"
      - keycloak
        - docker/docker-compose.keycloak.yaml
        - ler a secao "autenticacao e autorizacao"
      - elastic stack
        - docker/docker-compose.elk.yaml
        - ler a secao "observabilidade, instrumentacao, monitoramento"
    - dockerfile
      - docker/Dockerfile
      - docker/Dockerfile.dockerignore
  - ci/cd
    - github action
      - docker/docker-compose.ci.yaml
      - .github/workflows/ci-cd.yaml
  - prod
    - dockerfile
      - docker/Dockerfile.prod
        - multistage
      - docker/Dockerfile.prod.dockerignore
      
----

### ci, cdel, cdep
- conceitos
  - devops
    - DevOps é uma forma de trabalhar que aproxima desenvolvimento (Dev) e operações (Ops). As equipes colaboram e compartilham responsabilidade pelo software ao longo de todo o ciclo: criar, testar, publicar e operar.
    - Uma combinação de cultura, práticas e ferramentas para entregar software com mais frequência e confiabilidade. Isso costuma envolver automação, integração e entrega contínuas (CI/CD), monitoramento e melhoria contínua. AWS · Microsoft Learn · Google Cloud
    - Em palavras simples: DevOps ajuda a equipe a colocar mudanças em produção de forma colaborativa, automatizada e confiável.
  - Integração contínua — Continuous Integration (CI)
    - Prática de juntar frequentemente alterações de código em um mesmo projeto e verificar automaticamente se essas alterações funcionam corretamente.
  - Entrega contínua — Continuous Delivery (CD)
    - Prática de manter o software sempre preparado para ser disponibilizado aos usuários.
  - Implantação contínua — Continuous Deployment (CD)
    - Prática de colocar automaticamente em produção cada nova versão que passa pelas verificações necessárias.
- configuracao
  - docker/Dockerfile.prod
    - dockerfile
    - multi-stage build
      - development, builder, production
    - imagem pequena e otimizada
      - menos disco, dados transferidos na rede
      - download rapido no servidor/kubernetes
      - .dockerignore
    - seguranca
      - principio do menor privilegio
        - non-root user
          - apenas as permissões estritamente necessárias para realizar suas funções
    - artefato
  - docker/docker-compose.ci.yaml
      - tmpfs 
    - comando uteis locais para testar
      - docker compose -f docker/docker-compose.ci.yaml up --build
      - docker compose exec fc3-codeflix-backend-admin-catalogo-de-videos bash
        - orientacoes para executar local rapidamente
          - rodar migrations
          - gerar token se precisar
          - printenv | grep NODE_ENV  
    - github
      - precisa dos secrets do google storage
        - docker-compose.ci defini vazio
  - GitHub Actions
    - termos
      - GitHub Actions -> uma plataforma de integração contínua e entrega contínua (CI/CD) que automatiza etapas como compilar, testar e publicar software. Os workflows podem ser acionados por eventos do repositório, como um push ou uma pull request.
      - GitHub Packages: serviço do GitHub para hospedar pacotes de software. 
        - Pacote é um artefato de software que pode ser compartilhado — por exemplo, uma biblioteca ou uma imagem Docker.
        - O GitHub Packages também hospeda outros tipos de pacote, como bibliotecas npm, Maven e NuGet.
        - A imagem publicada no GHCR aparece como um pacote de contêiner no GitHub.
      - GHCR: registro do GitHub para hospedar imagens de contêiner.
      - Pipeline -> é uma sequência automatizada de etapas
      - workflow -> é um processo automatizado definido em um arquivo YAML dentro de .github/workflows/. Ele diz quando executar tarefas e quais etapas rodar.
      - job -> é um conjunto de etapas dentro de um workflow. O GitHub Actions executa cada job em um runner (uma máquina virtual ou contêiner).
    - resumo
      1. Constrói a imagem de desenvolvimento e inicia os serviços necessários para os testes.
      2. Executa os testes unitários, de integração e E2E.
      3. Se os testes passarem e não for uma pull request, uma action cria uma tag Git SemVer — por exemplo, v1.2.3 — e envia essa tag ao repositório GitHub. A tag marca uma versão do código.
      4. Constrói a imagem Docker de produção. Se não for uma pull request, publica a imagem no GHCR, o registro de imagens de contêiner do GitHub, com as tags latest e SemVer. Essa imagem publicada aparece como um pacote de contêiner no GitHub Packages.
      5. O job cd apenas exibe a versão criada. Não há etapa configurada para instalar ou executar a aplicação em um servidor.
    - ci
      - montagem da imagem docker
      - todo: analise estatica
      - rodar os testes
    - docker no ci
      - multi-stage build
        - target: development
          - teste de unidade, integracao, e2e
        - 3 camadas
          - development, builder, production
      - cache dos layers da imagem
        - github cache
        - acelerar a construção da imagem 
        - Cache → armazenamento temporário de dados que podem ser usados novamente, mantido para evitar buscá-los ou produzi-los novamente.
      - artefatos
        - .github/workflows/ci-cd.yaml
      - ![Exemplo de pipeline de integração contínua configurada com GitHub Actions](docs/action-ci-github.png)
    - cdel
      - pipeline
        - build imagem de producao
        - criar tag github
          - SemVer (Semantic Versioning, ou versionamento semântico) é um padrão para numerar versões de software neste formato:
            - MAJOR.MINOR.PATCH — por exemplo, 2.4.1.
            - MAJOR: mudança incompatível com versões anteriores.
            - MINOR: funcionalidade nova compatível.
            - PATCH: correção compatível.
        - publicar imagem no github container registry
        - gerar pacote no github package
      - ![Exemplo de etapa de criação de tag e pacote no GitHub Packages](docs/tag-package-github.png)
    - cdep

---

### como rodar o projeto

- como executar
  - desenvolvimento
    - etapa 1: instalar o docker
    - etapa 2: com ou sem devcontainer
      - como executar com dev container
        - criar devcontainer.json baseado no ./devcontainer/devcontainer.json.example
          - posso escolher a opção dockercomposefile dentro do arquivo devcontainer.json para apontar para:
            - docker-compose.yaml:
              - volume do mysql em tmpfs
                - util para teste ou usar em memoria
            - docker-compose.dev.yaml: 
              - volume mysql persistente
              - modo dev
        - instalar extensão dev container
          - abrir command pallete: ctrl + shift + p 
          - digitar > dev container
          - escolher: reopen in container
      - como executar sem dev container
        - instalar extensoes vscode
          - eslint
            - regra de codigo
            - dbaeumer.vscode-eslint
          - pretty
            - yoavbls.pretty-ts-errors
            - formatar
          - rest client
            - testar api com o arquivo api.http e com npm run start:dev
        - comandos
          - iniciar ambiente
            - docker compose -f docker/docker-compose.yml up --build
          - acessar container
            - docker exec -it fc3-codeflix-backend-admin-catalogo bash
    - etapa 3: dentro do container
      - como executar os testes
        - olhar a secao "testes"
      - executar em modo dev
        - criar /envs/.env com base no .env.example
          - sqlite inmemory
        - executar em modo dev
          - npm run start:dev
        - banco de dados
          - ler a secao "persistence layer"
            - migrations, ...
        - rabbitmq
          - ler a secao "mensageria - comunicacao assincrona e processamento assincrono"
        - autenticacao 
          - ler a secao "autenticacao e autorizacao"
          - keycloak
            - ler a secao "autenticacao e autorizacao"
        - observabilidade
          - ler a secao "observabilidade, instrumentacao, monitoramento"
          - elastic stack
        - rabbitmq
          - ler a secao "mensageria - comunicacao assincrona e processamento assincrono"
        - storage
          - ler a secao "persisntece layer"
    - extra
      - testando a api com rest client extension + ./api.http
        - executar chamadas do ./api.http

### comandos
```bash
#docker
  # rebuild e subir se alterar manifesto/dockerfile/docker-compose
  docker compose -f docker/docker-compose.yaml up --build

# tests
npm run test
npm run test — — watch

# coverage html - resultado do teste de unitade e integração
npm run test:cov

# analise estatica do typescript sem gerar build
 npm run tsc:check

# container mysql, comandos uteis
mysql -uroot -proot
show databases;
drop database micro_videos;
create database micro_videos;
use micro_videos;
show tables;
drop table categories;
describe categories;
select * from SequelizeMeta;

# obs: alguns comandos estao nas secoes relacionadas
```

---

### The Twelve-Factor App
- The Twelve-Factor App é um conjunto de 12 princípios para desenvolver e operar aplicações web como serviços. Eles orientam, por exemplo, como organizar o código, gerenciar configurações e dependências, registrar logs e preparar a aplicação para implantação e escala.
  - Este projeto aplica várias metodologias do The Twelve-Factor App:
   1. III. Config (Configurações no ambiente): Uso do ConfigModule do NestJS e variáveis de ambiente (.env) para gerenciar parâmetros de configuração sem hardcoding.
   2. II. Dependencies (Dependências explícitas): Gerenciamento de dependências isoladas e declaradas no package.json e package-lock.json.
   3. IV. Backing services (Serviços de suporte): Tratamento de bancos de dados (MySQL/SQLite via Sequelize) e mensageria (RabbitMQ) como recursos acoplados/externos
      configuráveis.
   4. V. Build, release, run (Estágios separados): Separação estrita entre build (npm run build, gerando a pasta dist) e execução (node dist/main).
   5. VII. Port binding (Exportação de serviços): A aplicação expõe sua API REST via ligação de porta HTTP gerenciada pelo NestJS.
   6. X. Dev/prod parity (Paridade entre ambientes): Uso de Docker / Docker Compose e containerização para manter consistência entre desenvolvimento, testes e produção.
    - Paridade significa igualdade ou equivalência. No princípio dev/prod parity, significa manter os ambientes de desenvolvimento e produção o mais parecidos possível.
   7. XII. Admin processes (Processos administrativos): Scripts dedicados para tarefas de migração de banco de dados (migrate.ts, npm run migration:run).

--- 

### OWASP Top 10:2025
- O OWASP Top 10 é um documento de conscientização que apresenta categorias dos riscos de segurança mais críticos para aplicações web.
- conceitos
  - Conscientização: ato de tornar alguém consciente ou conhecedor de algo. Priberam
  - Risco: possibilidade de ocorrer um dano. Priberam
  - Segurança: proteção de algo ou alguém; também pode se referir aos meios usados para essa proteção. Priberam
    - “Risco de segurança” significa a possibilidade de algo prejudicar a proteção de um sistema ou de seus dados. Por exemplo, uma falha que permita a uma pessoa não autorizada acessar dados cria um risco de segurança.
  - Crítico: que representa grande perigo ou é grave. Priberam
  - Vulnerabilidade: ponto fraco; em informática, falha de um sistema que pode ser explorada e comprometer sua segurança. Infopédia
- Categorias da edição 2025 ([referência oficial](https://top10.owasp.org/2025/pt-BR/0x00_2025-Introduction/)):
  1. **A01 — Controle de acesso quebrado:** usuários conseguem acessar dados ou ações sem a autorização adequada.
  2. **A02 — Configuração insegura:** configurações incorretas ou padrões inseguros expõem a aplicação.
  3. **A03 — Falhas na cadeia de suprimentos de software:** riscos em dependências, ferramentas de build ou distribuição do software.
  4. **A04 — Falhas criptográficas:** proteção inadequada de dados por criptografia ausente ou mal aplicada.
  5. **A05 — Injeção:** entradas não confiáveis alteram comandos ou consultas executados pela aplicação.
  6. **A06 — Design inseguro:** decisões de arquitetura ou regras de negócio não consideram ameaças de segurança.
  7. **A07 — Falhas de autenticação:** problemas na identificação de usuários ou no gerenciamento de sessões.
  8. **A08 — Falhas de integridade de software ou dados:** falta de validação da integridade ou da origem de código, atualizações ou dados.
  9. **A09 — Falhas de registro e alerta de segurança:** eventos importantes não são registrados ou não geram alertas para investigação.
  10. **A10 — Tratamento incorreto de condições excepcionais:** erros e situações inesperadas são tratados de forma insegura.

---

### generico
- /core: contem as principais operações do dominio, com poucas influencia do nestjs
- /cmd
  - cmd = uma pasta para arquivos que iniciam diferentes partes/modos da aplicação.
    - commands: pontos de entrada da aplicação.
  - servidor http
  - consumidor rabbitmq
- shared kernel
  - Shared Kernel é um conceito do Domain-Driven Design, descrito por Eric Evans em Domain-Driven Design. É uma parte do modelo e do código compartilhada entre equipes ou contextos, com mudanças coordenadas.
  - src/core/shared
  - src/nest-modules/shared-module
- appService
  - src/core/shared/application/application.service.ts
  - a ideia venha do padrão Service Layer, descrito por Martin Fowler em Patterns of Enterprise Application Architecture. Esse padrão coloca operações da aplicação numa camada que coordena as tarefas necessárias para atendê-las. Martin Fowler — Service Layer
  - “O Unit of Work acompanha as alterações de uma operação de negócio e coordena sua persistência no banco. Neste projeto, o UnitOfWorkSequelize usa uma transação do Sequelize e também registra agregados para o despacho de eventos. Os repositórios fazem as gravações usando essa transação.
  - No fluxo de upload, o ApplicationService inicia o Unit of Work, executa o callback e, ao final, confirma ou desfaz a transação. Depois do commit, coordena o despacho dos eventos de integração. Assim, o caso de uso não depende diretamente da API de transações do Sequelize.”

--- 

### etapas de construção da aplicação
- Montagem do ambiente de desenvolvimento (Docker e IDE)
- modelar o core(regras de negocio, ...) antes de ir para o framework nestjs, usando ddd e clean archtecture
- criar uma pasta shared(logica compartilhavel)
- Criar uma aplicação TypeScript (core)
  - Criar entidade de Categoria
  - Criar testes (pirâmide de testes)
    - unitario, integração
  - Criar Casos de Uso e Repositório
  - Nest.js - Criação de API Rest
  - Criar testes e2e (end-to-end)
  - Repetir para as outras entidades, cast member, genre, video
- Integração com RabbitMQ e Encoder de vídeo
- keycloak
- logs
  - rastrear comportamento
- CI
  - esteira no github actions
  - docker file para produção
      - imagem menor, otimizada
      - vai ser usada no cd

----

### paradigmas de programacao
- estilos ou modelos de pensamento usados para estruturar e organizar programas
- poo
  - encapsulamento, herança, composição, interfaces e imutabilidade.
- funcional
  - src/core/cast-member/domain/cast-member-fake.builder.ts

----

### typescript
- @types
  - extender interface
- decorators
  1. Funções: decorators são funções executadas sobre classes, métodos, propriedades ou parâmetros.
  2. Metadados: decorators podem registrar informações sobre esses elementos; o Nest as consulta depois.
  3. Reflect Metadata: mecanismo usado pelo Nest para armazenar e ler metadados em tempo de execução.
  4. Compilação do TypeScript: opções como experimentalDecorators e emitDecoratorMetadata permitem gerar e disponibilizar esses metadados.
  5. Injeção de dependência: o Nest usa metadados e decorators como @Injectable() para descobrir e conectar dependências.
----

### como rodar o projeto em producao
- todo -> deploy
  - github action so faz ci, cdel
  - a imagem de producao nao precisa redirecionar o stdout, pois o processo principal eh o nest
---

projeto pai:
[Link para o projeto pai](https://github.com/iamfelipy/fc3-codeflix-netflix)
---
[Resumo de aprendizados do Full Cycle 3.0](./fc3-aprendizado.md)
