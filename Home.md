 # UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ -
 # UNOCHAPECÓ
 # ESCOLA POLITÉCNICA


 ## Engenharia de Sóftware







Equipe (engenheiro e desenvolvedores):


Gabriel Adolf Worm


Chapecó, 04 de outubro de 2023

# 1 - Introdução 
## 1.1 Resumo do Projeto (Descrição textual)

### *Visão Geral:*
O diagrama mostra um sistema de mercado. Esse mercado é onde ocorrem atividades relacionadas a produtos e clientes. Os atores principais envolvidos são "Cliente" (C), "Caixa" (Ca), "Funcionário" (F) e "Gerente" (G). Cada um desses atores tem um papel específico dentro do mercado.

### *Clientes:*
Os clientes são representados pelo ator "Cliente" (C). Eles têm várias interações dentro do mercado, que são representadas por casos de uso identificados como:
1. **Pesquisar Produtos:** Os clientes podem pesquisar produtos dentro do mercado para encontrar o que desejam comprar.
2. **Adicionar ao Carrinho:** Eles podem selecionar produtos e adicioná-los aos carrinhos de compras.
3. **Realizar Pagamento:** Para concluir a compra, os clientes realizam o pagamento dos produtos selecionados.

### *Objetivos:*
Os principais objetivos dos clientes no mercado são encontrar produtos desejados, adicioná-los ao carrinho e concluir a compra com sucesso. Esses objetivos são refletidos nos casos de uso mencionados anteriormente.

### *Funções:*
Além dos clientes, há outros atores desempenhando funções importantes no mercado:
- **Caixa** (Ca): Os caixas têm a função de processar o pagamento dos produtos selecionados pelos clientes.
- **Funcionário** (F): Os funcionários são responsáveis pelo gerenciamento do estoque de produtos e desempenham outras tarefas relacionadas ao funcionamento do mercado.
- **Gerente** (G): Os gerentes supervisionam o mercado em geral e têm a responsabilidade de gerenciar o estoque de produtos.

## 1.2 Plataforma de Desenvolvimento:
A plataforma de desenvolvimento é o ambiente no qual o sistema POST é projetado, desenvolvido e testado. Isso inclui as ferramentas de software, linguagens de programação e hardware utilizados para criar o sistema. As principais características da plataforma de desenvolvimento podem incluir:

Linguagem de Programação: O sistema POST pode ser desenvolvido em linguagens de programação comuns, como Java, C#, Python, ou até mesmo em linguagens específicas para sistemas de ponto de venda.

Ferramentas de Desenvolvimento: Para desenvolver o sistema, os desenvolvedores podem utilizar ferramentas de desenvolvimento integrado (IDEs) como Visual Studio, Eclipse ou outras, dependendo da linguagem escolhida.

Banco de Dados: Um sistema POST geralmente requer um banco de dados para armazenar informações de produtos, vendas e transações. O desenvolvimento pode envolver o uso de sistemas de gerenciamento de banco de dados (SGBDs) como MySQL, PostgreSQL ou Microsoft SQL Server.

Plataforma de Hardware: O hardware usado para o desenvolvimento pode variar, mas os desenvolvedores geralmente usam computadores pessoais ou estações de trabalho poderosas para criar e testar o software.

## 1.3 Plataforma de Operação:
A plataforma de operação é o ambiente no qual o sistema POST é executado e usado no dia a dia. Isso inclui o hardware, sistema operacional e outros componentes necessários para que o sistema funcione corretamente. Algumas características da plataforma de operação podem ser:

Hardware de Terminal de Ponto de Venda: Isso inclui o hardware específico, como leitores de código de barras, impressoras de recibos, telas sensíveis ao toque e qualquer dispositivo de entrada ou saída necessário para as operações de vendas.

Sistema Operacional: O sistema POST pode ser executado em sistemas operacionais dedicados, como Windows POSReady, Linux ou sistemas operacionais embutidos, dependendo das necessidades do estabelecimento.

Conexões de Rede: Para sistemas POST em ambientes de varejo, a conectividade de rede é essencial para processar pagamentos e manter registros atualizados. Isso pode envolver conexões com a Internet ou redes locais.

