# SessionDesk — ERP para gestão de clínicas

O SessionDesk é um sistema desktop em Flutter para organizar a rotina de uma clínica em um só lugar: agenda, clientes, prontuário, anamnese, financeiro e relatórios, com controle de usuários, licenças e auditoria de acesso a dados sensíveis.

> Este repositório é uma vitrine pública do produto. O código-fonte é privado por se tratar de um produto comercial em desenvolvimento. Todas as telas abaixo usam dados fictícios de demonstração.

## O problema

Clínicas pequenas costumam controlar agenda, prontuários e pagamentos em planilhas, cadernos e aplicativos separados. Isso gera retrabalho, perda de histórico e pouca visibilidade sobre faltas, recebimentos e evolução dos atendimentos.

O SessionDesk centraliza essa operação em uma interface única, pensada para uso diário no computador da clínica.

## Funcionalidades

- **Dashboard:** receita, despesas, saldo, agenda do dia, movimentações e pendências
- **Agenda:** visualização semanal e mensal, filtro por profissional, feriados, confirmações, cancelamentos e retornos
- **Clientes:** cadastro, busca, status ativo/inativo e indicador de consentimento LGPD
- **Prontuário:** histórico de sessões, evolução, temas trabalhados, documentos e anexos
- **Anamnese:** ficha estruturada com motivo da busca, histórico emocional, histórico familiar, vida espiritual e observações
- **Financeiro:** entradas, saídas, pendências, origem dos recebimentos e principais clientes
- **Relatórios:** atendimentos por mês, receita mensal, ticket médio, taxa de faltas, temas mais trabalhados e clientes sem retorno
- **Usuários e acesso:** login e níveis de permissão
- **Licenças e ativação:** controle de ativação do produto
- **Auditoria:** registro de acessos e modificações em dados sensíveis

## Telas do sistema

### Dashboard

![Dashboard do SessionDesk](docs/images/dashboard.jpg)

### Agenda

![Agenda semanal do SessionDesk](docs/images/agenda.jpg)

### Clientes

![Clientes do SessionDesk](docs/images/clientes.jpg)

### Prontuário

![Prontuário do SessionDesk](docs/images/prontuario.jpg)

### Anamnese

![Anamnese do SessionDesk](docs/images/anamnese.jpg)

### Financeiro

![Financeiro do SessionDesk](docs/images/financeiro.jpg)

### Relatórios

![Relatórios do SessionDesk](docs/images/relatorios.jpg)

### Login

![Login do SessionDesk](docs/images/login.jpg)

## Tecnologias

- Flutter e Dart
- Riverpod para gerenciamento de estado
- Firebase Auth, Cloud Firestore e Firebase Storage
- Freezed e JSON Serializable para modelos
- Geração de PDF e impressão
- Testes automatizados com Flutter Test e Mockito

## Arquitetura

O projeto é organizado por responsabilidade:

```text
lib/
  models/        modelos de dados
  providers/     providers do Riverpod
  repositories/  interfaces e implementações de acesso a dados
  screens/       telas por módulo do sistema
  services/      regras e serviços compartilhados
  theme/         cores e tema visual
  widgets/       componentes reutilizáveis
test/            testes automatizados
```

Os repositórios possuem interfaces próprias e implementações para Firebase. Isso separa as telas das regras de acesso a dados e facilita testes e futuras trocas de backend.

## Decisões técnicas e evolução

O projeto começou com armazenamento local, passou por experimentos com outra abordagem de backend e foi migrado para Firebase, que passou a concentrar autenticação, banco de dados e arquivos.

Essa evolução me ensinou, na prática, a comparar soluções, migrar dados e reorganizar a arquitetura sem perder funcionalidades já construídas. Também reforçou a importância de tratar segurança e privacidade desde o início em um sistema que lida com dados de saúde.

## Qualidade

O projeto possui testes automatizados cobrindo módulos como agenda, clientes, prontuário, anamnese, financeiro, relatórios, configurações e usuários, incluindo testes com banco em memória.

## Próximos passos

- Remover código e dependências legadas das fases anteriores
- Revisar e versionar regras de segurança do Firestore e do Storage
- Quebrar telas maiores em widgets e regras menores
- Ampliar a cobertura de testes das regras de agenda e financeiro
- Preparar uma demonstração guiada com dados fictícios

## Autor

Lucas — desenvolvedor Flutter e Java, com experiência em Android, Node e Delphi.

Interessado em conhecer o SessionDesk ou conversar sobre desenvolvimento Flutter? Entre em contato pelo LinkedIn ou pelo GitHub.
