# Ejercicio 1 – Web Cache Deception

## Descripción
Analiza un escenario donde ciertas rutas terminan en caché de manera no intencionada. El objetivo es identificar qué elemento del flujo provoca el cacheo.

## Objetivo
Identificar la condición que hace que un recurso supuestamente privado se trate como público.

## Acceso al ejercicio
[Laboratorio](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-mapping)

## Pista
Observa qué sucede cuando se añade un sufijo de apariencia estática a rutas normalmente dinámicas.

## Writeup
El ejercicio busca que identifiques la relación entre la política de caché y la clasificación incorrecta del recurso. La respuesta correcta implica comprender cómo una ruta mal interpretada permite que el contenido se almacene como público.
