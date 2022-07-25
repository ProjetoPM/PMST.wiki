<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Workspace</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler e alterar uma área de trabalho.</td></tr>
<tr><th>Atores: </th><td>Usuário</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização do registro em “Workspace”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td>
1. O usuário clica em “ New Workspace”<br>
2. O sistema apresenta a tela de cadastro pertencente a “Workspace”<br>
3. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
4. O usuário clica no botão {Save} para persistir os dados.<br>
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>
- No passo 1 do fluxo principal, caso já exista um cadastro de um workspace em que o usuário está inserido, o usuário clicará em um dos workspaces.<br>
2. O sistema abrirá o workspace e o usuário poderá visualizar suas informações.
</td></tr>
<tr><th>Fluxo Alternativo 2: </th><td>No passo 1 do fluxo principal, caso já exista um cadastro de um workspace em que o usuário está inserido, o usuário clicará em membros de um workspace.<br>
2. O sistema exibirá os membros de um workspace.
</td></tr>
<tr><th>Fluxo Alternativo 3: </th><td>No passo 1 do fluxo principal, caso já exista um cadastro de um workspace em que o usuário está inserido, o usuário clicará na lixeira. <br>
2. O sistema irá excluir o workspace conforme [[(RN4)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No fluxo principal 4, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.
</td></tr>
<tr><th>Regras de Negócio: </th><td> RN1, RN4
</td></tr>

</table>