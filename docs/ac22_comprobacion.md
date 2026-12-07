# Documentación y Comprobación AC2.2 – Catálogo Adaptable con Bootstrap y Sass

## 1. Boceto previo para viewport estrecho (Mobile-First)

Antes de escribir el código se planteó la estructura en una única columna para pantallas estrechas (`320px` – `375px`):

```text
+-----------------------------------+
| Polideportivo Municipal 3 Cantos  |
| [Volver a Inicio] [Catálogo]      |
+-----------------------------------+
| Selección rápida de pistas (h1)   |
| Texto breve explicativo           |
+-----------------------------------+
| Instalaciones destacadas (h2)     |
| +-------------------------------+ |
| | [ Imagen fluida 100% ancho ]  | |
| | [Estado]                      | |
| | Nombre instalación (h3)       | |
| | Descripción breve             | |
| | Tarifa · Tipo                 | |
| | [ Acción / Nota ]             | |
| +-------------------------------+ |
| (Ficha 2, Ficha 3 y Ficha 4 en    |
|  disposición vertical)            |
+-----------------------------------+
| (c) 2026 Polideportivo Tres Cantos|
+-----------------------------------+
```

## 2. Evolución del diseño según el espacio disponible (RA2)
Viewport estrecho (`< 768px`, probado a `320px` y `375px`): Rejilla de 1 columna (`row-cols-1`) y cabecera apilada (`flex-column`), asegurando lectura cómoda sin recortes ni desplazamiento horizontal.

Viewport medio (`≥ 768px`, probado a `768px`): La cabecera pasa a fila (`flex-md-row`), la rejilla se organiza en 2 columnas (`row-cols-md-2`) y mediante `@media (min-width: 768px)` en Sass se amplía ligeramente la tipografía de cabecera y el relleno interno de las tarjetas.

Viewport amplio (`≥ 992px`, probado a `1280px`): Las 4 tarjetas se distribuyen en 4 columnas (`row-cols-lg-4`) dentro de `.container` con altura igualada (`h-100`) y botones alineados al pie (`mt-auto`).

## 3. Ampliación con Sass (`scss/ac22.scss` -> `css/ac22.css`)
Variables (`$color-cabecera`, `$color-primario`, `$color-primario-oscuro`, `$radio-borde`, `$espacio-base`): Centralizan la identidad visual de AC2.1 en múltiples reglas.

Anidamiento (`.ficha-instalacion`): Agrupa `:hover`, `.card-title`, `.dato-tarifa` y `.nota-sin-accion` en un único nivel de profundidad.

Mixin parametrizado (`@mixin estilo-estado($fondo, $texto, $borde)`): Reutilizado en `.estado-disponible` y `.estado-demanda` manteniendo contraste WCAG AA/AAA.

## 4. Comprobaciones de Accesibilidad (RA5) y Usabilidad (RA6)
Anchos verificados: `320px`, `375px`, `576px` (intermedio), `768px` y `1280px` sin scroll horizontal ni solapamientos.

Jerarquía y alternativas: Orden lógico `h1` → `h2` → `h3` y atributos `alt` descriptivos en las 4 fotografías.

Teclado y contraste: Recorrido completo con `Tab` verificando contorno de foco visible (`3px solid #8a3600`) y contraste suficiente en botones (`#0056b3` sobre blanco) y etiquetas de estado.

Prueba con compañera (Piera): Navegación autónoma entre `index.html` y `catalogo-adaptable.html`, identificación rápida de tarifas, disponibilidad y diferencia clara entre fichas con reserva online y la pista de tenis presencial.

> [!TIP]
> ## 5. Capturas de verificación
>
> * **Vista estrecha (`320px` y `375px`):** [`ac22_320.png`](ac22_320.png) / [`ac22_375.png`](ac22_375.png)
> * **Vista intermedia (`768px`):** [`ac22_768.png`](ac22_768.png)
> * **Vista escritorio (`1280px`):** [`ac22_1280.png`](ac22_1280.png)