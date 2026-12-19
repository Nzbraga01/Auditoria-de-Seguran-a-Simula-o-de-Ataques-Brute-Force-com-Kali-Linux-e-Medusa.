# Medidas de mitigação

## 1. Objetivo

Apresentar controles que reduzem o risco de ataques de força bruta, password spraying e abuso de serviços de autenticação.

## 2. Controles recomendados

| Risco | Medida de mitigação |
|---|---|
| Senhas fracas ou comuns | Exigir senhas longas, bloquear senhas conhecidas como comprometidas e incentivar senhas exclusivas |
| Tentativas automatizadas | Aplicar limitação progressiva, atrasos e detecção de comportamento anômalo |
| Reutilização de credenciais | Adotar credenciais únicas por serviço e gerenciador de senhas |
| Ausência de segundo fator | Implementar MFA, especialmente para acessos administrativos e remotos |
| Falta de visibilidade | Registrar falhas e sucessos de autenticação e gerar alertas |
| FTP sem criptografia | Preferir SFTP ou FTPS conforme os requisitos do ambiente |
| SMB exposto | Restringir portas e compartilhamentos por firewall e segmentação de rede |
| Contas desnecessárias | Desabilitar contas inativas e aplicar menor privilégio |
| Sistemas desatualizados | Manter sistemas e serviços corrigidos |

## 3. Monitoramento

Acompanhe indicadores como:

- Volume de falhas de autenticação por conta e origem.
- Tentativas distribuídas entre várias contas.
- Acessos em horários ou locais incomuns.
- Contas bloqueadas e alterações de privilégios.
- Acessos a compartilhamentos fora do padrão.

Evite depender exclusivamente de bloqueios rígidos por número de tentativas: políticas mal dimensionadas podem permitir negação de serviço contra usuários legítimos. Combine limitação, MFA, análise de risco e monitoramento.

## 4. Validação defensiva

Após aplicar as medidas, repita verificações seguras no laboratório e compare os resultados. Documente quais controles foram configurados e quais evidências demonstram seu funcionamento.

## 5. Conclusão

A proteção contra ataques de autenticação exige uma abordagem em camadas. Políticas de senha, MFA, limitação de tentativas, segmentação, atualizações e monitoramento devem atuar em conjunto.
