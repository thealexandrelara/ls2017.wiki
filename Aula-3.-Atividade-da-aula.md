Atividade da Aula 3 do dia 23 de agosto de 2017.

**Crie o comando necessário para realizar as seguintes tarefas. Escreva a resposta na wiki de nome comandos:**

**a) Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.**

cat -n <nome_do_arquivo>

**b) Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.**

find *.java -type f -exec wc -l {} + | sort -rn

**c) Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.**

Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.