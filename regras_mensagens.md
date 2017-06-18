# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

<a name="rng001"/> 
   
### RNG001     
Os residentes devem ser mostrados em ordem alfabética.

<a name="rng002"/> 

### RNG002
Quando um residente reingressar, o sistema deve alterar a data de entrada para o dia atual, e a data de saída deverá ficar em branco.  

<a name="rng003"/> 

### RNG003
O sistema deve salvar no campo observações a antiga data quando um residente reingressar.

<a name="rng004"/> 

### RNG004
Caso tenha uma data de saída cadastrada, o sistema deverá ter opção para desligar residente, caso contrário deverá ter a opção reingressar.

<a name="rng005"/> 

### RNG005
Os seguintes campos serão obrigatórios: nome, data de nascimento, naturalidade, estado civil, rua, numero, bairro, cidade, reponsável e telefone do reponsável.

<a name="rng006"/> 

### RNG006
Os seguintes campos não poderão ser editados: nome, data de nascimento e naturalidade.

<a name="rng007"/> 

### RNG007
Caso não existam usuários cadastrados com o termo digitado, o sistema deverá mostrar uma mensagem.([MSG004](./regras_mensagens#msg004))

<a name="rng008"/> 

### RNG008
A listagem dos residentes deverá ser em formato de tabela, sendo as colunas na seguinte ordem: Nome, data de entrada, data de saída, editar e Desligar/Reingressar.

<a name="rng009"/> 

### RNG009
O e-mail que será enviado ao presidente deverá ter as seguintes informações: Nome do residente, data atual, e tipo de alteração (cadastro, edição, reingresso ou desligamento). 

<a name="rng010"/> 

### RNG010
O atestado de alta deverá conter as seguintes informações: nome do residente, data de entrada, tempo de internação e data de saída.

<a name="rng011"/> 

### RNG011
Caso não tenham residentes cadastrados o sistema deverá mostrar uma mensagem. ([MSG005](#msg005))

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

<a name="msg001"/>  

### MSG001:  
Escolha a forma que você quer desligar o residente (**Confirmação**)  

<a name="msg002"/>  

### MSG002:  
Preencha este campo (**Alerta**)  

<a name="msg003"/>  

### MSG003:  
Deseja reingressar o residente? (**Confirmação**)  

<a name="msg004"/>  

### MSG004:  
Nenhum residente encontrado com o termo pesquisado (**Notificação**)  

<a name="msg005"/>  

### MSG005:  
Não há residentes cadastrados (**Notificação**)  
