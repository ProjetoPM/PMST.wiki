<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Create Resource Breakdown Structure</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler e alterar a estrutura analítica dos recursos.</td></tr>
<tr><th>Atores: </th><td>Staff, Professor, Project Manager</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização do registro em “Resource Breakdown Structure”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário clica em “ResourceBreakdown Structure”.<br>
2. O sistema apresenta a tela de cadastro pertencente a “ResourceBreakdown Structure”.<br>
4. O usuário clica no botão {Upload} e faz upload de arquivos.<br>
5. O sistema exibe mensagem conforme [[[MSG01]|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No fluxo principal 4, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.
</td></tr>
<tr><th>Fluxo Exceção 2: </th><td>No fluxo principal 4, caso o arquivo seja incompatível, o sistema deve exibir uma mensagem de erro.
</td></tr>

<tr><th>Regras de Negócio: </th><td> [[RN1|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]:
</td></tr>

</table>