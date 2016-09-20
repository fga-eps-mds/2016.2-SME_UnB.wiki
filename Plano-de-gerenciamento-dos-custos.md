# 1. Objetivo do plano de Gerenciamento de custo
Para o presente plano será descrito o planejamento de gerenciamento de custos do projeto SME-UnB. Este apresentará os custos do projeto, bem como gastos de recursos humanos, equipamentos necessários, locação de estabelecimento, dentre outros.

#2. Método de gerenciamento dos custos.
A fim de ter o controle sobre os custos do projeto, iremos utilizar uma sequência de estimativas e compará-las.

Primeiramente, iremos definir como os custos serão planejados. Após, na sessão 3, serão definidos os passos para definir os valores: planejados, reais e agregados.
##2.1 Planejar o gerenciamento dos custos
O planejamento de gerenciamento de custos terá como entradas os seguintes artefatos:

* Plano de gerenciamento de projeto<br>
* Termo de abertura do projeto<br>
* Fatores ambientais da organização<br>

O plano de gerenciamento de projetos será utilizado para embasar o momento em que o plano de custos será utilizado, bem como a sua importância dentro do projeto de desenvolvimento.

Com o termo de abertura do projeto, será possível analisar quais especificações do projeto, quanto à equipe que integrará o grupo de desenvolvimento e de gerenciamento, escopo, prazos estabelecidos para a entrega, custos disponíveis. Todas essas entradas serão úteis para estimarmos os custos planejados.

Os fatores ambientais da organização serão utilizados para explicar algumas variâncias e peculiaridades do projeto. Alguns exemplos deste ponto são os valores para a utilização dos alunos nas disciplinas de MDS e GPP, tempo estipulado de cada integrante da equipe para uma semana de trabalho.

##2.2 Estimar custo
Para estimar o custo planejado do projeto, foram levantados alguns pontos como custo das horas de trabalho dos alunos da FGA, atuando como desenvolvedores e gerentes do projeto, máquinas adquiridas.

| Recurso 	| Descrição 	| Valor 	| Unidade de medida 	| Referência 	|
|------------------------	|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|----------------------	|-------------------	|-------------------------------------------------------------------------------------------------------	|
| Desenvolvedor 	| Integrante da equipe responsável pelo desenvolvimento do software do projeto, todos alocados pela disciplina de Metodologia de Desenvolvimento de Software (MDS) 	| R$12.100,00 	| Ano 	| Relatório de Gestão Acadêmica da UnB 2015 http://www.dpo.unb.br/documentos /Relatorio_Gestao_2015.pdf 	|
| Gerente 	| Integrante da equipe responsável pelo gerenciamento da equipe de desenvolvimento do software do projeto, todos alocados pela disciplina de Gerenciamento de Projeto e Portfólios (GPP) 	| R$12.100,00 	| Ano 	| Relatório de Gestão Acadêmica da UnB 2015 http://www.dpo.unb.br/documentos/ Relatorio_Gestao_2015.pdf 	|
| Computadores 	| Máquinas adquiridas para que toda a equipe do projeto 	| 2892,00 	| Unidade 	| Média do preço dos notebooks da equipe 	|
| Ambiente de Reunião 	| Local alugado para executar as reuniões 	| R$ 400,00	| Mês 	| Aluguel da casa de um morador do gama componente do time |
| Internet 	| Internet utilizada para o desenvolvimento das atividades - 15 mb 	| R$ 104.90 	| Mês 	| Tabela de preços da NetVirtua 	|
| Servidor Digital Ocean 	| Servidor utilizado para hospedar o site desenvolvido 	| 10 $ por mês = 32,60 	| Mês 	| Tabela de preços de servidores da Digital Ocean https://www.digitalocean.com/pricing/ 	|
##2.3 Determinar o orçamento

Dado o custo estimado do projeto, conseguimos a partir daí definir o orçamento total do projeto. Este será detalhado na planilha a seguir:

