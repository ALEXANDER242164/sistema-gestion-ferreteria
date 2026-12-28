# Reglas de negocio

## Inventario

### RN-001
**Acceso a las alertas**

El vendedor y el administrador pueden consultar y filtrar las alertas de inventario.

### RN-002
**Condición de alerta**

Un producto genera una alerta cuando `stockActual <= stockMinimo`. Si `stockActual > stockMinimo`, el producto no muestra ninguna etiqueta ni resaltado de alerta.

### RN-003
**Etiqueta y color de la alerta**

Todo producto que cumpla [RN-002](#rn-002) lleva la etiqueta «Stock bajo». El color del resaltado depende de las existencias actuales.

| Estado | Condición | Color |
| --- | --- | --- |
| Stock crítico | `stockActual = 0` | Rojo (`#FF0000`) |
| Stock bajo | `0 < stockActual <= stockMinimo` | Naranja (`#FF8C00`) |

### RN-004
**Filtrado y orden de los productos**

El filtro de stock bajo incluye únicamente los productos con alerta según [RN-002](#rn-002). El sistema los ordena de mayor a menor por `stockActual`. Los productos con stock nulo se ordenan alfabéticamente por nombre.
