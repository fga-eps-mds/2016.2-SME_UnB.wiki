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
|0.7            | 13/09/2016  | Evolução: Realização de casos de uso                    | Fernando Aguilar|
|0.8           | 18/09/2016   | Evolução: Diagrama de casos de uso, Diagrama de classes e Atualização das realizações de casos de Uso. | Fernando Aguilar |
|0.9           | 20/09/2016   | Evolução: Adição da nomenclatura de rastreabilidade | Vinicius Bandeira |
|1.0           | 21/09/2016   | Evolução: Alterações para a primeira release, Diagramas e UC| Fernando Aguilar |
|1.1           | 21/09/2016   | Evolução: Alterações para a primeira release, Diagramas de pacote| Caio Gabriel |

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

###Camadas MVC

* **Model**: Gerencia diretamente os dados, a lógica da aplicação assim como as regras dela.
* **View**: Representa a parte vista pelo usuário, contém todos os elementos da interface como por exemplo botões, caixas de texto, etc.
* **Controller**: É a conexão entre as camadas de Model e View. É utilizada como comunicação entre essas duas camadas de forma a mostrar os dados contidos na camada Model para o usuário na camada View, por exemplo.

###Camadas MVT

* **Model**: A camada Model é a camada que será responsável pela leitura e escrita dos dados. Nela está contido as classes que conversarão com o banco de dados. Como o framework Django utiliza do recurso de  Mapeamento objeto-relacional (OMR), as tabelas do banco são representadas através de classes, onde o registro destas tabelas formam as instancias destas respectivas classes. Para o mapeamento dos dados, não será necessário utilizar códigos em SQL para garantir a persistência dos dados no banco. 
* **View**: A camada View será responsável pela implementação das regras de apresentação e negócio do nosso sistema. É nela onde iremos nos comunicar com a Model e a Template, cadastrando e tratando as informações recebidas. Retornando para o usuário uma resposta, como HTMLs, XML, ou erros encontrados.
* **Templates**: Templates é a camada que retorna a visão para o usuário do programa. Essa camada é composta por, HTML,CSS, javascript e etc. Geralmente linguagens focadas na apresentação do site para o usuário.

### Metas e Restrições da Arquitetura 
A arquitetura proposta tem como objetivo promover uma certa facilidade e flexibilidade em elaborar estratégias que auxiliem a definir a estrutura necessária para o desenvolvimento do SME-UnB, assim como as restrições e limitações que decorrem no desenvolvimento do software.

* Utilização do Python 2.7
* Utilização do Framework Django 1.10.8
* Utilização do Banco de dados PostgreSQL
* Utilização do modelo MTV 
* Conexão com a internet.

----------------------------------------
#4. Visão da Implementação  

A arquitetura _model templates view_ (MTV) como discutido anteriormente, é uma variação do modelo _model view controller_ (MVC). Essa mudança ocorre pois no framework Django algumas lógicas que ficariam na controller estão localizadas na model. Explicando de forma não tão detalhada, a _view_ no Django se assemelha ao que conhecemos pela _controller_ do MVC, enquanto os _templates_ do Django é algo proximo da _view_ no MVC. Esta modificação mantém a estrutura do MVC. Todavia, algumas coisas são alteradas, como a ausência da camada controller e o surgimento da camada templates. <br><br/>
Apesar de não haver controller em Django, o encargo atribuído por essa camada ainda é existente. O papel dela é repassado para os vários módulos do framework, com principal destaque para View. Essa camada funciona através de funções com parâmetros específicos que recebem requisições e retornam respostas. As chamadas requisições (request) são ações que dizem o que fazer, como por exemplo, _GET, DELETE, POST_. As respostas são encarregadas pelo retorno do estado do sistema ao usuário, podendo esta ser um warning ou mesmo uma outra página da aplicação. <br><br/>
Diferente da View do MVC que tem o encargo da comunicação com o usuário, no caso do MTV essa função fica com a camada dos templates que são os responsáveis por tais interações. Essas podem ser compostas por HTML, CSS, javascript e etc, todas linguagens voltadas a comunicação visual para o usuário. <br><br/>
O workflow desse modelo começa na requisição do usuário junto ao browser e então ao site. Ao realizar essa ação o arquivo de urls vai redirecioná-lo para a view do aplicativo especifico da requisição feita, esta irá então fazer as manipulações necessárias junto a model que então apresenta as templates, possibilitando assim o usuário visualizar e realizar diferentes operações, como desejar.

É importante ressaltar e explicar a existência dos _Django Applications_. Uma das principais características do framework, que garante o reaproveitamento dos componentes e a flexibilidade de código. Segundo a documentação do django, 
> "Um App é uma aplicação web que faz alguma coisa - Ex., um weblog ou um simples formulário."

Esta definição abrange toda a flexibilidade do conceito, mas na prática dificulta bastante o seu entendimento, pois os apps não são exatamente aplicações web, e sim funcionalidades web. É possível  fazer todo um projeto utilizando apenas um app, porém esta é uma abordagem muito incorreta. Vale ressaltar também o fato que é importante que o app seja bastante específico em sua responsabilidade. Isto viabiliza o reaproveitamento e simplifica a manutenção do código. 

Uma boa composição dos apps garante em certo nível, a qualidade do projeto. Permitindo uma melhor organização dos componentes implementados, assim como um baixo nível de acoplamento, contribuindo para a sustentabilidade do sistema.
<br></br>


