***
# Especificação de casos de uso
-----------------------------------
#EUC 01 - Manter Usuário
-----------------------------------
##Descrição: 
Este caso de uso tem como objetivo que um administrador cadastre, edite ou exclua um usuário.
###Atores:
Administrador

* * *

##Fluxos:
###Principal
1. O ator seleciona a opção de cadastrar um usuário.[FA01] [FA02]
2. A aplicação mostra o formulário de cadastro para o administrador.
3. O ator preenche os campos de cadastro.[RN01]
4. O ator seleciona a opção de criar usuário.[FA03] [FE01]
5. O ator é redirecionado para a página do seu perfil.
6. O caso de uso é encerrado.

###Alternativo

FA01 - No passo 1 do fluxo principal o administrador seleciona a opção de editar um usuário.

1. O ator seleciona a opção de editar usuário.[FA03]
2. A aplicação mostra uma lista de usuários editáveis.
3. O ator seleciona o usuário que deseja editar. 
4. O ator edita as informações.
5. O ator seleciona o botão de confirmação de edição. [FE02]
6. A aplicação salva as alterações de edição.
7. O sistema mostra uma mensagem de confirmação de edição.
8. O caso de uso se encerra.    

FA02 - No passo 1 do fluxo principal o ator seleciona a opção de excluir usuário.

1. O ator seleciona a opção excluir usuário.[FA03]
2. A aplicação mostra uma lista de usuários editáveis.
3. O ator seleciona o usuário.
4. O ator seleciona a opção excluir.
5. O caso de uso se encerra.

FA03 - Nesse passo o usuário pode cancelar o processo.
    
1. O ator não deseja realizar a ação e selecionou cancelar.
2. O sistema retorna para o perfil do ator.
3. O caso de uso se encerra..

---
###Exceção

FE01 - O ator insere algum dado inválido no cadastro.

1. O ator seleciona cadastrar.
2. O sistema notifica o campo que está inválido``
3. O ator corrige o(s) dado(s) inválido(s).
4. O sistema retorna para o passo 4 do fluxo principal.

FE02 - Ator erra algum dado na edição do usuário.
    
1. O ator seleciona editar usuário.
2. O sistema notifica o campo que está inválido.
3. O ator corrige o(s) dado(s) inválido(s).
4. Retorna para o passo 5 do FA01.

---
###Precondições:
Existir um administrador no sistema.
Administrador estar logado no sistema.
###Pós-condições:
Novo funcionário/administrador cadastrado, editado ou excluído. 

---
##Regras de negócio
* RN01: Validação dos campos.

| CAMPO           | FORMATO     | OBRIGATORIEDADE |
|-----------------|:-----------:|----------------:|
| nome            | -           | sim             |
| sobrenome       | -           | sim             |
| email           | -           | sim             |
| senha           | -           | sim             |
| tipo de usuário | radiobutton | sim             |
| permissões      | checkbox    | sim             |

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
###Descrição: 
Gerar relatórios de dados sobre o consumo de energia em pdf a respeito de voltagem, corrente  e diversos tipos de potência.
###Atores:
Administrador, funcionário.

-----------------------------------
##Fluxos:
###Principal
1. O administrador/funcionário faz requisição de relatório.[RN01]
2. O sistema busca no banco de dados. [FA1]
3. O sistema procura os dados e envia uma amostra gráfica para o usuário.
4. Ponto de inclusão do Caso de uso retorna os resultados.
5. Quem solicitou verá os relatórios.
6. Quem solicitou pode gerar o documento em pdf.
7. O caso de uso se encerra.


###Alternativo
* FA1 - No passo 2 do fluxo principal, o acesso aos dados podem falhar devido a um problema no banco (quebra de dados).

1. O sistema envia uma mensagem de erro para o Administrador do sistema, que por vez pode tentar corrigir o erro, ou então buscar o técnico do Banco
2. Usuário reenviar o pedido de geração de relatório.
3. Retorna do ponto 2 do fluxo principal.

##Regras de negócio: 
* RN01:
Requisição não pode ser nula.

##Precondições:

- Um administrador/funcionário estar logado no sistema.
- Se funcionário, possuir permissão de acesso aos dados solicitados.

##Pós-condições:
O documento é gerado.

--------------------------------




