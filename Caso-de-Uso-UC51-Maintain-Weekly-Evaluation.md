<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Weekly Evaluation</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler e alterar uma avaliação semanal.</td></tr>
<tr><th>Atores: </th><td>Professor</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições:
- Estar em uma área de trabalho <br>
</th>
<td>
- O usuário deve estar autenticado no sistema.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização do registro em “Weekly Evaluation”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td>
1. O usuário clica em “Weely Evaluation”<br>
2. O sistema apresenta a tela de cadastro pertencente a “Weekly Evaluation”<br>
3. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
4. O usuário clica no botão {Save} para persistir os dados.<br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No fluxo principal 4, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>No passo 2 do fluxo principal, caso já exista um cadastro de dados na tela  “Project Charter” , o sistema deve apresentar a tela com os campos preenchidos para edição.
</td></tr>
<tr><th>Fluxo Alternativo 2: </th><td>O sistema permite gerar um documento do registro gravado na tela “Project Charter” ao clicar no botão {To PDF}.
</td></tr>
<tr><th>Fluxo Alternativo 3: </th><td>O sistema permite visualizar uma lista de Stakeholders do projeto ao clicar no botão {View Stakeholder List}
</td></tr>
<tr><th>Regras de Negócio: </th><td> RN1
</td></tr>

</table>



