Gedurende ben ik in de bouwfase erg vaak van gedachte geswitcht over het framework die ik wil gebruiken. Dit heeft er ook mee te maken dat ik dit project niet in sprint 18 heb afgemaakt. Echter heb ik wel dingen geleerd en gebouwd in de verschillende frameworks, daarom staan in deze wiki documentatie over `Vue` en `Svelte`

### Vue 2
In eerste instatntie wou ik mijn project in `Vue 2` maken, omdat ik wist dat bij Orderli (stage) zij werken in vue. Maar tijdens het bouwen kwam ik er achter dat het coderen te veel tijd kosten.

### Svelte
Toen heb ik besloten om te switchen naar `Svelte`, omdat ik hier al ervaring in had. 

### Vue 2
Tijdens mijn stage heb ik super veel dingen gebouwd en geleerd, daarom heb ik gekozen om wederom een switch te maken.


Ik was mijn project set up begonnen met bouwen in Vue.js. Het leek mij verstandig, omdat 🎉**Orderli** gebruik maakt van `Vue.js v2.7`. Ik ben er achter gekomen dat ik `Vue.js` erg vindt lijken op `Svelte`. 

# Afronden van issues van `Svelte`.
## Fetch Prismic.io data #6 [#6](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/issues/6)
### To do:
- [ ] Load data using *Best-Practice`
- [ ]  Add a `Prefetch`

# Data Fetching/Loading 
![IMG_4976](https://user-images.githubusercontent.com/70703948/216359109-6dbf3b7a-fd96-4f87-b173-fe74a79a5abf.JPG)
[Bron](https://www.youtube.com/watch?v=EQy-AYhZIlE)

Met de `load` functie kan je data vanuit de `+page.js` naar de `+page.svelte` sturen.

`+page.svelte`

```html
<script>
	export let data;
	console.log(data)
	const { products } = data; 
</script>

