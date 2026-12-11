# Intrusion Detection and Prevention Systems (IDS/IPS)

**Tipo:** estudo técnico documentado no vault Obsidian  
**Domínio:** Blue Team / Network Security

## Objetivo

Consolidar a diferença entre detecção e prevenção de intrusões, os modos de implantação e o papel dos sensores na visibilidade de segurança.

## IDS

Um Intrusion Detection System observa eventos de host ou tráfego de rede, identifica padrões potencialmente maliciosos e gera registros ou alertas. Em arquiteturas de rede passivas, o sensor pode receber uma cópia do tráfego por port mirroring ou TAP.

## IPS

Um Intrusion Prevention System é implantado no caminho do tráfego (inline) e pode executar ações de prevenção, como descartar pacotes ou bloquear uma atividade conforme política configurada. A posição inline aumenta a capacidade de prevenção, mas também exige cuidado com disponibilidade, latência e falsos positivos.

## Comparação

| Aspecto | IDS | IPS |
|---|---|---|
| Papel primário | Detectar e alertar | Detectar e prevenir |
| Implantação comum | Passiva / fora de banda | Inline / no caminho do tráfego |
| Ação automática | Em geral, não bloqueia o fluxo observado | Pode bloquear ou descartar tráfego |
| Risco operacional | Ponto cego se o espelhamento falhar | Falso positivo pode afetar tráfego legítimo |

## Elementos de uma solução

- **Sensor:** observa tráfego ou eventos do host.
- **Assinaturas:** padrões conhecidos usados para identificar atividades.
- **Motor de detecção:** avalia eventos com base em assinaturas, regras ou comportamento.
- **Política de resposta:** define alertas, bloqueios e exceções.

## Considerações operacionais

1. Definir ativos, segmentos e ameaças cobertos.
2. Validar a origem e integridade dos eventos coletados.
3. Ajustar regras para reduzir falsos positivos sem eliminar sinais relevantes.
4. Registrar severidade, contexto, ativo afetado e evidências.
5. Testar mudanças em ambiente controlado antes de aplicá-las em produção.
6. Monitorar saúde do sensor, perda de pacotes e capacidade de processamento.

## Limitações

IDS/IPS não substitui gestão de vulnerabilidades, hardening, autenticação forte ou resposta a incidentes. Detecção baseada somente em assinatura pode não identificar variantes desconhecidas ou tráfego criptografado sem inspeção apropriada.

## Evidência e status

O vault contém material de estudo sobre IDS/IPS, sensores, assinaturas e monitoramento. Este documento é uma síntese técnica do estudo; não afirma implantação de IDS/IPS em ambiente corporativo ou execução de um teste específico.

## Referências

- [NIST SP 800-94 — Guide to Intrusion Detection and Prevention Systems](https://csrc.nist.gov/pubs/sp/800/94/final)
- [MITRE ATT&CK](https://attack.mitre.org/)
