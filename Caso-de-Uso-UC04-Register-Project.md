<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Register Project</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator cadastre um novo projeto no sistema.</td></tr>
<tr><th>Atores: </th><td>Admin, Staff, Professor, Project Manager</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td>RNF/CON-01, RNF/SEG-01, RNF/USA-01</tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usário deve estar em um “workspace”.<br>
- O usuário deve estar na tela “Projects”.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação de um projeto no banco de dados.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário clica no botão {Create New Project} .<br>
2. O sistema direciona o usuário para a tela “New  Project”.<br>
3. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
4. O usuário clica no botão {Save} para persistir os dados. <br>
5. O sistema exibe mensagem conforme [[[MSG11]|https://github.com/ProjetoPM/PMST/wiki/Mensagens]]. <br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>Caso o usuário aperte o botão {Save} e o sistema não valide a [[(RN3)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]], o sistema deve apresentar mensagem de erro conforme [[[MSG02]|https://github.com/ProjetoPM/PMST/wiki/Mensagens]].
</td></tr>
<tr><th>Regras de Negócio: </th><td> [[RN1|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]], [[RN3|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]
</td></tr>



</table>