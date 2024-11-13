# TG5 – Modularização – Diagrama de Componentes

---

## Visão de Alto Nível do Sistema

O sistema desenvolvido é uma plataforma digital para gerenciar e personalizar veículos, possibilitando que os usuários acessem funcionalidades como personalização visual, agendamento de serviços de manutenção e participação em uma comunidade de proprietários. O sistema é composto por módulos que desempenham funções específicas:

- **Personalização de Veículo**: Permite que os usuários customizem as características visuais de seus veículos, como cor e acessórios.
- **Agendamento de Serviço**: Facilita o agendamento de serviços de manutenção e revisão de veículos.
- **Comunidade de Proprietários**: Cria um espaço para interação e troca de informações entre proprietários de veículos.
- **Autenticador**: Gerencia a autenticação e segurança do sistema, garantindo que apenas usuários autorizados acessem as funcionalidades.
- **Banco de Dados**: Armazena informações essenciais do sistema, como dados de usuários, configurações de personalização e históricos de manutenção.
- **Interface do Aplicativo**: Serve como um ponto central de comunicação entre o usuário e os principais módulos do sistema, gerenciando a interação com as funcionalidades oferecidas.

---

## Descrição das Conexões dos Componentes

1. **Interface do Aplicativo → Personalização de Veículo**: A Interface do Aplicativo se conecta ao módulo de Personalização de Veículo para permitir que os usuários customizem o visual de seus veículos diretamente através do aplicativo.
2. **Interface do Aplicativo → Agendamento de Serviço**: Permite que os usuários agendem serviços de manutenção pelo aplicativo, conectando-os ao módulo de Agendamento de Serviço.
3. **Interface do Aplicativo → Comunidade de Proprietários**: Facilita a interação dos usuários com a Comunidade de Proprietários, proporcionando um espaço de comunicação e troca de experiências.
4. **Interface do Aplicativo → Autenticador**: Para garantir a segurança, a Interface do Aplicativo se conecta ao Autenticador para verificar as credenciais dos usuários antes de acessar outras funcionalidades.
5. **Personalização de Veículo → Banco de Dados**: O módulo de Personalização de Veículo se conecta ao Banco de Dados para armazenar e recuperar configurações de personalização dos usuários. Essa conexão garante que as preferências dos usuários sejam salvas e possam ser acessadas em sessões futuras.
6. **Agendamento de Serviço → Banco de Dados**: O módulo de Agendamento de Serviço utiliza o Banco de Dados para registrar e consultar os agendamentos realizados pelos usuários. Isso permite um controle preciso dos serviços de manutenção e revisões futuras.
7. **Comunidade de Proprietários → Banco de Dados**: A Comunidade de Proprietários se conecta ao Banco de Dados para armazenar informações de interações, como postagens e comentários entre usuários, proporcionando um histórico de atividades.
8. **Autenticador → Banco de Dados**: O Autenticador interage com o Banco de Dados para verificar as credenciais dos usuários durante o login, garantindo que apenas usuários autorizados tenham acesso ao sistema.

---

**Diagrama de Componentes**

![Diagrama de Componentes](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/%7BCB6DD385-18C6-4BBA-B27C-1586D417055D%7D.png)

---
