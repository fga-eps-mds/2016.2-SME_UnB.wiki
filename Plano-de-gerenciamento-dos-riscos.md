# Plano de gerenciamento dos riscos

#### Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|27/08/2016|0.1|Criação do documento de risco|Laércio Silva|
|02/09/2016|0.2|Características do risco e detalhamento|Laércio Silva|
|06/09/2016|0.3|Finalização da tabela de riscos|Laércio Silva|
|07/09/2016|0.4|Correção documento|Laércio Silva|
|09/09/2016|0.5|Complemento da introdução e identificação|Laércio Silva|
|16/09/2016|1.0|Finalização do documento e ajustes|Laércio Silva|
______________________

# Objetivo

Este documento tem como objetivo pressupor condições que dispõem de algum risco para a equipe de desenvolvimento bem como de gerência. Dessa forma, serão adotadas estratégias para conter os riscos.  Este documento irá tratar sobre os riscos conhecidos.

# Introdução

O que é um risco?
    Risco é a probabilidade de alguma ameaça ou acontecimento eventual ocorrer, sendo que esse acontecimento pode refletir positivamente ou negativamente no projeto nos aspectos de custo, qualidade e cronograma.
As organizações entendem a identificação dos possíveis riscos e como resolvê-los, sob aspectos de incerteza no projeto visto que imprevistos acontecem mas pode existir um plano de como serão resolvidos. O risco é uma variável que deve ser levada em consideração, pois reflete diretamente aos custos e tempo do projeto. (PMBOK,2013)

# Identificação dos Riscos

A identificação dos riscos é um procedimento realizado para cada projeto, pois cada projeto tem um contexto com características e riscos próprios. Sendo que esse procedimento é refeito constantemente durante o projeto, visto que o contexto muda ao longo do tempo e novos riscos surgem ao logo do projeto. Sendo o principal benefício desse processo é a documentação dos riscos conhecidos e a capacidade de antecipar eventos. (PMBOK,2013)

## Categoria de riscos

Para realizar a categorização dos riscos foi utilizada a Estrutura Analítica de Riscos (EAR), desta maneira, conseguimos ter uma visão de todas as categorias de riscos vistas até o momento.

