<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Project Schedule Network Diagram.</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler e alterar registros do diagrama de redes do cronograma de um projeto.</td></tr>
<tr><th>Atores: </th><td>Membro da equipe, administrador do projeto</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
- O sistema deve ter registros de Activity cadastrados no projeto (RF-22.1).<br>
</td></tr>
<tr><th>Pós-condições: </th><td>A criação/atualização de registros em “Project Schedule Network Diagram”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário clica em “Project Schedule Network Diagram”.<br>
2. O sistema apresenta uma tabela com registros de “Project Schedule Network Diagram”:
<br>
3. O usuário clica no botão com o símbolo de um lápis, o sistema carregará uma página, com os campos preenchidos (edição) ou não(criação).<br>
4. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio (RN1).<br>
5. O usuário clica no botão {Save} para persistir os dados.<br>
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>O sistema deve permitir upload de imagens que vão pertencer a “Project Schedule Network Diagram” . Para tal ação, o usuário deve acessar a funcionalidade {Attachment Upload (Images)} no final da página, e assim, preencher o campo correspondente, selecionar um arquivo de imagem, e clicar no botão {Submit} para salvar o arquivo.<br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No passo 5 do fluxo principal, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.
</td></tr>
<tr><th>Regras de Negócio: </th><td> RN1:
</td></tr>



</table>