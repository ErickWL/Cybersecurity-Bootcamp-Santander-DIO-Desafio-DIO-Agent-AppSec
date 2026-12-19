# Fundamentos de Segurança da Informação (Base de Conhecimento)

## Conceitos Essenciais

- **Vulnerabilidade:** falha em um sistema, aplicação, configuração ou processo que pode ser explorada para gerar comportamentos indesejados.
- **Ameaça:** agente, evento ou condição capaz de explorar uma vulnerabilidade (intencional ou acidental).
- **Risco:** combinação entre a **probabilidade** de exploração e o **impacto** causado ao negócio, aos dados ou à operação.
- **Superfície de Ataque:** soma de todos os pontos onde um sistema pode receber entradas ou ser acessado (APIs, portas abertas, formulários, dependências, credenciais).

---

## Princípios de Segurança (Tríade CIA + Apoio)

- **Confidencialidade:** garantir que informações sejam acessadas apenas por entidades autorizadas (ex.: criptografia, controle de acesso, autenticação).
- **Integridade:** garantir que dados e sistemas não sejam alterados ou corrompidos de forma indevida (ex.: validação de entrada, hashes, assinaturas digitais).
- **Disponibilidade:** garantir que sistemas e dados estejam acessíveis quando necessários (ex.: redundância, backups, proteção contra DoS).
- **Menor Privilégio (PoLP):** conceder apenas as permissões mínimas necessárias para uma função ou processo executar sua tarefa.
- **Defesa em Profundidade:** aplicar múltiplas camadas independentes de segurança (rede, aplicação, sistema operacional e monitoramento) para que a falha em uma não comprometa todo o ambiente.

---

## Critérios de Classificação de Risco

Ao avaliar uma vulnerabilidade, combine facilidade de exploração e impacto potencial:

- **Baixa:** exige condições muito específicas ou alto privilégio prévio, com impacto limitado (ex.: vazamento de informação não sensível de versão).
- **Média:** exploração possível, mas limitada por contexto/autenticação ou com impacto parcial (ex.: cabeçalhos de segurança ausentes, exposição moderada).
- **Alta:** exploração relativamente direta com impacto relevante sobre dados ou operação (ex.: falha de controle de acesso, credenciais fracas em serviço interno).
- **Crítica:** exploração fácil (muitas vezes remota e sem autenticação) com comprometimento severo de confidencialidade, integridade ou disponibilidade (ex.: SQL Injection, execução remota de código / RCE, exposição de credenciais administrativas).

---

## Frameworks e Referências Técnicas

Use estas referências para nomear falhas e padronizar análises:

- **OWASP Top 10:** principais categorias de riscos em aplicações web (ex.: *Injection*, *Broken Access Control*, *Cryptographic Failures*).
- **CWE (Common Weakness Enumeration):** classificação do tipo técnico de falha (ex.: CWE-89 para SQL Injection, CWE-798 para credenciais fixas no código).
- **CVE e CVSS:** identificador público de vulnerabilidades conhecidas em produtos/bibliotecas e métrica numérica (0.0 a 10.0) de severidade.
- **MITRE ATT&CK:** catálogo de táticas e técnicas usadas por atacantes para contextualizar como uma falha pode ser aproveitada em um cenário real.

---

## Fluxo Básico de Investigação Defensiva

Antes de recomendar correções, siga uma triagem lógica:

1. **Delimitar escopo e contexto:** confirmar se o ambiente é de laboratório ou produção, quais tecnologias/versões estão em uso e qual ativo está exposto.
2. **Validar a evidência:** revisar código-fonte, arquivos de configuração, banners de serviço ou logs para diferenciar **hipóteses** de falhas **confirmadas**.
3. **Analisar impacto e causa raiz:** identificar qual princípio de segurança é afetado e qual erro de design, configuração ou dependência originou o problema.
4. **Priorizar remediação:** propor correções viáveis começando pelos riscos críticos e altos, equilibrando mitigação imediata (ex.: bloqueio/isolamento) e correção definitiva (ex.: patch ou refatoração).

---

## Boas Práticas e Controles Defensivos

- **Desenvolvimento seguro:** usar *prepared statements* / consultas parametrizadas, validar e sanitizar entradas, evitar segredos *hardcoded* (usar variáveis de ambiente / `.gitignore`) e armazenar senhas com hash seguro.
- **Gestão de patches e ativos:** manter sistemas operacionais, serviços e dependências atualizados e remover serviços desnecessários.
- **Autenticação e controle de acesso:** exigir senhas fortes, MFA e aplicar menor privilégio em contas, tokens e APIs.
- **Hardening e isolamento:** reduzir portas e serviços expostos, segmentar redes e testar arquivos/scripts suspeitos em ambientes isolados (VMs/sandboxes).
- **Monitoramento e resiliência:** registrar e revisar logs de eventos críticos (SIEM/alertas) e manter backups periódicos e testados (regra 3-2-1).