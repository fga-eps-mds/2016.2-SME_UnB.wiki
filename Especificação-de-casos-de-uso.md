***
# Especificação de casos de uso
#EUC 01 - Cadastrar Usuário
***
##Descrição: 
Cadastro de um novo usuário para utilização do sistema. Funcionalidades liberadas e tipo de usuário cadastrado não são definidas nesta especificação de caso de uso.
###Atores:
Administrador

* * *

##Fluxos:
###Principal
1. O administrador insere dados no campo do formulário. [RN 01]
2. O sistema valida os dados inseridos. [FA1] [RN02]
3. O sistema salva os dados.
4. O usuário poderá ver o próprio perfil.
5. O caso de uso se encerra 

###Alternativo

1. FA1 - No passo 2 do fluxo principal, o sistema invalida um dos dados inseridos no formulário.
2. O sistema exibe mensagem de erro para o  administrador
3. Administrador corrige os dados.
4. O administrador reenvia os dados.
5. Retorna  para 2 do fluxo principal.

---

###Precondições:
Existir um administrador no sistema.
###Pós-condições:
Novo funcionário/administrador cadastrado, podendo este ser funcionário ou administrador.
Dados cadastrais referente ao novo usuário devem estar disponíveis no banco de dados.

---
##Regras de negócio
* RN01: O campo de texto para a entrada do nome, assim como o campo do e-mail não podem estar em branco.
* RN02: O campo de texto para senha deve ser maior que 6 caracteres e menor que 15 caracteres. Podendo estes variar entre os caracteres contidos na tabela ASC2.

----------------------------------------

#EUC 02 - Efetuar login
###Descrição: 
Acesso dos usuários ao ambiente do SME.
###Atores:
Administrador/Funcionário

----------------------------------------
##Fluxos:
###Principal
1. O usuário insere o email de acesso.
2. O usuário insere a senha de acesso.
3. O sistema valida se os dados informados estao cadastrado[FA1].

###Alternativo
FA1. No passo 2 do fluxo principal o sistema invalida os dados de acesso inseridos.
* 1. O usuário deixou um campo de dados em branco.
* 2. O usuário não possui cadastro.
* 3. O usuário preencheu um campo com dados inválidos.

##Regras de negócio: 
-

##Precondições:
Um cadastro prévio realizado por outro administrador

##Pós-condições:
Login efetuado com sucesso e acesso a dashboard
O usuário ganha permissões do sistema



------------------------------------------

#EUC 03 - Gerenciar permissões de acesso
----------------------------------------
###Descrição: 
O administrador do sistema irá gerenciar, validando ou impedindo as ações que um usuário pode executar no ambiente online SME e definir os tipos de dados que poderão ser visualizados pelo mesmo.
###Atores:
Administrador

------------------------------------------
##Fluxos:
###Principal
1. O administrador visualiza uma lista de usuários cadastrados.[FA1]
2. O administrador seleciona um usuário cadastrado.
3. O sistema mostra os dados do usuário pesquisado.
4. O administrador faz uma alteração no nível de permissão de um usuário [FA2]
5. O caso de uso se encerra. 

###Alternativo

* FA1 - O sistema apresenta uma mensagem dizendo que não possui usuários cadastrados e o caso de uso se encerra.
* FA2 - No passo 4 do fluxo principal o sistema apresenta uma mensagem dizendo que os dados do usuário não possuem os requisitos necessários para ganhar um nível de permissão e volta para o caso de uso 3 do fluxo principal.

##Regras de negócio: 
-

##Precondições:

O sistema possuir usuários cadastrados

##Pós-condições:

Usuário ganha ou perde permissões para acessar novos tipos de dados no sistema 

------------------------------------

#EUC 04 - Gerar relatórios

------------------------------------



