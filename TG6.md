# TG6 – Arquitetura em Camadas – Diagrama de Pacotes

## Diagrama de Pacotes

![Diagrama de Pacotes](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/{INSIRA_AQUI_O_LINK_DO_DIAGRAMA_DE_PACOTES}.png)

---

## Arquitetura em Camadas

### 1. Apresentação
**Descrição**: Essa camada é responsável pela interação com o usuário, apresentando interfaces e recebendo as entradas. 
- **Componentes**:
  - `InterfaceAplicativo`
  - `TelaPersonalizacao`
  - `TelaDeLogin`

**Motivo**: Centralizar as funcionalidades de apresentação para garantir que a interação com o usuário seja intuitiva e eficiente, permitindo alterações na interface sem impacto direto nas demais camadas.

---

### 2. Negócio
**Descrição**: Centraliza as regras de negócio e a lógica do sistema.
- **Componentes**:
  - `GerenciadorAutenticacao`
  - `GerenciadorPersonalizacao`
  - `GerenciadorAgendamento`
  - `GerenciadorComunidade`

**Motivo**: Isolar a lógica de negócio garante que o comportamento do sistema seja consistente, facilitando a manutenção e a escalabilidade.

---

### 3. Persistência
**Descrição**: Intermedia o acesso ao banco de dados, encapsulando as operações de leitura e escrita.
- **Componentes**:
  - `DAOUsuario`
  - `DAOPersonalizacao`
  - `DAOAgendamento`
  - `DAOComunidade`

**Motivo**: A camada de persistência oferece uma interface que abstrai os detalhes da manipulação de dados, facilitando a reutilização e a independência do banco de dados.

---

### 4. Dados
**Descrição**: Responsável pelo armazenamento físico das informações do sistema.
- **Componentes**:
  - `BancoDeDados`

**Motivo**: Concentra todas as informações manipuladas pelo sistema, garantindo a integridade e a organização dos dados.

---

## Justificativa das Conexões

1. **Apresentação → Negócio**:  
   A camada de apresentação se comunica com a camada de negócios para enviar as entradas do usuário e receber os resultados processados.

2. **Negócio → Persistência**:  
   A camada de negócios depende da camada de persistência para acessar os dados necessários para processar as regras do sistema.

3. **Persistência → Dados**:  
   A camada de persistência realiza as operações de leitura e gravação diretamente no banco de dados, garantindo que os dados sejam manipulados de forma eficiente.

---

**Observação**: A organização em camadas promove a separação de responsabilidades, aumentando a modularidade, a escalabilidade e a manutenibilidade do sistema. Essa abordagem foi escolhida para garantir uma estrutura clara e robusta para o **AutoConnect**.

---
