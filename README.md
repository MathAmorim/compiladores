# Compilador — Projeto Final de Compiladores

Projeto final desenvolvido para a disciplina de Compiladores, utilizando **Flex** (análise léxica) e **Bison/Yacc** (análise sintática) com build automatizado via `Makefile`.

## Estrutura

- `comp.flex`: especificação léxica (tokens).
- `comp.y`: gramática e regras sintáticas/semânticas.
- `in.c`: arquivo de entrada utilizado como código-fonte de teste.
- `makefile`: script de compilação e execução.

## Como executar

1. Edite o arquivo `in.c` com o código de entrada desejado (sem renomeá-lo).
2. Execute o `make` no diretório do projeto:

```bash
make
```

Ao final da execução, o código de retorno do programa compilado é exibido pelo `make` (por exemplo, `Erro 75` representa o valor de retorno `75` do código executado). Eventuais erros léxicos ou sintáticos durante a compilação também são reportados na saída.