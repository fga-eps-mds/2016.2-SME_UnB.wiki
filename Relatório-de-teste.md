#Relatório de teste

##UC01 Manter usuário


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   ..edit..     |  ..edit..         | ..edit..       | .....   | .....   |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   ..edit..     |  ..edit..         | ..edit..       | .....   | .....   |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   ..edit..     |  ..edit..         | ..edit..       | .....   | .....   |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   ..edit..     |  ..edit..         | ..edit..       | .....   | .....   |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   ..edit..     |  ..edit..         | ..edit..       | .....   | .....   |


##UC02 Login


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC06   | Acessar a página de login. Preencher os campos email com “ login@teste.com”. Preencher a senha com “teste123456”. Clicar em “Sign In”     | A aplicação redireciona para a página do perfil(dashboard).   |A aplicação redirecionou com êxito para a página do perfil(dashboard).   | OK   |


| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC07    | Acessar a página de login. e clicar em “Sign In” sem preencher os campos.  | A aplicação informa uma mensagem de que o campo tem que ser preenchido.  | A aplicação mostra com sucesso a mensagem de que o campo deve ser preenchido.  | OK   |

##UC03 Gerenciar permissões de acesso

| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|  TC08.1   | Acessar a página de transdutores sem fazer Login      |Usuário não possui Permissão  |Usuário Não possui Permissão e é redirecionado a pagina de login.  | OK  |
|  TC08.2  | Fazer Login, email: login@teste.com senha:“teste123456”. Clicar em “Sign In”. Acessar a página transdutores  |  Acesso normal à página transdutores    | Acesso normal à página transdutores   | OK   |
|  TC08.3   |  Fazer Login, email: login@teste.com senha:“teste123456”. Clicar em “Sign In”. Acessar a página relatórios | Acesso normal à página relatórios    | Acesso normal à página relatórios  | OK  |

##UC04 Gerar relatórios

| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC09     | Acessar a página de geração de relatórios sem fazer Login       |Usuário não possui Permissão e é redirecionado pra página de login      | Usuário consegue acesso aos relatorios caso procure pela pagina com “/reports”   | NÃO OK   |

| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|  TC10     | Fazer Login, email: login@teste.com senha:“teste123456”. Clicar em “ relatório”. Acessar a página de relatórios  |Acesso normal à página dos relatórios      | Acesso normal à página transdutores  | OK  |

| Relatório      | Entrada          | Resultados esperados  | Resultados obtidos  | Status |
| ------------- | ------------- | ---------- | ------- | ------- |
|   TC11    | Fazer Login, email: login@teste.com senha:“teste123456”. Clicar em “Gerar PDF” Acessar a página relatórios |Usuário administrador pode utilizar a função normalmente. | Acesso normal à função gerar pdf.  | OK   |