## 1.4 Definição de Siglas:

POST: Point of Sale Terminal (Terminal de Ponto de Venda) - Refere-se ao sistema automatizado utilizado para processar transações de vendas em estabelecimentos comerciais.

IDE: Integrated Development Environment (Ambiente de Desenvolvimento Integrado) - Uma ferramenta de software que ajuda os desenvolvedores a criar, depurar e testar código de forma eficiente.

SGBD: Sistema de Gerenciamento de Banco de Dados - Um software que gerencia o armazenamento, organização e recuperação de dados em um banco de dados.

### 1.5.1: Front-end e Back-end

## 1.6: Funções Básicas:

Registrar Produtos (R1.1): O sistema deve permitir que os vendedores registrem os produtos selecionados pelos clientes, incluindo a quantidade e o preço de cada item.

Calcular Total (R1.2): O sistema deve calcular o total da compra com base nos produtos registrados, aplicando os preços corretos e considerando quaisquer descontos ou impostos aplicáveis.

Processar Pagamentos (R1.3): O sistema deve facilitar o pagamento das compras, aceitando diferentes métodos de pagamento, como dinheiro, cartão de crédito, débito ou outras formas de pagamento eletrônico.

Emitir Recibos (R1.4): Após o pagamento, o sistema deve gerar um recibo para o cliente, fornecendo detalhes da compra, incluindo itens, preços, impostos e informações de pagamento.

Funções Adicionais:
5. Gerenciar Estoque (R2.1): O sistema deve atualizar automaticamente o estoque de produtos, subtraindo a quantidade vendida e fornecendo alertas quando os níveis de estoque estiverem baixos.

Relatórios de Vendas (R2.2): O sistema deve gerar relatórios detalhados de vendas, permitindo que os gerentes analisem o desempenho das vendas, identifiquem tendências e tomem decisões informadas.

Segurança de Dados (R3.1): O sistema deve garantir a segurança dos dados sensíveis, como informações de pagamento dos clientes, protegendo-os contra acesso não autorizado e possíveis ameaças.

Interface de Usuário Amigável (R3.2): O sistema deve ter uma interface de usuário intuitiva e amigável para os vendedores, minimizando erros e facilitando o processo de venda.

## 1.7: 
Vendedores/Caixas:

> Cargo ou Função: Vendedores ou caixas de estabelecimentos comerciais.
> Permissão de Acesso: Acesso total às funções de venda e registro de produtos.
> Frequência de Uso: Uso diário ou frequente, dependendo do turno de trabalho.
> Nível de Instrução: Pode variar de ensino médio a graduação, com ênfase em treinamento específico para o sistema POST.
> Proficiência no Processo de Negócio: Deve ser altamente proficiente nas operações de vendas e no conhecimento dos produtos vendidos.
> Proficiência em Informática: Geralmente, deve ter um nível básico a intermediário de proficiência em informática para operar o sistema POST.

Gerentes de Estabelecimento:

> Cargo ou Função: Gerentes ou supervisores do estabelecimento comercial.
> Permissão de Acesso: Acesso total ao sistema, incluindo relatórios e funções administrativas.
> Frequência de Uso: Uso regular para monitoramento das operações.
> Nível de Instrução: Pode variar de graduação a níveis mais elevados, dependendo da complexidade da gestão.
> Proficiência no Processo de Negócio: Deve ter um profundo conhecimento do funcionamento do negócio e das operações de vendas.
> Proficiência em Informática: Pode variar de intermediário a avançado, pois os gerentes podem precisar analisar dados e gerar relatórios.

Clientes:

> Cargo ou Função: Clientes que frequentam o estabelecimento para fazer compras.
> Permissão de Acesso: Não têm acesso ao sistema, mas interagem com ele por meio dos vendedores/caixas.
> Frequência de Uso: Uso ocasional durante as compras.
> Nível de Instrução: Variado, dependendo do público-alvo do estabelecimento.
> Proficiência no Processo de Negócio: Não é necessário conhecimento profundo do processo de vendas, mas deve ser capaz de fazer escolhas de 
> compra.
> Proficiência em Informática: Varia amplamente, mas não é um requisito, pois os clientes não operam o sistema.

