# 🛡️ Security Agent
 
> Um mentor de IA para aprender **Segurança da Informação** de forma defensiva e didática, construído sobre o [DIO Agent](https://github.com/digitalinnovationone/dio-agent).
 
Este projeto nasceu das aulas da [DIO](https://dio.me) sobre agentes de IA. Parti do template **DIO Agent** (um mentor de estudos baseado em `AGENTS.md` + *skills*) e o estendi com uma **especialização em segurança**: uma skill de análise de vulnerabilidades, uma base de conhecimento com os fundamentos da área e uma persona que ensina a pensar como um analista de segurança, em vez de só entregar respostas.
 
---
 
## 🎯 O que o agente faz
 
- **Ensina, não só responde.** Faz perguntas sobre o cenário antes de explicar, e conduz o raciocínio.
- **Analisa vulnerabilidades com método:** entende o contexto → explica o conceito → avalia impacto, probabilidade e severidade → mostra como profissionais investigam → recomenda correções → verifica o aprendizado.
- **Sempre defensivo.** Não incentiva ataques a sistemas reais, não fornece instruções de invasão e recomenda ambientes de laboratório.
- **Mantém todas as skills do DIO Agent:** plano de estudos, explicação de conceitos, pesquisa na web, revisão de portfólio e mais.
---
 
## 🧰 Stack
 
| Item | Uso |
|------|-----|
| [Hermes](https://hermes-agent.nousresearch.com/docs) | *Harness* onde o agente foi construído e roda |
| Claude Opus 4.6 | Modelo de linguagem por trás do agente |
| `AGENTS.md` | Padrão aberto de instruções para agentes (fonte única de verdade) |
| Skills (`SKILL.md`) | Guias passo a passo para tarefas específicas |
| Python + SQLite | Exemplo didático de login seguro (`agent/app.py`) |
 
> O projeto também funciona em outros harnesses compatíveis com `AGENTS.md` (Claude Code, Google Antigravity, Codex, OpenCode).
 
---
 
## 🔐 O que foi adicionado ao template
 
| Arquivo | O que é |
|---------|---------|
| [`skills/vulnerability-analysis/`](skills/vulnerability-analysis/SKILL.md) | Skill de análise de vulnerabilidades, com processo em 6 etapas e formato de resposta padronizado (Resumo, Conceito, Impacto, Investigação, Correção, Aprendizado) |
| [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | Fundamentos: vulnerabilidade, ameaça, risco, tríade CIA (confidencialidade, integridade, disponibilidade) e boas práticas |
| [`agent/persona.md`](agent/persona.md) | Nova seção "Especialização em Segurança": postura de mentor, perguntas antes de respostas, foco defensivo |
| [`AGENTS.md`](AGENTS.md) | Registro da skill de segurança e de quando o agente deve usá-la |
| [`agent/app.py`](agent/app.py) | Exemplo de login com **consulta parametrizada**, prática que previne SQL Injection |
 
### Como a skill de vulnerabilidades pensa
 
1. **Entender o cenário:** sistema, ambiente (estudo ou produção), tecnologia, comportamento observado.
2. **Explicar o conceito:** o que é, por que acontece, qual princípio de segurança afeta.
3. **Analisar o risco:** impacto, probabilidade e severidade (Baixa, Média, Alta ou Crítica).
4. **Mostrar como profissionais investigam:** versões, configurações, logs, serviços expostos. Primeiro o objetivo, depois os comandos.
5. **Recomendar melhorias:** atualizações, autenticação, redução de exposição, controle de acesso, monitoramento.
6. **Verificar o aprendizado** antes de seguir.
---
 
## 🚀 Como usar
 
1. **Instale um harness** da lista acima (este projeto foi feito no Hermes).
2. **Clone o repositório:**
```bash
git clone https://github.com/toblergabriel/security-agent.git
```
3. **Abra a pasta no harness.** Ele lê o `AGENTS.md` sozinho e o agente já sabe quem é.
4. **Converse.** Alguns exemplos:
   - *"O que é SQL Injection e por que ainda é um problema?"*
   - *"Quero avaliar a segurança do meu servidor de estudos, por onde começo?"*
   - *"Me ajuda a montar um plano de estudos para entrar em segurança da informação."*
---
 
## 🗂️ Estrutura
 
```
security-agent/
├── README.md
├── AGENTS.md                 Definição do agente (lida pelo harness)
├── CLAUDE.md                 Atalho para o Claude Code
├── agent/
│   ├── app.py                Exemplo didático de login seguro
│   ├── persona.md            Personalidade, tom e especialização em segurança
│   └── knowledge/            Base de conhecimento (DIO + segurança)
├── skills/
│   ├── vulnerability-analysis/   ← skill de segurança (nova)
│   ├── study-plan/
│   ├── unblock-challenge/
│   ├── explain-concept/
│   ├── web-search/
│   ├── portfolio-review/
│   └── ai-builder-path/
└── docs/
    ├── glossary.md
    └── youcom-mcp.md
```
 
---
 
## 🌱 Próximos passos
 
- [ ] Novas skills de segurança (OWASP Top 10, modelagem de ameaças, hardening de servidores)
- [ ] Ampliar a base de conhecimento com CVEs e exemplos de laboratório
- [ ] Evoluir o `app.py` para armazenar senhas com hash (bcrypt/argon2) em vez de texto puro
- [ ] Exercícios guiados em ambiente de laboratório
---
 
## 🙏 Créditos
 
- Template original: [**DIO Agent**](https://github.com/digitalinnovationone/dio-agent), da [Digital Innovation One](https://dio.me).
- Especialização em segurança, skill `vulnerability-analysis` e demais adições: [Gabriel Tobler](https://github.com/toblergabriel).
> ⚠️ **Uso educacional.** Este projeto é voltado ao aprendizado de segurança defensiva. Pratique apenas em ambientes que você tem autorização para testar.
 