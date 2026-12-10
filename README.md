# Generador TET · Análisis de círculos

[![Temperamento: 3 a 72 divisiones](https://img.shields.io/badge/Temperamento-3_a_72_divisiones-BBAAFF)](#prueba-el-ejemplo)
[![Exportación: SVG](https://img.shields.io/badge/Exportaci%C3%B3n-SVG-5797FF)](#exportar-el-diagrama)
[![Demo: Abrir el generador](https://img.shields.io/badge/Demo-Abrir_el_generador-C5C8D4)](https://totopo27.github.io/generadorTETAnalisisCirculos/)

El generador dibuja un círculo con tantas divisiones como grados tenga el temperamento que elijas, entre 3 y 72 por octava. Las curvas azules unen los grados que intercambian posiciones al aplicar una inversión. Un punto rojo indica que ese grado queda en su sitio.

## ¿Qué notas quedan fijas?

[![Dos círculos de 12 divisiones exportados por el generador. Para la suma 0, hay puntos rojos en 0 y 6. Para la suma 1, seis parejas azules cubren los doce grados y no queda ningún punto fijo.](docs/que-notas-quedan-fijas.png)](docs/que-notas-quedan-fijas.png)

Fíjate en el 6, al pie de cada círculo. En el de la izquierda, la suma elegida es 0 y el 6 forma pareja consigo mismo: `6 + 6 = 12`, que en un círculo de doce grados equivale a volver al 0. Por eso hay un punto rojo en el 6. El otro está en el 0.

En el círculo de la derecha, la suma es 1. Ahora del 6 sale una curva que llega al 7: juntos suman 13, equivalente a 1 módulo 12. Aquí los doce grados forman seis parejas distintas. Ninguno queda fijo.

### Prueba el ejemplo

1. [Abre el generador](https://totopo27.github.io/generadorTETAnalisisCirculos/) y escribe **12** en **Divisiones (n-TET)**.
2. Elige **Página Múltiple**. En **Rango de Suma**, deja **Inicio** en **0** y pon **Fin** en **1**. Verás los dos círculos de la imagen.

### Exportar el diagrama

El botón **Descargar SVG Vectorial** guarda lo que tienes en pantalla: un círculo si trabajas en la vista individual o la página entera si comparas varias inversiones. Los dos círculos de la portada proceden de una sola página exportada.

## Ejecutar el generador en tu equipo

```bash
npm install
npm run dev
```

Abre la dirección que indique la terminal, normalmente http://localhost:5173.

## Compilar la versión de producción

```bash
npm run build
```

La compilación deja los archivos del sitio en `dist/`.