Técnicos de Suporte (Opcional):

> Cargo ou Função: Equipe de suporte técnico responsável por manter e solucionar problemas do sistema POST.
> Permissão de Acesso: Acesso total para manutenção e solução de problemas.
> Frequência de Uso: Uso conforme necessário para suporte técnico.
> Nível de Instrução: Geralmente, devem ter níveis mais elevados de instrução e treinamento em TI.
> Proficiência no Processo de Negócio: Deve ter conhecimento suficiente do sistema e das operações de vendas para solucionar problemas.
> Proficiência em Informática: Deve ter proficiência avançada em informática e conhecimento técnico específico do sistema POST.

## 2.2.1:
Os clientes vão ao mercado para comprar produtos.
Os caixas passam os produtos dos clientes
Os funcionários cuidam do estoque de produtos e outras tarefas no mercado.
Os gerentes supervisionam o mercado e gerenciam o estoque.
Dentro do mercado, temos algumas coisas que podem ser feitas:
- Os clientes podem procurar produtos
- Eles podem colocar produtos nos carrinhos de compras
- Eles podem pagar pelos produtos
- Funcionários e gerentes podem gerenciar o estoque dos produtos.
@startuml
left to right direction
actor Cliente as C
actor Caixa as Ca
actor Funcionário as F
actor Gerente as G
rectangle Mercado {
usecase "Pesquisar Produtos" as Pesquisar
usecase "Adicionar ao Carrinho" as Adicionar
usecase "Realizar Pagamento" as Pagamento
usecase "Gerenciar Estoque" as Estoque
}
C -- Pesquisar
C -- Adicionar
C -- Pagamento
F -- Estoque
G -- Estoque
Ca -- Pagamento
Ca -- Adicionar
@enduml

