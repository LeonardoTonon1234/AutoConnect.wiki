# TG5 – Modularização – Diagrama de Componentes


## Visão de Alto Nível do Sistema

O sistema desenvolvido é uma plataforma digital para gerenciar e personalizar veículos, possibilitando que os usuários acessem funcionalidades como personalização visual, agendamento de serviços de manutenção e participação em uma comunidade de proprietários. O sistema é composto por módulos que desempenham funções específicas:

- **Personalização de Veículo**: Permite que os usuários customizem as características visuais de seus veículos, como cor e acessórios.
- **Agendamento de Serviço**: Facilita o agendamento de serviços de manutenção e revisão de veículos.
- **Comunidade de Proprietários**: Cria um espaço para interação e troca de informações entre proprietários de veículos.
- **Autenticador**: Gerencia a autenticação e segurança do sistema, garantindo que apenas usuários autorizados acessem as funcionalidades.
- **Banco de Dados**: Armazena informações essenciais do sistema, como dados de usuários, configurações de personalização e históricos de manutenção.




## Descrição das Conexões dos Componentes

1. **Personalização de Veículo → Banco de Dados**: O módulo de Personalização de Veículo se conecta ao Banco de Dados para armazenar e recuperar configurações de personalização dos usuários. Essa conexão garante que as preferências dos usuários sejam salvas e possam ser acessadas em sessões futuras.
2. **Agendamento de Serviço → Banco de Dados**: O módulo de Agendamento de Serviço utiliza o Banco de Dados para registrar e consultar os agendamentos realizados pelos usuários. Isso permite um controle preciso dos serviços de manutenção e revisões futuras.
3. **Comunidade de Proprietários → Banco de Dados**: A Comunidade de Proprietários se conecta ao Banco de Dados para armazenar informações de interações, como postagens e comentários entre usuários, proporcionando um histórico de atividades.
4. **Autenticador → Banco de Dados**: O Autenticador interage com o Banco de Dados para verificar as credenciais dos usuários durante o login, garantindo que apenas usuários autorizados tenham acesso ao sistema.
---

**Diagrama de Componentes**

![Diagrama de Componentes](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/%7BCB6DD385-18C6-4BBA-B27C-1586D417055D%7D.png)
