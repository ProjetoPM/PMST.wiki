<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Maintain Requirements Management Plan</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler e alterar o plano de gerenciamento de requisitos de um projeto.</td></tr>
<tr><th>Atores: </th><td>Membro da equipe, administrador do projeto</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização do registro em “Requirements Management Plan”.</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td> 1. O usuário clica em “Requirements Management Plan”.<br>
2. O sistema apresenta a tela de cadastro pertencente a “Requirements Management Plan”.<br>
3. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
4. O usuário clica no botão {Save} para persistir os dados.<br>
</td></tr>
<tr><th>Fluxo Alternativo 1: </th><td>O sistema deve permitir upload de imagens que vão pertencer a “Requirements Management Plan” . Para tal ação, o usuário deve acessar a funcionalidade {Attachment Upload (Images)} no final da página, e assim, preencher o campo correspondente, selecionar um arquivo de imagem, e clicar no botão {Submit} para salvar o arquivo.
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No fluxo principal 4, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.
</td></tr>
<tr><th>Regras de Negócio: </th><td> [[RN1|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]]:
</td></tr>



</table>