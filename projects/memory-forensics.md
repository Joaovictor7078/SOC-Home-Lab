# Digital Forensics: Live Response and Memory Analysis

**Tipo:** estudo técnico documentado no vault Obsidian  
**Domínio:** DFIR / Blue Team

## Objetivo

Organizar os fundamentos de coleta e análise de evidências voláteis, aquisição de memória e preservação da integridade probatória.

## Live forensics

A análise ao vivo ocorre enquanto o sistema está em execução. O analista deve considerar que a coleta e qualquer interação podem alterar o estado do sistema. A ordem de volatilidade orienta a priorização de dados que podem desaparecer rapidamente.

Possíveis fontes de interesse:

- Data e hora do sistema e diferença em relação à referência confiável.
- Processos e serviços em execução.
- Conexões de rede e sockets ativos.
- Usuários e sessões ativas.
- Histórico de comandos, quando pertinente e disponível.
- Conteúdo de memória volátil.

A coleta deve ser planejada, autorizada e documentada. Evitar instalar ferramentas ou executar ações desnecessárias no sistema sob análise.

## Aquisição de memória

As notas de estudo registram ferramentas de aquisição para Windows e Linux, incluindo FTK Imager, Magnet RAM Capture, DumpIt, AVML e LiME. A escolha depende do sistema, versão, compatibilidade, autorização e requisitos de preservação.

## Análise com Volatility

Volatility é um framework de código aberto para análise forense de imagens de memória. Dependendo do sistema e da imagem, pode apoiar a enumeração de processos, módulos, conexões, handles e outros artefatos. A interpretação deve considerar o perfil/símbolos corretos, versão da ferramenta e limitações da imagem adquirida.

## Cadeia de custódia

A cadeia de custódia registra cronologicamente o reconhecimento, coleta, armazenamento, transferência, acesso, análise e destinação da evidência. Cada movimentação deve identificar responsável, data/hora, motivo e condição da evidência.

## Checklist de preservação

- [ ] Confirmar autorização e escopo.
- [ ] Registrar identificação do equipamento e contexto.
- [ ] Registrar data/hora e fuso.
- [ ] Documentar cada ação realizada no sistema.
- [ ] Priorizar dados voláteis conforme o objetivo e a ordem de volatilidade.
- [ ] Calcular hashes criptográficos dos arquivos de evidência quando aplicável.
- [ ] Preservar originais e trabalhar sobre cópias verificadas.
- [ ] Registrar ferramentas, versões, parâmetros e limitações.
- [ ] Manter armazenamento com acesso controlado.

## Status e limites

Este documento sintetiza notas de estudo sobre live forensics, aquisição de memória, Volatility e cadeia de custódia. Não representa uma perícia executada nem um caso real. Não há imagem de memória, hash de evidência ou resultado de análise anexado neste projeto.

## Referências

- [RFC 3227 — Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227)
- [Volatility Foundation](https://www.volatilityfoundation.org/)
- [NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final)