<?xml version="1.0" encoding="us-ascii" standalone="no"?><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentStyleType="text/css" height="443px" preserveAspectRatio="none" style="width:352px;height:443px;background:#FFFFFF;" version="1.1" viewBox="0 0 352 443" width="352px" zoomAndPan="magnify"><defs/><g><!--cluster Mercado--><g id="cluster_Mercado"><rect fill="none" height="318" rx="2.5" ry="2.5" style="stroke:#181818;stroke-width:1.0;" width="216" x="130" y="7"/><text fill="#000000" font-family="sans-serif" font-size="14" font-weight="bold" lengthAdjust="spacing" textLength="68" x="204" y="21.9951">Mercado</text></g><g id="elem_Pesquisar"><ellipse cx="238.0368" cy="61.8074" fill="#F1F1F1" rx="87.0368" ry="19.8074" style="stroke:#181818;stroke-width:0.5;"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="135" x="170.5368" y="64.654">Pesquisar Produtos</text></g><g id="elem_Adicionar"><ellipse cx="237.8872" cy="137.7774" fill="#F1F1F1" rx="91.8872" ry="20.7774" style="stroke:#181818;stroke-width:0.5;"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="146" x="164.8872" y="140.6241">Adicionar ao Carrinho</text></g><g id="elem_Pagamento"><ellipse cx="237.9128" cy="213.9826" fill="#F1F1F1" rx="87.9128" ry="19.9826" style="stroke:#181818;stroke-width:0.5;"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="137" x="169.4128" y="216.8292">Realizar Pagamento</text></g><g id="elem_Estoque"><ellipse cx="237.9263" cy="288.7853" fill="#F1F1F1" rx="84.4263" ry="19.2853" style="stroke:#181818;stroke-width:0.5;"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="129" x="173.305" y="291.6739">Gerenciar Estoque</text></g><!--entity C--><g id="elem_C"><ellipse cx="46" cy="37.5" fill="#F1F1F1" rx="8" ry="8" style="stroke:#181818;stroke-width:0.5;"/><path d="M46,45.5 L46,72.5 M33,53.5 L59,53.5 M46,72.5 L33,87.5 M46,72.5 L59,87.5 " fill="none" style="stroke:#181818;stroke-width:0.5;"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="48" x="22" y="101.9951">Cliente</text></g><!--entity Ca--><g id="elem_Ca"><ellipse cx="46" cy="148.5" fill="#F1F1F1" rx="8" ry="8" style="stroke:#181818;stroke-width:0.5;"/><path d="M46,156.5 L46,183.5 M33,164.5 L59,164.5 M46,183.5 L33,198.5 M46,183.5 L59,198.5 " fill="none" style="stroke:#181818;stroke-width:0.5;"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="36" x="28" y="212.9951">Caixa</text></g><!--entity F--><g id="elem_F"><ellipse cx="46" cy="259.5" fill="#F1F1F1" rx="8" ry="8" style="stroke:#181818;stroke-width:0.5;"/><path d="M46,267.5 L46,294.5 M33,275.5 L59,275.5 M46,294.5 L33,309.5 M46,294.5 L59,309.5 " fill="none" style="stroke:#181818;stroke-width:0.5;"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="80" x="6" y="323.9951">Funcion&#225;rio</text></g><!--entity G--><g id="elem_G"><ellipse cx="46" cy="370.5" fill="#F1F1F1" rx="8" ry="8" style="stroke:#181818;stroke-width:0.5;"/><path d="M46,378.5 L46,405.5 M33,386.5 L59,386.5 M46,405.5 L33,420.5 M46,405.5 L59,420.5 " fill="none" style="stroke:#181818;stroke-width:0.5;"/><text fill="#000000" font-family="sans-serif" font-size="14" lengthAdjust="spacing" textLength="57" x="17.5" y="434.9951">Gerente</text></g><!--link C to Pesquisar--><g id="link_C_Pesquisar"><path d="M70.3,66.39 C90.71,65.85 121.68,65.03 151.41,64.25 " fill="none" id="C-Pesquisar" style="stroke:#181818;stroke-width:1.0;"/></g><!--link C to Adicionar--><g id="link_C_Adicionar"><path d="M70.12,77.41 C84.86,83.9 104.41,92.28 122,99 C142.09,106.68 164.42,114.43 184.03,120.98 " fill="none" id="C-Adicionar" style="stroke:#181818;stroke-width:1.0;"/></g><!--link C to Pagamento--><g id="link_C_Pagamento"><path d="M70.05,99.17 C75.33,106.64 80.89,114.57 86,122 C102.34,145.77 99.05,158.52 122,176 C136.55,187.09 154.5,195.02 171.84,200.68 " fill="none" id="C-Pagamento" style="stroke:#181818;stroke-width:1.0;"/></g><!--link F to Estoque--><g id="link_F_Estoque"><path d="M86.37,289 C105.82,289 130.09,289 153.42,289 " fill="none" id="F-Estoque" style="stroke:#181818;stroke-width:1.0;"/></g><!--link G to Estoque--><g id="link_G_Estoque"><path d="M74.63,383.86 C109.52,363.48 169.39,328.5 205.86,307.19 " fill="none" id="G-Estoque" style="stroke:#181818;stroke-width:1.0;"/></g><!--link Ca to Pagamento--><g id="link_Ca_Pagamento"><path d="M64.2,181.26 C87.95,185.76 132.14,194.13 169.88,201.28 " fill="none" id="Ca-Pagamento" style="stroke:#181818;stroke-width:1.0;"/></g><!--link Ca to Adicionar--><g id="link_Ca_Adicionar"><path d="M64.2,174.38 C87.95,169.38 132.14,160.08 169.88,152.13 " fill="none" id="Ca-Adicionar" style="stroke:#181818;stroke-width:1.0;"/></g><!--SRC=[LOvT2W8n38JVUuhWkuUGnTqdGRn1wCOri3QOjY2AX_4iNios-sDzwqo-cSv8vm11G7cu1EXPoGOMPz06KMX69XS8q4EpMCXtB0REJXkTJP7FMrdoePtzZdG9TyRaOdJ3I70WjTWBF0r0z6JH4soEv6-HFIeSLVeOn6zoSBLhTjTp_Z2nA6c6AhkB57ozrFY9SEH7RiO1hsdInAwgPijcomdU-o2tI0MTt-PbJ0FRRRMgoD-lqtKjRhDSmbqj6lmd9_qh-W80]--></g></svg>

