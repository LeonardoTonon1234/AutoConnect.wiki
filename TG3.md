# TG3 - Levantamento e Especificação de Requisitos

## Histórico de Revisões

| Versão | Data       | Descrição                                        | Autor                       |
|--------|------------|--------------------------------------------------|-----------------------------|
| 1.0    | 19/09/2024 | Primeira versão do documento de requisitos.      | Leonardo De Castro Tonon    |
| 1.1    | 19/09/2024 | Revisão e ajustes finais.                       | Rafael Stocco Vieira        |

---

## Introdução

Este documento apresenta o levantamento e a especificação dos requisitos para o sistema **AutoConnect**. Com base nos artefatos produzidos anteriormente (TG1 e TG2), foram identificados os principais requisitos funcionais, não funcionais e as regras de negócio que irão guiar o desenvolvimento do sistema.

O objetivo é fornecer uma visão clara e detalhada das funcionalidades esperadas, assegurando que o sistema atenda às necessidades dos usuários e aos objetivos da montadora.

---

## Levantamento de Requisitos

### Metodologia

O levantamento de requisitos foi realizado utilizando os artefatos produzidos até o momento, incluindo casos de uso, protótipos e o modelo de domínio. Uma coleta colaborativa foi feita entre os membros do grupo, onde cada um trouxe seus insights e requisitos identificados para discussão e consolidação.

### Requisitos Identificados

#### Principais Requisitos Funcionais

1. **Autenticação de Usuário**
   - O sistema deve permitir que os usuários façam login com um nome de usuário e senha.
   - A autenticação deve ser segura e confiável para proteger os dados dos usuários.

2. **Personalização de Veículos**
   - Os clientes devem poder personalizar seus veículos online.
   - Inclui opções como escolha de cores, rodas, acessórios e recursos tecnológicos.
   - A personalização deve ser refletida em uma visualização em 3D ou realidade aumentada.

3. **Agendamento de Serviços**
   - O sistema deve possibilitar que os clientes agendem serviços de manutenção para seus veículos.
   - Os clientes devem ter a opção de cancelar ou alterar um agendamento dentro de um período específico.

4. **Notificações e Lembretes**
   - O sistema deve enviar notificações automáticas aos clientes sobre agendamentos e outras atualizações relevantes.
   - Ajuda a manter os usuários informados e a evitar esquecimentos.

5. **Participação na Comunidade**
   - Os usuários devem poder interagir em uma comunidade exclusiva de proprietários.
   - Inclui a capacidade de criar postagens, comentar e compartilhar informações relacionadas aos veículos.

6. **Suporte ao Cliente**
   - O sistema deve oferecer uma central de suporte.
   - Inclui perguntas frequentes, tutoriais e a possibilidade de contato direto com a equipe de suporte.

7. **Criação de Campanhas**
   - A equipe de marketing deve ter ferramentas para criar e gerenciar campanhas promocionais através do sistema.
   - Permite que o AutoConnect promova seus serviços e produtos de maneira eficaz.

#### Principais Requisitos Não Funcionais

1. **Segurança**
   - O sistema deve garantir a segurança dos dados dos usuários, protegendo informações confidenciais durante a autenticação e o uso.
   - Deve haver medidas para prevenir ataques, como autenticação inadequada, injeção de código malicioso e acesso não autorizado.

2. **Desempenho**
   - O sistema deve ser responsivo e eficiente.
   - Os tempos de resposta para ações como login, personalização de veículos e agendamento de serviços devem ser inferiores a 2 segundos.

3. **Disponibilidade**
   - O AutoConnect deve estar disponível para os usuários pelo menos 99,9% do tempo.
   - Envolve redundância de servidores, balanceamento de carga e planos de contingência para lidar com falhas.

4. **Escalabilidade**
   - O sistema deve ser capaz de lidar com um grande número de usuários simultâneos.
   - Deve escalar horizontalmente e verticalmente sem comprometer o desempenho.

5. **Usabilidade**
   - A interface do usuário deve ser intuitiva e fácil de usar.
   - Inclui design responsivo, navegação clara e feedback adequado para ações realizadas.

6. **Manutenibilidade**
   - O código-fonte e a arquitetura devem ser bem documentados e organizados.
   - Facilita a manutenção futura e a implementação de melhorias.

7. **Compatibilidade**
   - O sistema deve ser compatível com diferentes dispositivos (computadores, tablets, smartphones) e navegadores.
   - Também deve ser compatível com diferentes sistemas operacionais, como Windows, iOS e Android.

8. **Confiabilidade**
   - O sistema deve minimizar falhas e erros.
   - Inclui testes rigorosos, monitoramento contínuo e planos de recuperação em caso de problemas.

