# 02 Programa o em C

BIBLIOTECA DE FORMAÇÃO EM TECNOLOGIA • CURSO


TRILHA COMPLETA DE FORMAÇÃO


Programação em C
Fundamentos, funções, ponteiros, memória e programação estruturada

Caderno modular de aprendizagem • Português do Brasil
Nível: Iniciante a intermediário | Carga estimada: 25 a 35 horas
Tipo: Curso | Módulo: 02


OBJETIVO

Aprender C como base para compreender como programas trabalham com memória, dados e recursos do
sistema.


 Este material é educacional. Nenhum curso, certificado ou conjunto de linguagens garante emprego. Use
 documentação atualizada e construa projetos próprios.


Como usar este material
Leia a explicação, reescreva os exemplos sem copiar, execute em ambiente de estudo e resolva as atividades.
Registre erros e investigue suas causas. Consulte a documentação da versão que estiver utilizando.

Pré-requisitos: Lógica de programação básica; computador com compilador C ou ambiente online de confiança.


Objetivos de aprendizagem
• Compilar e executar programas C.
• Usar tipos, operadores, condicionais, laços e funções.
• Manipular arrays, strings, structs e ponteiros com cuidado.
• Ler e gravar arquivos e interpretar erros.

Roteiro de aulas
• Aula 1: 1. Compilação e primeiro programa
• Aula 2: 2. Tipos, controle e funções
• Aula 3: 3. Arrays, strings e estruturas
• Aula 4: 4. Ponteiros e memória
• Aula 5: 5. Arquivos, depuração e organização


Material educacional independente | Página 1


---

BIBLIOTECA DE FORMAÇÃO EM TECNOLOGIA • CURSO
Aulas e capítulos
Aula 1 — 1. Compilação e primeiro programa
C é uma linguagem compilada. Em termos simples, o código-fonte é traduzido por um compilador para um
programa executável. O processo completo envolve pré-processamento, compilação, montagem e ligação,
embora ferramentas escondam parte dessas etapas.

Organize o código em arquivos .c e cabeçalhos .h. Inclua apenas cabeçalhos necessários, declare funções e
compile com avisos ativados para detectar problemas cedo.

Exemplo didático
 #include <stdio.h>

 int main(void) {
    printf("Ola, mundo!\n");
    return 0;
 }


Atividade prática

• Compile um programa que imprime nome do projeto e versão.

Aula 2 — 2. Tipos, controle e funções
C oferece tipos inteiros, tipos de ponto flutuante, caracteres, arrays, enums e estruturas. O tamanho exato de
alguns tipos depende da implementação; use tipos de <stdint.h> quando precisar de largura específica.

Funções recebem parâmetros e retornam um valor. Protótipos permitem que o compilador conheça a assinatura
antes da implementação. Prefira funções pequenas e nomes que expressem intenção.

Exemplo didático
 #include <stdio.h>

 int somar(int a, int b) {
    return a + b;
 }

 int main(void) {
    printf("%d\n", somar(4, 7));
    return 0;
 }


Atividade prática

• Implemente funções para calcular média, maior valor e validar uma nota.


Material educacional independente | Página 2


---

BIBLIOTECA DE FORMAÇÃO EM TECNOLOGIA • CURSO
Aula 3 — 3. Arrays, strings e estruturas
Um array armazena elementos do mesmo tipo em posições contíguas. C não verifica automaticamente se um
índice está dentro dos limites, portanto o programa deve controlar o tamanho.

Strings em C são sequências de char terminadas pelo caractere nulo \0. Reserve espaço suficiente, valide
comprimentos e use funções seguras com limites. Uma struct agrupa campos relacionados.

Exemplo didático
 #include <stdio.h>

 struct Produto {
    int codigo;
    double preco;
 };

 int main(void) {
    struct Produto p = {101, 19.90};
    printf("%d %.2f\n", p.codigo, p.preco);
    return 0;
 }


Atividade prática

• Crie uma struct Livro com título, ano e número de páginas; armazene três livros.

Aula 4 — 4. Ponteiros e memória
Um ponteiro guarda o endereço de um objeto. O operador & obtém endereço e * acessa o objeto apontado.
Ponteiros permitem trabalhar com arrays, parâmetros modificáveis e memória dinâmica.

A memória dinâmica é gerenciada com malloc/calloc/realloc e liberada com free. Cada alocação precisa de uma
estratégia de propriedade: quem usa, quem libera e em que momento. Não use ponteiros não inicializados, não
acesse memória após free e verifique falhas de alocação.

Exemplo didático
 #include <stdio.h>

 int main(void) {
    int valor = 42;
    int *ponteiro = &valor;
    printf("%d\n", *ponteiro);
    return 0;
 }


Atividade prática

• Desenhe um esquema mostrando variável, endereço e ponteiro. Explique quando uma alocação deve ser liberada.


Material educacional independente | Página 3


---

BIBLIOTECA DE FORMAÇÃO EM TECNOLOGIA • CURSO
Aula 5 — 5. Arquivos, depuração e organização
A biblioteca padrão oferece fopen, fgets, fprintf e fclose para operações com arquivos. Verifique sempre se o
arquivo foi aberto e trate erros de leitura e escrita.

Use compilação com avisos, depurador e ferramentas de análise quando disponíveis. Separe interfaces de
implementações e mantenha um conjunto pequeno de testes para comportamentos importantes.

Exemplo didático
 FILE *arquivo = fopen("dados.txt", "r");
 if (arquivo == NULL) {
    perror("Nao foi possivel abrir");
    return 1;
 }
 fclose(arquivo);


Atividade prática

• Faça um programa que leia linhas de um arquivo de texto e conte quantas existem.


Projeto final
 Desenvolva um catálogo de livros em C com inclusão, listagem, busca por código e persistência em arquivo.
 Valide limites, trate erros e documente como compilar.


Desafios de revisão
1. Por que arrays precisam de limites?
2. Qual a diferença entre endereço e valor apontado?
3. Quem libera cada bloco alocado?
4. O que o programa faz se fopen falhar?


Glossário essencial
• Compilador: programa que traduz código-fonte.
• Ponteiro: variável que armazena um endereço.
• Heap: região usada para alocação dinâmica.
• Struct: tipo composto que agrupa campos.


Referências e documentação
Consulte versões estáveis, avisos de compatibilidade e políticas atuais nos canais oficiais. Alguns recursos e
condições podem mudar.
• C reference — https://en.cppreference.com/w/c
• GCC documentation — https://gcc.gnu.org/onlinedocs/
• Learn C — https://www.learn-c.org/


Material educacional independente | Página 4


---

BIBLIOTECA DE FORMAÇÃO EM TECNOLOGIA • CURSO
Checklist de conclusão
• □ Consigo explicar os conceitos com minhas palavras.
• □ Executei e alterei os exemplos.
• □ Resolvi atividades e testei casos comuns e limites.
• □ Concluí ou adaptei o projeto final.
• □ Documentei dúvidas, limitações e próximos passos.


Material educacional independente | Página 5


---
