# 09 - Diagrama de Casos de Uso

Este documento apresenta a modelagem de **Casos de Uso** do **Sistema Integrado de Gerenciamento das Práticas CERNE**, elaborada a partir da visão geral e dos requisitos levantados em [01-visao-e-requisitos.md](01-visao-e-requisitos.md) e das demais referências do projeto.

> [!NOTE]
> Este documento mantém em aberto as decisões técnicas e normativas pendentes de aprovação pela coordenação do projeto (`D01` a `D08`, descritas na Seção 5.3 de [01-visao-e-requisitos.md](01-visao-e-requisitos.md) e em [08-pendencias-e-cerne-2025.md](08-pendencias-e-cerne-2025.md)). Os casos de uso marcados como **(Pós-V1)** correspondem ao Ciclo Estendido (etapas posteriores à primeira versão funcional).

---

## 1. Identificação dos Atores

### 1.1. Atores Primários

| Ator | Tipo | Descrição e Responsabilidades |
| :--- | :--- | :--- |
| **Usuário Autenticado** | Primário (Abstrato / Base) | Representa qualquer usuário autenticado via JWT na interface web (Next.js 16+), sujeito às permissões de seu perfil. Dá acesso às funcionalidades comuns de autenticação e consulta ao painel. |
| **Auditor CERNE** | Primário (Especializado) | Auditor externo (ex.: avaliador Anprotec) com perfil estritamente **somente leitura** (*read-only*). Consulta indicadores, gráficos radar, práticas, evidências e exporta relatórios institucionais, com bloqueio de operações de criação, edição ou exclusão (`D07` a confirmar). |
| **Operador / Bolsista** | Primário (Especializado) | Bolsista, estagiário ou colaborador da incubadora responsável pelo registro cotidiano de ações (passadas, presentes e planejadas), importação em lote via CSV, vinculação de evidências e associação às práticas-chave (transversalidade). |
| **Gestor da Incubadora** | Primário (Especializado) | Gestor, consultor ou pesquisador da incubadora. Além das operações cotidianas, acompanha startups nos 5 eixos, gerencia vocabulário de TAGs, analisa indicadores e a matriz de similaridade (Equação [1]), calibra pesos qualitativos e gera relatórios institucionais. |
| **Administrador** | Primário (Especializado) | Responsável técnico ou coordenador com permissão para manter a taxonomia editável do CERNE (níveis, processos, práticas e tríade) no banco de dados e administrar usuários/perfis do sistema. |

### 1.2. Atores Secundários

| Ator | Tipo | Papel nos Casos de Uso |
| :--- | :--- | :--- |
| **PostgreSQL (Neon)** | Secundário (Sistema Externo / SGBD) | Banco de dados relacional gerenciado em nuvem (com conexão protegida por TLS e *pooling*) onde são persistidos e consultados dados da taxonomia CERNE, ações, evidências, TAGs, matriz de influência e startups. |
| **Armazenamento de Evidências** | Secundário (Sistema Externo) | Repositório onde residem os documentos comprobatórios vinculados às ações — links externos (ex.: Google Drive/OneDrive) ou *Object Storage* compatível com S3 (`D06` pendente de aprovação). |
| **Serviços Externos Institucionais (Pós-V1)** | Secundário (Sistemas Externos) | Serviços externos previstos exclusivamente para o Ciclo Estendido, como Google Agenda e servidor de e-mail para reservas de sala e notificações operacionais. |

### 1.3. Herança (Generalização) entre Atores

* **Auditor CERNE** herda de **Usuário Autenticado**: acessa apenas recursos de visualização e exportação em modo somente leitura.
* **Operador / Bolsista** herda de **Usuário Autenticado**: além da autenticação e visualização de painéis, realiza cadastros de ações, evidências e importações.
* **Gestor da Incubadora** herda de **Operador / Bolsista**: acumula as permissões operacionais e adiciona gestão de startups nos 5 eixos, calibração de pesos, vocabulário de TAGs e análises estratégicas.
* **Administrador** herda de **Gestor da Incubadora**: acumula as permissões de gestão e adiciona a administração da taxonomia CERNE e dos perfis de acesso.

