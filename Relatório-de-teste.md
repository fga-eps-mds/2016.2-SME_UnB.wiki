
* Interpretação do Status:
  * OK: resultados obtidos foram equivalentes aos resultados esperados.
  * NÃO OK: resultados obtidos foram diferentes dos resultados esperados.

##UC01 Manter usuário

| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC01     |  Clicar em “Cadastrar” e preencher os campos com : Nome: nometeste, Sobrenome: sobrenometeste, Email: registro@gmail.com, Senha:  cadastro123 e marcar a permissao como: Usuário Comum.       | O sistema valida os dados, redireciona para a página do perfil e informa a mensagem “cadastro foi realizado com sucesso”.       | O sistema cadastra com êxito, redireciona para página de cadastro e informa a mensagem “cadastro foi realizado com sucesso”. | NÃO OK |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC02    |  Clicar em “Cadastrar” com todos os campos nulos.       | O sistema valida os campos, recarrega a página de cadastro e informa os campos que são obrigatórios   | O sistema recarrega com êxito a página de cadastro e informa os campos que são obrigatórios.   | OK  |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC03   |  Clicar em “Editar usuário” ou “Excluir usuário”        | O sistema redireciona o usuário para uma página com uma lista de 9 usuários cadastrados  por página .     | O sistema recarrega com êxito a página de cadastro e informa os campos que são obrigatórios.  | OK  |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC04    |  Clicar em “Editar usuário”  e selecionar na lista o usuário que será editado. O usuário preenche os campos com respectivamente : Nome: editarnome, Sobrenome: editarsobrenome, Email: editarregistro@gmail.com, Senha:  editar123456.      | O sistema valida os dados, atualiza a página de edição e informa com uma mensagem “usuário foi editado com sucesso”.    | O sistema edita com êxito, atualiza a pagina e informa a mensagem “usuário foi editado com sucesso”.  | OK  |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| -------------- | ---------------- | --------------------- | ------------------- | ------ |
|   TC05     | Clicar em “Deletar Usuário”  e selecionar na lista o usuário que será editado. | O sistema atualiza a página de listagem e informa com uma mensagem “usuário foi excluído com sucesso”. | O sistema exclui com êxito, atualiza a página, informa a mensagem “usuário foi excluído com sucesso”. | OK  |

<br><br/>
##UC02 Login


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC06    |  Acessar a página de login. Preencher os campos email com “ login@teste.com”. Preencher a senha com “teste123456”. Clicar em “Sign In”     | A aplicação redireciona para a página do perfil(dashboard). | A aplicação redirecionou com êxito para a página do perfil(dashboard).   | OK  |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC07   |  Acessar a página de login. Preencher os campos email com “ login@teste.com”. Preencher a senha com “teste123456”. Clicar em “Sign In”      | A aplicação redireciona para a página do perfil(dashboard).   | A aplicação redirecionou com êxito para a página do perfil(dashboard).   | OK |

<br><br/>
##UC03 Gerenciar permissões de acesso

| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC08.1    |  Acessar a página de transdutores sem fazer Login   | Usuário não possui Permissão  | Usuário Não possui Permissão e é redirecionado a pagina de login.  |  OK  |
| TC08.2 | Fazer Login, email: login@teste.com senha:“teste123456”. Clicar em “Sign In” Acessar a página transdutores   | Acesso normal à página transdutores  | Acesso normal à página transdutores |  OK  |
| TC08.3 | Fazer Login, email: login@teste.com senha:“teste123456”. Clicar em “Sign In” Acessar a página relatórios  | Acesso normal à página relatórios | Acesso normal à página relatórios |  OK  |


<br><br/>
##UC04 Gerar relatórios

| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC09     |  Acessar a página de geração de relatórios sem fazer Login     | Usuário não possui Permissão e é redirecionado pra página de login   | Usuário consegue acesso aos relatorios caso procure pela pagina com “/reports” | NÃO OK |

| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC10     |  Fazer Login, email: login@teste.com senha:“teste123456”. Clicar em “ relatório”, Acessar a página de relatórios | Acesso normal à página dos relatórios  | Acesso normal à página transdutores |OK  |

| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC11     |  Fazer Login, email: login@teste.com senha:“teste123456”. Clicar em “Gerar PDF”, Acessar a página relatórios | Usuário administrador pode utilizar a função normalmente. | Acesso normal à função gerar pdf.  | OK |


