# Generador TET · Análisis de círculos

[![Temperamento: 3 a 72 divisiones](https://img.shields.io/badge/Temperamento-3_a_72_divisiones-BBAAFF)](#prueba-el-ejemplo)
[![Exportación: SVG](https://img.shields.io/badge/Exportaci%C3%B3n-SVG-5797FF)](#exportar-el-diagrama)
[![Demo: Abrir el generador](https://img.shields.io/badge/Demo-Abrir_el_generador-C5C8D4)](https://totopo27.github.io/generadorTETAnalisisCirculos/)

Explora la simetría de una inversión musical: elige cuántos grados iguales tiene la octava y observa qué grados intercambian posiciones y cuáles permanecen fijos. Puedes estudiar un solo círculo o comparar varias inversiones en una página.

## ¿Qué notas quedan fijas?

[![Dos círculos de 12 divisiones exportados por el generador. Para la suma 0, hay puntos rojos en 0 y 6. Para la suma 1, seis parejas azules cubren los doce grados y no queda ningún punto fijo.](docs/que-notas-quedan-fijas.png)](docs/que-notas-quedan-fijas.png)

Sigue el **grado 0** en ambos mapas. A la izquierda, con **suma 0**, vuelve a sí mismo; al grado 6 le ocurre lo mismo, porque `6 + 6 = 12`, equivalente a 0 módulo 12. A la derecha, con **suma 1**, el 0 se empareja con el 1 y el 6 con el 7. Ya no queda ningún grado fijo.

### Prueba el ejemplo

1. [Abre el generador](https://totopo27.github.io/generadorTETAnalisisCirculos/) y cambia **Divisiones (n-TET)** a **12**.
2. Elige **Página Múltiple**. En **Rango de Suma**, pon **Inicio = 0** y **Fin = 1**.
3. Compara las curvas azules (parejas) y los puntos rojos (grados fijos). Para explorar otro temperamento, cambia solo el número de divisiones: admite valores de **3 a 72**.

### Exportar el diagrama

Pulsa **Descargar SVG Vectorial** para guardar la vista actual. La portada muestra dos detalles de la misma página SVG exportada por la aplicación.

## 🚀 Ejecución local

```bash
npm install
npm run dev
```

Luego abre en tu navegador:  
👉 http://localhost:5173

---

## 🧱 Compilar versión de producción

```bash
npm run build
```

Los archivos finales se guardan en la carpeta `dist/`.

---
