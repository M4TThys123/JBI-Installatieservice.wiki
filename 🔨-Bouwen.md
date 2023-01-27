Ik was mijn project set up begonnen met bouwen in Vue.js. Het leek mij verstandig, omdat 🎉**Orderli** gebruik maakt van `Vue.js v2.7`. Ik ben er achter gekomen dat ik `Vue.js` erg vindt lijken op `Svelte`. 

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

[⚙️ Integreren & Testen ✨](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/wiki/%E2%9A%99%EF%B8%8F-Integreren-&-Testen-%E2%9C%A8)