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

----------------------------------------

----------------------------------------

#1. Introdução
---------------------------------------
##Finalidade
Este documento visa fornecer uma visão geral da arquitetura do Sistema de monitoramento de energia através do detalhamento dos componentes da mesma para descrever diferentes aspectos do sistema e justificar as decisões arquiteturais tomadas no desenvolvimento do projeto.


##Escopo
Serão descritos no Documento de arquitetura os componentes de software, padrões,  plataformas de desenvolvimento, hardware e frameworks utilizados para o desenvolvimento do SME, assim como as restrições, metas, representações arquiteturais e seus diversos requisitos. É também objetivo deste documento orientar os envolvidos no desenvolvimento do projeto com diferentes modelos de visão para representação da estrutura do software.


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
* CRUD -  Create / Read / Update / Delete 

----------------------------------------

----------------------------------------
#3. Visão Geral
Será apresentado inicialmente neste documento uma visão geral da arquitetura do software com suas respectivas características seguido de uma explicação de seus objetivos e restrições, sendo detalhado posteriormente os modelos de visões que ajudam a compreender a estrutura do sistema.

----------------------------------------

----------------------------------------
#4. Representação Arquitetural
O sistema será desenvolvido com base no modelo de arquitetura conhecido como MTV(Model-Template-View), que pode ser considerado como uma variação do modelo MVC (Model, View, Controller).
    *Model: Gerencia diretamente os dados, a lógica da aplicação assim como as regras dela.
    *View: Representa a parte vista pelo usuário, contém todos os elementos da interface como por exemplo botões, caixas de texto, etc.
    *Controller: É a conexão entre as camadas de Model e View. É utilizada como comunicação entre essas duas camadas de forma a mostrar os dados contidos na camada Model para o usuário na camada View, por exemplo.


##Metas e Restrições da Arquitetura 
A arquitetura proposta tem como objetivo promover uma certa facilidade e flexibilidade em elaborar estratégias que auxiliem a definir a estrutura necessária para o desenvolvimento do SME, assim como as restrições e limitações que decorrem no desenvolvimento do software.

* Utilização do Framework Django
* Utilização do Banco de dados PostgreSQL
* Utilização do modelo MTV 

----------------------------------------
----------------------------------------
#5. Visão de casos de uso <br><br/>
Add imagem após correção <br><br/>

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
#8. Visão da Implementação 
* Como mencionado sera utilizado a arquitetura de camadas Model-View-Templates <br><br/>

add imagem <br><br/>

A arquitetura model templates view (mtv) como discutido anteriormente é uma variação do modelo model view controller (mvc), essa mudança ocorre pois o framework django obriga a utilização dessa modelo, essa modificação permanece com algumas camadas do mvc como as models porem ela altera algumas coisas, como a ausência da camada controller e o surgimento da camada templates. <br><br/>
Apesar de não haver controller em django o encargo atribuído por essa camada ainda é existente porem o papel dela e repassado para o vários módulos do framework com principal destaque para View que tem um papel parecido com a da controller, essa camada funciona através de funções que tem como parâmetros requisições(request) para pode passar o estado pelo sistema e retornam respostas são responsáveis pela comunicação com os templates. <br><br/>
Diferente da View do mvc que tem o encargo da comunicação como usuário no caso do mtv essa função fica com a camada dos templates que são os responsáveis por essa interação,essas são compostas por HTML,CSS, javascript e etc, todas linguagens voltadas a comunicação visual para o usuário. <br><br/>
O workflow desse modelo começa na requisição do usuário junto ao browser ao site, ao realizar essa ação o arquivo de urls vai redirecioná-lo para a view do aplicativo especifico da requisição feita, esta ira então fazer as manipulações necessárias junto a model e a templates para apresentar e realizar as operações desejadas pelo usuário. 

##Camadas

* **Model**: A camada Model é a camada que ira ser responsável pela leitura e escrita dos dados, ela contem a nossas classes que irão se relacionar com o banco de dados, como o framework do django utiliza do Mapeamento de Objetos Relacionais (OMR) para o mapeamento dos dados não sera necessário utilizar de comando SQL para se ter a persistência dos dados no banco de dados.
* **View**: A camada View sera responsável pela implementação das regras de negocio e das regras de apresentação do nosso sistema, nela é onde vamos nos comunicar com a Model e a Template, cadastrando e tratando as informações recebidas e retornando para o usuário uma resposta,como HTMLs,XML,ou erros encontrados.
* **Templates**: Os templates são a camada que retorna a visão para o usuário do programa essa camada é composta por, HTML,CSS, javascript e etc,  geralmente linguagens focadas na visualização do site para o usuário. 


----------------------------------------
----------------------------------------
#9. Visão de dados

---------------------------------------