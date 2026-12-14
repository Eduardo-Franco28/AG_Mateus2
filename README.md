<p align="center">
  <img src=".github/logo.svg" width="480" alt="Esportes">
</p>

# Esportes

Modelagem de esportes em Java, com herança, enums e encapsulamento: um jogador de futebol com modalidade, nível, time e técnico, que inicia partidas e marca gols.

Trabalho em grupo de Eduardo Franco e Alessandro de Camargo.

## Stack

- Java

## Arquitetura

- `src/models`: classe base `Esportes` e a filha `Futebol`
- `src/enums`: `Modalidade` e `Nivel`
- `src/app/Main.java`: execução do exemplo

## Comandos

| Comando | Para que serve |
| :-- | :-- |
| `javac -d out src/app/*.java src/models/*.java src/enums/*.java` | compila o projeto |
| `java -cp out app.Main` | roda o exemplo |
