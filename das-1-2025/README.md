# Design e Arquitetura de Software I
### Turma: 144-6BN

### 1. Orientação a Objetos (OO)

A Orientação a Objetos é um paradigma que estrutura sistemas complexos com base em quatro pilares fundamentais:

-   **Encapsulamento**: Concentra dados e comportamentos em uma única unidade (classe), protegendo o estado interno.
-   **Abstração**: Define interfaces que representam conceitos do domínio, ocultando detalhes de implementação.
-   **Herança**: Permite criar hierarquias de classes para reaproveitar e estender funcionalidades.
-   **Polimorfismo**: Viabiliza o tratamento uniforme de objetos de diferentes classes que compartilham uma interface comum.

Esses princípios resultam em sistemas mais modulares, manuteníveis e escaláveis, promovendo a reutilização de componentes.

### 2. Modelagem e UML

A **UML (Unified Modeling Language)** é uma linguagem gráfica padronizada para visualizar, especificar, construir e documentar sistemas orientados a objetos.

**Principais diagramas:**

-   **Diagrama de Classes**: Mostra a estrutura estática do sistema (classes, atributos e relacionamentos).
-   **Diagrama de Casos de Uso**: Descreve as interações entre usuários (atores) e o sistema.
-   **Diagrama de Sequência**: Demonstra a ordem das mensagens trocadas entre objetos durante um cenário específico.

A modelagem cria representações claras que orientam o desenvolvimento e a manutenção do software.

### 3. Arquitetura de Software

A arquitetura define a estrutura fundamental de um sistema, seus componentes, interações e os princípios que guiam seu design.

**Pontos-chave:**

-   Serve como base para decisões técnicas e organizacionais.
-   Uma boa arquitetura equilibra requisitos funcionais e não funcionais (desempenho, segurança, escalabilidade).
-   A documentação clara da arquitetura é essencial para a continuidade e a colaboração no desenvolvimento.

A arquitetura é tanto técnica quanto estratégica, sendo determinante para a qualidade e longevidade de um produto.

### 4. Princípios SOLID

**SOLID** é um acrônimo para cinco princípios de design que orientam a escrita de código limpo, robusto e de fácil manutenção.

-   **S - Single Responsibility Principle (Responsabilidade Única)**: Uma classe deve ter apenas um motivo para mudar.
-   **O - Open/Closed Principle (Aberto/Fechado)**: Módulos devem ser abertos para extensão, mas fechados para modificação.
-   **L - Liskov Substitution Principle (Substituição de Liskov)**: Subclasses devem ser substituíveis por suas superclasses.
-   **I - Interface Segregation Principle (Segregação de Interfaces)**: Interfaces devem ser específicas para o cliente, evitando métodos desnecessários.
-   **D - Dependency Inversion Principle (Inversão de Dependência)**: Módulos de alto nível não devem depender de módulos de baixo nível; ambos devem depender de abstrações.

### 5. Padrões de Projeto (Design Patterns)

*Design Patterns* são soluções reutilizáveis e testadas para problemas recorrentes no desenvolvimento de software. Eles contribuem para um código mais claro, flexível e de fácil manutenção.

**Categorias principais:**

-   **Criacionais**: Gerenciam a criação de objetos (ex.: `Singleton`, `Factory Method`).
-   **Estruturais**: Lidam com a composição de classes e objetos (ex.: `Adapter`, `Composite`).
-   **Comportamentais**: Definem a comunicação e a interação entre objetos (ex.: `Observer`, `Strategy`).

### 6. Arquitetura em Camadas

O modelo em camadas organiza o sistema em níveis de responsabilidade distintos, melhorando a manutenibilidade e permitindo que os módulos evoluam de forma independente.

**Estrutura comum:**

-   **Apresentação (UI/View)**: Interface com o usuário.
-   **Negócio (Domain/Service)**: Lógica e regras de negócio.
-   **Persistência (Data/Repository)**: Acesso e manipulação de dados.

### 7. Testes e Qualidade de Software

A verificação e validação contínuas são fundamentais no ciclo de desenvolvimento para garantir a qualidade do software.

**Principais tipos de testes:**

-   **Testes Unitários**: Validam o comportamento isolado de pequenas unidades de código (classes e métodos).
-   **Testes de Integração**: Garantem que diferentes módulos funcionem corretamente em conjunto.
-   **Testes de Sistema e Aceitação**: Avaliam o sistema completo sob a perspectiva do usuário final.

A automatização de testes, utilizando frameworks como JUnit, é uma prática essencial para assegurar a confiabilidade do sistema.

### 8. Refatoração e Manutenibilidade

A refatoração consiste em aprimorar a estrutura interna do código sem alterar seu comportamento externo. É um processo essencial para a sustentabilidade de sistemas a longo prazo.

**Práticas recomendadas:**

-   Eliminar duplicações de código (DRY - Don't Repeat Yourself).
-   Utilizar nomes significativos para métodos e variáveis.
-   Reduzir o acoplamento entre componentes e aumentar a coesão interna.
-   Introduzir padrões de projeto quando apropriado para simplificar a complexidade.

### 9. Arquitetura Hexagonal (Ports & Adapters)

A **Arquitetura Hexagonal**, ou *Ports & Adapters*, busca isolar o núcleo da aplicação (domínio) de dependências externas como bancos de dados, frameworks e interfaces de usuário.

**Conceitos-chave:**

-   **Domínio (Core)**: Contém a lógica e as regras de negócio puras.
-   **Portas (Ports)**: Interfaces que definem os contratos de comunicação entre o domínio e o mundo externo.
-   **Adaptadores (Adapters)**: Implementações concretas das portas que conectam o domínio a tecnologias específicas.

Essa abordagem promove alta testabilidade, flexibilidade e independência tecnológica.

---

## Materiais de Apoio

-   [Engenharia de Software Moderna](https://engsoftmoderna.info/cap7.html)
-   [Biblioteca da Univille](https://integrada.minhabiblioteca.com.br)
-   [Repositório do professor Walter Coan](https://github.com/waltercoan/das-1-2025-2-b)
-   [Refactoring.Guru (Design Patterns)](https://refactoring.guru/pt-br/design-patterns)
-   [Markdown Live Preview](https://markdownlivepreview.com/) - Ferramenta online para verificar a formatação de arquivos `.md`.