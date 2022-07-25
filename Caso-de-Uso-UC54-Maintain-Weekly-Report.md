<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Weekly Report</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler e alterar uma submissão semanal.</td></tr>
<tr><th>Atores: </th><td>Gerente de Projeto</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições:
- Estar em uma área de trabalho <br>
</th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- o usuário deve estar em um workspace. <br>
- O workspace deve possuir pelo menos uma "Weeky Evaluation" cadastrada.
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização do registro em “Weekly Report”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td>
1. O usuário clica em “Weely Evaluation”<br>
2. O sistema apresenta a tela “Weekly Evaluation”<br>
3. O usuário clica em "New Evaluation "<br>
4. O sistema apresenta os campos de preenchimento. <br>
5. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
6. O usuário clica no botão {Save} para persistir os dados conforme [[(RN5)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
7. O usuário é redirecionado para a listagem de submissões realizadas.
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>No passo 1 do fluxo principal, caso já exista cadastros de “Weekly Report” , o sistema listará as avaliações e suas informações.
</td></tr>
<tr><th>Fluxo Alternativo 2: </th><td>No passo 1 do fluxo principal, caso já exista cadastros de “Weekly Evaluation” , o sistema listará as avaliações e suas informações.<br>
2. O usuário clicará no lápis. <br>
3. O sistema apresenta a tela de edição da avaliação.
4. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
5. O usuário clica no botão {Save} para persistir os dados.<br>
6. O usuário é redirecionado para a listagem de avaliações cadastradas.
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No fluxo principal 4, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.
</td></tr>
<tr><th>Regras de Negócio: </th><td> RN1, RN e RN6
</td></tr>

</table>



