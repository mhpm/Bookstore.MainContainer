# Reglas y Directrices de Arquitectura y Diseño para el Proyecto Bookstore

Este documento define las reglas de diseño, arquitectura y codificación que **deben seguirse estrictamente** al realizar modificaciones, refactorizaciones o añadir nuevas funcionalidades en el proyecto Bookstore (tanto en el Backend como en el Frontend).

Cualquier agente de IA o desarrollador que trabaje en este código debe respetar estas directrices.

---

## 1. Clean Architecture (Arquitectura Limpia)
El proyecto está estructurado siguiendo los principios de separación de responsabilidades en capas. Ninguna capa externa debe contaminar las capas internas.

### En el Backend (C# / .NET)
- **Capa de Dominio (Domain)**:
  - Es el núcleo del software y no tiene dependencias de librerías de persistencia, frameworks o infraestructura (como EF Core o MassTransit).
  - Contiene Entidades, Objetos de Valor (Value Objects), Agregados y Excepciones de Dominio.
- **Capa de Aplicación (Application / Features)**:
  - Contiene los casos de uso (organizados bajo el patrón CQRS en carpetas de `Commands` y `Queries`).
  - Orquesta el flujo de datos llamando al Dominio y utilizando interfaces abstractas (como repositorios o publicadores de eventos).
  - Solo depende de la capa de Dominio.
- **Capa de Infraestructura (Infrastructure)**:
  - Implementa las interfaces de la capa de aplicación (como acceso a base de datos `DbContext`, repositorios concretos, integraciones externas, colas de mensajería).
- **Capa de Presentación (Presentation / API)**:
  - Expone los puntos de entrada (Controladores, Endpoints mínimos).
  - Depende únicamente de los comandos y consultas expuestos por la capa de aplicación.

### En el Frontend (Angular / TypeScript)
- **Capa Core / Services**:
  - Contiene los modelos del negocio (`models/`), servicios de estado global en memoria (`CartService`) y servicios que envuelven peticiones HTTP directas al backend.
  - El Core no debe tener acoplamientos directos con componentes de presentación.
- **Capa Shared**:
  - Contiene componentes comunes (botones, inputs, navbar, layouts), directivas y pipes reutilizables que son completamente independientes de lógica específica de una pantalla o dominio particular.
- **Capa de Características (Features)**:
  - Agrupa los componentes de pantalla y contenedores específicos de un módulo (ej. `catalog`, `cart`, `checkout`, `admin`).
  - Solo importan del Core y de Shared. No deben existir acoplamientos circulares entre diferentes Features.

---

## 2. Domain-Driven Design (DDD)
El negocio debe modelarse de forma rica y expresiva, evitando modelos anémicos.

### En el Backend (C# / .NET)
- **Encapsulación y Estado Interno**:
  - Las entidades del dominio **no deben tener setters públicos** en sus propiedades principales. El cambio de estado debe realizarse a través de métodos con nombres semánticos que representen acciones de negocio (ej. `AddItem()`, `Cancel()`, `UpdateStock()`).
  - Las colecciones dentro de los agregados deben estar encapsuladas. Se debe exponer un campo privado de respaldo y una propiedad pública de solo lectura (ej. `public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();`).
- **Invariantes del Dominio**:
  - Los métodos del dominio deben validar sus propias invariantes y lanzar excepciones de dominio o retornar fallos estructurados antes de permitir cambios de estado inválidos.
- **Entidades vs Objetos de Valor**:
  - Usa Objetos de Valor para conceptos que no tienen identidad propia y son inmutables (ej. Dirección, Dinero, Precio).
  - Las Entidades deben tener una identidad única y un ciclo de vida claro.

### En el Frontend (Angular / TypeScript)
- **Encapsulación de Estado en Servicios**:
  - El estado global mutable (como el contenido del carrito) debe estar estrictamente encapsulado dentro de un servicio especializado (`CartService`).
  - Las señales mutables (`WritableSignal` como `cartSignal`) deben permanecer **privadas** (`private`).
  - Los componentes externos consumen el estado a través de señales expuestas como solo lectura (`readonly` mediante `.asReadonly()`), evitando modificaciones directas que evadan las reglas del negocio.
- **Invariantes y Reglas en el Cliente**:
  - Las mutaciones de estado deben ocurrir exclusivamente a través de métodos semánticos expuestos por el servicio (ej. `addToCart(book)` o `updateQuantity(bookId, qty)`).
  - Estos métodos deben validar las invariantes del negocio antes de realizar cualquier cambio en el estado (ej. verificar que no se exceda el stock máximo disponible: `Math.min(book.stockQuantity, quantity)`).

---

## 3. Principios SOLID
El código debe ser mantenible, legible y testeable en todo momento.

### En el Backend (C# / .NET)
- **Single Responsibility Principle (SRP - Responsabilidad Única)**:
  - Cada clase debe tener una sola razón para cambiar. Los controladores solo mapean peticiones HTTP; los Handlers solo orquestan el caso de uso; los repositorios solo guardan y leen datos; las entidades solo ejecutan lógica de negocio.
- **Open/Closed Principle (OCP - Abierto/Cerrado)**:
  - El código debe estar abierto a la extensión pero cerrado a la modificación. El flujo principal no debe verse modificado para agregar variaciones o reglas adicionales; estas deben inyectarse o manejarse extendiendo el comportamiento de los objetos de negocio.
