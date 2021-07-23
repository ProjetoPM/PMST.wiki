
<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Add Member</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o usuário adicione um membro no projeto correspondente, ou seja, um novo usuário terá acesso ao projeto.</td></tr>
<tr><th>Atores: </th><td>Admin, Project Manager</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve estar na tela “Projects”.<br>
- O usuário deve estar cadastrado em um projeto. <br>
</td></tr>
<tr><th>Pós-condições: </th><td>- O sistema dá a permissão de acesso escolhida para o usuário solicitado, com base no projeto selecionado.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário seleciona um projeto clicando no botão {Add Member}.<br>
2. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
3. O usuário clica no botão {Add Member} para persistir os dados.<br>
4. O sistema exibe mensagem conforme [[[MSG07]|https://github.com/ProjetoPM/PMST/wiki/Mensagens]]. <br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td> Caso o usuário aperte o botão {Add Member}, se o sistema não validar a [[(RN3)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]], o sistema deve apresentar mensagem de erro conforme [[[MSG02]|https://github.com/ProjetoPM/PMST/wiki/Mensagens]].
</td></tr>
<tr><th>Fluxo Exceção 2: </th><td> Caso o usuário tente se adicionar no projeto, o sistema exibe mensagem conforme [[[MSG09]|https://github.com/ProjetoPM/PMST/wiki/Mensagens]].
</td></tr>
<tr><th>Fluxo Exceção 3: </th><td> Caso o usuário tente adicionar um usuário que não esteja cadastrado no sistema, o sistema exibe mensagem conforme [[[MSG10]|https://github.com/ProjetoPM/PMST/wiki/Mensagens]].
</td></tr>
<tr><th>Regras de Negócio: </th><td> [[RN1|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]], [[RN3|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]
</td></tr>



</table>