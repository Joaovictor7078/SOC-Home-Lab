# Offensive Security: PoC and Technical Reporting

**Tipo:** metodologia e templates de relatório documentados no vault Obsidian  
**Domínio:** Pentest / Red Team / Security Assessment

## Objetivo

Demonstrar uma abordagem estruturada para registrar testes de segurança, evidências, impacto e recomendações de correção.

## Estrutura de um relatório técnico

1. **Resumo:** objetivo, escopo, período e limitações.
2. **Metodologia:** etapas de reconhecimento, enumeração, validação e análise, conforme autorização.
3. **Achado:** título, ativo afetado, condição observada e pré-requisitos.
4. **Severidade:** classificação e justificativa com base em impacto e explorabilidade.
5. **Prova de conceito:** passos mínimos e reproduzíveis em ambiente autorizado, sem expor dados reais.
6. **Evidências:** requisições/respostas sanitizadas, logs, capturas e timestamps.
7. **Impacto técnico e de negócio:** consequências demonstradas, distinguindo fato de hipótese.
8. **Recomendação:** correção específica, mitigação temporária e forma de reteste.
9. **Referências:** CWE, CVE, documentação do fabricante e guias relevantes, quando aplicáveis.

## Relatório técnico vs. executivo

| Técnico | Executivo |
|---|---|
| Detalha causa, vetor, evidências e reprodução | Explica risco, impacto e prioridade |
| Público: segurança, infraestrutura e desenvolvimento | Público: gestão e responsáveis pelo negócio |
| Inclui detalhes suficientes para corrigir e retestar | Evita jargão desnecessário e orienta decisão |

## Princípios para uma PoC segura

- Executar somente dentro do escopo autorizado.
- Usar dados sintéticos e contas de teste.
- Demonstrar o mínimo necessário para comprovar o comportamento.
- Não extrair, armazenar ou divulgar dados de terceiros.
- Remover tokens, cookies, senhas, chaves, IPs e identificadores sensíveis das evidências públicas.
- Informar claramente limitações e condições de reprodução.

## Status

O vault contém templates de PoC técnica e material sobre comunicação técnica e executiva. Este documento apresenta a metodologia; não é um relatório de vulnerabilidade de cliente nem comprova um pentest específico.
