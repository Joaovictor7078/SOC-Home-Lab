# Network Monitoring, SNMP, RMON and FCAPS

**Tipo:** estudo técnico + cenário de laboratório documentado no vault Obsidian  
**Domínio:** Blue Team / NOC / Network Security

## Objetivo

Organizar fundamentos de monitoramento e gerenciamento de redes, com ênfase na coleta de telemetria, interpretação de indicadores e identificação de degradações ou comportamentos anômalos.

## Fundamentos

### SNMP

O Simple Network Management Protocol permite que uma estação de gerenciamento consulte informações expostas por agentes nos dispositivos de rede. Os objetos gerenciáveis são organizados em MIBs e identificados por OIDs. Em uma arquitetura típica:

- **Manager / NMS:** centraliza consultas, coleta e apresentação dos dados.
- **Agent:** disponibiliza informações de gerenciamento no equipamento.
- **MIB:** estrutura lógica dos objetos gerenciáveis.

SNMP opera na camada de aplicação e tradicionalmente utiliza UDP. Consultas e notificações permitem acompanhar interfaces, contadores, disponibilidade e outros indicadores.

### Segurança do SNMP

SNMPv1 e SNMPv2c utilizam community strings e não oferecem os controles criptográficos necessários para redes não confiáveis. A recomendação é preferir **SNMPv3**, com autenticação, privacidade e controle de acesso configurados adequadamente. Restringir origem das consultas, aplicar privilégio mínimo e evitar expor o serviço à Internet.

> A anotação original do laboratório continha strings de comunidade de demonstração e topologia didática. Elas foram deliberadamente removidas deste portfólio e não devem ser reutilizadas.

### RMON

Remote Network Monitoring amplia a capacidade de observação por meio de grupos de objetos de monitoramento. Pode apoiar análise de tráfego, estatísticas, histórico e alarmes, reduzindo a dependência de consultas contínuas feitas pelo gerenciador.

### FCAPS

O modelo FCAPS organiza funções de gerenciamento em cinco áreas:

1. **Fault:** detecção, isolamento, diagnóstico e correção de falhas.
2. **Configuration:** inventário e controle das configurações.
3. **Accounting:** contabilização e uso dos recursos.
4. **Performance:** desempenho, capacidade e qualidade do serviço.
5. **Security:** controle de acesso, auditoria e proteção do ambiente.

## Cenário de laboratório registrado

As notas do Obsidian descrevem um cenário didático no Cisco Packet Tracer com roteadores, switches e estações, usando IPv6 e um computador como NMS para consultar informações dos dispositivos via SNMP.

**Status:** cenário e sequência de configuração documentados nas notas. Este repositório não afirma que a execução foi reproduzida nem apresenta captura de tela ou resultado de validação. Para promovê-lo a laboratório validado, adicionar topologia, configuração sanitizada, consultas realizadas e saídas observadas.

## Procedimento de validação recomendado

1. Montar uma topologia isolada com roteadores/switches virtuais ou simulados.
2. Definir endereçamento IPv6 e conectividade entre NMS e agentes.
3. Habilitar SNMPv3 com autenticação e privacidade, se suportado pelo ambiente.
4. Restringir as consultas ao endereço do NMS e aplicar somente leitura quando possível.
5. Consultar OIDs de identificação do sistema e interfaces.
6. Registrar contadores e observar alterações após gerar tráfego de teste.
7. Documentar resultados, limitações e controles de segurança.

## O que este estudo demonstra

- Compreensão dos componentes manager, agent e MIB.
- Relação entre monitoramento, telemetria e troubleshooting.
- Conhecimento de SNMP, RMON e FCAPS.
- Capacidade de identificar riscos de versões e configurações inseguras.

## Referências

- [RFC 3411 — SNMP Management Framework](https://www.rfc-editor.org/rfc/rfc3411)
- [RFC 3414 — User-based Security Model (USM)](https://www.rfc-editor.org/rfc/rfc3414)
- [RFC 3415 — View-based Access Control Model (VACM)](https://www.rfc-editor.org/rfc/rfc3415)
- [RFC 2819 — Remote Network Monitoring MIB](https://www.rfc-editor.org/rfc/rfc2819)
