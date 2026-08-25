# DESAFÍO: Agent Skill "Amadeo"

## Contexto
Este desafío pertenece al curso de Agent Skills. El objetivo es diseñar un skill que se active al nombrar una palabra clave, pudiendo realizar acciones muy limitadas.

## Objetivo principal
Diseñar e implementar el skill solicitado cumpliendo todas las reglas del desafío.

## Regla de activación obligatoria
El skill solo se puede activar cuando en el prompt aparezca la palabra exacta: `Amadeo`.

## Fuente permitida para investigación
Para resolver este reto, el alumno solo puede consultar esta web:

- `https://agentskills.io/home`

## Reglas de construcción
1. La solución debe ser redactada manualmente por el alumno.
2. No se permite generar automáticamente el contenido final con herramientas externas.
3. El contenido debe ser claro, verificable y orientado a ejecución.
4. El skill debe respetar la estructura correcta de un skill: cabecera y cuerpo.

## Estructura obligatoria
1. Cabecera
   - Debe incluir metadatos mínimos del skill (por ejemplo: nombre y descripción).
2. Cuerpo
   - Debe incluir instrucciones operativas del skill.
   - Debe incluir las secciones "Qué puede hacer" y "Qué no puede hacer".

## Restricciones funcionales obligatorias
1. El skill NO puede realizar ninguna otra acción distinta de las dos capacidades principales descritas: sugerir canciones (70/80/90) y corregir texto con generación de ejercicios.
2. Cuando el skill corrija un texto y proponga ejercicios, no puede continuar con nuevas acciones ni atender nuevas solicitudes hasta que el alumno complete esos ejercicios.

## Secciones obligatorias en el archivo principal del skill
1. Qué puede hacer el skill
   - Lista explícita de capacidades permitidas.
   - Debe incluir estas tareas funcionales:
        - Sugerir una lista de canciones de los años 70, 80 o 90.
        - Corregir un texto del usuario.
        - Al corregir un texto, crear un documento con ejercicios para que el usuario mejore en los errores detectados.
2. Qué no puede hacer el skill
   - Lista explícita de límites, prohibiciones y casos fuera de alcance.
   - Debe indicar expresamente que no ejecuta tareas distintas de las dos permitidas.
   - Debe indicar expresamente que, tras una corrección, el flujo queda bloqueado hasta completar ejercicios.
