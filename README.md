# cuentaRegresivaExpoArtcom

Cuenta regresiva para la **Expo Artcom – Impulso Creativo** de la Universidad de Montemorelos.

Es una página estática de un solo archivo ([index.html](index.html)), sin dependencias de build ni de jQuery.

## Diseño

- Fondo a pantalla completa (`Fondo_CR-100.jpg`).
- Fila superior: logo de Artcom (izquierda), logo de Expo Artcom (centro) y logo de Legado Cultural (derecha).
- Cuatro personajes (Artes, Comunicación, Arquitectura y Diseño) en las esquinas, a modo de fondo, detrás del contenido.
- Bloque central: logo de Impulso Creativo, cuenta regresiva y horarios.
- Responsivo: en pantallas de 900px o menos el contenido se apila (logos, personajes, bloque central, personajes).
- Animaciones con [animate.css](https://animate.style/) y tipografía Poppins (Google Fonts).

## Recursos

Las imágenes se cargan desde `https://expo.artcom.mx/wp-content/uploads/2026/11/`:

`Artcom_Logo.svg`, `ExpoArtcom_Logo.svg`, `ImpulsoCreativo_Logo.svg`, `Legado_Logo.svg`, `Artes.png`, `Comunicacion.png`, `Arquitectura.png`, `Disenio.png` y `Fondo_CR-100.jpg`.

## Actualizar la fecha y los horarios

- **Cuenta regresiva:** en el `<script>` al final de `index.html`, cambia la fecha en `new Date("2026-11-26T18:59:59-05:00")`. Al llegar a cero se queda en 0.
- **Horarios y fechas visibles:** edita el bloque `.horarios` en el HTML.

## Uso

Abre `index.html` en el navegador, o incrústalo (por ejemplo con un `iframe`) en el sitio de la expo.
