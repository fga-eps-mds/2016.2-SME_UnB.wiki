### SME-UnB
#####Visão do Negócio
-----------------------------------------

#SME-SISTEMA DE MONITORAMENTO DE ENERGIA
###Documento de visão
----------------------------------------

##Controle de versões

| Versão        | Data          | Descrição  | Autor  |
| ------------- | ------------- | ---------- | ------- |
| 0.0           | 18/08/2016 | Data inicial e estrutura do template | Iago Carvalho |
| 0.1           | 19/08/2016 | Desenvolvimento: Posicionamento e descrições dos envolvidos e usuários  | Caio Gabriel, joão Gabriel |
| 0.2           | 19/08/2016 | Evolução: Introdução, necessidades, Visão geral | fernando Aguilar |
| 0.3           | 23/08/2016 | Evolução: estrutura geral e correções | Caio Gabriel, Fernando Aguilar, Iago Carvalho, Ulysses Lara |
| 0.4           | 27/08/2016 | Evolução: Sentença de posição do produto| Joao Gabriel |

----------------------------------------

----------------------------------------

##1. Introdução
O objetivo deste documento é visualizar a necessidade de uma ferramenta para monitorar o consumo energético de cada campus contido na UnB, Outra função deste documento é facilitar o desenvolvimento do software. Tornando as metas, objetivos,   funcionalidades   e características,   todas   de   fácil   entendimento   para   que   todos os envolvidos na construção do sistema possam trabalhar no mesmo nível e no mesmo ritmo. 

##2. Escopo
O projeto se constitui de um sistema de login e cadastro de usuários sendo responsável também pela geração de relatórios, gráficos de consumo e afins para o monitoramento do consumo dos transdutores garantindo a sua funcionalidade. Possibilitando elaborar estratégias que auxiliem na sua economia e definir a estrutura necessária para criação do SME, assim como as restrições e limitações que decorrem no desenvolvimento do software.

##3. Objetivos
Este documento deve ser utilizado para uma melhor avaliação no desenvolvimento do software, possibilitando uma melhor noção das necessidades e características que serão descritas no documento de requisitos. Dessa forma visando esclarecer os objetivos e decisões a serem tomadas na construção e implementação do software.

------------------------------------------------

##4.Posicionamento
###4.1 Oportunidade de Negócios
Ha uma oportunidade de expansão do software em instituições que utilizam os mesmos tipos de transdutores e quadros de energia similares aos dos campos da UnB, assim como para a área industrial onde há um grande  gasto energético.

###4.2 Descrição do Problema 

| Problema   | Devido ao alto gasto de energia e falta de gestão sobre transdutores instalados.|
| ---------  | --------------------------------------------------------------------------------|
|  Impacto   | Gasto de energia sem o devido controle e a pouca praticidade na manutenção de   |
|            | quadros de energia.                                                             | 
| ---------- | --------------------------------------------------------------------------------|
|  Solução   | Desenvolvimento de uma aplicação capaz de auxiliar e ter um maior conhecimento  |
|            | de como está o consumo energético do campus ao longo do tempo, possibilitando,  |
|            | assim, elaborar possíveis estratégias que auxiliem em sua economia.             | 

###4.3 Sentença de Posição do Produto
|     Para      | Cada campus da Universidade de Brasília.                                       |
| ------------- | ------------------------------------------------------------------------------ |
|     O SME     | Aplicação web de gerenciamento de energia.                                     | 
| ------------- | ------------------------------------------------------------------------------ |
|               | Garante o controle de energia, assim como a possibilidade de proporcionar      |
|     Que       | uma manutenção eficaz e rápida dos quadros de distribuição de energia. Melhora |
|               | substancialmente a confiabilidade e a eficiência da operação energética.       | 
| ------------- | ------------------------------------------------------------------------------ |
| Diferente do  | ***************************                                                    |
| ------------- | ------------------------------------------------------------------------------ |
| Nosso produto | Atenderá a um pedido da Universidade de Brasília que trata do desejo da        | 
|               | Universidade de Brasília referente ao tratamento e informação em tempo real    |
|               | dos quadros de distribuição de energia dos campis da universidade.             |

