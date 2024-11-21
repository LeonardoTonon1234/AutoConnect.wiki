# TG6 – Arquitetura em Camadas – Diagrama de Pacotes

## Arquitetura em Camadas

A arquitetura do sistema foi projetada utilizando o **Padrão de Arquitetura em Camadas**, que organiza os pacotes de acordo com suas responsabilidades. Essa abordagem proporciona uma separação clara de responsabilidades, facilita a manutenção, e promove a escalabilidade do sistema.

### Descrição das Camadas:

1. **Apresentação**:
   - Responsável pela interação com o usuário.
   - Inclui elementos como telas e interfaces gráficas que permitem o envio de dados e a visualização de informações.
   - Componentes principais:
     - `InterfaceAplicativo`
     - `TelaPersonalizacao`
     - `TelaDeLogin`

2. **Negócio**:
   - Centraliza as regras de negócio e a lógica da aplicação.
   - Recebe informações da camada de apresentação, processa-as e direciona os dados para a camada de persistência, quando necessário.
   - Componentes principais:
     - `GerenciadorAutenticacao`
     - `GerenciadorPersonalizacao`
     - `GerenciadorAgendamento`
     - `GerenciadorComunidade`

3. **Persistência**:
   - Atua como intermediária entre a camada de negócios e a camada de dados.
   - Encapsula o acesso aos dados e organiza a comunicação com o banco de dados.
   - Componentes principais:
     - `DAOUsuario`
     - `DAOPersonalizacao`
     - `DAOAgendamento`
     - `DAOComunidade`

4. **Dados**:
   - Representa o armazenamento físico das informações do sistema.
   - Inclui o banco de dados principal que armazena os registros e entidades do sistema.
   - Componentes principais:
     - `BancoDeDados`

---

## Diagrama de Pacotes

O diagrama de pacotes abaixo representa graficamente a arquitetura do sistema, destacando as dependências entre as camadas:

![Diagrama de Pacotes](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/{INSIRA_AQUI_O_LINK_DO_DIAGRAMA_DE_PACOTES}.png)

---

### Justificativa das Conexões:

1. **Apresentação → Negócio**:
   - A camada de apresentação envia solicitações para a camada de negócios processar os dados recebidos do usuário.

2. **Negócio → Persistência**:
   - A camada de negócios se comunica com a persistência para acessar, atualizar ou excluir informações armazenadas.

3. **Persistência → Dados**:
   - A camada de persistência conecta-se à camada de dados para realizar operações diretas no banco de dados.

---

### Benefícios da Arquitetura em Camadas:

- **Organização**: Separação clara entre interface, lógica de negócios e persistência.
- **Manutenção**: Facilita a atualização ou substituição de componentes de uma camada sem impactar as demais.
- **Escalabilidade**: Permite que as camadas sejam escaladas de forma independente, conforme a necessidade do sistema.
- **Reutilização**: Componentes bem definidos podem ser reaproveitados em outras partes do sistema ou projetos futuros.

---


