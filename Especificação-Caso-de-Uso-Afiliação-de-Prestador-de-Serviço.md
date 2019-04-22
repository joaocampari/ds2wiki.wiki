# Solicitação de Afiliação de Prestadores de Serviço

## Regras de Negócio Casos de Uso
|Número|Regra de negócio|
|-|-|
|RNPS-1|Para ser cadastrado como prestador de serviços, um e-mail deve ser validado.|
|RNPS-2|Para ser considerado um prestador de serviços, deve ter um CPF validado.|
|RNPS-3|Deve ser cadastrada no mínimo uma conta bancária.|
|RNPS-4|O prestador de serviço deve cadastrar pelo menos um endereço.|
|RFPS-1|O sistema deve validar o CPF do prestador de serviço.|
|RFPS-2|O sistema deve enviar um e-mail de verificação para o prestador de serviço.|
|RFPS-3|O sistema deve validar a conta bancária cadastrada.| 


## Caso de Uso - Diagrama de Caso De Uso

![](https://github.com/joaocampari/ds2wiki/blob/3defc92267a37e9cc13aad1dafc2ec9b9d4190cc/diagramas/jpg/afiliacaoprestador_usecase.png)

## Casos de Solicitar Afiliação - Visão Prestador de Serviços 
|||
|-|-|
|Identificador|UC001|
|Nome|Solicitar Afiliação|
|Atores|Prestador de Serviços (principal)|
|Sumário|Prover o cadastramento do prestador de serviços|
|Complexidade|Baixa|
|Regras de negócio|RNPS-1, RNPS-2, RNPS-3 e RNPS-4|
|Pré-condições|Prestador de serviços ter completado o cadastro de forma correta e completa, atendendo todos os requisitos do sistema|
|Pós-condições|Atualizar suas informações de perfil<br>Aceitar as condições de uso do sistema conforme atualizadas|
|Pontos de inclusão|Não há|
|Pontos de exclusão|Não há|

### Fluxo Principal
|Ações do ator|Ações do sistema|
|-|-|
|1. Prestador de Serviços preenche formulário com CPF, e-mail e insere informações necessárias para cadastramento.|2. Sistema verificar se o prestador já está cadastrado<br>3. Sistema valida informações preenchidas.<br>4. Sistema envia verificação de e-mail.|
|5. Prestador de Serviços verifica e-mail.| 6. Sistema valida verificação<br>7. Sistema envia e-mail de confirmação da criação de conta.|
|8. Prestador customiza seu perfil de acordo com serviço prestado|9. Sistema valida informações.<br>10. Sistema salva informações.|

### Fluxo Alternativos
|Ações do ator|Ações do sistema|
|-|-|
|1.Prestador de Serviços preenche formulário com CPF, e-mail e insere informações necessárias para cadastramento.|2. Sistema retorna que já existe um usuário cadastrado<br>3. Sistema redireciona o prestador para tela de login<br>4. Sistema identifica que faltam informações a serem fornecidas<br>5. Sistema redireciona prestador para tela de cadastro<br>6. Cadastramento é recusado<br>7. Sistema envia e-mail de reprovação|
|8. Prestador customiza seu perfil de acordo com o serviço prestado.|9. Não há registro de serviços<br>10. Sistema cadastra novo serviço<br>11 Informações do perfil não validadas<br>12. Sistema redireciona para tela de perfil|

## Casos de Confirmar Afiliação - Visão do Gerente do Sistema 
|||
|-|-|
|Identificador|UC002|
|Nome|Confirmar Afiliação|
|Atores|Gerente do Sistema (principal)|
|Sumário|Aprovar cadastramento do prestador de serviços|
|Complexidade|Baixa|
|Regras de negócio|RNPS-1, RNPS-2, RNPS-3 e RNPS-4|
|Pré-condições|O gerente do sistema deve estar logado no sistema|
|Pós-condições|Não há|
|Pontos de inclusão|Não há|
|Pontos de exclusão|Não há|

### Fluxo Principal
|Ações do ator|Ações do sistema|
|-|-|
|1. Gerente do sistema verifica solicitação de afiliação.|2. Sistema verificar se o gerente está logado<br>3. Sistema informa dados do cadastramento.|
|4. Gerente aprova cadastramento.| 5. Sistema valida aprovação<br>6. Sistema envia e-mail de confirmação da criação de conta ao prestador.|


### Fluxo Alternativos
|Ações do ator|Ações do sistema|
|-|-|
|1. Gerente do sistema verifica solicitação de afiliação.|2. Sistema retorna erro e não consegue informar dados|
|3. Gerente recusa cadastramento|4. Sistema valida reprovação<br>5. Sistema envia e-mail informando reprovação.|
### Requisitos não funcionais
#### Usabilidade
|Nome|Descrição|
|-|-|
|RNFPS-1|O prestador de serviços deve ser capaz de solicitar a afiliação em menos de 10 minutos.|
|RNFPS-2|O gerente do sistema deve ser capaz de aprovar ou reprovar a solicitação em menos de 10 min.|

#### Desempenho
|Nome|Descrição|
|-|-|
|RNFPS- 3|A busca no banco de dados de prestadores de serviço deve ser retornada em menos de 3 segundos.|
|RNFPS-4|O novo formulário preenchido pelo cliente deve ser validado em 5 segundos.|
|RNFPS-5| O sistema deve enviar um e-mail imediatamente a aprovação ou reprovação do cadastro.|


#### Restrições de design
|Nome|Descrição|
|-|-|
|RNFPS-6|O sistema deve ser modelado e implementado aderente aos princípios de design e implementação do paradigma orientado a objetos. Deve ser utilizado a linguagem de modelagem UML|
|RNFPS-7|O sistema deve ter uma interface simples e objetiva|

#### Implementação
|Nome|Descrição|
|-|-|
|RNFPS-8|Utilizar regex para validação ou APIs e bibliotecas.|
|RNFPS-9|O Sistema deve utilizar a linguagem Java 10|
|RNFPS-10|Para implementação de estilos, deve-se utilizar a linguagem sass e biblioteca bootstrap|
