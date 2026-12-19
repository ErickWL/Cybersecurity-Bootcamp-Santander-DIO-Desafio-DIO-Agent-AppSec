# DIO Agent — Especialização em Análise de Vulnerabilidades (AppSec & Blue Team)

Projeto desenvolvido como desafio prático do **Bootcamp Cibersegurança (Santander & DIO)**. O objetivo é evoluir o repositório base do **DIO Agent** para atuar como um mentor de segurança da informação, utilizando engenharia de contexto (persona, base de conhecimento e skill) para analisar falhas, classificar riscos e orientar correções defensivas.

---

## 🎯 Especialização e Motivação

O agente foi especializado em **Análise de Vulnerabilidades e Segurança Defensiva**. Em vez de simplesmente entregar códigos prontos ou comandos soltos, ele foi instruído a:

1. **Entender o contexto** antes de sugerir qualquer ação (ambiente, sistema, tecnologia e evidências);
2. **Explicar o conceito** por trás da falha e qual princípio de segurança é afetado;
3. **Classificar o risco** com base em impacto e probabilidade (`Baixa`, `Média`, `Alta`, `Crítica`);
4. **Orientar melhorias defensivas** com referências técnicas de mercado e verificação do aprendizado.

---

## 📂 Arquivos Criados e Alterados

A estrutura do projeto foi organizada da seguinte forma:

```text
.
├── agent/
│   ├── persona.md                              # Identidade, tom de voz e postura consultiva em segurança
│   ├── knowledge/
│   │   └── security-basics.md                  # Base de conhecimento evoluída (CIA, critérios de risco, OWASP/CWE/CVSS/MITRE)
│   └── skills/
│       └── vulnerability_analysis/
│           ├── SKILL.md                        # Roteiro operacional e regras defensivas da skill
│           └── readme.md                       # Documentação humana da skill
├── AGENTS.md                                   # Registro da skill de segurança e gatilhos de uso
├── app.py                                      # Script de login (vulnerável inicialmente e corrigido com query parametrizada)
├── SECURITY-REVIEW.md                          # Relatório técnico da revisão de segurança do app.py
├── images/                                     # Prints das análises e testes executados
├── .gitignore                                  # Ignora __pycache__, .env, bancos locais e arquivos temporários
└── README.md
```

### Resumo das alterações
* **`agent/skills/vulnerability_analysis/SKILL.md`**: roteiro passo a passo para análise defensiva (cenário → conceito → risco → investigação → melhorias → verificação de aprendizado), além das regras do que o agente nunca/sempre deve fazer.
* **`agent/skills/vulnerability_analysis/readme.md`**: explicação da finalidade da skill para leitura humana.
* **`agent/knowledge/security-basics.md`**: base conceitual de segurança da informação.
* **`agent/persona.md`**: definição do perfil de mentor técnico, direto e didático, com foco em segurança defensiva.
* **`AGENTS.md`**: inclusão da seção `Security Skills` indicando quando acionar a habilidade `vulnerability-analysis`.
* **`app.py` e `SECURITY-REVIEW.md`**: validação prática de uma falha real de SQL Injection e registro formal do achado.

---

## 🚀 Melhoria Escolhida

Além de reproduzir a estrutura base do desafio, o arquivo **`agent/knowledge/security-basics.md`** foi expandido para tornar as análises mais realistas e consistentes:

* Critérios objetivos para classificar severidade (**Baixa, Média, Alta e Crítica**);
* Inclusão de **Menor Privilégio (PoLP)** e **Defesa em Profundidade** junto à tríade CIA;
* Referências a frameworks padrão de mercado: **OWASP Top 10**, **CWE**, **CVE/CVSS** e **MITRE ATT&CK**;
* Fluxo básico de investigação defensiva para diferenciar hipóteses de falhas confirmadas.

---

## ⚙️ Como Executar (com GitHub Copilot no VS Code)

Neste projeto, o agente foi executado utilizando o **GitHub Copilot Chat (no VS Code)** em vez do Hermes, aproveitando os próprios arquivos Markdown do repositório como contexto:

1. Clone este repositório e abra a pasta no **VS Code**.
2. Abra o **GitHub Copilot Chat** (preferencialmente no modo **Agent** ou **Ask**).
3. Referencie os arquivos do agente no prompt (usando `#file:`) ou garanta que o Copilot tenha acesso ao workspace:
   * `#file:AGENTS.md`
   * `#file:agent/persona.md`
   * `#file:agent/knowledge/security-basics.md`
   * `#file:agent/skills/vulnerability_analysis/SKILL.md`
4. Envie um prompt de análise de código (ex.: revisão do `app.py`) ou de cenário de infraestrutura (ex.: servidor Ubuntu de laboratório exposto na internet).

---

## 🧪 Evidências e Testes

### 1. Análise e correção de SQL Injection (`app.py`)
* **Prompt utilizado:** atuando como Especialista em AppSec, ler `app.py`, identificar a vulnerabilidade crítica, explicar a exploração, citar a técnica no MITRE ATT&CK e reescrever de forma segura.
* **Resultado:** o agente identificou **SQL Injection** nas linhas 7–9 com severidade **CRITICAL**, mapeou para **T1190 — Exploit Public-Facing Application** (MITRE ATT&CK), aplicou consultas parametrizadas, gerou o relatório `SECURITY-REVIEW.md` e recomendou migração de senhas em texto puro para hash seguro.

### 2. Teste de cenário (triagem defensiva)
* Simulação de um servidor Ubuntu de laboratório exposto na internet para validar se o agente faz perguntas de contexto antes de sugerir comandos.

*(Prints organizados na pasta `/images`:)*
* `images/Evidencia1.png`
* `images/Evidencia2.png`

---

## ⚠️ Aviso Legal

Todos os testes e códigos deste repositório têm finalidade **estritamente educacional**, realizados em ambiente local e controlado.

---

## 👤 Autor

Desenvolvido por **Erick** ([ErickWL](https://github.com/ErickWL)) durante o Bootcamp Cibersegurança (Santander & DIO).