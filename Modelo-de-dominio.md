Esta sección define el diseño táctico de Domain-Driven Design (DDD) para el sistema, estableciendo el lenguaje ubicuo, las operaciones del negocio, el modelo conceptual de clases y las invariantes que garantizan la consistencia de los datos.

1. Operaciones Principales del Sistema

Las siguientes acciones delimitan el comportamiento esencial del negocio:
1. Buscar producto: Consultar información de productos envasados por código de barras o texto mediante la integración externa.
2. Guardar producto externo: Registrar un producto en la base de datos interna de forma única a partir de su código de barras.
3. Gestionar despensa personal: Agregar ítems a la despensa propia indicando cantidad, unidad y fecha de vencimiento.
4. Actualizar o consumir ítems: Modificar el estado de los productos en la despensa (marcar como consumidos, cambiar cantidades o eliminarlos).
5. Configurar perfil alimentario: Administrar preferencias de alérgenos e ingredientes a vigilar.
6. Generar advertencias informativas: Cruzar de forma automática los ingredientes de los productos con las preferencias del usuario para emitir alertas.

---

2. Diagrama Conceptual de Clases y Aggregates

El diagrama conceptual representa las entidades y objetos de valor agrupados por sus límites de consistencia (Aggregates), incorporando los servicios de aplicación y repositorios correspondientes sin métodos ni atributos internos.
```mermaid
flowchart TB
    subgraph PantryAggregate["Pantry Aggregate"]
        Pantry["«AggregateRoot»<br/>Pantry<br/>UserId"]
        PantryItem["«Entity»<br/>PantryItem<br/>Status"]
        Quantity["«ValueObject»<br/>Quantity<br/>Value, Unit"]
        ExpirationDate["«ValueObject»<br/>ExpirationDate<br/>Date"]
        Pantry -->|"1..0..*"| PantryItem
        PantryItem --> Quantity
        PantryItem --> ExpirationDate
    end

    subgraph ProductAggregate["Product Aggregate"]
        Product["«AggregateRoot»<br/>Product<br/>Barcode, Name"]
    end

    subgraph DietaryProfileAggregate["DietaryProfile Aggregate"]
        DietaryProfile["«AggregateRoot»<br/>DietaryProfile<br/>UserId"]
        Preference["«ValueObject»<br/>Preference<br/>Ingredient"]
        DietaryProfile -->|"1..0..*"| Preference
    end

    ProductAppService["«ApplicationService»<br/>ProductAppService"]
    PantryAppService["«ApplicationService»<br/>PantryAppService"]
    DietaryProfileAppService["«ApplicationService»<br/>DietaryProfileAppService"]
    IProductRepository["«Repository»<br/>IProductRepository"]
    IPantryRepository["«Repository»<br/>IPantryRepository"]
    IDietaryProfileRepository["«Repository»<br/>IDietaryProfileRepository"]
    AllergenMatchingService["«DomainService»<br/>AllergenMatchingService"]
```

---

3. Invariantes del Modelo

Reglas de negocio que deben cumplirse estrictamente después de cada operación:
1. Cantidad no negativa: La cantidad de un ítem dentro de la despensa no puede ser menor o igual a cero.
2. Propiedad exclusiva: Solo el usuario propietario de la despensa puede leer, modificar o administrar sus ítems, notas y alertas.
3. Identidad única por código de barras: Un producto interno guardado se identifica de manera unívoca por su código de barras externo.
4. No duplicidad activa: Un mismo producto activo no se duplica de manera redundante dentro de la misma despensa del usuario.

Nota de Domain Services:La validación cruzada de alérgenos y preferencias se gestiona mediante un servicio de dominio especializado que evalúa las reglas de compatibilidad alimentaria sin pertenecer exclusivamente a una única entidad.