| Recurso | Quantidade | Valor do recurso/Unidade de medida | Cálculo | Valor total |
|---------------------------|-----------------------|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Equipe de Desenvolvedores | 5 Desenvolvedores | R$16,80 (reais/hora) | Pode ser visto na sessão [Cálculo de RH](https://github.com/fga-gpp-mds/2016.2-SME_UnB/wiki/Plano-de-gerenciamento-dos-custos#c%C3%A1lculo-de-rh) | Valor Total = 5(integrantes) * 16,80(custo/hora) = R$ 84,00/hora |
| Equipe de Gerentes | 5 Gerentes | R$16,80 (reais/hora) | || | Valor Total = 5(integrantes) * 16,80(custo/hora) = R$ 84,00/hora |
| Computadores | 10 Máquinas estimadas | R$ 2892/unidade | (Quantidade de usuários) * (Preço médio da máquina) | Valor Total = 2892 * 10 = x |
| Ambiente de Reunião | 1 sala alocada | R$ 400/mês | (Preço do aluguel * quantidade de semanas no mês) | Valor Total = 400 * 4 = 1600,00 |
| Internet | 1 rede contratada | R$ 104.90/mês | Não aplicável | Valor Total = 104,90 |
| Servidor Digital Ocean | 1 servidor alugado | R$ 32.60/mês | Não aplicável | Valor Total = 32,60 |

Para fazer a estimativa do RH para a primeira Release, serão contabilizadas as horas que se planeja que um time trabalhe durante uma semana. Sendo que a release contém sete semanas:

Custo total release 1 = (Semanas) * (Horas por semana) * (Números de integrantes) * (Preço da hora por integrante)<br>
Custo total Release 1 = 6 * 10 * 10 * 16,80 = R$ 10.800,00

Dessa maneira, conseguimos obter o custo do projeto dentro de um determinado tempo de projeto. Assim, para a primeira Release, que tem suas datas estabelecidas no cronograma, terá o custo representado na tabela abaixo:

| Total               | R$ 40.660,63             |
|---------------------|--------------------------|
| Custo de RH         | R$ 10.800,00             |
| Computadores        | 2892*10 = R$ 28920,00     |
| Ambiente de Reunião | 400*(7/4) = R$ 700,00    |
| Internet            | 104.90*(7/4) =,R$ 183,57 |
| Servidor            | 32,60*(7/4) = R$ 57,05   |

Dessa maneira, agora será estimado o custo da Release 2, não levando em consideração as máquinas adquiridas da Release 1. Nesta fase, teremos uma semana a menos, assim, o custo de RH será menor:

| Total               | R$ 10.886,25             |
|---------------------|--------------------------|
| Custo de RH         |  R$ 10.080,00            |
| Ambiente de Reunião | 400*(6/4) = R$ 600,00    |
| Internet            | 104.90*(6/4) =  R$ 157,35|
| Servidor            | 32,60*(6/4) = R$ 48,90   |

Sendo assim, a estimativa total do projeto segue a seguinte fórmula:<br>
Custo total projeto = (custo total r1) + (custo total r2)<br>
Custo total projeto  = X + Y<br>


##2.4 Controlar custos
Afim de nos auxiliar com o plano de custos e com o controle deste custo, iremos utilizar indicadores, que, no final das contas, nos auxiliam em analisar o valor real, planejado e agregado do projeto. Estes indicadores serão detalhados a seguir, de acordo com o estabelecido no PMBoK:

* Valor Planejado - VP
* Valor Agregado - VA
* Custo Real - CR
* Orçamento do Término - ONT
* Variação de Custos - VC  - Fórmula = VC = VA - CR
* Variação de Prazos - VPR  - Fórmula = VPR = VA – VP
* Variação no Término - VNT  - Fórmula = VNT = ONT – ENT
* Índice de Desempenho de Custos - IDC  - Fórmula = IDC = VA/CR
* Índice de Desempenho de Prazos - IDP  - Fórmula = IDP= VA/VP
* Estimativa de Término - ENT  - Fórmula = ENT = ONT / IDC
* Estimativa pra Terminar - ETP  - Fórmula = EPT = ENT – ETC
* Índice de Desempenho para Término - IDPT  - Fórmula = DPT = (ONT – VA)/(ONT – CR)

#3. Documentos padronizados dos custos.
Planilha de Horas - Utilizado para monitorar o tempo de trabalho gasto pelos integrantes da equipe.

#4. Ferramentas.
Gantter for Google Drive - Cronograma utilizado para acompanhar e gerenciar as atividades estipuladas

Google Drive - Armazenamento das planilhas do projeto, bem como as estimativas.

***
-------------------------


###### Cálculo de RH
Considerando que o curso de Engenharia de Software, no qual os alunos das disciplinas estão matriculados, exige 240 créditos para um aluno se formar em 5 anos(10 semestres) e que cada crédito corresponde à 15 horas/aula. Sendo assim o custo de formar um aluno na UnB é de 5 vezes o custo anual(R$12.100,00),ou seja, R$60.500,00.Diante disso, é possível concluir que se multiplicarmos 240(créditos) por 15(horas/aula) obtemos o valor total de horas para se formar um aluno da UnB, sendo esse valor total de 3.600 horas. Se dividirmos o custo total de formação(R$60.500,00) pelo total de horas(3.600) teremos o custo da hora de um aluno da UnB, sendo esse valor R$16,80 (reais/hora).O projeto ocorrerá em um período de 15 semanas durante um semestre com data final a apresentação da 2 Release, projeto que no qual cada estudante irá dedicar 10 horas por semana a disciplina, ou seja, haverá um esforço de 150 horas para a disciplina durante o semestre.Deste modo cada aluno irá custar R$2.520 ao projeto, visto que R$2.520,00 é o resultado da multiplicação de 150 (horas) e de R$16,80 (reais/hora).


# 5. Track de custos

### Release 0

  Durante a release 0, criada apenas para simbolizar os custos iniciais, os únicos custos existentes foram das máquinas, e dos ambientes, sendo o valor total de R$ 29.424,90, gastos diretamente com preparação do ambiente de desenvolvimento.

### Release 1

  Durante a release 1 foram executadas 2 semanas de trabalho, onde já se conseguiu um gráfico de custo esperado, e ao final da mesma, o custo total esperado era de R$ 31.209,90, o total executado foi de R$ 30.680,98 e o valor agregado estava na casa de R$ 30.113,79.

![Custo release 1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-SME_UnB/imgs/grafico_release_1.png)

### Release 2

  Para a release 2 houveram mais 2 semanas de trabalho, e finalizou com um custo esperado de R$ 34.354,90, custo total executado de R$ 33.187,82 e valor agregado de R$ 34.936,01.

  Esta diferença nos valores do executado e agregado, apresenta um pequeno erro de planejamento, onde a equipe foi subestimada conseguindo entregar mais do que gastou.

![Custo release 2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-SME_UnB/imgs/granfico_release_2.png)

### Release 3

  A release 3 também de 2 semanas finalizou com um custo esperado de R$ 39.769,80, total executado de R$ 37.508,84 e agregado de R$ 39.771,07 o que mostra um agravamento no problema previamente descrito, e que deve ser preocupante a ponto de ser refeito o planejamento, pois a equipe está ganhando para não trabalhar.

![Custo release 3](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-SME_UnB/imgs/grafico_release_3.png)
