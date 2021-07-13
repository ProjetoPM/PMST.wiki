<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Project Closure Term</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler, alterar o termo de encerramento de um projeto.</td></tr>
<tr><th>Atores: </th><td>Membro da equipe, administrador do projeto</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização do registro em “Project Closure Term”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td>
1. O usuário clica em {Project Closure Term}.<br>
2. O sistema apresenta a tela de cadastro pertencente ao "Project Closure Term” .<br>
3. O usuário preenche os campos solicitados pelo sistema conforme a regra de negócio (RN2).<br>
4. O usuário clica no botão {Save} para persistir os dados.<br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>Caso o usuário aperte o botão {Save}, tanto para criar um registro de dados quanto para atualizá-lo, se o sistema não validar a (RN3), o sistema deve apresentar mensagem de erro conforme [MSG02].
</td></tr>
<tr><th>Regras de Negócio: </th><td>RN2, RN3
</td></tr>



</table>