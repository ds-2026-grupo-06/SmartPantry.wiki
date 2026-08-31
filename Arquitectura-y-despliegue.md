Arquitectura y despliegue

### Arquitectura Adoptada
- El sistema adopta una arquitectura de monolito en capas basada en la estructura estándar de ABP Application (Layered). No se utilizan microservicios ni módulos distribuidos de forma independiente, centralizando el ciclo de vida en un único repositorio de código, un solo pipeline de integración continua y un único backend desplegable.

### Caracteristicas
- Unicidad de backend, repositorio y pipeline: el backend se compila y publica como una única unidad desplegable. Todo el código del proyecto se gestiona de forma en un único repositorio y se integra mediante un único pipeline de integración/despliegue continuo.
- Separación lógica: el diseño separa las responsabilidades del sistema en las capas de Presentación, Aplicación, Dominio e Infraestructura, lo cual asegura que cada componente cumpla un rol delimitado sin afectar a los demas.
- Distribución de responsabilidades por módulos:
    - Angular: Implementa la interfaz de usuario que se ejecuta en el navegador del cliente.
    - HttpApi / Host: Configura el host y expone los endpoints de la API REST para recibir las peticiones externas.
    - Application : Muestra los casos de uso del sistema, realiza validaciones y transformaciones de datos y coordina la ejecución de las operaciones.
    - Domain: Crea el núcleo del sistema; contiene las entidades, agregados, objetos de valor y encapsula las reglas de negocio e invariantes.
    - EntityFrameworkCore: Implementa los repositorios, gestiona el mapeo objeto-relacional y administra las migraciones y consultas contra la base de datos relacional.
- Ausencia de microservicios y módulos independientes: Toda la funcionalidad se encuentra contenida en una solución única; no existen servicios distribuidos en red ni artefactos que requieran despliegues aislados o comunicación inter-proceso compleja.
- Ventaja principal: Disminuye la sobrecarga técnica y operativa durante el desarrollo. Facilita la configuración del entorno y la ejecución de pruebas integradas.
- Riesgo principal: El acoplamiento interno indebido. Si no se mantienen controlados los límites y las dependencias entre las capas, el monolito puede volverse difícil de mantener.
### Diagrama UML de componentes
```mermaid
graph TD
    subgraph Frontend ["Frontend (Presentación)"]
        UI["«component»<br/>Angular"]
    end

    subgraph Backend ["Backend Monolítico (ASP.NET Core / ABP)"]
        Host["«component»<br/>HttpApi / Host"]
        App["«component»<br/>Application Layer"]
        Domain["«component»<br/>Domain Layer"]
        EF["«component»<br/>EntityFrameworkCore"]
    end

    subgraph Storage ["Persistencia"]
        DB[("«database»<br/>SQL Server")]
    end

    subgraph External ["Servicios Externos"]
        OFF["«external service»<br/>Open Food Facts API v3"]
    end

    %% Relaciones de colaboración
    UI -->|Llamadas HTTP/REST| Host
    Host -->|Invoca casos de uso| App
    App -->|Manipula entidades y reglas| Domain
    App -->|Consulta catálogo externo| OFF
    App -->|Solicita persistencia| EF
    EF -->|Implementa repositorios| Domain
    EF -->|Lectura / Escritura SQL| DB
```
### Diagrama UML de Despliegue Conceptual
```mermaid
flowchart LR
    subgraph ClientNode ["«device / node»<br/>Dispositivo del Usuario"]
        Browser["«execution environment»<br/>Navegador Web<br/>(Angular Client)"]
    end

    subgraph AppServerNode ["«server / node»<br/>Servidor de Aplicación"]
        BackendApp["«execution environment»<br/>ASP.NET Core Host<br/>(ABP Backend App)"]
    end

    subgraph DBServerNode ["«server / node»<br/>Servidor de Base de Datos"]
        DatabaseEngine[("«database system»<br/>SQL Server")]
    end

    subgraph ExternalNode ["«external system / cloud»<br/>Open Food Facts"]
        OFFService["«web service»<br/>API REST v3"]
    end

    %% Conexiones entre nodos
    Browser -- "HTTPS" --> BackendApp
    BackendApp -- "TCP / SQL Connection" --> DatabaseEngine
    BackendApp -- "HTTPS" --> OFFService
```