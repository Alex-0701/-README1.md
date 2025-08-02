## 🔄 Estructura de selección múltiple: `switch`

La estructura `switch` en C++ se usa cuando una variable puede tener **varios valores posibles** y se desea ejecutar **diferente código** según cada caso.

Es más fácil de leer que muchos `if - else` seguidos, cuando se trata de verificar una **misma variable**.

---

### 📌 Estructura básica de `switch`:

```cpp
switch (variable) {
    case valor1:
        // Código si variable == valor1
        break;
    case valor2:
        // Código si variable == valor2
        break;
    // Se pueden agregar más casos...
    default:
        // Código si no coincide con ningún caso
}
