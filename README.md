# Lista de Exercícios
---

##  Exercício 1 — Lista de Convidados

### Explicando
O programa solicita ao usuário o nome de 5 convidados, guarda na memória, exibe a lista completa  e mostra o total de pessoas cadastradas.

### Estruturas usadas
* **Array (`String[] nomes`)**
* **Loop `for`**
* **Contador (`quantidade++`)**

---

## Exercício 2 — Controle de Preços

### Explicando
O sistema recebe 5 valores inteiros para os preços. Enquanto o usuário digita, o programa analisa qual é o maior e o menor valor, exibindo o resultado no final.

### Lógica de verificar o maior e o menor
* **Condicional (`if (i == 0)`)**: Quando o primeiro preço é digitado, ele é definido tanto como `maior` quanto como `menor` preço, evitando de iniciar o menor preço com `0`.
* **Converter (`Integer.parseInt`)**: O `readln()` guarda tudo como texto (`String`), usei o Integer.parseInt para transformar o texto em um número calculável.

---

## Exercício 3 — Lista de Tarefas

### Explicando
Deixa o usuário anotar quantas tarefas quiser. O programa só para de pedir novas tarefas quando digitar a palavra `"fim"`. Exibe todas as tarefas em formato de lista.

### Estruturas Utilizadas
* **Array (`ArrayList<String>`)**
* **Loop Infinito (`while(true)`)**
* **Condição de Parada (`.equalsIgnoreCase("fim")`)**
* **Loop `for-each` (`for (String item : tarefas)`)**
---

## Exercício 4 — Controle de Temperatura

### Explicando
O usuário digita várias temperaturas em graus Celsius. O programa converte cada uma delas para Fahrenheit e armazena em listas separadas. Ao digitar `"sair"`, o sistema calcula a média e exibe no final.

### Estruturas Utilizadas
* **Fórmula de Conversão**
* **Cálculo da Média**
---

## Exercício 5 — Lista de Compras

### Explicando
Sistema de Menu de um carrinho de compras. Ele roda até que o usuário escolha  a opção 6.

### Estruturas e Métodos Utilizados
* **`switch (opcao)`**
* **Sub-loop** `while(true)` até digitar "sair".
* **`listaCompras.contains(pesquisar)`**
* **`listaCompras.remove(remover)`**
* **`indexOf` e `set` (Opção 4)**:
    * O `.indexOf(antigo)` busca em qual posição o produto antigo está. Se não achar, retorna `-1`.
    * O `.set(indice, novo)` substitui o conteúdo daquela posição específica pelo novo nome digitado.
* **`.trim()`**: Remove os espaços inuteis.