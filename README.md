# Projeto: Dados dos Atletas

## Descrição
Este projeto utiliza Programação Orientada a Objetos (POO) em JavaScript para gerenciar informações de atletas. A aplicação calcula a categoria (baseada na idade), o IMC (baseado em peso e altura) e a média válida das notas (descartando a maior e a menor).

## Requisitos da Classe Atleta
A classe `Atleta` possui os seguintes atributos e métodos:

### Atributos
- `nome`, `idade`, `peso`, `altura`, `notas`

### Métodos
- `calculaCategoria()`: Define a categoria conforme a faixa etária.
- `calculaIMC()`: Calcula o Índice de Massa Corporal.
- `calculaMediaValida()`: Calcula a média das notas centrais.
- Métodos de acesso (getters) como `obtemNomeAtleta()`, `obtemIMC()`, etc.

## Como Executar
1. Certifique-se de ter o [Node.js](https://nodejs.org/) instalado.
2. No terminal, execute:
   ```bash
   node dados-atletas.js
   ```

## Exemplo de Saída
```text
Nome: Cesar Abascal
Idade: 30
Peso: 80
Altura: 1.7
Notas: 10,9.34,8.42,10,7.88
Categoria: Adulto
IMC: 27.68166089965398
Média válida: 9.253333333333332
```
