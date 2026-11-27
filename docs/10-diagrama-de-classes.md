# 10 - Diagrama de Classes

Este documento apresenta a modelagem do **Diagrama de Classes** do **Sistema Integrado de Gerenciamento das Práticas CERNE**, alinhada aos requisitos de [01-visao-e-requisitos.md](01-visao-e-requisitos.md), aos casos de uso de [09-diagrama-de-casos-de-uso.md](09-diagrama-de-casos-de-uso.md), à modelagem relacional de [03-modelo-de-dados-postgresql.md](03-modelo-de-dados-postgresql.md) e ao design de domínio em [04-design-dominio-ddd-clean-architecture.md](04-design-dominio-ddd-clean-architecture.md).

> [!NOTE]
> Seguindo o paradigma de **Domínio Rico e DDD** adotado na arquitetura do projeto, a cumulatividade entre os níveis do CERNE é modelada por associação de pré-requisitos e validação de regras de negócio na classe `NivelMaturidade` (e não por herança estática de classes). Decisões pendentes de aprovação docente (`D01` a `D08`) permanecem preservadas sem definição antecipada.

---

## 1. Visão Geral e Convenções Adotadas

* **Visibilidade UML:**
  * `+` **Público:** atributos ou métodos acessíveis externamente.
  * `-` **Privado:** estado interno encapsulado e invariantes acessíveis apenas pela própria classe.
  * `#` **Protegido:** atributos de auditoria/herança ou métodos internos acessíveis pela própria classe e suas subclasses.
* **Estereótipos:**
  * `<<entity>>`: classes persistentes com identidade própria no PostgreSQL (Neon).
  * `<<valueObject>>`: objetos de valor imutáveis embutidos em entidades (sem tabela própria).
  * `<<service>>`: serviços de domínio em Python puro para regras envolvendo múltiplos agregados.
  * `<<interface>>`: contratos abstratos de repositório definidos no domínio (inversão de dependência).
  * `<<useCase>>`: casos de uso da camada de aplicação.
* **Relacionamentos:**
  * **Herança (`<|--`):** aplicada à hierarquia de perfis de acesso (`Usuario` e especializações RBAC).
  * **Composição (`*--`):** ciclo de vida dependente (ex.: `Acao` e `Evidencia`; `Empresa` e `MonitoramentoEmpresa`; `NivelMaturidade`, `ProcessoChave` e `Pratica`; entidades e seus objetos de valor).
  * **Agregação (`o--`):** vínculo entre objetos com ciclo de vida independente (ex.: `Acao` e `Pratica`, `Acao` e `Tag`, `Acao` e `Empresa`).
  * **Associação simples (`--` / `-->`):** vínculos estruturais (ex.: cumulatividade entre `NivelMaturidade`, matriz `PraticaInfluencia`).

---

## 2. Diagrama de Classes — Domínio, Entidades Persistentes e Controle de Acesso

