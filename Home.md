# Projeto Final Compiladores - CET-058

Projeto realizado por Felipe Oliveira Cardoso e Marcos Rogério Pinheiro Sousa para disciplina de compiladores CET-058 do curso de ciências da computação ministrado pelo professor Mathias Brito.

# Introdução

Um compilador é um programa de sistema que traduz um programa descrito em uma linguagem de alto nível para um programa equivalente em código de máquina para um processador. Em geral, um compilador não produz diretamente o código de máquina mas sim um programa em linguagem simbólica (assembly) semanticamente equivalente ao programa em linguagem de alto nível. O programa em linguagem simbólica é então traduzido para o programa em linguagem de máquina através de montadores.

# Metodologia

Na primeira etapa do projeto, foi utilizado o Flex para gerar um analisador léxico, o mesmo tem a função de análise léxica que é identificar sequências de caracteres que constituem unidades léxicas ("tokens”). O analisador léxico lê uma sequência de caracteres que constitui um programa fonte e coleta, dessa sequência, os tokens que constituem esse programa, que podem ser manipulados mais facilmente por um parser (leitor de saída). 

A segunda parte do projeto se constituiu do uso do Bison, como paser para a geração da árvore sintática de uma sentença. É importante frisar que o Bison gera um analisador sintático que constrói a arvore de sentença de maneira bottom-up(de baixa pra cima) 

A análise sintática feita pelo Bison, constitui-se de uma análise sintática para gramáticas livres de contexto. Ele lê a entrada de texto (gerada pelo analisador léxico) da esquerda para a direita e produz uma derivação, a análise sintática (parsing) é um processo que verifica se uma determinada entrada (sentença) corresponde ao de uma gramática, levando em consideração que as especificações dessas gramáticas já foram descritas na parte do projeto. 

 

## Ferramentas Utilizadas: 

Flex (fast lexical analyzer generator) é uma alternativa de software livre e de código aberto à lex. É um programa de computador que gera analisadores léxicos (também conhecidos como "scanners" ou "lexers"). É frequentemente usado como a implementação de lex juntamente com o gerador de analisador Berkeley Yacc em sistemas operacionais derivados de BSD ou junto com o GNU Bison em portas *BSD e em distribuições Linux. 

 

Bison é um gerador de analisador que faz parte do Projeto GNU. Bison lê uma especificação de uma linguagem livre de contexto, avisa sobre quaisquer ambiguidades de análise e gera um analisador (em C , C ++ ou Java ) que lê sequências de tokens e decide se a sequência está de acordo com a sintaxe especificada pela gramática. Os analisadores gerados são portáveis: eles não requerem nenhum compilador específico. Bison por padrão gera analisadores LALR (1), mas também pode gerar analisadores LR , IELR (1) e GLR canônicos.

# Scanner (Analisador Léxico)

Este módulo realiza o processo de fazer uma varredura caractere por caractere do programa fonte submetido pelo usuário, traduzido em símbolos léxicos chamados tokens. Neste módulo são reconhecidos todas as palavras reservadas, constantes, identificadores e qualquer outra palavra que pertença à linguagem adotada e ignorando brancos e tabs.

## Linguagem Escolhida

Escolhemos a linguagem C, o motivo foi a familiaridade que nos é dada desde o inicio do curso e por isso, a sintaxe geral e o conhecimento sobre os possíveis erros que a linguagem pode gerar são mais naturais. É uma linguagem de alto nível, fortemente tipada e com suporte a programação estruturada.

## Definições da Linguagem

### Tipos de Dados:

* char	             - caractere
* shor int           - inteiro curto
* int	             - inteiro
* unsigned int       - inteiro sem sinal
* long int	     - inteiro longo
* unsigned long int  - inteiro longo sem sinal
* float	             - flutuante
* double	     - flutuante duplos
* long double	     - flutuante duplo longo

### Identificador alfanumérico: a - z, A - Z, 0 - 9

     expresso em: indentificador [_a-zA-Z][_a-zA-Z0-9]*


### Números Inteiros 0 - 9

    expresso em: number_int [0-9]+ 


### Números de Ponto Flutuante 0 - 9 '.' 0 - 9

    expresso em: number_float [0-9]+"."[0-9]+


### Palavras reservadas:
    expresso em:    word_decision  'if'|'else'|'switch'|'case'|'default'
                    word_type      'int'|'float'|'char'|'double'|'long'
                    word_loop      'for'|'while'|'do'
                    word_defines   'auto'|'signed'|'const'|'extern'|'register'|'unsigned'
                    word_structs   'struct'|'typedef'
                    word_other     'volatile'|'union'|'sizeof'|'malloc'|'enum'|'continue'|'return'|'void'|'break'|'&'


### Operadores Matemáticos e Relacionais e outros:
    expresso em:    arithmetic_operators :   "-"|"+"|"*"|"/"|"%"
                    relational_operators :   '=='|'!='|'>'|'<'|'>='|'<='
                    logical_operators    :   '&&'|"||"|'!'
                    bitwise_operators    :   '&'|'|'|'^'|'~'|'>>'|'<<'
                    assignment_operators :   "="|"+="|"-="|"*="|"/="|"%="|"<<="|">>="|"&="|"^="|"|="

### Colchetes e Chaves:
    expresso em: chave_col "["|"]"|"{"|"}"|"("|")"|"#"

# Analisador Sintático

# Referências

[C Programming Language](https://devdocs.io/c/)

[GNU bison](https://pt.wikipedia.org/wiki/GNU_bison)
