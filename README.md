# Taller de Análisis y Explicación de Algoritmos
## Laura Valentina Rairan Gavilan
## Asignatura

**Fundamentos de Inteligencia Artificial**

---

## Descripción del taller

Este taller tiene como propósito fortalecer la comprensión de los principales algoritmos vistos en la asignatura Fundamentos de Inteligencia Artificial mediante el análisis detallado de su implementación en Python.

El enfoque del trabajo no consiste únicamente en ejecutar los algoritmos, sino en comprender el razonamiento detrás de cada línea de código, identificando el propósito, funcionamiento y aplicación práctica de cada instrucción utilizada.

Para cada algoritmo desarrollado se realizó un análisis paso a paso, explicando:

* Qué hace cada línea de código.
* Por qué se utiliza cada instrucción.
* Para qué sirve cada variable y estructura de datos.
* Cómo funciona el algoritmo internamente.
* Cómo se obtiene el resultado final.
* La interpretación del resultado obtenido.
* La conclusión general del algoritmo.

---

# Objetivo general

Comprender el funcionamiento interno de los algoritmos fundamentales de Inteligencia Artificial mediante la explicación detallada de su implementación en Python y su aplicación en problemas de búsqueda, optimización y toma de decisiones.

---

# Objetivos específicos

* Interpretar el funcionamiento de cada algoritmo desde una perspectiva lógica y computacional.

* Analizar paso a paso cada línea de código implementada.

* Comprender la diferencia entre algoritmos de búsqueda, optimización y toma de decisiones.

* Identificar las ventajas, limitaciones y escenarios de aplicación de cada algoritmo.

* Relacionar la teoría vista en clase con ejemplos prácticos implementados en Python.

---

# Contenido desarrollado

## 1. Hill Climbing (Ascenso de Colinas)

Temas estudiados:

* Función objetivo.
* Búsqueda local.
* Exploración de vecinos.
* Máximos locales.
* Criterio de parada.

Conceptos aprendidos:

* Cómo el algoritmo se mueve hacia soluciones cada vez mejores.
* Por qué puede quedarse atrapado en un máximo local.
* Ventajas y limitaciones de la búsqueda local.

---

## 2. Hill Climbing aplicado a asignación de turnos

Temas estudiados:

* Función de conflictos.
* Preferencias de asignación.
* Generación de vecinos aleatorios.
* Optimización de restricciones.

Conceptos aprendidos:

* Cómo minimizar conflictos.
* Cómo representar soluciones mediante listas.
* Cómo mejorar una solución existente.

---

## 3. Algoritmos Genéticos (AG)

Temas estudiados:

* Población inicial.
* Selección.
* Cruce.
* Mutación.
* Evolución por generaciones.

Conceptos aprendidos:

* Cómo evolucionan las soluciones.
* Cómo se combinan las características de los individuos.
* Cómo la mutación evita el estancamiento.

---

## 4. Algoritmo Genético aplicado a búsqueda de palabras

Temas estudiados:

* Aptitud (fitness).
* Evolución de cadenas de texto.
* Selección de individuos más aptos.
* Cruce y mutación de caracteres.

Conceptos aprendidos:

* Cómo se construyen soluciones complejas gradualmente.
* Cómo la evolución mejora los resultados generación tras generación.

---

## 5. Beam Search

Temas estudiados:

* Beam Width.
* Selección de mejores candidatos.
* Reducción del espacio de búsqueda.

Conceptos aprendidos:

* Cómo reducir el consumo de memoria.
* Diferencia entre velocidad y optimalidad.

---

## 6. Minimax

Temas estudiados:

* Jugador MAX.
* Jugador MIN.
* Árboles de decisión.
* Juegos competitivos.

Conceptos aprendidos:

* Cómo un agente toma decisiones asumiendo un oponente perfecto.
* Cómo seleccionar la mejor jugada posible.

---

## 7. Minimax aplicado a Tres en Raya

Temas estudiados:

* Evaluación de tableros.
* Estados terminales.
* Simulación de jugadas.

Conceptos aprendidos:

* Cómo un agente analiza todas las consecuencias futuras antes de actuar.

---

