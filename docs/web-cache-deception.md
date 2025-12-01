# Web Cache Deception

## ¿Qué es?

Concepto general de cómo un sistema de caché puede almacenar respuestas que deberían ser privadas si no se configuran correctamente.

## Ataques comunes

- Cacheo accidental de contenido sensible.
- Pérdida de separación entre usuarios debido a rutas mal definidas.
- Mal uso de sufijos "estáticos" en rutas dinámicas.

## Riesgos principales

- Filtración de información.
- Exposición no intencional a terceros.
- Comportamiento impredecible en CDN o reverse proxies.

## Conceptos clave
- Políticas de caché
- Headers principales (`Cache-Control`, `Vary`)
- Diferencia entre contenido estático y dinámico

## Ejercicios
Los ejercicios asociados están en:  
[Ejercicios Web Cache Deception](../ejercicios/web-cache-deception/)
