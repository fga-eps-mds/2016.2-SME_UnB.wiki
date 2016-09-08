# Documento de arquitetura
--------------------------------------------

##Controle de versões

| Versão        | Data          | Descrição  | Autor  |
| ------------- | ------------- | ---------- | ------- |
| 0.0           | 01/09/2016    | Versão inicial/template | Iago Carvalho |
| 0.1           | 01/09/2016    |      Desenvolvimento Visão lógica, Representação arquitetural, Metas e Restrições, Visão de caso de uso e Visão Lógica   | Caio Gabriel    |
|0.2  | 02/09/2016        |Realizações de caso de uso    | João Gabriel   |
|0.3       |  02/09/2016       | Desenvolvimento Visão da Implementação (Visão Geral, Camadas)   | Ulysses Lara |
|0.4           | 03/09/2016    | Implementação na wiki, correções | Iago Carvalho |
|0.5           | 04/09/2016    | Estrutura, Evolução (Visao de implementação, introdução), correções gramaticais| Fernando Aguilar|
|0.6            | 07/09/2016  | Evolução: Visão de implementação, visão de casos de uso. | Fernando Aguilar|
----------------------------------------

----------------------------------------

#1. Introdução
---------------------------------------
##1.1 Finalidade
Este documento oferece uma visão geral da arquitetura do sistema, explicando detalhadamente as diversas e abrangentes subdivisões arquiteturais no projeto. Objetivando capturar e definir as decisões arquiteturais que foram tomadas em relação ao produto. Podendo assim fornecer aos envolvidos no desenvolvimento do projeto, uma visão ampla sobre tais aspectos. 

Facilita o entendimento, o desenvolvimento, a manutenção e a evolução do mesmo, seja pela equipe descrita nas outras documentações ou seja por futuros envolvidos. Vale ressaltar o fato de que devido ao ambiente dinâmico de produção, esta pode não ser a versão final deste documento.


##1.2 Escopo
Serão descritos neste documento, os componentes de software, padrões,  plataformas de desenvolvimento, hardware e frameworks utilizados para o desenvolvimento do SME. Assim como as restrições, metas, representações arquiteturais e seus diversos requisitos. 
É também objetivo deste, orientar os envolvidos no desenvolvimento do projeto com diferentes modelos de visão para representação da estrutura do software. Possuindo dependências com outros documentos, é diretamente influenciado pelo documento de visão e servirá como apoio para a definição das especificações de casos de uso.

##1.3 Visão Geral
Este documento foi estruturado da seguinte forma:
* Introdução
* Definições
* Representação Arquitetural
* Visão da Implementação
* Visão de casos de uso
* Realizações de Casos de Uso
* Visão Lógica
* Visão de dados

----------------------------------------

----------------------------------------
#2. Definições, Acrônimos e Abreviações
	
* SME - Sistema de Monitoramento Energético 
* UnB - Universidade de Brasília
* FGA - Faculdade do Gama
* MDS - Metodos de Desenvolvimento de Software
* GPP - Gestão de Portifólio e Produto
* MVC - Model View Controller
* MVT - Model View Templates 
* CRUD - Create / Read / Update / Delete 


----------------------------------------
#3. Representação Arquitetural
O sistema será desenvolvido com base no modelo de arquitetura conhecido como MTV(Model-Template-View), que pode ser considerado como uma variação do modelo MVC (Model, View, Controller).
* Model: Gerencia diretamente os dados, a lógica da aplicação assim como as regras dela.
* View: Representa a parte vista pelo usuário, contém todos os elementos da interface como por exemplo botões, caixas de texto, etc.
* Controller: É a conexão entre as camadas de Model e View. É utilizada como comunicação entre essas duas camadas de forma a mostrar os dados contidos na camada Model para o usuário na camada View, por exemplo.

### Metas e Restrições da Arquitetura 
A arquitetura proposta tem como objetivo promover uma certa facilidade e flexibilidade em elaborar estratégias que auxiliem a definir a estrutura necessária para o desenvolvimento do SME, assim como as restrições e limitações que decorrem no desenvolvimento do software.

* Utilização do Python 2.7
* Utilização do Framework Django 1.10.8
* Utilização do Banco de dados PostgreSQL
* Utilização do modelo MTV 

----------------------------------------
#4. Visão da Implementação  

A arquitetura _model templates view_ (MTV) como discutido anteriormente, é uma variação do modelo _model view controller_ (MVC). Essa mudança ocorre pois no framework Django algumas lógicas que ficariam na controller estão localizadas na model. Explicando de forma não tão detalhada, a _view_ no Django se assemelha ao que conhecemos pela _controller_ do MVC, enquanto os _templates_ do Django é algo proximo da _view_ no MVC. Esta modificação mantém a estrutura do MVC. Todavia, algumas coisas são alteradas, como a ausência da camada controller e o surgimento da camada templates. <br><br/>
Apesar de não haver controller em Django, o encargo atribuído por essa camada ainda é existente. O papel dela é repassado para os vários módulos do framework, com principal destaque para View. Essa camada funciona através de funções com parâmetros específicos que recebem requisições e retornam respostas. As chamadas requisições (request) são ações que dizem o que fazer, como por exemplo, _GET, DELETE, POST_. As respostas são encarregadas pelo retorno do estado do sistema ao usuário, podendo esta ser um warning ou mesmo uma outra página da aplicação. <br><br/>
Diferente da View do MVC que tem o encargo da comunicação com o usuário, no caso do MTV essa função fica com a camada dos templates que são os responsáveis por tais interações. Essas podem ser compostas por HTML, CSS, javascript e etc, todas linguagens voltadas a comunicação visual para o usuário. <br><br/>
O workflow desse modelo começa na requisição do usuário junto ao browser e então ao site. Ao realizar essa ação o arquivo de urls vai redirecioná-lo para a view do aplicativo especifico da requisição feita, esta irá então fazer as manipulações necessárias junto a model que então apresenta as templates, possibilitando assim o usuário visualizar e realizar diferentes operações, como desejar.

