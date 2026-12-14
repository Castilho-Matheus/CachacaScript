# CachaçaScript

Compilador completo de uma linguagem de programação própria, escrito em Java com JavaCC.

O projeto cobre o pipeline inteiro de um compilador: a gramática da linguagem foi
formalizada e documentada como LL(1), o parser é gerado pelo JavaCC a partir dela,
o programa é representado como uma árvore sintática abstrata (AST) e o gerador de
código emite C, que é então compilado e executado com GCC a partir de uma IDE
própria em Swing.

## Como funciona

1. **Gramática LL(1)** — formalizada em `src/cachacaScript_BNF.txt` e documentada
   em [`documentacao_ll1.md`](documentacao_ll1.md).
2. **Análise léxica e sintática** — parser JavaCC definido em
   `src/compiladorCachacaScript.jj` (os arquivos `compiladorCachacaScript*.java`,
   `Token.java`, `SimpleCharStream.java` etc. são gerados pelo JavaCC).
3. **AST** — nós definidos em `src/ASTNode.java`.
4. **Geração de código** — `src/CodeGenerator.java` traduz a AST para código C.
5. **IDE** — `src/CachacaScriptIDE.java` (Swing) permite escrever o programa,
   compilar para C, invocar o GCC e executar o resultado.

## Estrutura

- `src/` — gramática, parser, AST, gerador de código e IDE
- `testes/` — programas de teste na linguagem
- `documentacao_ll1.md` — documentação da gramática LL(1)

## Tecnologias

Java, JavaCC, Swing, GCC (compilação do código C gerado)
