<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Project Performance and Monitoring Report.</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler, alterar e remover relatórios de desempenho e monitoramento de um projeto.</td></tr>
<tr><th>Atores: </th><td>Membro da equipe, administrador do projeto</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização/remoção de registros em “Project Performance and Monitoring Report”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td>
1. O usuário clica em “Project Performance and Monitoring Report”.<br>
2. O sistema apresenta uma tabela com registros de “Work Performance Report” e o botão {New Project Performance and Monitoring Report}.<br>
3. O usuário clica no botão {New Project Performance and Monitoring Report}.<br>
4. O sistema apresenta a tela de cadastro pertencente a “Project Performance and Monitoring Report”.<br>
5. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio (RN1).<br>
6. O usuário clica no botão {Save} para persistir os dados.<br> 
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>No passo 3 do fluxo principal, caso já exista um registro de “Project Performance and Monitoring Report” cadastrado, o sistema deve possibilitar que as seguintes ações aconteça, sobre a tabela com registros:<br>
- O usuário clica no botão com o símbolo de um lápis pertencente a uma linha de registro,  e o sistema então, direciona-o a uma página com os campos preenchidos para edição.<br>
- O usuário clica no botão com o símbolo de uma lixeira pertencente a uma linha de registro,  e o sistema então, remove o registro selecionado do projeto.<br>
</td></tr>
<tr><th>Fluxo Alternativo 2: </th><td>O sistema deve permitir upload de imagens que vão pertencer a “Project Performance and Monitoring Report” . Para tal ação, o usuário deve acessar a funcionalidade {Attachment Upload (Images)} no final da página, e assim, preencher o campo correspondente, selecionar um arquivo de imagem, e clicar no botão {Submit} para salvar o arquivo.<br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No passo 6 do fluxo principal, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.
</td></tr>
<tr><th>Regras de Negócio: </th><td> RN1:
</td></tr>



</table>