**Regras de Negócio:**

| RN1 | A conta do cliente só será criada após a validação de seu e-mail. |
| --- | --- |
| RN2 | O link de validação do e-mail somente ficará valido pelo período de 24 horas. |
| RN3 | A conta do fotógrafo só será criada após a validação de seu e-mail e após a aprovação pela plataforma. |
| RN4 | A conta só poderá ser criada após o preenchimento correto de todas as informações requisitadas. |
| RN5 | A conta só poderá ser criada após o usuário aceitar os termos de uso. |
| RN6 | O orçamento só poderá ser solicitado caso a conta do cliente já esteja criada. |
| RN7 | O orçamento só poderá ser realizado e avaliado por um fotógrafo que possua conta ativa no sistema. |
| RN8 | O orçamento calculado só será válido por um período de até 15 dias úteis após ser entregue ao cliente. |

<br><br><br>

**Caso de Uso Criar Conta – Visão Cliente**

| Ator: | Cliente (Principal) |
| --- | --- |
| Sumário: | Permitir o cliente criar uma conta na plataforma. |
| Regras de Negócio | RN1, RN2, RN4, RN5 |
| Pré - Condições: |  Formulário de Afiliação exibido. |
| Pós – Condições: |  Informação do cliente armazenada e status do cadastro definido como completo. |
| Pontos de Inclusão: |  Não há |
| Pontos de Extensão: |  Não há |


<br><br><br>
**Fluxo Principal:**



| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Cliente informa seu e-mail e solicita afiliação | 2. Sistema busca por e-mail por cadastro anterior<br>3. Sistema exibe formulário de cadastro (nome, data de nascimento, senha, confirmar senha) |
| 4. Cliente preenche formulário e submete | 5. Sistema valida e armazena os dados<br>6. Sistema exibe termos e condições de uso |
|
1. Cliente aceita os termos
 |
1. Sistema armazena o aceite e muda status do cadastro para &quot;aguardando validação&quot;
2. Sistema envia um e-mail de validação para o e-mail cadastrado
3. Sistema informa cliente para validar seu cadastro em seu e-mail
 |
|
1. Cliente acessa seu e-mail e o valida, clicando no link de validação enviado
 |
1. Sistema atualiza status do cadastro para &quot;completo&quot;
 |

<br><br><br>

**Fluxos Alternativos:**

| Fluxo Alternativo – Passo 2 – E-mail encontrado |
| --- |
| Ações do Ator | Ações do Sistema |
|   |
1.  Sistema informa que o e-mail já está cadastrado
2. Sistema pede para que o usuário logue ou inicie a recuperação de senha caso não a lembre
3. Sistema volta para a página inicial
 |



| Fluxo Alternativo – Passo 5 – Dados Inválidos ou Não Informados |
| --- |
| Ações do Ator | Ações do Sistema |
|   |
1. Sistema informa que existem campos do formulário inconsistentes e os marca
2. Sistema continua no passo 4
 |



| Fluxo Alternativo – Passo 8 – Cliente não aceita termos de uso |
| --- |
| Ações do Ator | Ações do Sistema |
|   |
1.  Sistema armazena o não aceite do cliente e muda status do cadastro para &quot;Bloqueado&quot;
2. Sistema exibe mensagem informando o encerramento do processo de cadastro e retorna para a página inicial
 |



| Fluxo Alternativo – Passo 12 – Cliente não acessa link de validação no prazo |
| --- |
| Ações do Ator | Ações do Sistema |
|   |
1. Sistema envia e-mail de validação para o e-mail cadastrado
2. Sistema informa cliente para validar seu cadastro em seu e-mail
3. Sistema volta para o passo 11
 |