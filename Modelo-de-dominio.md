Operaciones principales del sistema:
- Buscar y consultar productos: Obtener información, ingredientes, alérgenos, Nutri-Score y NOVA desde Open Food Facts o el catálogo interno mediante código de barras o búsqueda textual.
- Guardar un producto en la despensa: Registrar un producto en la despensa personal definiendo cantidad, unidad de medida y fecha de vencimiento.
- Gestionar ítems de la despensa: Modificar cantidades, actualizar fechas de caducidad, registrar notas privadas o marcar productos como consumidos.
- Consultar advertencias de incompatibilidad: Contrastar los ingredientes y alérgenos declarados de un producto contra las preferencias alimentarias del usuario.
- Administrar preferencias alimentarias: Configurar y actualizar la lista de alérgenos o ingredientes que el usuario desea vigilar.
```mermaid
classDiagram
    namespace UserProfile_Aggregate {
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
    }

    UserPreference "1" o-- "0..*" WatchedRestriction : vigila
```