<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Change Log</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler, alterar e remover registros no log de mudanças de um projeto.</td></tr>
<tr><th>Atores: </th><td>Admin, Staff, Professor, Project Manager</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
- O usuário deve estar na tela “dashboard”.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização/remoção de um registro do log de mudanças de um projeto, no banco de dados.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário clica em {Change Log}.<br>
2. O sistema apresenta uma tabela com registros e o botão {New Register Change}.<br>
3. O usuário clica no botão {New Register Change}.<br>
4. O sistema apresenta uma tela de cadastro para um registro do log de mudanças. <br>
5. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]. <br>
6. O usuário clica no botão {Save} para persistir os dados. <br>
7. O sistema exibe mensagem conforme [[[MSG01]|https://github.com/ProjetoPM/PMST/wiki/Mensagens]].<br>
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>No passo 3 do fluxo principal, caso já exista um registro de “Change Log” cadastrado, o sistema deve possibilitar que as seguintes ações aconteça, sobre a tabela com registros:<br>
- O usuário clica no botão com o símbolo de um lápis pertencente a uma linha de registro,  e o sistema então, direciona-o a uma página com os campos preenchidos para edição.<br>
- O usuário clica no botão com o símbolo de uma lixeira pertencente a uma linha de registro,  e o sistema então, remove o registro selecionado do projeto.<br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>- O usuário clica no botão com o símbolo de uma lixeira pertencente a uma linha de registro,  e o sistema então, remove o registro selecionado do projeto.
</td></tr>
<tr><th>Regras de Negócio: </th><td> [[RN1|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]:
</td></tr>



</table>