É importante ressaltar e explicar a existência dos _Django Applications_. Uma das principais características do framework, que garante o reaproveitamento dos componentes e a flexibilidade de código. Segundo a documentação do django, 
> "Um App é uma aplicação web que faz alguma coisa - Ex., um weblog ou um simples formulário."

Esta definição abrange toda a flexibilidade do conceito, mas na prática dificulta bastante o seu entendimento, pois os apps não são exatamente aplicações web, e sim funcionalidades web. É possível sim fazer todo um projeto utilizando apenas um app, porém esta é uma prática bastante incorreta. Vale ressaltar também o fato que é importante que o app seja bastante específico em sua responsabilidade. Isto viabiliza o reaproveitamento e simplifica a manutenção do código. 

Uma boa composição dos apps garante em certo nível, a qualidade do projeto. Permitindo uma melhor organização dos componentes implementados, assim como um baixo nível de acoplamento, facilitando a sustentabilidade do sistema.
<br></br>
###Camadas

* **Model**: A camada Model é a camada que ira ser responsável pela leitura e escrita dos dados, ela contem a nossas classes que irão se relacionar com o banco de dados, como o framework do django utiliza do Mapeamento de Objetos Relacionais (OMR) para o mapeamento dos dados não sera necessário utilizar de comando SQL para se ter a persistência dos dados no banco de dados.
* **View**: A camada View sera responsável pela implementação das regras de negocio e das regras de apresentação do nosso sistema, nela é onde vamos nos comunicar com a Model e a Template, cadastrando e tratando as informações recebidas e retornando para o usuário uma resposta,como HTMLs,XML,ou erros encontrados.
* **Templates**: Os templates são a camada que retorna a visão para o usuário do programa essa camada é composta por, HTML,CSS, javascript e etc,  geralmente linguagens focadas na visualização do site para o usuário. 

----------------------------------------
#5. Visão de casos de uso <br><br/>
![Diagrama de Casos de Uso](http://i.imgur.com/tTCOtgB.jpg)

---------------------------------------

---------------------------------------
#6. Realizações de Casos de Uso
##Receber alertas
Esta é a funcionalidade que possibilita ao administrador do sistema possa receber alertas a respeito dos quadros de energia, tais como  queda do quadro de energia ou picos de energia. 
##Cadastrar novos dispositivos
Assim como nome diz é possível adicionar, editar e excluir os dispositivos, que estarão a mercer da natureza podem apresentar defeitos e ou quebrar, precisando assim remove-los do sistema e acionar um novo.
##Cadastrar Usuários
Com esta funcionalidade é possível ao administrador cadastrar novos usuário sendo eles outros administradores ou funcionários.
##Gerenciar funcionalidade dos usuários
Com esta funcionalidade é possível para o administrador gerenciar o que cada funcionário pode ou não pode ver,assim como pode ou não ter acesso.
##Gerar Relatórios
Esta função está associada ao(s) administrador(es) que podem  visualizar relatórios referentes a cada dispositivo ou por localização, é possível também que o funcionário tenha acesso a esta função desde que o administrador tenha permitido.
##Simular fatura
Cada dispositivo estará ligado a um quadro de energia, com isso é possível obter dados referentes ao consumo de cada quadro e assim prever uma possível fatura. O administrador também poderá permitir que funcionários tenham acesso a esta funcionalidade.
##Visualizar Dados
Com esta funcionalidade é possível ver dados referentes a cada dispositivo ou por região. Ver dados como gasto em determinado mês ou se houve e quantas quedas do quadro de energia. A função está relacionada ao administrador que pode permitir acesso dos funcionários.
##Visualizar Status do Dispositivo
Sendo possível ao(s) administrador(es) definir(em) quais funcionários terão acesso a esta função. Ela mostra status do dispositivos que estão ativos ou inoperantes, facilitando assim a manutenção dos que tiverem defeitos.

---------------------------------------
---------------------------------------
#7. Visão Lógica 
O SME utiliza a base de arquitetura MTV e design responsivo, em que o site se adapta ao browser do usuário, ou seja, os funcionários e o administrador podem acessar os dados a partir do navegador. Esses dois usuários ao entrarem em contato com a aplicação, automaticamente entrarão em contato com a view, no qual contem uma requisição, executando todas as ações logicas.

---------------------------------------
---------------------------------------


----------------------------------------
----------------------------------------
#9. Visão de dados

---------------------------------------