---

## 2. Relacionamentos `«include»` e `«extend»`

* **Relacionamentos `«include»` (Obrigatórios):**
  * `UC03` (Cadastrar/Manter Ação) e `UC08` (Importar Ações via CSV) **incluem** obrigatoriamente `UC04` (Validar Dados e Prevenir Duplicidade) e `UC05` (Vincular Práticas-Chave / Associação $N:N$).
  * `UC15` (Consultar Painel Executivo e Radar) **inclui** `UC09` (Calcular Indicadores Atômicos e Conformidade).
  * `UC09` (Calcular Indicadores Atômicos) **inclui** `UC10` (Aplicar Ponderação e Normalização) e `UC11` (Validar Cumulatividade e Tríade).
  * `UC12` (Calcular Matriz de Similaridade - Equação [1]) **inclui** `UC10` (Aplicar Ponderação e Normalização).

* **Relacionamentos `«extend»` (Opcionais ou Condicionais):**
  * `UC06` (Sugerir Práticas via TAGs) **estende** `UC03` quando o usuário informa TAGs ou solicita auxílio de classificação ao cadastrar uma ação.
  * `UC07` (Vincular Evidências Comprobatórias) **estende** `UC03` quando há documentos comprobatórios disponíveis para a ação (ações planejadas podem ser registradas sem evidência imediata).
  * `UC14` (Registrar Monitoramento nos 5 Eixos) **estende** `UC13` quando o gestor realiza uma rodada periódica de avaliação de uma startup cadastrada.
  * `UC16` (Exportar Relatórios Institucionais PDF/CSV) **estende** `UC15` quando o usuário solicita a exportação consolidada dos indicadores visualizados.
  * `UC18` (Classificação por Rede Neural e Análise Preditiva - Pós-V1) **estende** `UC06` no Ciclo Estendido, aprimorando a sugestão heurística com aprendizado supervisionado.

---

## 3. Diagrama de Casos de Uso (Mermaid)

### 3.1. Atores, Herança (RBAC), Acesso e Taxonomia CERNE

```mermaid
flowchart LR
    subgraph AtoresPrimarios["Atores Primários"]
        direction TB
        A_User["Usuário Autenticado"]
        A_Aud["Auditor CERNE (Somente Leitura)"]
        A_Op["Operador / Bolsista"]
        A_Gest["Gestor da Incubadora"]
        A_Admin["Administrador"]

        A_Aud -->|"herda de"| A_User
        A_Op -->|"herda de"| A_User
        A_Gest -->|"herda de"| A_Op
        A_Admin -->|"herda de"| A_Gest
    end

    subgraph Sistema["Acesso e Taxonomia (V1)"]
        direction TB
        UC01(["UC01 - Autenticar Usuário e Aplicar RBAC"])
        UC02(["UC02 - Gerenciar Taxonomia CERNE Editável"])
    end

    S_Neon[("PostgreSQL (Neon)")]

    A_User --- UC01
    A_Admin --- UC02
    UC02 --- S_Neon
```

### 3.2. Registro de Ações, Evidências, TAGs e Importação em Lote

```mermaid
flowchart LR
    subgraph Atores["Atores Primários"]
        direction TB
        A_Op["Operador / Bolsista"]
        A_Gest["Gestor da Incubadora"]
        A_Gest -->|"herda de"| A_Op
    end

    subgraph Sistema["Registro de Ações, Evidências e TAGs (V1)"]
        direction TB
        UC07(["UC07 - Vincular Evidências Comprobatórias"])
        UC06(["UC06 - Sugerir Práticas via TAGs"])
        UC03(["UC03 - Cadastrar e Manter Ação"])
        UC04(["UC04 - Validar Dados e Prevenir Duplicidade"])
        UC05(["UC05 - Vincular Práticas-Chave (N:N e Transversalidade)"])
        UC08(["UC08 - Importar Ações em Lote via CSV"])
        UC17(["UC17 - Gerenciar Vocabulário de TAGs e Pesos"])

        UC06 -.->|"«extend»"| UC03
        UC07 -.->|"«extend»"| UC03
        UC03 -.->|"«include»"| UC04
        UC03 -.->|"«include»"| UC05
        UC08 -.->|"«include»"| UC04
        UC08 -.->|"«include»"| UC05
    end

    subgraph Secundarios["Atores Secundários"]
        direction TB
        S_Storage["Armazenamento de Evidências"]
        S_Neon[("PostgreSQL (Neon)")]
    end

    A_Op --- UC03
    A_Op --- UC08
    A_Gest --- UC17

    UC07 --- S_Storage
    UC03 --- S_Neon
    UC08 --- S_Neon
```