```mermaid
classDiagram
    class NivelMaturidade {
        <<entity>>
        -int id
        -int codigo
        -str nome
        -Optional~str~ descricao
        -List~NivelMaturidade~ niveis_exigidos
        -List~ProcessoChave~ processos
        #datetime created_at
        +esta_homologado() bool
        +verificar_maturidade(niveis_anteriores: List~NivelMaturidade~) bool
        +adicionar_processo(processo: ProcessoChave) void
        #validar_codigo() void
    }

    class ProcessoChave {
        <<entity>>
        -int id
        -str codigo
        -str nome
        -Optional~str~ descricao
        -int nivel_id
        -List~Pratica~ praticas
        +adicionar_pratica(pratica: Pratica) void
        +calcular_percentual_conformidade() float
        #validar_codigo() void
    }

    class Pratica {
        <<entity>>
        -int id
        -CodigoPratica codigo
        -str nome
        -Optional~str~ procedimento
        -Optional~str~ metrica
        -Optional~str~ aprendizado
        -Decimal peso_qualitativo
        -int processo_id
        -int nivel_id
        -bool ativa
        -List~Evidencia~ evidencias
        +possui_triade_completa() bool
        +adicionar_evidencia(evidencia: Evidencia) void
        +total_evidencias() int
        +em_conformidade() bool
        +atualizar_peso(peso: Decimal) void
        #validar_triade() void
    }

    class CodigoPratica {
        <<valueObject>>
        -str valor
        +nivel_codigo() int
        #validar_formato() void
    }

    class Acao {
        <<entity>>
        -UUID id
        -str titulo
        -date data_acao
        -str tipo_acao
        -StatusAcao status_temporal
        -str descricao
        -Optional~str~ publico_alvo
        -int total_participantes
        -Set~int~ praticas_ids
        -List~Evidencia~ evidencias
        -Set~Tag~ tags
        -Set~int~ empresas_ids
        #datetime created_at
        #datetime updated_at
        +associar_pratica(pratica_id: int) void
        +associar_tag(tag: Tag) void
        +adicionar_evidencia(evidencia: Evidencia) void
        +vincular_empresa(empresa_id: int) void
        +validar_transversalidade() bool
        +chave_duplicidade() tuple
        #validar_invariantes() void
    }

    class StatusAcao {
        <<valueObject>>
        -str valor
        +eh_planejada() bool
        #validar_status() void
    }

    class Evidencia {
        <<entity>>
        -UUID id
        -UUID acao_id
        -str tipo_documento
        -str descricao
        -str url_arquivo
        -Optional~str~ hash_sha256
        #datetime created_at
        +validar_integridade(hash_calculado: str) bool
        #validar_url() void
    }

    class Tag {
        <<entity>>
        -int id
        -str nome
        +normalizar(texto: str) str
        #validar_nome() void
    }

    class PraticaInfluencia {
        <<entity>>
        -int pratica_origem_id
        -int pratica_destino_id
        -Decimal distancia_euclidiana
        -Decimal grau_influencia
        #datetime ultima_atualizacao
        +atualizar_metricas(distancia: Decimal, grau: Decimal) void
        #validar_intervalo_grau() void
    }

    class Empresa {
        <<entity>>
        -int id
        -str nome_fantasia
        -Optional~str~ razao_social
        -Optional~str~ cnpj
        -str status
        -date data_ingresso
        -Optional~date~ data_graduacao
        -List~MonitoramentoEmpresa~ monitoramentos
        #datetime created_at
        +registrar_monitoramento(monitoramento: MonitoramentoEmpresa) void
        +graduar(data_graduacao: date) void
        +desligar() void
        #validar_cnpj() void
    }

    class MonitoramentoEmpresa {
        <<entity>>
        -int id
        -int empresa_id
        -date data_rodada
        -EixosAvaliacao eixos
        -Optional~str~ parecer_consultor
        #datetime created_at
        +calcular_media_eixos() Decimal
        #validar_notas() void
    }

    class EixosAvaliacao {
        <<valueObject>>
        -Decimal empreendedor
        -Decimal tecnologia
        -Decimal capital
        -Decimal mercado
        -Decimal gestao
        +media() Decimal
        #validar_intervalo() void
    }

    class Usuario {
        <<entity>>
        -int id
        -str nome
        -str email
        -str perfil
        #str senha_hash
        #bool ativo
        +autenticar(senha: str) bool
        +possui_permissao_escrita() bool
        #gerar_claims_jwt() dict
    }

    class AuditorCerne {
        +consultar_relatorios() bool
        +exportar_auditoria() bool
    }

    class Operador {
        +registrar_acao() bool
        +importar_csv() bool
    }

    class GestorIncubadora {
        +gerenciar_startups() bool
        +calibrar_pesos() bool
        +analisar_influencia() bool
    }

    class Administrador {
        +gerenciar_taxonomia() bool
        +gerenciar_usuarios() bool
    }

    %% Hierarquia Taxonomica e Cumulatividade
    NivelMaturidade "1" *-- "1..*" ProcessoChave : contem
    ProcessoChave "1" *-- "1..*" Pratica : detalha
    NivelMaturidade "0..*" --> "0..*" NivelMaturidade : exige

    %% Objetos de Valor
    Pratica "1" *-- "1" CodigoPratica : identificada_por
    Acao "1" *-- "1" StatusAcao : classificada_como
    MonitoramentoEmpresa "1" *-- "1" EixosAvaliacao : mensura

    %% Acoes, Evidencias, Tags e Transversalidade
    Acao "1" *-- "0..*" Evidencia : comprova_com
    Acao "0..*" o-- "1..*" Pratica : evidencia_N_para_N
    Acao "0..*" o-- "0..*" Tag : rotulada_com
    Acao "0..*" o-- "0..*" Empresa : envolve

    %% Matriz de Influencia (Equacao 1)
    Pratica "1" -- "0..*" PraticaInfluencia : origina_ou_recebe

    %% Startups e Monitoramento nos 5 Eixos
    Empresa "1" *-- "0..*" MonitoramentoEmpresa : avaliada_em

    %% Heranca RBAC
    Usuario <|-- AuditorCerne
    Usuario <|-- Operador
    Operador <|-- GestorIncubadora
    GestorIncubadora <|-- Administrador
```