9. **Legal e Regulatório**
   - O AutoConnect deve cumprir todas as leis e regulamentações aplicáveis, como a Lei Geral de Proteção de Dados (LGPD).

10. **Desempenho de Banco de Dados**
    - O desempenho do banco de dados deve ser otimizado para consultas rápidas e eficientes.
    - Crucial para garantir que as operações de agendamento e personalização sejam executadas sem atrasos significativos.

---

## Especificação de Requisitos

### Requisitos Funcionais

#### RF01 - Autenticação de Usuário

- **Descrição**: O sistema deve permitir que usuários façam login utilizando um nome de usuário e senha.
- **Pré-condições**: O usuário deve estar cadastrado no sistema.
- **Pós-condições**: O usuário tem acesso às funcionalidades correspondentes ao seu perfil.
- **Fluxo Principal**:
  1. O usuário acessa a tela de login.
  2. Insere nome de usuário e senha.
  3. O sistema valida as credenciais.
  4. O usuário é redirecionado para a página inicial.
- **Fluxo de Exceção**:
  - Credenciais inválidas: O sistema exibe uma mensagem de erro e permite nova tentativa.

#### RF02 - Personalização de Veículos

- **Descrição**: Permitir que os clientes personalizem seus veículos online.
- **Pré-condições**: Usuário autenticado.
- **Pós-condições**: As personalizações são salvas no perfil do usuário.
- **Fluxo Principal**:
  1. O usuário acessa a opção de personalização.
  2. Seleciona o modelo do veículo.
  3. Escolhe cores, rodas e acessórios.
  4. Visualiza as alterações em 3D ou realidade aumentada.
  5. Confirma a personalização.
- **Fluxo de Exceção**:
  - Opção indisponível: O sistema informa indisponibilidade e sugere alternativas.

#### RF03 - Agendamento de Serviços

- **Descrição**: O sistema deve possibilitar o agendamento de serviços de manutenção.
- **Pré-condições**: Usuário autenticado.
- **Pós-condições**: Agendamento registrado e notificação enviada.
- **Fluxo Principal**:
  1. O usuário acessa a opção de agendamento.
  2. Escolhe o tipo de serviço.
  3. Seleciona data e hora disponíveis.
  4. Confirma o agendamento.
  5. O sistema envia uma confirmação.
- **Fluxo de Exceção**:
  - Horário indisponível: O sistema oferece datas alternativas.

#### RF04 - Cancelar ou Alterar Agendamento

- **Descrição**: Permitir que o cliente cancele ou altere um agendamento dentro de um período específico.
- **Pré-condições**: Agendamento existente.
- **Pós-condições**: Agendamento alterado ou cancelado.
- **Fluxo Principal**:
  1. O usuário acessa seus agendamentos.
  2. Seleciona o agendamento a ser alterado ou cancelado.
  3. Confirma a ação.
  4. O sistema atualiza as informações e envia notificação.

#### RF05 - Participação na Comunidade

- **Descrição**: Os usuários devem poder interagir em uma comunidade exclusiva de proprietários.
- **Pré-condições**: Usuário autenticado.
- **Pós-condições**: Postagem ou interação registrada.
- **Fluxo Principal**:
  1. O usuário acessa a comunidade.
  2. Visualiza postagens existentes.
  3. Cria uma nova postagem ou comenta em uma existente.
  4. O sistema salva e exibe a interação.

#### RF06 - Suporte ao Cliente

- **Descrição**: O sistema deve oferecer uma central de suporte.
- **Pré-condições**: Usuário acessa a central de suporte.
- **Pós-condições**: Solicitação de suporte registrada.
- **Fluxo Principal**:
  1. O usuário acessa a seção de suporte.
  2. Consulta perguntas frequentes ou envia uma nova solicitação.
  3. Preenche o formulário de contato.
  4. O sistema envia a solicitação para a equipe de suporte.

#### RF07 - Criação de Campanhas

- **Descrição**: A equipe de marketing deve poder criar e gerenciar campanhas promocionais.
- **Pré-condições**: Usuário com perfil de marketing autenticado.
- **Pós-condições**: Campanha criada e programada.
- **Fluxo Principal**:
  1. O usuário acessa o módulo de marketing.
  2. Seleciona a opção para criar nova campanha.
  3. Define os detalhes da campanha (público-alvo, duração, conteúdo).
  4. Salva e programa a campanha.
  5. O sistema armazena e agenda a execução.

---

### Requisitos Não Funcionais

#### RNF01 - Segurança

