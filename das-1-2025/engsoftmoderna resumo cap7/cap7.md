# Capítulo 7 - Arquitetura

## Capítulo 7.1 – Introdução

A arquitetura de software é definida por duas perspectivas que se complementam. A primeira foca nos componentes de grande escala (como pacotes, módulos ou serviços) que são vitais para os objetivos do sistema. Esses componentes agrupam classes com funcionalidades relacionadas e, para serem considerados parte da arquitetura, precisam ser essenciais ao propósito da aplicação. A segunda perspectiva aborda as **decisões arquiteturais**: escolhas de design fundamentais — como a linguagem de programação, o banco de dados ou os padrões de comunicação — cuja alteração futura implica alto custo e complexidade. Desse modo, a arquitetura transcende o simples desenho de módulos, representando o conjunto de decisões críticas que definem a trajetória de evolução do sistema.

Adiante, o capítulo introduz os padrões arquiteturais que serão explorados: Camadas, MVC, Microsserviços, Mensagens, Publish/Subscribe, Pipes & Filtros e o anti-padrão conhecido como Big Ball of Mud.

### Capítulo 7.1.1 – Debate Tanenbaum vs. Torvalds

O debate histórico de 1992 entre Andrew Tanenbaum e Linus Torvalds contrapôs duas visões de kernel: Tanenbaum defendia os **microkernels** (núcleo mínimo com serviços isolados), enquanto Torvalds implementou o Linux com um **kernel monolítico**. Tanenbaum ressaltava que microkernels ofereciam maior facilidade de manutenção e segurança. Em contrapartida, Torvalds defendia a performance e a maturidade de sua abordagem monolítica. Ken Thompson complementou, afirmando que monolitos são mais simples de iniciar, mas correm o risco de se tornarem desorganizados com o tempo. Anos depois, em 2009, o próprio Linus admitiu o crescimento excessivo do kernel Linux. Este confronto exemplifica como uma decisão de arquitetura, mesmo que acertada em seu momento inicial, pode apresentar desvantagens significativas com o passar do tempo.

---

## Capítulo 7.2 – Arquitetura em Camadas
Neste padrão, o sistema é estruturado em uma hierarquia de camadas, onde cada uma delas depende exclusivamente da camada que está logo abaixo. Essa organização impõe uma disciplina rigorosa sobre as dependências, simplifica a manutenção e possibilita a substituição de implementações de uma camada sem impactar as outras. O modelo de protocolos de rede é um exemplo clássico: a camada de aplicação (HTTP) depende da de transporte (TCP), que depende da de rede (IP), e assim por diante.

### Capítulo 7.2.1 – Arquitetura em Três Camadas
Amplamente utilizada em sistemas corporativos, esta arquitetura é segmentada em:
- **Apresentação (UI)**: Responsável por coletar dados do usuário e exibir informações (Web ou desktop).
- **Lógica de Negócio**: Onde as regras de domínio são aplicadas (ex: validações, cálculos, envio de notificações).
- **Banco de Dados**: Gerencia a persistência e o armazenamento das informações.

Normalmente, essa arquitetura é distribuída, com a UI no cliente, a lógica em um servidor de aplicação e o banco de dados em um servidor próprio. Nas arquiteturas de duas camadas, a UI e a lógica ficam juntas no cliente, separadas apenas do banco de dados.

---

## Capítulo 7.3 – MVC (Model-View-Controller)

Criado no final dos anos 70 para a linguagem Smalltalk-80, o padrão MVC promove a separação de responsabilidades em três componentes:
- **Model (Modelo)**: Contém os dados e a lógica de negócio, sendo totalmente independente da interface.
- **View (Visão)**: Composta pelos elementos de apresentação, como janelas, botões e menus.
- **Controller (Controlador)**: Processa as entradas do usuário e atua como intermediário entre a Visão e o Modelo.

Essa segregação facilita a especialização de equipes (front-end vs. domínio), simplifica os testes de componentes não visuais e habilita a criação de múltiplas representações (visões) para um mesmo conjunto de dados (modelo).

> **MVC vs. Três Camadas**
> Enquanto o MVC é um padrão focado na organização da camada de apresentação, a arquitetura de três camadas trata da distribuição física e lógica entre cliente, servidor de aplicação e banco de dados. Em aplicações web, frameworks modernos (Rails, Django, Spring) adaptam o MVC, onde a Visão são as páginas HTML, o Controller gerencia as rotas e o Model representa as entidades de dados, o que pode causar confusão com o conceito original.

### Capítulo 7.3.1 – Single-Page Applications (SPAs)
SPAs são aplicações que carregam todo o seu código (HTML, CSS, JS) em um único momento, atualizando a interface dinamicamente através de *data binding*. O Gmail é um exemplo clássico. Frameworks como Vue.js e React sincronizam automaticamente as alterações entre o modelo de dados e a visão, eliminando a necessidade de recarregar a página e proporcionando uma experiência de uso similar à de aplicações desktop.

