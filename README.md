# Meu Controle

<p align="center">
  <img src="docs/imagens/logo.png" width="180">
</p>

<h1 align="center">Meu Controle</h1>

<p align="center">
Aplicativo Android para gerenciamento financeiro pessoal e familiar desenvolvido como Projeto Integrador do curso de Análise e Desenvolvimento de Sistemas da PUC Goiás.
</p>

---

# Sobre o Projeto

O **Meu Controle** é uma aplicação móvel Android desenvolvida para auxiliar usuários no gerenciamento de receitas, despesas, vencimentos, lembretes financeiros e acompanhamento de saldo previsto.

A solução foi projetada para funcionar tanto de forma individual quanto colaborativa, por meio de grupos familiares, permitindo compartilhamento de informações financeiras entre usuários.

## Proposta de Valor

> **"Registre, acompanhe e organize suas receitas e despesas em um só lugar."**

---

# Justificativa

Muitas pessoas possuem dificuldades para organizar receitas, despesas e compromissos financeiros, utilizando anotações dispersas, planilhas ou apenas a memória para realizar esse controle.

O aplicativo Meu Controle foi criado para centralizar essas informações, oferecendo uma ferramenta prática, acessível e integrada para planejamento financeiro pessoal e familiar.

---

# Objetivo Geral

Desenvolver uma aplicação móvel Android para gerenciamento financeiro pessoal e familiar, permitindo o controle, acompanhamento e compartilhamento de informações financeiras.

## Objetivos Específicos

- Gerenciar receitas e despesas.
- Organizar movimentações por categorias.
- Fornecer visão consolidada da situação financeira.
- Exibir saldo previsto por período.
- Disponibilizar calendário financeiro.
- Gerenciar lembretes e notificações.
- Compartilhar informações por meio de grupos familiares.
- Sincronizar informações em nuvem.
- Operar em modo offline-first.

---

# Público-Alvo

- Estudantes
- Trabalhadores
- Profissionais autônomos
- Famílias
- Pessoas interessadas em educação e planejamento financeiro

---

# Tecnologias Utilizadas

## Aplicativo

- Android Studio 2026.1
- Java 11
- XML
- Material Design 3

## Persistência Local

- Room Database 2.7.2
- SQLite

## Persistência Remota

- Firebase Authentication
- Firebase Firestore

## APIs

- BrasilAPI

## Recursos Nativos

- AlarmManager
- NotificationManagerCompat
- BootReceiver

## Arquitetura

- MVVM
- Repository Pattern
- DAO Pattern
- ViewModel
- LiveData

## Qualidade

- JUnit 4
- Espresso
- AndroidX Test

---

# Arquitetura do Sistema

A aplicação utiliza o padrão arquitetural **MVVM (Model-View-ViewModel)**.

```text
Activity
↓
ViewModel
↓
Repository
↓
DAO
↓
Room Database
```

### Benefícios

- Separação de responsabilidades.
- Baixo acoplamento.
- Facilidade de manutenção.
- Escalabilidade.
- Testabilidade.

---

# Modelagem de Dados

## Visão Geral

Entidades principais:

- Usuario
- Conta
- Categoria
- Lembrete
- GrupoFamiliar
- ConviteFamiliar

## Diagrama de Classes

```mermaid
classDiagram

class Usuario
class GrupoFamiliar
class ConviteFamiliar
class Conta
class Categoria
class Lembrete

Usuario "1" --> "*" Conta
Usuario "1" --> "0..1" GrupoFamiliar
GrupoFamiliar "1" --> "*" Conta
GrupoFamiliar "1" --> "*" Categoria
GrupoFamiliar "1" --> "*" ConviteFamiliar
Conta "1" --> "0..1" Lembrete
Categoria "1" --> "*" Conta
```

## DER

```mermaid
erDiagram

USUARIO ||--o{ CONTA : possui
USUARIO ||--o| GRUPO_FAMILIAR : participa
GRUPO_FAMILIAR ||--o{ CONTA : compartilha
GRUPO_FAMILIAR ||--o{ CATEGORIA : compartilha
GRUPO_FAMILIAR ||--o{ CONVITE_FAMILIAR : gera
CONTA ||--o| LEMBRETE : gera
CATEGORIA ||--o{ CONTA : classifica
```

