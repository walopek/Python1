# 📦 Sistema de Gestión de Inventario y Cierre Diario

Solución en **Python** para el procesamiento de movimientos diarios de almacén (ventas y devoluciones), validación de reglas operativas, valoración económica del stock y generación automática de órdenes de compra a proveedores.

## 🎯 Objetivos de Negocio

* **Control de Stock en Tiempo Real:** Actualización automática de existencias tras cada operación diaria.
* **Prevención de Errores Operativos:** Bloqueo y registro de incidencias ante ventas de productos inexistentes o sin stock suficiente.
* **Valoración Financiera:** Cálculo exacto del capital inmovilizado en el inventario al cierre del día.
* **Reposición Automatizada:** Detección de productos por debajo de su umbral mínimo para generar el pedido a proveedores.

## 🛠️ Estructura del Código

El proyecto está diseñado mediante funciones modulares con anotaciones de tipo (*type hints*):

| Función | Entrada | Salida | Descripción |
| :--- | :--- | :--- | :--- |
| `procesar_transacciones()` | `inventario: dict`, `transacciones: list` | `list` | Recorre los movimientos del día, valida existencia y stock disponible, actualiza unidades y devuelve las incidencias. |
| `calcular_valor_inventario()` | `inventario: dict` | `float` | Calcula el valor económico total multiplicando el stock actual por el costo unitario de cada producto. |
| `generar_orden_compra()` | `inventario: dict` | `list` | Filtra los productos cuyo `stock_actual` es inferior al `stock_minimo` y calcula las unidades faltantes. |
| `imprimir_reporte_cierre()` | `incidencias: list`, `valor_total: float`, `orden_compra: list` | `None` | Formatea y muestra en consola el resumen ejecutivo del cierre diario. |

## 📋 Requisitos

* **Python 3.8** o superior.
* No requiere instalación de librerías externas (usa únicamente la biblioteca estándar de Python).

## 🔮 Se usa para que el código solo corra al ejecutar el archivo directamente y no cuando se importa desde otro script
Ejemplo de uso (if __name__ == "__main__":)

