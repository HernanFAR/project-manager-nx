# Atom-Dev — Extracción diaria de información

**Estado:** Objetivo declarado; contrato y realización pendientes.

## Objetivo

Incorporar al sistema de gestión de proyectos oficial de Atom-Dev un endpoint que permita extraer, una vez al día, la información necesaria para su utilización por consumidores externos autorizados.

El objetivo está planteado para la continuidad de Atom-Dev a largo plazo, no únicamente para un proyecto o cliente particular.

## Alcance de esta primera propuesta

Esta propuesta registra exclusivamente la necesidad y la frecuencia esperada de extracción.

Todavía **no** se determina:

- qué información debe extraerse;
- el esquema, formato o granularidad de la respuesta;
- la ruta, método HTTP o mecanismo de acceso del endpoint;
- cómo se autorizará a los consumidores;
- quién ejecutará la extracción diaria ni dónde se almacenarán los resultados;
- si la extracción será completa, incremental u otra modalidad.

## Restricciones de continuidad

- No confundir acceso al repositorio con autorización para consultar datos operacionales.
- No publicar información sin determinar primero su alcance y autorización.
- No introducir por anticipado una estructura de datos que pueda condicionar el análisis posterior.
- No implementar todavía tareas programadas, credenciales ni exportaciones.

## Criterio para continuar

Cuando se acuerde la información que debe obtenerse, diseñar el contrato del endpoint y su autorización; posteriormente implementar, probar y verificar la extracción diaria contra un entorno autorizado.

**Esta primera etapa no constituye una implementación funcional del endpoint.**
