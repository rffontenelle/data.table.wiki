# Bugs para relatar ao upstream

- plural-forms:
  - `Added %d new column%s initialized with all-NA\n` em src/assign.c
  - `Found and copied %d column%s with a shared memory address\n` em src/utils.c
  - procurar outros casos

# Dúvidas técnicas:

## Como atualizar a tradução?

Não há no Makefile um alvo específico para tradução, nem README dentro do diretório `po` com informações.

O arquivo `.dev/CRAN_Release.cmd` tem comandos, notadamente:

```shell
xgettext -o /dev/stdout ./*.c \
  --keyword=Rprintf --keyword=error --keyword=warning --keyword=STOP --keyword=DTWARN --keyword=Error --keyword=DTPRINT --keyword=snprintf:3
```

Porém o comando acima não extrai as mesmas strings do `po/data.table.pot` e do `po/R-data.table.pot`.

Outro comando do arquivo acima é `Rscript -e "tools::update_pkg_po('.')"`, que falha.

## Como testar a tradução

Importante saber como compilar com a tradução para saber se estamos indo para o caminho certo.

# Como traduzir estes termos:

* RHS
* recycle (reciclar? Novo ciclo? Executar novamente?)
* plonk
* ...