# Atom-Dev — Objetivo de extracción bajo demanda

**Estado:** Objetivo declarado; contrato y realización pendientes.

## Objetivo

Incorporar al sistema oficial de gestión de proyectos de Atom-Dev una capacidad de extracción de información **bajo demanda**, dirigida a consumidores externos autorizados, con controles de frecuencia, volumen y consumo de recursos acordes al costo de cada operación.

La capacidad se orienta a la continuidad de Atom-Dev a largo plazo; no corresponde exclusivamente a un cliente, proyecto ni consumidor particular.

## Condiciones iniciales

- La extracción ocurre cuando la solicita un consumidor autorizado; **no** existe una frecuencia fija ni un proceso diario obligatorio.
- Deben existir controles contra consumo excesivo y abuso, considerando frecuencia, volumen y costo de las consultas. Una petición cada 30 minutos es un ejemplo de política posible, **no** un umbral acordado.
- Cuando se exceda un límite aplicable, la API debería responder mediante `429 Too Many Requests`, con información de reintento como `Retry-After` cuando corresponda.
- La aplicación web está publicada en Internet en `https://jira.atomdev.cl/`. Su accesibilidad pública no autoriza a exponer datos ni endpoints de extracción sin controles de acceso apropiados.
- La protección debe definirse antes de habilitar cualquier consulta sobre datos operacionales.

## Decisiones deliberadamente abiertas

Todavía **no** se determina:

- qué información debe extraerse;
- el esquema, formato, granularidad o paginación de la respuesta;
- la ruta, método HTTP o contrato del endpoint;
- cómo se autenticarán y autorizarán los consumidores;
- los límites específicos ni las unidades de cuota;
- si la extracción será completa, incremental u otra modalidad;
- si existirá un consumidor que programe consultas o almacene resultados.

## Restricciones de continuidad

- No confundir acceso al código fuente con autorización a consultar datos operacionales.
- No confundir el sitio web público con una API de datos pública.
- No introducir por anticipado una estructura de datos que condicione el análisis posterior.
- No implementar todavía exportaciones, credenciales, programadores ni rutas de consulta sin diseñar sus garantías.

## Verificación pendiente de despliegue

El 4 de diciembre de 2026 se intentó una consulta HTTP a `https://jira.atomdev.cl/`, pero el entorno de ejecución no pudo resolver el DNS; tampoco resolvió `github.com`. Por tanto, **no se pudo verificar la respuesta del despliegue desde ese entorno**. Esto no demuestra un fallo del sitio.

## Criterio para continuar

Determinar la información necesaria y su demanda esperada, caracterizar sus costos, definir contrato y autorización, establecer cuotas apropiadas, e implementar y verificar la extracción contra un entorno autorizado.

**Esta etapa documenta una intención; no constituye un endpoint funcional.**
