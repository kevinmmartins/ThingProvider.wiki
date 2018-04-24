



<center>PONTIFÍCIA UNIVERSIDADE CATÓLICA</center>

<center></center>

<center>ENGENHARIA ELÉTRICA - CEATEC</center>





<center>Projeto Final A</center>







<center>PROPOSTA DE PROJETO TÉCNICO </center>

<center>ThingProvider</center>



        



Nome do aluno (a): Kevin Matheus Martins

Orientador: Fabio Pereira Benjovengo









'''ÍNDICE'''

[ 1    Introdução    3]

[ 2    Descrição do Projeto    3]

[ 2.1    Justificativa    3]

[ 2.2    Objetivo    4]

[ 2.3    Funcionalidades    4]

[ 2.4    Arquitetura    5]

[ 2.4.1    ThingProviderNode    5]

[ 2.4.2    ThingProvider    5]

[ 2.4.3    ThingProviderWeb    6]

[ 2.4.4    ThingProviderAuthentication    7]

[ 2.5    Produto    7]

[ 3    Metodologia    8]

[ 4    Atividades    10]

[ 5    Cronograma    10]

[ 6    Riscos e mitigação    11]

[ 7    Recursos materiais    11]

[ 8    Referências    11]



# '''

'''Introdução'''

Com a crescente necessidade de integrar diferentes sistemas o conceito de APIs(application programming interface) se tornou bastante popular e se mostrou como uma das melhores soluções para a exposição de serviços, permitindo a gerencia de serviços escaláveis, flexíveis e seguros.

Atualmente as APIs são construídas em sua maior parte utilizando os conceitos do modelo arquitetural REST(Representational State Transfer) onde recursos são gerenciados e identificados com o conceito de URI(Uniform Resource Identifier) sobre o protocolo HTTP(The Hypertext Transfer Protocol) representando seus recursos com múltiplos formatos sendo o mais comum deles o JSON(JavaScript Object Notation).

Em grandes e pequenas implantações de IOT(Internet of things) são comumente utilizadas os conceitos de monólitos fazendo com que a arquitetura da solução seja eficaz, porém qualquer alteração fará com que todo o sistema seja recarregado. Uma alternativa recente aos monólitos é a arquitetura voltada aos microserviços onde o sistema como um todo é dividido em pequenos serviços independentes, flexíveis e escaláveis.

A aplicação de microserviços junto as APIs pode tornar as implantações de IOT mais baratas, escaláveis, resistente a erros além de prover um design eficiente para a heurística da IOT. 

# '''Descrição do Projeto'''

Os dispositivos de IOT precisam manter o tráfico de rede pequeno além de necessitar que este seja rápido dado que possuem uma memória pequena e limitada, um baixo poder de processamento de grandes informações e consumo limitado de energia devido suas baterias. Esse cenário caracteriza a exposição de serviços onde este irá processar apenas as requisições de seus serviços expostos, ficando a responsabilidade de quem fez a requisição processá-la e tomar decisões sobre está. 

:# '''Justificativa'''

A aplicação do conceito de microservicos e APIs voltadas a IOT prove melhorias de performance e custos além de permitir integração entre diversos sistemas e remover a necessidade de reinicialização completa do sistema em casos de erro.

Em ambientes locais é difícil o compartilhamento de dados entre usuários devido à inexistência de plataformas simples com este fim. É necessária uma plataforma que demonstre quais os serviços locais estão disponíveis e quais são os recursos para utiliza-las.

:# '''Objetivo'''

Aplicar os conceitos arquiteturais de microservicos e exposição de serviços REST em aplicações de IOT, prover uma plataforma para exposição de serviços e demonstrar que o custo, performance e compartilhamento de serviços gera melhorias quanto comparadas a arquitetura monolítica.  

:# '''Funcionalidades'''

O sistema será divido em quatro grandes módulos sendo:

* ThingProviderAuthenticator

Autenticação;

Criação de novos usuários;

Segurança;

* ThingProviderWeb

Interfaces com o usuário;

Filtros;

* ThingProviderNodes

Disponibilização de APIs para repasse do ThingProvider;

* ThingProvider

Gerencia das APIs;

Servidor de aplicação;

Exposição de serviços;









:# '''''''''Arquitetura'''
#:# '''ThingProviderNode'''

Será considerado um nó todo componente que estiver expondo uma API de modo que se o mesmo componente expuser mais de uma API este será compreendido como mais de um nó no sistema.