## Fluxo de Persistência e Sincronização

```mermaid
flowchart TD

A[Activity]
B[ViewModel]
C[Repository]
D[Room Database]
E[Sincronizador]
F[Firebase Firestore]

A --> B
B --> C
C --> D

D --> E
E --> F

F --> E
E --> D
```

## Dicionário Simplificado de Dados

| Entidade | Campos Principais |
|-----------|-----------|
| Usuario | id, nome, email, perfil, grupoId |
| Conta | id, descricao, valor, vencimento, categoria, tipo, status |
| Categoria | id, nome, tipo |
| Lembrete | id, titulo, mensagem, dataHora |
| GrupoFamiliar | id, nome |
| ConviteFamiliar | id, grupoId, emailDestino, status |

## Considerações Técnicas

- Operação Offline-First.
- Persistência local com Room Database.
- Sincronização remota com Firebase Firestore.
- Compartilhamento financeiro familiar.
- Integração com API externa.
- Notificações locais automáticas.

---

# Funcionalidades Implementadas

## Login

<p align="center">
  <img src="docs/imagens/login.png" width="280">
</p>

## Cadastro de Usuário

<p align="center">
  <img src="docs/imagens/cadastro.png" width="280">
</p>

## Dashboard Financeiro

<p align="center">
  <img src="docs/imagens/dashboard.png" width="280">
</p>

### Recursos

- Saldo previsto.
- Receitas.
- Despesas.
- Indicadores financeiros.
- Visão consolidada.

---

## Receitas

<p align="center">
  <img src="docs/imagens/receitas.png" width="280">
</p>

<p align="center">
  <img src="docs/imagens/nova-receita.png" width="280">
</p>

### Recursos

- Cadastro.
- Consulta.
- Alteração.
- Exclusão.
- Busca.
- Filtro por categoria.
- Lembretes.

---

## Despesas

<p align="center">
  <img src="docs/imagens/despesas.png" width="280">
</p>

<p align="center">
  <img src="docs/imagens/nova-despesa.png" width="280">
</p>

### Recursos

- Cadastro.
- Consulta.
- Alteração.
- Exclusão.
- Busca.
- Filtros.
- Lembretes.

---

## Categorias

<p align="center">
  <img src="docs/imagens/categorias.png" width="280">
</p>

### Recursos

- Categorias padrão.
- Categorias personalizadas.
- Busca.
- Organização por tipo.

---

## Calendário Financeiro

<p align="center">
  <img src="docs/imagens/calendario.png" width="280">
</p>

### Recursos

- Visualização por data.
- Integração com feriados nacionais.
- Controle de vencimentos.
- Acesso aos lembretes.

---

## Perfil Individual

<p align="center">
  <img src="docs/imagens/perfil-individual.png" width="280">
</p>

---

## Perfil Familiar

<p align="center">
  <img src="docs/imagens/perfil-familiar.png" width="280">
</p>

### Recursos

- Compartilhamento financeiro.
- Gestão de membros.
- Convites.
- Saída do grupo.
- Visão compartilhada de receitas, despesas e lembretes.

---

## Convites Familiares

### Adicionar Membro

<p align="center">
  <img src="docs/imagens/convite-familiar.png" width="280">
</p>

### Aceitar Convite

<p align="center">
  <img src="docs/imagens/aceite-convite.png" width="280">
</p>

---

# Integrações

## Firebase Authentication

- Cadastro de usuários.
- Login.
- Persistência de sessão.
- Controle de autenticação.

## Firebase Firestore

- Persistência remota.
- Sincronização em nuvem.
- Compartilhamento familiar.

## BrasilAPI

- Consulta de feriados nacionais.
- Integração com calendário financeiro.

---

# Recursos Nativos

## AlarmManager

Responsável pelo agendamento de lembretes financeiros.

## NotificationManagerCompat

Responsável pela exibição das notificações locais.

## BootReceiver

Responsável pela restauração automática dos alarmes após reinicialização do dispositivo.

---

# Como Executar o Projeto

## Pré-requisitos

- Android Studio 2026.1+
- JDK 11
- Android SDK API 26+
- Firebase configurado

## Clonar o Repositório

