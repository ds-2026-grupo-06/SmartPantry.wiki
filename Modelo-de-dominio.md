Operaciones principales del sistema:
- Buscar y consultar productos: Obtener información, ingredientes, alérgenos, Nutri-Score y NOVA desde Open Food Facts o el catálogo interno mediante código de barras o búsqueda textual.
- Guardar un producto en la despensa: Registrar un producto en la despensa personal definiendo cantidad, unidad de medida y fecha de vencimiento.
- Gestionar ítems de la despensa: Modificar cantidades, actualizar fechas de caducidad, registrar notas privadas o marcar productos como consumidos.
- Consultar advertencias de incompatibilidad: Contrastar los ingredientes y alérgenos declarados de un producto contra las preferencias alimentarias del usuario.
- Administrar preferencias alimentarias: Configurar y actualizar la lista de alérgenos o ingredientes que el usuario desea vigilar.
```mermaid
classDiagram
    %% --------------------------------------------------
    %% Modelo de dominio y aggregates
    %% --------------------------------------------------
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

    %% Relaciones dentro de los Aggregates
    Pantry "1" o-- "0..*" PantryItem : contiene
    PantryItem "1" o-- "1" Quantity : especifica
    PantryItem "1" o-- "0..1" ExpirationDate : posee

    Product "1" o-- "0..*" Ingredient : contiene
    Product "1" o-- "0..*" Allergen : contiene

    UserPreference "1" o-- "0..*" WatchedRestriction : vigila

    %% --------------------------------------------------
    %% APPLICATION SERVICES y REPOSITORIES
    %% --------------------------------------------------
    class PantryAppService {
        <<ApplicationService>>
    }
    class ProductAppService {
        <<ApplicationService>>
    }
    class UserPreferenceAppService {
        <<ApplicationService>>
    }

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