[![EAR](https://s22.postimg.org/8hsckkrrl/SME_Un_B.png)](https://postimg.org/image/yq3h9ybv1/)

## Detalhamento de categorias do risco
Nessa seção trataremos do detalhamento de cada categoria de risco.

### Riscos Técnicos

* Domínio Tecnológico: relacionados a tecnologia usada para a realização do projeto.
* Integrações / Interfaces: contempla integração de partes do sistema já desenvolvido ou uso de interfaces, dispositivos nos quais terão interação com o sistema.
* Infraestrutura: riscos relacionados a infraestrutura técnica do projeto como internet e energia elétrica.

### Riscos de Qualidade de Software
* Confiabilidade: abrange os dados disponibilizados pelo sistema, cálculos e unidades de medida.
* Usabilidade: considera os aspectos da interface final com o usuário, considerando facilidade de uso.
* Manutenibilidade: contempla riscos relacionados a facilidade de manutenção do software.

### Riscos Organizacionais
* Estrutura: refere-se ao local de desenvolvimento das atividades do projeto.

### Risco Externo
* Política: abrange aspectos políticos da Universidade de Brasília, visto que é um órgão público. 

#Riscos de Gerenciamento do Projeto
* Mudança de escopo: contempla riscos relacionados a erros na abstração do desenvolvimento do software.
* Prazo inadequado: riscos relacionados ao tempo, bem como erros de planejamento do tempo.
* Estouro de custo: custos acima do previsto ou muito abaixo do estimado.
* Inadequação dos RH: recursos humanos incapacitados de realizar tarefas específicas ou a perda de recursos humanos.
* Comunicação inadequada: riscos que abrangem aspectos de comunicação.
* Partes Interessadas: desinteresse das partes interessadas bem como o desentendimento entre elas.

## Detalhamento das porcentagens e impactos dos riscos
Foi atribuído as seguintes porcentagens para cada nível de probabilidade de um risco acontecer:

|Probabilidade|Porcentagem|Peso|
|-------------|-----------|----|
|Muito Baixo|0% - 5%|1|
|Baixo|6% - 10%|2|
|Médio|11% - 20%|3|
|Alto|21% - 40%|4|
|Muito alto|41% - 80%|5|

Foi atribuído os seguintes aspectos para cada nível de impacto caso um risco aconteça:

|Impacto|Descrição|Peso|
|-------|------------------------------------------------|----|
|Muito Baixo|Irá gerar incomodo aos integrantes.|1|
|Baixo|Irá impactar pouco no projeto.|2|
|Médio|Irá prejudicar o projeto de maneira média.|3|
|Alto|Irá impactar fortemente o projeto.|4|
|Muito alto|Irá aumentar custo, tempo e prejudicará a qualidade.|5|

## Matriz de probabilidade e impacto

| I*P | 1 | 2 | 3 | 4 | 5 |
|-----|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 4 | 5 |
| 2 | 2 | 4 | 6 | 8 | 10 | 
| 3 | 3 | 6 | 9 | 12 | 15 |
| 4 | 4 | 8 | 12 | 16 | 20 | 
| 5 | 5 | 10 | 15 | 20 | 25 |
Legenda: I - Impacto, P - Probabilidade


|I*P|Estratégia|
|---|----------|
|1-8|Aceitação|
|9-16|Mitigação|
|17-25|Prevenção e mitigação|

## Registro dos riscos
Foi realizado um brainstorm com a equipe de gestores para a definição dos riscos do projeto, bem como seus impactos.

| Categoria | Risco | Efeito | Probabilidade | Impacto | Ação | Estratégia | Responsável |
|-----------|-------|--------|---------------|---------|------|------------|-------------|
| Técnico | A maioria dos integrantes não tem conhecimentos em python. | Desenvolvimento lento e não produtivo, com baixa qualidade. | Média | Alto | Mitigar | Estudos, tutoriais e aula feitas para e equipe para diminuição desse risco. | Tiago Assunção |
| Técnico | Dificuldades na integração dos módulos já desenvolvidos. | O sistema não funcionará corretamente e não estará de acordo com as expectativas do cliente. | Média | Alto | Mitigar |  Comunicação contínua com os clientes do projeto. | Thiago Kairala |
| Técnico | Falta de internet na hora da reunião e no desenvolvimento dentro da universidade. | Paralisação total ou parcial das atividades desenvolvidas no projeto. | Muito Alta | Médio | Prevenir e Mitigar | Prevenção fazendo o download de tudo que for usar em casa antes de ir trabalhar. | Todos |
| Qualidade de Software | Erro no entendimento dos cálculos ou nas unidades de medida. | O software não apresentará dados condizentes com a realidade. | Baixa | Médio | Aceitação | - | Laércio |
| Qualidade de Software | Falta de facilidade na interface com usuário final. | Usuário final com dificuldades de utilizar o software. | Alta | Médio |  Mitigar | Melhorar a interface sempre que for identificado um meio de melhora-la | Vinícius |
| Qualidade de Software | Demora para o processamento dos dados e geração dos relatórios. | Usuário espera impacientemente os resultados. | Alto | Médio | Mitigação | Análise de qualidade do software, sempre testando o tempo das requisições procurando sempre melhorá-las. | Luis |
| Qualidade de Software | Codificação que não seguiu a folha de estilo. | Manutenção dificultosa, não será manutenível. | Média | Média | Mitigar | Refatoração sempre que o código não seguir a folha de estilo | Thiago Kairala |
| Organizacionais | Perda do local onde desenvolvemos o projeto | Desenvolvedores podem ficar sem a reunião semanal. | Média | Muito Alta | Prevenir e mitigar | Procurar outro local, sempre tendo um plano B para casos de emergências. | Laércio |
| Exterior | A Universidade de Brasília entrar em greve. | Disciplinas não serão mais lecionadas em consequência o projeto irá perder o ritimo. | Baixa | Muito Alta |  Mitigar | Motivar a equipe a recuperar o ritmo. | Vinicíus |
| Gerenciamento do Projeto | Ocorrer um erro no entendimento do problema a ser solucionado. | O produto não será o que o cliente deseja. | Alta | Muito Alta |  Prevenir e mitigar | Comunicação contínua com o cliente | Luís |
| Gerenciamento do Projeto | Se o cliente determinar um escopo maior do que podemos desenvolver podemos estourar o prazo. | O produto não será entregue no tempo planejado. | Médio | Alta |  Mitigar | Negociação e comunicação contínuas com o cliente. | Thiago Kairala |
| Gerenciamento do Projeto | Se o cliente determinar um escopo maior do que podemos desenvolver podemos estourar o custo. | O produto não terá um custo como o do planejado. | Médio | Muito Alta | Prevenir e Mitigar | Negociação e comunicação contínuas com o cliente e com a equipe. Procurando sempre manter as horas planejadas. | Thiago Kairala |
| Gerenciamento do Projeto | Se os integrantes da equipe não tiverem conhecimento suficiente para realizar as tarefas planejadas | O desenvolvimento será improdutivo e sem qualidade. | Médio | Muito alto |  Mitigar | Identificação e treinamento dos integrantes não capacitados. | Vinicius |
| Gerenciamento do Projeto | Se ocorrer o desentendimento ou o descompromisso com o projeto ou a equipe. | As tarefas poderão se acumular gerando um desconforto para o restante da equipe. | Médio | Alta |  Mitigar | Identificação tentativa de recompromisso e conciliação. | Laércio |
| Gerenciamento do Projeto | Se ocorrer falta de repasse de informações. | Poderá ocorrer replicação de trabalho e esforço desnecessário. | Médio | Alto | Mitigar | Identificação e conversa para tentar resolver. | Vinicius |
| Gerenciamento do Projeto | Desanimo ou depressão das partes interessadas no projeto. | Perda de produtividade, produção de artefatos de baixa qualidade. | Médio | Muito Alto | Mitigar e prevenir | Identificação e conversa para tentar resolver. Reuniões descontraídas para não desanimar a equipe. | Laércio |

## Controle dos riscos
O processo de controle e monitoramento dos riscos serão feitos nas reuniões semanais e serão registrados apenas quando tiverem ações relativas prevenção, mitigação do risco, identificação, aumento de chance do risco, bem como a  transcrição dos riscos que realmente ocorrem e o que foi feito para minimizar ou neutralizar o seu impacto na equipe. Os registros de controle estão presentes no documento de [Registro de Ocorrência dos Riscos](https://github.com/fga-gpp-mds/2016.2-SME_UnB/wiki/Registros-de-ocorr%C3%AAncias-dos-riscos).