- **Descrição**: O sistema deve garantir a segurança dos dados dos usuários.
- **Detalhes**:
  - Criptografia de dados sensíveis.
  - Uso de protocolos seguros (HTTPS).
  - Implementação de autenticação de dois fatores para perfis administrativos.
  - Proteção contra ataques como SQL Injection e Cross-Site Scripting (XSS).

#### RNF02 - Desempenho

- **Descrição**: O sistema deve ser responsivo e eficiente.
- **Detalhes**:
  - Tempo de resposta inferior a 2 segundos para ações críticas.
  - Capacidade de suportar até 10.000 usuários simultâneos sem degradação significativa.

#### RNF03 - Disponibilidade

- **Descrição**: O AutoConnect deve estar disponível pelo menos 99,9% do tempo.
- **Detalhes**:
  - Infraestrutura com redundância.
  - Planos de contingência para falhas e manutenção programada.

#### RNF04 - Escalabilidade

- **Descrição**: O sistema deve escalar conforme o crescimento da base de usuários.
- **Detalhes**:
  - Arquitetura baseada em microserviços.
  - Utilização de serviços de nuvem para recursos elásticos.

#### RNF05 - Usabilidade

- **Descrição**: A interface deve ser intuitiva e amigável.
- **Detalhes**:
  - Design responsivo para diferentes dispositivos.
  - Padrões de navegação consistentes.
  - Feedback claro para ações do usuário.

#### RNF06 - Manutenibilidade

- **Descrição**: O sistema deve ser fácil de manter e evoluir.
- **Detalhes**:
  - Código bem documentado.
  - Padrões de codificação consistentes.
  - Testes automatizados e integração contínua.

#### RNF07 - Compatibilidade

- **Descrição**: Compatibilidade com diversos dispositivos e navegadores.
- **Detalhes**:
  - Suporte a navegadores modernos (Chrome, Firefox, Safari, Edge).
  - Aplicativos nativos para iOS e Android.
  - Funcionalidade consistente em diferentes sistemas operacionais.

#### RNF08 - Confiabilidade

- **Descrição**: O sistema deve operar sem falhas significativas.
- **Detalhes**:
  - Monitoramento contínuo.
  - Logs de erro detalhados.
  - Procedimentos de backup e recuperação.

#### RNF09 - Legal e Regulatório

- **Descrição**: Conformidade com leis e regulamentações aplicáveis.
- **Detalhes**:
  - Adequação à LGPD para proteção de dados pessoais.
  - Termos de uso e políticas de privacidade claros.

#### RNF10 - Desempenho de Banco de Dados

- **Descrição**: Otimização do banco de dados para alto desempenho.
- **Detalhes**:
  - Índices adequados nas tabelas.
  - Consultas otimizadas.
  - Replicação e sharding se necessário.

---

### Regras de Negócio

| ID   | Nome da Regra                            | Descrição                                                                                                                                   | Fonte                            | Mutabilidade |
|------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|--------------|
| RN01 | Validação de Dados                       | O sistema deve validar todas as entradas de dados dos usuários para garantir consistência e integridade.                                      | Políticas Internas               | Média        |
| RN02 | Restrições de Acesso                     | Diferentes níveis de acesso para clientes, suporte e marketing, garantindo que cada usuário acesse apenas as funcionalidades pertinentes.     | Políticas de Segurança           | Alta         |
| RN03 | Políticas de Cancelamento e Reagendamento| Cancelamentos de agendamentos devem ser feitos com no mínimo 24 horas de antecedência; caso contrário, poderá haver cobrança de taxa.        | Termos de Serviço                | Alta         |
| RN04 | Comunidade de Proprietários              | Usuários devem seguir diretrizes de comportamento na comunidade, incluindo respeito mútuo e proibição de conteúdos impróprios.                | Código de Conduta                 | Média        |
| RN05 | Segurança de Dados                       | Dados pessoais e confidenciais devem ser protegidos conforme a LGPD, incluindo consentimento para uso de informações.                         | Regulamentações Legais (LGPD)    | Alta         |
| RN06 | Tempo de Resposta do Suporte             | A equipe de suporte deve responder às solicitações dos clientes em até 24 horas úteis.                                                        | Padrões de Atendimento           | Média        |
| RN07 | Regras de Promoção e Campanhas           | Campanhas de marketing devem ser aprovadas pela gerência e seguir diretrizes de orçamento e público-alvo.                                      | Estratégias de Marketing         | Média        |
| RN08 | Histórico de Atividades                  | O sistema deve registrar todas as ações realizadas pelos usuários para fins de auditoria e resolução de disputas.                             | Compliance e Auditoria           | Baixa        |

---