### 3.3. Cálculo de Indicadores, Similaridade, Painéis e Relatórios

```mermaid
flowchart LR
    subgraph Atores["Atores Primários"]
        direction TB
        A_Aud["Auditor CERNE (Somente Leitura)"]
        A_User["Usuário Autenticado"]
        A_Gest["Gestor da Incubadora"]
        A_Aud -->|"herda de"| A_User
    end

    subgraph Sistema["Indicadores, Painéis e Relatórios (V1)"]
        direction TB
        UC16(["UC16 - Exportar Relatórios Institucionais (PDF/CSV)"])
        UC15(["UC15 - Consultar Painel, Alertas e Gráfico Radar"])
        UC11(["UC11 - Validar Cumulatividade e Tríade"])
        UC09(["UC09 - Calcular Indicadores Atômicos"])
        UC10(["UC10 - Aplicar Ponderação e Normalização"])
        UC12(["UC12 - Calcular Matriz de Similaridade (Equação 1)"])

        UC16 -.->|"«extend»"| UC15
        UC15 -.->|"«include»"| UC09
        UC09 -.->|"«include»"| UC11
        UC09 -.->|"«include»"| UC10
        UC12 -.->|"«include»"| UC10
    end

    S_Neon[("PostgreSQL (Neon)")]

    A_User --- UC15
    A_Gest --- UC12

    UC15 --- S_Neon
    UC09 --- S_Neon
    UC12 --- S_Neon
```

### 3.4. Gestão de Startups (5 Eixos) e Ciclo Estendido (Pós-V1)

```mermaid
flowchart LR
    subgraph Atores["Atores Primários"]
        direction TB
        A_Gest["Gestor da Incubadora"]
        A_Op["Operador / Bolsista"]
        A_Gest -->|"herda de"| A_Op
    end

    subgraph Startups["Startups e Monitoramento (V1)"]
        direction TB
        UC13(["UC13 - Gerenciar Startups e PDE"])
        UC14(["UC14 - Registrar Monitoramento nos 5 Eixos"])
        UC14 -.->|"«extend»"| UC13
    end

    subgraph PosV1["Ciclo Estendido (Pós-V1)"]
        direction TB
        UC06(["UC06 - Sugerir Práticas via TAGs (V1)"])
        UC18(["UC18 - Classificação por Rede Neural e Análise Preditiva"])
        UC19(["UC19 - Operar Módulos Avançados, MAKERBot e Multi-Incubadora"])
        UC18 -.->|"«extend»"| UC06
    end

    subgraph Secundarios["Atores Secundários"]
        direction TB
        S_Neon[("PostgreSQL (Neon)")]
        S_Ext["Serviços Externos (Google Agenda / E-mail)"]
    end

    A_Gest --- UC13
    A_Gest --- UC18
    A_Op --- UC19

    UC13 --- S_Neon
    UC19 --- S_Ext
```

---

## 4. Matriz de Rastreabilidade (Requisitos Funcionais × Casos de Uso)