<center>[[image:thingprovidernodes.png|455x194px]]</center>

<center>'''Figura ''''''1''''''-ThingProviderNode'''</center>

Para o teste de conceito será utilizado um dos modelos do produto Arduinio sendo este uma plataforma de prototipagem eletrônica junto a sensores que irão captar a informações para exposição dos serviços. Para criação dos serviços será utilizada a biblioteca open source aREST que possibilita a criação de web services restfull com facilidade.

Cada sensor gerará uma API baseada nos principais verbos do protocolo HTTP que sejam condizentes com a finalidade deste.

::# '''ThingProvider'''

O servidor do ThingProvider será responsável pela gerencia das APIs locais , disponibilizando serviços CRUD de APIs, busca e controles de usuário. Sua finalidade é prover uma maneira fácil para que os usuários compartilhem os serviços disponíveis.

Este também irá disponibilizar uma API para comunicação com o front-end e o módulo de autenticação.

<center>[[image:thingproviderserver.png|509x263px]]</center>

<center>'''Figura ''''''2''''''-ThingProviderServer'''</center>

Para exposição das APIs será necessário que estas sejam cadastradas pelos usuários.

Este módulo será desenvolvido utilizando a linguagem de programação Java junto ao framework Spring.

::# '''ThingProviderWeb'''

Este componente será a parte de integrações gráficas com o usuário provendo maneiras de este interagir com o nosso back-end. Para construção te telas será utilizado os dados provindos da API do ThingProvider e serão construídas utilizando o framework JavaScript React.

<center>[[image:thingproviderweb.png|532x227px]]</center>

<center>'''Figura ''''''3''''''-ThingProviderWeb'''</center>



::# '''''''''ThingProviderAuthentication'''

Este módulo será o responsável pelo login dos usuários em nossa aplicação , gerando segurança ao nosso sistema.

Irá utilizar algumas APIs disponibilizadas pelo ThingProvider e será desenvolvido utilizando a linguagem Java e o framework SpringSecurity.

<center>[[image:thingproviderauthentication.png|540x216px]]</center>

<center>'''Figura ''''''4''''''-ThingProviderAuthentication'''</center>

:# '''Produto'''

O produto completo do ThingProvider será a integração de todos seus componentes permitindo a completa utilização do sistema.

<center>[[image:thingprovider.png|606x265px]]</center>

<center>'''Figura ''''''5''''''-ThingProvider'''</center>



# '''''''''Metodologia'''

