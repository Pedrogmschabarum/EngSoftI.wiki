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
> Bibliotecas interessadas em digitalizar seu acervo e modernizar o processo de locação de itens

* Objetivos
>1. Otimazação de tempo no processo de consulta e localização dos itens do acervo, bem como o processo de locação;
>2. Melhor controle de acervo e prazos de devolução;
>3. Possibilidade de aplicação de multa;

## 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)

> Uma combinação de linguagens de front-end e banco de dados para desenvolver aplicação web.

## 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)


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
* R1.3 Acompanhar estatus do item (locado ou não);
* R1.4 Efetuar reserva de item;
* R1.5 Efetuar renovação de itens locado;
* R1.6 Registrar multa por atraso de devolução;
* R1.7 Cadastrar usuário;

## 1.7 Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)

<table border ="1">
<tr>
<td> Usuários</td>
<td> Descrição</td>
</tr>
<tr>
<td> Cliente</td>
<td> Os usuários finais que acessam o sistema para consulta de acervo. Terão acesso a funcionalidades específicas do sistema, como consulta de acervo, reserva e renonação, além de terem acesso à informações do estado atual do item (reservado ou não), quantos dias faltam para a devolução e o valor da multa. Podem variar em nível de instrução.</td>
<tr>
<td> Bibliotecários (as)</td>
<td> Os funcionários responsáveis por realizar processo de cadastro de usuário, registro de locação e devolução ecobrança de multa. Terão acesso a funcionalidades adicionais, como cadastrar usuário, registrar locação e devolução, efetuar a cobrança de multa e registrá-la. Nível de intrução médio ou equivalente.</td>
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
Descreve-se aqui, de forma detalhada, todas as entradas e saídas do produto.
### 2.1.2 Requisitos para interfaces gráficas de usuário (mokups/wireframes)
Sugere-se, no caso de interfaces gráficas, a inclusão dos seguintes elementos: ● Um esboço do layout gráfico sugerido para a interface; ● Uma descrição dos relacionamentos com outras interfaces; ● Um diagrama de estados/atividades, caso necessário para melhor entender-se o comportamento requerido da interface; ● Uma lista dos campos de dados da interface; ● Uma lista dos comandos da interface; ● BPM;
## 2.2 Requisitos funcionais
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)

`@startuml !theme cloudscape-design top to bottom direction
!define BACKGROUND_COLOR white skinparam backgroundColor BACKGROUND_COLOR
actor Atendente as Atend
actor Caixa as Caixa
actor Cliente as Cli
actor Cozinheiro as Cozin
Atend <|-- Caixa #orange;line:orange;line.bold;text:orange
rectangle "SISTEMA DE COMPRA DE MATERIA PRIMA - SCMP" as Sistema #white;line:black;line.bold;text:black; { usecase "Atender Cliente" as At
usecase "Consultar Cardápio" as Card
usecase "Solicitar Lanche" as Sol
usecase "Pagar" as Pag
usecase "Aguardar Entrega" as Ag
usecase "Enviar Pedido\n à Cozinha" as Env
usecase "Preparar Lanche" as Prep
usecase "Entregar Lanche" as Ent
} Cli -right- Sol #blue;line:blue;line.bold;text:blue Cli -right- Card #blue;line:blue;line.bold;text:blue Cli -right- Pag #blue;line:blue;line.bold;text:blue Cli -right- Ent #blue;line:blue;line.bold;text:blue Cli -right- Ag #blue;line:blue;line.bold;text:blue (At) <|-- (Ent) #orange;line:orange;line.bold;text:orange Atend -- At #blue;line:blue;line.bold;text:blue Caixa -- Pag #blue;line:blue;line.bold;text:blue Caixa -- Env #blue;line:blue;line.bold;text:blue Cozin -left- Prep #blue;line:blue;line.bold;text:blue Cozin -left- Ent #blue;line:blue;line.bold;text:blue
Env ..> Pag #red;line:red;text:red : <>
Prep ..> Env #red;line:red;text:red : <> Ent ..> Prep #red;line:red;text:red : <> Card ..> Sol #red;line:red;text:red : <>
@enduml`
Incluir todos os casos de uso que se pretende implementar em uma liberação. Pode-se incluir ainda: um certo caso de uso e seus relacionamentos, todos os casos de uso para um certo ator.

### 2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)
o Pré-condições para a realização do caso de uso; o Fluxo principal do caso de uso (sucesso), descrito na forma de uma sequência de passos; o Fluxos alternativos do caso de uso; o Descrições mais formais, como diagramas de estado ou de atividade, se a complexidade do caso de uso exigir; o Observações.
## 2.3 Requisitos não-funcionais
### 2.3.1 Requisitos de desempenho (Velocidade de banda, tempo de resposta das interfaces e/ou impressão de relatórios)
Requisitos de desempenho devem ser especificados de forma quantitativa e mensurável.
###2.3.2 Requisitos de dados persistentes (Sistemas de gerenciamento de banco de dados e modelo de persistência)
Descrevem-se aqui estruturas lógicas de dados persistentes (que mantém seu valor após a execução do programa) que sejam usadas pelo produto. Cada estrutura de dados pode ser, por exemplo, um arquivo convencional ou uma tabela em um banco de dados. INCLUIR AQUI O MODELO DE BANCO DE DADOS
### 2.3.3 Restrições ao desenho
Restrições de projeto impostas por padrões externos, com influência da legislação, tipo legislação fiscal municipal, estadual e federal.
### 2.3.4 Atributos de Qualidade
Indica os atributos de qualidade, seguindo as características e subcaracterísticas recomendadas pela norma ISO-9126, ou mais atual.
## 2.4 Objetos/Classes
### 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio (Classes, Associações, nomes das associações, Multiplicidades e Atributos)
### 2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e Operações) de Casos de Uso (denotando as mensagens entre os objetos do domínio para atender ao Caso de Uso).
### 2.4.3 Contratos (das Operações do DSS)
### 2.4.4 Classes de Implementação - Diagrama de Classes (Classes, Associações, nomes das associações, Multiplicidades, Atributos e Métodos). Atribuição de responsabilidades com GRASP (General Responsibility Assignment Software Patterns) que são um conjunto de princípios e diretrizes para atribuição de responsabilidades em projetos de software orientados a objetos.

# 3 Análise de UCP
As tabelas de escopo de valor do produto e tempo de desenvolvimento com Use Case Points - UCP. (COCOMO, Planning Poker e APF).

Referências:
IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications.
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes — Requirements engineering
OBSERVAÇÃO: Os itens deste modelo de especificação, recomendado pela IEEE, poderão ser complementados com novos itens caso sejam justificáveis.  INTRODUÇÃO A FERRAMENTA DE GERÊNCIA DE CONFIGURAÇÃO PARA ENGENHARIA DE SOFTWARE

