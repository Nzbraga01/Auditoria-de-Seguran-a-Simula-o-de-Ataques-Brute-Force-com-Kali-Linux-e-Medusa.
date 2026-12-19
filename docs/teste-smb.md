# Estudo de SMB e Password Spraying

## 1. Objetivo

Compreender o protocolo SMB, o processo de enumeração autorizado de contas de laboratório e o conceito de Password Spraying.

## 2. Contexto

SMB (*Server Message Block*) é utilizado para compartilhamento de arquivos e outros recursos em redes. O Password Spraying consiste em testar uma senha de baixa variedade contra várias contas, em vez de testar muitas senhas contra uma única conta.

## 3. Reconhecimento

Verifique apenas a VM autorizada e registre os serviços SMB identificados. O reconhecimento inicial pode ser feito com:

```bash
nmap -p 139,445 -sV <IP_DA_VM_DE_LABORATORIO>
```

## 4. Enumeração e limites

Faça enumeração somente em contas fictícias criadas para o laboratório e por meios permitidos pela configuração local. Não enumere domínios, redes ou usuários externos. Não tente autenticar em contas reais.

Para demonstrar o conceito de Password Spraying sem disparar tentativas contra contas, utilize a tabela didática abaixo e substitua-a por resultados reais apenas se um teste autorizado e controlado tiver sido realizado.

| Conta fictícia | Senha de teste | Resultado |
|---|---|---|
| laboratorio01 | senha artificial | A preencher |
| laboratorio02 | senha artificial | A preencher |
| laboratorio03 | senha artificial | A preencher |

## 5. Registro dos resultados

- IP da VM: `PREENCHER`
- Portas SMB observadas: `PREENCHER`
- Serviço/versão: `PREENCHER`
- Método de enumeração autorizado: `PREENCHER`
- Resultado observado: `PREENCHER`
- Evidência: `../images/teste-smb.png` (adicionar captura real)

## 6. Análise

Discuta reutilização de senhas, política de bloqueio, monitoramento de autenticação, permissões de compartilhamento e exposição desnecessária do SMB. Não conclua que uma conta é vulnerável sem evidência verificável.
