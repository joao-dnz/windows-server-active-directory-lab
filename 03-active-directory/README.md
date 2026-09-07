# 03 - Active Directory

## 📖 Objetivo

Instalar o Active Directory Domain Services (AD DS) e promover o servidor a Controlador de Domínio (Domain Controller), criando o primeiro domínio do laboratório.

---

## 🛠️ Atividades realizadas

- Instalação da função Active Directory Domain Services (AD DS).
- Promoção do servidor a Domain Controller.
- Criação do domínio `lab.local`.
- Reinicialização do servidor após a promoção.
- Verificação do funcionamento do Active Directory.

---

## 🎯 Objetivo desta etapa

Preparar o ambiente para a administração centralizada de usuários, grupos, computadores e políticas de domínio.

---

## 📚 Conhecimentos adquiridos

- O que é o Active Directory.
- Função de um Domain Controller.
- Importância do domínio em uma rede corporativa.
- Processo de promoção de um servidor.
- Estrutura inicial de um ambiente Active Directory.

---

## ✅ Status

Módulo concluído.


## Criação da máquina cliente

Computador Cliente

Foi criada uma máquina virtual com Windows 10 Pro para atuar como computador cliente.

O computador foi configurado para comunicação com o servidor e ingressado com sucesso no domínio:

**lab.local**

Também foi realizado login no cliente utilizando um usuário criado no Active Directory.

---

## Status

Concluido.


## Criação de grupos

Foram criados grupos de segurança no Active Directory para organizar os usuários de acordo com seus respectivos departamentos:

- GRP_RH
- GRP_FINANCEIRO
- GRP_TI
- GRP_COMERCIAL
- GRP_DIRETORIA

---

## Status

Concluido.


## Criação de usuários

Foram criados usuários no Active Directory e organizados em suas respectivas Unidades Organizacionais (OUs), de acordo com cada departamento.

---

## Status

Concluido.

## Habilitar e desabilitar usuários

Foi realizada a prática de habilitação e desabilitação de contas de usuários no Active Directory, permitindo controlar o acesso dos usuários ao domínio.

---

## Status

Concluido.

## Redefinição de senhas

Foi realizada a redefinição de senhas de usuários através do Active Directory, simulando uma situação de suporte técnico em que um usuário precisa recuperar o acesso à sua conta.

---

## Status

Concluido.

## Associação de Usuários aos Grupos

Os usuários foram adicionados aos respectivos grupos de seus departamentos, permitindo uma melhor organização e gerenciamento das permissões no domínio.

---

## Status

Concluido.

## Group Policy (GPO)

- Criação da GPO.
- Vinculação da GPO à OU dos usuários.
- Aplicação da política ao usuário do domínio.
- Atualização das políticas utilizando `gpupdate /force`.
- Teste realizado no Windows 10 Cliente.

### Política utilizada

**Configuração de Usuário → Diretivas → Modelos Administrativos → Painel de Controle → Proibir o acesso ao Painel de Controle e às Configurações do PC**

### Resultado

A política foi aplicada com sucesso e o usuário do domínio não conseguiu mais acessar o Painel de Controle no computador cliente.

## Status

Concluido.



