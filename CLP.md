# CLP


## INTRODUÇÃO

O primeiro CLP surgiu na indústria automobilística, até então um usuário em potencial dos relés eletromagnéticos utilizados para controlar operações sequenciadas e repetitivas numa linha de montagem. Este equipamento foi batizado nos Estados Unidos como PLC (Programable Logic Control), em português CLP (Controlador Lógico Programável) e este termo é registrado pela Allen Bradley (fabricante de CLPs). Definição segundo a ABNT (Associação Brasileira de Normas Técnicas) É um equipamento eletrônico digital com hardware e software compatíveis com aplicações industriais. Definição segundo a Nema (National Electrical Manufacturers Association ) Aparelho eletrônico digital que utiliza uma memória programável para o armazenamento interno de instruções para implementações específicas, tais como lógica, seqüenciamento, temporização, contagem e aritmética, para controlar, através de módulos de entradas e saídas, vários tipos de máquinas ou processos.


## HISTÓRICO

O Controlador Lógico Programável ( C.L.P. ) nasceu praticamente dentro da indústria automobilística americana, especificamente na Hydronic Division da General Motors , em 1968, devido a grande dificuldade de mudar a lógica de controla de painéis de comando a cada mudança na linha de montagem. Tais mudanças implicavam em altos gastos de tempo e dinheiro. Sob a liderança do engenheiro Richard Morley, foi preparada uma especificação que refletia as necessidades de muitos usuários de circuitos à reles, não só da indústria automobilística, como de toda a indústria manufatureira. Nascia assim, um equipamento bastante versátil e de fácil utilização, que vem se aprimorando constantemente, diversificando cada vez mais os setores industriais e suas aplicações, o que justifica hoje ( junho /1998) um mercado mundial estimado em 4 bilhões de dólares anuais. Desde o seu aparecimento, até hoje, muita coisa evoluiu nos controladores lógicos, como a variedade de tipos de entradas e saídas, o aumento da velocidade de processamento, a inclusão de blocos lógicos complexos para tratamento das entradas e saídas e principalmente o modo de programação e a interface com o usuário.

## GERAÇÕES

Podemos didaticamente dividir os CLPs historicamente de acordo com o sistema de programação por ele utilizado:

### 1ª Geração:
Os CLPs de primeira geração se caracterizam pela programação intimamente ligada ao hardware do equipamento. A linguagem utilizada era o Assembly que variava de acordo com o processador utilizado no projeto do CLP, ou seja, para poder programar era necessário conhecer a eletrônica do projeto do CLP. Assim a tarefa de programação era desenvolvida por uma equipe técnica altamente qualificada, gravando - se o programa em memória EPROM, sendo realizada normalmente no laboratório junto com a construção do CLP.
### 2ª Geração: 
Aparecem as primeiras “Linguagens de Programação” não tão dependentes do hardware do equipamento, possíveis pela inclusão de um “Programa Monitor” no CLP, o qual converte (no jargão técnico, Compila), as instruções do programa, verifica o estado das entradas, compara com as instruções do programa do usuário e altera os estados das saídas. Os Terminais de Programação (ou Maletas, como eram conhecidas) eram na verdade Programadores de Memória EPROM. As memórias depois de programadas eram colocadas no CLP para que o programa do usuário fosse executado
### 3ª Geração: 
Os CLPs passam a ter uma Entrada de Programação, onde um Teclado ou Programador Portátil é conectado, podendo alterar, apagar, gravar o programa do usuário, além de realizar testes (Debug) no equipamento e no programa. A estrutura física também sofre alterações sendo a tendência para os Sistemas Modulares com Bastidores ou Racks.
### 4ª Geração: 
Com a popularização e a diminuição dos preços dos micro - computadores ( normalmente clones do IBM PC ), os CLPs passaram a incluir uma entrada para a comunicação serial. Com o auxílio dos microcomputadores a tarefa de programação passou a ser realizada nestes. As vantagens eram a utilização de várias representações das linguagens, possibilidade de simulações e testes, treinamento e ajuda por parte do software de programação, possibilidade de armazenamento de vários programas no micro, etc.
### 5ª Geração: 
Atualmente existe uma preocupação em padronizar protocolos de comunicação para os CLPs, de modo a proporcionar que o equipamento de um fabricante “converse” com o equipamento outro fabricante, não só CLPs, como Controladores de Processos, Sistemas Supervisórios, Redes Internas de Comunicação e etc., proporcionando uma integração a fim de facilitar a automação, gerenciamento e desenvolvimento de plantas industriais mais flexíveis e normalizadas, fruto da chamada Globalização. Existe uma Fundação Mundial para o estabelecimento de normas e protocolos de comunicação.

