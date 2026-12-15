# Resumo das Alterações e Guia de Prints — GuardAI

Este documento reúne tudo o que foi criado ou alterado no projeto **GuardAI** para facilitar a sua conferência antes de subir no GitHub, além de indicar os melhores momentos para tirar prints.

---

## 📁 Arquivos e Pastas Criados / Alterados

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

---

## 📸 O Que Vale a Pena Tirar Print (Evidências para o README e LinkedIn)

1. **Análise do `app.py` vulnerável no Hermes:**
   - Mostrando o agente identificando o **SQL Injection**, explicando o risco e citando o **MITRE ATT&CK T1190**.
2. **Validação após a correção:**
   - Print do Hermes confirmando que a vulnerabilidade foi mitigada e mostrando os **3 testes unitários passando** (`python -m unittest discover -s tests -v`).
3. **Agente fazendo perguntas antes de agir:**
   - Print da conversa em que o Hermes pergunta sobre o contexto (como na revisão do `SKILL.md` ou em um cenário de servidor de laboratório) em vez de dar resposta pronta.
4. **Estrutura de pastas no VS Code:**
   - Um print rápido da barra lateral mostrando `skills/vulnerability-analysis/`, `agent/knowledge/security-basics.md`, `AGENTS.md` e `tests/` organizados.
