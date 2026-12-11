# Web Security Study: SQL Injection

**Tipo:** estudo técnico documentado no vault Obsidian  
**Domínio:** Web Application Security / Pentest

## Objetivo

Organizar os conceitos de SQL Injection, categorias de comportamento e abordagem de validação em aplicações de laboratório autorizadas.

## Conceito

SQL Injection ocorre quando dados controlados pelo usuário são incorporados de forma insegura a uma consulta SQL, permitindo alterar a lógica executada pelo banco de dados. A causa comum é a construção dinâmica de consultas sem separação adequada entre código e dados.

## Categorias estudadas

- **In-band:** a aplicação retorna resultados ou erros no mesmo canal da requisição.
- **UNION-based:** explora consultas combinadas para demonstrar exposição de dados em cenários vulneráveis.
- **Error-based:** utiliza mensagens de erro como canal de inferência.
- **Blind boolean-based:** infere comportamento por diferenças na resposta para condições verdadeiras ou falsas.
- **Blind time-based:** infere comportamento por diferenças de tempo de resposta.

## Metodologia segura de validação

1. Confirmar escopo e autorização do ambiente.
2. Identificar entradas que chegam à camada de dados.
3. Testar somente com dados sintéticos e payloads não destrutivos.
4. Observar diferenças consistentes na resposta, sem extrair dados reais.
5. Registrar endpoint, parâmetro, condição observada e evidência sanitizada.
6. Recomendar consultas parametrizadas, validação de entrada, privilégios mínimos e tratamento seguro de erros.
7. Repetir o teste após a correção.

## Mitigações

- Utilizar prepared statements / consultas parametrizadas.
- Evitar concatenação de entrada do usuário em comandos SQL.
- Aplicar princípio do menor privilégio às contas do banco.
- Tratar erros sem revelar detalhes internos.
- Complementar com testes de segurança no ciclo de desenvolvimento.

## Status

O vault contém uma nota de estudo sobre SQLi e referências a materiais de consulta. Este documento não afirma exploração em aplicação de cliente e não inclui credenciais, alvos ou dados extraídos.

## Referências

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [PortSwigger Web Security Academy — SQL Injection](https://portswigger.net/web-security/sql-injection)
