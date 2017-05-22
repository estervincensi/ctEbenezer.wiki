# Documento de Visão  
  
## 1. Objetivo  
_O propósito deste documento é coletar, analisar e definir as necessidades de alto-nível e características do sistema, focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos foram abordados no sistema.
A visão do sistema documenta o ambiente geral de processos desenvolvidos para o sistema, fornecendo a todos os envolvidos uma descrição compreensível deste e suas macro-funcionalidades.
O Documento de Visão documenta as necessidades e funcionalidades do sistema_  

## 2. Descrição do Problema  
 O problema de não existir uma ferramenta gratuita para auxiliar no gerenciamento dos dados de residentes de uma comunidade terapêutica  
 Afeta  o presidente, a secretária e os residentes da comunidade  
 e seu impacto é o acúmulo de papéis, pois todo o processo é manual, outro impacto é a perda da rastreabilidade das informações, e também o tempo gasto com análise de fichas dos residentes.  
 e uma solução de sucesso seria construir uma ferramenta que informatize todo o processo de cadastro, desde a entrada de um residente até a sua saída, gerando atestados necessários e estatísticas sobre a comunidade



## 3. Definição das Partes Interessadas  

### Cliente  

 1. **Nome**: Presidente  
   - **Descrição**: pessoa que coordena a CT  
   - **Responsabilidades**: participar do processo de análise de requisitos, informando ao analista as suas necessidades.     

### Time de Desenvolvimento

 1. **Nome**: Desenvolvedor  
   - **Descrição**: pessoa que codifica o sistema  
   - **Responsabilidades**: responsável pela codificação do sistema.     

 2. **Nome**: Testador  
   - **Descrição**: pessoa que testa o sistema  
   - **Responsabilidades**: responsável pelos testes do sistema.  

 3. **Nome**: Analista  
   - **Descrição**: pessoa que faz análise do sistema  
   - **Responsabilidades**: responsável pela análise e documentação do sistema.  

## 4. Descrição do Produto  
 Para a Comunidade Terapêutica Ebenézer  
 Que necessita de uma ferramenta para gerenciar cadastro de residentes e gerar atestados e estatísticas,  
 O   Residentes Ebenézer
 É UM sistema web  
 Que faz o cadastro dos residentes, juntamente com opções para estatísticas sobre a comunidade, ou sobre os residentes, gerando também atestados de desligamento da comunidade ou atestado de permanência.  
 Ao contrário do "Software para Comunidade Terapêutica 2.8"  
 Nosso produto é totalmente gratuito, e além de cadastrar os dados dos residentes, fornece estatísticas para um melhor gerenciamento da comunidade.  

## 5. Necessidades e Funcionalidades do Produto  

### 1.Gerenciar Residentes    
 - **Benefício**: Critico 
 - **Funcionalidades**:  
    1.1. Manter Residente  
       - Atores Envolvidos: Secretaria, Presidente  
    1.2. Visualizar ficha do residente    
       - Atores Envolvidos: Secretária, Presidente, Residente  

### 2.Gerar Atestados    
 - **Benefício**: Importante 
 - **Funcionalidades**:  
    2.1. Gerar Atestado de Permanência  
       - Atores Envolvidos: Secretaria, Presidente  
    2.2. Gerar Atestado de Alta    
       - Atores Envolvidos: Secretária, Presidente 

### 2.Gerar Relatórios    
 - **Benefício**: Interessante 
 - **Funcionalidades**:  
    2.1. Gerar relatório sobre residentes  
       - Atores Envolvidos: Presidente  
    2.2. Gerar relatório sobre a comunidade    
       - Atores Envolvidos: Presidente 

## 6. Proposta de Solução Tecnológica Escolhida  
<sub> _Fornece uma declaração de alto nível sobre as tecnologias envolvidas no projeto, incluindo Hardware, Software, Rede, etc._ </sub>  
### Hardware
Computador desktop ou notebook com:
- Processador: Core i3 2.30 Ghz ou superior
- Tela de 14" ou acima com resolução a partir de 1024 x 768
- Memória RAM de 4GB ou sup
- HD a partir de 500GB 
- Placa de vídeo integrada
- Placa de rede / wireless;  

### Software
- Sistema Operacional: Windows 7 ou versões mais recentes;
- Pacote Microsoft Office 2010
- Navegador: Google Chrome ou Firefox

### Rede
- Internet: banda de transmissão da rede no mínimo, 2 Mbps para download e 700KBps para upload. 
É desejável uma política de controle de acesso através de login e senha.
- Roteador: possuir as seguintes funcionalidades: DHCP, Firewall, DNS, Proxy, conectividade Wireless e ser compatível com arquitetura ethernet.
- Wireless chave de segurança para acesso a rede, WPA2-TKIP.
- Firewall: permitir a conexão na porta 80 do servidor 
- Proxy: permitir o acesso e a troca de informações livres (download e upload) entre as máquinas de sua rede e o endereço URL do servidor.
- Navegador: utilizar o protocolo HTTP, sendo desejável que o URL do sistema esteja cadastrado como
site confiável.

## 7. Restrições  
Sistema será suportado  pelos navegadores Firefox e Google Chrome.

Sistema necessita da Jre 1.8 para realizar o deploy em ambiente de produção e de desenvolvimento.

Necessita ter Spring Framework para funcionar o sistema.

