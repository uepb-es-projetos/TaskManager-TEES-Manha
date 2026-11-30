# Especificação Técnica do Projeto

**Universidade Estadual da Paraíba — UEPB**  
**Campus VII · Patos-PB**  
**Disciplina:** Tópicos Especiais de Engenharia de Software I  
**Professora:** Rebeca Barbosa Lourenço  
**Projeto:** Tecnologia para conectar pessoas a oportunidades de trabalho  
**Contexto Escolhido:** Agendamento de Barbearia  
**Data / Versão:** 09/11/2026 — v3.0  

---

## Identificação da Equipe (Equipe 1)

| Integrante | Papel na Unidade 1 | Função Técnica na Unidade 2 |
| :--- | :--- | :--- |
| **Nilton Junior** | Product Owner (PO) | Backend |
| **Rafael Borja** | UX Designer | Backend |
| **João Kleber Sousa Medeiros** | Qualidade e Documentação | Backend |

---

## 1. Contexto e Público-Alvo

### 1.1 Recorte do Problema
Dificuldade de clientes de barbearias em encontrar horários disponíveis e realizar agendamentos de forma rápida e organizada, além da dificuldade dos barbeiros em controlar seus horários e manter os clientes informados sobre os agendamentos.

### 1.2 Público Envolvido
O público envolvido é formado por clientes de barbearias que desejam agendar serviços de corte de cabelo e barba, principalmente pessoas que buscam praticidade para consultar horários e realizar seus agendamentos. Também fazem parte do público os barbeiros, responsáveis pela realização dos serviços e pelo gerenciamento de seus horários de atendimento.

### 1.3 Justificativa da Escolha
O gerenciamento de agendamentos por meios informais, como mensagens pelo WhatsApp ou anotações manuais, pode gerar conflitos de horários, esquecimentos, dificuldade para consultar a disponibilidade e problemas na comunicação entre clientes e barbeiros. Um sistema de agendamento pode centralizar essas informações, facilitar a marcação de horários e melhorar a organização dos atendimentos.

### 1.4 Hipótese Inicial do Problema
A equipe acredita inicialmente que a ausência de um sistema centralizado para gerenciamento dos horários é uma das principais causas dos problemas de organização dos agendamentos. A utilização de diferentes meios de comunicação e controles manuais pode dificultar a consulta de horários disponíveis, aumentar a possibilidade de conflitos e prejudicar a comunicação entre clientes e barbeiros.

---

## 2. Product Backlog

### 2.1 Itens do Backlog

| ID | Item do Backlog (Funcionalidade / User Story) | Prioridade | Status |
| :---: | :--- | :---: | :---: |
| **BL01** | Como cliente, quero visualizar os horários disponíveis para escolher um horário adequado para meu atendimento. | Alta | Concluído |
| **BL02** | Como cliente, quero agendar um serviço de barbearia para reservar meu horário. | Alta | Concluído |
| **BL03** | Como barbeiro, quero cadastrar e gerenciar meus horários disponíveis para organizar meus atendimentos. | Alta | Concluído |
| **BL04** | Como cliente, quero consultar meus agendamentos para verificar as datas e os horários reservados. | Média | Concluído |
| **BL05** | Como cliente, quero cancelar ou remarcar um agendamento para ajustar meus compromissos. | Média | Concluído |
| **BL06** | Como cliente, quero receber uma confirmação do agendamento para saber que minha reserva foi registrada. | Média | Concluído |

### 2.2 Ferramenta e Quadro de Acompanhamento
- **Ferramenta:** GitHub Projects

### 2.3 Histórico de Revisões do Backlog

| Data | Alteração Realizada | Responsável |
| :---: | :--- | :--- |
| **30/09/2026** | Criação do backlog inicial | Equipe |
| **04/11/2026** | Revisão do backlog após prototipação | Equipe |

---

## 3. Problema Central

### 3.1 Declaração do Problema
A investigação, realizada com 10 clientes de barbearia, identificou que o processo de agendamento ainda depende principalmente de comunicação direta com o barbeiro. Entre os participantes, 6 utilizam o WhatsApp para marcar horários e 4 realizam o agendamento presencialmente. Embora parte dos clientes não enfrente dificuldades, 6 dos 10 entrevistados afirmaram que têm dificuldade para conseguir ou confirmar um horário pelo menos ocasionalmente (3 responderam "às vezes" e 3 "raramente").

As principais dificuldades relatadas foram a demora na resposta (3 respostas) e a dificuldade para encontrar horários disponíveis (2 respostas). Também foram identificados casos de falta de confirmação clara e problemas relacionados a conflitos, atrasos ou desencontros de informações. Dessa forma, o problema central identificado é a dependência de processos manuais e da comunicação direta para consultar disponibilidade, realizar e confirmar agendamentos, tornando o processo menos ágil e dificultando o acesso às informações de horários.

### 3.2 Causas Identificadas
1. Dependência do WhatsApp e do atendimento presencial para realizar os agendamentos.
2. Ausência de uma ferramenta centralizada que apresente os horários disponíveis de forma clara.
3. Necessidade de comunicação direta com o barbeiro para consultar, confirmar, cancelar ou remarcar horários.
4. Falta de automação no processo de confirmação e organização dos agendamentos.

