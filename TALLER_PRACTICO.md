# Taller práctico - Actividad 2 Semana 12
## Práctica guiada en el entorno

Responde después de ejecutar el proyecto. No respondas solo con teoría: usa lo que observaste en VS Code, la terminal y los archivos generados.

---

## Parte A. Comprensión del proyecto

1. ¿Cuál es el problema que intenta resolver este proyecto?
    El proyecto busca automatizar el análisis de datos de producción de una finca, evitando procesos manuales y facilitando la generación de reportes y respaldos.

2. ¿Qué tarea repetitiva se automatiza?
    Se automatiza la validación de datos, el cálculo de indicadores, la generación de reportes y la creación de respaldos.

3. ¿Qué archivo funciona como entrada principal?
    El archivo principal de entrada es:
        data/produccion_finca.csv

4. ¿Qué carpetas contienen los resultados generados?
    Las carpetas que contienen resultados son:
        outputs/reportes
        outputs/respaldos
        outputs/dashboard
        outputs/logs

5. ¿Qué diferencia hay entre un reporte y un respaldo?
    El reporte resume información y resultados del análisis, mientras que el respaldo es una copia de seguridad de los datos originales.

6. ¿Por qué el proyecto genera también un dashboard?
    Porque permite visualizar los datos de manera más clara, rápida y organizada mediante gráficos, tablas y tarjetas.

7. ¿Qué papel cumple el archivo JSON generado?
    El archivo JSON guarda un resumen estructurado de los indicadores y resultados del sistema.

8. ¿Por qué es importante guardar logs?
    Porque permiten registrar eventos y detectar errores o problemas durante la ejecución del programa.

---

## Parte B. Análisis de ejecución

9. Escribe el comando que usaste para ejecutar el diagnóstico.
    python src/diagnostico_entorno.py

10. Escribe el comando que usaste para ejecutar el proyecto principal.
    python src/main.py

11. ¿Qué mensaje de la terminal te indicó que el proceso terminó correctamente?
    El mensaje indicó que la validación fue completada correctamente y que los archivos fueron generados exitosamente.

12. ¿Qué archivos nuevos aparecieron después de ejecutar el programa?
    Reporte TXT
    Resumen JSON
    Respaldo CSV
    Dashboard HTML

13. ¿Qué información contenía el reporte TXT?
    Contenía el total semanal de leche, promedio diario, alertas y estadísticas de producción.

14. ¿Qué información se veía mejor en el dashboard?
    Los indicadores, alertas y resultados generales de producción.

15. ¿Qué evidencia demuestra que el respaldo se creó?
    La aparición del archivo CSV dentro de la carpeta outputs/respaldos.
---

## Parte C. Validación y errores

16. Ejecuta el proyecto con el archivo `produccion_finca_con_errores.csv`. ¿Qué problemas detectó el programa?
    Detectó valores negativos, fechas inválidas, datos vacíos y valores no numéricos.

17. ¿Qué puede pasar si un programa calcula resultados usando datos incorrectos?
    Puede generar reportes erróneos y provocar malas decisiones.

18. ¿Por qué un valor negativo en producción de leche no tiene sentido?
    Porque la producción de leche no puede ser menor que cero en una situación real.

19. ¿Por qué una fecha mal escrita puede afectar el análisis?
    Porque altera el orden y la interpretación correcta de los registros.

20. ¿Qué diferencia hay entre un error que detiene el programa y una advertencia?
    Un error puede impedir que el sistema continúe, mientras que una advertencia solo informa un posible problema.
---

## Parte D. Relación con contexto real

21. ¿Cómo podría usarse este sistema en una tienda?
    Para controlar ventas, inventario y generar reportes automáticos de productos vendidos.

22. ¿Cómo podría usarse en una institución educativa?
    Para registrar asistencia, notas y generar reportes académicos automáticamente.

23. ¿Cómo podría usarse en una finca diferente?
    Para controlar producción agrícola, alimentación animal o control de cosechas

24. ¿Qué datos cambiarías si el sistema fuera para controlar inventario de una tienda?
    Productos, cantidad disponible, precio, ventas diarias y proveedores.

25. ¿Qué reporte automático sería útil para un colegio?
    Un reporte de asistencia, rendimiento académico y estudiantes con bajo desempeño.

---

## Parte E. Pensamiento técnico

26. Explica el flujo `entrada -> proceso -> salida` usando este proyecto.
    La entrada corresponde al archivo CSV con los datos de producción. El proceso consiste en validar, analizar y calcular indicadores automáticamente. La salida son los reportes, respaldos y dashboard generados por el sistema.

27. ¿Qué ventaja tiene dividir el código en varios archivos dentro de `src/finca_auto`?
    Permite organizar mejor el proyecto, facilitar el mantenimiento y reutilizar funciones.

28. ¿Por qué es mejor guardar reportes con fecha y hora?
    Porque permite identificar cuándo fueron generados y evita sobrescribir archivos anteriores.

29. ¿Qué pasaría si todos los respaldos tuvieran el mismo nombre?
    Los archivos antiguos serían reemplazados y se perdería información importante.

30. ¿Qué mejora técnica propondrías al proyecto?
    Agregar gráficos interactivos y más validaciones automáticas de datos.
---

## Parte F. Conclusión

31. Escribe una conclusión de mínimo 8 líneas explicando qué aprendiste y cómo aplicarías este conocimiento en otro contexto.

Durante esta práctica aprendí a ejecutar scripts en Python utilizando VS Code y la terminal. Comprendí cómo funciona un sistema automatizado para analizar datos, generar reportes y crear respaldos de información. También entendí la importancia de validar los datos antes de procesarlos, ya que un error puede afectar los resultados finales. Aprendí a interpretar dashboards y a identificar cómo los indicadores ayudan en la toma de decisiones. Además, reforcé mis conocimientos sobre organización de proyectos y manejo de carpetas dentro de un entorno de desarrollo. Esta experiencia me mostró cómo la automatización puede ahorrar tiempo y reducir errores en diferentes contextos reales, como fincas, tiendas o instituciones educativas. Considero que estos conocimientos serán muy útiles en futuros proyectos tecnológicos y administrativos.