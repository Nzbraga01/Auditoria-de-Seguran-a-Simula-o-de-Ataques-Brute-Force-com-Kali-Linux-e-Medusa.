# Configuração do ambiente

## 1. Objetivo

Preparar um laboratório virtual isolado para estudar autenticação e auditoria de segurança com Kali Linux, Metasploitable 2 e DVWA.

## 2. Componentes

- **Kali Linux:** estação de auditoria.
- **Metasploitable 2:** máquina vulnerável destinada a testes autorizados.
- **DVWA:** aplicação web educacional. Pode ser hospedada separadamente.
- **VirtualBox:** plataforma de virtualização.

## 3. Rede isolada

Configure as VMs em uma rede Host-Only ou rede interna sem encaminhamento para redes externas. Não utilize modo Bridge para este laboratório.

Registre a configuração real:

| Máquina | Adaptador | Endereço IPv4 |
|---|---|---|
| Kali Linux | Host-Only / rede isolada | `PREENCHER` |
| Metasploitable 2 | Host-Only / rede isolada | `PREENCHER` |
| Servidor DVWA (se separado) | Host-Only / rede isolada | `PREENCHER` |

## 4. Verificação

No Kali, consulte a configuração de rede:

```bash
ip addr
ip route
```

Teste a conectividade apenas com o endereço da VM de laboratório:

```bash
ping -c 4 <IP_DA_VM_DE_LABORATORIO>
```

Faça reconhecimento básico do alvo autorizado:

```bash
nmap -sV <IP_DA_VM_DE_LABORATORIO>
```

O resultado deve ser salvo e analisado. Registre apenas portas e serviços realmente identificados.

## 5. Medusa

Verifique se a ferramenta está instalada e consulte a ajuda local:

```bash
medusa -h
medusa -d
```

Para conhecer as opções de um módulo, consulte a ajuda correspondente instalada na sua versão. A sintaxe e os módulos disponíveis podem variar.

## 6. Registro da configuração

- Data do teste: `PREENCHER`
- Versão do VirtualBox: `PREENCHER`
- Versão do Kali Linux: `PREENCHER`
- Versão do Metasploitable: `PREENCHER`
- IP do Kali: `PREENCHER`
- IP do alvo: `PREENCHER`
- Tipo de rede: `PREENCHER`
- Resultado do teste de conectividade: `PREENCHER`

## 7. Evidências

Adicione capturas próprias em `../images/`. Não inclua credenciais reais nem informações sensíveis.
