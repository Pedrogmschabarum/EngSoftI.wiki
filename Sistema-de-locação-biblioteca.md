<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td>
<img src=https://github.com/radamesp7/UnoEngenharia-I-2023/blob/main/BRASAO_UNO_AZUL.png align=right
width="70"
height="85"/>
</td>
</tr>
<tr>
</tbody>

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ

# ESCOLA POLITÉCNICA

Sistema de locação de itens de biblioteca

## Equipe (engenheiro e desenvolvedores):

Pedro Guilherme Merisio Schabarum

### Chapecó, 09 de outubro de 2023.

***

# 1. Introdução

## 1.1 Resumo do Projeto

* Visão Geral
> Criar sistema de empréstimos de itens a ser usado em bibliotecas;

* Clientes
> Bibliotecas interessadas em digitalizar seu acervo e modernizar o processo de locação de itens;

* Objetivos
>1. Otimização de tempo no processo de consulta e localização dos itens do acervo, bem como o processo de locação;
>2. Melhor controle de acervo e prazos de devolução;
>3. Possibilidade de aplicação de multa;

## 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)

> Visual Studio Code: desenvolvimento de front-end;
> JavaScript: interações com o usuário;
> SQL Developer: banco de dados;

## 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)

> O usuário da biblioteca poderá acessar o sistema por meio de um equipamento conectado a internet;

## 1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)
Descreve-se aqui a definição de todas as siglas, abreviações e termos usados.
## 1.5 Perspectiva do produto

### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)

**Modo de operação baseado em interface gráfica de usuário (GUI):** o sistema é acessado por meio de uma interface gráfica interativa, como botões, menus e janelas. Exemplo: consultar acervo disponível, fazer reservas e efetuar renovações.

**Modo de operação baseado em navegador web:** o sistema é acessado por meio de um navegador web em um dispositivo conectado à internet. Os usuários interagem com o sistema por meio de uma interface web. Exemplo: o sistema do acervo é acessado por meio de um site, onde os usuários podem fazer consultas, reservas e renovações.

### 1.5.2 Requisitos de adaptação ao ambiente (Aspectos legais para aderência a legislação, ambiente de operação crítica como indústria, automação, protocolos de comunicação específicos)

## 1.6 Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)

Funções Básicas do sistema: 
* R1.1 Melhorar o controle de acervo;
* R1.2 Realizar consultas ao acervo à distância;
* R1.3 Acompanhar status do item (locado ou não);
* R1.4 Efetuar reserva de item;
* R1.5 Efetuar renovação de itens locado;
* R1.6 Registrar multa por atraso de devolução;
* R1.7 Cadastrar usuário;
* R1.8 Registrar empréstimo de itens do acervo;

## 1.7 Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)

<table border ="1">
<tr>
<td> Usuários</td>
<td> Descrição</td>
</tr>
<tr>
<td> Cliente</td>
<td> Os usuários finais que acessam o sistema para consulta de acervo. Terão acesso a funcionalidades específicas do sistema, como consulta de acervo, reserva e renovação, além de terem acesso à informações do estado atual do item (reservado ou não), quantos dias faltam para a devolução e o valor da multa. Podem variar em nível de instrução.</td>
<tr>
<td> Bibliotecários (as)</td>
<td> Os funcionários responsáveis por realizar processo de cadastro de usuário, registro de locação e devolução e cobrança de multa. Terão acesso a funcionalidades adicionais, como cadastrar usuário, registrar locação e devolução, efetuar a cobrança de multa e registrá-la. Nível de instrução médio ou equivalente.</td>
</tr>
</tr>
</table>

## 1.8 Restrições (Lei Geral de proteção de dados, etc...)
Descrevem-se aqui aspectos técnicos e gerenciais que possam limitar as opções dos desenvolvedores, tais como restrições legais.
## 1.9 Hipóteses de trabalho (Sistema operacional, versão de ferramentas de software, licenças de bibliotecas e de sub-sistemas)
Descrevem-se aqui fatores que não são restrições limitativas do desempenho, como na subseção anterior, mas fatores cuja alteração requer modificações na ER, como, por exemplo, versão a ser utilizada do ambiente operacional ou plataforma de desenvolvimento.

# 2 Requisitos específicos

## 2.1 Interfaces externas

