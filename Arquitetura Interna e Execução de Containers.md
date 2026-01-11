# 🧪 Docker: Arquitetura Interna e Execução de Containers

---

## 📌 Visão Geral

Este documento aprofunda o estudo do **Docker** a partir de dois eixos complementares:

1. **Arquitetura interna e conceitos fundamentais**  
2. **Execução prática de containers e sua relação direta com o Sistema Operacional**

O foco deixa de ser apenas *o que é Docker* e passa a ser **como o Docker funciona** e **o que realmente acontece no nível do SO quando um container é executado**.

---

## 🎯 Objetivo Geral

Capacitar o estudante a:

- Compreender a **arquitetura do Docker**
- Dominar o **vocabulário técnico fundamental**
- Relacionar Docker com **processos, memória e kernel**
- Entender containers como **entidades reais do sistema operacional**
- Explicar Docker conceitualmente, mesmo sem executar comandos

---

## 🧠 1. Revisão Conceitual Essencial

Antes de avançar, é importante reforçar alguns pontos fundamentais:

- Containers **não substituem** o sistema operacional
- Docker **depende diretamente do kernel**, especialmente do Linux
- Containers são uma forma de **isolamento de processos**
- Docker aplica conceitos clássicos de Sistemas Operacionais

Esses pontos são a base para entender sua arquitetura e execução.

---

## 🏗 2. Arquitetura do Docker

A arquitetura do Docker é baseada em um **modelo cliente–servidor**, no qual diferentes componentes cooperam para criar e executar containers.

---

### 2.1 Docker Client

O **Docker Client** é a interface utilizada pelo usuário.

Responsabilidades:
- Enviar comandos
- Solicitar criação de imagens
- Solicitar execução de containers

O cliente **não executa containers diretamente**. Ele apenas se comunica com o daemon.

---

### 2.2 Docker Daemon

O **Docker Daemon** é o componente central da arquitetura.

Ele é responsável por:
- Criar imagens
- Executar containers
- Gerenciar redes e volumes
- Controlar o ciclo de vida dos containers

O daemon interage diretamente com:
- Kernel do SO
- Sistema de arquivos
- Processos
- Recursos de hardware

---

### 2.3 Docker Registry

O **Docker Registry** é um repositório de imagens.

Funções:
- Armazenar imagens Docker
- Distribuir imagens
- Permitir versionamento

O registry mais conhecido é o **Docker Hub**, mas existem registries privados.

---

### 2.4 Fluxo Geral de Funcionamento

1. Usuário envia comando via Docker Client  
2. Client se comunica com o Docker Daemon  
3. Daemon verifica imagens localmente  
4. Se necessário, consulta o Registry  
5. Daemon cria e executa o container  
6. O container passa a existir como entidade do SO  

---

## 📦 3. Conceitos Fundamentais do Docker

---

### 3.1 Imagem Docker

Uma **imagem Docker** é um **modelo imutável** que contém:

- Aplicação
- Dependências
- Configurações
- Metadados

Características importantes:
- Não executa sozinha
- É somente leitura
- Pode ser reutilizada inúmeras vezes

👉 Analogia comum: **imagem → classe**

---

### 3.2 Container Docker

Um **container** é uma **instância em execução** de uma imagem.

Características:
- Possui ciclo de vida
- Consome CPU e memória
- Existe enquanto está em execução
- Pode ser criado, parado e removido

👉 Analogia comum: **container → objeto**

---

### 3.3 Imagem × Container

| Aspecto | Imagem | Container |
|------|-------|----------|
| Natureza | Estática | Dinâmica |
| Execução | Não executa | Executa |
| Mutabilidade | Imutável | Temporária |
| Relação | Modelo | Instância |

---

### 3.4 Dockerfile (Conceito)

O **Dockerfile** é uma descrição declarativa que define **como uma imagem é construída**.

Ele especifica:
- Imagem base
- Dependências
- Comandos de configuração
- Comportamento padrão

Neste contexto, o Dockerfile é entendido **conceitualmente**, não como código.

---

### 3.5 Docker Hub

O **Docker Hub** é um registry público que:
- Centraliza imagens
- Facilita compartilhamento
- Permite reutilização de soluções prontas

Ele desempenha papel semelhante a um **repositório de software**, mas voltado a ambientes completos.

---

## ▶️ 4. Execução de Containers e o Sistema Operacional

Quando um container é executado, **não ocorre mágica**. O que ocorre é:

- Criação de um processo
- Isolamento via kernel
- Controle de recursos
- Associação a uma imagem

---

### 4.1 Container como Processo

Do ponto de vista do SO:
- Um container é um **processo (ou conjunto de processos)**
- Ele aparece na tabela de processos
- Possui PID
- Consome CPU e memória reais

Docker apenas organiza e isola esses processos.

---

### 4.2 Ciclo de Vida de um Container

1. Criação  
2. Execução  
3. Pausa ou parada  
4. Finalização  
5. Remoção  

Ao ser parado:
- O processo é encerrado
- O estado não persiste automaticamente
- O container pode ser descartado

👉 Por isso, containers são considerados **descartáveis**.

---

### 4.3 Uso de Recursos

Cada container:
- Consome CPU
- Utiliza memória
- Pode ter limites definidos
- É controlado pelo kernel via cgroups

O isolamento garante que um container não afete negativamente os demais.

---

## 🔗 5. Conexão Direta com Sistemas Operacionais

Docker reforça e aplica diretamente conceitos clássicos de SO:

- **Processos** → containers são processos isolados  
- **Memória** → uso controlado e limitado  
- **Kernel** → base de funcionamento  
- **Gerenciamento de recursos** → cgroups  
- **Virtualização leve** → isolamento sem SO completo  

Docker não é um tema externo, mas uma **aplicação prática moderna de Sistemas Operacionais**.

---

## 🧠 6. Discussões Conceituais Importantes

### Por que containers são descartáveis?

Porque:
- Não armazenam estado por padrão
- São fáceis de recriar
- Facilitam escalabilidade e recuperação

---

### Onde um container “vive” no SO?

- Na tabela de processos
- No sistema de arquivos
- Sob controle do kernel
- Como entidade real do sistema

---

## ✅ Resultados Esperados

Após este conteúdo, o estudante deve:

- Entender como o Docker funciona internamente
- Dominar os conceitos de imagem, container, registry e Dockerfile
- Relacionar containers a processos do SO
- Explicar Docker sem recorrer a comandos
- Reconhecer Docker como aplicação direta de Sistemas Operacionais

---

## 📚 Considerações Finais

O Docker representa a consolidação de conceitos clássicos de Sistemas Operacionais aplicados a um contexto moderno de desenvolvimento e infraestrutura.

Estudar Docker sob essa ótica fortalece a compreensão de:
- Processos
- Isolamento
- Gerenciamento de memória
- Arquiteturas modernas de software
- Administração de sistemas

Docker não é apenas uma ferramenta — é uma **expressão prática do funcionamento interno dos Sistemas Operacionais modernos**.