- **Liskov Substitution Principle (LSP - Sustitución de Liskov)**:
  - Las implementaciones concretas deben ser perfectamente intercambiables por sus interfaces abstractas sin romper la funcionalidad de la aplicación. Esto es crítico para permitir la creación de Mocks en pruebas unitarias.
- **Interface Segregation Principle (ISP - Segregación de Interfaces)**:
  - Diseña interfaces pequeñas, enfocadas y cohesivas. No crees una única interfaz con decenas de métodos no relacionados que obliguen a los clientes a implementar métodos que no usan.
- **Dependency Inversion Principle (DIP - Inversión de Dependencias)**:
  - Los módulos de alto nivel no deben depender de los de bajo nivel, ambos deben depender de abstracciones. Utiliza siempre inyección de dependencias (`Dependency Injection`) por constructor. No instancies clases de infraestructura (como `DbContext` o clientes HTTP) directamente dentro de los Handlers.

### En el Frontend (Angular / TypeScript)
- **Single Responsibility Principle (SRP)**:
  - Los componentes de la UI solo deben manejar lógica de presentación (visualizar datos e interactuar con el usuario). Toda lógica pesada, cálculo matemático del negocio o interacción con servicios HTTP externos debe delegarse a servicios del Core (ej. `CartService` gestiona el estado en memoria, `OrderService` encapsula peticiones HTTP de órdenes).
- **Open/Closed Principle (OCP)**:
  - Usa señales reactivas calculadas (`computed()`) en los servicios del Core para derivar valores de negocio (ej. `cartTotalPrice`). Si cambia la regla de cálculo (ej. añadir impuestos o descuentos), la modificación se realiza únicamente en el servicio. Los componentes visuales consumen el cálculo y se actualizan solos sin necesidad de ser modificados.
- **Liskov Substitution Principle (LSP)**:
  - Los componentes deben depender de los contratos de servicio o interfaces tipadas de TypeScript. En pruebas unitarias (usando `vitest`), cualquier servicio real inyectado debe poder ser sustituido por una versión mockeada/falsa que cumpla el contrato, sin causar fallos en el comportamiento del componente.
- **Interface Segregation Principle (ISP)**:
  - Inyecta únicamente las dependencias estrictamente necesarias. Evita crear servicios monolíticos que hagan todo. Por ejemplo, `NavbarComponent` solo inyecta `CartService` para mostrar el contador de ítems, quedando completamente libre de acoplamientos con `HttpClient` o la API de órdenes.
- **Dependency Inversion Principle (DIP)**:
  - Utiliza el contenedor de Inversión de Control de Angular inyectando dependencias a través de `inject()` o mediante el constructor en componentes y servicios. Nunca instancies servicios directamente utilizando `new` dentro de un componente.

---

## 4. CQRS (Command Query Responsibility Segregation)
Las operaciones de lectura y escritura deben estar completamente segregadas.

### En el Backend (C# / .NET)
- **Comandos (Commands)**:
  - Representan intenciones de cambio de estado (ej. `CreateOrderCommand`, `UpdateStockCommand`).
  - Deben ser inmutables.
  - Sus Handlers correspondientes realizan las validaciones necesarias y ejecutan las mutaciones de estado llamando al dominio, para finalmente persistir los cambios a través de repositorios.
  - Pueden disparar eventos de integración (como a través de MassTransit) tras persistir la transacción con éxito.
- **Consultas (Queries)**:
  - Representan lecturas de información (ej. `GetOrdersQuery`, `GetInventoryQuery`).
  - No deben tener efectos secundarios ni alterar el estado del sistema.
  - Para optimizar el rendimiento, deben utilizar técnicas de lectura rápida y sin seguimiento de estado en la base de datos (por ejemplo, `.AsNoTracking()` en EF Core).
- **Separación Física y Estructural**:
  - Los archivos de comandos y consultas deben mantenerse organizados por "Features" (características/vertical slices). Cada feature debe encapsular su comando/consulta, su handler y sus modelos de respuesta en el mismo ámbito semántico.

### En el Frontend (Angular / TypeScript)
- **Segregación de Flujos de Lectura y Escritura**:
  - Separa claramente los flujos que leen datos del backend (Queries) de los que envían cambios de estado al servidor (Commands).
  - Los servicios HTTP deben reflejar esta segregación de manera semántica:
    - Las peticiones de consulta (ej. `getOrders()`, `fetchBooks()`) retornan flujos observables de solo lectura y no alteran directamente el estado global, a menos que actualicen un estado de almacenamiento local específico tras el refresco.
    - Las peticiones de escritura (ej. `placeOrder()`, `createBook()`) envían comandos al backend y actualizan el estado local de forma predecible tras el éxito (ej. vaciando el carrito y decrementando el stock de forma local).

---

## Verificación de Reglas
Antes de dar por completada cualquier tarea o refactorización en el backend o frontend:
1. **Ejecutar Pruebas Unitarias**: Asegurarse de que no existan regresiones en el backend (`dotnet test`) ni en el frontend (`npm test` o `npx vitest`).
2. **Revisar Acoplamiento**: Comprobar que no haya dependencias circulares y que las clases/componentes dependan únicamente de interfaces abstractas o servicios inyectados.
3. **Revisar Encapsulamiento**: Verificar que el estado de los modelos de dominio (C#) y señales de estado (Angular) no pueda ser alterado externamente de forma anímica.
4. **Validación de Parámetros**: Asegurar que las consultas y comandos cuenten con la validación de entrada correspondiente antes de ser procesados.
