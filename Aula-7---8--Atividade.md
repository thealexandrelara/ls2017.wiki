# Descrição
Atividade referente à aula 7 e a aula 8 baseando-se no radar criado pela empresa Thoughtworks e definido no link:  https://www.thoughtworks.com/radar.

# Lista de tecnologias desconhecidas/não entendidas

### 10. Client-directed query
Esta técnica permite um maior controle sobre o conteúdo e a granularidade dos dados retornados aos clientes. Basicamente, é permitida uma maior interação do cliente com o servidor, onde o cliente terá uma possibilidade maior de solicitar recursos do servidor de acordo com suas necessidades.

Link: https://www.thoughtworks.com/radar/techniques/client-directed-query

### 12. Conversationally aware APIs
No caso de termos um front-end sendo uma plataforma de chat ou de voz, está técnicas é de grande utilidade, pois permitirá que a aplicação mantenha um contexto gerenciando os diferentes estados da comunicação ao mesmo tempo que permite com que serviços do front-end sejam utilizados para interagir e gerenciar esses dados/estados.

### 19. Anemic REST
Este é um antipadrão é responsável por serviços de baixa qualidade. Em um Anemic REST o desenvolvimento dos serviços somente expõem modelos de dados hierárquicos e estáticos através de URLs, não há um trabalho de arquitetura RESTful, eventos de negócio e conceitos abstratos que também são modelados como recursos.

Link: https://www.thoughtworks.com/radar/techniques/anemic-rest

### 26. Apache Mesos
O Apache Mesos atua criando um pool de recursos de CPU, memória, armazenamento, etc onde todo o sistema irá fazer uso disso de forma abstraída. Ou seja, o sistema deverá se preocupar somente com o fornecimento, gerenciamento, consumo dos serviços, ao invés de se preocupar com a alocação de recursos para cada um dos serviços fornecidos/utilizados. As aplicações irão compartilhar o mesmo cluster de uma forma eficiente e mais controlada por parte das aplicações.

Link: http://mesos.apache.org/

### 30. OpenTracing
Trata-se de uma plataforma para rastreamento distribuído. Esta plataforma permite rastrear diferentes requisições em múltiplos serviços. É muito útil no caso de organizações, para monitorar suas complexas arquiteturas baseadas em microsserviços.

Link: http://opentracing.io/

### 40. Hyperledger
É uma plataforma que se baseia em tecnologias blockchain ou de cadeia de blocos, onde as transações são registradas e passam geralmente um conjunto de algoritmos a fim de validá-las, é uma forma utilizada por exemplo, pelo Bitcoin a fim de validar as transações com a moeda virtual.

Link: https://www.hyperledger.org/

### 57. Airflow
Esta é uma plataforma para criar, programar e monitorar fluxos de trabalho conforme gráficos acíclicos das tarefas. O fluxo é definido onde possui uma série de tarefas e também podendo conter as dependências para realização de cada uma delas. Fornece uma interface de usuário bem detalhada, permitindo a exibição das pipelines em execução, o progresso e a solução de problemas.

Link: https://airflow.incubator.apache.org/

### 73. Spacemacs
Spacemacs é um editor de texto cuja plataforma é mapeado por caracteres. O funcionamento dele gira muito em torno da tecla espaço (de onde vem o nome), ao apertar esta tecla, uma menu com uma série de atalhos aparece, permitindo a utilização de diversos recursos.

Link: http://spacemacs.org/

### 75. Spinnaker
Plataforma que permite entrega contínua de microserviços em diversos fornecedores como AWS EC2, Kubernetes, Google Compute Engine, Google Container Engine, Google App Engine, Microsoft Azure e Openstack. Permite o lançamento automático do que é entregue e mesmo a integração com o Jenkins.

Link: https://www.spinnaker.io/ 

### 76. Testinfra
Com o Testinfra, você pode escrever testes de unidade em Python para testar o estado real de seus servidores configurados por ferramentas de gerenciamento como Salt, Ansible, Puppet, Chef, entre outras.

Link: https://github.com/philpep/testinfra

### 82. Avro
É um framework para serialização de dados armazenando o esquema em conjunto com mensagens, o que encoraja a evolução do esquema dos dados. Os produtores de dados tem a possibilidade de editar nomes dos campos, adicionar e remover campos e o Avro garantirá que os clientes ainda assim irão consumir estas mensagens.

Link: https://avro.apache.org/

### 83. Elixir
É uma linguagem de programação funcional e dinâmica projetada para construir aplicações escaláveis e manuteníveis. Ela faz uso da máquina virtual Erlang. É uma linguagem utilizada para construção de sistemas de baixa-latência, distribuídas e tolerantes à falha, mas também é bem sucedida na área web e de software embarcado. 

Link: https://elixir-lang.org/

### 85. Hangfire
É um framework que facilita a possibilidade de executar tarefas no background de aplicações construídas sob a plataforma .NET. Atua permitindo a execução de tarefas periodicamente ou quando certas condições forem atingidas.

Link: https://www.hangfire.io/

### 95. JuMP
É uma linguagem específica de domínio para operações matemáticas, facilitando o trabalho de pessoas que não possuem um conhecimento tão avançado em matemática a resolver problemas complexos e também permite que pessoas com alto conhecimento de matemática, execute, otimize e crie algoritmos e técnicas avançadas para atingir seus objetivos. 

Link: https://github.com/JuliaOpt/JuMP.jl