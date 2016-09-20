## 1. Introdução
Este documento contém os processos utilizados para o gerenciamento de requisitos do projeto SmE-UnB, onde é possível observar todas as tarefas realizadas para organizá-los e mantê-los.

## 2. Processo de Gerenciamento de requisitos
![](http://i.imgur.com/NpBmgeN.png)

#### 2.1 Entrevista Com o cliente
É realizada uma reunião com a equipe de desenvolvimento junto ao cliente a fim de elicitar os requisitos.

#### 2.2 Desenvolver Documento de visão
É criado o documento de visão que possui o escopo do projeto, o problema , as necessidade e os requisitos funcionais e também é atualizado a matriz de rastreabilidade.

#### 2.3 Criar diagrama de caso de uso
Com base nos requisitos funcionais é criado o diagrama de caso de uso e é atualizado a matriz de rastreabilidade.

#### 2.4 Validar diagrama de caso de uso
Essa tarefa é realizada pela equipe de GPP e os Coaches da disciplina.

#### 2.5 Priorizar casos de uso
É executado o processo de priorização dos requisitos (Tópico 3).

#### 2.6 Especificar casos de uso priorizados
Detalhamento de cada caso de uso priorizado, como funcionará o sistema para os usuários, e como o sistema se comporta durante a execução do caso de uso.

#### 2.7 Validar especificações de caso de uso
Essa tarefa é realizada pela equipe de GPP e os Coaches da disciplina.

#### 2.8 Desenvolver casos de uso
Os casos de usos priorizados são desenvolvidos de acordo com especificação de casos de uso gerando o produto de software.

#### 2.9 Implantar Software
É realizado o deploy do software no servidor ao fim de cada desenvolvimento feito.

## 3. Processo de priorização dos requisitos
![](http://i.imgur.com/IzFP3My.png)

#### 3.1 Entrevista para priorizar os casos de uso
É realizada uma reunião com o cliente para priorizar os casos de uso que serão implementados.

#### 3.2 Escolher os casos de uso
É escolhido os casos de uso que possibilitem a implantação da arquitetura do software .

#### 3.3 Validar casos de uso priorizados
Os casos de usos priorizados pela equipe de desenvolvimento são apresentados para o cliente que valida se são os que ele deseja.

## 4. Estratégia de Rastreabilidade
Segundo o RUP a estratégia pode ser definida como a capacidade de relacionar diferentes elementos de um projeto entre si, podendo assim criar uma dependência entre eles a fim de facilitar a manutenção dos requisitos.

A técnica que será utilizada nesse trabalho será:
- Matriz de rastreabilidade - traz a relação entre elos de rastreabilidade. 
- Rastreabilidade horizontal - dependência entre elos de  diferentes níveis de abstração.
A matriz de rastreabilidade utilizada para representar a rastreabilidade horizontal  traz relação de dependência entre os elos de rastreabilidade possuindo a relação de dependência entre fonte (que é o requisito de maior nível de abstração) e o alvo (que é o requisito de menor nível de abstração) que pode ser representado pelo exemplo:

![](http://i.imgur.com/Ld2GgrZ.png)

Os elos de rastreabilidade propostos para esse trabalho são    
- Necessidades
- Requisitos Funcionais
- Casos de uso
Eles se relacionam ao nível de dependência e suas relações podem ser descritas com o seguinte diagrama:  

![](http://i.imgur.com/LogafHI.png)