```bash
git clone https://github.com/ezpaiva/meu_controle.git
```

## Abrir o Projeto

- File → Open
- Selecionar a pasta do projeto
- Aguardar sincronização do Gradle

## Configurar Firebase

Adicionar o arquivo:

```text
app/google-services.json
```

O arquivo não deve ser versionado.

## Executar

Selecionar um emulador ou dispositivo físico e clicar em:

```text
Run ▶
```

---

# Estrutura do Projeto

```text
br.com.meucontrole

├── activities
├── adapters
├── dao
├── database
├── models
├── repositories
├── services
├── viewmodels
├── utils
├── interfaces
└── config
```

---

# Testes

## Testes Unitários

- Regras de negócio.
- Utilitários.
- Formatações.
- Validações.

## Testes Instrumentados

- Navegação.
- Interface.
- Persistência.

## Resultado

✅ Todos os testes executados com sucesso.

---

# Requisitos Acadêmicos Atendidos

| Requisito | Descrição | Status |
|-----------|-----------|---------|
| R1 | Mínimo de 6 telas funcionais para navegação e utilização do sistema | ✅ |
| R2 | Autenticação com dois perfis distintos (Individual e Familiar) | ✅ |
| R3 | CRUD completo em pelo menos duas entidades do sistema | ✅ |
| R4 | Implementação de regras de negócio não triviais | ✅ |
| R5 | Persistência local dos dados utilizando banco de dados embarcado | ✅ |
| R6 | Persistência remota e sincronização em nuvem | ✅ |
| R7 | Integração com API externa | ✅ |
| R8 | Utilização de recursos nativos do dispositivo Android | ✅ |
| R9 | Implementação de filtros, busca e visão consolidada dos dados | ✅ |
| R10 | Tratamento de erros, estados de carregamento e estados vazios | ✅ |
| R11 | Usabilidade, acessibilidade e suporte aos temas claro e escuro | ✅ |
| R12 | Arquitetura organizada em camadas (MVVM, Repository e DAO Pattern) | ✅ |
| R13 | Controle de versão utilizando Git e GitHub | ✅ |
| R14 | Geração de APK/AAB e validação em dispositivo físico | ✅ |



### R1 – Múltiplas Telas Funcionais
- Login
- Cadastro
- Dashboard
- Receitas
- Despesas
- Calendário
- Categorias
- Perfil Individual
- Perfil Familiar
- Lembretes

### R2 – Dois Perfis de Usuário
- Perfil Individual
- Perfil Familiar com compartilhamento financeiro

### R3 – CRUD Completo
**Entidades contempladas:**
- Receitas
- Despesas
- Categorias
- Lembretes

### R4 – Regras de Negócio
- Armazenamento monetário em centavos
- Compartilhamento por grupo familiar
- Categorias padrão não removíveis
- Notificações automáticas para lembretes financeiros
- Controle de acesso por perfil

### R5 – Persistência Local
- Room Database
- SQLite
- Operação Offline-First

### R6 – Persistência Remota
- Firebase Authentication
- Firebase Firestore
- Sincronização de dados
- Compartilhamento familiar

### R7 – Integração Externa
- BrasilAPI para consulta de feriados nacionais

### R8 – Recursos Nativos
- NotificationManagerCompat
- AlarmManager
- BootReceiver

### R9 – Busca e Visão Consolidada
- Busca textual
- Filtro por categoria
- Dashboard Financeiro
- Calendário Financeiro

### R10 – Tratamento de Erros
- Validação de formulários
- Campos obrigatórios
- Estados vazios
- Tratamento de falhas de autenticação
- Tratamento de falhas de sincronização

### R11 – Usabilidade
- Material Design 3
- Tema Claro/Escuro
- Navegação simplificada
- Componentes acessíveis

### R12 – Arquitetura em Camadas

```text
Activity
↓
ViewModel
↓
Repository
↓
DAO
↓
Room Database
```

### Equipe

### Projeto Integrador ADS – PUC Goiás
- Cauê Antônio Gomes de Oliveira
- Ezequiel Ribeiro de Paiva

---

# Licença

Projeto acadêmico desenvolvido para fins educacionais na Pontifícia Universidade Católica de Goiás (PUC Goiás).
