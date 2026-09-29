# Desafio · Cliente e Servidor com Sockets

Comunicação cliente-servidor via TCP em Java. O servidor guarda uma lista de eventos e o cliente cadastra ou consulta eventos por um menu.

**Disciplina:** Programação Orientada a Objetos I · desafio  
**Tecnologias:** Java (java.net)

## Como funciona

- `ServidorSocket` escuta na porta **7000** e mantém uma lista de eventos (nome, local, data e hora)
- `ClienteSocket` se conecta ao servidor e envia opções do menu:
  - **1**: cadastrar evento (`descrição;local;dd/MM/yyyy HH:mm:ss`)
  - **2**: listar eventos
  - **3**: encerrar a conexão

## Como executar

Em dois terminais, a partir de `src/`:

```bash
javac *.java
java ServidorSocket   # terminal 1
java ClienteSocket    # terminal 2
```

---

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
