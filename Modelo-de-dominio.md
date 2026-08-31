### Operaciones principales del sistema:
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

### Invariantes:
- La cantidad de producto no puede ser negativa.
- La fecha de vencimiento al ingresar un producto no puede ser una fecha anterior a la del día actual.
- Solo el propietario puede modificar las preferencias alimentarias.
- Un producto marcado como consumido no puede volver a ser marcado como disponible.