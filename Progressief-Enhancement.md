# Progressief Enhancement
## Navbar 

Tijdens het bouwen van mijn ``` nav ``` dacht ik dat ik op mobile first een menu hamburger navbar ga bouwen en dat doen we using ``` javascript ```, daarna dacht ik aan de mensen die oude devices gebruiken en bij sommige geen ``` javascript ``` hebben of disabeld is.

Eerst heb ik de menu hamburger gebouwd using javascript, hoe ik dat heb gedaan kan je terug vinden in de [bouwfase](https://github.com/iBadr49/performance-vinimini/wiki/3.-Bouwen), daarna heb ik een ``` noscript ``` code geschreven en daar heb ik een andere style gemaakt voor de ``` nav ``` wanneer ``` javascript ``` disabeld is.

- Zie hieronder
```css
    <!-- Navbar when Javascript is disabeld -->
    <noscript>
      <style>
        .toggle {
          display: none;
        }
        .no-js-nav {
          display: flex;
          align-items: center;
          padding: 1rem;
          background-color: #f7f7f7;
          border-bottom: 1px solid #ddd;
        }

        .no-js-nav ul {
          list-style: none;
          margin: 0;
          padding: 0;
          display: flex;
          align-items: center;
          overflow-y: scroll;
        }

        .no-js-nav li {
          padding: 0 1rem;
        }

        .no-js-nav a {
          text-decoration: none;
          color: #333;
          font-size: 1.5rem;
          font-weight: bold;
        }
      </style>
```
```html
      <nav class="no-js-nav">
        <ul>
          <li><a href="#">Voor Mini</a></li>
          <li><a href="/producten">Producten</a></li>
          <li><a href="#">Over ons</a></li>
          <li><a href="#">Contact</a></li>
        </ul>
      </nav>
    </noscript> 
```

## Is de navbar echt met de PROGRESSIEF enhancement methode gemaakt?? | 22/05

**Nee** Ik wist later pas dat de ``` noscript ``` tag niet echt progressive enhancement is, omdat je voor deze functie de Javascript uit moet zetten op je laptop. Dit zal echt bijna nooit gebeuren, dus het werkt niet goed. We moeten er voor zorgen dat als bij een apparaat de Javascript niet volledig werkt, dat er dan een goede vervanging kan zijn. Zo kan iedereen met elk device op onze website, ook als je Javascript niet of slecht werkt. 

Ik probeerde dat te doen en de ``` noscript ``` tag weghalen, mijn code is niet compleet zie hieronder wat ik tot nu heb staan:

```html
    <nav>
      <img class="shopping" loading="lazy" src="/assets/shopping-cart-add.svg" alt="shoppingCart" />
      <img class="logo" loading="lazy" src="/assets/vinimini.png" alt="viniminiLogo" />
      <a href="/" loading="lazy" class="profielIcon">
        <img loading="lazy" src="/assets/user.svg" alt="profielIcon" />
      </a>
      <a href="#" class="toggle" id="toggle">
        <img loading="lazy" src="/assets/menu-burger.svg" alt="MenuIcon" />
      </a>
    
      <div class="menu" id="menu">
        <a href="#" class="close" id="close">
          <img loading="lazy" src="/assets/cross.svg" alt="Close Icon" />
        </a>
        <ul>
          <li><a href="#">Voor Mini</a></li>
          <li><a href="/producten">Producten</a></li>
          <li><a href="#">Over ons</a></li>
          <li><a href="#">Contact</a></li>
        </ul>
      </div>
    </nav>
```


```css
/* Standaardstijl voor de navigatie */
.menu.hidden {
  display: none;
}

/* Stijlen voor de navigatie op schermen groter dan 768px */
@media (min-width: 768px) {
  .menu {
    display: block;
  }
  .toggle {
    display: none;
  }
}

```

```javascript
// Voeg alleen event listeners toe als JavaScript beschikbaar is
document.addEventListener("DOMContentLoaded", function () {
  const menu = document.getElementById("menu");
  const toggle = document.getElementById("toggle");
  const close = document.getElementById("close");

  if (menu && toggle && close) {
    toggle.addEventListener("click", function (event) {
      event.preventDefault();
      menu.classList.add("show");
    });

    close.addEventListener("click", function (event) {
      event.preventDefault();
      menu.classList.remove("show");
    });
  }
});

```