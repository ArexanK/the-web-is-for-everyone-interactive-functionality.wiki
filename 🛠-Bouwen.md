
Ik heb eerst alle mapjes van het project "server-side-rendering" gekopieerd naar het nieuw project "the web is for everyone". Hier ging het fout omdat ik per ongeluk node modules mee had gekopieerd, hierdoor kreeg ik veel errors. De bedoeling was om alleen views, public en index.js te kopiëren. IK heb voor dit project opnieuw een NPM geinstalleerd en daarvan de stappenplan gevolgd. Vervolgens ben ik begonnen met progressive enhancement en ben ik gestart met core HTML en node. Ik vond het belangrijk om eerst content te verzamelen uit API en basis te hebben, op het eind ben ik mijn website gaan stylen met CSS.  



# GET fetchJson

Route Cursussen Api 


```js

//Cursussen
app.get('/cursussen', (request, response) => {
    fetchJson(courseURL).then((data) => {
        let dataClone = structuredClone(data);

        if (request.query.titles) {

            dataClone.results.titles = dataClone.results.titles.filter(function (title) {

                return results.titles.includes(request.query.titles)
            })
        }

        response.render('index', dataClone)
    });
});
```

```js

async function fetchJson(url) {
    return await fetch(url)
        .then((response) => response.json())
        .catch((error) => error)
}
```
# Post PostJson

Route Reserveren API

```js

app.get('/reserveren', (request, response) => {
    response.render('reserveren')
})

app.post('/reserveren', (request, response) => {
    const postURL = 'https://api.oba.fdnd.nl/api/v1/'
    const url = `${postURL}/reserveren`

    console.log(request.body)

    postJson(url, request.body).then((data) => {
        console.log(JSON.stringify(data))
    })
})
```

```js
export async function postJson(url) {
    return await fetch(url, {
            method: "post",
        })
        .then((response) => response.json())
        .catch((error) => error)
}
```


# Zoekbalk (filter



Form zoekbalk in ejs
```js
  <div class="">
      <form action="" method="get" class="search-bar">
        <input
          id="site-search"
          type="text"
          placeholder="zoek..."
          name="search"
        />
       
      </form>
```

regelt functionaliteit van zoekbalk
```js
const searchBar = document.querySelector("#site-search");

searchBar.addEventListener("keyup", search);
itemResults = document.querySelectorAll("article");

function search() {
    const searchValue = this.value.toLowerCase();

    if (this.value === "") {
        itemResults.forEach((itemResult) => {
            itemResult.hidden = false;
        });

    } else {
        itemResults.forEach((itemResult) => {
            itemResult.hidden = !itemResult.textContent
                .toLowerCase()
                .includes(searchValue);
        });
    }
}
```







# Detail page
moet ik nog maken

# Modal formulier
moet ik nog maken

# Feature detection
 moet ik nog doen

