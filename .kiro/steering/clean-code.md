# Clean Code — Guia de Qualidade de Código

Este steering file orienta a escrita e revisão de código seguindo os princípios de Clean Code (Robert C. Martin).
Aplique estas diretrizes ao escrever, revisar ou refatorar código neste projeto.

---

## 1. Naming — Nomes Significativos

### Regras Gerais
- Nomes devem ser significativos e auto-explicativos, eliminando a necessidade de ler detalhes internos.
- Seja consistente: escolha um padrão (get, fetch, retrieve) e mantenha em todo o projeto.
- Evite gírias, abreviações obscuras e desinformação.

### Variáveis e Constantes (substantivos)
- Objetos: descreva o valor → `authenticatedUser`, `sqlDatabase`
- Números/Strings: descreva o valor → `firstName`, `maxRetries`
- Booleanos: responda uma pergunta true/false → `isActive`, `hasPermission`, `loggedIn`

### Funções e Métodos (verbos)
- Operações: descreva a ação → `getUserByEmail()`, `response.send()`
- Booleanos computados: responda uma pergunta → `isValid()`, `emailIsValid()`

### Classes (substantivos)
- Descreva o objeto → `Customer`, `Product`, `HttpRequest`
- Evite sufixos redundantes como "Manager" ou "Handler" quando não fazem sentido na instanciação.

### Nomes Distintos
- Evite nomes muito similares que confundam o leitor.
- Cada nome deve deixar claro quando e por que usá-lo.

---

## 2. Functions — Funções Pequenas e Focadas

### Tamanho e Responsabilidade
- Funções devem fazer exatamente **uma coisa**.
- Use o conceito de **níveis de abstração**: operações no corpo devem estar no mesmo nível, um abaixo do nome da função.
- Se não consegue produzir um nome razoável para a extração, não extraia.

### Parâmetros
- Minimize o número de parâmetros:
  - 0 params → ideal (`user.save()`)
  - 1 param → muito bom (`log(message)`)
  - 2 params → use com cautela (`Point(10, 20)`)
  - 3+ params → evite; use um objeto para agrupar (`createUser({ name, email, role })`)
- Evite output parameters que modificam objetos de forma inesperada.

### Pureza e Side Effects
- Prefira funções puras (mesma entrada → mesma saída).
- Side effects não são automaticamente ruins, mas devem ser **explícitos**:
  - `saveUser()` → side effect esperado ✓
  - `isValid()` → side effect inesperado ✗
- Se um side effect é necessário, o nome da função deve sinalizá-lo.

### DRY — Don't Repeat Yourself
- Não escreva o mesmo código mais de uma vez.
- Sinais de violação: copy-paste, mesma correção aplicada em múltiplos lugares.

### Não Exagere
- Não extraia funções desnecessariamente:
  - Se é apenas renomear a operação → não extraia.
  - Se encontrar a função nova demora mais que ler o código inline → não extraia.

---

## 3. Control Structures — Estruturas de Controle Limpas

### Guards e Fail Fast
- Use guard clauses para sair cedo e evitar aninhamento profundo.
- Prefira checagens positivas (`if isEmpty` vs `if isNotEmpty` — prefira a que for mais legível no contexto).

### Erros
- Se algo é um erro, trate como erro (throw), não como retorno condicional.
- Throwing + handling errors substitui if statements e leva a funções mais focadas.

### Evite Magic Numbers e Strings
- Extraia valores mágicos para constantes nomeadas.

### Factory Functions e Polimorfismo
- Use factory functions e polimorfismo para eliminar cadeias de if/else ou switch baseadas em tipo.

---

## 4. Comments — Comentários

### Comentários Ruins (evite)
- Informação redundante que o código já expressa.
- Divisores ou marcadores de bloco.
- Comentários enganosos (dizem uma coisa, código faz outra).
- Código comentado — use Git para histórico.

### Comentários Bons (use quando necessário)
- Informação legal/disclaimer.
- Explicações que bom naming não resolve (e.g. regex complexa).
- Warnings sobre limitações ou comportamentos específicos.
- TODOs temporários com contexto.
- Documentação de API pública (docstrings).

### Regra Geral
- Se precisa de um comentário para explicar **o que** o código faz → refatore o código.
- Comentários devem explicar **por que**, não **o que**.

---

## 5. Formatting — Formatação

### Vertical
- Use linhas em branco para separar grupos lógicos de código.
- Agrupe código relacionado junto.

### Horizontal
- Respeite indentação consistente.
- Mantenha largura de linha razoável (80-120 caracteres).
- Use espaços para melhorar legibilidade.

---

## 6. Classes e Objetos

### Objects vs Data Structures
- **Objetos**: propriedades privadas, API pública (métodos), contêm lógica de negócio.
- **Data Structures/Containers**: propriedades públicas, quase nenhum método, transportam dados.
- Não misture esses conceitos.

### Classes Pequenas
- Prefira muitas classes pequenas a poucas classes grandes.
- Cada classe deve ter uma única responsabilidade (SRP).

### Cohesion (Coesão)
- Alta coesão: métodos utilizam as propriedades da classe.
- Se métodos não usam as propriedades → provavelmente não pertencem àquela classe.

### Law of Demeter
- Não acesse profundamente objetos encadeados: `this.customer.lastPurchase.date` ✗
- "Tell, don't ask" — diga ao objeto o que fazer em vez de pedir seus dados internos.
- Exceção: data containers/structures podem ser acessados diretamente.

---

## 7. SOLID Principles

### S — Single-Responsibility Principle (SRP)
- Uma classe deve ter apenas um motivo para mudar.
- Responsabilidade = um aspecto do domínio/negócio.
- Classes menores → mais fáceis de ler e manter.

### O — Open-Closed Principle (OCP)
- Aberta para extensão, fechada para modificação.
- Adicione comportamento novo sem alterar código existente.
- Use polimorfismo e abstrações.

### L — Liskov Substitution Principle (LSP)
- Subclasses devem ser substituíveis por suas classes base sem quebrar o comportamento.
- Não force implementações que a subclasse não suporta (e.g. `Penguin.fly()`).

### I — Interface Segregation Principle (ISP)
- Prefira interfaces específicas a uma interface geral.
- Classes não devem implementar métodos que não utilizam.

### D — Dependency Inversion Principle (DIP)
- Dependa de abstrações, não de implementações concretas.
- Use interfaces/abstrações para desacoplar módulos de alto nível dos de baixo nível.

---

## 8. Checklist de Revisão

Ao revisar ou escrever código, verifique:

- [ ] Nomes são significativos e consistentes?
- [ ] Funções fazem apenas uma coisa?
- [ ] Número de parâmetros é minimizado?
- [ ] Side effects são explícitos e esperados?
- [ ] Não há aninhamento profundo desnecessário?
- [ ] Código duplicado foi eliminado (DRY)?
- [ ] Comentários são necessários ou o código pode ser mais claro?
- [ ] Classes têm responsabilidade única?
- [ ] Abstrações estão sendo usadas corretamente (SOLID)?
- [ ] Magic numbers/strings foram extraídos para constantes?

---

## Referências

- Robert C. Martin — *Clean Code: A Handbook of Agile Software Craftsmanship*
- Anotações do curso Udemy — Clean Code (Seções 1-6)