---

## 3. Diagrama de Classes — Serviços de Domínio, Casos de Uso e Repositórios

Este diagrama complementa o modelo estrutural representando os serviços de domínio, os contratos de repositório e os casos de uso previstos na Clean Architecture do backend Python.

```mermaid
classDiagram
    class CalculadoraDistanciaEuclidianaService {
        <<service>>
        +calcular_distancia(vetor_a: Dict~str, float~, vetor_b: Dict~str, float~) float
        +normalizar_influencia(distancia: float) Decimal
    }

    class AvaliadorConformidadeCerneService {
        <<service>>
        +avaliar_pratica(pratica: Pratica) str
        +avaliar_nivel(nivel: NivelMaturidade, anteriores: List~NivelMaturidade~) bool
    }

    class ClassificadorTagsService {
        <<service>>
        +sugerir_praticas(tags: Set~Tag~, regras: Dict) List~Pratica~
    }

    class IAcaoRepository {
        <<interface>>
        +salvar(acao: Acao) Acao
        +obter_por_id(id: UUID) Optional~Acao~
        +existe_duplicada(titulo: str, data: date, tipo: str) bool
    }

    class IPraticaRepository {
        <<interface>>
        +obter_por_codigo(codigo: str) Optional~Pratica~
        +obter_indicadores_consolidados() List~dict~
        +listar_ativas() List~Pratica~
    }

    class IEmpresaRepository {
        <<interface>>
        +salvar(empresa: Empresa) Empresa
        +obter_por_cnpj(cnpj: str) Optional~Empresa~
    }

    class DjangoAcaoRepository {
        -acao_mapper: object
        +salvar(acao: Acao) Acao
        +obter_por_id(id: UUID) Optional~Acao~
        +existe_duplicada(titulo: str, data: date, tipo: str) bool
    }

    class DjangoPraticaRepository {
        -pratica_mapper: object
        +obter_por_codigo(codigo: str) Optional~Pratica~
        +obter_indicadores_consolidados() List~dict~
        +listar_ativas() List~Pratica~
    }

    class DjangoEmpresaRepository {
        -empresa_mapper: object
        +salvar(empresa: Empresa) Empresa
        +obter_por_cnpj(cnpj: str) Optional~Empresa~
    }

    class CadastrarAcaoUseCase {
        <<useCase>>
        -IAcaoRepository acao_repo
        -IPraticaRepository pratica_repo
        +execute(dados: dict) Acao
    }

    class ImportarAcoesCsvUseCase {
        <<useCase>>
        -IAcaoRepository acao_repo
        -IPraticaRepository pratica_repo
        +execute(arquivo_csv: object) dict
    }

    class CalcularIndicadoresCerneUseCase {
        <<useCase>>
        -IPraticaRepository pratica_repo
        -AvaliadorConformidadeCerneService avaliador
        +execute() List~dict~
    }

    class CalcularDistanciaEuclidianaUseCase {
        <<useCase>>
        -IPraticaRepository pratica_repo
        -CalculadoraDistanciaEuclidianaService calculadora
        +execute() List~PraticaInfluencia~
    }

    class RegistrarMonitoramentoEmpresaUseCase {
        <<useCase>>
        -IEmpresaRepository empresa_repo
        +execute(empresa_id: int, dados: dict) MonitoramentoEmpresa
    }

    %% Inversao de Dependencia (Implementacao de Contratos)
    DjangoAcaoRepository ..|> IAcaoRepository
    DjangoPraticaRepository ..|> IPraticaRepository
    DjangoEmpresaRepository ..|> IEmpresaRepository

    %% Associacoes dos Casos de Uso
    CadastrarAcaoUseCase "1" --> "1" IAcaoRepository : utiliza
    CadastrarAcaoUseCase "1" --> "1" IPraticaRepository : consulta
    CadastrarAcaoUseCase ..> ClassificadorTagsService : solicita_sugestao

    ImportarAcoesCsvUseCase "1" --> "1" IAcaoRepository : persiste_lote
    ImportarAcoesCsvUseCase "1" --> "1" IPraticaRepository : consulta

    CalcularIndicadoresCerneUseCase "1" --> "1" IPraticaRepository : consulta
    CalcularIndicadoresCerneUseCase "1" --> "1" AvaliadorConformidadeCerneService : aciona

    CalcularDistanciaEuclidianaUseCase "1" --> "1" IPraticaRepository : consulta
    CalcularDistanciaEuclidianaUseCase "1" --> "1" CalculadoraDistanciaEuclidianaService : aciona

    RegistrarMonitoramentoEmpresaUseCase "1" --> "1" IEmpresaRepository : utiliza
```

