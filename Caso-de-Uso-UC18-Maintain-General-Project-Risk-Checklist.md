<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain General Project Risk Checklist</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler e alterar a lista de verificação geral de riscos do projeto.</td></tr>
<tr><th>Atores: </th><td>Staff, Professor, Project Manager</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização do registro em “General Project Risk Checklist”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário clica em “General Project Risk Checklist”.<br>
2. O sistema apresenta a tela de cadastro pertencente a “General Project Risk Checklist”.<br>
3. O usuário preenche os campos apresentados pelo sistema.<br>
4. O usuário clica no botão {Save} para persistir os dados.<br>
5. O sistema exibe mensagem conforme [[[MSG01]|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>Na etapa 2 do fluxo principal, caso o usuário acesse esta tela pela primeira vez ou tenha apagado todos os registros anteriormente, o sistema apresenta registros padrões para que o usuário crie ou atualize os registros.
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No fluxo principal 4, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.
</td></tr>
<tr><th>Regras de Negócio: </th><td> [[RN1|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]:
</td></tr>



</table>