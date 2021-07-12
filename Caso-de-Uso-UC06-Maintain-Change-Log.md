<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Change Log</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler, alterar e remover registros no log de mudanças de um projeto.</td></tr>
<tr><th>Atores: </th><td>Admin, Staff, Professor, Project Manager</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
- O usuário deve estar na tela “dashboard”.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização/remoção de um registro do log de mudanças de um projeto, no banco de dados.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário clica em {Change Log}.<br>
2. O sistema apresenta uma tabela com registros e o botão {New Register Change}.<br>
3. O usuário clica no botão {New Register Change}.<br>
4. O usuário clica no botão {Save} para persistir os dados. <br>
5. O sistema exibe mensagem conforme [MSG01]. <br>
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>No passo 2 do fluxo principal, caso já exista um cadastro de dados na tela  “Project Charter” , o sistema deve apresentar a tela com os campos preenchidos para edição.
</td></tr>
<tr><th>Fluxo Alternativo 2: </th><td>O sistema permite gerar um documento do registro gravado na tela “Project Charter” ao clicar no botão {To PDF}.
</td></tr>
<tr><th>Fluxo Alternativo 3: </th><td>O sistema permite visualizar uma lista de Stakeholders do projeto ao clicar no botão {View Stakeholder List}
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>Caso o usuário aperte o botão {Save}, tanto para criar um registro de dados quanto para atualizá-lo, se o sistema não validar a (RN3), o sistema deve apresentar mensagem de erro conforme [MSG02].
</td></tr>
<tr><th>Regras de Negócio: </th><td> RN1, RN2, RN3
</td></tr>



</table>