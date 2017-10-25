# Descrição
Esta página contém a resolução da atividade supervisionada da aula 13.

## Esse projeto cujo link foi fornecido possui quantas linhas de código? 
Existem 65729 linhas de código.

## Quantos “bugs” conhecidos? 
Este projeto não apresenta bugs conhecidos, ou seja, 0 bugs conhecidos.

## Há “code smells”? 
Sim, existem 184 Code Smells.

## Quantos testes fazem parte do projeto? 
São 2322 testes unitários fazendo parte do projeto.

## Há muito código duplicado?
O projeto contém 1,4% de linhas duplicadas, representados por 1433 linhas duplicadas, possuindo 61 blocos duplicados e 45 arquivos envolvidos com duplicação.

## Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade. 
Existe duplicidade no seguinte trecho de código contido nas classes `DisallowedConstructorCheck.java` ( src/main/java/org/sonar/java/checks/DisallowedConstructorCheck.java, linhas 52 a 61) e `DisallowedMethodCheck.java` (src/main/java/org/sonar/java/checks/DisallowedMethodCheck.java, linhas 57 a 67):

    if (allOverloads) {
      invocationMatcher.withAnyParameters();
    } else {
      String[] args = StringUtils.split(argumentTypes, ",");
      if (args.length == 0) {
        invocationMatcher.withoutParameter();
      } else {
        for (String arg : args) {
          invocationMatcher.addParameter(StringUtils.trim(arg));
        }
      }
    }

Ambas classes herdam de uma mesma classe, `AbstractMethodDetection`  src/.../java/org/sonar/java/checks/methods/AbstractMethodDetection.java), está é uma classe abstrata e portanto poderia ser usada para conter esse código duplicado e torná-lo disponível para ambas subclasses através de um método. O método poderia conter a seguinte assinatura:

    protected void checkOverloads(boolean allOverloads, MethodMatcher invocationMatcher, String argumentTypes);

## Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?
A classe `BaseTreeVisitor` é a classe com maior percentual de cobertura (99,5% de cobertura) abaixo de 100% e está localizada em `src/main/java/org/sonar/plugins/java/api/tree/BaseTreeVisitor.java`.