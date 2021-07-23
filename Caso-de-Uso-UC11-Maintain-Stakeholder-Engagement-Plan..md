<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Stakeholder Engagement Plan</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa ler e alterar os registros do plano de engajamento das partes interessadas de um projeto.</td></tr>
<tr><th>Atores: </th><td>Membro da equipe, administrador do projeto</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
- O sistema deve ter Stakeholders cadastrados no projeto(RF-09).<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização de registros em “Stakeholder Engagement Plan”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário clica em “Stakeholder Engagement Plan”.<br>
2. O sistema apresenta uma tabela com registros de “Stakeholder Engagement Plan”<br>
3. O usuário clica no botão com o símbolo de um lápis, o sistema carregará uma página, com os campos preenchidos (edição) ou não(criação).<br>
4. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
5. O usuário clica no botão {Save} para persistir os dados.
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No passo 5 do fluxo principal, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.

</td></tr>
<tr><th>Regras de Negócio: </th><td> [[RN1|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]:
</td></tr>



</table>