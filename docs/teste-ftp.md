# Estudo de autenticação FTP

## 1. Objetivo

Compreender os riscos de senhas fracas em serviços FTP e documentar uma auditoria limitada a uma conta criada para o laboratório.

## 2. Contexto

FTP é um protocolo de transferência de arquivos. O FTP tradicional não protege o conteúdo da sessão por criptografia; por isso, não deve ser utilizado para transferir credenciais ou dados sensíveis em redes não confiáveis.

## 3. Pré-requisitos

- Laboratório isolado e autorizado.
- Serviço FTP habilitado na VM de destino.
- Conta de teste criada especificamente para o exercício.
- Wordlist artificial da pasta `wordlists/`.

## 4. Reconhecimento

Registre a presença do serviço por meio do reconhecimento documentado em `configuracao-ambiente.md`. Não presuma que a porta padrão esteja aberta: confirme no seu ambiente.

## 5. Execução e limites

Consulte a ajuda da versão instalada do Medusa e do módulo FTP antes de qualquer teste:

```bash
medusa -h
medusa -d
medusa -M ftp -q
```

Mantenha o exercício restrito a uma única conta de laboratório, poucas senhas artificiais e baixa concorrência. Não execute listas extensas nem teste contas de terceiros. Registre a configuração utilizada sem publicar credenciais.


