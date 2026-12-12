# Algoritmia – Trayecto 1

Repositorio con los ejercicios de algoritmia del Trayecto 1, escritos principalmente en **PSeInt** (pseudocódigo) y algunos en **JavaScript**. Están organizados por tema, de lo más simple (secuencias) a lo más elaborado (ciclos y subprocesos).

## Estructura

```text
algoritmia_trayecto_1-/
├── 01_algoritmos_secuencia/
│   ├── multiplicacion.psc
│   ├── raparse.psc
│   ├── sandwich.psc
│   └── sumar.psc
├── 02_algoritmo-decision_y_tabla_de_verdad/
│   ├── algoritmo_decision.js
│   └── README.md
└── 03_Algoritmos_con_ciclos/
    ├── AnalisisCalificaciones.psc
    ├── CajeroCentinela.psc
    ├── FacturaRestaurante.psc
    ├── PiramideAsteriscos.psc
    ├── arbol.js
    └── documentacion.md
```

## 01 · Algoritmos de secuencia

Instrucciones que se ejecutan una tras otra, sin decisiones ni repeticiones.

| Archivo | Descripción |
| :--- | :--- |
| `multiplicacion.psc` | Multiplica tres números fijos (9 × 76 × 3) y muestra el resultado. |
| `sumar.psc` | Pide dos valores (A y B), calcula su suma y su promedio. |
| `sandwich.psc` | Pasos para preparar un sándwich de jamón y queso. |
| `raparse.psc` | Pasos para raparse el cabello con una máquina. |

## 02 · Decisión y tabla de verdad

| Archivo | Descripción |
| :--- | :--- |
| `algoritmo_decision.js` | Condicional `if / else` que indica si el color es amarillo **o** azul. |
| `README.md` | Tabla de verdad del operador lógico **OR** (A ∨ B) aplicada al ejemplo de colores. |

| A (amarillo) | B (azul) | A ∨ B |
| :---: | :---: | :---: |
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | F |

## 03 · Algoritmos con ciclos

| Archivo | Descripción | Concepto clave |
| :--- | :--- | :--- |
| `PiramideAsteriscos.psc` | Dibuja una pirámide de `*` con *n* niveles. | Ciclos `Para` anidados |
| `AnalisisCalificaciones.psc` | Lee las notas de *n* estudiantes y calcula promedio, nota más alta, más baja y cantidad de reprobados (< 60). | Patrones de suma, máximo, mínimo y conteo |
| `CajeroCentinela.psc` | Simula un cajero que acepta retiros hasta que se ingresa 0; muestra el total retirado y la cantidad de retiros. | Ciclo `Mientras` con valor centinela |
| `FacturaRestaurante.psc` | Calcula propina, total y pago redondeado por persona. | `SubProceso` (funciones) |
| `arbol.js` | Árbol de componentes de una página de perfil (estilo React). | Descomposición en componentes |
| `documentacion.md` | Pruebas de escritorio (tabla de traza), tabla de firmas y árbol de componentes. | Documentación |

## Cómo ejecutar

**PSeInt (`.psc`)**
1. Descarga e instala [PSeInt](https://pseint.sourceforge.net/).
2. Abre el archivo `.psc` desde *Archivo → Abrir*.
3. Pulsa **Ejecutar** (F9).

> Algunos archivos pueden mostrar caracteres raros en tildes y eñes; si pasa, ábrelos con codificación ISO-8859-1 / Latin-1.

**JavaScript (`.js`)**
- `algoritmo_decision.js` se puede ejecutar con [Node.js](https://nodejs.org/): `node algoritmo_decision.js`.
- `arbol.js` usa sintaxis JSX: es una representación del árbol de componentes, no un script ejecutable por sí solo.

## Temas trabajados

- Algoritmos secuenciales y variables
- Entrada y salida de datos
- Condicionales y operadores lógicos (tablas de verdad)
- Ciclos `Para` y `Mientras`, ciclos anidados y valor centinela
- Patrones de acumulación (suma, máximo, mínimo, conteo)
- Modularidad con subprocesos
- Pruebas de escritorio y documentación

## Autor

David — Trayecto 1 de Algoritmia.
