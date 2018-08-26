
## Alterações na proposta do projeto:

Devido a alterações no escopo do projeto alguns pontos serão postergados no segundo release para adaptação do MVP cabível no tempo atual.

## Alterações de escopo:

Toda a parte referente a segurança da aplicação será postergada;
Interface para o usuário documentar e gerenciar seus nós será postergada;
Rotas no servidor da aplicação serão feitas por um único WS;
Interface gŕafica não será mais escrita em Redux;
Os nós irão compor um ecossistema referente a telecomunicações  e não serão mais genéricos;

## Adições no escopo:

* Criação de uma aplicação para consumir as rotas do servidor;
* Alteração nos nós para compor um sistema referente a telecomunicações;
* Interface gráfica será referente a uma aplicação para consumir os nós de telecomunicações;
* Servidor funcionará como um provedor de rotas escalável e não terá mais meios de gerência de nós por usuário;

## Disposição do projeto após alterações:

### O projeto será continuado seguindo o modelo :

![](https://user-images.githubusercontent.com/20428703/44628763-e0c53880-a91c-11e8-8841-1c645dcaa6ba.png)

1- Referente a aplicação onde será demonstrado o conceito de criação de uma aplicação acessando nós em serviços. Será composta por uma interface gráfica amigável onde será possível visualizar os direcionamentos e respostas dos nós comprovando  a tese de serviços escaláveis para IOT . Seu servidor será simples e monolítico onde irá consumir WS REST providos pelo servidor do ThingProvider.

2- Servidor do ThingProvider que será construido em NodeJs com foco em escalabilidade. Irá funcionar como um servidor de rotas onde irá expor um WS genérico que ao receber uma requisição irá chamar o nó necessário. Para comprovar a escalabilidade horizontal será disposto um load balance que irá encaminhar as requisições as instâncias disponíveis.

3 - Camada das API disponstas pelos nós.

4- Nós do sistema onde será aplicado os conceitos de telecomunicações. 

## Adequação ao curso:

Dada a necessidade de incorporar conceitos de telecomunicações ao projeto sua arquitetura inicial é bastante alterada onde pontos críticos como segurança serão postergados. Outra grande mudança é referente ao servidor do ThingProvider que em vez de ser uma aplicação de gerência aos nós será convertida em uma aplicação para roteamento de requisições sendo apenas uma parte do planejamento inicial.
Ao incorporar os conceitos de telecomunicações a aplicação ganha escopo de TCC referente a engenharia de telecomunicações tornando palpável sua aplicação principalmente com a demonstração visual de um cliente consumidor os serviços algo que antes havia pensando em demonstrar utilizando um cliente rest genérico. A aplicação de conceitos de telecomunicações também enriquece a apresentação compondo um ecossistema pertinente a aŕea porém gera mudanças no módulo de nós que estava finalizado. 

## Adaptação a mentoria: 

Seguindo a proposta do aprendizado de arquiteturas de frontend com o mentor Fabio Mello o projeto aplicaria Redux em sua composição porém seu contexto foi alterado para as adaptações de escopo onde será focado no aprendizado de escalabilidade de aplicações escritas em NodeJs. O MVP do cliente continuára sendo escrito em React.

## Riscos:

As alterações de escopo geram uma mudança grande no escopo inicial onde será focada na criação de um MVP devido ao pouco tempo disponível até o segundo release.

## Valores agregados:

A alteração de escopo gera valor para a apresentação do projeto compondo um sistema coerente ao curso e viabilizando sua aplicação.

## Prazos:

O segundo release do projeto tem a deadline em dezembro de 2018 onde o MVP será entregue e apresentado.
As alterações do escopo inicial serão implementadas em um terceiro release ainda não planejado continuando as aplicações dos conceitos da mentoria neste projeto. Após a entrega do segundo relase o projeto passará a ter um escopo aberto e utilizar Scrum em vez de kanban permitindo uma flexibilidade em aplicações de evolutivas e reestruturações.
