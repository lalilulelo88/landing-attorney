# Plan de SEO

Aquí el SEO más útil no está en el código: es local. Quien busca abogado laboral escribe cosas como "abogado laboral Santiago" o "despido injustificado abogado" y Google responde con el mapa de fichas de negocio antes que con las webs. Por eso, la primera prioridad está fuera del código.

## 1. Ficha de Google Business Profile (fuera del código, lo que más rinde)

- Hay que crear la ficha del estudio con nombre real, dirección o comuna, teléfono, horario y la categoría "Abogado laboral".
- Las reseñas reales de clientes deben quedar en esa ficha. Los testimonios de ejemplo nunca deben salir a producción (CLAUDE.md ya lo prohíbe).

## 2. Lo que cambiaría en `index.html`

- **`<title>` y description con ciudad:** por ejemplo, "Abogados Laborales en Santiago | Despido y finiquito – Evaluación gratis". Hoy no dicen dónde atienden.
- **`lang="es-CL"`, `<link rel="canonical">`, favicon y etiquetas Open Graph:** sirven para que el enlace se vea bien al compartirlo por WhatsApp, que es el canal de conversión.
- **JSON-LD `LegalService`:** nombre, teléfono, dirección, zona que atienden (`areaServed`) y horario. No agregar datos estructurados de FAQ ni de reseñas: Google ya no muestra FAQ como resultado enriquecido en este tipo de sitios, y marcar testimonios propios como reseñas viola sus políticas.
- **Servicios en HTML estático:** hoy las tarjetas se generan en JS desde `SERVICIOS`, justo el contenido con las palabras clave (despido injustificado, finiquito, autodespido). Google ejecuta JS, pero más lento y con menos fiabilidad. Esto contradice la regla actual de CLAUDE.md de "editar el array, no el HTML": decisión pendiente.
- **Encabezados:** el `<h1>` está bien, aunque conviene agregar "abogados laborales" en algún H2 visible.

## 3. Rendimiento

- El Play CDN de Tailwind compila los estilos en el navegador, así que la página carga lenta y puede verse sin estilos un instante. El propio Tailwind dice que no es para producción. Lo correcto sería compilar a un CSS estático con su CLI: un solo comando, sin agregar dependencias al sitio.

## 4. Cuando haya dominio

- `robots.txt`, `sitemap.xml` y dar de alta el sitio en Google Search Console.

## 5. Más adelante, si se quiere posicionar varios temas

- Hacer una página por servicio (`/despido-injustificado`, `/finiquito`). Una sola página difícilmente posiciona para muchas búsquedas distintas.

## Datos pendientes

Para aplicar el SEO local hacen falta el nombre real del estudio, la ciudad o comuna, la dirección y el dominio, que hoy son placeholders. Sin eso no se pueden llenar el título, el canonical ni el JSON-LD.

> No se midió el rendimiento real de la página (Lighthouse) ni se investigaron búsquedas concretas de palabras clave: las prioridades salen de cómo funcionan las búsquedas locales, no de datos de este sitio.