### 2.1.1 Visão geral (Tipos de interface, relatórios, gráficos, dashboards)

### 2.1.2 Requisitos para interfaces gráficas de usuário (mokups/wireframes)

## 2.2 Requisitos funcionais
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)

<table style=&quot;border-collapse: collapse; width: 100%; color: #000080;>
<thead style=&quot;width: 25%; border: 2px solid black;>
<th style=&quot;width: 25%; border: 2px solid black;>
Diagrama de Casos de Uso
</th>
</thead>
<tr>
<td colspan=&quot;2&quot; class=&quot;bold-title>
<b>DESCRIÇÃO TEXTUAL DOS CASOS DE USO (Ver: 1.1.1 Descrição
Textual.)</b>
O sistema inicia-se quando o usuário faz a consulta de forma física, ou digitalmente, quando possível, do acervo disponível para empréstimo. Consultado o acervo disponível, o usuário desloca-se para o endereço físico dos itens, realiza a seleção dos mesmo e dirige-se para o local de registro de locação. Feito os devidos registros, o usuário recebe um comprovante de retirada dos itens, bem como recebe previamente a data para devolução dos mesmos. Previamente ao término do prazo, deve-se realizar a devolução ou renovação dos itens. Caso não sejam realizadas, deve-se cobrar multa
</td>
</tr>
<tr>
<td style=&quot;width: 25%; border: 2px solid black;>
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/principal%20uml.png?raw=true align=middle>
</td>
</tr>

<tr>
<td style=&quot;width: 25%; border: 2px solid black;>
@startuml <br>
!theme cloudscape-design <br>
top to bottom direction <br>
!define BACKGROUND_COLOR white <br>
skinparam backgroundColor BACKGROUND_COLOR <br>
actor Usuário as user <br>
actor Bibliotecário as Bibl <br>
rectangle "Sistema de locação de itens - SiLi" as Sistema #white;line:black;line.bold;text:black; {  <br>
usecase "Consultar acervo" as cs <br>
usecase "Localizar itens" as loc <br>
usecase "Levar itens ao balção" as lev <br>
usecase "Registrar empréstimo" as reg <br>
usecase "Emitir recibo"  as em <br>
usecase "Renovar empréstimo" as rev <br>
usecase "Multar" as mult <br>
usecase "Devolver itens" as dev <br>
 <br>
} <br>
user -right-- cs #blue;line:blue;line.bold;text:blue <br>
user -right- loc #blue;line:blue;line.bold;text:blue <br>
user -right- dev #blue;line:blue;line.bold;text:blue <br>
user -right- lev #blue;line:blue;line.bold;text:blue <br>
Bibl -left- reg  #blue;line:blue;line.bold;text:blue <br>
Bibl -left- dev  #blue;line:blue;line.bold;text:blue <br>
loc ..> cs #red;line:red;text:red : <Extend> <br>
lev ..> loc  #red;line:red;text:red : <Extend> <br>
reg ..> lev  #red;line:red;text:red : <Extend> <br>
dev ..> reg  #red;line:red;text:red : <Include> <br>
em ..> reg  #red;line:red;text:red : <Include> <br>
mult ..> reg  #red;line:red;text:red : <Extend> <br>
rev ..> reg  #red;line:red;text:red : <Extend> <br>
user ..> rev #blue;line:blue;text:blue <br>
user ..> mult #blue;line:blue;text:blue <br>
Bibl ..> rev #blue;line:blue;text:blue <br>
Bibl ..> mult #blue;line:blue;text:blue <br>
@enduml <br>
</td>
</tbody>
</table> 

### 2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)

### 2.2.2.1 Caso de uso expandido "Consultar acervo":

Caso de Uso: Consultar acervo.
Atores: Usuário.
Propósito: Consultar disponibilidade e localização de item para locar.
Descrição: O usuário acessa a plataforma da biblioteca, afim de consultar disponibilidade de item para locação.
Tipo: Primário, essencial.
Referência (as funções básicas): R1.1, R1.2, R1.3, R1.4

Sequências típicas de eventos:

<table border ="1">
<tr>
<td> Ação do ator</td>
<td> Resposta do sistema</td>
</tr>
<tr>
<td> 1 Consultar acervo</td>
<td> </td>
<tr>
<td> 2 selecionar parâmetros de busca</td>
<td> 3 retornar pesquisa</td>
</tr>
<tr>
<td> 4 consultar dados do item desejado</td>
<td> </td>
</tr>
<tr>
<td> 5 fazer reserva</td>
<td> 6 emitir recibo de reserva</td>
</tr>
<tr>
<td colspan="2"> Exceções </td>
</tr>
<tr>
<td> Nos passos 2 e 4 o usuário desiste da locação</td>
<td> </td>
</tr>
<tr>
<td> No passo 5 o usuário não pode realizar a locação devido a pendências anteriores</td>
<td> </td>
</tr>
</tr>
</table>

### 2.2.2.2 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Consultar acervo, Item 2.2.2.1:

<table style="border-collapse: collapse; width: 100%; color: #000080;">
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/consulta%20acervo%20caso%20de%20uso%20expandido.png?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 25%; border: 2px solid black;">
@startuml
!theme cloudscape-design <br>
<style> <br>
activityDiagram { <br>
FontName arial <br>
FontSize 18 <br>
diamond { <br>
BackgroundColor #007FFF <br>
FontColor White <br>
FontName arial <br>
FontSize 25 <br>
} <br>
arrow { <br>
FontColor #FF0000 <br>
FontName arial <br>
FontSize 15 <br>
} <br>
partition { <br>
FontSize 25 <br>
RoundCorner 10 <br>
BackgroundColor #F8F8FF <br>
} <br>
note { <br>
FontColor #000000 <br>
LineColor #20B2AA <br>
BackgroundColor transparent <br>
} <br>
} <br>
document { <br>
LineColor #000000 <br>
RoundCorner 30 <br>
} <br>
</style> <br>
' --- Diagrama de Atividades --- <br>
|Cliente(ator)| <br>
start <br>
partition SCL-SCMP{ <br>
:1 - Consultar acervo; <br>
:2 - Selecionar parâmetros de busca; <br>
|Sistema| <br>
:3 - Retornar pesquisa; <br>
|Cliente(ator)| <br>
:4 4 consultar dados do item desejado; <br>
if (item locado?) then ([Sim]) <br>
|Cliente(ator)| <br>
:5 Fazer reserva; <br>
|Sistema| <br>
:6 - Fornecer recibo de reserva; <br>
else ([Não]) <br>
|Cliente(ator)| <br>
stop <br>
note right: Localizar item fisicamente; <br>
endif <br>
} <br>
|Cliente(ator)| <br>
stop <br>
@enduml <br>
</td>
</tr>
</table>

### 2.2.2.3 Caso de uso expandido "Reservar item":

Caso de Uso: Reservar item.
Atores: Usuário.
Propósito: Realizar reserva de item.
Descrição: O usuário acessa a plataforma da biblioteca, afim de reservar item locado.
Tipo: Primário, essencial.
Referência (as funções básicas): R1.4

Sequências típicas de eventos:

<table border ="1">
<tr>
<td> Ação do ator</td>
<td> Resposta do sistema</td>
</tr>
<tr>
<td> 1 Reservar item</td>
<td> </td>
<tr>
<td> </td>
<td> 2 Emitir recibo de reserva</td>
</tr>
<tr>
<td> </td>
<td> 3 Bloquear renovação do item</td>
</tr>
<tr>
<td> </td>
<td> 4 Bloquear reserva e locação por terceiros</td>
</tr>
<tr>
<td> </td>
<td> 5 Notificar quando o item estivar disponível</td>
</tr>
<tr>
<td colspan="2"> Exceções </td>
</tr>
<tr>
<td> No 1 o usuário é impedido de reservar itens por conta de pendências</td>
<td> </td>
</tr>
<tr>
<td> No passo 5 o usuário desiste de locar o item</td>
<td> </td>
</tr>
</tr>
</table>

### 2.2.2.4 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Reservar item, Item 2.2.2.3:

