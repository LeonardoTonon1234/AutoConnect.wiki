# TG4 - Aplicação de Padrões GRASP

## Diagrama de Sequência

![ Diagrama de Sequência](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/%7B0A76EB63-F101-471A-B95E-FCABD8234045%7D.png)

---

## Padrões GRASP Aplicados

### 1. Criador (Creator)
**Motivo**: Utilizar o padrão Criador ajuda a centralizar a criação de objetos, facilitando o gerenciamento e a manutenção do código. Ao designar uma classe específica, como `AutoConnectApp`, para ser responsável pela criação de outros objetos, promove-se a consistência e a redução da complexidade no processo de criação.

---

### 2. Especialista em Informação (Information Expert)
**Motivo**: Atribuir responsabilidades à classe que possui as informações necessárias (no caso, `Veiculo` para personalizações) garante que a lógica de negócio esteja localizada na classe mais apropriada. Isso reduz a necessidade de transferência de dados entre classes, tornando o código mais eficiente e de fácil compreensão.

---

### 3. Controlador (Controller)
**Motivo**: O uso de um controlador, como `AgendaServicoController`, organiza o fluxo de operações. Centralizando a coordenação das ações, o sistema torna-se mais fácil de manter e expandir, oferecendo um ponto claro para a gestão das operações.

---

### 4. Alta Coesão (High Cohesion)
**Motivo**: Manter a alta coesão, atribuindo a `Comunidade` apenas a responsabilidade pelas interações dos usuários, garante que cada classe esteja focada em uma única responsabilidade. Isso melhora a legibilidade e facilita a manutenção e expansão futura do código.

---

### 5. Acoplamento Baixo (Low Coupling)
**Motivo**: Minimizar as dependências entre classes (como `Usuario` interagindo com interfaces) promove a modularidade do sistema. Isso facilita a manutenção e substituição de componentes, reduzindo o impacto de mudanças em outras partes do sistema.

---

### 6. Variantes Protegidas (Protected Variations)
**Motivo**: Proteger elementos do sistema contra variações em outras partes, como o uso de interfaces para serviços de oficina, permite que diferentes implementações sejam introduzidas sem impactar o restante do sistema. Isso aumenta a flexibilidade e a capacidade de adaptação às mudanças.

---

### 7. Polimorfismo (Polymorphism)
**Motivo**: O uso do polimorfismo permite que diferentes comportamentos sejam tratados de forma uniforme através de uma interface comum. Isso amplia a extensibilidade e a reutilização do código, facilitando a adição de novos tipos de serviços de manutenção sem alterações significativas no código existente.

---

**Observação**: O uso dos padrões GRASP contribui para uma estrutura de sistema organizada e eficiente, promovendo a facilidade de manutenção e a flexibilidade no desenvolvimento do **AutoConnect**.

---