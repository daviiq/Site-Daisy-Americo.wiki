# Utilidades e Dicas para Desenvolvedores

Esta página reúne **dicas práticas, explicadas de forma didática**, para o dia a dia de quem desenvolve.

Ela não depende de regras do repositório. É um **guia de sobrevivência dev**, para consultar quando algo trava, quebra ou simplesmente some da cabeça.

---

## Git – fluxo básico (o mínimo que você deve lembrar)

Sempre que fizer qualquer alteração no código:

```bash
git status
git add .
git commit -m "o que eu fiz"
git push
```

### O que está acontecendo em cada passo

* `git status`
  Mostra o que foi alterado, o que ainda não foi adicionado e o que está pronto para commit.

* `git add .`
  Diz ao Git: “essas alterações eu quero salvar no histórico”.

* `git commit -m "mensagem"`
  Cria um registro explicando **o que mudou e por quê**.

* `git push`
  Envia tudo para o repositório remoto.

### Como escrever uma boa mensagem de commit

Uma boa mensagem permite entender o que foi feito **sem abrir o código**.

Evite:

```
update
fix
ajustes
```

Prefira:

```
Corrige validação do formulário de login
Adiciona cálculo de média no relatório
Remove código não utilizado do footer
```

Pense sempre: *eu entenderia isso daqui a alguns meses?*

---

## JavaScript – fundamentos explicados

### Comparação de valores

Use `===` sempre que possível.

```js
5 === "5" // false
5 == "5"  // true (evite)
```

`===` compara **valor e tipo**, evitando comportamentos inesperados.



### `undefined` vs `null`

* `undefined` → variável existe, mas ainda não recebeu valor
* `null` → valor vazio definido de propósito

```js
let a;      // undefined
let b = null;
```



### Arrays – operações mais comuns

#### `map()` – transformar valores

Use quando quiser **criar um novo array**, alterando cada item.

```js
const numeros = [1, 2, 3];
const dobrados = numeros.map(n => n * 2);
// [2, 4, 6]
```



#### `filter()` – filtrar valores

Use quando quiser **manter apenas alguns itens**.

```js
const numeros = [1, 2, 3, 4];
const pares = numeros.filter(n => n % 2 === 0);
// [2, 4]
```



#### `reduce()` – reduzir tudo a um único valor

Muito usado para soma, média ou consolidação de dados.

```js
const numeros = [1, 2, 3, 4];
const soma = numeros.reduce((total, n) => total + n, 0);
// 10
```



### Código assíncrono

Prefira `async / await` para deixar o fluxo legível:

```js
async function carregarDados() {
  const res = await fetch("/api/dados");
  return await res.json();
}
```

---

## Debug – antes de entrar em pânico

Perguntas que ajudam a localizar o problema:

* O código está sendo executado?
* O dado está chegando correto?
* O erro acontece sempre ou só em alguns casos?

Ferramentas básicas:

* `console.log()` para inspeção rápida
* `debugger` no navegador ou editor

---

## DevTools do navegador

Abra com:

* `F12`
* `Ctrl + Shift + I`

Principais abas:

* **Console** → erros e logs
* **Network** → requisições e APIs
* **Elements** → HTML e CSS reais em uso

---

## VS Code – uso prático

### Navegação rápida

* `Ctrl + P` → abrir arquivos pelo nome
* `Ctrl + Shift + F` → buscar texto no projeto inteiro


### Edição eficiente

* `Alt + Click` → múltiplos cursores
* `Ctrl + D` → seleciona a próxima ocorrência
* `Ctrl + /` → comentar/descomentar código



### Organização

* `Ctrl + Shift + O` → navegar por funções e símbolos
* `Ctrl + B` → mostrar/esconder sidebar



### Debug no VS Code

* Use a aba **Run and Debug**
* Coloque breakpoints clicando no número da linha
* Execute passo a passo e observe variáveis

---

## CSS – regras que evitam dor de cabeça

### Centralização básica

```css
display: flex;
justify-content: center;
align-items: center;
```



### Layout responsivo

* Evite alturas fixas
* Prefira `%` e `rem`
* Teste em telas pequenas

---

## Mentalidade de dev

Quando algo não funciona:

* Não chute
* Teste uma coisa por vez

Código bom não é o mais curto. É o mais **entendível**.

---

## Pausa técnica (isso é sério)

Se ficar travado:

* Levante
* Beba água
* Explique o problema em voz alta
* da um 10

Muitos bugs se resolvem fora do teclado.

---

📌 Atualize esta página sempre que aprender algo que teria economizado tempo no passado.
