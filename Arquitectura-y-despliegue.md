Esta página documenta las decisiones estructurales, los componentes lógicos y la distribución de ejecución adoptadas para el desarrollo del sistema.

1. Arquitectura Adoptada

El sistema implementa un Monolito en capas basado en ABP Application (Layered). 

Características principales:
1. Un único backend desplegable, un repositorio y un pipeline de integración continua.
2. Separación lógica estricta en capas: Presentación, Aplicación, Dominio e Infraestructura.
3. Distribución de responsabilidades: La capa Application coordina casos de uso; Domain contiene el modelo y las reglas de negocio; EntityFrameworkCore resuelve la persistencia relacional; HttpApi/Host expone los endpoints de la API; y Angular implementa la interfaz de usuario interactiva.
4. No se utilizan microservicios ni módulos que se desplieguen de manera independiente: toda la lógica vive dentro de la misma solución.

Ventaja principal: Menor complejidad operativa para desarrollar, probar y desplegar de forma integral durante la cursada.

Riesgo principal: Posible acoplamiento interno entre componentes si no se respetan rigurosamente las fronteras y responsabilidades de cada capa.

---

2. Diagrama UML de Componentes

Este diagrama muestra la organización lógica y la colaboración entre las partes principales del sistema (Angular, Host, Capa de Aplicación, Dominio, EF Core, Base de Datos y el sistema externo Open Food Facts).

```mermaid
flowchart LR
    Angular["Angular"]
    HttpApi["HttpApi / Host"]
    Application["Application"]
    Domain["Domain"]
    EFCore["EntityFrameworkCore"]
    DB[("Base de datos")]
    OFF[["Open Food Facts"]]

    Angular -->|HTTP| HttpApi
    HttpApi --> Application
    Application --> Domain
    Application --> EFCore
    EFCore --> DB
    Application -->|interfaz propia| OFF
```

---

3. Diagrama UML de Despliegue Conceptual

Representación conceptual de dónde se ejecuta cada parte de la solución en un entorno estándar.

1. Navegador del usuario (Cliente): Ejecuta la interfaz web en Angular mediante HTTPS.
2. Servidor de Aplicación: Aloja el backend desarrollado en ASP.NET Core y el framework ABP.
3. Servidor de Base de Datos: Almacena de forma persistente la información relacional de la aplicación.
4. Sistema Externo: Interconecta mediante HTTPS con la API REST de Open Food Facts para la consulta pública de productos envasados.

```mermaid
flowchart LR
    Angular["Angular"]
    HttpApi["HttpApi / Host"]
    Application["Application"]
    Domain["Domain"]
    EFCore["EntityFrameworkCore"]
    DB[("Base de datos")]
    OFF[["Open Food Facts"]]

    Angular -->|HTTP| HttpApi
    HttpApi --> Application
    Application --> Domain
    Application --> EFCore
    EFCore --> DB
    Application -->|interfaz propia| OFF
```