### 2.2.2 Fluxos dos casos de uso (Casos de Uso
### Expandidos e Diagramas de Atividades)
1. **Pré-condições para a Realização do Caso de Uso:**
   - As pré-condições descrevem o estado do sistema que deve ser verdadeiro antes que o caso de uso possa ser executado com sucesso. Essas condições fornecem contexto e garantem que o caso de uso seja executado nas circunstâncias apropriadas. Por exemplo, para o caso de uso "Processar Pagamentos," uma pré-condição pode ser "Carrinho de compras não vazio."

2. **Fluxo Principal do Caso de Uso (Sucesso):**
   - O fluxo principal descreve a sequência de passos que ocorrem quando o caso de uso é executado sem problemas. Ele é uma narrativa detalhada das ações dos atores e do sistema à medida que interagem. Isso ajuda a equipe de desenvolvimento a entender como o sistema deve funcionar em condições ideais.

3. **Fluxos Alternativos do Caso de Uso:**
   - Os fluxos alternativos abordam cenários que divergem do fluxo principal. Isso pode incluir erros, exceções, opções ou caminhos alternativos que os atores podem seguir. A documentação dos fluxos alternativos ajuda a identificar e lidar com situações não ideais que podem surgir durante a execução do caso de uso.

4. **Descrições Mais Formais (se necessário):**
   - Se o caso de uso for complexo e exigir uma explicação mais detalhada, é possível incluir diagramas de estado ou de atividade. Os diagramas de estado são úteis para representar o comportamento interno do sistema em resposta a eventos, enquanto os diagramas de atividade podem ser usados para modelar fluxos de trabalho detalhados.

5. **Observações:**
   - As observações permitem incluir informações adicionais, esclarecimentos ou considerações específicas sobre o caso de uso. Isso pode incluir requisitos não funcionais, informações sobre interfaces de usuário, ou outras notas relevantes.

## 2.3 Requisitos não-funcionais
### 2.3.1 Requisitos de desempenho (Velocidade de banda, tempo
de resposta das interfaces e/ou impressão de relatórios)
Requisitos de desempenho devem ser especificados de forma
quantitativa e mensurável.
### 2.3.2 Requisitos de dados persistentes (Sistemas de
gerenciamento de banco de dados e modelo de
persistência)
Descrevem-se aqui estruturas lógicas de dados persistentes (que
mantém seu valor após a execução do programa) que sejam usadas pelo
produto. Cada estrutura de dados pode ser, por exemplo, um arquivo
convencional ou uma tabela em um banco de dados.
INCLUIR AQUI O MODELO DE BANCO DE DADOS
### 2.3.3 Restrições ao desenho
Restrições de projeto impostas por padrões externos, com
influência da legislação, tipo legislação fiscal municipal, estadual e
federal.
### 2.3.4 Atributos de Qualidade
Indica os atributos de qualidade, seguindo as características e
subcaracterísticas recomendadas pela norma ISO-9126, ou mais atual.

## 2.4 Objetos/Classes
### 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio
(Classes, Associações, nomes das associações,
Multiplicidades e Atributos)
### 2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e
Operações) de Casos de Uso (denotando as mensagens
entre os objetos do domínio para atender ao Caso de Uso).
### 2.4.3 Contratos (das Operações do DSS)
### 2.4.4 Classes de Implementação - Diagrama de Classes (Classes,
Associações, nomes das associações, Multiplicidades,

Atributos e Métodos). Atribuição de responsabilidades com
GRASP (General Responsibility Assignment Software
Patterns) que são um conjunto de princípios e diretrizes para
atribuição de responsabilidades em projetos de software
orientados a objetos.

## 3 Análise de UCP
As tabelas de escopo de valor do produto e tempo de desenvolvimento com Use Case
Points - UCP. (COCOMO, Planning Poker e APF).