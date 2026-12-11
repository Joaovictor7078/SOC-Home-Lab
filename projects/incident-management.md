# Incident Management and CSIRT Fundamentals

**Tipo:** estudo metodológico documentado no vault Obsidian  
**Domínio:** SOC / Blue Team

## Objetivo

Estruturar o fluxo de gerenciamento de incidentes e a relação entre central de serviços, equipes de segurança e CSIRT.

## Evento, alerta e incidente

- **Evento:** ocorrência observável em sistema, rede ou aplicação.
- **Alerta:** sinal gerado por ferramenta ou processo que requer avaliação.
- **Incidente:** evento ou conjunto de eventos que compromete ou ameaça a confidencialidade, integridade ou disponibilidade, conforme critérios da organização.

Nem todo alerta representa incidente. A triagem deve considerar contexto, criticidade do ativo, evidências disponíveis, frequência, impacto e possibilidade de falso positivo.

## Fluxo operacional de referência

1. **Preparação:** papéis, contatos, ferramentas, critérios de severidade e playbooks.
2. **Detecção e registro:** documentar origem, horário, ativo, usuário, alerta e fonte de dados.
3. **Triagem e análise:** validar o sinal, enriquecer contexto, correlacionar logs e determinar escopo inicial.
4. **Classificação e priorização:** avaliar impacto, urgência, abrangência e criticidade.
5. **Contenção:** reduzir a exposição de forma proporcional e autorizada.
6. **Erradicação e recuperação:** remover a causa e restaurar serviços com validação.
7. **Pós-incidente:** registrar linha do tempo, causa raiz quando identificável, lições aprendidas e ações preventivas.

## Registro mínimo de incidente

- Identificador do chamado.
- Data/hora e fuso horário.
- Fonte do alerta e sistema afetado.
- Ativo, usuário e contexto de negócio.
- Descrição objetiva do comportamento observado.
- Evidências e consultas utilizadas.
- Classificação, severidade e justificativa.
- Ações executadas, responsável e horário.
- Status, escalonamento e próximos passos.

## Papel do CSIRT

Um Computer Security Incident Response Team coordena a resposta a incidentes de segurança. A equipe pode reunir segurança, infraestrutura, redes, sistemas, jurídico, comunicação e gestão, conforme o tipo e impacto do incidente.

## Relação com experiência operacional

A experiência profissional registrada no currículo inclui monitoramento e triagem de alertas, investigação inicial, correlação de logs Windows/Linux/rede/aplicações, documentação e escalonamento para equipes de níveis superiores. Este material organiza os fundamentos metodológicos e não descreve um incidente real de empregador.

## Referências

- [NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final)
- [CISA — Incident Response](https://www.cisa.gov/topics/cyber-threats-and-advisories/incident-response)
