# 2D ASCII Gravitational Particle Simulator

Este proyecto es un **Motor de Física 2D** minimalista desarrollado en **C++ moderno (C++14/C++17)**. Utiliza ecuaciones cinemáticas reales para simular la fuerza de atracción gravitatoria que ejerce un cuerpo masivo estático (un Agujero Negro denotado con `X`) sobre múltiples asteroides o partículas libres (`*`).

## 🧠 Conceptos e Implementación Técnica

* **Vectorización Matemática**: Implementación de una estructura personalizada `Vector2D` con sobrecarga de operadores (`+`, `-`, `*`) para modelar magnitudes físicas de movimiento de forma elegante.
* **Integración Numérica (Euler)**: El motor calcula la aceleración instantánea usando la fuerza neta y actualiza secuencialmente la velocidad y la posición espacial en función del `dt` (Delta Time).
* **Polimorfismo Dinámico**: Gestión de punteros únicos (`std::unique_ptr<SpaceBody>`) mediante colecciones polimórficas eficientes.
* **Double Buffering Textual**: Para evitar el parpadeo molesto en la terminal, los fotogramas se procesan por completo en una matriz en memoria (`std::vector<std::string>`) antes de ser volcados a la pantalla de consola mediante secuencias de escape ANSI (`\033[H`).

## 🌌 Comportamiento de la Simulación

Al ejecutar el programa, verás una ventana de comandos delimitada donde:
* El centro `X` ejerce una fuerza gravitacional constante inversamente proporcional al cuadrado de la distancia ($F = G \frac{m_1 m_2}{r^2}$).
* Las partículas `*` se mueven dinámicamente; algunas pasarán de largo modificando su trayectoria (efecto de asistencia gravitatoria u honda espacial), mientras que otras serán atrapadas en órbitas caóticas o colisionarán directamente contra el núcleo.

## 🛠️ Compilación y Ejecución

Asegúrate de contar con un compilador compatible con estándares modernos de C++.

### Compilar mediante Terminal (GCC/Clang):
```bash
g++ -std=c++17 main.cpp -o gravity_sim