## 8. Poda Alfa-Beta

Temas estudiados:

* Valores alfa (α).
* Valores beta (β).
* Eliminación de ramas innecesarias.

Conceptos aprendidos:

* Cómo reducir el número de nodos evaluados.
* Cómo obtener la misma solución que Minimax de forma más eficiente.

---

## 9. Registro detallado de podas Alfa-Beta

Temas estudiados:

* Visualización del proceso de poda.
* Justificación de eliminación de ramas.

Conceptos aprendidos:

* Cómo identificar exactamente dónde ocurre la poda.

---

## 10. Monte Carlo Tree Search (MCTS)

Temas estudiados:

* Simulaciones aleatorias.
* Exploración.
* Explotación.
* UCB1.

Conceptos aprendidos:

* Cómo aprender mediante la experiencia.
* Cómo balancear exploración y explotación.

---

## 11. Comparación MCTS con diferentes cantidades de simulaciones

Temas estudiados:

* Ley de los grandes números.
* Precisión de las estimaciones.

Conceptos aprendidos:

* Cómo la cantidad de simulaciones mejora las decisiones.

---

## 12. DFS (Depth First Search)

Temas estudiados:

* Pilas (LIFO).
* Exploración profunda.

Conceptos aprendidos:

* Cómo explorar una rama completa antes de regresar.

---

## 13. BFS (Breadth First Search)

Temas estudiados:

* Colas (FIFO).
* Exploración por niveles.

Conceptos aprendidos:

* Cómo encontrar el camino con menor número de pasos.

---

## 14. Grados de separación con BFS

Temas estudiados:

* Redes sociales.
* Saltos mínimos entre nodos.

Conceptos aprendidos:

* Cómo medir conexiones entre personas.

---

## 15. Comparación BFS vs DFS

Temas estudiados:

* Uso de memoria.
* Optimalidad.

Conceptos aprendidos:

* Diferencias fundamentales entre ambos algoritmos.

---

## 16. IDS (Iterative Deepening Search)

Temas estudiados:

* Búsqueda iterativa por profundización.
* DFS con límites crecientes.

Conceptos aprendidos:

* Cómo combinar las ventajas de BFS y DFS.

---

## 17. Comparación IDS vs DFS

Temas estudiados:

* Solución más superficial.
* Profundidad de búsqueda.

Conceptos aprendidos:

* Por qué IDS garantiza encontrar la solución menos profunda.

---

## 18. UCS (Uniform Cost Search)

Temas estudiados:

* Costos acumulados.
* Colas de prioridad.

Conceptos aprendidos:

* Cómo encontrar el camino de menor costo.

---

## 19. Comparación BFS vs UCS

Temas estudiados:

* Pasos vs costos.

Conceptos aprendidos:

* Que el menor número de pasos no siempre implica el menor costo.

---

## 20. A* (A estrella)

Temas estudiados:

* Función f(n).
* Costo real g(n).
* Heurística h(n).

Conceptos aprendidos:

* Cómo combinar costo real y estimación futura.

---

## 21. Comparación UCS vs A*

Temas estudiados:

* Eficiencia.
* Heurísticas.

Conceptos aprendidos:

* Cómo A* reduce el trabajo innecesario utilizando una heurística.

---

# Herramientas utilizadas

* Python 3
* Listas
* Diccionarios
* Tuplas
* Pilas (LIFO)
* Colas (FIFO)
* Colas de prioridad (heapq)
* Funciones recursivas
* Funciones heurísticas
* Simulaciones aleatorias

---

# Conclusión general

El desarrollo de este taller permitió comprender que la Inteligencia Artificial no consiste únicamente en ejecutar algoritmos, sino en entender cómo toman decisiones, cómo exploran soluciones y cómo optimizan procesos.

Cada algoritmo posee una estrategia distinta y está diseñado para resolver problemas específicos.

El análisis línea por línea permitió fortalecer la lógica de programación, la capacidad de interpretación de código y la relación entre la teoría vista en clase y su implementación práctica en Python.

Finalmente, se evidenció que la correcta selección del algoritmo depende del tipo de problema a resolver, los recursos disponibles y el objetivo que se desea alcanzar.
