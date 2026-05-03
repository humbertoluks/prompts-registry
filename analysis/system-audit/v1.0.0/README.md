\# README: Template de Auditoria para Sistemas Multi-Agente (Claude Code)



\### Objetivo

O objetivo central deste template é \*\*realizar uma auditoria técnica profunda focada na execução no mundo real\*\*, identificando problemas de consistência entre agentes, riscos de \*drift\* (perda) de contexto e acoplamento em componentes compartilhados. 



\### Customização da Persona (Atenção)

O template utiliza como exemplo a persona de um \*"Engenheiro de Software Staff-Level especializado em arquitetura orientada a workflows e sistemas multi-agente com LLMs"\*. \*\*O usuário deve alterar essa persona e suas especializações\*\* para refletir as necessidades exatas do projeto e o nível de senioridade ou foco exigido para a auditoria.



\### Link Raw

\[claude-code-agent-audit-template.md](./claude-code-agent-audit-template.md)



\### Variáveis de Entrada (Inputs)

Para que este template funcione, é necessário fornecer no contexto da IA:

\*   \*\*Definições dos agentes\*\* que operam no seu sistema de workflow baseado em arquivos (ex: agentes de discovery, PRD, arquitetura, etc).



\### Saída Esperada (Output)

A execução deste prompt forçará a IA a estruturar a auditoria nas seguintes seções:

1\.  \*\*Pontos Fortes Relevantes\*\*

2\.  \*\*Problemas Críticos\*\* (focados em impacto real no sistema)

3\.  \*\*Problemas Sutis\*\* (análise de nível avançado e não óbvia)

4\.  \*\*Recomendações Práticas\*\*

5\.  \*\*Tarefas Executáveis para Claude Code:\*\* Uma lista de tarefas contendo objetivo claro, instruções de implementação e o prompt pronto para ser executado pela IA no terminal.



\### Regras Críticas de Avaliação

Este template instrui a IA a abandonar respostas teóricas ou elogios genéricos. Ele exige a avaliação mandatória de cenários reais de falha, tais como:

\*   Robustez do sistema contra arquivos ausentes, corrupção ou execução parcial.

\*   Eficiência de tokens e contexto.

\*   Qualidade dos \*guardrails\* (identificando excesso de restrição ou falta de controle).

\*   Experiência do usuário (latência, atrito ou interações repetitivas).



\### Changelog

\*   \*\*v1.0.0\*\*: Criação do template base de auditoria técnica para sistemas multi-agente, com estrutura de saída focada em tarefas executáveis e persona customizável.

