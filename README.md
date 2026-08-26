# Arthur Bank 🏦

Sistema bancário (ATM) em linha de comando feito em **C puro**, sem dependências externas. Permite criar contas, efetuar saques, depósitos e transferências entre contas, além de listar todas as contas cadastradas.

## Funcionalidades

- Criação de conta com dados do cliente (nome, e-mail, CPF, data de nascimento) e data de cadastro automática
- Depósito e saque, com uso do limite quando o saldo não é suficiente
- Transferência entre contas
- Listagem de todas as contas com saldo total (saldo + limite)
- Menu interativo em loop até o usuário escolher sair

## Como compilar e rodar

### Windows (MinGW / GCC)

```bash
gcc banco.c -o banco.exe
banco.exe
```

> Se não tiver o GCC instalado, use o [MSYS2](https://www.msys2.org/) ou o [MinGW-w64](https://www.mingw-w64.org/) e garanta que a pasta `bin` do compilador esteja no `PATH`.

### Linux / macOS

```bash
gcc banco.c -o banco
./banco
```

## Exemplo de uso

```
======================================
=============== ATM ==================
============ Arthur Bank =============
======================================
Selecione uma opção no menu:
1 - Criar conta
2 - Efetuar saque
3 - Efetuar depósito
4 - Efetuar transferência
5 - Listar contas
6 - Sair do sistema
```

## Estrutura do código

O programa usa duas structs principais:

- `Cliente`: código, nome, e-mail, CPF, data de nascimento e data de cadastro.
- `Conta`: número, cliente associado, saldo, limite e saldo total (saldo + limite).

Os dados são mantidos em memória durante a execução (array estático de contas), sem persistência em arquivo ou banco de dados — ideal como estudo de structs, funções, ponteiros, `time.h` e manipulação de strings em C.

## Tecnologias

- C (padrão C99+)
- Bibliotecas padrão: `stdio.h`, `string.h`, `stdlib.h`, `unistd.h`, `time.h`

## Autor

Arthur Moraes — projeto de estudo em linguagem C.
