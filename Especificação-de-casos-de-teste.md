
-----------------------------------
### UC01 Manter Usuário
-----------------------------------
* **TC01 - Cadastrar Usuário**
  * Descrição: Este caso de teste tem como objetivo cadastrar um usuário válido na               aplicação.
  * Pré-condições: Administrador já cadastrado, e informações válidas(nome/sobrenome nao nulo, senha maior que 6 caracteres, e-mail válido).
  * Pós-condições: Usuário ter acesso ao ambiente de acordo com suas permissões.
  * Dados necessários: Nome, Sobrenome, Email, senha, permissões.

* **TC02 - Cadastrar Usuário com os campos em branco.**
  * Descrição: Este caso de teste tem como objetivo cadastrar um usuário sem preencher os campos de cadastro.
  * Pré-condições: Administrador já cadastrado.
  * Pós-condições: Usuário ter acesso ao ambiente de acordo com suas permissões.
  * Dados necessários: -

* **TC03 - Listar Usuários.**
  * Descrição: Este caso tem como objetivo visualizar todos os usuários cadastrados   do sistema
  * Pré-condições: Usuário cadastrado. 
  * Pós-condições: Administrador tem acesso a lista de usuários do sistema.
  * Dados necessários:    -

* **TC04 - Editar Usuários.**
  * Descrição: Tem como objetivo editar qualquer dado de um usuário.
  * Pré-condições: Administrador já cadastrado e atributos válidos para edição.
  * Pós-condições: Dados do usuário alterados.
  * Dados necessários:    E-mail, senha, nome, sobrenome, permissões.

* **TC05 - Deletar Usuários.**
  * Descrição: Tem como objetivo excluir o usuário do sistema.
  * Pré-condições: Usuário cadastrado no banco de dados.
  * Pós-condições: Usuário não terá mais acesso a aplicação.
  * Dados necessários:    nome de usuário(email).

-----------------------------------
### UC02 Login
-----------------------------------
* **TC06 - Efetuar Login válido.**
  * Descrição: Tem como objetivo validar a autenticação de um usuário no sistema.
  * Pré-condições: Preenchimento dos dados de login.
  * Pós-condições: Autenticação do usuário.
  * Dados necessários: Email, senha;

* **TC07 - Efetuar Login em branco.**
  * Descrição: Tem como objetivo invalidar a autenticação de um usuário no sistema.
  * Pré-condições: Dados de login em branco.
  * Pós-condições: Invalidação de autenticação.
  * Dados necessários: Email, senha.

-----------------------------------
### UC03 Gerenciar Permissões de acesso
-----------------------------------
* **TC08 - Gerenciar permissões de acesso.**
  * INCLUSÃO: Assumindo que as funcionalidades de manter usuário foram usadas,  pode ser considerada que essa funcionalidade foi testada.
  * Descrição: Este caso tem como objetivo permitir os usuários a terem acesso a recursos do sistema definidos por um administrador.
  * Pré-condições: Usuário cadastrado e editado por um administrador.
  * Pós-condições: Usuário terá permissão a recursos definidos.
  * Dados necessários: E-mail, senha, nome, sobrenome, permissões.

-----------------------------------
### UC04 Gerar Relatório
-----------------------------------
* **TC08 - Gerar relatórios.**
  * Descrição : Esse caso tem como objetivo visualizar os dados(pdf, gráficos) para o usuário.
  * Pré-condições : Usuário autenticado e com permissão para o mesmo.
  * Pós-condições : Usuário visualiza dados gerados pelo sistema.
  * Dados necessários :  Permissões.
