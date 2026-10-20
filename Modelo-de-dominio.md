### Operaciones principales del sistema
- Buscar y consultar productos: Obtener información, ingredientes, alérgenos, Nutri-Score y NOVA desde Open Food Facts o el catálogo interno mediante código de barras o búsqueda textual.
- Guardar un producto en la despensa: Registrar un producto en la despensa personal definiendo cantidad, unidad de medida y fecha de vencimiento.
- Gestionar ítems de la despensa: Modificar cantidades, actualizar fechas de caducidad, registrar notas privadas o marcar productos como consumidos.
- Consultar advertencias de incompatibilidad: Contrastar los ingredientes y alérgenos declarados de un producto contra las preferencias alimentarias del usuario.
- Administrar preferencias alimentarias: Configurar y actualizar la lista de alérgenos o ingredientes que el usuario desea vigilar.
### Representacion de cada Aggregate
```mermaid
classDiagram
    %% Pantry Aggregate
    class Pantry {
        <<AggregateRoot>>
        +Guid id
        +Guid userId
    }
    class PantryItem {
        <<Entity>>
        +Guid id
        +Guid productId
        +String privateNote
        +Boolean isConsumed
    }
    class Quantity {
        <<ValueObject>>
        +Decimal amount
        +String unit
    }
    class ExpirationDate {
        <<ValueObject>>
        +DateTime date
    }

    %% Product Aggregate
    class Product {
        <<AggregateRoot>>
        +Guid id
        +String barcode
        +String name
        +String brand
        +String nutriScore
        +Int novaGroup
    }
    class Ingredient {
        <<ValueObject>>
        +String name
    }
    class Allergen {
        <<ValueObject>>
        +String code
        +String name
    }

    %% UserProfile Aggregate
    class UserPreference {
        <<AggregateRoot>>
        +Guid id
        +Guid userId
        +Int alertThresholdDays
    }
    class WatchedRestriction {
        <<ValueObject>>
        +String name
        +String type
    }

    %% Relaciones
    Pantry "1" o-- "0..*" PantryItem : contiene
    PantryItem "1" o-- "1" Quantity : especifica
    PantryItem "1" o-- "0..1" ExpirationDate : posee

    Product "1" o-- "0..*" Ingredient : contiene
    Product "1" o-- "0..*" Allergen : contiene

    UserPreference "1" o-- "0..*" WatchedRestriction : vigila
```
### Incorporación de clases
```mermaid
classDiagram
    %% Application Services
    class PantryAppService {
        <<ApplicationService>>
    }
    class ProductAppService {
        <<ApplicationService>>
    }
    class UserPreferenceAppService {
        <<ApplicationService>>
    }

    %% Repositories
    class IPantryRepository {
        <<Repository>>
    }
    class IProductRepository {
        <<Repository>>
    }
    class IUserPreferenceRepository {
        <<Repository>>
    }
```
Servicios de Dominio identificados:
Se incorporó el servicio de dominio DietaryConflictChecker para encapsular la regla de negocio que evalúa y contrasta los ingredientes y alérgenos provistos por una instancia de Product contra el listado de restricciones de UserPreference, generando las advertencias informativas de incompatibilidad sin acoplar directamente ambos agregados entre sí.

### Invariantes
- La cantidad de producto no puede ser negativa.
- La fecha de vencimiento al ingresar un producto no puede ser una fecha anterior a la del día actual.
- Solo el propietario puede modificar las preferencias alimentarias.
- Un producto marcado como consumido no puede volver a ser marcado como disponible.

# Documentación de Reglas de Negocio: Umbral de Vencimiento e Idempotencia (RF-15)

Esta página documenta los criterios de diseño, el umbral de aviso y la lógica de procesamiento periódico implementada para el control de vencimientos de la despensa (**TP 08**).

## 1. Definición del Umbral de Aviso

Para determinar qué productos requieren una advertencia de proximidad de vencimiento, el sistema establece un límite configurable:

* **Umbral estándar:** **3 días**.
* Cualquier producto cuya fecha de caducidad se encuentre dentro de los próximos 3 días respecto a la fecha de ejecución del proceso recibirá una advertencia de tipo `AvisoVencimiento`.

---

## 2. Tratamiento de Casos Borde

El motor de evaluación de vencimientos (`PantryExpirationManager`) procesa de forma estricta los siguientes escenarios:

* **Productos Próximos a Vencer (dentro del umbral):**
*Condición:* $0 \le (\text{FechaVencimiento} - \text{FechaActual}) \le 3$ días.
*Resultado:* Se genera o actualiza una advertencia activa indicando los días restantes para que expire el producto.


* **Productos Vencidos:**
*Condición:* $(\text{FechaVencimiento} - \text{FechaActual}) < 0$.
*Resultado:* Se genera una advertencia crítica informando que el producto se encuentra vencido desde hace $N$ días.


* **Ítems sin Fecha de Vencimiento (`null`):**
*Condición:* `FechaVencimiento` no está definida.
*Resultado:* No generan ninguna advertencia. Si poseían una advertencia previa activa, esta se **desactiva**.


* **Ítems Consumidos o Descartados:**
*Condición:* `Estado` es diferente de `Disponible` (ej. `Consumido` o `Descartado`).
*Resultado:* Se desacoplan del proceso de alerta. Si existía una advertencia previa, se **desactiva** automáticamente sin importar la fecha de vencimiento.



---

## 3. Mecanismo de Idempotencia y Prevención de Duplicados

Para asegurar que las ejecuciones consecutivas del worker en segundo plano (o llamadas múltiples en una misma jornada) no generen registros redundantes, la solución implementa una estrategia de doble capa:

1. **A nivel de Base de Datos (Infraestructura):**
* Se configuró un **índice único compuesto** en la tabla de advertencias sobre la clave lógica: `(PantryItemId, TipoAviso)`. Esto garantiza a nivel de motor SQL que físicamente no puedan existir dos advertencias activas o del mismo tipo para un mismo ítem.


2. **A nivel de Lógica de Dominio:**
* El servicio verifica la existencia previa de la advertencia antes de insertar.
* **Si corresponde la advertencia y no existe:** Se inserta un nuevo registro.
* **Si corresponde y ya existe:** Se actualiza el mensaje y la fecha de generación de la advertencia existente (`UpdateAsync`), evitando duplicaciones.
* **Si deja de corresponder:** Se invoca el método de negocio `Desactivar()` para cambiar el estado lógico de la advertencia a inactiva (`EstaActivo = false`), manteniendo la trazabilidad histórica sin saturar al usuario con alertas obsoletas.