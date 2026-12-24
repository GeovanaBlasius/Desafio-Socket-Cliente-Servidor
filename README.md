# Desafio · Cliente e Servidor com Sockets

Comunicação cliente-servidor via TCP em Java (`java.net`). O servidor mantém uma lista de eventos em memória e o cliente cadastra ou lista eventos por um menu.

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Desafio da disciplina **Programação Orientada a Objetos I** (Ciência da Computação, IFC Campus Rio do Sul) sobre sockets. O projeto do IntelliJ se chama `Socket`.

## Como funciona

- `ServidorSocket` escuta na porta **7000**, já começa com 2 eventos de exemplo e atende **um cliente** por execução
- O servidor envia o menu e o `ClienteSocket` mostra, lê a opção e envia:
  - **1**: cadastrar evento, no formato `descrição;local;dd/MM/yyyy HH:mm:ss` (ex.: `Festa;Salão;25/12/2024 20:00:00`)
  - **2**: listar eventos
  - **3**: encerrar a conexão
- Cada evento (`ServidorSocket.Evento`) tem nome, local e data/hora (`LocalDateTime`)

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21)

## Como rodar

Compile a partir da raiz e use dois terminais:

```bash
javac -encoding UTF-8 -d out src/*.java

java -cp out ServidorSocket   # terminal 1
java -cp out ClienteSocket    # terminal 2
```

O cliente conecta em `127.0.0.1`, então os dois precisam rodar na mesma máquina.

## Estrutura

```
.
├── src/
│   ├── ServidorSocket.java   # servidor + classe interna Evento
│   └── ClienteSocket.java
├── ServidorSocket.java       # versão anterior (cópia antiga)
└── ClienteSocket.java        # versão anterior (cópia antiga)
```

Os `.java` da raiz são uma versão anterior dos de `src/` (o cliente da raiz mostra o menu linha a linha e espera uma resposta extra depois do cadastro). Use os de `src/`.

## Status e próximos passos

Concluído. Ideias:

- Atender vários clientes (laço no `accept()` com uma `Thread` por cliente)
- Tratar data em formato errado no cadastro (hoje `LocalDateTime.parse` lança `DateTimeParseException`, que não é tratada e derruba o servidor)
- Remover as cópias antigas da raiz e receber host/porta por argumento

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
