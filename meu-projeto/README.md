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

## Uso do `git revert`

Criei um commit temporario e depois usei `git revert HEAD` para desfazer a alteracao mantendo o historico do projeto.

## Historico resumido

Saida de `git log --oneline`:

```text
2702288 Revert "docs: adiciona linha temporaria para revert"
ddbd5d0 docs: adiciona linha temporaria para revert
9cca7a7 docs: adiciona gitignore e registro de diff
5391707 docs: registra dia 7 da pratica
75a8558 docs: registra dia 6 da pratica
7e9b932 docs: registra dia 5 da pratica
bc5c315 docs: registra dia 4 da pratica
e41a7d9 docs: registra dia 3 da pratica
ee96f8f docs: registra dia 2 da pratica
0b0bc03 docs: registra dia 1 da pratica
374fc2f docs: lista comandos iniciais
9d53864 docs: detalha objetivo do projeto
92f4872 docs: adiciona descrição ao projeto
9be6bf2 add deadline
a914f3a Setting up GitHub Classroom Feedback
```
