# Meu Projeto

Este projeto foi criado para praticar o ciclo de vida basico do Git durante a Aula 1.1 do minicurso Git & GitHub do DACOMP.

## Objetivo

Aprender a iniciar um repositorio, acompanhar mudancas e registrar o historico com commits pequenos e descritivos.

## Comandos praticados

- `git status`
- `git add`
- `git commit`

## Dia 1

Criei a estrutura inicial do projeto e confirmei que o Git estava acompanhando as alteracoes.

## Dia 2

Revisei o README e organizei as informacoes para deixar a entrega mais clara.

## Dia 3

Usei mensagens de commit mais especificas para facilitar a leitura do historico.

## Dia 4

Conferi o estado do repositorio antes de preparar novas alteracoes para commit.

## Dia 5

Comparei as mudancas locais com `git diff` antes de adiciona-las ao stage.

## Dia 6

Separei as alteracoes em commits pequenos para manter o historico facil de revisar.

## Dia 7

Finalizei a simulacao de uma semana de pratica revisando o fluxo completo de trabalho.

## Uso do `git diff`

Antes de commitar o `.gitignore`, usei `git diff --no-index /dev/null .gitignore` para visualizar a criacao do arquivo:

```diff
+ .DS_Store
+ Thumbs.db
+ *.log
+ node_modules/
```

## Commit temporario

Esta linha sera revertida para demonstrar o comando `git revert`.