| Requisito Funcional | Casos de Uso Associados | Escopo |
| :--- | :--- | :---: |
| **RF01** – Gestão Editável da Taxonomia CERNE (CERNE 2025) | `UC02` | V1 |
| **RF02** – Validação de Cumulatividade e Tríade de Conformidade | `UC02`, `UC09`, `UC11` | V1 |
| **RF03** – Cadastro Web de Ações e Rastreabilidade Temporal | `UC03` | V1 |
| **RF04** – Importação em Lote via Arquivos Tabulares (CSV/Planilhas) | `UC08` | V1 |
| **RF05** – Validação na Origem e Prevenção de Duplicidades | `UC04` (incluído em `UC03` e `UC08`) | V1 |
| **RF06** – Registro e Vinculação de Evidências Comprobatórias | `UC07` (estende `UC03`) | V1 |
| **RF07** – Associação entre Ações e Práticas ($N:N$) e Transversalidade | `UC05` (incluído em `UC03` e `UC08`) | V1 |
| **RF08** – Cálculo Automatizado de Indicadores Atômicos | `UC09` (incluído em `UC15`) | V1 |
| **RF09** – Cálculo de Similaridade e Interdependência (Equação [1]) | `UC12` | V1 |
| **RF10** – Ponderação Qualitativa e Normalização Dinâmica | `UC10` (incluído em `UC09` e `UC12`), `UC17` | V1 |
| **RF11** – Vocabulário de TAGs e Classificação Assistida por Regras | `UC06` (estende `UC03`), `UC17` | V1 |
| **RF12** – Gestão de Startups e Monitoramento nos 5 Eixos (CERNE 1) | `UC13`, `UC14` (estende `UC13`) | V1 |
| **RF13** – Painel Executivo, Alertas Visuais e Gráficos Radar | `UC15` | V1 |
| **RF14** – Geração de Relatórios Institucionais | `UC16` (estende `UC15`) | V1 |
| **RF15** – Autenticação JWT e Controle de Acesso por Perfis (RBAC / Auditor) | `UC01` | V1 |
| **RF16** – Classificação por Rede Neural e Análise Preditiva | `UC18` | Pós-V1 |
| **RF17** – Módulos Operacionais Avançados, MAKERBot e Multi-Incubadora | `UC19` | Pós-V1 |

---

## 5. Descrição Textual dos Principais Casos de Uso

### UC01 – Autenticar Usuário e Aplicar Controle de Acesso (RBAC)
* **Requisitos Relacionados:** `RF15`, `RNF06`
* **Atores:** Primário: `Usuário Autenticado` (e especializações `Auditor CERNE`, `Operador / Bolsista`, `Gestor da Incubadora`, `Administrador`). Secundário: `PostgreSQL (Neon)`.
* **Pré-condições:** Usuário possui credenciais válidas cadastradas e acesso à aplicação web via HTTPS.
* **Fluxo Principal:**
  1. O usuário informa suas credenciais na interface web (Next.js 16+).
  2. O sistema envia a solicitação ao backend REST (Django) e valida as credenciais no banco de dados.
  3. O sistema emite um token JWT contendo a identificação e o perfil de acesso do usuário.
  4. A interface habilita apenas os menus e ações compatíveis com o perfil autenticado, e a API passa a validar o perfil a cada requisição.
* **Fluxos Alternativos / Exceções:**
  * **FA01 – Credenciais inválidas:** O sistema recusa a autenticação e informa erro sem emitir token.
  * **FA02 – Tentativa de escrita pelo perfil `Auditor CERNE`:** Caso um usuário com perfil somente leitura acione operação de criação, edição ou exclusão (`POST`, `PUT`, `PATCH`, `DELETE`), o backend bloqueia a requisição retornando `HTTP 403 Forbidden` (conforme definição pendente `D07`).
* **Pós-condições:** Sessão autenticada via JWT e regras de autorização RBAC aplicadas na interface e na API.

---

### UC02 – Gerenciar Taxonomia CERNE Editável
* **Requisitos Relacionados:** `RF01`, `RF02`, `RNF10`
* **Atores:** Primário: `Administrador` (com revisão/consulta pelo `Gestor da Incubadora`). Secundário: `PostgreSQL (Neon)`.
* **Pré-condições:** Usuário autenticado com perfil `Administrador`.
* **Fluxo Principal:**
  1. O administrador acessa o módulo de taxonomia CERNE.
  2. O sistema exibe os níveis de maturidade (1 a 4), processos-chave e práticas-chave cadastrados no PostgreSQL (inicialmente baseados nas 29 práticas de referência).
  3. O administrador cria ou atualiza um nível, processo ou prática, informando código canônico, nome, peso qualitativo e os elementos da tríade (*Procedimento*, *Métrica* e *Aprendizado*).
  4. O sistema valida o formato do código e os vínculos hierárquicos (nível → processo → prática) e persiste os dados no PostgreSQL sem necessidade de alteração de código-fonte.
