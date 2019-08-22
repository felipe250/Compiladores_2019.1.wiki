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


Variáveis:
Uma variável é reconhecida por iniciar com um símbolo "_" ou alguma letra do alfabeto, seja maiúscula ou minúscula ou um valor numérico inteiro, contudo só é reconhecido como variável se o valor número não for o primeiro carácter. Exemplos de tokens reconhecidos:
valor valor1 v4l0r

Exemplos de tokens não reconhecidos:
1valor 2134

### Vetor:
Análogo à definição de variável, mas após o nome da variável existe uma abertura e fechamento de colchetes "[]", podendo ter um conteúdo númerico ou uma cadeia de carácteres dentro dos colchetes.
Exemplos de tokens reconhecidos:
valor[] valor1[43] v4l0r[TAMANHO]

Exemplos de tokens não reconhecidos:
1valor[] 2134[65]

### Endereço:
Análogo à definição de variável, mas é sempre é iniciado com "&".
Exemplos de tokens reconhecidos:
&valor &valor1 &v4l0r

Exemplos de tokens não reconhecidos:
&1valor &2134

# Analisador Sintático

## Gramática
Para calcular uma determinada operação ou representar a árvore de sintaxe, a criação de uma gramática foi necessária para determinar as ordens de precedência corretamente, ou seja, como a árvore é percorrida de forma ascendente, operações como multiplicação e divisão precisam estar mais abaixo do que a soma e subtração.

Para isso, definimos que uma calc que gera exp EOL e chama a impressão da árvore gerada e libera os nós que foram alocados durante a execução do programa:

    { imprimir_arvore($1); liberar_no($1);}

Um exp gera um termo ou um exp ADD termo que aloca os filhos respectivos a operação de soma:

    { No** filhos = (No**) malloc(sizeof(No*)*3);
      filhos[0] = $1;
      filhos[1] = novo_no("+", NULL, 0);
      filhos[2] = $3;
      $$ = novo_no("exp", filhos, 3);}

Ou um exp SUB termo que é análogo ao anterior, mas respectivo a operação de subtração:

    { No** filhos = (No**) malloc(sizeof(No*)*3);
      filhos[0] = $1;
      filhos[1] = novo_no("-", NULL, 0);
      filhos[2] = $3;
      $$ = novo_no("exp", filhos, 3);}

Após isso, temos um novo "símbolo gerador" que é o termo que gera um fator ou termo MUL fator ou termo DIV fator, que são as operações de multiplicação e divisão, respectivamente a MUL e DIV:

    { No** filhos = (No**) malloc(sizeof(No*)*3);     { No** filhos = (No**) malloc(sizeof(No*)*3);
      filhos[0] = $1;                                   filhos[0] = $1;
      filhos[1] = novo_no("*", NULL, 0);                filhos[1] = novo_no("/", NULL, 0);
      filhos[2] = $3;                                   filhos[2] = $3;
      $$ = novo_no("termo", filhos, 3);}                $$ = novo_no("termo", filhos, 3);}

E finalizando, temos outro "símbolo gerador" fator que gera o terminal NUM como único filho:

    { No** filhos = (No**) malloc(sizeof(No*));
      filhos[0] = novo_no($1,NULL,0); 
      $$ = novo_no("fator", filhos, 1); } 

A partir dessa ordem da gramática, todas as operações de soma e subtração vão tender a ficar na parte mais superior da árvore, dando prioridade para as operações de multiplicação e divisão.

## Implementações da árvore

Começamos com as funções básicas da construção de uma árvore que é a alocação e a liberação dos nós:

    No* allocar_no(int num_filhos) {
        return (No*) malloc(sizeof(No)* num_filhos);
    }

    void liberar_no(No* no) {
        free(no);
    }

Uma função para criar um novo nó que recebe o token ou o valor terminal referente a esse nó, os filhos que esse nó vai ter e a quantidade de filhos:

    No* novo_no(char token[50], No** filhos, int num_filhos) {
        No* no = allocar_no(num_filhos);
        snprintf(no->token, 50, "%s", token);
        no->num_filhos= num_filhos;
        no->filhos = filhos;
        return no;
    }

E a função de imprimir a árvore que constrói toda a árvore com a raiz e chamadas recursivas de seus filhos:

void imprimir_arvore(No* raiz) {
    printf("(%s)", raiz->token);
    int i;
    printf(" -> ");
    for (i = 0; i < raiz->num_filhos; i++){  
        imprimir_arvore(raiz->filhos[i]);
        if(raiz->filhos[i]->filhos == NULL) printf("(null)\n");
    }
}

# Referências

[C Programming Language](https://devdocs.io/c/)

[GNU bison](https://pt.wikipedia.org/wiki/GNU_bison)
