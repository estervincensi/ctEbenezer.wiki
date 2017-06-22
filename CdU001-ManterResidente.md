# CdU001 - Manter Residente

**Resumo**: Este caso de uso tem como objetivo manter registro do residentes, podendo cadastrar um novo residente, listar residentes, editar, ou desligar um residente sendo por alta ou por desistência.   

**Tipo**: Concreto   
**Ator**:  
 - *Primário*: Secretária, presidente   

## Fluxo Principal de Eventos (listar e desligar residente por desistência):

P1. O usuário solicita pesquisar residente.   
P2. O sistema mostra lista com todos os residentes cadastrados e com opções de busca.([Tela1](http://ctebenezer.herokuapp.com/prototipo/listarResidentes.html),[RNG001](./regras_mensagens#RNG001), [RNG004](./regras_mensagens#RNG004),[RNG011](./regras_mensagens#rng011),[MSG005](./regras_mensagens#msg005))  
P3. O usuário digita o nome do residente.  
P4. O sistema mostra lista com os residentes que existem cadastrados com aquele termo.([A2](#a2),[RNG007](./regras_mensagens#rng007),[MSG004](./regras_mensagens#msg004),[RNG008](./regras_mensagens#RNG008))  
P5. O usuário solicita desligar um residente por desistência.([A1](#a1))  
P6. O sistema altera data de saída do residente.([RNG009](./regras_mensagens#RNG009))    


## Fluxos Alternativos:  

<a name="a1"/>

### A1. Desligar residente por alta médica   

A1.1. Após P4 o usuário seleciona opção "desligar por alta".     
A1.2. O sistema gera um atestado de alta.([RNG010](./regras_mensagens#rng010))     
A1.3. Volta ao passo P6.   

<a name="a2"/>

### A2. Editar residente    

A2.1. Após P4, o usuário solicita editar um residente.     
A2.2. O sistema mostra tela com informações sobre o residente.([Tela2](http://ctebenezer.herokuapp.com/prototipo/editarResidente.html))     
A2.3. O usuário edita as informações necessárias.([RNG005](./regras_mensagens#rng005), [RNG06](./regras_mensagens#rng006))   
A2.4. O usuário solicita salvar.     

<a name="a3"/>

### A3. Reingressar residente    

A3.1. Após P4, o usuário solicita reingressar um residente. 
A3.4. O sistema altera data de ingresso e de saída do residente.([RNG002](./regras_mensagens#RNG002),[RNG0003](./regras_mensagens#RNG003))         

<a name="a4"/>

### A4. Cadastrar residente    

A4.1. Em P1 o usuário solicita cadastrar residente.     
A4.2. O sistema mostra tela com dados a serem preenchidos.([Tela3](http://ctebenezer.herokuapp.com/prototipo/cadastrarResidente.html))     
A4.3. O usuário preenche os dados.([RNG005](./regras_mensagens#rng005))   
A4.4. O usuário solicita salvar.  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Salvar residente com campo obrigatório vazio.   
E1.1. Em A2.4 ou A4.4, o usuário solicita salvar um residente com algum campo obrigatório vazio.   
E1.2. O sistema mostra mensagem pedindo para preencher campos obrigatórios.([MG002](./regras_mensagens#MG002)) 