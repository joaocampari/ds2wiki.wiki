# Elaboração de proposta de Orçamento para Cliente

## Regras de Negócio Casos de Uso
|Número|Regra de negócio|
|-|-|
|RN1|Só será considerado um orçamento para clientes que tenham validado a conta.|
|RN2|Para ser considerado um prestador de serviços, deve ter validado um e-mail.|
|RN3|Orçamento tem um prazo de 24h para ser aceito, depois disso deve ser feito outro orçamento podendo ter mudança de valores.|
|RN4|Cliente deve ter cadastrado pelo menos um método de pagamento.|
|RN5|Cliente deve ter cadastrado o endereço e será orçado apenas com funcionários próximos a ele.|


## Caso de Uso - Diagrama de Caso De Uso

![](https://github.com/joaocampari/ds2wiki/blob/master/diagramas/jpg/elaboracao-or%C3%A7amento.PNG)

## Casos de Solicita Afiliação - Visão Cliente
|||
|-|-|
|Identificador|UC001|
|Nome|Elaboração de Proposta de Orçamento|
|Atores|Cliente(principal)|
|Sumário|Informar ao Cliente o valor do serviço solicitado|
|Complexidade|Média|
|Regras de negócio|RN1, RN2, RN3, RN4 e RN5|
|Pré-condições|Cliente ter completado o cadastro de forma correta e completa|
|Pós-condições|Ter prestadores de serviço de acordo com o que o cliente precisa<br>Cliente aceitar o valor proposto|
|Pontos de inclusão|Não há|
|Pontos de exclusão|Não há|

### Fluxo Principal
|Ações do ator|Ações do sistema|
|-|-|
|1. Cliente informa quais são os trabalhos que ele precisa que sejam feitos e uma data.|2. Sistema verificar se o cliente está cadastrado de forma correta<br>3. Sistema busca prestadores de acordo com o que o cliente precisa e disponibilidade para os dias escolhidos pelo cliente, encaminha uma mensagem para os prestadores cotados.|
|4. Cliente recebe os orçamentos disponíveis e o histórico dos prestadores que foram cotados.<br>5. Cliente informa qual foi o escolhido e envia a resposta| 6. Sistema encaminha a mensagem para o prestador escolhido<br>7. Sistema marca nas agendas tanto do cliente, do prestador e na sua base, o dia e horário planejado para aquele prestador não ter duplicidade de tarefas.|

### Fluxo Alternativos
|Ações do ator|Ações do sistema|
|-|-|
|1. Cliente informa quais são os trabalhos que ele precisa que sejam feitos e uma data.|2. Sistema verificar se o cliente está cadastrado de forma correta<br>3. Sistema identifica que o cliente não cadastrou ou possui dados desatualizados.<br> 4. Sistema encaminha o formulário para o cliente atualizar|
|5. Cliente atualiza o formulário e manda para o aplicativo.|6. Sistema verifica novamente| 6. Caso esteja correto o cadastro ele segue em frente no pedido do orçamento. <br> 7. Caso ainda esteja com algum dado errado ou faltando, o sistema reenvia o formulário para o cliente.|

|Ações do ator|Ações do sistema|
|-|-|
|1. Cliente informa quais são os trabalhos que ele precisa que sejam feitos e uma data.|2. Sistema verificar se o cliente está cadastrado de forma correta<br>3. Sistema busca prestadores de acordo com o que o cliente precisa e disponibilidade para os dias escolhidos pelo cliente.<br>4. Sistema nota que não possuem prestadores daquele serviço disponíveis na data.<br>5. Sistema manda uma mensagem pro cliente solicitando a mudança da data até encontrar uma que tenha funcionários disponíveis|

|Ações do ator|Ações do sistema|
|-|-|
|1. Cliente informa quais são os trabalhos que ele precisa que sejam feitos e uma data.|2. Sistema verificar se o cliente está cadastrado de forma correta<br>3. Sistema busca prestadores de acordo com o que o cliente precisa e disponibilidade para os dias escolhidos pelo cliente.<br>4. Sistema nota que não possuem prestadores para aquele serviço cadastrados.<br>5. Sistema manda uma mensagem pro cliente informando que ainda não possuem aquele serviço.|

### Requisitos não funcionais
#### Usabilidade
|Nome|Descrição|
|-|-|
|RNF1|O cliente deve ser capaz de solicitar o orçamento em menos de 10 minutos.|
|RNF2|O prestador de ver todas solicitações de serviços em menos de 15 minutos.|

#### Desempenho
|Nome|Descrição|
|-|-|
|RNF3|A busca no banco de dados de prestadores de serviço deve ser retornada em menos de 3 segundos.|
|RNF4|O novo formulário preenchido pelo cliente deve ser validado em 5 segundos.|


#### Restrições de design
|Nome|Descrição|
|-|-|
|RNF5|O sistema deve ser modelado e implementado aderente aos princípios de design e implementação do paradigma orientado a objetos. Deve ser utilizado a linguagem de modelagem UML|

#### Implementação
|Nome|Descrição|
|-|-|
|RNF6|O Sistema deve ser utilizada a Linguagem de programação Java versão 8|
