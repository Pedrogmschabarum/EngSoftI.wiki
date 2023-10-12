# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ

# ESCOLA POLITÉCNICA

Sistema de locação de itens de biblioteca

## Equipe (engenheiro e desenvolvedores):

Pedro Guilherme Merisio Schabarum

### Chapecó, 09 de outubro de 2023.

***

# 1. Introdução

## 1.1 Resumo do Projeto

O sistema inicia-se quando o usuário faz a consulta de forma física, ou digitalmente, quando possível, do acervo disponível para empréstimo. Consultado o acervo disponível, o usuário desloca-se para o endereço físico dos itens, realiza a seleção dos mesmo e dirige-se para o local de registro de locação.
Feito os devidos registros, o usuário recebe um comprovante de retirada dos itens, bem como recebe previamente a data para devolução dos mesmos.
Previamente ao término do prazo, deve-se realizar a devolução ou renovação dos itens. Caso não sejam realizadas, deve-se cobrar multa

## 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
Descreve-se aqui uma primeira visão das tecnologias para desenvolvimento do projeto de software.
## 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)
Descreve-se aqui uma primeira visão das tecnologias para operacionalização.
## 1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)
Descreve-se aqui a definição de todas as siglas, abreviações e termos usados.
## 1.5 Perspectiva do produto
### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
Identificam-se aqui os modos requeridos de operação, tais como: Back-End-Front-End, Móvel, Stand-Alone, ...
### 1.5.2 Requisitos de adaptação ao ambiente (Aspectos legais para aderência a legislação, ambiente de operação crítica como indústria, automação, protocolos de comunicação específicos)
Definem-se aqui possíveis requisitos de adaptação do produto aos ambientes particulares onde ele será implantado. Por exemplo, parâmetros e métodos de configuração requeridos para ambientes específicos devem ser descritos aqui.
Número de ordem Requisito Detalhes 1 Configuração de ticket de venda e da Nota Fiscal Eletrônica Configuração dos campos de formulário com interface responsiva.
## 1.6 Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)
Identificam-se aqui as principais funções que o produto desempenhará, descrevendo de forma sintética o objetivo de cada uma.
Mais exemplos: Funções Básicas do sistema: R1.1 – Controle de materiais: monitoramento dos ingredientes e materiais necessários para a produção de alimentos, garantindo a qualidade dos produtos em estreita colaboração com os fornecedores. R1.2 – Garantia de qualidade e eficiência dos produtos finais: monitoramento do processo de produção e garantia de que todos os ingredientes e materiais estejam dentro dos padrões exigidos. R1.3 – Compra, armazenamento e controle de materiais: compras de materiais e ingredientes e gerenciar o armazenamento e controle deles. R1.4 – Produzir Alimentos: coordenar a utilização dos ingredientes e materiais no processo de fabricação dos alimentos. R1.5 – Controlar a produção com otimização do uso de materiais: trabalhar com os líderes de cada linha de produção para planejar e otimizar a utilização dos materiais. R1.6 – Controlar entrega de produtos e preferência de clientes: coordenar a entrega dos produtos acabados aos clientes, manter um registro de todas as vendas realizadas e fornecer informações sobre a demanda do mercado e as preferências dos clientes. R1.7 - Negociação com fornecedores: negociar os melhores preços com fornecedores para reduzir os custos de produção. R1.8 - Conformidade com normas de segurança alimentar e regulamentações governamentais: garantir que a produção esteja em conformidade com as normas de segurança alimentar e regulamentações governamentais. R1.9 - Planejamento de compras futuras: planejar futuras compras de ingredientes e materiais com base nas informações sobre a demanda do mercado e as preferências dos clientes.
## 1.7 Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)
Descrevem-se aqui as principais características dos grupos de usuários esperados para o produto, tais como cargo ou função, permissão de acesso, frequência de uso, nível de instrução, proficiência no processo de negócio e proficiência em informática.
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

