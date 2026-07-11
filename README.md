[README (5).md](https://github.com/user-attachments/files/29930005/README.5.md)
# Percha — ¿Qué me pongo hoy?

**Percha** es una aplicación web que arma una propuesta de outfit diaria cruzando tres datos: el clima real de tu ciudad, tu agenda del día y las prendas disponibles en tu guardarropa. También te ayuda a armar la valija cuando vas de viaje.

Trabajo Final Integrador — Diplomatura en IA Aplicada a Entornos Digitales de Gestión, FCE-UBA, Cohorte 2026.

🔗 **Demo en vivo:** https://natusander-art.github.io/percha/

## Elegí este tema porque…

Elegí este tema porque quería resolver un problema cotidiano que viven muchas mujeres: tener el placard lleno de ropa y aun así, cada mañana, no saber qué ponerse. No es falta de opciones, es falta de un criterio rápido que cruce lo que tenés, el clima del día y los planes que tenés que cumplir. Percha busca ser ese criterio: una segunda opinión que decide por vos en segundos, para que esa decisión deje de robarte tiempo y energía todas las mañanas.

## Qué hace

- **Clima de hoy**: consulta la API de Open-Meteo (por ciudad o geolocalización) y trae temperatura y probabilidad de lluvia en tiempo real.
- **Agenda del día**: permite cargar tus planes (casual, semi-formal, formal, deportivo) para ajustar la formalidad del outfit sugerido.
- **Guardarropa**: catálogo editable de prendas (torso, piernas, abrigo, calzado) y accesorios (carteras, cinturones), cada uno con nivel de abrigo, formalidad y si es impermeable.
- **Armar outfit de hoy**: combina clima + agenda + guardarropa con un algoritmo simple de scoring (nivel de abrigo requerido, formalidad compatible, prioridad a impermeables si hay lluvia) y devuelve una propuesta con la razón de cada elección.
- **Preparar un viaje**: dado un destino, cantidad de días y tipo de viaje (negocios/vacaciones), consulta el pronóstico extendido del destino y arma una lista de qué llevar.

## Cómo se usa

1. Entrá a la [demo](https://natusander-art.github.io/percha/) (o abrí `index.html` en tu navegador).
2. Buscá el clima de tu ciudad o usá tu ubicación.
3. Cargá tus planes del día (opcional).
4. Agregá o editá las prendas de tu guardarropa y tus accesorios.
5. Tocá **"Armar outfit de hoy"** para ver la propuesta.
6. Para un viaje, completá destino, días y tipo en la sección correspondiente.

## Herramientas de IA generativa utilizadas

- **Claude (Anthropic)** — generación y diseño iterativo de la aplicación completa: estructura HTML, lógica JavaScript del algoritmo de recomendación, y diseño visual (sistema de diseño, paleta de color, tipografía).
- **Open-Meteo API** — no es IA generativa, pero es la fuente de datos climáticos reales que consume la app (geocodificación + pronóstico).

## Estructura del repositorio

```
percha/
├── index.html      # Aplicación completa (HTML + CSS + JS en un solo archivo)
└── README.md        # Este archivo
```

## Evolución del proyecto

El historial de commits documenta el proceso: desde la primera versión funcional hasta el rediseño visual hacia una identidad más sofisticada (tipografía editorial, paleta vino/rosa/dorado, mayor jerarquía para el nombre "Percha").

## Informe

El informe completo (introducción, marco conceptual, metodología, resultados, análisis crítico AIBPS y conclusiones) se entrega por separado en PDF, como exige la consigna.
