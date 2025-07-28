
![aConta - Logo Menor](https://github.com/user-attachments/assets/0167ac66-8b8f-43ec-ac34-8027cdaa95b8)


# **Sumário**

> * ###  **[1. Problema](#Problema)**
> * ###  **[2. Solução](#Solução)**
> * ###  **[3. Requisitos](#Requisitos)**
> * ###  **[4. História do Usuário](#História-do-usuário)**
> * ###  **[5. Casos de Uso do Negócio](#Casos-de-Uso-do-Negócio)**
> * ###  **[6. Diagramas de Atividade do Negócio](#Diagramas-de-Atividade-do-Negócio)**
> * ###  **[7. Diagrama de Classes](#Diagrama-de-Classes)**

ㅤ

ㅤ

ㅤ
## **Problema** 

![cuidado (2)](https://github.com/user-attachments/assets/f87d1b5e-1d48-4515-a6cd-df724af6bbb6) Atualmente, muitas pessoas têm dificuldade em gerenciar suas finanças pessoais de forma eficiente. O problema está relacionado à essa dificuldade em organizar e controlar seus gastos pessoais. . A falta de organização e visibilidade sobre os gastos mensais leva a impasses em controlar orçamentos, surpresas com saldo insuficiente no final do mês, incapacidade de identificar padrões de gastos, dificuldade em planejar economias, estresse financeiro por falta de controle, entre várias outras coisas. Após refletir, acredito que compreendo o problema de forma geral e a importância de uma solução intuitiva, simples e funcional.


ㅤ

ㅤ

## **Solução** 

![bem-sucedido (1)](https://github.com/user-attachments/assets/4c1e825f-088a-47ca-98da-6b5c115e26db)  Propor a **criação de um sistema web/mobile de controle de gastos pessoais**, onde o usuário possa registrar suas receitas e despesas, organizar por categorias (como alimentação, transporte, lazer etc.), visualizar gráficos e relatórios mensais e definir metas de economia. O sistema deve ser intuitivo, seguro e acessível a qualquer momento. O sistema ajudará os usuários a terem maior controle sobre suas finanças, possibilitando tomadas de decisão mais informadas e melhor planejamento financeiro.


ㅤ

ㅤ
## **Requisitos**
ID | Tipo | Descrição
-- | -- | --
RF01 | `Funcional` | Permitir o cadastro de usuários.
RF02 | `Funcional` | Permitir o login e logout de usuários.
RF03 | `Funcional` | Permitir o registro de despesas.
RF04 | `Funcional` | Permitir o registro de receitas.
RF05 | `Funcional` | Permitir a categorização dos gastos.
RF06 | `Funcional` | Gerar relatórios financeiros.
RF07 | `Funcional` | Permitir a definição de metas financeiras mensais.
RF08 | `Funcional` | Exibir gráficos de despesas e receitas.
RF09 | `Funcional` | Permitir a edição e exclusão de lançamentos.
RNF01 | `Não Funcional` | Ser responsivo e acessível via dispositivos móveis e desktop.
RNF02 | `Não Funcional` | Utilizar autenticação segura para login.
RNF03 | `Não Funcional` | Ter uma interface intuitiva e amigável.
RNF04 | `Não Funcional` | O tempo de resposta para exibir dados não deve ultrapassar 2 segundos.
RNF05 | `Não Funcional` | Armazenar os dados de forma segura e confiável.
RNF06 | `Não Funcional` | Possuir a regra dos 3 cliques.
RNF07 | `Não Funcional` | Estar em conformidade com LGPD.


ㅤ

ㅤ

## **História do Usuário**

* Como **usuário novo ou existente**, quero **fazer login no sistema usando meu e-mail e senha cadastrados**, para que eu possa **acessar meus dados financeiros com segurança e privacidade, garantindo que somente eu tenha controle sobre minhas informações**.

* Como **usuário preocupado com meu orçamento**, quero **registrar cada uma das minhas despesas diárias, informando valor, categoria e a data da transação**, para que eu possa **controlar para onde meu dinheiro está indo e identificar padrões de gastos que podem ser otimizados**.

* Como **usuário buscando clareza financeira**, quero **registrar todas as minhas fontes de receita (salário, bônus, rendas extras)**, para que eu possa **saber o total que recebi em um determinado período e ter uma visão completa da minha entrada de dinheiro**.

* Como **usuário que busca entender seus hábitos**, quero **classificar minhas despesas em categorias personalizadas (ex: alimentação, transporte, lazer, moradia)**, para que eu possa **analisar e entender meus maiores centros de gastos e tomar decisões mais conscientes sobre meu consumo**.

* Como **usuário visual**, quero **ver gráficos claros e interativos das minhas receitas e despesas mensais**, para que eu possa **ter uma visão rápida e intuitiva da minha saúde financeira e identificar tendências de forma fácil**.

* Como **usuário com objetivos financeiros**, quero **definir metas mensais de economia para diferentes categorias ou para meu saldo geral**, para que eu possa **me organizar financeiramente, ser motivado a economizar e trabalhar proativamente para alcançar meus objetivos de curto e longo prazo**.

* Como **usuário que preza pela precisão**, quero **ter a opção de editar ou excluir qualquer lançamento de despesa ou receita** que tenha sido registrado incorretamente, para que eu possa **manter meus dados financeiros sempre precisos e confiáveis**.

* Como **usuário que planeja o futuro**, quero **visualizar um relatório mensal detalhado com o resumo das minhas receitas, despesas e o saldo final do período**, para que eu possa **avaliar meu desempenho financeiro ao longo do tempo, identificar áreas de melhoria e planejar minhas finanças futuras com base em dados concretos**.


ㅤ

ㅤ
## **Casos de Uso do Negócio**
![BusinessUseCase](https://github.com/user-attachments/assets/2267cda3-31a2-4d02-8908-7a01577c3859)


## Documentação dos Casos de Uso

### _**BUC01: Realizar Transação**_

#### 1. Descrição
 O Indivíduo realiza a `compra de um produto`, o` pagamento de um serviço`, o recebimento de um salário, ou **`qualquer operação financeira`**.

#### 2. Pré-Condições
* **`Possuir dinheiro`** para receber ou gastar.

#### 3. Pós-Condições
* BUC02 Anotar transação.
* Definir **`categorias`**.



### _**BUC02: Anotar Transação**_

#### 1. Descrição
o Indivíduo **`captura as informações`** essenciais sobre essa movimentação. O objetivo é **`criar um registro`** claro e organizado para futura referência e análise.

#### 2. Pré-Condições
* Uma transação (receita ou despesa) foi realizada e o Indivíduo tem acesso às informações necessárias (valor, data, tipo).

#### 3. Pós-Condições
* A **`transação devidamente registrada`** com seus detalhes.


### _**BUC03: Calcular Transações**_

#### 1. Descrição
O Indivíduo **`agrega e soma as transações`** anotadas para ter uma **`visão consolidada`** de suas finanças. Isso permite saber quanto dinheiro entrou, quanto saiu e qual é o saldo restante, bem como os totais por categoria.

#### 2. Pré-Condições
* Múltiplas transações foram anotadas.

#### 3. Pós-Condições
* O saldo total e/ou os totais por categorias/períodos estão calculados e disponíveis.


### _**BUC04: Analisar Gastos**_

#### 1. Descrição
Com base nos cálculos e anotações feitas, o Indivíduo **`examina suas informações financeiras`** para entender onde seu dinheiro está sendo gasto, se os gastos estão alinhados com seus objetivos, e onde pode fazer ajustes. Isso permite **`aprimorar o planejamento financeiro`** e otimizar o uso dos recursos.

#### 2. Pré-Condições
* BUC03 Calcular transações

#### 3. Pós-Condições
* O Indivíduo tem uma compreensão clara de seus padrões de gastos e/ou identificou oportunidades para otimização financeira.




ㅤ

ㅤ
## **Diagramas de Atividade do Negócio**

### _**Activity Diagram - Anotar**_
![Activity Diagram - Anotar](https://github.com/user-attachments/assets/3f4eb15b-ccaa-42ee-814b-9cdde3b9787b)

#### Objetivo
Este diagrama de atividade ilustra um fluxo sequencial das principais ações que um Indivíduo (usuário) pode realizar para gerir suas transações financeiras no sistema, com foco na anotação e categorização de transações.

#### Fluxo de Atividades
Ordem | Atividade | Descrição
-- | -- | --
1 | Realizar Transação | O Indivíduo executa a ação de registrar uma nova movimentação. Esta atividade engloba tanto a inserção de dados para uma receita (entrada) quanto para uma despesa (saída).
2 | Anotar Transação | Após a transação ser realizada, o Indivíduo prossegue para inserir ou modificar anotações e detalhes complementares àquela transação específica. Essas anotações podem ser informações textuais adicionais que não se encaixam nos campos padrão, como observações sobre o contexto da compra ou lembretes.
3 | Definir Categorias | A próxima atividade é a Definição de Categorias. Isso pode significar duas coisas: 1) o Indivíduo atribui uma categoria existente à transação, organizando-a dentro de um grupo pré-definido (ex: "Alimentação", "Transporte"); ou 2) o Indivíduo pode criar uma nova categoria se a existente não for adequada, e então associar a transação a ela. O objetivo é classificar a transação para fins de análise e organização.

### _**Activity Diagram - Calcular**_
![Activity Diagram - Calcular](https://github.com/user-attachments/assets/3dd08ea3-3921-450d-b953-87d1dcbcd8c1)


#### Objetivo
Este diagrama de atividade ilustra um fluxo sequencial das principais ações que um Indivíduo (usuário) pode realizar para entender sua situação financeira, focando no cálculo consolidado de transações e na análise de gastos.

#### Fluxo de Atividades

Ordem | Atividade | Descrição
-- | -- | --
1 | Calcular Transações | O Indivíduo inicia o processo solicitando ou o sistema automaticamente realiza o cálculo consolidado de todas as transações registradas. Esta atividade envolve a soma das entradas, a soma das saídas e a determinação do balanço financeiro geral (entradas menos saídas) para um período específico ou para o total.
2 | Analisar Gastos | Após os cálculos das transações, o Indivíduo prossegue para a Análise de Gastos. Esta atividade permite que o usuário visualize e interprete os dados financeiros de forma mais detalhada, geralmente através de relatórios, gráficos (ex: por categoria, por mês) ou resumos que destacam padrões de consumo e áreas de despesa. O objetivo é fornecer insights para o planejamento e controle financeiro.

-----------------
## **Diagrama de Classes**

![Class Diagram0](https://github.com/user-attachments/assets/a089bd44-216f-482e-a31d-e45f1be9aba8)

### **📦 Classes e Responsabilidades**

#### **Usuario**
- Atributos:
  - `idUsuario`, `nome`, `email`, `dataNascimento`
- Métodos:
  - `criarConta()`, `alterarDados()`
- Responsabilidade:
  - Representa um usuário do sistema.
  - Cria e gerencia contas.

#### **Conta**
- Atributos:
  - `saldoAtual`, `banco`
- Métodos:
  - `atualizar()`, `calcularBalanco()`, `inserirTransacao()`, `alterarTransacao()`, `excluirTransacao()`
- Responsabilidade:
  - Armazena e organiza transações financeiras.
  - Calcula e atualiza o saldo.

#### **Transacao**
- Atributos:
  - `idTransacao`, `valor`, `data`, `descricao`, `categoria`, `tipo`
- Responsabilidade:
  - Representa uma movimentação financeira (entrada ou saída).
  - Classificada por categoria e tipo (receita ou despesa).

#### **Categoria**
- Atributos:
  - `idCategoria`, `descricao`
- Métodos:
  - `adicionarCategoria()`, `alterarCategoria()`, `excluirCategoria()`
- Responsabilidade:
  - Agrupa e classifica transações por tipo (ex: alimentação, salário).


#### **Meta**
- Atributos:
  - `idMeta`, `descricao`, `valorParaGuardar`, `valorGuardado`, `finalizado`, `dataFinal`
- Métodos:
  - `acrescentarValor()`, `retirarValor()`, `alterarDataFinal()`, `alterarValorParaGuardar()`, `excluirMeta()`, `adicionarMeta()`
- Responsabilidade:
  - Representa um objetivo de economia vinculado à conta.


#### **tipoTransacao (_enum_)**
- Valores:
  - `RECEITA`, `DESPESA`
- Responsabilidade:
  - Define se uma transação é uma entrada ou uma saída de recursos.

### **🔄 Relacionamentos entre as Classes**

#### **_1. Usuário ↔ Conta_**

**Tipo de relacionamento:** `Um-para-muitos`  
**Tipo UML:** `Associação Direcional`

**Resumo do relacionamento:**
> - Um `Usuário` pode possuir várias `Conta`(s).
> - Cada `Conta` pertence a um único `Usuário`.
> - Representa uma **associação**, com multiplicidade 1 para `Usuario` e * para `Conta`.

---

#### **_2. Conta ↔ Transação_**

**Tipo de relacionamento:** `Um-para-muitos`  
**Tipo UML:** `Agregação`

**Resumo do relacionamento:**
> - Uma `Conta` pode agregar várias `Transacao`(s).
> - A `Conta` é composta por diversas transações financeiras.

---

#### **_3. Transacao ↔ Categoria_**

**Tipo de relacionamento:** `Muitos-para-um`  
**Tipo UML:** `Associação Direcional`

**Resumo do relacionamento:**
> - Cada `Transacao` está associada a uma `Categoria`.
> - Uma `Categoria` pode ser utilizada em várias `Transacao`(s).
> - Representa uma **agregação**, indicando que uma categoria pode existir sem uma transação.

---

#### **_4. Conta ↔ Meta_**

**Tipo de relacionamento:** `Um-para-muitos (0..*)`  
**Tipo UML:** `Composição`

**Resumo do relacionamento:**
> - Uma `Conta` pode conter nenhuma ou várias `Meta`(s).
> - A `Meta` está diretamente ligada ao ciclo de vida da `Conta`.
> - Representa uma **associação simples**.

---

#### **_5. Transacao ↔ tipoTransacao_**

**Tipo de relacionamento:** `Enum`  
**Tipo UML:** `Dependência de Enumeração`

**Resumo do relacionamento:**
> - A `Transacao` depende do `tipoTransacao`, uma enumeração que define os tipos possíveis: `RECEITA` e `DESPESA`.
> - Essa enumeração ajuda a definir regras de negócio e classificações das transações.
> - Representa uma **dependência** de tipo.

---