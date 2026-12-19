# Revisão de segurança

## SQL injection no login

- **Severidade:** Crítica
- **Arquivo:** `app.py` (consulta de autenticação)
- **Técnica MITRE ATT&CK:** [T1190 — Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)
- **Confiança:** 10/10

A consulta original interpolava `usuario` e `senha` diretamente no SQL. Um atacante
poderia fornecer uma entrada que alterasse a condição `WHERE`, contornando a
autenticação sem conhecer credenciais válidas.

A consulta foi corrigida usando parâmetros vinculados (`?`), de modo que os valores
recebidos sejam tratados como dados e não como comandos SQL. A consulta também
retorna apenas uma constante e limita o resultado a uma linha.

**Observação:** a correção impede a injeção SQL, mas pressupõe o esquema atual, que
compara senhas diretamente. Em produção, senhas devem ser armazenadas com hashes
adequados para senhas e verificadas por uma biblioteca apropriada; isso requer
migração do armazenamento de credenciais e não foi incluído nesta correção mínima.

## Código corrigido

```python
import sqlite3


def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    try:
        cursor = conexao.cursor()
        cursor.execute(
            "SELECT 1 FROM usuarios WHERE username = ? AND password = ? LIMIT 1",
            (usuario, senha),
        )
        resultado = cursor.fetchone()
        return "Acesso Permitido!" if resultado else "Acesso Negado."
    finally:
        conexao.close()
```
