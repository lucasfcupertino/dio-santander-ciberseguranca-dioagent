# Resumo das Alterações e Guia de Prints — GuardAI

Este documento reúne tudo o que foi criado ou alterado no projeto **GuardAI** para facilitar a sua conferência antes de subir no GitHub, além de indicar os melhores momentos para tirar prints.

---

## Arquivos e Pastas Criados / Alterados

### 1. Novos arquivos e pastas
- `agent/knowledge/security-basics.md` — Base de conhecimento com conceitos de vulnerabilidade, ameaça, risco, tríade **CIA** e boas práticas.
- `agent/app.py` — Código de laboratório (login com SQLite) usado para testar identificação, exploração conceitual, mapeamento MITRE ATT&CK (`T1190`) e correção de **SQL Injection** com queries parametrizadas (`?`).
- `skills/vulnerability-analysis/` — Nova pasta da skill contendo `SKILL.md` (roteiro e regras defensivas para o agente) e `README.md` (explicação para humanos).
- `tests/` *(criada automaticamente pelo Hermes durante a validação)* — Contém `test_app.py` com 3 testes unitários que validam o bloqueio de SQL Injection.

### 2. Trechos adicionados em arquivos existentes

**Em `AGENTS.md`:**
```markdown
## Security Skills 

O agente possui habilidades relacionadas à segurança:

- vulnerability-analysis

Utilize essa habilidade quando o usuário perguntar sobre:

- vulnerabilidades;
- riscos; 
- falhas de segurança;
- boas práticas;
- análise defensiva.
```

**Em `agent/persona.md`:**
```markdown
# Especialização em Segurança

Além de mentor educacional, o agente possui conhecimento básico em Segurança da Informação.

Quando identificar perguntas relacionadas a segurança:

- assume postura de mentor;
- explica conceitos;
- faz perguntas antes de responder;
- orienta boas práticas defensivas.

O objetivo é formar profissionais capazes de pensar como analistas de segurança.
```