##5. Descrições dos Envolvidos e Usuários
Os envolvidos do projeto em questão, são primeiramente Professor e Aluno da UNB a pedido da Prefeitura da Universidade de Brasília. Tendo em vista que se trata de um código aberto e de caráter auxiliador para uma instituição federal, houve a  necessidade de envolver mais pessoas e com isso buscou-se o apoio de alunos das disciplinas "Métodos de desenvolvimento de Software" e de "Gestão de Portfólio  e Projetos de software", da Universidade de Brasília. Em geral os envolvidos se tratam tanto de quem gere e administram a Prefeitura da Universidade quanto quem faz manutenção dos quadros de energia.

###5.1 Resumo dos Envolvidos

| Nome     | Descrição         | Responsabilidades
| ------------- | ------------- | ---------- | 
| Professores    | Avaliadores   | Orientar e avaliar o processo de desenvolvimento e o produto final. | 
| Alunos de Gpp  | Gestão e planejamento | Irão trabalhar na parte de planejamento do projeto, auxiliando na execução das atividades e gerenciando os alunos de MDS. | 
| Alunos de MDS  | Desenvolvimento | Desenvolvimento da documentação do projeto, elaboração da aplicação, bem como na sua implementação.| 
| Cliente        | Requisição do sistema | Utilização e avaliação do sistema e fornecimento da aplicação base. | 
| Funcionários   | Utilização do sistema | Interpretação/monitoramento dos dados gráficos e relatórios. | 
| coachs         | Orientação | Treinamento e avaliação | 

###5.2 Resumo dos Usuários

| Nome     | Descrição         | Responsabilidades | Envolvidos |
| ------------- | ------------- | ---------- | ---------- |
| Administrador   | Administrador do e  Gerenciamento (permissão ilimitada).  | Inclusão e exclusão no sistema, fazer backup, imprimir Relatórios, adicionar novos funcionários ,administrar o que cada funcionário ver/tem acesso | Consultor técnico e Funcionários representam os interesses dos administradores.  |
| Funcionário | Funcionário que tenha permissão  limitada (restrição) para a utilização do sistema.  | Analise de dados a respeito dos quadros. | Consultor técnico e Funcionários.  |

###5.3 Principais Necessidades dos Usuários ou dos Envolvidos

| Necessidades    | Preocupações  | 
| ------------- | ------------- |
| Controle do funcionamento dos transdutores  | Rápida Manutenção dos quadros de energia. | 
| Controle dos dados monitorados  | Caso exista alguma anormalidade nos padrões. | 
| Controle de custos e gastos  | Gastos excedentes.|

##6. Visão Geral do Produto 
Esta seção oferece uma visão de nível superior dos recursos do produto.

###6.1 Perspectiva do produto
Permitir uma maior noção de algumas informações essenciais referentes  aos transdutores, sensores que serão futuramente instalados nos quadros de energia de toda a UnB.

###6.2 Funções do produto
O software proposto inicialmente, tem como funcionalidade principal servir como  uma plataforma de controle e informação sobre a situação da energia elétrica referente aos 4 diferente campis da Universidade de Brasília. Podendo gerar relatórios, alertas e visualizar os dados e a situação em tempo real, sendo estes atualizado em um pequeno período de tempo.

###6.3 Suposições e dependências
O sistema depende de conexão com servidores e com sensores que medem os valores do quadro de energia  qualquer avaria nessas dependências podem acarretar em mal funcionamento no programa, no caso dos sensores pode ocorrer a armazenagem indevida de dados o que pode gerar relatórios e gráficos inválidos e erros nos servidores pode ocorrer que o sistema fique fora do ar.  

###6.4 Estimativa do Custo Inicial
??

###6.5 Precedência e Prioridade
Devem ser priorizadas no projeto as funcionalidades de: 
-Login 
-Geração de relatórios com os filtros
<br><br>
As funcionalidades que não devem ser priorizadas são:
-Geração dos gráficos
-Simulação da fatura
-Sistema de alarme
















