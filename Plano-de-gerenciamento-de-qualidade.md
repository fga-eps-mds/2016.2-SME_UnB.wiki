# Plano de gerenciamento de qualidade

## Objetivo
  O objetivo deste documento é estabelecer um limite mínimo de qualidade de software, e como este limite será medido, além de determinar a periodicidade das análises para garantir que o produto esteja sempre com a qualidade desejada.

## Ferramentas
  A ferramenta que será utilizada para a medição da qualidade do software será o _code climate_, que faz análise estática e realiza os testes diretamente do código hospedado no _github_.

  Como resultado, o _code climate_ gera um dashboard com todos os erros encontrados, no software.

## As métricas

  Métricas de software podem ser adquiridas estaticamente ou dinamicamente, e significam diversas coisas diferentes. Para o controle de qualidade do software desenvolvido neste projeto, utilizaremos as ferramentas disponibilizadas pelo _code climate_ para analisar as seguintes métricas:

  * pep8 - estilo de código em python???????
  * Radon - complexidade ciclomática;
  * Duplication - Duplicação de código;
  * SCSS Lint - estilo de folha de estilo;

  Além do _code climate_ será utilizado a ferramenta _Nosetests_ para se obter a cobertura de código, a mesma será executada pela integração contínua, dando-nos apenas  o valor da cobertura.


#### interpretação das métricas

  Para a análise das métricas foram estabelecidos limites, baseados na experiência técnica da equipe.

|Métrica|Bom|Regular|Crítico|
|:-----:|---|-------|-------|
| Complexidade ciclomática | 0 a 20 | 21 a 60 | acima de 60|
| Duplicação de código | 0% a 1% | 1,1% a 2% | acima 2,1%|
| Quebras no padrão de código | 0 a 5 | 6 a 10 | acima de 11 |
| Cobertura de código	| acima de 95% | acima de 90% | abaixo de 90%|


  Para a interpretação das métricas será utilizado apenas os problemas gerados pela equipe de do projeto, tendo em vista que o mesmo é um software livre, e que não o estamos criando do zero.

#### Análise das métricas

As métricas serão colidas toda vez que uma funcionalidade for requisitar o _merge_ com a _branch master_, garantindo assim, que nenhum código com qualidade inferior as especificações colocadas a cima possa ser colocado em produção.

#### Métricas no _codeclimate_

Para encontrar as métricas no dashboard do _codeclimate_ é necessário acessar o site https://codeclimate.com/github/fga-gpp-mds/2016.2-SME_UnB e acessar o botão de engrenagem, o qual levará para a parte das builds, onde serão encontrados todas as builds.

Entrando na build selecionada, o _codeclimate_ irá mostrar os erros no código e o por que esses pedaços de código são considerados problemáticos.
