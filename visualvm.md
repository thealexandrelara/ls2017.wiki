# Descrição
Nesta página está contida a atividade referente à aula 12 do dia 18 de outubro de 2017.

# Relatório Sobre a Ferramenta VisualVM
O VisualVM é uma ferramenta de profiling que permite a análise dinâmica para profilling da máquina virtual Java. Entre as suas características temos:

## Visualização de Processos 
O VisualVM detecta automaticamente os processos em execução sobre a JavaVM sejam eles em execução localmente ou remotamente e lista eles.É também possível indicar as aplicações de forma manual por uma conexão JMX.

## Visualização da Configuração e Ambiente do Processo
Todos os processos listados irão ter como visão geral informações básicas de tempo de execução, tais como: PID, classe principal, os argumentos passados pro processo, a versão da JVM, a localização da JDK, as flags e argumentos na JVM e propriedades do sistema.

## Monitoramento de Performance e Memória dos Processos
É possível monitorar o uso de CPU, atividade GC, o heap, etc. Além disso é possível visualizar o número de classes carregadas e de threads em execução.

## Visualização das Threads do Processo
Todas as threads em execução no processo Java podem ser visualizadas em uma linha do tempo que mostra o estado delas, tais como: Em Execução, Dormindo, Aguardando, Estacionada e Monitorando.

## Profiling de Uso de Memória e de Performance
É fornecido recursos básicos de profilling para análise de uso de memória e performance da aplicação. Estão disponíveis tanto profile de amostragem quanto de instrumentação.

## Thread dumps
Recebe e mostra thread dumps para um entendimento instantâneo do que está ocorrendo com o processo. Thread dumps simultâneos ajudam a descobrir deadlocks distribuídos.

## Head dumps
O VisualVM cria e visualiza snapshots de memória .hprof criado sob demanda ou um OutOfMemoryError para ajudar a descobrir uso ineficiente do heap e debuggar vazamentos de memória.

## Core dumps
É possível ler informações básicas sobre processos Java que crasharam e do seu ambiente de um core dump assim como extrar e abrir thread e heap dumps.

## Analizar Aplicações Offline
É possível salvar as configurações da aplicação e o ambiente de tempo de execução juntos com todos os thread dumps, head dumps e snapshots do profile em um único snapshot da aplicação que pode posteriormente ser processado offline.

# Imagens da Utilização do VisualVM

![](https://github.com/thealexandrelara/ls2017/blob/master/images/visual-vm-1.png)

![](https://github.com/thealexandrelara/ls2017/blob/master/images/visual-vm-2.png)

![](https://github.com/thealexandrelara/ls2017/blob/master/images/visual-vm-3.png)

![](https://github.com/thealexandrelara/ls2017/blob/master/images/visual-vm-4.png)

![](https://github.com/thealexandrelara/ls2017/blob/master/images/visual-vm-5.png)

![](https://github.com/thealexandrelara/ls2017/blob/master/images/visual-vm-6.png)

![](https://github.com/thealexandrelara/ls2017/blob/master/images/visual-vm-7.png)
