# Planejamento Técnico e Conceitos de OO

## Diagrama UML de Classes
*<img width="1584" height="694" alt="Captura de tela 2025-09-26 152233" src="https://github.com/user-attachments/assets/c553665e-a4de-4e49-8ba3-3ae602a118f3" />*

---

## Conceitos de Orientação a Objetos Aplicados

**[Link para Assistir ao Vídeo](https://youtu.be/2JheGfszlKM)**

### Abstração e Encapsulamento
* **Definição:** A **Abstração** foca em exibir apenas as informações essenciais, escondendo os detalhes complexos. O **Encapsulamento** é o mecanismo que agrupa os dados (atributos) e os métodos que os manipulam dentro de um objeto, protegendo os dados de acesso externo direto.
* **Aplicação no Projeto:**
    * **Abstração:** Conforme o diagrama, a cena interage com os `Personagens` de forma abstrata. A lógica principal não precisa saber se está lidando com um `Jaguar` ou um `BigBadWolf` para executar uma ação como `.mover()`. Ela apenas utiliza a interface comum da classe `Personagens`, simplificando o código.
    * **Encapsulamento:** O objeto `RiverPiece` encapsula o seu estado interno, principalmente o atributo `nivelPoluicao`. Qualquer alteração nesse nível deve ser feita através de métodos do próprio objeto (ex: `.aumentarPoluicao()` ou `.limpar()`), garantindo que o estado do rio seja gerenciado de forma controlada e segura.

### Herança
* **Definição:** Permite que uma classe (subclasse ou classe filha) herde atributos e métodos de outra classe (superclasse ou classe mãe).
* **Aplicação no Projeto:** A `Herança` é um pilar central em nossa estrutura. As classes `Bipedes` e `Quadrupedes` herdam todas as características básicas da superclasse `Personagens` (como nome, posição, velocidade). Da mesma forma, `Jaguar` herda de `Quadrupedes`, e `BigBadWolf` herda de `Bipedes`, reutilizando código e estabelecendo uma relação lógica de "é um tipo de".

### Polimorfismo
* **Definição:** É a capacidade de um objeto de assumir muitas formas. Na prática, permite que um mesmo método tenha comportamentos diferentes em classes diferentes.
* **Aplicação no Projeto:** O diagrama aponta o `Polimorfismo` na classe `Jaguar`. Podemos ter um método `.emitirSom()` na superclasse `Quadrupedes`. A classe `Jaguar` implementará este método para executar um rugido. Se tivéssemos a classe `BigBadWolf`, o mesmo método `.emitirSom()` executaria um uivo. Assim, uma única chamada de método (`personagem.emitirSom()`) resulta em ações diferentes dependendo do tipo do objeto.

### Modularização
* **Definição:** É a prática de dividir um sistema complexo em partes menores e independentes (módulos), que podem ser desenvolvidas e mantidas separadamente.
* **Aplicação no Projeto:** A própria criação de classes distintas como `Personagens`, `Quadrupedes` e `ObjetosCenario` é uma forma de modularização. Cada classe é um módulo com suas próprias responsabilidades, dados e comportamentos, tornando o projeto mais organizado e fácil de entender do que se toda a lógica estivesse em um único bloco de código.

### Hierarquia e Tipos
* **Definição:** A **Hierarquia** organiza as classes em uma estrutura de árvore, de geral para específica. **Tipos** (Typing) se refere à definição do tipo de dado que um atributo pode armazenar (texto, número, etc.).
* **Aplicação no Projeto:** O diagrama mostra uma clara **Hierarquia** de classes: `Personagens` é a classe mais genérica, abaixo dela temos `Quadrupedes`, e mais abaixo, `Jaguar`. Isso cria uma organização lógica e estruturada. A definição de **Tipos**, como `nome: String`, `posicaoX: double` e `nivelPoluicao: int`, garante a integridade dos dados em cada objeto.

### Persistência de Estado do Objeto
* **Definição:** É a capacidade de um objeto de "lembrar" seu estado (os valores de seus atributos) ao longo do tempo e entre diferentes interações.
* **Aplicação no Projeto:** O estado da `AliceScene`, como o `climaAtual`, e o estado de `RiverPiece`, como o `nivelPoluicao`, persistem durante a execução da animação. Se o rio é poluído em uma cena, ele continuará poluído na cena seguinte, a menos que uma ação específica mude seu estado, demonstrando a persistência.

### Concorrência
* **Definição:** É a execução de múltiplas tarefas ou eventos que acontecem ao mesmo tempo.
* **Aplicação no Projeto:** No roteiro original, a Concorrência foi planejada para a **Cena 3**. Utilizando o bloco `do together` do Alice, as ações de Tico (esconder as chaves dos tratores) e Trovão (derrubar pedras na estrada) são programadas para ocorrerem simultaneamente, e não uma após a outra.