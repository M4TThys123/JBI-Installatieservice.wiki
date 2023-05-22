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


[⚙️ Integreren & Testen ✨](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/wiki/%E2%9A%99%EF%B8%8F-Integreren-&-Testen-%E2%9C%A8)