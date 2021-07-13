<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Resource Management Plan.</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler e alterar o plano de gestão de recursos.</td></tr>
<tr><th>Atores: </th><td>Admin, Staff, Professor, Project Manager</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização do registro em “Resource Management Plan”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário clica em {Resource Management Plan}.<br>
2. O sistema apresenta a tela de cadastro pertencente a “Resource Management Plan” conforme a regra de negócio (RN1).
<br>
3. O usuário preenche os campos solicitados pelo sistema conforme a regra de negócio (RN2).<br>
4. O usuário clica no botão {Save} para persistir os dados.<br>
5. O sistema exibe mensagem conforme [MSG01].<br>
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>No passo 2 do fluxo principal, caso já exista um cadastro de dados na tela  “Resource Management Plan”, o sistema deve apresentar a tela com os campos preenchidos para edição.
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>Caso o usuário aperte o botão {Save}, tanto para criar um registro de dados quanto para atualizá-lo, se o sistema não validar a (RN3), o sistema deve apresentar mensagem de erro conforme [MSG02].
</td></tr>
<tr><th>Regras de Negócio: </th><td> RN1, RN2, RN3
</td></tr>



</table>