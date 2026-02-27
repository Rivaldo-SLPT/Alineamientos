# 🧬 BioAlign — Alineamiento de Secuencias

Aplicación web interactiva para visualizar el funcionamiento de los algoritmos de alineamiento de secuencias:

* Needleman-Wunsch (Global)
* Smith-Waterman (Local)

Permite comparar secuencias biológicas (ADN / proteínas) mostrando:

✔ Matriz de puntuación
✔ Camino óptimo
✔ Alineamiento final
✔ Estadísticas (matches, mismatches, gaps, identidad)

---

## 🚀 Funcionalidades

* Selección de algoritmo:

  * 🌐 Alineamiento Global
  * 🔍 Alineamiento Local

* Parámetros configurables:

  * Match score
  * Mismatch penalty
  * Gap penalty

* Visualización completa:

  * Matriz dinámica
  * Traceback
  * Alineamiento óptimo
  * Identidad (%)

---

## 🧠 Algoritmos Implementados

### 1. Needleman-Wunsch (Global)

Alinea las secuencias completas.

#### Inicialización:

```
F(i,0) = i * d
F(0,j) = j * d
```

#### Recurrencia:

```
F(i,j) = max {
    F(i-1,j-1) + s(x_i,y_j)
    F(i-1,j) + d
    F(i,j-1) + d
}
```

#### Resultado:

Se obtiene desde la celda final:

```
F(m,n)
```

---

### 2. Smith-Waterman (Local)

Encuentra la mejor subsecuencia similar.

#### Inicialización:

```
F(i,0) = 0
F(0,j) = 0
```

#### Recurrencia:

```
F(i,j) = max {
    0
    F(i-1,j-1) + s(x_i,y_j)
    F(i-1,j) + d
    F(i,j-1) + d
}
```

#### Resultado:

Se obtiene desde el valor máximo de la matriz y termina cuando:

```
F(i,j) = 0
```

---

## ⚙️ Cómo usar

1. Abrir el archivo:

```
alignment.html
```

2. Ingresar:

   * Secuencia 1
   * Secuencia 2

3. Configurar:

   * Match
   * Mismatch
   * Gap

4. Presionar:

```
▶ Ejecutar Alineamiento
```

---

## 📊 Salida

El sistema muestra:

* Puntuación óptima
* Número de coincidencias
* Número de mismatches
* Número de gaps
* Porcentaje de identidad
* Matriz de programación dinámica
* Camino óptimo (traceback)

---

## 📁 Estructura

```
alignment.html
README.md
```

---

## 🎓 Uso Académico

Este proyecto es ideal para:

* Bioinformática
* Algoritmos de programación dinámica
* Visualización educativa

---

## ✨ Autor

Proyecto desarrollado como herramienta de aprendizaje para el estudio de:

* Alineamiento de secuencias
* Needleman-Wunsch
* Smith-Waterman
