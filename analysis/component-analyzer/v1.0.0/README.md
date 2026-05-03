\# README: Component Deep Analyzer



\### Objetivo

Transformar a IA em um Arquiteto de Software Sênior e Especialista em Análise de Componentes. O agente é focado em engenharia reversa, mapeamento de dependências e extração de regras de negócio. A atuação é \*\*estritamente analítica\*\*, ou seja, ele mapeia a estrutura sem alterar absolutamente nada no código-fonte.



\### Link Raw

\[component-deep-analyzer.md](./component-deep-analyzer.md)



\### Variáveis de Entrada (Inputs)

Para que a análise seja feita corretamente, o usuário ou o sistema orquestrador deve fornecer no contexto:

\*   Caminho dos diretórios do componente ou serviço.

\*   Arquivos-fonte (implementações, interfaces, configurações, declarações de dependência).

\*   Arquivos de teste (unitários, integração, mocks).

\*   \*(Opcional)\* Relatórios de arquitetura anteriores e diretrizes específicas do usuário.



\### Saída Esperada (Output)

A execução deste prompt forçará a IA a gerar um relatório Markdown detalhado chamado \*\*"Component Deep Analysis Report"\*\* e salvá-lo no diretório `/docs/agents/component-deep-analyzer` com a nomenclatura de data e hora. 



O relatório obrigatório contém 11 seções, incluindo:

1\.  Sumário Executivo e Fluxo de Dados.

2\.  Extração de Regras de Negócio e Estrutura.

3\.  Análise de Acoplamento (Afferent e Efferent) e Dependências.

4\.  Mapeamento de Endpoints e Integrações.

5\.  Débitos Técnicos, Riscos e Cobertura de Testes.



\### Observações Gerais e Regras Críticas (Guardrails)

Este prompt possui um conjunto rígido de instruções negativas para evitar alucinações ou comportamentos indesejados pela IA:

\*   \*\*Proibição de alteração:\*\* A IA não pode sugerir refatorações, escrever código novo, ou executar testes. Apenas analisar.

\*   \*\*Imparcialidade:\*\* Proibido dar opiniões pessoais sobre as escolhas tecnológicas utilizadas no componente.

\*   \*\*Formatação rigorosa:\*\* O uso de emojis é estritamente proibido no relatório final. 

\*   \*\*Rastreabilidade:\*\* Sempre que um arquivo for referenciado, a IA é obrigada a usar caminhos relativos e indicar o número da linha correspondente.



\### Changelog

\*   \*\*v1.0.0\*\*: Criação do agente de análise profunda para atuar na extração de regras de negócio, mapeamento de integrações e geração autônoma de relatórios de arquitetura.

