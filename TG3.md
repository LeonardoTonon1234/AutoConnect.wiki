# TG3 - Levantamento e Especificação de Requisitos

## Levantamento de Requisitos

### Requisitos Iniciais (Individual):

1. O sistema deve permitir ao usuário visualizar informações detalhadas sobre o veículo.
2. O sistema permite a customização visual do veículo em tempo real.
3. O usuário pode agendar serviços de manutenção e revisão diretamente pela plataforma.
4. O sistema envia notificações ao usuário sobre a data de revisão do veículo.

---

## Especificação de Requisitos

### 1. Especificação de Requisitos do Sistema

#### **Tabela de Requisitos**

Os requisitos do sistema estão formalizados e apresentados na tabela abaixo, divididos em **Requisitos Funcionais** (RF) e **Requisitos Não Funcionais** (RNF):

| Tipo de Requisito | Requisito                                                                 | Prioridade |
|-------------------|---------------------------------------------------------------------------|------------|
| RF                | O usuário pode visualizar o status atual do veículo                       | Alta       |
| RF                | O sistema permite personalização visual do veículo com diferentes modelos e cores | Alta       |
| RF                | O sistema envia notificações automáticas para lembrar de agendamentos de serviços | Alta       |
| RF                | O sistema permite ao usuário agendar serviços de manutenção               | Alta       |
| RF                | O usuário pode visualizar o histórico de serviços e manutenções realizados | Média      |
| RF                | O sistema permite acesso a manuais e guias sobre o veículo                | Média      |
| RNF               | O sistema deve ser compatível com dispositivos móveis e desktops          | Alta       |
| RNF               | O sistema deve estar disponível 99,9% do tempo                            | Alta       |
| RNF               | O sistema deve responder a requisições em até 1 segundo                   | Alta       |
| RNF               | O sistema deve ser facilmente atualizado e mantido para correção de erros | Média      |

---

### 2. Template dos Requisitos Suplementares

Os requisitos suplementares foram baseados no seguinte template, ajustado ao **AutoConnect**:

#### Histórico de Revisões

| Versão | Data       | Descrição                                              | Autor                  |
|--------|------------|--------------------------------------------------------|------------------------|
| 1.0    | 19/09/2024 | Primeira versão do documento de requisitos              | Leonardo De Castro Tonon|
| 1.1    | 19/09/2024 | Revisão e ajustes finais                                | Rafael Stocco Vieira    |

#### Introdução

Este documento é o repositório de todos os requisitos do sistema **AutoConnect**, incluindo os não documentados nos casos de uso.

#### Segurança

- Toda utilização requer autenticação do usuário.
- Mensalmente os usuários devem realizar a alteração da senha de acesso ao sistema.
- Para usuários da gerência, a autenticação deve ser realizada utilizando duplo fator de verificação.

#### Usabilidade

**Fatores Humanos:**

- O cliente será capaz de ver o que está escrito em um grande monitor de vídeo. Dessa forma:
  - O texto deve ser facilmente visível a uma distância de um metro.
  - Cores associadas com formas comuns de daltonismo devem ser evitadas.

Velocidade, facilidade e processamento isento de erros são de importância primordial no sistema, garantindo uma experiência positiva.

#### Confiabilidade

**Facilidade de Recuperação:**

- Se ocorrer uma falha no uso de um serviço externo (autorização de pagamentos, sistema de contabilidade, etc.), o sistema deve armazenar localmente e seguir em frente, permitindo completar a tarefa. Mais análise é necessária em casos mais complexos.

#### Desempenho

- O sistema deve ser capaz de processar operações rapidamente, com uma meta de autorização em menos de um minuto para 90% das transações.

---

### 3. Requisitos Funcionais Utilizando Casos de Uso

#### Caso de Uso: Personalização de Veículo

1. O usuário acessa a página de customização de veículo.
2. O sistema carrega o modelo do carro selecionado.
3. O usuário seleciona a cor, tipo de roda e acessórios desejados.
4. O sistema atualiza o modelo 3D do veículo em tempo real.
5. O usuário confirma a personalização.
6. O sistema salva a configuração no perfil do usuário.
7. O caso de uso é encerrado.

---

### 4. Requisitos Não Funcionais

| Requisito Não Funcional | Descrição                                                                                          |
|-------------------------|----------------------------------------------------------------------------------------------------|
| Segurança               | Toda interação do usuário com o sistema requer autenticação com nome de usuário e senha             |
| Confiabilidade          | O sistema deve ter uma disponibilidade de 99,9%, garantindo que serviços estejam sempre disponíveis |
| Usabilidade             | O sistema deve ser intuitivo e fácil de usar para todas as faixas etárias                          |
| Desempenho              | O tempo de resposta deve ser inferior a 1 segundo para todas as operações                           |
| Manutenibilidade        | O sistema deve ser facilmente atualizado para incorporação de novas funcionalidades                 |
| Compatibilidade         | O sistema deve ser acessível via dispositivos móveis (Android, iOS) e navegadores modernos (Chrome, Firefox) |

---

### 5. Regras de Negócio

| ID  | Regra                                                                                   | Mutabilidade                                    | Fonte                  |
|-----|-----------------------------------------------------------------------------------------|-------------------------------------------------|------------------------|
| 1   | Descontos de 10% para manutenções agendadas em datas especiais (por exemplo, Black Friday) | Alta. Os períodos podem variar a critério do sistema | Política de Descontos  |
| 2   | Cancelamento de agendamentos com até 24 horas de antecedência sem multa                  | Média. Aplicável conforme política de cancelamento | Política de Cancelamento |
| 3   | Regras de fidelidade: a cada 5 manutenções, o usuário ganha um serviço gratuito           | Alta. As regras podem ser ajustadas para campanhas de fidelidade | Política de Fidelidade |

---





