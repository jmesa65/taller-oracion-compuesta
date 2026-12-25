# Taller de la oración compuesta

Aplicación interactiva de un solo archivo HTML para que el alumnado de Bachillerato de personas adultas (Educación Permanente) analice la oración compuesta con andamiaje: modelos, pruebas, avisos de error frecuente, listas de comprobación y progreso guardado en el navegador.

Creada por Joaquín Mesa con ayuda de IA (nivel 4 del [MIAE](https://jjdeharo.github.io/miae/v2.1/es/#nivel-4) de Juan José de Haro).

## Recorrido

1. **Oración**: se elige del banco o se escribe una propia.
2. **Verbos**: localizar los predicados (formas no personales incluidas).
3. **Nexos**: marcar y clasificar los nexos, con las cuatro pruebas del «que» y la lista de comprobación.
4. **Delimitación**: marcar la matriz y los corchetes (subordinadas y miembros coordinados o yuxtapuestos), indicar dentro de qué está cada uno y ver las cajas anidadas.
5. **Conexión y clasificación**: una tarjeta por corchete. La conexión (coordinación, subordinación, yuxtaposición) se hereda de la clase del nexo; si es subordinación aparece su clasificación (sustantiva, de relativo, adverbial) con funciones y pruebas.
6. **Revisión final**: estado de las listas, reflexión, validación con el banco, informe descargable y sugerencia de contraste con el tutor de IA y con el profesor.

## Banco de oraciones

`banco_oraciones_anotado.csv` recoge las 83 oraciones del banco con su análisis anotado: oración con corchetes, clase y función de la subordinada en la matriz, función del nexo y prueba o nota. En las oraciones del banco la aplicación corrige y valida; en las propias solo guía, porque no puede afirmar que el análisis sea correcto.

## Criterios teóricos

- Tres conexiones: coordinación, subordinación y yuxtaposición. Las preposiciones no son nexos. Los marcadores discursivos (*es decir*, *o sea*, *por consiguiente*, *no obstante*…) no son nexos.
- La coordinación exige un nexo coordinante del inventario cerrado, en posición intermedia, sin función y entre miembros equifuncionales. La supresión no se usa como criterio.
- Relativas con antecedente: CN. Sin antecedente: libres y semilibres, con función de SN o de adverbio.
- Adverbiales internas: CC. Externas e ilativas: modificador oracional. Consecutivas y comparativas: complemento del grupo cuantificado.
- Las sustantivas de verbo conjugado no son atributo (copulativas inversas).
- Referencias: NGLE y GTG de la RAE y materiales del curso.

## Uso

Abre `index.html` en un navegador. Todo el trabajo se guarda en el propio navegador (`localStorage`). Puede publicarse con GitHub Pages o incrustarse en Moodle.

## Pruebas

Se ha comprobado con Chromium automatizado que las 83 oraciones del banco, resueltas con su análisis anotado, superan todos los pasos y la validación global sin errores de JavaScript.

## Licencia

GNU AGPL v3.
