# Plano de gerência de configuração de software

## Objetivo

O objetivo do plano deste documento é definir as ferramentas utilizadas para o desenvolvimento do sistema, assim como os procedimentos de gerência de configuração de software.

## Ferramentas e tecnologias

Para o desenvolvimento do projeto foi preparado uma máquina virtual, utilizando o _Vagrant_, para que não existam problemas de configuração, ou versionamento durante o decorrer do projeto.

|Ferramenta/tecnologia|Descrição|Versão|
|:---------------------------:|-------------|---------|
|Python|Linguagem de programação utilizada para o desenvolvimento| alskjdf|
|Django|Framework web para a linguagem python |     |
|PostgreeSql|Banco de dados relacional open source|    |
|Git|Ferramenta para o controle de versão do código fonte |   |
|GitHub|Repositório git para hospedagem do controle de versão, assim como do código|   |
|Vagrant|Ferramenta de virtualização|      |
|Chef|Ferramenta para criar _shellscript_ apartir da linguagem ruby|  |
|Bootstrap|Framewor Css para simplificar o desenvolvimento front-end| 3 |
|Travis CI| Ferramenta de integração contínua |   |
|Nosetests| Ferramenta para executar testes unitários no sistema|       |
|Selenium| Ferramenta para criar testes de interface no sistema |    |
|Nginx | Servidor de aplicações web |    |
|Unicorn | ???? |   |
|Fabric | ?????? |    |
| Codeclimate | Ferramenta online para análise de qualidade|     |

## Repositório

O projeto faz parte de um projeto _open source_ que se encontra no endereço  https://gitlab.com/brenddongontijo/SME-UnB/ como _upstream_, e o código desenvolvido durante o projeto estará disponível em https://github.com/fga-gpp-mds/2016.2-SME_UnB.

## Estrutura do repositório

![](https://github.com/fga-gpp-mds/2016.2-Time07-SME_UnB/wiki/imgs/estrutura_repositorio.png)

A branch master_upstream é a branch master do repositório oficial, seguida pela master, a qual é a última versão estável do código, em seguida vem a dev, na qual estão todas as funcionalidades em homologação, e finalmente cada uma das branchs de features, as quais derivam da branch dev.

### Responsabilidades

A equipe de gestão é responsável pela revisão de código, e implementação de algumas funcionalidades, enquanto a equipe de desenvolvimento é responsável pelo desenvolvimento e submissão de _pull requests_.