* **Fluxos Alternativos / Exceções:**
  * **FA01 – Código duplicado ou formato inválido:** O sistema rejeita o registro por violação de unicidade ou formato inválido de código e solicita correção.
  * **FA02 – Atualização normativa do CERNE 2025:** Após homologação do Manual oficial da Anprotec (`D01`), o administrador atualiza ou insere novas práticas/processos na base editável, preservando histórico existente.
* **Pós-condições:** Taxonomia CERNE atualizada dinamicamente no PostgreSQL e refletida nos cálculos e painéis do sistema.

---

### UC03 – Cadastrar e Manter Ação com Transversalidade
* **Requisitos Relacionados:** `RF03`, `RF05`, `RF06`, `RF07`, `RF11`, `RNF08`, `RNF09`
* **Atores:** Primário: `Operador / Bolsista` (ou perfis superiores por herança). Secundários: `PostgreSQL (Neon)`, `Armazenamento de Evidências` (quando `UC07` for acionado).
* **Pré-condições:** Usuário autenticado com permissão de escrita (`Operador / Bolsista`, `Gestor` ou `Administrador`); taxonomia CERNE carregada no banco.
* **Fluxo Principal:**
  1. O operador acessa o formulário web em linguagem de senso comum e preenche os dados da ação (título, data, tipo, descrição, status temporal: *passada*, *presente* ou *planejada*, e demais atributos definidos em `D02`).
  2. *(Ponto de extensão — `UC06`)* Opcionalmente, o operador informa TAGs em linguagem simples e o motor heurístico sugere práticas-chave compatíveis para confirmação ou ajuste.
  3. **Inclui `UC05` (Vincular Práticas-Chave):** O operador seleciona uma ou mais práticas-chave comprovadas pela ação, registrando a associação $N:N$ na tabela `acoes_praticas` (caracterizando transversalidade $1:N$ quando duas ou mais práticas são selecionadas).
  4. *(Ponto de extensão — `UC07`)* Se houver documentos comprobatórios disponíveis, o operador vincula as evidências (tipo, descrição, URL/arquivo e hash SHA-256 quando aplicável, conforme `D06`).
  5. **Inclui `UC04` (Validar Dados e Prevenir Duplicidade):** O cliente (Zod) e o backend validam campos obrigatórios, regras de domínio e verificam inexistência de ação duplicada (mesmo título, data e tipo).
  6. O sistema persiste a ação e seus relacionamentos em transação no PostgreSQL e confirma o registro ao usuário.
* **Fluxos Alternativos / Exceções:**
  * **FA01 – Erro de validação na origem (`UC04`):** O sistema destaca os campos inválidos ou ausentes no formulário sem persistir os dados.
  * **FA02 – Ação duplicada detectada (`UC04`):** O sistema identifica combinação pré-existente de título, data e tipo de ação e bloqueia a gravação exibindo alerta de duplicidade.
  * **FA03 – Ação planejada sem evidência imediata:** Quando o status temporal for *planejada*, o sistema permite salvar a ação sem estender para `UC07`, possibilitando anexação posterior das evidências ao longo do ciclo PDCA.
* **Pós-condições:** Ação armazenada no PostgreSQL sem duplicidades, vinculada às práticas-chave correspondentes e contabilizada nos indicadores.

---

