# Ejercicio 4 - Modificar datos y comparar resultados

## Objetivo

Observar cómo los cambios en los datos de entrada afectan los resultados.

## Instrucciones

1. Abre `data/produccion_finca.csv`.
2. Cambia un valor de `leche_litros`.
3. Guarda el archivo.
4. Ejecuta:

```bash
python src/main.py
```

5. Compara el nuevo reporte con el anterior.

## Preguntas

1. ¿Qué dato modificaste?
    Modifiqué el valor de leche_litros en el archivo produccion_finca.csv.

2. ¿Cuál era el valor anterior?
    El valor anterior era 25.0 litros.

3. ¿Cuál fue el nuevo valor?
    El nuevo valor fue 40.0 litros.

4. ¿Qué cambió en el reporte?
    Cambió el total de leche producida y el promedio diario de leche.
        El total pasó a 184.5 litros y el promedio diario a 26.36 litros.

5. ¿Por qué cambió?
    Cambió porque el sistema volvió a calcular los resultados utilizando el nuevo dato ingresado en el archivo CSV.

6. ¿Qué demuestra esto sobre entrada y salida?
    Esto demuestra que la salida del programa depende directamente de los datos de entrada. Cuando se modifica un dato, los reportes y resultados también cambian automáticamente.


Comparación observada
Antes del cambio
Total leche: 169.5 litros
Promedio diario: 24.21 litros
Después del cambio
Total leche: 184.5 litros
Promedio diario: 26.36 litros
Conclusión breve

El ejercicio demuestra cómo un pequeño cambio en los datos de entrada puede modificar los resultados finales del sistema. Esto evidencia la importancia de ingresar información correcta y actualizada para obtener reportes confiables.