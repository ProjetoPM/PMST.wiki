<table border="1" cellpadding="2">

<tr><th>Nome: </th><td>Evaluation of Document Components</td></tr>
<tr><th>Descrição: </th><td>O sistema deve permitir que o ator possa cadastrar, ler e alterar uma avaliação de um componente pertencente a um documento de um projeto.</td></tr>
<tr><th>Atores: </th><td>Membro da equipe, professor</td></tr>
<tr><th>Prioridade: </th><td>Essencial</td></tr>
<tr><th>Requisitos Não Funcionais Associados: </th><td></td></tr>
<tr><th>Pré-condições: </th>
<td>
- O usuário deve estar autenticado no sistema.<br>
- O usuário deve ter acessado um projeto já criado.<br>
- Para ativar a funcionalidade, ou seja, avaliar o aluno e permitir que ele responda, é preciso que seja acessado um projeto com a função de professor.
- Só é possível fazer comentários sobre um campo de um documento quando este já esta preenchido.
</td></tr>
<tr><th>Pós-condições: </th><td>- A criação/atualização de uma avaliação de um documento.
-Sinalização de componentes avaliados em vermelho ou em verde caso essa avaliação seja checada por gerentes de projeto</td></tr>
<tr><th colspan="2" >Fluxo de Eventos</th></tr>
<tr><th>Fluxo Principal: </th><td>
1. O usuário clica no botão localizando no canto direito de um campo de um formulário.<br>
2. O sistema apresenta a tela de cadastro de uma avaliação<br>
3. O usuário preenche os campos solicitados pelo sistema conforme as regras de negócio [[(RN1)|https://github.com/ProjetoPM/PMST/wiki/Regras-de-Negócio]].<br>
4. O usuário clica no botão {Save} para persistir os dados.<br>
</td></tr>
<tr><th>Fluxo Exceção 1: </th><td>No fluxo principal 4, caso o sistema não valide os campos obrigatórios ou regras de negócio, o sistema deve apresentar mensagem de erro.
</td></tr>
<tr><th>Regras de Negócio: </th><td> RN1
</td></tr>
</td></tr>
<tr><th>Observações: </th><td> Esta funcionalidade esta mais estável nas telas que pertencem a iniciação e planejamento, ou seja, acesse o painel do sistema ou dashboard e confira os cards que estão abaixo de iniciação e planejamento. 
</td></tr>

</table>