### UC08 – Importar Ações em Lote via CSV/Planilha
* **Requisitos Relacionados:** `RF04`, `RF05`, `RF07`, `RNF09`
* **Atores:** Primário: `Operador / Bolsista`. Secundário: `PostgreSQL (Neon)`.
* **Pré-condições:** Usuário autenticado com permissão de escrita e arquivo tabular (CSV/planilha) estruturado conforme modelo esperado.
* **Fluxo Principal:**
  1. O operador seleciona a opção de importação em lote na interface web e envia o arquivo CSV.
  2. O sistema lê as linhas do arquivo e converte os registros para validação.
  3. Para cada linha, **inclui `UC04` (Validar Dados e Prevenir Duplicidade)** e **inclui `UC05` (Vincular Práticas-Chave)**, verificando consistência dos campos, códigos de prática existentes e ausência de duplicatas.
  4. O sistema persiste os registros válidos no PostgreSQL de forma idempotente e apresenta um resumo quantitativo da importação (ações importadas e eventuais linhas ignoradas/rejeitadas).
* **Fluxos Alternativos / Exceções:**
  * **FA01 – Arquivo fora do padrão ou corrompido:** O sistema interrompe o processamento antes da persistência e informa os erros de estrutura encontrados.
  * **FA02 – Registros duplicados no arquivo ou já existentes no banco (`UC04`):** O sistema ignora ou rejeita as linhas duplicadas sem duplicar registros no PostgreSQL, reportando-as no resumo final.
* **Pós-condições:** Lote de ações válidas persistido no banco sem duplicidades e vinculado às respectivas práticas.

---

### UC09 – Calcular Indicadores Atômicos e Conformidade
* **Requisitos Relacionados:** `RF02`, `RF08`, `RF10`, `RNF07`, `RNF09`
* **Atores:** Primário: `Gestor da Incubadora` (ou acionado automaticamente por `UC15`). Secundário: `PostgreSQL (Neon)`.
* **Pré-condições:** Taxonomia CERNE cadastrada no banco de dados.
* **Fluxo Principal:**
  1. O sistema consulta todas as práticas ativas realizando junção à esquerda (`LEFT JOIN`) com ações e evidências no PostgreSQL, garantindo que práticas com zero evidências sejam retornadas.
  2. **Inclui `UC11` (Validar Cumulatividade e Tríade):** O domínio verifica se cada prática possui a tríade completa (*Procedimento*, *Métrica* e *Aprendizado*) e avalia a cumulatividade entre os níveis 1 a 4.
  3. **Inclui `UC10` (Aplicar Ponderação e Normalização):** O sistema aplica os pesos qualitativos parametrizados e normaliza o percentual de atendimento por prática, processo e nível (0 a 100%).
  4. O sistema atribui o status de conformidade de cada prática e disponibiliza os resultados consolidados.
* **Fluxos Alternativos / Exceções:**
  * **FA01 – Prática sem ações ou evidências:** O sistema contabiliza `0` evidências e classifica a prática com status crítico (alerta visual vermelho no painel).
  * **FA02 – Prática com evidências, porém tríade incompleta:** Conforme regra de domínio, a prática não é considerada plenamente homologada enquanto não completar *Procedimento*, *Métrica* e *Aprendizado* (limiares finais de status sujeitos à confirmação da coordenação).
* **Pós-condições:** Indicadores atômicos e status de conformidade calculados para todas as práticas ativas, inclusive as zeradas.

---

### UC12 – Calcular Matriz de Similaridade e Influência (Equação [1])
* **Requisitos Relacionados:** `RF09`, `RF10`, `RNF04`, `RNF07`
* **Atores:** Primário: `Gestor da Incubadora`. Secundário: `PostgreSQL (Neon)`.
* **Pré-condições:** Existência de ações cadastradas com TAGs associadas e vínculos com práticas-chave.
* **Fluxo Principal:**
  1. O gestor solicita a atualização ou consulta a análise de interdependência entre práticas.
  2. O sistema agrega a frequência de coocorrência de cada TAG por prática-chave.
  3. O serviço de domínio calcula a distância euclidiana entre os pares de práticas $P_i$ e $P_j$ conforme a Equação [1] ($d(P_i, P_j) = \sqrt{\sum (w_{i,k} - w_{j,k})^2}$), com precisão de 4 casas decimais.
  4. **Inclui `UC10` (Aplicar Ponderação e Normalização):** O sistema normaliza o grau de influência resultante entre 0 e 1 (considerando critérios de calibração definidos em `D08`).
  5. Os pares calculados são gravados na matriz de influência (`praticas_influencias`) e exibidos ao gestor para apoio à identificação de sinergias e lacunas.
