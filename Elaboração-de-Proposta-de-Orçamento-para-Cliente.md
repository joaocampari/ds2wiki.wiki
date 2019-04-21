# Afiliação de Cliente

## Regras de Negócio Casos de Uso
|Número|Regra de negócio|
|-|-|
|RNC1|As contas de acesso só serão criadas após a validação do e-mail do solicitante e da aprovação do gerente|
|RNC2|É necessário o cliente associar ao menos um cartão de crédito na criação da conta.|
|RNC3|O link de validação de e-mail para liberação da afiliação ficaráválido durante o período de 24 horas|

## Caso de Uso - Diagrama de Caso De Uso
![](https://raw.githubusercontent.com/joaocampari/ds2wiki/master/diagramas/jpg/afiliacaocliente_usecase.jpg)


## Casos de Solicita Afiliação - Visão Cliente
|||
|-|-|
|Identificador|UCAC001|
|Nome|Solicita afiliação|
|Atores|Cliente (principal)|
|Sumário|Permitir o cliente solicitar a afiliação a plataforma|
|Complexidade|Média|
|Regras de negócio|RNC1, RNC2, RNC3|
|Pré-condições|Formulário de Afiliação de cliente exibido|
|Pós-condições|Informação do cliente Armazenada<br>Estado da aprovação de Afiliação Registrado|
|Pontos de inclusão|Não há|
|Pontos de exclusão|Não há|

### Fluxo Principal
|Ações do ator|Ações do sistema|
|-|-|
|1. Cliente informa seu email e CPF (CNPF, se for pessoa jurídica) e solicita afiliação|2. Sistema busca por e-mail e CPF (ou CNPJ) por cadastro anterior <br>3. Sistema exibe formulário identificação do cliente (nome, sexo, data nascimento, nacionalidade, endereço residencial e comercial, profissão) caso CNPJ exibe formulario de empresa, sistema exibe o formulário para cadastrar cartão|
|4. Cliente preenche formulário de identificação e submete| 5. Sistema valida, efetua uma compra de validação no cartão e armazena os dados <br>6. Sistema exibe formulário de |
|7. Cliente preenche o formulário e submete|8. Sistema valida e armazena os dados <br>9. Sistema exibe termo de compromisso com a plataforma do sistema|
|10. Cliente aceita as diretrizes estabelecidas no termo de aceite|11. Sistema armazena o aceite e muda a situação do candidato para “Aguardando Validação” <br>12. Sistema envia e-mail de validação do e-mail do candidato <br>13. Sistema exibe mensagem solicitando a validação do e-mail informado|
|14. Cliente acessa seu e-mail e valida o e-mail clicando no link de validação enviado por e-mail|15. Sistema atualiza situação do cliente para “Aguardando aprovação” <br>16. Sistema informa a situação do cliente que está esperando a aprovação de sua afiliação pelo sistema e deve receber liberação em breve|

### Fluxo Alternativos

#### CPF/CNPJ Já cadastrado
|Ações do ator|Ações do sistema|
|-|-|
||8 - Sistema exibe a informação de que o CPF/CNPJ já está cadastrado <br>   9 - Sistema retorna para o cadastro|

#### Cliente não aceita os termos da empresa
|Ações do ator|Ações do sistema|
|-|-|
|10 - Cliente não aceita as diretrizes estabelecidas no termo de aceite |11 - Sistema não efetua o armazenamento e solicita o usuário o aceite.|

#### Cartão não é validado
|Ações do ator|Ações do sistema|
|-|-|
||5 - Sistema não consegue validar o cartão de crédito do cliente, sistema retorna informação que o cartão está errado.|


## Casos de Aprovar Afiliação - Cliente
|||
|-|-|
|Identificador|UCAC002|
|Nome|Aprovar afiliação|
|Atores|Gerente (principal)|
|Sumário|Aprovar a afiliação do cliente|
|Complexidade|Média|
|Regras de negócio|RNC1, RNC2, RNC3|
|Pré-condições|Gerente com a tela de afiliações pendentes aberta <br> Cliente ter solicitado a afiliação|
|Pós-condições|Informar o cliente sobre a solicitação de afiliação|
|Pontos de inclusão|Não há|
|Pontos de exclusão|Não há|

### Fluxo Principal
|Ações do ator|Ações do sistema|
|-|-|
|1 - Gerente busca as solicitações de afiliação| 2 - Sistema retorna as afiliações que estão pendentes|
|3 - Gerente seleciona a solicitação desejada| 4 - Sistema exibe detalhadamente a solicitação com os dados do cliente|
|5 - Gerente analisa a solicitação e aprova| 6 - Sistema persiste o status novo do cliente para NOVO <br> 7 - Sistema gera senha para acesso <br> 8 - Sistema envia email para cliente com sua senha nova e informando que a afiliação foi feita com sucesso. <br> 9 - Sistema informa que os dados foram salvos com sucesso <br> 10 - Sistema retorna para passo 2|

### Fluxo Alternativos

#### Gerente reprova afiliação
|Ações do ator|Ações do sistema|
|-|-|
|5 - Gerente analsia a solicitação e reprova|6 - Sistema persiste o status do cliente para REPROVADO <br>7 - Sistema exibe formulario para gerente relatar o motivo da Rejeição|
|8 - Gerente relata o motivo| 9 - Sistema armazena informação e envia email para cliente informando a reprovação <br> 10 - Sistema retorna para passo 2|

#### Não há clientes para aprovação
|Ações do ator|Ações do sistema|
|-|-|
||2 - Sistema retorna mensagem que não há clientes para aprovação <br> 3 - Sistema retorna para pagina principal|


#### Desempenho
|Nome|Descrição|
|-|-|
|RNFC3|Ao submeter o formulário deve ser salvo em 3 segundos.|
|RNFC4|O novo formulário preenchido pelo cliente deve ser validado em 5 segundos.|


#### Restrições de design
|Nome|Descrição|
|-|-|
|RNF5|O sistema deve ser modelado e implementado aderente aos princípios de design e implementação do paradigma orientado a objetos. Deve ser utilizado a linguagem de modelagem UML|

#### Implementação
|Nome|Descrição|
|-|-|
|RNF6|O Sistema deve ser utlizar a Linguagem Java versão 10|