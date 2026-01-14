# CSS Global – Documentação Oficial

Esta página documenta o **CSS global** do projeto, responsável por definir **cores base**, **tipografia**, **header fixo**, **layout responsivo**, **container principal** e **grid de cards**.

O objetivo deste CSS é **padronizar o comportamento visual** de todas as páginas, evitando repetição de código e garantindo consistência.

---

## Arquivo

```
manutençao/fundo+header.css
```

Este arquivo deve ser incluído **em todas as páginas HTML** do projeto.

---

## Estilos Globais

### Root

```css
:where(:root) {
  background-color: #FFFAEB;
}
```

Define a cor de fundo padrão do documento. O uso de `:where()` mantém a especificidade baixa, facilitando sobrescritas futuras.

---

### Body

```css
body {
  background-color: #FFFAEB;
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
}
```

Responsável por:

* Resetar margens padrão
* Definir a tipografia base
* Garantir o fundo uniforme em todas as páginas

---

## Header Global (Topo Fixo)

### Estrutura

```css
header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background-color: #ffffff;
  box-sizing: border-box;
  z-index: 1000;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 8px rgba(220, 224, 230, 0.9);
  height: 90px;
}
```

O header:

* Fica **sempre visível** no topo
* Possui sombra suave para separação visual
* Usa `z-index` alto para não ser sobreposto
* Tem altura fixa no desktop

---

### Conteúdo do Header

```css
.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 3rem;
}
```

Controla:

* Alinhamento horizontal da marca e navegação
* Espaçamento interno padrão

---

### Marca (Logo / Nome)

```css
.brand a {
  font-size: 25px;
  font-weight: bold;
  color: #000;
  text-decoration: none;
  white-space: nowrap;
}
```

Garante:

* Destaque visual
* Quebra de linha bloqueada

---

### Navegação

```css
nav {
  display: flex;
  gap: 3rem;
}

nav a {
  color: #000;
  font-size: 20px;
  text-decoration: none;
  transition: transform 0.2s ease;
  white-space: nowrap;
}

nav a:hover {
  transform: scale(1.1);
}
```

Funcionalidades:

* Links espaçados horizontalmente
* Efeito de zoom suave no hover
* Mantém os textos em linha única

---

## Responsividade do Header

### Até 1200px

```css
@media (max-width: 1200px) {
  nav { gap: 1rem; }
  nav a { font-size: 20px; }
  .brand a { font-size: 26px; }
}
```

Reduz espaçamentos para telas médias sem quebrar layout.

---

### Até 768px (Mobile)

```css
@media (max-width: 768px) {
  header { height: 140px; }

  .header-content {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
    padding: 1rem 1.5rem;
  }

  nav {
    width: 100%;
    justify-content: space-between;
  }
}
```

No mobile:

* Header cresce em altura
* Menu quebra para coluna
* Navegação ocupa toda a largura

---

## Container Principal (`main.container`)

```css
main.container {
  padding-top: 120px;
  padding-left: 3rem;
  padding-right: 3rem;
  padding-bottom: 2rem;
  box-sizing: border-box;
}
```

Responsável por:

* **Compensar o header fixo**
* Centralizar e espaçar o conteúdo

---

### Ajustes Mobile

```css
@media (max-width: 768px) {
  main.container {
    padding-top: 170px;
    padding-left: 1.5rem;
    padding-right: 1.5rem;
  }
}

@media (max-width: 470px) {
  main.container {
    padding-top: 170px;
    padding-left: 1rem;
    padding-right: 1rem;
  }
}
```

Evita cortes e melhora leitura em telas pequenas.

---

## Grid Global de Cards

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(420px, 1fr));
  column-gap: 4rem;
  row-gap: 0;
  align-content: start;
  align-items: start;
}
```

Características:

* Grid fluido
* Cards responsivos
* Preenchimento automático

---

### Tablets

```css
@media (max-width: 768px) {
  .grid {
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    column-gap: 2rem;
  }
}
```

---

### Celulares

```css
@media (max-width: 470px) {
  .grid {
    grid-template-columns: 1fr;
  }
}
```

Grid passa a coluna única.

---

## Exemplo de Uso no HTML

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@1/css/pico.min.css" />
<link rel="stylesheet" href="manutençao/fundo+header.css" />
```

```html
<header>
  <div class="header-content">
    <div class="brand">
      <a href="index.html">Daisy Américo</a>
    </div>
    <nav>
      <a href="canecas.html">Canecas</a>
      <a href="obras.html">Obras</a>
      <a href="encomende.html">Encomendar</a>
      <a href="sobre.html">Sobre mim</a>
    </nav>
  </div>
</header>

<main class="container">
  <section class="grid"></section>
</main>
```

---

## Boas Práticas

* Não altere este arquivo para estilos específicos de página
* Crie CSS próprio por página quando necessário
* Sempre compense o header usando `main.container`

---

**Este CSS é a base visual do projeto. Qualquer mudança aqui afeta todas as páginas.**