Todo desenvolvimento do projeto será mantido na plataforma GitHub no repositório ThingProvider(<nowiki>https://github.com/kevinmmartins/ThingProvider</nowiki>) utilizando o modelo Kanban para controle de tarefas junto as issues que devem ser desenvolvidas e a milestone referente a está.

<center>[[image:|589x291px]]</center>

<center>'''Figura ''''''6''''''-Issues'''</center>

<center>[[image:|589x305px]]</center>

<center>'''Figura ''''''7''''''-Detalhes das issues'''</center>

<center>[[image:|589x272px]]</center>

<center>'''Figura ''''''8''''''- Projetos'''</center>

<center>[[image:|589x260px]]</center>

<center>'''Figura ''''''9''''''-Kanban'''</center>

Problemas encontrados durante o projeto devem ser abertos como issues de erros e serão tratadas ao final do desenvolvimento dos módulos do ThingProvider para que seu impacto no cronograma seja pequeno.

Para análise dos resultados será verificado a quantidade de requisições em que um nó irá suportar demonstrando a correta abordagem no compartilhamento de serviços. Também será gerado casos onde uma API esteja indisponível e que o restante do sistema não seja afetado para demonstrar uma das vantagens da aplicação dos conceitos nos microserviços em IOT.

Para verificação do módulo de interface com o usuário junto à aplicação será demonstrado que este consegue efetuar operações básicas além de descobrir novos serviços para sua utilização.

# '''Atividades'''

Criação do projeto – Fundação de todos os projetos antes dos desenvolvimentos;

Proposta de projeto – Elaboração da proposta de projeto;

Análise de dados – Criação de todas as entidades do negócio antes de desenvolver as operações básicas;

Desenvolvimento do CRUD- Após criação das entidades devem-se criar as operações básicas para manuseio destas;

Criação de serviços do Server- Disponibilizar uma API para ser consumida pelo ThingProviderWeb;

Criação de nós- Criação de no mínimo um nó com a biblioteca aREST;

GUI- Criação da camada de interfaces com o usuário;

Authentication- Criação do módulo de autenticação;

Teste de conceito- Integrar todos os módulos;

Análise do teste de conceito- Verificar os dados obtidos e confronta-los com os objetos do projeto; 



# '''Cronograma'''

<center>Tabela 1 – Cronograma do projeto</center>

<center></center>

{| class="prettytable"
|-
|


| colspan="4" |
<center>'''FEVEREIRO'''</center>

| colspan="5" |
<center>'''MARÇO'''</center>

| colspan="5" |
<center>'''ABRIL'''</center>

| colspan="5" |
<center>'''MAIO'''</center>

| colspan="5" |
<center>'''JUNHO'''</center>

|
<center></center>

|-
|
<center>'''ATIVIDADE'''</center>

|
<center></center>

|
<center></center>

|
<center>'''14'''</center>

|
<center>'''21'''</center>

|
<center>'''07'''</center>

|
<center>'''14'''</center>

|
<center>'''21'''</center>

|
<center>'''25'''</center>

|
<center>'''28'''</center>

|
<center>'''04'''</center>

|
<center>'''11'''</center>

|
<center>'''18'''</center>

|
<center>'''25'''</center>

|
<center>'''29'''</center>

|
<center>'''02'''</center>

|
<center>'''09'''</center>

|
<center>'''16'''</center>

|
<center>'''23'''</center>

|
<center>'''30'''</center>

|
<center>'''03'''</center>

|
<center>'''06'''</center>

|
<center>'''13'''</center>

|
<center>'''21'''</center>

|
<center>'''28'''</center>

|
<center></center>

|-
|
Criação do projeto

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|-
|
Proposta de projeto

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|-
|
Criação de nós

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|-
|
Análise de dados

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|-
|
Desenvolvimento do CRUD

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|-
|
GUI

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|-
|
Teste de conceito

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center>'''X'''</center>

|
<center>'''X'''</center>

|
<center></center>

|
<center></center>

|-
|
Análise do teste de conceito

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center></center>

|
<center>X</center>

|}


# '''Riscos e mitigação'''

Biblioteca Arest se mostrar de difícil utilização ou de escopo não genérico e outra solução necessitar ser implementada; 

Arquitetura utilizada na aplicação se mostrar ineficaz ou de configuração complexa necessitando alterações; 

Mudança de escopos definidos nas sprints;

Falta de tempo devido a necessidade de aprendizado de novas tecnológicas por parte do desenvolvedor;

# '''Recursos materiais'''

Micro controlador – R$40;

Sensor de chuva – R$15; 

Internet shield – R$30; 

Servidor (será utilizado um equipamento já adquirido); 

Software – Todos os softwares utilizados são livres;

# '''Referências'''

Medium- IoT is eating the world: APIs and REST. Disponível em &lt; https:/<nowiki>/medium.com/</nowiki>@AlexandraBowen/iot-is-eating-the-world-apis-and-rest-9e0321bc6cbf &gt;. Acesso em 24 Abril 2018.

D Zone- REST Without JSON: The Future of IoT Protocols. Disponível em &lt; https:/<nowiki>/dzone.com/articles/json-http-and-the-future-of-iot-protocols</nowiki>&gt;. Acesso em 24 Abril 2018.

InforQ-rest e internet das coisas. Disponível em &lt; https:/<nowiki>/www.infoq.com/br/news/2013/12/rest-iot#</nowiki>&gt;. Acesso em 24 Abril 2018.

Multi-IOT e micro serviços. Disponível em &lt; <nowiki>http://www.grupomult.com.br/iot-comunicacao-de-dados-e-microservicos-uma-visao-integrada-para-suportar-industria-4-0/</nowiki>&gt;. Acesso em 24 Abril 2018.

aREST-Rest library . Disponível em &lt; https:/<nowiki>/arest.io/get-started</nowiki>&gt;. Acesso em 24 Abril 2018.

Spring-Spring Framework. Disponível em &lt; https:/<nowiki>/spring.io/</nowiki>&gt;. Acesso em 24 Abril 2018.

Java- Java software . Disponível em &lt; https:/<nowiki>/java.com/en/download/</nowiki>&gt;. Acesso em 24 Abril 2018.

React-JavaScript library. Disponível em &lt; https:/<nowiki>/reactjs.org/</nowiki>&gt;. Acesso em 24 Abril 2018.

Github-Git repository. Disponível em &lt; https:/<nowiki>/github.com/</nowiki>&gt;. Acesso em 24 Abril 2018.