<h1>Shop</h1>
{#each products as product}
	<h2>{product.title}</h2>
	<p>{product.description}</p>
{/each}
```

# Best Practice

- Gebruiken bij 1 of meer `fetches`
- Nu heb je geen **waterfall**
- `fetches` worden paralel uitgevoerd.

`+page.js`

```jsx
export const load = async ({ fetch }) => {
	// Async Fetch 1
	const fetchProducts = async () => {
		const productRes = await fetch('https://dummyjson.com/products?limit=10');
		const productData = await productRes.json();
		return productData.products;
	};

	// Async Fetch 2
	const fetchUsers = async () => {
		const usersRes = await fetch('https://dummyjson.com/users?limit=10');
		const usersData = await usersRes.json();
		return usersData.users;
	};

	return {
		products: fetchProducts(),
		users: fetchUsers()
	};
};
```

# ~~Bad Practice~~

- Gebruiken bij 1 of meer `fetches`

```jsx
export const load = async ({ fetch }) => {
    // Fetch 1
    const productRes = await fetch ('https://dummyjson.com/products?limit=10')
    const productData = await productRes.json()
    const products = productData.products

    // Fetch 2
    const usersRes = await fetch ('https://dummyjson.com/users?limit=10')
    const usersData = await usersRes.json()
    const users = usersData.users

    return {
        products: products,
        users: users
    }
}
```

# Prefetch

`+layout.svelte`

Voeg **`data-sveltekit-prefetch` toe aan een `<a></a>`**

```jsx
<nav>
	<a href="/">Home</a>
	<a href="/shop" **data-sveltekit-prefetch**>Shop</a>
	<a href="/movies" **data-sveltekit-prefetch**>Movies</a>
</nav>
```





## Creating a Vue Application
### 🎉 Initialized `Vue.js` Application 
```bash
npm init vue@latest
```
```bash
npm install 
cd app
```
```bash
npm run dev
```

## Extentions
### Vue 3 Support - All In One
![Schermafbeelding 2023-01-21 om 21 33 01](https://user-images.githubusercontent.com/70703948/213886098-9fcebd2d-69a7-4c03-89db-ee044e2dc9cb.png)
Zorgt ervoor de de syntax van `Vue.js` herkent wordt door VS-code.

### Vue Template 
![Schermafbeelding 2023-01-21 om 21 37 57](https://user-images.githubusercontent.com/70703948/213886257-f831c3a6-82ea-4224-8d83-5a216dd93046.png)
Zorgt ervoor dat je emmet kunt gebruiken in `.vue` files.

#### Emmet 
```html
#page>div.logo+ul#navigation>li*5>a{Item $}
```
Resulteert in:
``` html
<div id="page">
    <div class="logo"></div>
    <ul id="navigation">
        <li><a href="">Item 1</a></li>
        <li><a href="">Item 2</a></li>
        <li><a href="">Item 3</a></li>
        <li><a href="">Item 4</a></li>
        <li><a href="">Item 5</a></li>
    </ul>
</div>
```

## ## 🔹🔵  `Static` images [#16](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/issues/16)

 `~/static/images`

```html
<img src="images/nav_element1.png" alt="">
```

## 🔹🔵 Footer [#19](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/issues/19)
### Versie 1:
![Screenshot 2023-05-22 at 13 02 48](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/assets/70703948/6e0238f4-2162-4125-969f-6f67519b0b1a)
- [x]  Header link
- [x]  3 Nav lists met header en sub navs
- [x]  Copywirte

### Versie 2:
![Screenshot 2023-05-22 at 13 03 04](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/assets/70703948/e68a966f-d342-4c77-9404-5e7f2657da00)
- [x]  Diveider line


### Versie 3:

![Screenshot 2023-05-22 at 13 03 15](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/assets/70703948/2832c7c1-7057-43ac-931e-43fb63f7e635)

### Eind versie:
![Screenshot 2023-05-22 at 13 00 19](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/assets/70703948/6d907c40-f661-4ce1-b82d-b338625d778a)

- [x]  `Bellen` button
- [x]  Social logo’s

🔹🔵 Navigation bar & Vue Router [#18](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/issues/18)
### Eerste versie

---
<img width="652" alt="Screenshot 2023-04-30 at 22 05 05" src="https://user-images.githubusercontent.com/70703948/235373959-8d404f08-9e97-458f-955a-ab9da5cd329b.png">



Bij deze eerste versie heb ik de basis van de `Vue Router` opgezet en de router-links heb ik in mijn HTML gezet. Navigeren werkt in vue niet via <a> elementen, maar vie de `Vue Router`

`<template>`

```jsx
<section class="collapse navbar-collapse" id="navbarNav">
	<ul class="navbar-nav ">
		<li class="nav-item">
			<router-link to="/" class="nav-link">Home</router-link>
		</li>
		<li class="nav-item">
			<router-link to="/over" class="nav-link">Over</router-link>
		</li>
		<li class="nav-item">
			<router-link to="/diensten" class="nav-link">Diensten</router-link>
		</li>
		<li class="nav-item">
			<router-link to="/partners" class="nav-link">Partners</router-link>
		</li>
		<li class="nav-item">
			<router-link to="/contact" class="nav-link">Contact</router-link>
		</li>
	</ul>
</section>
```

## Vue Router

Ik heb de Vue Router library geïnstalleerd, deze geeft de mogelijkheid om te navigeren tussen verschillende routes. Maar geeft ook de mogelijkheid om deze te beheren. De Router maakt gebruik van componenten voor het renderen van routes. Al deze routes zijn gedefinieerd in een bestand. Bijvoorbeeld `src/router/index.js`

### **Installeren:**

1. Installeer van de Vue Router

```bash
	npm install vue-router
```

1. Importeer van de Vue Router: In het bestand waar je de router wilt gebruiken (bijvoorbeeld **`main.js`**)

```jsx
import Vue from 'vue'
import VueRouter from 'vue-router'

Vue.use(VueRouter)
```

3. Definieer van de routes in **`index.js`**

```jsx
import { createRouter, createWebHistory } from 'vue-router'
import Home from '../views/Home.vue'
import Diensten from '../views/Diensten.vue'

const routes = [
    {
        path: '/',
        name: 'Home',
        component: Home
    },
    {
        path: '/diensten',
        name: 'Diensten',
        component: Diensten
    },
]
```

1. Maken van de router in de ********`main.js`********

```jsx
// import { createApp } from 'vue'
// import App from './App.vue'
import router from './router'

// const app = createApp(App)
app.use(router)
// app.mount('#app')
```

1. Navigeren door de applicatie met de links

```jsx
<router-link to="/">Home</router-link>
<router-link to="/diensten">Diensten</router-link>
```

1. Render de router-view in de **************`app.vue`**************, components per route te renderen

```jsx
<template>
  <Header></Header>

    <main>
      <router-view class="views"/>
    </main>
</template>
```

### `index.js` Template

```jsx
import { createRouter, createWebHistory } from 'vue-router'
import Home from '../views/Home.vue'
import Diensten from '../views/Diensten.vue'

const routes = [
    {
        path: '/',
        name: 'Home',
        component: Home
    },
    {
        path: '/diensten',
        name: 'Diensten',
        component: Diensten
    },
]

const router = createRouter({
    history: createWebHistory(),
    routes
})

export default router
```

### Versie 2
---
<img width="1014" alt="Screenshot 2023-04-30 at 22 07 13" src="https://user-images.githubusercontent.com/70703948/235374019-bd23a44f-c30d-4b08-aba8-64a9357cfb8c.png">
Ik ben begonnen door het refactoren van mijn oude code, daarnaast heb ik super veel HTML & CSS toegevoegd. Maar ik kwam er achter dat ik het mijzelf super moeilijk maak, doordat ik zoveel code staan kan ik niks meer kan lezen of vinden.

 Ik heb wel een HamburgerMenu component gemaakt die ook geanimeerd is, daarnaast heb ik een `blur` gemaakt voor de achtergrond.

`HamburgerMenu` component

```html
<template>
  <button id="ham-burger" @click="toggleNav" :class="{ 'open': isNavOpen }">
    <span></span>
    <span></span>
    <span></span>
    <span></span>
  </button>
</template>
```

`blur`

```css
.blur{
  backdrop-filter: blur(24px);
}
```

`Brakepoint` gebruikt

```css
@media only screen and (min-width: 0px) and (max-width: 1024px) {

}

@media only screen and (min-width: 0px) and (max-width: 750px) {

}
```

### Versie 3
---

Ik ben begonnen door het refactoren van mijn 2 ouder versies. Deze versie ga ik code schrijven die door mijn router constance heen loopt. Hiervoor heb ik eerst een nav template gemaakt.

`nav template`

```html
<nav class="nav__menu">
	<ul class="nav__list">
		<li class="nav__link">
		<router-link class="nav__link" to="/"> Temple nav</router-link>
		</li>
	</ul>
</nav>
```

Vervolgens heb ik een `v-for` gemaakt, dat is een for-loop in vue. 
In eerste instantie heb ik deze data uit mijn routes `data()` object gehaald om te testen, maar deze staat ook al in mijn index.js.

```jsx
data() {
    return {
      routes: [
        {
          path: '/',
          name: 'Home',
        },
        {
          path: '/diensten',
          name: 'Diensten',
        },
      ]
    }
  }
```

Nadat deze loop werkte heb ik een nieuwe v-for gemaakt met de data uit de router.

`<template>` v-for met data uit de router 

```html
<template>
	<nav class="nav__menu">
		<ul class="nav__list">
			<li class="nav__link"
					v-for="(route, index) in router().options.routes" :key="index">
				<router-link class="nav__link" :to="route.path"> {{ route.name}}</router-link>
			</li>
		</ul>
	</nav>
</template>
```

`<script>` Importeren van de index.js

```jsx
import router from '/src/router/index.js'
```

### Styling

Vervolgens ben ik verder gegaan met het stylen van mijn navigatie-menu

### Versie 4 Mobile nav

---
![Screenshot 2023-05-22 at 13 10 51](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/assets/70703948/83bcc97a-08bf-4ab7-a7ba-910a35689ead)

## 🔹🔵 Make a Page Transition [#15](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/issues/15)
Het is niet gelukt om de page transition live te krijgen.
Dit is hoe de page transition er uit moest zien.
[Page-Transition](https://m4tthys123.github.io/SPRINT-17-Creative-Coding/index.html)

### Frontend/Vue Best Practice
In Vue wordt het aanbevolen om directe manipulatie van de DOM met behulp van **`querySelector`** en **`querySelectorAll`** te vermijden. In plaats daarvan kunt u gebruikmaken van het template- en reactieve systeem van Vue om uw doelen te bereiken. Hier is hoe u de elementen in uw component kunt opvragen zonder gebruik te maken van **`querySelector`** en **`querySelectorAll`**:

### Gebruiken van `ref`
Om te refereren naar elementen in de `DOM`.

```bash
import { ref } from 'vue';
```

## 🔹🔵  Fetch basic `Prismic` data [#22](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/issues/22)
### `PrismicData-1.vue`

Voor deze fetch heb ik gebruik gemaakt van de **`fetch`** hook van vue. 

```bash
npm install prismic-javascript
```

Op basis van een artikel over fetchen van prismic data, kwam ik uit bij deze fetch, maar ik kreeg super veel errors. Ik vermoed dat deze documentatie voor Vue 2 was. Ik maak gebrijk van vue 3

```jsx
<template>
  <div>
    <h1>{{ document.data.title }}</h1>
    <p>{{ document.data.description }}</p>
  </div>
</template>

<script>
import Prismic from 'prismic-javascript'

export default {
  name: 'PrismicData',
  data() {
    return {
      document: null
    }
  },
  async fetch() {
    const apiEndpoint = 'https://jbinstallatieservice.cdn.prismic.io/api/v2'
    const client = Prismic.client(apiEndpoint)

    const document = await client.getSingle('main')

    this.document = document
  }
}
</script>
```

### `PrismicData-2.vue`

Hiervoor heb ik gekozen om terug te gaan naar de documentatie van Vue/Prismic.

```bash
npm install @prismicio/vue
```
[⚙️ Integreren & Testen ✨](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/wiki/%E2%9A%99%EF%B8%8F-Integreren-&-Testen-%E2%9C%A8)