# EcoAvesApp

Versión intermedia de EcoAves, una aplicación móvil sobre las aves de la Laguna de Sonso. La versión final está en [C38-ecoavesapp-master](https://github.com/cardel-trabajos-de-grado/C38-ecoavesapp-master).

| | |
|---|---|
| Trabajo de grado | EcoAves: un prototipo de aplicación móvil para la conservación de aves en la Laguna de Sonso |
| Autores | Anderson Calderón Guevara y Joan Manuel Calderón Gutiérrez |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2024 |
| Repositorios del trabajo | [C38-EcoAves](https://github.com/cardel-trabajos-de-grado/C38-EcoAves): primera versión, de enero de 2024<br>[C38-EcoAvesApp](https://github.com/cardel-trabajos-de-grado/C38-EcoAvesApp): versión intermedia, de febrero a abril de 2024 (este repositorio)<br>[C38-ecoavesapp-master](https://github.com/cardel-trabajos-de-grado/C38-ecoavesapp-master): versión final, de abril a junio de 2024 |
| Repositorio original | https://github.com/sranderca/EcoAvesApp |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C38-ecoaves-web/ |

## De qué trata

El trabajo de grado desarrolló una aplicación móvil para gestionar información de conservación de las aves de la Laguna de Sonso, en el Valle del Cauca, con una estrategia educativa basada en lecciones y cuestionarios.

Esta versión pasó los datos a Firestore y agregó las lecciones, que la [primera versión](https://github.com/cardel-trabajos-de-grado/C38-EcoAves) no tenía. Los commits van del 29 de febrero al 6 de abril de 2024.

## Cómo funciona

Tras el ingreso con correo y contraseña hay tres pestañas. "Aprender" lista las lecciones, cada una con secciones y cuestionario; "Home" muestra un formulario de perfil con tres avatares; "Aves" presenta las especies y el detalle de cada una.

Las aves se leen de la colección `Aves` de Firestore. Las lecciones salen de `Lecciones` y de sus subcolecciones `SectionLection` y `Cuestionario`.

## Tecnologías

React Native 0.73.6 con Expo 50, JavaScript y TypeScript, React Navigation, y Firebase para autenticación y datos.

## Estructura del repositorio

```text
App.tsx                  navegación y control de sesión
app/screens/             ingreso, perfil, aves y lecciones
app/lessoonLection/      secciones de las lecciones y cuestionarios
app/data/                consultas a Firestore
assets/                  imágenes e iconos
firebaseConfig.js        conexión con Firebase
```

## Cómo ejecutarlo

Los pasos salen del código y de los manifiestos; no se volvieron a probar. Hacen falta Node.js y un proyecto de Firebase con autenticación por correo y las colecciones cargadas.

```bash
yarn install
yarn start
```

## Limitaciones

- El cuestionario suma 5 puntos por pregunta sin comparar la opción marcada con la respuesta correcta.
- El formulario de perfil no guarda los cambios, y el puntaje tampoco se almacena. La versión final resolvió ambas cosas y agregó los logros y el juego de hábitats.
- El contenido de las colecciones de Firestore no está en el repositorio.
- No hay pruebas automatizadas.

## Licencia

El repositorio no declara licencia.
