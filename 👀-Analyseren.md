Deze sprint JBI. Ik heb mij vooral gefocust op . 
## Toevoegen



# Coding conventies
### `GitHub`
* Goeie commit messages (gebruik hierbij ook gitmoji: https://gitmoji.dev/). 
* Bij het het oplossen van een issue deze verwijzen in de commit message.
* Documentatie schrijven in de `issues` onder comments op GitHub.

### `HTML`
* Semantische HTML opstelling.
* Geen lege ALT Tags.
* Gebruik maken van Blocks, Elements and Modifiers (BEM)

### `CSS`
* Geen @imports gebruiken voor het inladen van fonts.]
* Responsive website

### `JavaScript`
* Gebruik const als er een variable is die niet wordt veranderd.
* Gebruik alleen let waar nodig.

### `Prismic.io`
* Geen gebruik maken van een `-` in de benaming. (anders kan je hem niet selecteren in `JavaScript`)

## 🔹🔵 Footer [#19](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/issues/19)
### To do:
- [x]  Responsive
- [x]  Mobile view
- [x]  Header link
- [x]  `Bellen` button
- [x]  3 Nav lists met header en sub navs
- [x]  Diveider line
- [x]  Social logo’s
- [x]  Copywirte

## 🔹🔵 Fixen van Production Deployment [#21](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/issues/21)
Screenshot 2023-05-04 at 18 23 07Tijden her werken aan dit project, had ik mijn eerste vue applicatie geïntegreerd op Vercel. Deze stond live en werkte. Maar plotseling werkt de de Production Deployment niet meer.

## To do:

- [x]  Vind het probleem
- [x]  Bedenk een oplossing
- [x]  Fix het probleem
- [x]  Test of de url werkt

## Vind het probleem
De URL laad alleen een lege div.

```jsx
<!DOCTYPE html>
<html lang="">
	<head>
	    <title>&lt;%= htmlWebpackPlugin.options.title %&gt;</title>
	 </head>  
	<body>
	    <div id="app" style="height: 100vh"></div>
	</body>
</html>

```

Het kan zijn dat mijn vue.js niet goed is gemount voor productie.

### Console errors `localhost`
![Screenshot_2023-05-04_at_18 04 38](https://user-images.githubusercontent.com/70703948/236265799-f578b629-f597-4f47-b7fa-40c647f5650b.png)

### Console errors `vercel build`
<img width="780" alt="Screenshot_2023-05-04_at_18 03 56" src="https://user-images.githubusercontent.com/70703948/236265842-e0f9dd49-20b1-48b2-beb6-7024953f0f41.png">

## Bedenk een oplossing
`play()` error komen overeen, die ga ik als eerst op losing.

## 🔹🔵  Fetch basic `Prismic` data [#22](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/issues/22)
### To-do:
- [ ]  Fetch basic `Prismic` data
- [ ]  Store all data in `prismic`
- [ ]  Make a `Prismic` view component
- [ ]  Make a `Prismic` section component

[🎨 Ontwerpfase](https://github.com/M4TThys123/SPRINT-18-Webapplicatie/wiki/%F0%9F%8E%A8-Ontwerpen)

