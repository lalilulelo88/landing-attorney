# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Landing page estática de una página (en español, Chile) para un estudio de abogados laborales. Objetivo único de conversión: que el visitante escriba por WhatsApp.

## Comandos

No hay build, dependencias, lint ni tests. Se abre `index.html` directo en el navegador, o se sirve con cualquier servidor estático (p. ej. `npx serve .` o `python -m http.server`).

## Arquitectura

Casi todo vive en `index.html`. `quienes-somos.html` es la página "Quiénes somos" (enlazada desde el menú): copia el mismo `<head>`, header y footer, así que un cambio en ellos debe hacerse en ambos archivos, igual que `WA_NUMBER`, que está duplicado.

- **Estilos:** Tailwind por Play CDN (`cdn.tailwindcss.com/3.4.16`) con los tokens de color y fuentes definidos en el `tailwind.config` inline del `<head>` (`primary`, `deep`, `accent`, `gold`, `wa`, etc.). Usa esos nombres, no hex sueltos. El poco CSS a mano (gradiente `.hero`, animación `.pulse`, foco, `prefers-reduced-motion`) está en el `<style>` del `<head>`.
- **Enlaces de WhatsApp:** cualquier `<a data-wa href="#">` recibe su `href` de `wa.me` desde el script al final del body. El número está en `WA_NUMBER` (hoy es un placeholder, `56900000000`); se cambia en un solo lugar.
- **Servicios:** las tarjetas de `#servicios-lista` se generan en JS desde el objeto `SERVICIOS` (clave = especialización del selector `#area`, valor = array de servicios); cada una abre WhatsApp con un mensaje prellenado con el área y el caso. Para agregar o quitar áreas o servicios, edita el objeto, no el HTML.

## Sistema de diseño

`design-system/landing-attorney/MASTER.md` es la fuente de verdad de paleta (verde de autoridad `#00563B`/`#013220` + dorado/ámbar de confianza; los botones de WhatsApp van en `#25D366` con texto `deep`, nunca blanco), tipografía (EB Garamond para títulos, Lato para texto), espaciado, specs de componentes, antipatrones y la checklist previa a entregar. Si existe `design-system/pages/<pagina>.md`, sus reglas reemplazan a las de MASTER.

Reglas del MASTER que se rompen con facilidad: nada de emojis como iconos (solo SVG), foco visible, contraste 4.5:1, objetivos táctiles de 44px o más, transiciones de 150–300 ms, respetar `prefers-reduced-motion`, y probar en 375/768/1024/1440 px sin scroll horizontal.

## Contenido provisional

Antes de publicar hay que reemplazar el número de WhatsApp, los testimonios (marcados `[Testimonio de ejemplo]`) y las cifras del hero (+1.200, +90 %, 15 años) y todo lo que esté entre [corchetes] en `quienes-somos.html` (los 5 compromisos deben ser promesas que el estudio cumpla de verdad). Los testimonios y las cifras falsas no deben salir a producción.