## ESTRUTURA

O C.L.P. é um sistema microprocessado, ou seja, constituí - se de um microprocessador (ou microcontrolador), um Programa Monitor , uma Memória de Programa , uma Memória de Dados, uma ou mais Interfaces de Entrada, uma ou mais Interfaces de Saída e Circuitos Auxiliares.

 
[Figura 1 – Estutura de um CLP](https://imgur.com/a/4qIzL)



## DESCRIÇÃO DOS PRINCIPAIS ITENS

### FONTE DE ALIMENTAÇÃO
A Fonte de Alimentação tem normalmente as seguintes funções básicas: - Converter a tensão da rede elétrica (110 ou 220 VCA) para a tensão de alimentação dos circuitos eletrônicos, (+ 5VCC para o microprocessador, memórias e circuitos auxiliares e +/- 12 VCC para a comunicação com o programador ou computador); - Manter a carga da bateria, nos sistemas que utilizam relógio em tempo real e Memória do tipo R.A.M. - Fornecer tensão para alimentação das entradas e saídas (12 ou 24 VCC).

### UNIDADE DE PROCESSAMENTO
 
Também chamada de C.P.U. É responsável pelo funcionamento lógico de todos os circuitos. Nos CLPs modulares a CPU está em uma placa (ou módulo) separada das demais, podendo - se achar combinações de CPU e Fonte de Alimentação. Nos CLPs de menor porte a CPU e os demais circuitos estão todos em único módulo. As características mais comuns são: - Microprocessadores ou Microcontroladores de 8 ou 16 bits ( INTEL 80xx, MOTOROLA 68xx, ZILOG Z80xx, PIC 16xx ); - Endereçamento de memória de até 1 Mega Byte; - Velocidades de CLOCK variando de 4 a 30 MHZ; - Manipulação de dados decimais, octais e hexadecimais.

###  BATERIA

As baterias são usadas nos CLPs para manter o circuito do Relógio em Tempo Real, reter parâmetros ou programas (em memórias do tipo RAM), mesmo em caso de corte de energia, guardar configurações de equipamentos etc. Normalmente são utilizadas baterias recarregáveis do tipo Ni - Ca ou Li. Nestes casos, incorporam se circuitos carregadores.

### MEMÓRIA DO PROGRAMA MONITOR

O Programa Monitor é o responsável pelo funcionamento geral do CLP. Ele é o responsável pelo gerenciamento de todas as atividades do CLP. Não pode ser alterado pelo usuário e fica armazenado em memórias do tipo PROM, EPROM ou EEPROM. Ele funciona de maneira similar ao Sistema Operacional dos microcomputadores. É o Programa Monitor que permite a transferência de programas entre um microcomputador ou Terminal de Programação e o CLP, gerenciar o estado da bateria do sistema, controlar os diversos opcionais etc.

### MEMÓRIA DO USUÁRIO

É onde se armazena o programa da aplicação desenvolvido pelo usuário. Pode ser alterada pelo usuário, já que uma das vantagens do uso de CLPs é a flexibilidade de programação. Inicialmente era constituída de memórias do tipo EPROM, sendo hoje utilizadas memórias do tipo RAM (cujo programa é mantido pelo uso de baterias), EEPROM e FLASH-EPROM, sendo também comum o uso de cartuchos de memória, que permite a troca do programa com a troca do cartucho de memória. A capacidade desta memória varia bastante de acordo com o marca/modelo do CLP, sendo normalmente dimensionadas em Passos de Programa.

### MEMÓRIA DE DADOS

É a região de memória destinada a armazenar os dados do programa do usuário. Estes dados são valores de temporizadores, valores de contadores, códigos de erro, senhas de acesso, etc. São normalmente partes da memória RAM do CLP. São valores armazenados que serão consultados e ou alterados durante a execução do programa do usuário. Em alguns CLPs, utiliza - se a bateria para reter os valores desta memória no caso de uma queda de energia.

### MEMÓRIA IMAGEM DAS ENTRADAS / SAÍDAS

Sempre que a CPU executa um ciclo de leitura das entradas ou executa uma modificação nas saídas, ela armazena os estados de cada uma das entradas ou saídas em uma região de memória denominada Memória Imagem das Entradas / Saídas. Essa região de memória funciona como uma espécie de “tabela” onde a CPU irá obter informações das entradas ou saídas para tomar as decisões durante o processamento do programa do usuário.

### CIRCUITOS AUXILIARES

São circuitos responsáveis para atuar em casos de falha do CLP. Alguns deles são: 

- POWER ON RESET: Quando se energiza um equipamento eletrônico digital, não é possível prever o estado lógico dos circuitos internos. Para que não ocorra um acionamento indevido de uma saída, que pode causar um acidente existe um circuito encarregado de desligar as saídas no instante em que se energiza o equipamento. Assim que o microprocessador assume o controle do equipamento esse circuito é desabilitado.

- POWER DOWN: O caso inverso ocorre quando um equipamento é subitamente desenergizado. O conteúdo das memórias pode ser perdido. Existe um circuito responsável por monitorar a tensão de alimentação, e em caso do valor desta cair abaixo de um limite pré - determinado, o circuito é acionado interrompendo o processamento para avisar o microprocessador e armazenar o conteúdo das memórias em tempo hábil.

- WATCH DOG TIMER: Para garantir no caso de falha do microprocessador, o programa não entre em “loop”, o que seria um desastre, existe um circuito denominado “ Cão de Guarda “ , que deve ser acionado em intervalos de tempo pré - determinados . Caso não seja acionado , ele assume o controle do circuito sinalizando um falha geral.

### MÓDULOS OU INTERFACES DE ENTRADA

São circuitos utilizados para adequar eletricamente os sinais de entrada para que possa ser processado pela CPU (ou microprocessador) do CLP. Temos dois tipos básicos de entrada: as digitais e as analógicas. ENTRADAS DIGITAIS: São aquelas que possuem apenas dois estados possíveis, ligado ou desligado, e alguns dos exemplos de dispositivos que podem ser ligados a elas são:
- Botoeiras;
- Chaves ( ou micro ) fim de curso;
- Sensores de proximidade indutivos ou capacitivos; 
- Chaves comutadoras; 
- Termostatos; 
- Pressostatos; 
- Controle de nível ( bóia ); 
- Etc. 

As entradas digitais podem ser construídas para operarem em corrente contínua (24 VCC) ou em corrente alternada (110 ou 220 VCA). Podem ser também do tipo N (NPN) ou do tipo P (PNP). No caso do tipo N, é necessário fornecer o potencial negativo (terra ou neutro) da fonte de alimentação ao borne de entrada para que a mesma seja ativada. No caso do tipo P é necessário fornecer o potencial positivo (fase) ao borne de entrada. Em qualquer dos tipos é de praxe existir uma isolação galvânica entre o circuito de entrada e a CPU. Esta isolação é feita normalmente através de optoacopladores. As entradas de 24 VCC são utilizadas quando a distância entre os dispositivos de entrada e o CLP não excedam 50 m. Caso contrário, o nível de ruído pode provocar disparos acidentais.

[Exemplo de circuito de entrada digital 24 VCC:](https://imgur.com/lrJNxn5)
 

### ENTRADAS ANALÓGICAS

As Interfaces de Entrada Analógica permitem que o CLP possa manipular grandezas analógicas, enviadas normalmente por sensores eletrônicos. As grandezas analógicas elétricas tratadas por estes módulos são normalmente tensão e corrente. No caso de tensão as faixas de utilização são: 0 á 10 VCC, 0 á 5 VCC, 1 á 5 VCC, -5 á +5 VCC, -10 á +10 VCC ( no caso as interfaces que permitem entradas positivas e negativas são chamadas de Entradas Diferenciais ), e no caso de corrente, as faixas utilizadas são : 0 á 20 mA, 4 á 20mA. Os principais dispositivos utilizados com as entradas analógicas são:
- Sensores de pressão manométrica;
- Sensores de pressão mecânica (strain gauges - utilizados em células de carga ); ENTRADA 24 VCC C.P.U. 110/220 VCA C.P.U. 
- Taco - geradores para medição rotação de eixos; 
- Transmissores de temperatura; 
- Transmissores de umidade relativa; 
-Etc. 

Uma informação importante a respeito das entradas analógicas é a sua resolução. Esta é normalmente medida em Bits. Uma entrada analógica com um maior número de bits permite uma melhor representação da grandeza analógica. Por exemplo: Uma placa de entrada analógica de 0 á 10VCC com uma resolução de 8 bits permite uma sensibilidade de 39,2mV , enquanto que a mesma faixa em uma entrada de 12 bits permite uma sensibilidade de 2,4mV e uma de 16 bits permite uma sensibilidade de 0,2mV.

[Exemplo de um circuito de entrada analógico](https://imgur.com/lrJNxn5)

 

### MÓDULOS OU INTERFACES DE SAÍDA

Os Módulos ou Interfaces de Saída adequam eletricamente os sinais vindos do microprocessador para que possamos atuar nos circuitos controlados. Existem dois tipos básicos de interfaces de saída: as digitais e as analógicas. SAÍDAS DIGITAIS: As saídas digitais admitem apenas dois estados: ligado e desligado. Podemos com elas controlar dispositivos do tipo:
- Reles;
- Contatores; 
- Relés de estado-sólido
- Solenoides; 
- Válvulas; 
- Inversores de frequência;
- Etc.

As saídas digitais podem ser construídas de três formas básicas: Saída digital a Relé, Saída digital 24 VCC e Saída digital à Triac. Nos três casos, também é de praxe, prover o circuito de um isolamento galvânico, normalmente opto - acoplado. 

[Exemplo de saída digital a relé:](https://imgur.com/IVcfUQe)
 

[Exemplo de saída digital a transistor:](https://imgur.com/XBx1NiE)
 
[  Exemplo de saída digital a Triac:](https://imgur.com/XBx1NiE)
 

### SAÍDAS ANALÓGICAS:

Os módulos ou interfaces de saída analógica convertem valores numéricos, em sinais de saída em tensão ou corrente. No caso de tensão normalmente 0 a 10 VCC ou 0 a 5 VCC, e no caso de corrente de 0 à 20mA ou 4 à 20mA. Estes sinais são utilizados para controlar dispositivos atuadores do tipo: 
- Válvulas proporcionais; 
- Motores C.C.; 
- Servo - Motores C.C; 
- Inversores de frequência; 
- Posicionadores rotativos; 
-Etc.

[Exemplo de circuito de saída analógico:](https://imgur.com/mn4cqde)
 

Existem também módulos de saída especiais. Alguns exemplos são: 

- Módulos P.W.M. para controle de motores C.C.; 
- Módulos para controle de Servomotores; 
- Módulos para controle de Motores de Passo ( Step Motor ); 
- Módulos para I.H.M. ( Interface Homem Máquina ); 
- Etc.



### INICIALIZAÇÃO

No momento em que é ligado o CLP executa uma série de operações pré - programadas, gravadas em seu Programa Monitor: 

- Verifica o funcionamento eletrônico da C.P.U. , memórias e circuitos auxiliares; 
- Verifica a configuração interna e compara com os circuitos instalados; 
- Verifica o estado das chaves principais (RUN / STOP , PROG, etc.); 
- Desativa todas as saídas; 
- Verifica a existência de um programa de usuário; 
- Emite um aviso de erro caso algum dos itens acima falhe.

### VERIFICAR ESTADO DAS ENTRADAS

O CLP lê os estados de cada uma das entradas, verificando se alguma foi acionada. O processo de leitura recebe o nome de Ciclo de Varredura (Scan) e normalmente é de alguns micro - segundos (scan time).

### TRANSFERIR PARA A MEMÓRIA

Após o Ciclo de Varredura, o CLP armazena os resultados obtidos em uma região de memória chamada de Memória Imagem das Entradas e Saídas. Ela recebe este nome por ser um espelho do estado das entradas e saídas. Esta memória será consultada pelo CLP no decorrer do processamento do programa do usuário.

### COMPARAR COM O PROGRAMA DO USUÁRIO

O CLP ao executar o programa do usuário , após consultar a Memória Imagem das Entradas , atualiza o estado da Memória Imagem das Saídas, de acordo com as instruções definidas pelo usuário em seu programa.

### ATUALIZAR O ESTADO DAS SAÍDAS

O CLP escreve o valor contido na Memória das Saídas , atualizando as interfaces ou módulos de saída. Inicia - se então, um novo ciclo de varredura.

## LINGUAGENS

A linguagem de programação trata-se simplesmente das instruções passadas via software (utilizando um computador ou mesmo diretamente sobre o CLP) para indicar ao equipamento quais funções ele deve realizar em determinadas situações. Existem cinco tipos básicos de linguagem que normalmente são encontradas em controladores programáveis e são padronizadas pela norma IEC 61131-3:

###  LINGUAGENS TEXTUAIS:

### Texto Estruturado (Strutured Text – ST): 

É uma linguagem de alto nível muito poderosa, com raízes em Pascal e “C”. Contém todos os elementos essências de uma linguagem de programação moderna, incluindo condicionais (IF-THEN-ELSE e CASE OF) e iterações (FOR, WHILE e REPEAT).
[Exemplo:](https://imgur.com/41il89O)

 


###  Lista de Instruções (Instruction List – IL)

Consiste de uma sequência de comandos padronizados correspondentes a funções. Assemelha-se a linguagem Assembler. O programa representado pela linguagem descritiva “Se as entradas E00 e E01 estiverem ligadas, então ligar saída S80” Pode ser representado em lista de instruções por:
 [Exemplo 2](https://imgur.com/nj3DHaM)


## LINGUAGENS GRÁFICAS:


###  Diagrama Ladder (LD)

A linguagem Ladder é, conforme mencionado anteriormente, a linguagem de programação de PLCs mais comum e a mais difundida, é também conhecida como lógica de diagrama de contatos, pois se assemelha à tradicional notação de diagramas elétricos e de painéis de controle a relés. O mesmo esquema elétrico apresentado no exemplo anterior pode ser representado em diagrama Ladder por:
[Exemplo 3](https://imgur.com/qlyCO5L)
 

### Diagrama Blocos Funcionais (Function Block Diagram – FBD)

O diagrama funcional é uma forma gráfica de representação de instruções ou comandos que devem ser executados. É baseado em blocos funcionais, por exemplo, uma porta AND. Estes blocos são em geral utilizados dentro de lógicas ladder. O programa representado pela linguagem descritiva “Se as entradas E00 e E01 estiverem ligadas, então ligar saída S80” pode ser representado em blocos funcionais por:
 
[Exemplo 4](https://imgur.com/hRnaush)

Dentro dos elementos comuns definidos pela norma  existe o Seqüenciamento Gráfico de Funções ou Sequential Function Chart (SFC). O SFC descreve graficamente o comportamento seqüencial de um programa de controle e é derivado das técnicas de modelagem por Redes de Petri e da norma IEC 848 que define o padrão Grafcet.
O SFC consiste de passos, interligados com blocos de ações e transições. Cada passo representa um estado particular do sistema sendo controlado. Cada elemento ou programa nesta linguagem pode ser programado em qualquer linguagem textual ou gráfica IEC, incluindo-se o próprio SFC quando disponível na ferramenta de programação em questão.
Devido a sua estrutura geral ser mais adequada à representação global de projetos de automação e de programas de grande porte, o SFC funciona também como uma ferramenta de comunicação entre equipes de projetistas, integrando pessoas de diferentes formações, departamentos e países. A figura a seguir exemplifica um trecho de código em SFC:
[Exemplo 4](https://imgur.com/pOb3Jhq)

 


## REFERÊNCIAS 

[1] A Norma IEC 61131, disponível em <https://edisciplinas.usp.br/pluginfile.php/1881421/mod_resource/content/0/Aula2_1131.pdf > acessado em 01 de novembro de 2017.

[2] Introdução aos Controladores Lógicos Programáveis (CLPs), disponível em: < http://www.ejm.com.br/download/Introducao%20CLP.pdf> acessado em 16 de novembro de 2017.  

[3] Controladores Lógicos Programáveis, disponível em <http://www.madeira.ufpr.br/disciplinasivan/AULACLP.pdf>  acessado em 17 de novembro de 2017

