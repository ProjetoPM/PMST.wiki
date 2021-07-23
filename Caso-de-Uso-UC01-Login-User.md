<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Login User</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o usuário efetue login no sistema.</td></tr>
<tr><th>Atores: </th><td>Admin, Staff, Professor, Project Manager</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td>RNF/SEG-01, RNF/USA-01, RNF/USA-02</td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar registrado no sistema.<br>
- O usuário deve estar na tela “Member Login”.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A autenticação do usuário durante a sessão.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário preenche os campos solicitados pelo sistema conforme [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
2. O usuário clica no botão {Login} para ser autenticado no sistema.<br>
3. O sistema direciona o usuário para a tela “Projects”.<br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td> Caso o usuário aperte o botão {Login} e o sistema não valide a [[(RN3)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]], o sistema deve apresentar mensagem de erro conforme [[[MSG02]|https://github.com/ProjetoPM/PMST/wiki/Mensagens]].
</td></tr>
<tr><th>Fluxo Exceção 2: </th><td> Caso o usuário aperte o botão {Login} e o sistema não reconheça os dados para autenticação, o sistema deve apresentar mensagem de erro conforme [[[MSG05]|https://github.com/ProjetoPM/PMST/wiki/Mensagens]].
</td></tr>
<tr><th>Regras de Negócio: </th><td> [[RN1|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]], [[RN3|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]
</td></tr>



</table>