### 3.3 Consequências e Impactos
- Demora para conseguir uma resposta e confirmar um horário (apontada por 3 participantes como principal dificuldade).
- Dificuldade para encontrar horários disponíveis (apontada por 2 participantes).
- Possibilidade de conflitos, atrasos ou desencontros de informações relacionados aos horários.
- Maior dependência da disponibilidade do barbeiro para responder às solicitações dos clientes.
- Processo menos prático para clientes que desejam escolher rapidamente um horário.

### 3.4 Tratamento Atual e Limitações
Atualmente, os clientes realizam os agendamentos principalmente por WhatsApp (60%) ou presencialmente (40%). Esse processo permite que os clientes consigam marcar seus horários, mas depende da comunicação direta com o barbeiro e não oferece visualização imediata dos horários disponíveis.

As respostas reforçam a necessidade de um sistema web ou aplicativo com visualização imediata da agenda do profissional e automação na confirmação.

---

## 4. Evidências da Investigação

### 4.1 Técnica Utilizada
Entrevista por meio de questionário estruturado, aplicada a pessoas que utilizam serviços de barbearia.

### 4.2 Perfil dos Investigados e Amostra
Amostra de 10 participantes com experiência em agendamento de serviços de barbearia: 6 responderam via formulário digital e 4 presencialmente.

### 4.3 Principais Evidências
- **Dificuldades no agendamento:** 6 dos 10 participantes relataram enfrentar dificuldades no processo ao menos ocasionalmente.
- **Demora nas respostas:** 3 participantes apontaram a lentidão no retorno como principal obstáculo.
- **Dificuldade de visualização de horários:** 2 participantes destacaram a falta de clareza nos horários livres.
- **Necessidades manifestadas:** Sistema de agendamento web/app acessível, confirmação imediata e visão dos horários disponíveis por profissional.

