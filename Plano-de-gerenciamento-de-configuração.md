# Plano de gerência de configuração de software

## Objetivo

O objetivo do plano deste documento é definir as ferramentas utilizadas para o desenvolvimento do sistema, assim como os procedimentos de gerência de configuração de software.

## Ferramentas e tecnologias

Para o desenvolvimento do projeto foi preparado uma máquina virtual, utilizando o _Vagrant_, para que não existam problemas de configuração, ou versionamento durante o decorrer do projeto.

|Ferramenta/tecnologia|Descrição|Versão|
|:---------------------------:|-------------|---------|
|Python|Linguagem de programação utilizada para o desenvolvimento|2.7|
|Django|Framework web para a linguagem python |1.9.8|
|PostgreeSql|Banco de dados relacional open source|9.6|
|Git|Ferramenta para o controle de versão do código fonte |2.10.0|
|GitHub|Repositório git para hospedagem do controle de versão, assim como do código|N/A|
|Vagrant|Ferramenta de virtualização|1.8.5|
|Chef|Ferramenta para criar _shellscript_ apartir da linguagem ruby|0.17.17|
|Bootstrap|Framewor Css para simplificar o desenvolvimento front-end| 3 |
|Travis CI| Ferramenta de integração contínua |N/A|
|Nosetests| Ferramenta para executar testes unitários no sistema|1.3.7|
|Selenium| Ferramenta para criar testes de interface no sistema |2.0|
|Nginx | Sevidor HTTP trabalhando como front end de proxy reversa |1.10.1|
|Unicorn | Servidor de páginas HTTP | 5.0.1  |
|Fabric | Aplicação de deploy automático  |  2.1.0  |
| Codeclimate | Ferramenta online para análise de qualidade|N/A|

## Repositório

O projeto faz parte de um projeto _open source_ que se encontra no endereço  https://gitlab.com/brenddongontijo/SME-UnB/ como _upstream_, e o código desenvolvido durante o projeto estará disponível em https://github.com/fga-gpp-mds/2016.2-SME_UnB.

## Estrutura do repositório

![](https://github.com/fga-gpp-mds/2016.2-Time07-SME_UnB/wiki/imgs/estrutura_repositorio.png)

A branch master_upstream é a branch master do repositório oficial, seguida pela master, a qual é a última versão estável do código, em seguida vem a dev, na qual estão todas as funcionalidades em homologação, e finalmente cada uma das branchs de features, as quais derivam da branch dev.

### Responsabilidades

A equipe de gestão é responsável pela revisão de código, e implementação de algumas funcionalidades, enquanto a equipe de desenvolvimento é responsável pelo desenvolvimento e submissão de _pull requests_.

## Chef

Como citado por [Tiago Assunção](https://github.com/TiagoAssuncao) no [Plano de Gerenciamento de Configuração - WikiLegis](https://github.com/fga-gpp-mds/2016.2-WikiLegis/wiki/Plano-de-Gerenciamento-de-Configuração), a ferramenta utilizada para automatizar ambientes de desenvolvimento. Esta é implementada em [Ruby](https://www.ruby-lang.org/pt/), permitindo a execução de lógicas de programação no momento de configurar o ambiente, possibilitando a manipulação de arquivos, variáveis, pacotes, políticas de permissões, entre outros pontos. O [site oficial](https://www.chef.io/chef/)  apresenta mais informações sobre a mesma. 

Iremos aplicar funcionalidades simples, que executam a instalação na própria máquina do usuário.

### Instalação do Ambiente (Chef)
Para a configuração do ambiente de desenvolvimento, foi utiliza a tecnologia [Chef](#22-chef). Toda a receita foi desenvolvida em um [repositório](https://gitlab.com/brenddongontijo/SME-UnB/wikis/instalation-guide) aberto. Todo o processo foi dividido em três passos: 

1. Atualização e padronização do sistema
2. Instalação do ferramental
3. Configuração do ferramental
