## Conflict
Bij het mergen kwamen wij tegen problemen te staan. Een paar regels hadden we beide in onze code staan, maar dan net anders. We hadden goed opgelet dat onze classes andere namen hadden en dat ging ook goed. Het grootste probleem kwam vanuit onze index.js pagina. Hier had ik een regel waarbij het volgende stond: 

```javascript
app.get("/", (request, response) => {
  let productenUrl = url;
  fetchJson(productenUrl).then((data) => {
    response.render("producten", data);
  });
});
```

Badr had dit in zijn code:

```javascript
app.get("/", (request, response) => {
  response.render("index");
});
```

Wij botste dus met wat er tussen de haakjes stond. We hadden beide verwezen naar onze index pagina genaamd '/'.
Ik heb uiteindelijk de pagina producten genoemd en deze dus gekoppeld aan '/producten'.

```javascript
app.get("/producten", (request, response) => {
  let productenUrl = url;
  fetchJson(productenUrl).then((data) => {
    response.render("producten", data);
  });
});
```

Hierna hebben wij alles op kunnen lossen en kregen we dus deze melding:
<img width="500" alt="Scherm­afbeelding 2023-03-23 om 14 02 14" src="https://github.com/iBadr49/performance-vinimini/assets/112856683/bb67db71-8745-428b-a30f-bc1a82971e56">

