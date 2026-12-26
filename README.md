# Taller de la oración compuesta

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25662466.svg)](https://doi.org/10.5281/zenodo.25662466)

Aplicación interactiva de un solo archivo HTML para que el alumnado de Bachillerato analice la oración compuesta con andamiaje: modelos, pruebas, avisos de error frecuente, listas de comprobación y progreso guardado en el navegador.

Creada por Joaquín Mesa con ayuda de IA (nivel 4 del [MIAE](https://jjdeharo.github.io/miae/v2.1/es/#nivel-4) de Juan José de Haro).

## Recorrido

1. **Oración**: se elige del banco o se escribe una propia.
2. **Verbos**: localizar los predicados (formas no personales incluidas).
3. **Nexos**: marcar y clasificar los nexos, con cuatro pruebas del «que» y la lista de comprobación.
4. **Delimitación**: marcar la matriz y los corchetes (subordinadas y miembros coordinados o yuxtapuestos), indicar dentro de qué está cada uno y ver las cajas anidadas.
5. **Conexión y clasificación**: una tarjeta por corchete. La conexión (coordinación, subordinación, yuxtaposición) se hereda de la clase del nexo; si es subordinación aparece su clasificación (sustantiva, de relativo, adverbial) con funciones y pruebas.
6. **Revisión final**: estado de las listas, reflexión, validación con el banco, informe descargable y sugerencia de contraste con el tutor de IA y con el profesor.

## Banco de oraciones

`banco_oraciones_anotado.csv` recoge las 85 oraciones del banco con su análisis anotado: oración con corchetes, clase y función de la subordinada en la matriz, función del nexo y prueba o nota.

La aplicación solo responde de las oraciones de su banco: en ellas corrige y valida. En una oración propia no es autónoma: guía el análisis y comprueba su coherencia, pero no puede afirmar que sea correcto. Ese análisis debe contrastarse con fuentes externas: el tutor de IA y/o el profesor.

## Criterios teóricos

- Tres conexiones: coordinación, subordinación y yuxtaposición. Las preposiciones no son nexos. Los marcadores discursivos (*es decir*, *o sea*, *por consiguiente*, *no obstante*…) no son nexos.
- La coordinación exige un nexo coordinante del inventario cerrado, en posición intermedia, sin función y entre miembros equifuncionales. El inventario incluye conjunciones (*y*, *e*, *ni*, *o*, *u*, *pero*, *mas*, *sino (que)*), locuciones (*o bien*, *así como*) y correlativos (*ni… ni*, *o… o*, *ya… ya*, *bien… bien*, *tanto… como*, *no solo… sino (que) también*, entre otros).
- Los nexos subordinantes forman una clase abierta: conjunciones (*que*, *si*, *aunque*) y locuciones conjuntivas (*siempre que*, *de modo que*, *visto que*, *en cuanto*).
- Relativas con antecedente: CN. Sin antecedente: libres y semilibres, con función de SN o de S. Adverbial.
- Adverbiales internas: CC. Externas e ilativas: modificador oracional. Consecutivas y comparativas: complemento del grupo cuantificado.
- Las sustantivas de verbo conjugado no son atributo (copulativas inversas).
- Referencias: NGLE y GTG de la RAE.

## Uso

Aplicación publicada: <https://jmesa65.github.io/taller-oracion-compuesta/>. También puedes abrir `index.html` en un navegador. Todo el trabajo se guarda en el propio navegador (`localStorage`). Puede publicarse con GitHub Pages o incrustarse en Moodle.

El tutor de IA es independiente de la aplicación: la aplicación no usa IA y solo ayuda a preparar la petición que el alumno puede llevarle.

## Pruebas

Se ha comprobado con Chromium automatizado que las 85 oraciones del banco, resueltas con su análisis anotado, superan todos los pasos y la validación global sin errores de JavaScript.

## Licencia

GNU AGPL v3.