<table style="border-collapse: collapse; width: 100%; color: #000080;">
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/reserva%20caso%20de%20uso%20expandido.png?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 25%; border: 2px solid black;">
@startuml <br>
!theme cloudscape-design <br>
<style> <br>
activityDiagram { <br>
FontName arial <br>
FontSize 16 <br>
diamond { <br>
BackgroundColor #007FFF <br>
FontColor White <br>
FontName arial <br>
FontSize 16 <br>
} <br>
arrow { <br>
FontColor #FF0000 <br>
FontName arial <br>
FontSize 15 <br>
} <br>
partition { <br>
FontSize 25 <br>
RoundCorner 10 <br>
BackgroundColor #F8F8FF <br>
} <br>
note { <br>
FontColor #000000 <br>
LineColor #20B2AA <br>
BackgroundColor transparent <br>
} <br>
} <br>
document { <br>
LineColor #000000 <br>
RoundCorner 30 <br>
} <br>
</style> <br>
' --- Diagrama de Atividades --- <br>
|Cliente(ator)| <br>
start <br>
partition SCL-SCMP{ <br>
:1 - Reservar item; <br>
if (Usário possui pendências?) then ([Não]) <br>
:2 - Emitir recibo de reserva; <br>
|Sistema| <br>
:3 - Bloquear renovação do item; <br>
:4 - Bloquear reserva e locação por terceiros; <br>
:5 - Notificar quando o item estiver disponível; <br>
else ([Sim]) <br>
|Cliente(ator)| <br>
stop <br>
note right: Se dirigir ao balcão de atendimento para \nregularização de pendências; <br>
endif <br>
} <br>
|Sistema| <br>
stop <br>
@enduml <br>
</td>
</tr>
</table>

### 2.2.2.5 Caso de uso expandido "Registrar empréstimo":

Caso de Uso: Registrar empréstimo.
Atores: Usuário e bibliotecário(a).
Propósito: Realizar registro de empréstimo de item.
Descrição: O  usuário se dirige ao balcão de atendimento para realizar registro de empréstimo.
Tipo: Primário, essencial.
Referência (as funções básicas): R1.2, R1.6, R1.7, R1.8

Sequências típicas de eventos:

<table border ="1">
<tr>
<td> Ação do usuário</td>
<td> Ação do(a) bibliotecário(a)</td>
<td> Resposta do sistema</td>
</tr>
<tr>
<td> 1 Levar itens ao balcão de atendimento</td>
<td> </td>
<td> </td>
<tr>
<td> </td>
<td> 2 Solicitar credenciais do usuário</td>
<td> </td>
</tr>
<tr>
<td> </td>
<td> </td>
<td> 3 Verificar se o usuário possui pendências e/ou atingiu limite máximos de itens locados</td>
</tr>
<tr>
<td> </td>
<td> 4 Fazer os devidos apontamentos para registrar empréstimos</td>
<td> </td>
</tr>
<tr>
<td> 5 Inserir senha para confirmação do empréstimo</td>
<td> </td>
<td> </td>
</tr>
<tr>
<td> </td>
<td> </td>
<td> 6 Emitir recibo de empréstimo</td>
</tr>
<tr>
<td colspan="3"> Exceções </td>
</tr>
<tr>
<td colspan="3"> O usuário pode desistir a qualquer momento de realizar o empréstimo</td>
</tr>
<tr>
<td colspan="3"> O usuário pode possuir pendências ou ter atingido o número máximo de empréstimos simultâneos, impedindo novos empréstimo</td>
</tr>
<tr>
<td colspan="3"> Nos passos 2 e 5 o usuário pode esquecer-se de suas credenciais </td>
</tr>


</table>

### 2.2.2.6 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Registrar empréstimo, Item 2.2.2.5:

<table style="border-collapse: collapse; width: 100%; color: #000080;">
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/empr%C3%A9stimo%20caso%20de%20uso%20expandido.png?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 25%; border: 2px solid black;">
@startuml <br>
!theme cloudscape-design <br>
<style> <br>
activityDiagram { <br>
FontName arial <br>
FontSize 16 <br>
diamond { <br>
BackgroundColor #007FFF <br>
FontColor White <br>
FontName arial <br>
FontSize 18 <br>
} <br>
arrow { <br>
FontColor #FF0000 <br>
FontName arial <br>
FontSize 16 <br>
} <br>
partition { <br>
FontSize 25 <br>
RoundCorner 10 <br>
BackgroundColor #F8F8FF <br>
} <br>
note { <br>
FontColor #000000 <br>
LineColor #20B2AA <br>
BackgroundColor transparent <br>
} <br>
} <br>
document { <br>
LineColor #000000 <br>
RoundCorner 30 <br>
} <br>
</style> <br>
' --- Diagrama de Atividades --- <br>
|Cliente| <br>
start <br>
partition SCL-SCMP{ <br>
:1 - Levar itens ao balcão; <br>
|Bibliotecário(a)| <br>
:2 - Solicitar credenciais do usuário; <br>
|Sistema| <br>
:3 - Verificar se o usuário possui pendências e/ou \natingiu limite máximos de itens locados; <br>
if(usuário possui pendências?) then([Não]) <br>
|Bibliotecário(a)| <br>
:4 - Fazer os devidos apontamentos \npara registrar empréstimos; <br>
|Cliente| <br>
:5 - Inserir senha para confirmação do empréstimo; <br>
|Sistema| <br>
:6 - Emitir recibo de empréstimo; <br>
else ([Sim]) <br>
|Cliente| <br>
stop <br>
note right: Regularizar pendências; <br>
endif <br>
} <br>
|Sistema| <br>
stop <br>
@enduml <br>
</td>
</tr>
</table>


