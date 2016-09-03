# Documento de arquitetura
--------------------------------------------

##Controle de versões

| Versão        | Data          | Descrição  | Autor  |
| ------------- | ------------- | ---------- | ------- |
| 0.0           | 01/09/2016    | Versão inicial/template | Iago Carvalho |
| 0.1           | 01/09/2016    |      Desenvolvimento Visão lógica, Representação arquitetural, Metas e Restrições, Visão de caso de uso e Visão Lógica   | Caio Gabriel    |
|0.2  | 02/09/2016        |Realizações de caso de uso    | João Gabriel   |
|0.3       |  02/09/2016       | Desenvolvimento Viso da Implementaço (Visão Geral, Camadas)   | Ulysses Lara |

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
* CRUD -  Create / Read / Update / Delete </br><br>

----------------------------------------

----------------------------------------
#3. Visão Geral
Será apresentado inicialmente neste documento uma visão geral da arquitetura do software com suas respectivas características seguido de uma explicação de seus objetivos e restrições, sendo detalhado posteriormente os modelos de visões que ajudam a compreender a estrutura do sistema.

----------------------------------------

----------------------------------------
#4. Representação Arquitetural
O sistema será desenvolvido com base no modelo de arquitetura conhecido como MTV(Model-Template-View), que pode ser considerado como uma variação do modelo MVC (Model, View, Controller).

##Metas e Restrições da Arquitetura 
A arquitetura proposta tem como objetivo promover uma certa facilidade e flexibilidade em elaborar estratégias que auxiliem a definir a estrutura necessária para o desenvolvimento do SME, assim como as restrições e limitações que decorrem no desenvolvimento do software.

* Utilização do Framework Django
* Utilização do Banco de dados PostgreSQL
* Utilização do modelo MTV </br><br>

----------------------------------------
----------------------------------------
#5. Visão de casos de uso 
***Add imagem após correção
---------------------------------------

---------------------------------------
#6. Realizações de Casos de Uso
##Receber alertas