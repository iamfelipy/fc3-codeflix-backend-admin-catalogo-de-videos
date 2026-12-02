Você tem bastante conteúdo sobre o Codeflix: modelagem, arquitetura, testes, persistência, mensageria, autenticação, observabilidade e CI/CD. O principal desafio é colocar esses assuntos numa ordem em que um leve naturalmente ao outro.
Ordem que eu seguiria

1. Apresentação do projeto

Comece explicando o que você construiu, qual problema resolve e qual é sua responsabilidade.
- Backend administrativo do catálogo de vídeos da Codeflix.
- Gerenciamento de categorias, gêneros, membros do elenco e vídeos.
- Tecnologias principais: TypeScript, NestJS, MySQL/SQLite, RabbitMQ e Google Cloud Storage. Markdown colado.md
  Markdown colado.md




2. Arquitetura e organização do código

Mostre como o sistema está organizado antes de entrar nos detalhes.
- Clean Architecture e arquitetura hexagonal.
- Separação entre domínio, aplicação e infraestrutura.
- API REST, módulos NestJS e dependências entre camadas.
- Diagrama C4 para mostrar os componentes e suas relações. Markdown colado.md




3. Modelagem de domínio e DDD

Explique como você representou o negócio no código.
- Entidades: Category, Genre, CastMember e Video.
- Agregados, objetos de valor e repositórios.
- Regras de negócio e eventos de domínio.
- Event Storming como apoio para compreender os processos do negócio. Markdown colado.md




4. Implementação dos casos de uso

Conte como as regras de negócio viraram operações concretas.
- Casos de uso para criar, atualizar, excluir, buscar e listar.
- Interfaces e inversão de dependência.
- Repositórios e adaptadores de infraestrutura.
- Decisões de design e princípios SOLID aplicados. Markdown colado.md




5. Persistência e consistência dos dados

Explique como os dados são armazenados e mantidos consistentes.
- Sequelize, modelos, mapeadores e migrations.
- Relacionamentos entre entidades.
- Transações, Unit of Work e repositórios.
- Implementações em memória para testes. Markdown colado.md




6. API, validação e segurança

Mostre como o sistema recebe requisições e controla o acesso.
- Controllers, DTOs, pipes, presenters e tratamento de erros.
- Autenticação com Keycloak e tokens JWT.
- Autorização por permissões, com guards no NestJS. Markdown colado.md
  Markdown colado.md




7. Processamento assíncrono de vídeos

Este é um bom assunto para aprofundar em uma entrevista porque permite explicar um fluxo completo entre componentes.
- Upload dos arquivos no Google Cloud Storage.
- Publicação de eventos e mensagens no RabbitMQ.
- Processamento pelo serviço de encoding em Go.
- Retorno do resultado, atualização do vídeo e publicação no catálogo.
- Tratamento de falhas e reprocessamento de mensagens. Markdown colado.md
  Markdown colado.md




8. Qualidade, operação e entrega

Finalize explicando como você verifica e mantém o sistema funcionando.
- Testes unitários, de integração e E2E; TDD e pirâmide de testes.
- Logs e observabilidade com Elastic Stack.
- Docker e configuração dos ambientes.
- CI/CD, GitHub Actions e otimização da imagem de produção. Markdown colado.md
  Markdown colado.md
  Markdown colado.md



Onde entram os conceitos de design?
Eu não criaria uma seção isolada para cada padrão ou princípio. Apresentaria cada conceito junto do problema real que ele ajuda a resolver.

Por exemplo:
Conceito	Momento de explicar
DDD	Modelagem do domínio
Clean Architecture	Organização das camadas
SOLID	Decisões de implementação
Repository Pattern	Persistência
Unit of Work	Transações
Observer e eventos	Processamento assíncrono
Adapter	Integração com o Google Cloud Storage
CQS/CQRS	Separação entre operações que alteram dados e operações de consulta

Esses conceitos já aparecem nas suas anotações. Markdown colado.md
Markdown colado.md

Como estudar para a entrevista
Para cada etapa, prepare três coisas:
1. O que é: explique o conceito com suas palavras.
2. Como apliquei: mostre onde ele aparece no projeto.
3. Por que escolhi: explique o problema que a decisão procura resolver e quais alternativas existiam.