## 2.3 Requisitos não-funcionais

### 2.3.1 Requisitos de desempenho (Velocidade de banda, tempo de resposta das interfaces e/ou impressão de relatórios)

### 2.3.2 Requisitos de dados persistentes (Sistemas de gerenciamento de banco de dados e modelo de persistência)

### 2.3.3 Restrições ao desenho

### 2.3.4 Atributos de Qualidade

## 2.4 Objetos/Classes

### 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio (Classes, Associações, nomes das associações, Multiplicidades e Atributos)

<table style="border-collapse: collapse; width: 100%; color: #000080;">
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Diagrama%20de%20classes.png?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 25%; border: 2px solid black;">
@startuml<br>
!theme plain<br>
<br>
skinparam nodesep 80<br>
skinparam ranksep 80<br>
<br>
skin rose<br>
<br>
title Diagrama de Classes<br>
<br>
skinparam componentStyle uml2<br>
<br>
class Item {<br>
Nome : string<br>
especificações : string<br>
Código_de_registro : string<br>
Código_do_endereço_físico : string<br>
}<br>

class Usuário{<br>
Nome : string<br>
Idade : int<br>
Código_de_cadastro : string<br>
Lista_de_itens_locados<br>
Histórico_de_locação<br>
}<br>

class Bibliotecária{<br>
Nome : string<br>
Idade : int<br>
Código_de_cadastro : string<br>
}<br>

class Sistema{<br>
Acervo<br>
Lista_de_usuários<br>
Lista_de_bibliotecários<br>
}<br>
<br>
Item "0..10"-left- "0..2"Usuário<br>
Bibliotecária "0..*"-right- "0..*"Usuário<br>
Bibliotecária "0..*"-left- "0..*"Item<br>
Bibliotecária "*"-down- "1"Sistema<br>
Usuário "*"-down- "1"Sistema<br>
Item "*"-down- "1" Sistema<br>
@enduml<br>
</td>
</tr>
</table>

### 2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e Operações) de Casos de Uso (denotando as mensagens entre os objetos do domínio para atender ao Caso de Uso).

### 2.4.3 Contratos (das Operações do DSS)

### 2.4.4 Classes de Implementação - Diagrama de Classes (Classes, Associações, nomes das associações, Multiplicidades, Atributos e Métodos). 

# 3 Análise de UCP
As tabelas de escopo de valor do produto e tempo de desenvolvimento com Use Case Points - UCP. (COCOMO, Planning Poker e APF).

<table>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0001.jpg?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0002.jpg?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0003.jpg?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0004.jpg?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0005.jpg?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0006.jpg?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0007.jpg?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0008.jpg?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0009.jpg?raw=true align=center>
</td>
</tr>
<tr>
<td style"width: 10%; border: 2px solid black;">
<img src=https://github.com/Pedrogmschabarum/EngSoftI/blob/main/Tabela%20de%20custo%20-%20imagem/tabela%20de%20custo_page-0010.jpg?raw=true align=center>
</td>
</tr>
</table>

Referências:
IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications.
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes — Requirements engineering
OBSERVAÇÃO: Os itens deste modelo de especificação, recomendado pela IEEE, poderão ser complementados com novos itens caso sejam justificáveis.  INTRODUÇÃO A FERRAMENTA DE GERÊNCIA DE CONFIGURAÇÃO PARA ENGENHARIA DE SOFTWARE

