Welcome to the MovieTheatre wiki!

# MovieTheatre
## _Ejercicio de implementación sobre TypeScript_

**Contexto**

Se requiere desarrollar una aplicación que permita consultar información sobre series de televisión.

El elemento principal de la aplicación es una serie de la cual se requiere una imagen representativa, el nombre y un conjunto de categorías a la que pertenece (acción, drama, romance).

Una serie tiene una lista con los nombres de los directores y de los actores. Tanto de los actores como de los directores se requiere conocer su nombre, fotografía, descripción y el listado de series que ha dirigido o en las que ha actuado.

Cada serie tiene un conjunto de episodios. De cada episodio se requiere su nombre, un resumen y su duración.

Las series son emitidas en diferentes plataformas. De la plataforma se requiere el nombre, el sitio web y el listado de planes y precios que ofrece.

<p align="center">
  <img src="https://raw.githubusercontent.com/miguelanruiz/MovieTheatre/master/UML.png" alt="Diagrama construido"/>
</p>

**Entregables**

Habrá tres entregas del proyecto así:

- Implementar los siguientes métodos

1. Mostrar el listado de todas las series
2. Mostrar el detalle de una serie en particular
3. Mostrar el listado de categorías
4. Mostrar el listado de directores y actores de una serie
5. Mostrar el detalle de un director y de un actor
6. Mostrar el listado de las plataformas
7. Mostrar detalle de una plataforma
8. Crear una nueva serie
9. Crear una nueva categoría
10. Crear un nuevo actor
11. Crear un nuevo director
12. Agregar una categoría a una serie
13. Agregar un actor a una serie
14. Agregar un director a una serie

> Note: `RUN WITH NODE` is required node 18+.

```sh
cd MovieTheatre
npm i
tsc -w && node ./js/main.js
```

> Note: `RUN WITH BROWSER` is required lite-server.

```sh
cd MovieTheatre
npm i
npm run start
```

**Glosario**

| Clase | Descripción |
| ------ | ------ |
| Persona | Clase abstracta que sirve de interfaz para la creación de Director y Actor por ser comunes. |
| Actor | Persona que desempeña el personaje y tiene una agregación débil a la Serie si esta se encuentra en construcción. |
| Director | Persona que dirige la serie y la compone. |
| Serie | Contenido multimedia que posee los episodios y categorías existan o no, |
| Episodio | Estructura informacional que posee el detalle más granular de una serie. |
| Categoría | Descripción parcial de una serie. |
| Plataforma | Estructura que se compone de múltiples series y planes comerciales para la venta. |
| Plan | Unidad mínima comercial de una plataforma para definir el acceso y contenido de un usuario final. |