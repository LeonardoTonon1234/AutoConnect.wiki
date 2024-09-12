# TG2 - Modelagem de Negócio e Prototipação

## Modelo de Domínio

### Diagrama do Modelo de Domínio:
![Diagrama do Modelo de Domínio](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/WhatsApp%20Image%202024-09-11%20at%2017.33.41_d981891a.jpg)

### Descrição de Como a Modelagem Foi Realizada:

#### Padrões de Análise:
As partes relacionadas aos processos técnicos, como "serviço de manutenção", "revisão", "troca de óleo" e "reparos", foram definidas com base em padrões de análise. Esses processos seguem procedimentos padronizados dentro da indústria automotiva, garantindo que os serviços sejam realizados de forma eficiente e consistente.

#### Modificações Personalizadas:
As áreas relacionadas ao "carro personalizado" e à "experiência do comprador" foram modificadas para atender às necessidades específicas deste projeto. A personalização de carros é uma parte central da plataforma AutoConnect, permitindo que os clientes ajustem seus veículos de acordo com suas preferências pessoais. Da mesma forma, a "experiência do comprador" foi adaptada para incluir recursos como compartilhamento de fotos e avaliações, incentivando a interação entre os proprietários de veículos.

#### Base nos Casos de Uso:
Elementos como "agendamento de serviço", "informações pessoais" e "histórico de compras" foram descritos com base nos casos de uso desenvolvidos anteriormente. Esses elementos estão diretamente relacionados à interação dos clientes com o sistema, facilitando o gerenciamento de seus veículos e serviços, bem como a personalização e o acompanhamento de suas experiências dentro da plataforma.

---

## Prototipação

### Funcionalidade do Cabeçalho:
O **cabeçalho**, presente em todas as páginas, contém as seguintes seções clicáveis que redirecionam o usuário para as diferentes funcionalidades do sistema:
- **Página Inicial**
- **Customizar Carro**
- **Comunidade**
- **Agendamento de Serviços**
- **Suporte**

#### Interatividade:
- O cabeçalho está sempre visível no topo da página e permite a fácil navegação entre as seções do AutoConnect.
- A página em que o usuário se encontra é **destacada em uma cor diferente** (como roxo, conforme mostrado nos exemplos), indicando visualmente a localização atual do usuário no sistema.

---

### Página Inicial (Home Page)

#### Descrição:
A **página inicial** serve como o ponto de entrada da plataforma AutoConnect. Nela, os usuários podem navegar pelas principais funcionalidades através do cabeçalho, que permanece fixo em todas as páginas.

![Página Inicial](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/image%20(5).png)

#### Elementos e Funcionalidades:
- **Logo e Cabeçalho**: Na parte superior, a logo da AutoConnect é exibida ao lado de um menu de navegação que permite o usuário acessar diretamente as páginas de **Customizar Carro**, **Comunidade**, **Agendamento de Serviços** e **Suporte**. A página atual é destacada em roxo.
- **Frase de Boas-vindas**: A frase "Bem-vindo ao AutoConnect, a nova experiência automotiva digital" chama a atenção e convida os usuários a explorarem o aplicativo.
- **Descrição Sucinta**: Uma explicação breve abaixo da imagem descreve o objetivo da plataforma: "AutoConnect é a sua plataforma para gerenciar, personalizar e cuidar do seu veículo em um único lugar."

---

### Página de Customização de Carro

#### Descrição:
Na **página de customização de carro**, o usuário pode personalizar diversos aspectos do veículo, como a cor, o tipo de roda e acessórios adicionais. O modelo 3D do carro é atualizado em tempo real para refletir as escolhas feitas pelo usuário.

![Página de Customização](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/image%20(1).png)

#### Elementos e Funcionalidades:
- **Escolha de Cores**: Uma paleta de cores permite que o usuário altere a cor do veículo em tempo real.
- **Modelo 3D do Carro**: No centro da página, o modelo do carro reflete as mudanças feitas pelo usuário.
- **Opções de Roda**: Diversos tipos de rodas são apresentados abaixo do modelo 3D para seleção.
- **Acessórios**: À direita, há uma seção onde o usuário pode escolher acessórios para o veículo (caixas de som, câmeras, etc.).
- **Botão "Confirmar"**: O usuário pode confirmar a personalização clicando neste botão, que irá salvar as escolhas e enviar uma confirmação.
- **Cabeçalho**: O cabeçalho no topo da página indica que o usuário está na seção **Customizar Carro**, destacada em roxo.