----------------------------------------
#5. Visão de casos de uso <br><br/>

####Diagrama de Casos de uso
![Diagrama de Casos de Uso](http://i.imgur.com/G8obs8P.png)

###Descrição dos usuários:
* **Sistema**: Usuário definido como servidor, ou aplicação. Responsável por rodar o sistema na web e retornar informações para o usuário.
* **Administrador**: Usuário com todas as permissões de acesso do sistema.
* **Funcionário**: Usuário com algumas permissões de acesso definidas pelo administrador.


---------------------------------------

#6. Realizações de Casos de Uso
###6.1 UC01 - Manter Usuários.
A funcionalidade Manter usuários refere-se à capacidade de gerenciar os registros de usuários do sistema. 
####Esta pode ser dividida em 4 funcionalidades relacionadas, descritas a seguir:
#####6.1.1 Cadastrar Usuários.
Com esta funcionalidade, o administrador e somente este, está apto a cadastrar novos usuário sendo eles outros administradores ou funcionários padrão com suas respectivas permissões de acesso.
aplicação.
#####6.1.2 Visualizar usuários.
Permite que o administrador (ou usuário com a respectiva permissão), visualize todos os usuários cadastrados no sistema.
#####6.1.3 Excluir Usuários.
Garante ao administrador (ou usuário com a respectiva permissão), a capacidade de excluir usuários do sistema, como desejar.
#####6.1.4 Editar Cadastros.
Garante ao administrador (ou usuário com a respectiva permissão), a capacidade de editar os dados cadastrais de usuários, como por exemplo nome, email, etc. Cada usuário poderá acessar a sua respectiva página para poder editá-la, porém somente os descritos anteriormente poderão alterar dados dos diversos usuários existentes.

###6.2 UC02 - Efetuar Login.
Funcionalidade geral do sistema que permite que os usuarios entrem no mesmo. Em outras palavras, permite que o sistema verifique quem está o uilizando, fazendo as respectvias validações, garantindo também as respectivas permissões de acesso e user roles. 

###6.3 UC03 - Gerenciar permissões de acesso.
Cabe ao administrador que está realizando o cadastro de um novo usuário, a função de definir as permissões de acesso do cadastrado ao sistema. Permitindo um controle sobre as funcionalidades da aplicação.

###6.4 UC04 - Gerar Relatórios.
Esta função está associada ao(s) administrador(es) que podem visualizar relatórios referentes a cada dispositivo ou por localização, é possível também que o funcionário tenha acesso a esta função desde que o administrador tenha permitido.

###6.5 UC05 - Enviar Alertas
É definido pelo sistema do transdutor, a função de enviar ao usuário do sistema alguns alertas a respeito do funcionamento deste.

###6.6 UC06 - Receber alertas
Esta é a funcionalidade que possibilita o administrador do sistema receber alertas a respeito do funcionamento dos quadros de energia.

###6.7 UC07 - Manter Dispositivos
A funcionalidade manter dispositivos se refere à capacidade de gerenciar e supervisionar os dispositivos chamados Transdutores.
####Este caso de uso pode ser divido em 4 funcionalidades que serão descritas a seguir:
#####6.7.1 Cadastrar novos dispositivos.
Assim como nome diz, esta funcionalidade permite que o usuário cadastre novos dispositivos no sistema. Dispositivos estes que farão a coleta dos dados a serem trabalhados pelo sistema.
#####6.7.2 Editar dispositivos.
Funcionalidade que permite ao usuário alterar dados relacionados ao cadastro dos dispositivos. Caso ocorra uma atualização ou algo do gênero.
#####6.7.3 Excluir dispositivos.
Garante a capacidade de excluir dispositivos do sistema, conforme necessário.
#####6.7.4 Visualizar Dispositivos.
Permite que o usuário visualize todos os dados referentes aos dispositivos cadastrados previamente.

###6.8 UC08 - Simular fatura.
Cada dispositivo estará ligado a um quadro de energia, com isso é possível obter dados referentes ao consumo de cada quadro e assim prever uma possível fatura. O administrador também poderá permitir que funcionários tenham acesso a está funcionalidade.

###6.9 UC09 - Visualizar Dados.
Com esta funcionalidade é possível ver dados referentes a cada dispositivo ou por região. Ver dados como gasto em determinado mês ou se houve e quantas quedas do quadro de energia. A função está relacionada ao administrador que pode permitir acesso dos funcionários.


---------------------------------------
---------------------------------------
#7. Visão Lógica 
O SME utiliza a base de arquitetura MTV e design responsivo, em que o site se adapta ao browser do usuário, ou seja, os funcionários e o administrador podem acessar os dados a partir do navegador. Esses dois usuários ao entrarem em contato com a aplicação, automaticamente entrarão em contato com a view, no qual contem uma requisição, executando todas as ações logicas.

##Visão geral <br><br/>
![Visao geral](http://i.imgur.com/91eM8U7.jpg)


---------------------------------------
---------------------------------------

#8. Visão de dados
###Diagrama de Classes
![Visao de classes](http://i.imgur.com/vHXodYD.png)

####Diagrama de pacotes
![Diagrama de Pacotes](http://i.imgur.com/1rFUzRu.png)


---------------------------------------
---------------------------------------