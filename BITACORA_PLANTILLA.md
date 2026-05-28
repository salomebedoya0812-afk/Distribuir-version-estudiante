# Bitácora técnica - Semana 12
## Scripts, respaldos y reportes

## 1. Datos generales

- Nombre del estudiante: Salomé Bedoya Arenas
- Grupo: Jornada noche
- Fecha: 28/05/2026
- Modalidad: Individual 


---

## 2. Objetivo de la práctica

Escribe con tus propias palabras cuál fue el objetivo de esta actividad.

Respuesta: El objetivo de esta actividad fue aprender a ejecutar scripts en Python utilizando VS Code, analizar reportes automáticos, crear respaldos de información y comprender cómo la automatización ayuda a procesar datos de manera más rápida, organizada y segura.

---

## 3. Contexto del problema

Explica brevemente cuál era el problema de la finca y por qué se necesitaba automatizar el proceso.

Respuesta: La finca necesitaba automatizar el proceso de análisis de producción porque realizar los cálculos manualmente tomaba tiempo y podía generar errores. Además, era importante crear respaldos automáticos y reportes que ayudaran a tomar decisiones sobre la producción de leche y el manejo de recursos.

---

## 4. Exploración del proyecto

### 4.1 Carpetas identificadas

Carpeta	Función
data	Contiene los archivos de datos CSV utilizados por el sistema.
src	Contiene el código fuente y scripts principales del proyecto.
docs	Contiene documentación e información del proyecto.
outputs/reportes	Guarda los reportes generados automáticamente.
outputs/respaldos	Guarda las copias de seguridad de los archivos CSV.
outputs/logs	Guarda registros y eventos del sistema.
outputs/dashboard	Guarda el dashboard visual en HTML.

### 4.2 Captura del proyecto abierto en VS Code

evidencia_explorador_abierto.png

---

## 5. Ejecución del diagnóstico

Comando utilizado:

python src/diagnostico_entorno.py

Resultado observado: El sistema verificó correctamente la versión de Python, el sistema operativo, las carpetas principales y el archivo de datos. También indicó el comando sugerido para continuar.

Captura: ejecucion_comandos.png

---

## 6. Ejecución del script principal

Comando utilizado:

python src/main.py

Mensajes observados en la terminal: El sistema validó los datos correctamente y generó reportes, respaldos y el dashboard HTML automáticamente.

Archivos generados:

Archivo	Ubicación	Para qué sirve
reporte_semanal_2026-05-28_15-04-58.txt	outputs/reportes	Guarda el reporte semanal en texto.
resumen_semanal_2026-05-28_15-04-58.json	outputs/reportes	Guarda un resumen estructurado de los datos.
respaldo_produccion_finca_2026-05-28_15-04-58.csv	outputs/respaldos	Guarda una copia de seguridad de los datos.

Captura de la terminal: ejecucion_comandos.png

---

## 7. Análisis del reporte

Nombre del reporte generado: reporte_semanal_2026-05-28_15-04-58.txt

Ubicación: outputs/reportes

Responde:

1. ¿Cuál fue el total semanal de leche?
    184.5 litros.

2. ¿Cuál fue el promedio diario de leche?
    26.36 litros.

3. ¿Qué día tuvo mayor producción?
    El día con mayor producción fue el que tenía el valor modificado de leche.

4. ¿Qué día tuvo menor producción?
    El día con menor producción fue el registro con menos litros reportados.

5. ¿Qué alertas aparecieron?
    Se detectó una alerta en el sistema.

6. ¿Qué decisión podría tomar la finca con ese reporte?
    La finca podría planificar mejor la alimentación, controlar la producción y detectar posibles problemas en el rendimiento.

Captura del reporte: outputs_reportes.png

---

## 8. Análisis del respaldo

Nombre del respaldo generado: respaldo_produccion_finca_2026-05-28_15-04-58.csv

Ubicación: outputs/respaldos

Responde:

1. ¿Qué archivo fue respaldado?
    El archivo produccion_finca.csv.

2. ¿Por qué el respaldo incluye fecha y hora?
    Porque permite identificar cuándo fue creado y evita sobrescribir respaldos anteriores.

3. ¿Qué riesgo se reduce al crear respaldos?
    Se reduce el riesgo de pérdida de información importante.

Captura del respaldo: outputs_respaldos.png

---

## 9. Dashboard visual

Archivo abierto:

outputs/dashboard/index.html

Responde:

1. ¿Qué información se entiende mejor en el dashboard?
    Los totales, promedios y alertas del sistema.

2. ¿Qué ventaja tiene presentar resultados visualmente?
    Facilita la interpretación rápida de los datos y mejora la toma de decisiones

3. ¿Qué mejorarías del dashboard?
    Agregaría más colores, gráficos y tarjetas visuales para organizar mejor la información.

Captura del dashboard: outputs_dashboard_index.thml.png

---

## 10. Caso con errores

Comando utilizado:

python src/main.py --data data/produccion_finca_con_errores.csv

Errores o advertencias observadas:

Fila	Problema encontrado	Por qué afecta el resultado
3	leche_litros negativo	Genera cálculos incorrectos.
4	Fecha inválida	Puede alterar el orden de los registros.
5	leche_litros no numérico	Impide realizar operaciones matemáticas.
6	alimento_kg vacío	Información incompleta.
7	responsable vacío	No permite identificar al encargado.

Conclusión del análisis de errores: Los errores en los datos afectan directamente los resultados y pueden provocar decisiones equivocadas. Por eso es importante validar la información antes de generar reportes automáticos.

---

## 11. Modificación de datos

Dato modificado: leche_litros

Antes: 25.0 litros

Después: 40.0 litros

¿Qué cambió en el reporte?
Cambió el total semanal de leche y el promedio

¿Por qué cambió?
Porque el sistema recalculó automáticamente los resultados usando el nuevo dato ingresado
---

## 12. Reto de mejora

Describe la mejora que propusiste: Propuse mejorar visualmente el dashboard agregando colores, tarjetas y mejor organización de datos.

Explica por qué sería útil: Porque facilitaría la lectura rápida de la información y permitiría identificar alertas más fácilmente.

Indica qué archivo modificaste o qué idea planteaste: La idea se aplicaría al archivo del dashboard HTML.

---

## 13. Conclusión personal

Escribe una conclusión de mínimo 8 líneas donde expliques qué aprendiste sobre:

- Scripts.
- Automatización.
- Respaldos.
- Reportes.
- Validación de datos.
- Uso de VS Code.
- Aplicación en la vida real.

Conclusión: Durante esta práctica aprendí cómo funcionan los scripts en Python y cómo pueden automatizar tareas que normalmente se harían manualmente. Comprendí la importancia de utilizar respaldos para proteger la información y evitar pérdidas de datos importantes. También aprendí a generar reportes automáticos y a interpretar resultados utilizando dashboards visuales. La validación de datos me permitió entender que un error pequeño puede afectar todos los cálculos y generar decisiones incorrectas. Además, mejoré mis habilidades utilizando VS Code, ejecutando comandos en la terminal y explorando la estructura de un proyecto real. Esta actividad me ayudó a entender cómo la automatización puede aplicarse en situaciones reales como una finca, mejorando la organización, el control y la toma de decisiones.
