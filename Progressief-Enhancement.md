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