### 4.4 Anexos da Investigação
- **Formulário aplicado:** [Acessar Google Forms da Pesquisa](https://docs.google.com/forms/d/e/1FAIpQLSeTCUGwiIbtrxSdgmfxHBeX28rAKiFL-j_XgMeGbepd9T7c0Q/closedform)

---

## 5. Requisitos do Sistema

### 5.1 Requisitos Funcionais (RF)

| ID | Descrição do Requisito | Prioridade |
| :---: | :--- | :---: |
| **RF01** | Cadastro de usuários (clientes e barbeiros) | Alta |
| **RF02** | Gestão de dados cadastrais de perfil | Alta |
| **RF03** | Autenticação e login no sistema | Alta |
| **RF04** | Gerenciamento de sessão ativa | Média |
| **RF05** | Identificação e controle de perfil de acesso | Alta |
| **RF06** | Listagem de barbeiros disponíveis | Alta |
| **RF07** | Listagem de serviços oferecidos com valores e duração | Alta |
| **RF08** | Seleção de barbeiro de preferência | Alta |
| **RF09** | Consulta de datas e horários disponíveis em tempo real | Alta |
| **RF10** | Realização de agendamento de horário | Alta |
| **RF11** | Seleção de serviços durante o agendamento | Alta |
| **RF12** | Consulta de agendamentos realizados | Alta |
| **RF13** | Cancelamento e remarcação de agendamentos | Média |
| **RF14** | Painel de visão geral com próximos compromissos | Média |
| **RF15** | Gerenciamento de serviços (adicionar, editar, desativar) | Alta |
| **RF16** | Consulta de serviços cadastrados pelo profissional | Média |
| **RF17** | Consulta financeira e acompanhamento de receita | Média |
| **RF18** | Histórico completo de atendimentos e serviços prestados | Média |
| **RF19** | Indicadores de desempenho operacional da barbearia | Baixa |

### 5.2 Requisitos Não Funcionais (RNF)

| ID | Descrição do Requisito | Prioridade |
| :---: | :--- | :---: |
| **RNF01** | **Usabilidade:** Interface intuitiva, acessível e de fácil aprendizado | Alta |
| **RNF02** | **Responsividade:** Adaptação completa a dispositivos móveis e desktops | Alta |
| **RNF03** | **Segurança:** Proteção contra acessos indevidos e armazenamento seguro | Alta |
| **RNF04** | **Controle de Acesso:** Separação estrita entre funções de cliente e barbeiro | Alta |
| **RNF05** | **Integridade dos Dados:** Consistência das reservas sem duplicidade de horários | Alta |
| **RNF06** | **Disponibilidade:** Operação contínua da plataforma para agendamentos 24/7 | Alta |
| **RNF07** | **Desempenho:** Tempo de resposta rápido nas consultas de agenda | Alta |
| **RNF08** | **Compatibilidade:** Funcionamento adequado nos principais navegadores web | Alta |
| **RNF09** | **Manutenibilidade:** Código estruturado e modularizado para suporte contínuo | Alta |
| **RNF10** | **Privacidade (LGPD):** Conformidade com a Lei Geral de Proteção de Dados | Alta |

---

## 6. Protótipo e Validação

### 6.1 Ferramenta e Link de Acesso
- **Protótipo Navegável (Figma):** [Acessar Protótipo Interativo](https://www.figma.com/proto/K7UBJk2HYktioSCq6UOkoi/Untitled?node-id=20-136&p=f&t=9OzjFUz7ZleFAzZQ-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1)

### 6.2 Principais Fluxos Representados
1. **Fluxo 1 — Acesso inicial ao sistema (Login):** Tela de boas-vindas e credenciais.
2. **Fluxo 2 — Cadastro de usuário:** Registro segmentado (Cliente ou Barbeiro).
3. **Fluxo 3 — Autenticação:** Validação de credenciais e redirecionamento.
4. **Fluxo 4 — Consulta de barbeiros e agenda:** Visualização de profissionais e disponibilidades.
5. **Fluxo 5 — Agendamento de horário:** Seleção de profissional, serviço, data e horário com confirmação.
6. **Fluxo 6 — Painel de controle do barbeiro:** Visão de atendimentos, métricas diárias e receita.
7. **Fluxo 7 — Gerenciamento de serviços:** Adição, edição e controle de preços dos serviços.
8. **Fluxo 8 — Acompanhamento financeiro:** Relatórios de faturamento do dia e dos últimos 30 dias.

### 6.3 Validação com Usuários
- **Período:** 26/10/2026 a 30/10/2026  
- **Amostra:** 4 participantes do público-alvo  
- **Resultados:** 100% dos participantes consideraram o fluxo intuitivo e relataram facilidade em concluir o agendamento sem bloqueios. Sugestões de melhoria incluíram login social e maior destaque para visualização imediata dos horários livres.

---

## 7. Quadro de Responsabilidades da Equipe (Unidade 2)

| Integrante | Papel na Unidade 1 | Função Técnica na Unidade 2 | Responsabilidades Principais |
| :--- | :--- | :--- | :--- |
| **Nilton Junior** | Product Owner (PO) | Backend | Regras de negócio, endpoints de agendamento e autenticação |
| **Rafael Borja** | UX Designer | Backend | Modelagem de dados, validações e rotas de serviços |
| **João Kleber** | Qualidade e Doc. | Backend | Arquitetura de banco, integridade de horários e testes |

---

## 8. Modelo de Negócio (Business Model Canvas)

### 8.1 Síntese do Canvas

```
+--------------------------+-----------------------+-----------------------+------------------------+--------------------------+
| Parcerias Principais     | Atividades Principais | Proposta de Valor     | Relacionamento         | Segmentos de Clientes    |
| - Hospedagem em nuvem    | - Desenvolvimento     | - Agendamento rápido  | - Interface intuitiva  | - Barbeiros/Proprietários|
| - Gateways de pagamento  | - Manutenção contínua | - Gestão financeira   | - Lembretes por e-mail |   (assinatura mensal)    |
| - Serviços de e-mail     | - Testes e segurança  | - Eliminação de erros |   2h antes do corte    | - Clientes finais        |
|                          | - Divulgação          |   de horário          |                        |   (acesso gratuito)      |
+--------------------------+-----------------------+-----------------------+------------------------+--------------------------+
| Recursos Principais      |                       | Canais                                                                    |
| - Servidores e banco     |                       | - Plataforma web responsiva (celular/PC)                                  |
| - Serviço de disparo     |                       | - Redes sociais (Instagram, WhatsApp) e indicações diretas                |
+--------------------------+-----------------------+---------------------------------------------------------------------------+
| Estrutura de Custos                              | Fontes de Receita                                                         |
| - Hospedagem em nuvem, domínio e banco de dados  | - Assinatura mensal fixa cobrada dos barbeiros e estabelecimentos         |
| - Taxas de gateway de pagamento e e-mails        | - Agendamento e navegação 100% gratuitos para os clientes finais          |
+--------------------------------------------------+---------------------------------------------------------------------------+
```

### 8.2 Decisões Estratégicas da Equipe

- **Segmento de Clientes:** Barbeiros pagam mensalidade fixa para controle de clientes e finanças; clientes finais utilizam gratuitamente.
- **Proposta de Valor:** Fim dos conflitos de agenda via WhatsApp, agendamento em poucos cliques e relatórios financeiros claros.
- **Canais:** Aplicação web responsiva acessível por smartphones e navegadores tradicionais.
- **Relacionamento:** Confirmações automáticas e lembrete com 2 horas de antecedência por e-mail para reduzir a taxa de não comparecimento.
- **Fontes de Receita:** Modelo SaaS (Software as a Service) com plano mensal simples para profissionais.
- **Recursos Principais:** Infraestrutura em nuvem, banco de dados relacional e serviços integrados de notificação.
- **Atividades Principais:** Desenvolvimento iterativo, monitoramento de integridade e suporte.
- **Parcerias Principais:** Provedor de hospedagem em nuvem, provedor de SMTP para notificações e processador de pagamentos digitais.
- **Custos:** Infraestrutura, taxas de processamento, domínio e divulgação.
