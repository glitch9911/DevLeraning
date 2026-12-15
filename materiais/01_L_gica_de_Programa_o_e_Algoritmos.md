# 01 L gica de Programa o e Algoritmos

BIBLIOTECA DE FORMAÇÃO EM TECNOLOGIA • CURSO


TRILHA COMPLETA DE FORMAÇÃO


Lógica de Programação e Algoritmos
Pensamento computacional, pseudocódigo, fluxogramas e resolução de problemas

Caderno modular de aprendizagem • Português do Brasil
Nível: Iniciante | Carga estimada: 18 a 25 horas
Tipo: Curso | Módulo: 01


OBJETIVO

Aprender a pensar como programador antes de depender de uma linguagem específica.


 Este material é educacional. Nenhum curso, certificado ou conjunto de linguagens garante emprego. Use
 documentação atualizada e construa projetos próprios.


Como usar este material
Leia a explicação, reescreva os exemplos sem copiar, execute em ambiente de estudo e resolva as atividades.
Registre erros e investigue suas causas. Consulte a documentação da versão que estiver utilizando.

Pré-requisitos: Aritmética básica e vontade de praticar.


Objetivos de aprendizagem
• Representar soluções com sequência, decisão e repetição.
• Usar variáveis, tipos, operadores e funções.
• Trabalhar com vetores, matrizes e registros.
• Analisar casos de teste e decompor problemas.

Roteiro de aulas
• Aula 1: 1. Problemas, entradas, processamento e saídas
• Aula 2: 2. Variáveis, tipos e expressões
• Aula 3: 3. Decisões e repetição
• Aula 4: 4. Funções e decomposição
• Aula 5: 5. Estruturas de dados e testes


Material educacional independente | Página 1


---

BIBLIOTECA DE FORMAÇÃO EM TECNOLOGIA • CURSO
Aulas e capítulos
Aula 1 — 1. Problemas, entradas, processamento e saídas
Todo programa transforma entradas em saídas por meio de processamento. Antes de programar, esclareça o
problema, identifique os dados recebidos, as regras, as restrições e o resultado esperado.

Um algoritmo deve ser preciso, finito e ter passos compreensíveis. Descreva primeiro a solução em linguagem
natural; depois use pseudocódigo para retirar ambiguidades.

Exemplo didático
 INÍCIO
  leia largura
  leia altura
  area <- largura * altura
  escreva area
 FIM


Atividade prática

• Descreva o algoritmo para calcular o preço final de um produto com desconto.

Aula 2 — 2. Variáveis, tipos e expressões
Variáveis guardam valores identificados por nomes. Tipos comuns são inteiro, real, texto, caractere e lógico.
Escolher o tipo correto evita conversões inesperadas e ajuda a documentar a intenção.

Operadores aritméticos calculam valores; operadores relacionais comparam; operadores lógicos combinam
condições. Precedência e parênteses devem ser usados conscientemente.

Exemplo didático
 preco <- 80.00
 desconto <- 0.10
 final <- preco * (1 - desconto)
 escreva final


Atividade prática

• Calcule a média de três notas e indique se o resultado atinge uma meta definida.

Aula 3 — 3. Decisões e repetição
Uma decisão escolhe caminhos com base em uma condição. Uma repetição executa um bloco enquanto uma
condição for válida ou para cada elemento de uma coleção.

Evite laços infinitos: identifique a condição de parada e garanta que o estado do programa possa avançar até ela.
Teste limites como lista vazia, zero e valores máximos.


Material educacional independente | Página 2


---

BIBLIOTECA DE FORMAÇÃO EM TECNOLOGIA • CURSO
Exemplo didático
 se idade >= 18 então
   escreva "maior de idade"
 senão
   escreva "menor de idade"
 fim-se

 para i de 1 até 5 faça
   escreva i
 fim-para


Atividade prática

• Crie um algoritmo que leia números até receber zero e conte quantos positivos foram informados.

Aula 4 — 4. Funções e decomposição
Funções recebem parâmetros, executam uma tarefa e podem retornar um resultado. Elas ajudam a dividir o
programa em partes testáveis e reutilizáveis.

Cada função deve ter uma responsabilidade clara. Evite funções enormes que fazem entrada, cálculos, gravação
e impressão ao mesmo tempo.

Exemplo didático
 função calcular_area(base, altura)
   retorne base * altura
 fim-função


Atividade prática

• Divida um sistema de cadastro em funções de validar, cadastrar, listar e buscar.

Aula 5 — 5. Estruturas de dados e testes
Vetores e listas armazenam coleções ordenadas. Matrizes representam tabelas. Mapas associam chaves a valores.
Pilhas e filas modelam ordens específicas de acesso.

Teste casos normais, limites e entradas inválidas. Uma tabela de casos esperados permite comparar o resultado
real com o esperado, inclusive em situações que parecem improváveis.


Atividade prática

• Desenhe a estrutura de dados para guardar nome, código e nota de 5 estudantes. Proponha três casos de teste.


Material educacional independente | Página 3


---

BIBLIOTECA DE FORMAÇÃO EM TECNOLOGIA • CURSO
Projeto final
 Construa um sistema de caixa eletrônico simulado em pseudocódigo: consultar saldo, depositar, sacar com
 validação e encerrar. Não use dinheiro real nem dados pessoais.


Desafios de revisão
1. Qual é a entrada e qual é a saída?
2. Qual condição encerra cada repetição?
3. Que acontece com lista vazia?
4. Quais casos de borda precisam ser testados?


Glossário essencial
• Pseudocódigo: descrição estruturada de um algoritmo.
• Variável: nome associado a um valor que pode mudar.
• Parâmetro: dado passado a uma função.
• Caso de borda: situação extrema ou incomum que pode revelar defeitos.


Referências e documentação
Consulte versões estáveis, avisos de compatibilidade e políticas atuais nos canais oficiais. Alguns recursos e
condições podem mudar.
• VisuAlg - ambiente de pseudocódigo — https://visualg3.com.br/
• Python tutorial — https://docs.python.org/pt-br/3/tutorial/
• CS Unplugged - atividades de computação — https://www.csunplugged.org/pt-br/


Checklist de conclusão
• □ Consigo explicar os conceitos com minhas palavras.
• □ Executei e alterei os exemplos.
• □ Resolvi atividades e testei casos comuns e limites.
• □ Concluí ou adaptei o projeto final.
• □ Documentei dúvidas, limitações e próximos passos.


Material educacional independente | Página 4


---
