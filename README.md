
![Logo](https://drive.google.com/file/d/1Gvof-SloUApDSKtCRfoWVVT6dBTWE4dw/view?usp=sharing)

## Apresentação 
O projeto Help On nasceu da necessidade real dos alunos do SENAI, que enfrentam dificuldades para solicitar suporte técnico de forma prática e eficiente. A plataforma atual, EduConnect, não oferece uma solução funcional para abertura e acompanhamento de chamados, o que gera frustração, perda de tempo e impacto direto na aprendizagem. Pensando nisso, desenvolvemos uma aplicação web moderna, acessível e responsiva que permite aos alunos abrir chamados técnicos, acompanhar o status em tempo real e avaliar o atendimento recebido.

# Descrição
O Help On é uma plataforma web desenvolvida para facilitar a abertura e o acompanhamento de chamados técnicos por alunos do SENAI. A ideia surgiu a partir de uma dor real: a falta de praticidade e eficiência na comunicação entre estudantes e o suporte técnico da instituição. Muitos alunos enfrentam problemas com equipamentos, rede ou infraestrutura, mas não têm um canal funcional para relatar e acompanhar essas questões. O Help On resolve isso com uma interface simples, acessível e responsiva.

A plataforma é dividida em módulos principais:

Cadastro e Login: com perfis distintos para alunos (clientes), técnicos e administradores.

Abertura de Chamados: os alunos podem registrar problemas com descrição e categoria.

Painel Técnico: permite que os técnicos visualizem, respondam e atualizem o status dos chamados.

Painel Administrativo: onde é possível gerenciar usuários, categorias de problemas e acompanhar métricas.

Notificações em Tempo Real: mantém todos os envolvidos informados sobre atualizações.

Histórico de Chamados: para consulta de chamados anteriores e suas resoluções.

Sistema de Avaliação: os alunos podem avaliar o atendimento recebido após o encerramento.

O público-alvo são os alunos e técnicos do SENAI, mas o sistema pode ser adaptado para qualquer instituição educacional ou corporativa que necessite de um canal eficiente de suporte técnico. O cenário de uso é cotidiano: um aluno com problema em um computador da sala acessa o Help On pelo celular, abre um chamado, recebe retorno do técnico e acompanha a resolução — tudo em tempo real.

## Controle de Versão
O projeto Help On está atualmente na versão v1.0.0 – a primeira versão funcional e estável da plataforma. Essa versão marca o início da jornada, com foco em resolver o problema central dos alunos: a dificuldade de abrir e acompanhar chamados técnicos de forma prática.

-- Principais funcionalidades entregues na v1.0.0:

-- Login com autenticação por e-mail e senha Perfis distintos para cliente (aluno), técnico e administrador.

-- Abertura de chamados técnicos Alunos podem registrar problemas com descrição e categoria.

-- Notificações em tempo real Atualizações automáticas sobre o status dos chamados.

-- Comunicação direta entre cliente e técnico Chat interno para troca de mensagens e resolução rápida.

-- Interface responsiva e mobile-first Funciona perfeitamente em celulares, tablets e desktops.

-- Painel administrativo básico Visualização e gerenciamento de chamados e usuários.


## Roadmap


O Help On já nasceu com propósito: facilitar a vida dos alunos na hora de pedir suporte técnico. Mas a jornada está só começando. Aqui está o que vem por aí, dividido em três momentos:

 - Fase 1 – Nas próximas semanas (o básico bem feito)
    A ideia aqui é colocar o projeto de pé com tudo que é essencial:

    Criar o sistema de login com perfis diferentes (cliente, técnico, admin)

    Permitir que qualquer aluno consiga abrir um chamado com poucos cliques

    Estabelecer uma comunicação direta entre quem precisa de ajuda e quem resolve

    Notificações em tempo real para ninguém ficar no escuro

    Interface simples, leve e que funcione bem no celular


 - Fase 2 – Nos próximos meses (melhorias que fazem diferença)
Agora que o básico está funcionando, é hora de deixar a experiência mais completa:

    Histórico de chamados para o aluno acompanhar tudo o que já foi resolvido

    Sistema de avaliação para saber se o suporte está realmente funcionando

    Painel administrativo para organizar os chamados e categorias

    Mais segurança: criptografia, autenticação reforçada e proteção de dados

    Interface mais bonita, mais rápida e ainda mais responsiva

 - Fase 3 – No longo prazo (pensando grande)
    Aqui a gente sonha alto. O Help On pode crescer e virar referência:

    Integração com APIs externas e banco de dados real

    Dashboard com métricas de desempenho e satisfação dos usuários

    Suporte para várias instituições e perfis diferentes

    Tradução para outros idiomas e expansão internacional

    Atualizações automáticas sem derrubar o sistema

## Requisitos de Servidor
 Sistema Operacional
Ubuntu Server 22.04 LTS (ou equivalente Linux)

Alternativas: Debian 11, CentOS 8, Windows Server 2019+

 Versões de Tecnologias
Node.js: v18.17.1 ou superior

(Não utiliza Python ou Java nesta versão)

 Memória RAM
Mínimo: 1 GB

Recomendado: 2 GB ou mais para ambientes com múltiplos usuários

 Espaço em Disco
Mínimo: 500 MB para aplicação + logs

Recomendado: 2 GB para expansão e armazenamento de dados

 Portas Necessárias
HTTP: Porta 80

HTTPS: Porta 443

WebSocket (tempo real): Porta 3000 (ou configurável)

 Dependências Específicas
NGINX: como proxy reverso para servir a aplicação com HTTPS

PM2: para gerenciamento de processos Node.js

MongoDB (ou Firebase): para persistência de dados

Docker (opcional): para facilitar deploy e escalabilidade

Certbot: para geração automática de certificados SSL

## Recursos Utilizados
React 18.3.1
TypeScript 5.5.3
Tailwind CSS 3.4.1
Vite 5.4.2
Mock Data
HTML
Visual Studio Code
Bolt new
## Screenshots

https://drive.google.com/file/d/1NfmbdZyhWsj_qmwgzONvcePqGzCqvpoA/view?usp=sharing

https://drive.google.com/file/d/12jblvcNL21V8AYluu1OHJM4qCiabLz-H/view?usp=sharing

https://drive.google.com/file/d/1DD0OruasF_MK9w2ww-7fCxMBIlXQuZ99/view?usp=sharing

https://drive.google.com/file/d/1aK4VlDh1RLAepE5QS30SO0qIpM-nOC5V/view?usp=sharing

## Passo 1:
Entre no seu navegador e pesquise help on, depois clique para acessar o website

## Passo 2: 
Ao entrar no sistema utilize o email de demonstração:

Cliente@example.com - Senha : password


## Passo 3: 
Para realizar um chamado clique em 'Novo chamado'
Preencha os campos de titulo, prioridade e descrição e clique em enviar chamado

## Passo 4: 
Para ver seu chamado clique em 'histótrico' e veja todos os seus chamados 

## Contribuidores

- Enzo Santos – Técnico em Desenvolvimento de Sistemas 
- Eduardo Araujo – Técnico em Desenvolvimento de Sistemas  
- Pedro Henrique – Técnico em Desenvolvimento de Sistemas
