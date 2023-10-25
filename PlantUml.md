> # UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ -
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

Cargo ou Função: Vendedores ou caixas de estabelecimentos comerciais.
Permissão de Acesso: Acesso total às funções de venda e registro de produtos.
Frequência de Uso: Uso diário ou frequente, dependendo do turno de trabalho.
Nível de Instrução: Pode variar de ensino médio a graduação, com ênfase em treinamento específico para o sistema POST.
Proficiência no Processo de Negócio: Deve ser altamente proficiente nas operações de vendas e no conhecimento dos produtos vendidos.
Proficiência em Informática: Geralmente, deve ter um nível básico a intermediário de proficiência em informática para operar o sistema POST.

Gerentes de Estabelecimento:

Cargo ou Função: Gerentes ou supervisores do estabelecimento comercial.
Permissão de Acesso: Acesso total ao sistema, incluindo relatórios e funções administrativas.
Frequência de Uso: Uso regular para monitoramento das operações.
Nível de Instrução: Pode variar de graduação a níveis mais elevados, dependendo da complexidade da gestão.
Proficiência no Processo de Negócio: Deve ter um profundo conhecimento do funcionamento do negócio e das operações de vendas.
Proficiência em Informática: Pode variar de intermediário a avançado, pois os gerentes podem precisar analisar dados e gerar relatórios.

Clientes:

Cargo ou Função: Clientes que frequentam o estabelecimento para fazer compras.
Permissão de Acesso: Não têm acesso ao sistema, mas interagem com ele por meio dos vendedores/caixas.
Frequência de Uso: Uso ocasional durante as compras.
Nível de Instrução: Variado, dependendo do público-alvo do estabelecimento.
Proficiência no Processo de Negócio: Não é necessário conhecimento profundo do processo de vendas, mas deve ser capaz de fazer escolhas de compra.
Proficiência em Informática: Varia amplamente, mas não é um requisito, pois os clientes não operam o sistema.

Técnicos de Suporte (Opcional):

Cargo ou Função: Equipe de suporte técnico responsável por manter e solucionar problemas do sistema POST.
Permissão de Acesso: Acesso total para manutenção e solução de problemas.
Frequência de Uso: Uso conforme necessário para suporte técnico.
Nível de Instrução: Geralmente, devem ter níveis mais elevados de instrução e treinamento em TI.
Proficiência no Processo de Negócio: Deve ter conhecimento suficiente do sistema e das operações de vendas para solucionar problemas.
Proficiência em Informática: Deve ter proficiência avançada em informática e conhecimento técnico específico do sistema POST.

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

> # UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ -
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

Cargo ou Função: Vendedores ou caixas de estabelecimentos comerciais.
Permissão de Acesso: Acesso total às funções de venda e registro de produtos.
Frequência de Uso: Uso diário ou frequente, dependendo do turno de trabalho.
Nível de Instrução: Pode variar de ensino médio a graduação, com ênfase em treinamento específico para o sistema POST.
Proficiência no Processo de Negócio: Deve ser altamente proficiente nas operações de vendas e no conhecimento dos produtos vendidos.
Proficiência em Informática: Geralmente, deve ter um nível básico a intermediário de proficiência em informática para operar o sistema POST.

Gerentes de Estabelecimento:

Cargo ou Função: Gerentes ou supervisores do estabelecimento comercial.
Permissão de Acesso: Acesso total ao sistema, incluindo relatórios e funções administrativas.
Frequência de Uso: Uso regular para monitoramento das operações.
Nível de Instrução: Pode variar de graduação a níveis mais elevados, dependendo da complexidade da gestão.
Proficiência no Processo de Negócio: Deve ter um profundo conhecimento do funcionamento do negócio e das operações de vendas.
Proficiência em Informática: Pode variar de intermediário a avançado, pois os gerentes podem precisar analisar dados e gerar relatórios.

Clientes:

Cargo ou Função: Clientes que frequentam o estabelecimento para fazer compras.
Permissão de Acesso: Não têm acesso ao sistema, mas interagem com ele por meio dos vendedores/caixas.
Frequência de Uso: Uso ocasional durante as compras.
Nível de Instrução: Variado, dependendo do público-alvo do estabelecimento.
Proficiência no Processo de Negócio: Não é necessário conhecimento profundo do processo de vendas, mas deve ser capaz de fazer escolhas de compra.
Proficiência em Informática: Varia amplamente, mas não é um requisito, pois os clientes não operam o sistema.

Técnicos de Suporte (Opcional):

Cargo ou Função: Equipe de suporte técnico responsável por manter e solucionar problemas do sistema POST.
Permissão de Acesso: Acesso total para manutenção e solução de problemas.
Frequência de Uso: Uso conforme necessário para suporte técnico.
Nível de Instrução: Geralmente, devem ter níveis mais elevados de instrução e treinamento em TI.
Proficiência no Processo de Negócio: Deve ter conhecimento suficiente do sistema e das operações de vendas para solucionar problemas.
Proficiência em Informática: Deve ter proficiência avançada em informática e conhecimento técnico específico do sistema POST.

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

> # UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ -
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

Cargo ou Função: Vendedores ou caixas de estabelecimentos comerciais.
Permissão de Acesso: Acesso total às funções de venda e registro de produtos.
Frequência de Uso: Uso diário ou frequente, dependendo do turno de trabalho.
Nível de Instrução: Pode variar de ensino médio a graduação, com ênfase em treinamento específico para o sistema POST.
Proficiência no Processo de Negócio: Deve ser altamente proficiente nas operações de vendas e no conhecimento dos produtos vendidos.
Proficiência em Informática: Geralmente, deve ter um nível básico a intermediário de proficiência em informática para operar o sistema POST.

Gerentes de Estabelecimento:

Cargo ou Função: Gerentes ou supervisores do estabelecimento comercial.
Permissão de Acesso: Acesso total ao sistema, incluindo relatórios e funções administrativas.
Frequência de Uso: Uso regular para monitoramento das operações.
Nível de Instrução: Pode variar de graduação a níveis mais elevados, dependendo da complexidade da gestão.
Proficiência no Processo de Negócio: Deve ter um profundo conhecimento do funcionamento do negócio e das operações de vendas.
Proficiência em Informática: Pode variar de intermediário a avançado, pois os gerentes podem precisar analisar dados e gerar relatórios.

Clientes:

Cargo ou Função: Clientes que frequentam o estabelecimento para fazer compras.
Permissão de Acesso: Não têm acesso ao sistema, mas interagem com ele por meio dos vendedores/caixas.
Frequência de Uso: Uso ocasional durante as compras.
Nível de Instrução: Variado, dependendo do público-alvo do estabelecimento.
Proficiência no Processo de Negócio: Não é necessário conhecimento profundo do processo de vendas, mas deve ser capaz de fazer escolhas de compra.
Proficiência em Informática: Varia amplamente, mas não é um requisito, pois os clientes não operam o sistema.

Técnicos de Suporte (Opcional):

Cargo ou Função: Equipe de suporte técnico responsável por manter e solucionar problemas do sistema POST.
Permissão de Acesso: Acesso total para manutenção e solução de problemas.
Frequência de Uso: Uso conforme necessário para suporte técnico.
Nível de Instrução: Geralmente, devem ter níveis mais elevados de instrução e treinamento em TI.
Proficiência no Processo de Negócio: Deve ter conhecimento suficiente do sistema e das operações de vendas para solucionar problemas.
Proficiência em Informática: Deve ter proficiência avançada em informática e conhecimento técnico específico do sistema POST.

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

### 2.2.2 Fluxos dos casos de uso (Casos de Uso
Expandidos e Diagramas de Atividades)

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

