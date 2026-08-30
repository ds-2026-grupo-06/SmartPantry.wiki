Operaciones principales del sistema:
- Buscar y consultar productos: Obtener información, ingredientes, alérgenos, Nutri-Score y NOVA desde Open Food Facts o el catálogo interno mediante código de barras o búsqueda textual.
- Guardar un producto en la despensa: Registrar un producto en la despensa personal definiendo cantidad, unidad de medida y fecha de vencimiento.
- Gestionar ítems de la despensa: Modificar cantidades, actualizar fechas de caducidad, registrar notas privadas o marcar productos como consumidos.
- Consultar advertencias de incompatibilidad: Contrastar los ingredientes y alérgenos declarados de un producto contra las preferencias alimentarias del usuario.
- Administrar preferencias alimentarias: Configurar y actualizar la lista de alérgenos o ingredientes que el usuario desea vigilar.
```mermaid
classDiagram
    namespace Pantry_Aggregate {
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
    }

    Pantry "1" *-- "0..*" PantryItem : contiene
    PantryItem "1" *-- "1" Quantity : especifica
    PantryItem "1" *-- "0..1" ExpirationDate : posee
```