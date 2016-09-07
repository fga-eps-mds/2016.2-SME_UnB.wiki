***
# Especificação de casos de uso
##EUC 01 - Cadastrar Usuário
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
5. O caso de uso se encerra <br><br/>
###Alternativo
FA1 - No passo 2 do fluxo principal, o sistema invalida um dos dados inseridos no formulário.
1. O sistema exibe mensagem de erro para o  administrador
2. Administrador corrige os dados.
3. O administrador reenvia os dados.
4. Retorna  para 2 do fluxo principal.

---

###Precondições:
Existir um administrador no sistema.
###Pós-condições:
Novo funcionário/administrador cadastrado, podendo este ser funcionário ou administrador.
Dados cadastrais referente ao novo usuário devem estar disponíveis no banco de dados.

---
##Regras de negócio
RN01: O campo de texto para a entrada do nome, assim como o campo do e-mail não podem estar em branco.
RN02: O campo de texto para senha deve ser maior que 6 caracteres e menor que 15 caracteres. Podendo estes variar entre os caracteres contidos na tabela ASC2.
***