# Afiliação de Cliente

## Regras de Negócio Casos de Uso
|Número|Regra de negócio|
|-|-|
|RN1|As contas de acesso só serão criadas após a validação do e-mail do solicitante e da aprovação da afiliação tanto de voluntários e ONGs|
|RN2|As contas de acesso só serão criadas após a validação do e-mail do solicitante e da aprovação da afiliação tanto de voluntários e ONGs|

## Caso de Uso - Diagrama de Caso De Uso
![](https://raw.githubusercontent.com/joaocampari/ds2wiki/master/diagramas/jpg/elaboracao-or%C3%A7amento.PNG)


## Casos de Solicita Afiliação - Visão Cliente
|||
|-|-|
|Identificador|UC001|
|Nome|Solicita afiliação|
|Atores|Cliente (principal)|
|Sumário|Permitir o cliente solicitar a afiliação a plataforma|
|Complexidade|Alta|
|Regras de negócio|RN1, RN2, RN3, e RN4|
|Pré-condições|Formulário de Afiliação de cliente exibido|
|Pós-condições|Informação do cliente Armazenada<br>Estado da aprovação de Afiliação Registrado|
|Pontos de inclusão|Não há|
|Pontos de exclusão|Não há|

### Fluxo Principal
|Ações do ator|Ações do sistema|
|-|-|
|1. Cliente informa seu email e CPF (CNPF, se for pessoa jurídica) e solicita afiliação|2. Sistema busca por e-mail e CPF (ou CNPJ) por cadastro anterior <br>3. Sistema exibe formulário identificação do candidato (nome, sexo, data nascimento, nacionalidade, endereço residencial e comercial, profissão)|
|4. Cliente preenche formulário de identificação e submete| 5. Sistema valida e armazena os dados <br>6. Sistema exibe formulário de |
|7. Cliente preenche o formulário e submete|8. Sistema valida e armazena os dados <br>9. Sistema exibe termo de compromisso com a plataforma do sistema|
|10. Cliente aceita as diretrizes estabelecidas no termo de aceite|11. Sistema armazena o aceite e muda a situação do candidato para “Aguardando Validação” <br>12. Sistema envia e-mail de validação do e-mail do candidato <br>13. Sistema exibe mensagem solicitando a validação do e-mail informado|
|14. Cliente acessa seu e-mail e valida o e-mail clicando no link de validação enviado por e-mail|15. Sistema atualiza situação do cliente para “Aguardando aprovação” <br>16. Sistema informa a situação do cliente que está esperando a aprovação de sua afiliação pelo sistema e deve receber liberação em breve|
### Fluxo Alternativos
|Ações do ator|Ações do sistema|
|-|-|
|||

### Requisitos não funcionais
#### Usabilidade
|Nome|Descrição|
|-|-|
|RNF1|O cliente deve ser capaz de solicitar a afiliação em menos de 10 minutos|

#### Desempenho
|Nome|Descrição|
|-|-|
|RNF1|O cliente deve ser capaz de solicitar a afiliação em menos de 10 minutos|

#### Restrições de design
|Nome|Descrição|
|-|-|
|RNF1|O cliente deve ser capaz de solicitar a afiliação em menos de 10 minutos|

#### Implementação
|Nome|Descrição|
|-|-|
|RNF1|O cliente deve ser capaz de solicitar a afiliação em menos de 10 minutos|
