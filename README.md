# Solicitações Acadêmicas

## Sobre o projeto

O **Solicitações Acadêmicas** é uma aplicação web desenvolvida em OutSystems com o objetivo de centralizar e facilitar o registro e o acompanhamento de solicitações acadêmicas realizadas por estudantes.

A solução busca substituir processos manuais e informações dispersas por um ambiente digital no qual o estudante pode registrar suas solicitações e acompanhar seus respectivos status.

## Problema identificado

O registro e o acompanhamento de solicitações acadêmicas podem depender de processos manuais, dificultando a organização das informações e a consulta do andamento de cada pedido.

A aplicação foi desenvolvida para centralizar esses registros, facilitar o acompanhamento e organizar as solicitações por status.

##  Funcionalidades implementadas

- Cadastro de solicitações acadêmicas.
- Seleção do tipo de solicitação.
- Registro da descrição e da data de criação.
- Definição automática do status inicial como **Pendente**.
- Consulta das solicitações cadastradas.
- Visualização dos status das solicitações.
- Gráfico para acompanhamento dos dados das solicitações.

##  Arquitetura da aplicação

A aplicação considera os princípios da Arquitetura Canvas, organizando suas responsabilidades em três camadas:

- **Interface:** telas de cadastro (`SolicitacaoDetail`) e consulta (`Solicitacoes`).
- **Core:** regras de negócio e fluxo de gravação, incluindo a ação `SaveDetail` e o processo `SolicitacaoCreateOrUpdate`.
- **Foundation:** entidades e persistência dos dados utilizados pela aplicação.

##  Modelagem de dados

A aplicação utiliza três entidades principais:

- **Solicitacao:** armazena os dados das solicitações, como descrição, data de criação, usuário, tipo e status.
- **TipoSolicitacao:** representa as categorias disponíveis para classificar as solicitações.
- **StatusSolicitacao:** armazena os status utilizados no acompanhamento dos pedidos.

Os status utilizados são: Pendente, Em análise e Concluída.

##  Tecnologias utilizadas

- OutSystems 11
- OutSystems Reactive Web
- Banco de dados e entidades da plataforma OutSystems
- Recursos de interface e visualização de dados da plataforma

##  Automação implementada

A aplicação possui uma automação no fluxo de cadastro: ao registrar uma nova solicitação, o sistema define automaticamente seu status inicial como **Pendente**.

Essa regra reduz a necessidade de preenchimento manual e mantém um padrão no registro dos pedidos.

**Observação:** a solução utiliza automação de regras de negócio. Não foi implementada integração com Inteligência Artificial até o momento.

##  Evidências da aplicação

### Tela de cadastro de solicitação

<img width="917" height="762" alt="Cadastro login" src="https://github.com/user-attachments/assets/a628a2bd-1c7a-42bb-8bc1-889722610c67" />

### Tela de consulta das solicitações

<img width="964" height="793" alt="novasolicitacaocomponenteforge" src="https://github.com/user-attachments/assets/acb0ba36-4cb2-49ff-87c0-1466beecca88" />

### Gráfico de solicitações

<img width="1514" height="906" alt="solicitacoesnew" src="https://github.com/user-attachments/assets/d3f28632-e45b-4ec0-91e8-78a391c4365e" />

##  Como testar a aplicação

Para acessar a aplicação, utilize as credenciais de demonstração:

- **Usuário:** hehe
- **Senha:** `123456`

Após entrar:

 Acesse a tela de cadastro.

Caso ainda não tenha uma conta, realize o cadastro. Se já tiver, faça login.

Após entrar, abra a área Solicitações.

Clique em Nova solicitação.

Selecione o tipo de solicitação.

Preencha os dados solicitados.

Clique em Enviar solicitação.

Acesse a lista de solicitações pendentes.

Verifique se o pedido recém-cadastrado aparece com o status Pendente.

**Link da aplicação:**
https://personal-tvswx964.outsystemscloud.com/SolicitacoesAcademicas/Login


##  Objetivo do projeto

Demonstrar a construção de uma solução digital utilizando desenvolvimento Low-Code, organização arquitetural, persistência de dados, regras de negócio e automação de processos com OutSystems.

