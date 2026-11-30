# Devolución — Game Jam Java II

Programación II · Tecnicatura Universitaria en Programación · UTN FRRe

## Equipo VerdadMentira

- **Integrantes:** Medina Martínez, Emiliano; Zago, Valentín; Hotchkyss, Gersom Tomás; Moreyra, Lautaro Román; Grossetti, Ignacio
- **Compila:** Sí, de cero con javac
- **Requisitos de aprobación (sección 4):** cumplidos en el código
- **Nota sin defensa:** 0,83 (escala 0 a 1) · 76 de 92 puntos

_La nota final se completa con la defensa oral individual (8 puntos). Revisión hecha sobre el código del repositorio, compilado de cero con javac._

## Calificación por criterio

| Criterio | Puntaje | Escala 0–1 | Comentario |
|---|:-:|:-:|---|
| Árboles | 14 / 15 | 0,93 | ArbolBinario y ArbolBinarioDeBusqueda con eliminación, los cuatro recorridos. El árbol de la última partida se reconstruye desde archivo. |
| Grafos | 11 / 12 | 0,92 | BFS, DFS, camino mínimo y búsqueda de ciclos. El grafo de la ronda decide quién miente: es la mecánica del juego. |
| Markov y tokens | 13 / 13 | 1,00 | El mejor trabajo del curso en este punto: dos modelos (caracteres y tokens) con retroceso de contexto y un Trie genérico con coincidencia más larga. |
| Persistencia | 10 / 12 | 0,83 | Correcta, con try-with-resources y respaldo; el manejo de líneas dañadas es más escueto que el de otros grupos. |
| POO y diseño | 10 / 10 | 1,00 | Nueve interfaces, excepciones propias, cero instanceof y paquetes bien divididos. |
| Lista, Pila y Cola | 4 / 5 | 0,80 | Las tres estructuras existen y se usan; falta justificar mejor en el informe por qué cada una. |
| Juego | 7 / 8 | 0,88 | Juego original y claro; además publicado en la web. |
| Informe y pruebas | 7 / 7 | 1,00 | Informe con Big-O, diagrama de clases y batería de pruebas. |
| Descuentos | 0 | 0,00 | Sin descuentos. |
| **Subtotal sin defensa** | **76 / 92** | **0,83** | Suma de los ocho criterios menos los descuentos. |
| Defensa oral individual | __ / 8 | | A completar en la defensa. |

## Lo que está bien

- Markov por caracteres y por tokens, con control de calidad de la generación.
- Diseño orientado a objetos muy prolijo y trabajo repartido entre los cinco integrantes.
- El grafo es la lógica del juego, no un agregado.

## Lo que hay que mejorar

- Reforzar la tolerancia a líneas dañadas en todos los archivos y mostrar el aviso en pantalla.
- Justificar en el informe la elección de Lista, Pila y Cola en cada uso.

## Preguntas posibles en la defensa

- ¿Cómo decide el grafo de la ronda quién miente? Recorran el código.
- ¿Qué diferencia hay entre el modelo por caracteres y el modelo por tokens en lo que genera?
- Editen relaciones.txt con una línea rota: ¿qué hace el juego?

---

Prof. Ing. Juan Manuel Goya
