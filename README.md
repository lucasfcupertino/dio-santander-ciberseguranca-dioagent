# GuardAI — Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Projeto final do curso de Cibersegurança da **Santander & DIO**, evoluindo o **DIO Agent** para atuar como um mentor de segurança ofensiva/defensiva (AppSec), capaz de identificar vulnerabilidades, explicar riscos, mapear técnicas no **MITRE ATT&CK** e orientar correções seguras.

---

## Especialização do Agente

O agente base foi especializado para **análise de vulnerabilidades e segurança defensiva** porque, em vez de apenas entregar respostas prontas, um profissional de segurança precisa entender o contexto, avaliar o risco e validar a mitigação.

Com as novas instruções, o **GuardAI**:
- Lê o código e o contexto disponível antes de concluir;
- Identifica falhas e explica como seriam exploradas de forma conceitual e defensiva;
- Mapeia a técnica correspondente no **MITRE ATT&CK**;
- Propõe correções seguras e valida com testes.

---

## Arquivos Criados e Alterados

- `skills/vulnerability-analysis/SKILL.md` — Roteiro passo a passo de análise de vulnerabilidades e regras defensivas (`Nunca` / `Sempre`).
- `skills/vulnerability-analysis/README.md` — Documentação da skill para leitura humana.
- `agent/knowledge/security-basics.md` — Base de conhecimento com conceitos de vulnerabilidade, ameaça, risco, tríade **CIA** (Confidencialidade, Integridade e Disponibilidade) e boas práticas.
- `agent/persona.md` — Ajuste de personalidade para atuação como mentor de cibersegurança.
- `AGENTS.md` — Inclusão da skill `vulnerability-analysis` na tabela de skills do agente.
- `agent/app.py` — Código de exemplo usado no laboratório (login com SQLite) para teste de identificação e mitigação de **SQL Injection**.
- `tests/test_app.py` — Testes unitários automatizados para validar que tentativas de SQL Injection são bloqueadas.

---

## Como Rodar o Agente

1. Certifique-se de ter o **Hermes** instalado e configurado no PATH do sistema.
2. Abra o terminal **na pasta raiz do projeto** (`dio-agent-main`).
3. Execute:

```bash
hermes
```

> **Importante:** rodar o `hermes` dentro da pasta do projeto é essencial para que ele carregue o `AGENTS.md`, a persona, o conhecimento e as skills.

---

## Teste Prático Realizado (`app.py`)

1. **Identificação:** No `agent/app.py` original, a consulta SQL concatenava diretamente `usuario` e `senha` via f-string, permitindo **SQL Injection** (mapeado para **MITRE ATT&CK T1190 — Exploit Public-Facing Application**).
2. **Correção:** A consulta foi reescrita utilizando **queries parametrizadas (`?`)** e fechamento seguro da conexão.
3. **Validação:** Foi executada uma nova varredura e criada uma suíte de testes (`python -m unittest discover -s tests -v`) confirmando que os 3 cenários (tentativa de injeção, login válido e senha incorreta) passaram.

---

## Melhoria Aplicada

Além de reproduzir a estrutura base da aula, o projeto inclui **validação automatizada com testes unitários (`tests/test_app.py`)** para garantir que a vulnerabilidade de SQL Injection continue mitigada após alterações no código, além do refinamento iterativo da skill com o próprio agente.

---

## Evidências (Prints)

- **Análise do `app.py` vulnerável (identificação + MITRE ATT&CK T1190):**
  > *(Cole aqui o print da análise no Hermes)*

- **Validação após a correção e testes passando:**
  > *(Cole aqui o print da nova varredura + `unittest` passando)*

- **Agente perguntando contexto antes de agir:**
  > *(Cole aqui o print do agente fazendo perguntas antes de sugerir comandos)*