---

## 4. Tabela de Persistência das Classes

| Classe | Persistente | Estratégia de Persistência | Chave Primária | Observações |
| :--- | :---: | :--- | :--- | :--- |
| `NivelMaturidade` | Sim | Tabela relacional `niveis` e tabela associativa `niveis_cumulatividade` no PostgreSQL (Neon), mapeadas via Django ORM (*Data Mapper*). | `id` (`SERIAL`); composta `(nivel_id, nivel_exigido_id)` em `niveis_cumulatividade` | Modela os 4 níveis de maturidade e seus pré-requisitos sem herança rígida. |
| `ProcessoChave` | Sim | Tabela relacional `processos_chave` no PostgreSQL (Neon), via Django ORM (*Data Mapper*). | `id` (`SERIAL`) | Possui `codigo` único (`UNIQUE`) e chave estrangeira `nivel_id`. |
| `Pratica` | Sim | Tabela relacional `praticas` no PostgreSQL (Neon), via Django ORM (*Data Mapper*). | `id` (`SERIAL`) | Armazena `codigo` único, tríade (*procedimento*, *métrica*, *aprendizado*) e `peso_qualitativo` como dados editáveis (`D01`). |
| `Acao` | Sim | Tabela relacional `acoes` e tabelas associativas `acoes_praticas`, `acoes_tags` e `acoes_empresas` no PostgreSQL (Neon), via *Data Mapper*. | `id` (`UUID`); chaves compostas nas associativas | Raiz de agregado; prevenção de duplicidade por `(titulo, data_acao, tipo_acao)`; campos de extensão CAEX/DICOM pendentes em `D02`. |
| `Evidencia` | Sim | Tabela relacional `evidencias` no PostgreSQL (Neon), via Django ORM (*Data Mapper*). | `id` (`UUID`) | Vinculada a `acoes` (`ON DELETE CASCADE`); guarda `url_arquivo` e `hash_sha256` (estratégia de storage pendente em `D06`). |
| `Tag` | Sim | Tabela relacional `tags` no PostgreSQL (Neon) associada via `acoes_tags`. | `id` (`SERIAL`) | Vocabulário controlado com `nome` único (`UNIQUE`). |
| `PraticaInfluencia` | Sim | Tabela relacional `praticas_influencias` no PostgreSQL (Neon), via Django ORM. | Composta `(pratica_origem_id, pratica_destino_id)` | Armazena `distancia_euclidiana` (`NUMERIC(8,4)`) e `grau_influencia` (`NUMERIC(5,2)`); calibração de pesos pendente em `D08`. |
| `Empresa` | Sim | Tabela relacional `empresas` no PostgreSQL (Neon) e associativa `acoes_empresas`, via *Data Mapper*. | `id` (`SERIAL`) | Possui `cnpj` único (`UNIQUE`) e `status` controlado (`incubada`, `graduada`, `desligada`). |
| `MonitoramentoEmpresa` | Sim | Tabela relacional `empresas_monitoramento` no PostgreSQL (Neon), via *Data Mapper*. | `id` (`SERIAL`) | Vinculada a `empresas` (`ON DELETE CASCADE`); persiste as notas dos 5 eixos (`0` a `10`) e parecer do consultor. |
| `Usuario` | Sim | Persistida em tabela de usuários no PostgreSQL (Neon) via mecanismo de autenticação do Django + JWT. | `id` (chave do modelo de autenticação) | Base para identificação e autorização RBAC dos acessos à aplicação e à API. |
| `AuditorCerne`, `Operador`, `GestorIncubadora`, `Administrador` | Sim | Mapeados por perfil/papel (`perfil`/`role`) vinculado à tabela de `Usuario` (*Single Table* / RBAC Django), sem tabelas físicas isoladas obrigatórias. | Herdada de `Usuario` (`id`) | Especializam permissões de acesso; restrições de escrita do perfil `Auditor` dependem de confirmação final (`D07`). |
| `CodigoPratica` | Não | Embutido como coluna escalar (`codigo VARCHAR(15)`) na tabela `praticas`. | Não aplicável | Objeto de Valor (*Value Object*) imutável responsável por validar o formato `X.Y.Z`. |
| `StatusAcao` | Não | Embutido como coluna escalar (`status_temporal VARCHAR(20)`) na tabela `acoes`. | Não aplicável | Objeto de Valor com restrição `CHECK` para os valores `passada`, `presente` e `planejada`. |
| `EixosAvaliacao` | Não | Embutido como cinco colunas numéricas (`eixo_empreendedor` a `eixo_gestao`) em `empresas_monitoramento`. | Não aplicável | Objeto de Valor que encapsula o cálculo de média e validação de intervalo (`0` a `10`). |
| `CalculadoraDistanciaEuclidianaService`, `AvaliadorConformidadeCerneService`, `ClassificadorTagsService` | Não | Executados em memória na camada de Domínio (`src/domain/services/`). | Não aplicável | Serviços de domínio puros em Python (*POPO*), sem estado persistido próprio. |
| `IAcaoRepository`, `IPraticaRepository`, `IEmpresaRepository` | Não | Contratos abstratos em memória na camada de Domínio (`src/domain/repositories/`). | Não aplicável | Interfaces que garantem a inversão de dependência da Clean Architecture. |
| `DjangoAcaoRepository`, `DjangoPraticaRepository`, `DjangoEmpresaRepository` | Não | Adaptadores de infraestrutura (`src/infrastructure/persistence/`) usando Django ORM e *Data Mapper*. | Não aplicável | Não representam dados próprios; traduzem entidades puras do domínio para modelos Django ORM no PostgreSQL. |
| `CadastrarAcaoUseCase`, `ImportarAcoesCsvUseCase`, `CalcularIndicadoresCerneUseCase`, `CalcularDistanciaEuclidianaUseCase`, `RegistrarMonitoramentoEmpresaUseCase` | Não | Orquestradores em memória na camada de Aplicação (`src/application/use_cases/`). | Não aplicável | Coordenam fluxos de negócio, repositórios e serviços; exposição REST depende da definição entre DRF e Django Ninja (`D03`). |