---

### Página de Comunidade

#### Descrição:
A **página de comunidade** oferece uma rede social dedicada aos entusiastas de automóveis, onde os usuários podem compartilhar experiências, fotos e interagir com outros membros da comunidade.

![Página de Comunidade](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/image%20(4).png)

#### Elementos e Funcionalidades:
- **Seção de Postagens**: No centro, é possível visualizar publicações de outros usuários, incluindo fotos de carros e modificações.
- **Interação**: Abaixo das postagens, o usuário pode:
  - **Curtir** a postagem através do ícone de coração.
  - **Comentar** na postagem utilizando o ícone de balão.
  - **Compartilhar** a publicação com outros membros da comunidade.
- **Campo de Comentário**: O botão "+ Comentar" permite que o usuário adicione um comentário à postagem, com a opção de incluir imagens ou vídeos.
- **Cabeçalho**: O cabeçalho no topo da página indica que o usuário está na seção **Comunidade**, destacada em roxo.

---

### Página de Agendamento de Serviços

#### Descrição:
Nesta página, o usuário pode agendar serviços de manutenção para seu veículo, como revisão, troca de óleo e reparos. O agendamento é fácil, e o usuário pode escolher a data, hora e oficina de sua preferência.

![Página de Agendamento de Serviços](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/image%20(6).png)

#### Elementos e Funcionalidades:
- **Escolha de Serviços**: À esquerda, o usuário pode selecionar o tipo de serviço desejado.
- **Oficinas Mais Próximas**: À direita, são exibidas as oficinas mais próximas, com um botão que redireciona para o Google Maps ou Waze para mais informações.
- **Calendário de Datas**: O usuário pode selecionar a data desejada para o serviço.
- **Horário de Agendamento**: O usuário escolhe o horário desejado para o serviço.
- **Cancelar Agendamento**: O usuário pode cancelar ou remarcar o agendamento diretamente nesta página, com a condição de que o cancelamento seja feito com até 48 horas de antecedência. Cancelamentos fora deste período acarretam em uma taxa.
- **Cabeçalho**: O cabeçalho no topo da página indica que o usuário está na seção **Agendamento de Serviços**, destacada em roxo.

---

### Página de Suporte

#### Descrição:
A página de **suporte** oferece uma central de ajuda, onde os usuários podem encontrar respostas para perguntas frequentes ou entrar em contato diretamente com o suporte técnico da AutoConnect.

![Página de Suporte](https://github.com/LeonardoTonon1234/AutoConnect/blob/main/Imagem(2).jpg)

#### Elementos e Funcionalidades:
- **Perguntas Frequentes**: À esquerda, o usuário encontra respostas para as dúvidas mais comuns, como:
  - Como agendar um serviço?
  - Posso cancelar ou alterar meu agendamento?
  - Como atualizar meus dados pessoais?
- **Seleção de Tópicos**: No centro, o usuário pode selecionar um tópico (como agendamento de serviços ou problemas técnicos) para acessar mais informações.
- **Formulário de Contato**: À direita, o formulário permite que o usuário entre em contato diretamente com o suporte técnico, informando seu nome, e-mail e a descrição do problema. O suporte técnico responde em até 72 horas úteis.
- **Cabeçalho**: O cabeçalho no topo da página indica que o usuário está na seção **Suporte**, destacada em roxo.

---

### Link Interativo do Protótipo:
[Link para o Protótipo Interativo no Figma](https://www.figma.com/proto/pHYBxHwSkBPUcXwAWuCGTP/Figma-basics?node-id=4368-321039&node-type=frame&t=R4Ee7gzK5eYhPxOL-1&scaling=min-zoom&content-scaling=fixed&page-id=1669%3A162202)

---


