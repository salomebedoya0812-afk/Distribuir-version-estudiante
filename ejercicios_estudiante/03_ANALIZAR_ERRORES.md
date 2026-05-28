# Ejercicio 3 - Analizar errores

## Objetivo

Comprender la importancia de validar datos antes de generar reportes.

## Comando

```bash
python src/main.py --data data/produccion_finca_con_errores.csv
```

## Preguntas

1. ¿Qué errores o advertencias se detectaron?
    Se detectaron los siguientes problemas de validación:
        Fila 3: leche_litros → No puede ser negativo.
        Fila 4: fecha → Formato inválido. Usa YYYY-MM-DD.
        Fila 5: leche_litros → Debe ser numérico.
        Fila 6: alimento_kg → El valor está vacío.
        Fila 7: responsable → El responsable está vacío.

2. ¿Qué fila tuvo problemas?
    Las filas con problemas fueron:
        Fila 3
        Fila 4
        Fila 5
        Fila 6
        Fila 7

3. ¿Qué campo estaba incorrecto?
    Los campos incorrectos fueron:
        leche_litros
        fecha
        alimento_kg
        responsable

4. ¿El programa continuó o se detuvo?
    El programa continuó ejecutándose, pero mostró las advertencias de validación y solo procesó los registros válidos.

5. ¿Por qué no se deben ignorar los datos incorrectos?
    No se deben ignorar los datos incorrectos porque pueden generar reportes falsos, afectar cálculos importantes y provocar malas decisiones en la administración de la finca.

## Análisis

Un dato incorrecto puede afectar decisiones reales en una finca porque los registros sirven para controlar la producción y los recursos. Por ejemplo, si se registra una cantidad negativa de leche o un valor vacío en el alimento suministrado, el administrador podría interpretar mal el rendimiento de los animales y tomar decisiones equivocadas sobre compras, producción o presupuesto. Por eso es importante validar los datos antes de generar reportes.