* **Fluxos Alternativos / Exceções:**
  * **FA01 – Prática sem TAGs associadas:** O vetor da prática assume peso zero para as TAGs ausentes, permitindo o cálculo sem erro de execução e sinalizando baixa articulação.
* **Pós-condições:** Matriz de distância euclidiana e grau de influência atualizada no PostgreSQL.

---

### UC13 – Gerenciar Startups e Monitoramento nos 5 Eixos
* **Requisitos Relacionados:** `RF12`, `RNF09`
* **Atores:** Primário: `Gestor da Incubadora` (ou `Operador / Bolsista` conforme permissão). Secundário: `PostgreSQL (Neon)`.
* **Pré-condições:** Usuário autenticado com permissão de escrita.
* **Fluxo Principal:**
  1. O gestor acessa o módulo de empresas apoiadas e cadastra ou atualiza os dados da startup (nome fantasia, razão social, CNPJ, data de ingresso/graduação e status: *incubada*, *graduada* ou *desligada*).
  2. O gestor registra ou atualiza o Plano de Desenvolvimento do Empreendimento (PDE) vinculado à startup e pode associar a empresa às ações da incubadora.
  3. *(Ponto de extensão — `UC14`)* Quando aplicável a uma rodada periódica de acompanhamento, o gestor registra as notas (de 0 a 10) nos 5 eixos (*Empreendedor*, *Tecnologia*, *Capital*, *Mercado* e *Gestão*) e o parecer do consultor.
  4. O sistema valida os limites das notas e a unicidade do CNPJ e persiste as informações no PostgreSQL.
* **Fluxos Alternativos / Exceções:**
  * **FA01 – CNPJ duplicado ou nota fora do intervalo [0, 10]:** O sistema bloqueia a gravação e exibe mensagem de erro de validação.
* **Pós-condições:** Dados cadastrais, vínculos com ações e histórico de monitoramento nos 5 eixos preservados no banco.

---

### UC15 – Consultar Painel Executivo, Alertas e Gráficos Radar
* **Requisitos Relacionados:** `RF08`, `RF13`, `RF14`, `RF15`, `RNF07`, `RNF08`
* **Atores:** Primário: `Usuário Autenticado` (incluindo `Auditor CERNE`, `Operador / Bolsista`, `Gestor da Incubadora` e `Administrador`). Secundário: `PostgreSQL (Neon)`.
* **Pré-condições:** Usuário autenticado via `UC01`.
* **Fluxo Principal:**
  1. O usuário acessa o painel executivo na interface web (Next.js 16+).
  2. **Inclui `UC09` (Calcular Indicadores Atômicos):** O sistema obtém os totais atualizados de ações e evidências por prática e por nível de maturidade.
  3. A interface exibe a tabela interativa de práticas com filtros por nível e código de cores para alertas (vermelho para zero evidências, amarelo para atenção e verde para conformidade).
  4. O sistema renderiza os gráficos interativos do tipo radar por nível CERNE (Recharts), destacando visualmente as lacunas entre processos.
  5. *(Ponto de extensão — `UC16`)* Caso o usuário deseje consolidar os dados para auditoria ou reunião, aciona a exportação de relatórios institucionais em formato PDF ou CSV.
* **Fluxos Alternativos / Exceções:**
  * **FA01 – Acesso pelo perfil `Auditor CERNE`:** O sistema exibe todos os painéis, indicadores, evidências e opção de exportação (`UC16`), mantendo botões de criação, edição e exclusão ocultos ou desabilitados.
  * **FA02 – Nenhuma ação cadastrada para o nível selecionado:** O gráfico radar e a tabela são renderizados com valores zerados e destaque visual de lacuna crítica, sem erros de execução.
* **Pós-condições:** Usuário visualiza o panorama atualizado de maturidade CERNE e, opcionalmente, obtém o relatório exportado.
