# Auditoria-de-Seguran-a-Simula-o-de-Ataques-Brute-Force-com-Kali-Linux-e-Medusa.
Objetivo geral:  Demonstrar, em um ambiente virtual controlado, o funcionamento de ataques de força bruta e password spraying, utilizando ferramentas de auditoria de segurança para identificar vulnerabilidades relacionadas à autenticação e propor medidas de proteção. 
# 🔐 Auditoria de Segurança: Simulação de Ataques Brute Force com Kali Linux e Medusa

## 📌 Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático da Digital Innovation One (DIO), com o objetivo de estudar técnicas de auditoria de segurança relacionadas à autenticação de usuários.

A proposta consiste em utilizar Kali Linux, Medusa e ambientes vulneráveis para compreender o funcionamento de ataques de força bruta e Password Spraying, identificar possíveis falhas de segurança e apresentar medidas de prevenção.

Todos os experimentos devem ser realizados exclusivamente em ambientes virtuais controlados e autorizados.

## 🎯 Objetivos

- Compreender o funcionamento dos ataques de força bruta.
- Conhecer a ferramenta Medusa e seus módulos.
- Investigar vulnerabilidades em serviços FTP, HTTP e SMB.
- Compreender os riscos relacionados a senhas fracas.
- Identificar mecanismos de proteção contra tentativas automatizadas.
- Desenvolver documentação técnica de auditoria de segurança.

## 🛠️ Tecnologias utilizadas

| Ferramenta | Aplicação |
|---|---|
| Kali Linux | Ambiente de auditoria |
| Medusa | Testes de autenticação |
| Metasploitable 2 | Ambiente vulnerável |
| DVWA | Testes de segurança web |
| Nmap | Reconhecimento de serviços |
| VirtualBox | Virtualização |
| GitHub | Documentação do projeto |

## 🖥️ Ambiente de testes

O laboratório é composto por máquinas virtuais configuradas em uma rede isolada Host-Only.

- Kali Linux: máquina de auditoria.
- Metasploitable 2: máquina de destino.
- DVWA: aplicação web vulnerável para estudos de autenticação.

## 🔎 Cenários estudados

### 1. Ataque de força bruta em FTP

Estudo de tentativas automatizadas de autenticação no serviço FTP, utilizando pequenas wordlists artificiais.

Objetivo: demonstrar os riscos associados a senhas fracas e ausência de mecanismos de proteção.

### 2. Tentativas automatizadas no DVWA

Estudo do funcionamento de formulários web vulneráveis, observando respostas do servidor, validação de credenciais e mecanismos de proteção.

Objetivo: compreender como aplicações web podem ser expostas a tentativas automatizadas de autenticação.

### 3. Password Spraying em SMB

Estudo da utilização de uma mesma senha em diferentes contas de usuários, considerando os riscos de reutilização de credenciais.

Objetivo: compreender como políticas inadequadas de senhas podem comprometer diferentes contas de uma rede.

## 🛡️ Medidas de mitigação

Entre as principais medidas de proteção estudadas estão:

- Utilização de senhas fortes e exclusivas.
- Implementação de autenticação multifator.
- Limitação de tentativas consecutivas de autenticação.
- Monitoramento de falhas de login.
- Desativação de serviços desnecessários.
- Utilização de protocolos criptografados.
- Segmentação de redes e restrição de acesso.
- Atualização periódica dos sistemas.

## 📚 Aprendizados

O desenvolvimento deste projeto permitiu compreender melhor os riscos associados aos mecanismos de autenticação e a importância de implementar controles de segurança adequados.

Também foi possível estudar ferramentas utilizadas em auditorias de segurança, reconhecer a importância do reconhecimento de serviços e entender como ataques automatizados podem explorar configurações inadequadas.

Além disso, o projeto demonstra que a segurança da informação não depende apenas da identificação de vulnerabilidades, mas também da implementação de medidas preventivas e do monitoramento contínuo.

## ⚠️ Aviso de responsabilidade

Este projeto possui finalidade exclusivamente educacional.

Todos os testes devem ser executados em ambientes próprios, isolados e expressamente autorizados. Não utilize as técnicas apresentadas contra sistemas, redes ou contas de terceiros.

## 👨‍💻 Autor

Projeto desenvolvido como parte dos desafios práticos da Digital Innovation One (DIO).

**Área de estudo:** Ciência da Computação | Cibersegurança

