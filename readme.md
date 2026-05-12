# 🧠 DATA OVERLOAD.sys — RAM Challenge

Este proyecto es un experimento técnico diseñado para comparar la **huella de memoria (RAM)** entre un lenguaje de alto nivel con gestión de objetos (**Python**) y un lenguaje de bajo nivel con gestión de tipos primitivos (**C**).
2. El Experimento (Markdown Puro)
Markdown
## 📊 El Experimento
El objetivo es medir cuánto espacio real en memoria ocupa una estructura de datos que contiene **1,000,000 de números enteros**.

### ¿Por qué hay diferencia?
*   **En C:** Un entero (`int`) suele ocupar exactamente **4 bytes**. Un array de un millón de enteros es simplemente un bloque contiguo de ~4MB de memoria física.
*   **En Python:** Todo es un objeto. Cada número dentro de la lista no es solo el valor, sino que incluye metadatos: contador de referencias, el tipo de objeto y el tamaño. Esto dispara el consumo hasta los ~36MB.
3. Estructura y Comandos
Markdown
## 🚀 Estructura del Proyecto

*   `memory_test.py`: Script en Python que genera una lista y utiliza `sys.getsizeof()`.
*   `memory_test.c`: Código fuente en C con un array estático.
*   `index.html`: Dashboard visual comparativo.

## 🛠️ Ejecución

### Python
```bash
python3 -c "import sys; data = [i for i in range(1000000)]; print(f'RAM: {sys.getsizeof(data)/1024/1024:.2f} MB')"
C
Bash
gcc memory_test.c -o test_c && size test_c

### 4. Tabla de Resultados y Footer
```markdown
## 📈 Resultados Típicos

| Lenguaje | Estructura | RAM Estimada | Eficiencia |
| :--- | :--- | :--- | :--- |
| **C** | Primitivo (Array) | **~3.8 MB** | 🟢 Máxima |
| **Python** | Lista de Objetos | **~36.0 MB** | 🔴 Baja |

---
**Proyecto Intermodular DAM** · 2025-2026
💡 Un par de consejos por si el error persiste:
Extensión del archivo: Asegúrate de que el archivo se llame exactamente README.md (la extensión .md es vital).

Editor: Si usas VS Code, pulsa Ctrl + Shift + V para ver una vista previa de cómo queda el diseño antes de guardarlo.

Caracteres raros: A veces, al copiar, el navegador añade espacios invisibles. Si te da error de compilación o lectura, prueba a pegarlo primero en un bloc de notas sencillo para "limpiar" el formato y luego pásalo a tu editor de código.

