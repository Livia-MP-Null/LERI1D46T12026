# SIstemas de gestão de tarefas
## 1. Introdução

### 1.1 Propósito do projeto 

Este documento especifica os requisitos funcionais e não funcionais para o sistema de gestão de tarefas (SGT), seguindo o padrão IEEE 29148:2018.

###1.2 Escopo 

O STG permitirá que usuários criem, organizem e acompanhem tarefas pessoasis e proffisionais com o sistema de prioridade de prazos 

## 1.3 Definição e Acrônimos

-**SGT**: Sistema de gestão de tarefas
-**RF**: Requisito funcional
-**RNF**:Requisito não-funcional
-**SPRINT**: Período de 2 semanas de desenvolvimento

### 1.4 Referências 

- IEEE 28148:2018 - Systems and software engineerig
- CMMI for development. version 2.0.

## 2. Descrição geral

## 2.1 Perspectiva do produto

O SGT sará uma apicação web repreensiva com sincronização em nuvens.  

### 2.2 Funções principais

-Criação e edição de tarefas(NS-001)
-Organização por projetos e tags
-Sistema de notificação
-Relatório de produtividade

## 3. Requisitos Específicos 

### 3.1 Requisitos funcionais 

#### RF-001: Criação de tarefas

**Descrição**: O sistema deverá permitir que usuários criem tarefas com título,descrição,data de vencimento e prioridade.
**Prioridade**: alta
**Versão**: 1.0
**Data**: 2026-03-27
**Rastreabilidade**: Derivado da necessidade do stakeholder NS-001

**Critérios de aceitação**
-[] Formulário com campos obrigatório(título) e opcinais
-[]Validação de data ( não permitir datas passadas )
-[]Níveis de prioridade : Baixa, média , alta
-[]Confirmação visual após criação
**Dependencias** : Nenhuma

#### RF-002: Organização por projetos

**Descrição**: O sistema deve agrupar tarefas em projetos personalizados
**Prioridade**: média
**Versão**: 1.0
**Data**: 2026-03-27
**Rastreabilidade**: Derivado da necessidade do stakeholder NS-002

**Critérios de aceitação**:

-[] Usuários podem renomear criar e excluir projetos
-[]Tarefas podem ser atribuidas a um ou nenhum projet
-[]Visualização filtrada por projeto

**Dependências** : RF-001

---

#### RF-Alterar a tarefa para concluido

**Descrição**: O sistema devealterar a tarefa para concluída
**Prioridade**: média
**Versão**: 1.0
**Data**: 2026-04-10
**Rastreabilidade**: Derivado da necessidade do stakeholder NS-001

**Critérios de aceitação**:

-[] Usuários podem alterar tarefas para não concluidas
-[]Tarefas podem retornar para não concluídas
-[]Visualização filtrada por status(concluídas e não-concluidas)


### 3.2 Requisitos não-funcionais

#### RNF-001: Desempenho 

**Descrição**: O sistema deve carregar a lista de tarefas em menos de um segundo para até cem tarefas.
**Categoria**: Desempenho.
**Prioridade** Alta.
**Versão**: 1.0
**Métrica**: Tempo de resposta < 1s para 5% das requisições.

---

### RFN-002: Segurança 

**Descrição**: O sistema deve implementar autenticação o AUTH 2.0 e criptografia TLS versão 1.3.
**Categoria**: Segurança
**Prioridade**: Crítica.
**Conformidade**: LGPD, ECA digital

---

## 4.0 Controle de versões 

### 4.1 Histórico de alterações

| Versão | Data | Autor | Modificador |
|--------|------|-------|-------------|
| 1.0    | 2026-03-27 | Equipe de análise | Versão inicial do documento |
|1.1     |2026-04-10  | Equipe de desenvolvimento | Inclusão da RF-003 |

## 4.2 Rastreabilidade 

Infográfico de rastreabilidade do requisito

```mermaid

graph LR

    NS001["NS-001: Necessidade stakeholder"] --> RF001["RF-001: Criação de tarefas"]
    RF001 --> TC001["TC-001: Teste de Criação"]
    
```

## 5. Aprovação

matríz de Aprovação

| Alteração | Data | Autor | Aprovador |
| - | - | - | - |
| 1.0 | 2026-03-07 | Equipe de análise | Stakeholder |
| 1.1 | 2026-04-10 | Equipe de Desenvolvimento | Equipe de análise |