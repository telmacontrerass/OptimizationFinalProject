# Simulación de consultas a modelos de IA

Este proyecto utiliza Arena para simular cómo se reparten las consultas de Matemáticas, Programación y Ciencias entre GPT-3.5, GPT-4 y Mix. El objetivo es estudiar cuándo se forman colas y qué ocurre si Mix puede atender dos consultas a la vez.

## Cómo ejecutarlo

1. Abre `RouterLLM.doe` en Arena.
2. En `Run → Setup`, configura 20 réplicas de 8 horas.
3. Ejecuta cada escenario y guarda su Excel de resultados con un nombre distinto.

## Escenarios

| Escenario | Tiempo de Mix en segundos (mínimo, más probable, máximo) | Capacidad de Mix |
|---|---|---|
| Base | 0.5, 1, 1.5 | 1 |
| Mix a 45 s | 22.5, 45, 67.5 | 1 |
| Mix a 75 s | 37.5, 75, 112.5 | 1 |
| Mix a 75 s con dos consultas simultáneas | 37.5, 75, 112.5 | 2 |

Introduce los tiempos en `Procesar Prog Mix` y `Procesar Cien Mix`. Para el último escenario, cambia también la capacidad de `Mix` a 2 en `Basic Process → Resource`.

## Qué comparar

Compara la espera media en las colas de Mix y las consultas pendientes al terminar las 8 horas. Los dos últimos escenarios permiten ver cuánto mejora la espera al duplicar la capacidad de Mix.