---

## Capítulo 7.4 – Microsserviços
A arquitetura monolítica agrupa todos os módulos em um único processo de execução, o que gera dificuldades no deploy e aumenta o risco de falhas em cascata. A abordagem de **microsserviços** decompõe o monolito em processos autônomos e independentes, onde cada serviço é responsável por um pequeno conjunto de funcionalidades.

**Vantagens:**
- **Autonomia de deploy**: Cada serviço pode ser atualizado e implantado de forma independente por equipes ágeis.
- **Escalabilidade seletiva**: Apenas os serviços com alta demanda precisam ser replicados.
- **Liberdade tecnológica**: Permite que cada serviço utilize a linguagem, o framework e o banco de dados mais adequados.
- **Resiliência**: A falha em um serviço não compromete o funcionamento de todo o sistema.

### Capítulo 7.4.1 – Gerenciamento de Dados
Na abordagem pura, cada microsserviço gerencia seu próprio banco de dados. Isso evita gargalos centralizados e burocracia, garantindo a autonomia das equipes. O compartilhamento de um banco de dados único entre serviços é um anti-padrão que prejudica a agilidade.

### Capítulo 7.4.2 – Quando Evitar Microsserviços
A adoção de microsserviços traz a complexidade inerente aos sistemas distribuídos, como a latência de rede, a comunicação via HTTP/REST, a dificuldade em realizar testes e monitoramento, e a necessidade de protocolos complexos para garantir transações atômicas (como o *two-phase commit*) quando múltiplos bancos de dados são afetados.

---

## Capítulo 7.5 – Arquitetura Orientada a Mensagens

Neste modelo, a comunicação é intermediada por um ***broker*** de mensagens, que gerencia filas (FIFO). Sistemas produtores enviam mensagens para a fila, e sistemas consumidores as processam de forma **assíncrona**. O resultado é um desacoplamento temporal (sistemas não precisam estar ativos simultaneamente) e espacial (produtores e consumidores não se conhecem). Soluções de mercado como RabbitMQ, Kafka e AWS SQS são usadas para garantir performance, persistência e escalabilidade.

### Capítulo 7.5.1 – Exemplo em Telecomunicações
Um sistema de vendas pode produzir mensagens em uma fila sempre que um novo serviço é contratado. Do outro lado, um sistema de engenharia consome essas mensagens para provisionar o serviço. Em vez de processamentos em lote (batch), as filas permitem uma integração resiliente e em tempo quase real.

---

## Capítulo 7.6 – Publish/Subscribe
Esta é uma arquitetura direcionada a eventos, na qual sistemas **publicadores** geram eventos que são distribuídos para múltiplos sistemas **assinantes**, em um modelo de comunicação um-para-muitos (1→N). Os assinantes registram interesse em tópicos específicos e são notificados de forma assíncrona. Diferente das filas, que geralmente implicam uma comunicação ponto a ponto (1→1), o padrão *publish/subscribe* dissemina o mesmo evento para diversos consumidores, operando como uma versão distribuída do padrão de projeto Observador.

### Capítulo 7.6.1 – Exemplo em Companhia Aérea
Quando uma passagem é vendida, um evento é publicado. Imediatamente, os sistemas de milhagem, marketing e contabilidade, que são assinantes do tópico, recebem a notificação e processam a informação, mantendo um desacoplamento total entre as partes.

---

## Capítulo 7.7 – Outros Padrões Arquiteturais

- **Pipes & Filtros:** Componentes (filtros) realizam transformações sequenciais nos dados, que fluem através de canais (pipes). É comum em sistemas que permitem processamento paralelo, como os comandos Unix.
- **Cliente/Servidor:** Clientes requisitam serviços (impressão, arquivos, dados) de servidores centralizados através de uma rede.
- **Peer-to-Peer:** Cada nó da rede funciona tanto como cliente quanto como servidor, compartilhando e consumindo recursos diretamente com outros nós (ex: BitTorrent).

---

## Capítulo 7.8 – Anti-padrão Big Ball of Mud
A ausência de uma estrutura arquitetural clara leva a um sistema com dependências caóticas entre seus módulos, conhecido como "código espaguete". Nesses casos, o custo de manutenção tende a aumentar exponencialmente. Estudos de caso em grandes sistemas (como os bancários) revelam consequências como a demora na integração de novos desenvolvedores (de 3 para 7 meses), a fácil disseminação de defeitos e uma queda acentuada na produtividade da equipe, mesmo com a adoção de boas práticas de desenvolvimento.