## **ATIVIDADE AULA**

**Crie o comando necessário para realizar as seguintes tarefas. Escreva a resposta na wiki de nome comandos:**

**a) Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.**

`cat -n <nome_do_arquivo>`

**b) Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.**

`find *.java -type f -exec wc -l {} + | sort -rn`

**c) Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.**

Caso deseja apenas no diretório indicado: 

`find <caminho_do_diretorio> -maxdepth 1 -name "*Test.java" | wc -l`

Caso deseja procurar no diretório indicado e nos subdiretórios dele: 

`find <caminho_do_diretorio> -name "*Test.java" | wc -l`

**d) Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.**

`grep -r --include=*.java "main" ./`

***

## **ATIVIDADE SUPERVISIONADA**

**(i) qual a função do comando history**

O comando **history** serve para exibir o histórico de comandos executados pelo bash. Evita a necessidade de ficar digitando novamente os comandos que o usuário deseja executar repetidas vezes.

**(ii) qual o utilitário empregado para exibir a documentação de determinado comando?**

Utilizando o comando `man` seguido do nome do comando, exemplo:

`_man history_`

