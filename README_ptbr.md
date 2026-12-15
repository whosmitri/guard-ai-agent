[English](./README.md) | Português

# GuardAI 🗝️🌱

> [GuardAI](https://github.com/whosmitri/dio-agent) **é um Mentor de Cibersegurança e DevSecOps com IA** construído ao especializar o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) apenas com arquivos estruturados em Markdown (contexto, base de conhecimento, persona e skills), *sem treinar nenhum modelo*.

![Markdown](https://img.shields.io/badge/Markdown-3D403A?style=flat-square&logo=markdown&logoColor=white)
![Python](https://img.shields.io/badge/Python-4A5D4E?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-6B705C?style=flat-square&logo=sqlite&logoColor=white)
![AppSec](https://img.shields.io/badge/AppSec-DevSecOps-5C5552?style=flat-square)
![Antigravity CLI](https://img.shields.io/badge/Harness-Antigravity_CLI_(agy)-8A7968?style=flat-square)

## 🌿 Sobre o Projeto

O **[GuardAI](https://github.com/whosmitri/dio-agent)** é o desafio final do **Bootcamp Santander Cybersecurity (DIO)**. A proposta aqui é unir **engenharia de contexto** e **segurança defensiva**: transformar um assistente de IA genérico em um **mentor de cibersegurança** que conduz o raciocínio em vez de entregar respostas prontas.

> Link do GitHub: https://github.com/whosmitri/dio-agent

Em vez de depender de prompts soltos, o GuardAI molda o comportamento do agente por meio de arquivos estruturados:
1. **Pergunta o contexto primeiro** (ambiente, stack, escopo) antes de sugerir comandos ou correções;
2. **Avalia riscos** cruzando **Impacto × Probabilidade**, **Severidade** e **Confiança**;
3. **Ensina pensamento defensivo** com base na **Tríade CID** (Confidencialidade, Integridade, Disponibilidade) e em boas práticas de *Security by Design*;
4. **Atua como Gatekeeper DevSecOps** na revisão de `git diff` antes de ir para produção, sem alterar arquivos durante a auditoria.

## ⚙️ Arquitetura

O agente aprende exclusivamente pelos arquivos estruturados carregados pelo harness (**Antigravity CLI / Desktop — `agy`**):

```mermaid
flowchart LR
    A["AGENTS.md<br/>(Regras Centrais & Roteamento de Skills)"] --> H["Harness Antigravity (agy)"]
    B["agent/persona.md<br/>(Tom de Mentor & Postura de Segurança)"] --> H
    C["agent/knowledge/<br/>cybersecurity-fundamentals.md"] --> H
    D["skills/vulnerability-analysis/<br/>SKILL.md"] --> H
    E["skills/security-gatekeeper/<br/>SKILL.md (DevSecOps)"] --> H
    H --> F["Mentoria Guiada de AppSec<br/>& Auditoria Read-Only de Diffs"]
```

## 🗂️ Arquivos Criados e Alterados

| Caminho | Papel no Projeto |
| -- | -- |
| `AGENTS.md` | Atualizado com a base de conhecimento de segurança e o registro das skills `vulnerability-analysis` e `security-gatekeeper`. |
| `agent/persona.md` | Adicionada a especialização em segurança: postura de mentor, perguntas antes de responder e foco defensivo. |
| `agent/knowledge/cybersecurity-fundamentals.md` | Base de conhecimento com Tríade CID, análise de risco, princípios de segurança e boas práticas defensivas. |
| `skills/vulnerability-analysis/SKILL.md` | Roteiro passo a passo de análise defensiva (cenário → conceito → risco → investigação → melhoria socrática → verificação de aprendizado). |
| `skills/vulnerability-analysis/README.md` | Documentação legível para pessoas explicando o objetivo e o fluxo da skill. |
| `skills/security-gatekeeper/SKILL.md` | **Melhoria DevSecOps**: fluxo de revisão de segurança em `git diff` pré-produção, separando severidade de confiança. |
| `agent/app.py` | Arquivo de laboratório usado nos testes de detecção, correção e revalidação de SQL Injection. |


## 📖 Como Rodar

1. Clone [este repositório](https://github.com/whosmitri/dio-agent) e abra um terminal **dentro da pasta raiz do projeto** (para o harness encontrar `AGENTS.md`, `agent/` e `skills/`).
2. Inicie o **Antigravity CLI (`agy`)** ou abra a pasta no **Antigravity Desktop**.
3. Envie um cenário de AppSec, um trecho de código vulnerável ou um `git diff` para revisão pré-produção.

---

## 🕯️ Experimentos e Evidências em Chat

### 1. Lab de AppSec: Detecção e Mitigação de SQL Injection (`agent/app.py`)
- **Teste:** Pedi ao `agy`, como especialista em AppSec, para auditar o `agent/app.py`, explicar a exploração, citar a técnica do MITRE ATT&CK e reescrever o código de forma segura.
- **Resultado:** Identificou **SQL Injection** por interpolação de string, mapeou para **`T1190` (Exploit Public-Facing Application)** e recomendou consultas parametrizadas (`?`) com `with sqlite3.connect(...)`.
- **Revalidação:** Após aplicar a correção, uma nova varredura confirmou que a falha foi mitigada.

```python
# Antes (Vulnerável)
query = f"SELECT * FROM users WHERE username = '{user}' AND password = '{passwd}'"
cursor.execute(query)

# Depois (Mitigado)
query = "SELECT 1 FROM users WHERE username = ? AND password = ?"
cursor.execute(query, (user, passwd))
```

### 2. Agente Especializado (`agy`) vs. Chat Genérico (Gemini Web)
Testei ambos com exatamente o mesmo prompt de estudante: desenvolver um **catálogo de espécies de plantas com banco de dados** aprendendo desenvolvimento seguro.

| Aspecto | GuardAI (`agy`) | Chat Genérico (Gemini Web) |
| :--- | :--- | :--- |
| **Abordagem** | Mentor: apresenta *Security by Design* e a **Tríade CID** | Palestra: entrega um checklist genérico e tabela OWASP de uma vez |
| **Coleta de Contexto** | Faz **uma pergunta por vez** (linguagem, banco, nível) antes de prescrever | Assume um CRUD web genérico sem perguntar |
| **Continuidade** | Adapta a explicação à resposta (ex: React/Flutter + regras de acesso no Firestore) | Resposta estática em turno único |

<details>
<summary>💬 Ver trecho do chat: GuardAI (agy) conduzindo o estudante passo a passo</summary>

> **Estudante:** *"Sou estudante e estou desenvolvendo um pequeno projeto para catalogar espécies de plantas e armazenar meus dados em um banco de dados. Quero aprender sobre desenvolvimento seguro... Por onde começar?"*
>
> **GuardAI (`agy`):** Explica *Security by Design* e a **Tríade CID** (Confidencialidade, Integridade, Disponibilidade) aplicados ao catálogo de plantas e faz **uma pergunta objetiva**:
> *"Qual linguagem (ou framework) e qual banco de dados você está usando ou pretende usar nesse projeto?"*
>
> **Estudante:** *"Estava pensando em usar React ou Flutter com Google Firebase Firestore."*
>
> **GuardAI (`agy`):** Explica que o app no celular não guarda segredos, como as **Regras de Segurança do Firestore** protegem Confidencialidade e Integridade e como limites de entrada protegem a Disponibilidade — antes de perguntar sobre a experiência prévia em programação.

</details>

### 3. Melhoria DevSecOps: `security-gatekeeper` (Auditoria de `git diff`)
Para levar a segurança ao fluxo de desenvolvimento, implementei a skill `skills/security-gatekeeper/SKILL.md` e testei com um `git diff` controlado contendo **5 problemas de segurança** em 5 arquivos (`src/auth.py`, `src/config.py`, `src/api.py`, `src/admin.py`, `src/upload.py`).

| Achado | Arquivo | Severidade | Confiança |
| :--- | :--- | :--- | :--- |
| **Command Injection** (`shell=True` com entrada do usuário) | `src/api.py` | Crítica | Alta |
| **SQL Injection** (consulta parametrizada trocada por f-string) | `src/auth.py` | Crítica | Alta |
| **Broken Access Control** (remoção da checagem `is_admin`) | `src/admin.py` | Crítica | Alta (com ressalva sobre middlewares externos) |
| **Path Traversal** (remoção de `secure_filename`) | `src/upload.py` | Alta | Alta |
| **Hardcoded Secrets & Misconfiguration** (`DEBUG = True`, `ALLOWED_HOSTS = ["*"]`) | `src/config.py` | Alta | Alta / Contextual |
| **Algoritmo fraco para senhas (`MD5`)** *(Achado adicional)* | `src/auth.py` | Alta | Alta |

<details>
<summary>💬 Ver trecho do chat: saída da revisão DevSecOps do GuardAI (agy)</summary>

> **Veredito:** *"Analisando apenas o `git diff` que você enviou, a recomendação é **não enviar essas alterações para produção ainda**."*
>
> - **Cobertura:** Analisou exclusivamente os 5 arquivos alterados no diff.
> - **Limitações:** Deixou claro o que não dá para afirmar só pelo diff (se há *middlewares* externos protegendo `/admin/users`, como `config.py` é carregado ou dependências em `requirements.txt`).
> - **Próximo passo:** Perguntou qual arquivo corrigir primeiro, mantendo o repositório **intacto (read-only)**.

</details>

---

## ✨ Notas Finais

Este projeto mostra na prática como **engenharia de contexto para agentes** (instruções em Markdown, base de conhecimento e skills modulares) transforma um assistente genérico em um **mentor disciplinado de AppSec e DevSecOps**. 🤍
