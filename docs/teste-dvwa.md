# Estudo de autenticação web com DVWA

## 1. Objetivo

Observar como um formulário de autenticação responde a tentativas incorretas e quais controles dificultam tentativas automatizadas.

## 2. Contexto

DVWA (*Damn Vulnerable Web Application*) é uma aplicação deliberadamente vulnerável, destinada a treinamento em segurança web. Deve permanecer em ambiente local isolado.

## 3. Preparação

1. Inicie o servidor que hospeda o DVWA.
2. Acesse a aplicação pelo navegador dentro do laboratório.
3. Configure o nível de segurança somente para o exercício controlado.
4. Utilize exclusivamente contas e senhas artificiais.
5. Restaure a configuração segura ao terminar.

## 4. Observações

Registre, sem expor senhas ou cookies:

- Método HTTP utilizado pelo formulário.
- Nomes dos campos e presença de token anti-CSRF.
- Mensagem apresentada para credenciais incorretas.
- Comportamento para credenciais válidas de teste.
- Existência de atraso, limitação ou bloqueio de tentativas.
- Alterações observadas entre níveis de segurança.

## 5. Medusa e formulários web

A compatibilidade de ferramentas de auditoria com formulários web depende do método HTTP, dos parâmetros, da sessão, de tokens anti-CSRF e da forma como a aplicação sinaliza sucesso ou falha. Não presuma que um módulo HTTP genérico funcione diretamente com o formulário DVWA.

Para este projeto, documente a análise do formulário e faça somente testes manuais ou automatizados estritamente limitados, usando a documentação da versão instalada e uma conta de laboratório. Não inclua cookies, tokens de sessão ou credenciais no repositório.

## 6. Registro dos resultados

- URL local do DVWA (sem exposição pública): `PREENCHER`
- Nível de segurança utilizado: `PREENCHER`
- Controles observados: `PREENCHER`
- Resultado das tentativas: `PREENCHER`
- Evidência: `../images/teste-dvwa.png` (adicionar captura real)

## 7. Análise

Explique quais controles estavam presentes ou ausentes e como eles afetam o risco de automação de tentativas de autenticação.
