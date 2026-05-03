\# 📚 Repositório Central de Prompts (Registry)



Este repositório contém todos os templates, regras e agentes que eu utilizo. Navegue pelas categorias abaixo para encontrar o prompt desejado.



\## 1. 🧭 Exploração e Planejamento

Prompts focados nas etapas iniciais de análise e arquitetura antes de programar.

\* \[Component Deep Analyzer](./agents/component-analyzer/v1.0.0/)

&#x20; \* \*Agente arquiteto focado em mapeamento de dependências, extração de regras de negócio e análise de acoplamento sem alteração de código.\*



\* \[Auditoria de Sistemas Multi-Agente (Claude Code)](./agents/system-audit/v1.0.0/)

&#x20; \* \*Template para auditoria técnica focada na execução real, avaliando consistência, drift de contexto, guardrails e geração de tarefas executáveis.\*



\*\*Como funciona a navegação na prática:\*\*

O objetivo de aplicar essa organização por categorias lógicas é que a equipe consiga bater o olho e identificar rapidamente onde está cada tipo de ferramenta. 



Ao clicar em um dos links desse índice, o desenvolvedor será direcionado para a pasta específica do prompt (ex: `/utils/code-reviewer/v1.0.0/`), onde encontrará o \*\*arquivo de execução\*\* do prompt (`.md` ou `.yml`) e o \*\*`README.md` individual daquele prompt específico\*\* detalhando como utilizá-lo (exatamente como elaboramos nas respostas anteriores para o \*Component Analyzer\* e o \*System Audit\*).

