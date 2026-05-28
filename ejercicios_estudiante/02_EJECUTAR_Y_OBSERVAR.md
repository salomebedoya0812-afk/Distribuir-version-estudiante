# Ejercicio 2 - Ejecutar y observar

## Objetivo

Ejecutar el script principal y observar las salidas generadas.

## Comandos

```bash
python src/diagnostico_entorno.py
```

```bash
python src/main.py
```

## Preguntas

1. ¿Qué mensaje mostró el diagnóstico?
    El diagnóstico mostró que el entorno estaba correctamente configurado. Verificó la versión de Python, el sistema operativo, las carpetas principales y el archivo produccion_finca.csv. Además, sugirió ejecutar el comando python src/main.py.

2. ¿Qué mensaje mostró el script principal al terminar?
    El script principal mostró que la validación fue completada sin errores y que los reportes, respaldos y dashboard fueron generados correctamente.

3. ¿Qué archivos nuevos se generaron?
    Se generaron los siguientes archivos:
        reporte_semanal_2026-05-28_14-48-18.txt
        resumen_semanal_2026-05-28_14-48-18.json
        respaldo_produccion_finca_2026-05-28_14-48-18.csv
        index.html del dashboard

4. ¿Dónde se guardó el reporte?
    El reporte se guardó en la carpeta:
        outputs/reportes

5. ¿Dónde se guardó el respaldo?
    El respaldo se guardó en la carpeta:
        outputs/respaldos

6. ¿Qué información aparece en el dashboard?
    En el dashboard aparece un resumen de la producción, incluyendo registros válidos, total de leche producida, promedio diario de leche, total de maíz y alertas detectadas.

## Evidencia

Toma capturas 

- ejecución_tomandos.png
- outputs_reportes.png
- outputs_respaldos.png
- outputs_dashboard_index.html.png
