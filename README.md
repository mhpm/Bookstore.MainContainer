# 📚 Bookstore Microservices Portal

¡Bienvenido al repositorio central del proyecto **Bookstore**! Esta es una aplicación web moderna diseñada bajo una arquitectura de microservicios desacoplada, utilizando **Angular 22** en el frontend y **.NET 10** en el backend.

El proyecto está diseñado bajo estrictos principios de desarrollo de software, tales como **Clean Architecture**, **Domain-Driven Design (DDD)**, **SOLID** y **CQRS (Command Query Responsibility Segregation)**.

---

## 🗺️ Diagrama de Arquitectura y Flujo

La aplicación se compone de un frontend cliente y dos microservicios que se comunican de forma asíncrona mediante un bus de eventos:

```mermaid
graph TD
    %% Frontend Layer
    subgraph Frontend [Capa de Presentación UI]
        Angular[Angular 22 Frontend<br/>Puerto: 4200]
    end

    %% API / Service Layer
    subgraph Services [Microservicios Backend]
        InventoryAPI[Inventory Service API<br/>Puerto: 8081]
        OrderAPI[Order Service API<br/>Puerto: 8082]
    end

    %% Event Bus Layer
    subgraph Messaging [Cola de Mensajería]
        RabbitMQ[RabbitMQ Event Bus<br/>MassTransit]
    end

    %% Database Layer
    subgraph Databases [Persistencia Cloud]
        SupabaseInv[(PostgreSQL - Supabase<br/>DB de Inventario)]
        SupabaseOrd[(PostgreSQL - Supabase<br/>DB de Pedidos)]
    end

    %% Connections
    Angular -->|HTTP Requests| InventoryAPI
    Angular -->|HTTP Requests| OrderAPI
    
    InventoryAPI -->|EF Core / Supabase Connection| SupabaseInv
    OrderAPI -->|EF Core / Supabase Connection| SupabaseOrd

    OrderAPI -->|1. Publica: OrderCreatedEvent| RabbitMQ
    RabbitMQ -->|2. Consume y actualiza stock| InventoryAPI
```

---

## 🛠️ Stack Tecnológico

### Frontend
- **Framework**: Angular 22 (Standalone Components).
- **Estilos**: CSS Vanilla con variables dinámicas, soporte nativo de modo oscuro (dark mode) y diseño adaptativo.
- **Internacionalización (i18n)**: `@ngx-translate/core` v18 y `@ngx-translate/http-loader` v18.
- **Pruebas**: Vitest + Angular testing library.

### Backend (.NET Microservices)
- **Framework**: .NET 10 / ASP.NET Core Web API.
- **Persistencia**: Entity Framework Core 10 con bases de datos PostgreSQL independientes.
- **Mensajería (Event-Driven)**: MassTransit utilizando **RabbitMQ** como message broker para la comunicación entre microservicios (desacoplamiento de transacciones).
- **Pruebas**: xUnit + Mocks (NSubstitute/Moq).

### Infraestructura y Cloud
- **Base de Datos**: PostgreSQL alojado en [Supabase](https://supabase.com/).
- **Message Broker**: RabbitMQ alojado localmente en desarrollo (Docker) y [CloudAMQP](https://www.cloudamqp.com/) en producción.
- **Alojamiento (Hosting)**: Desplegado en [Render.com](https://render.com/).

---

## 📁 Estructura del Directorio

```bash
Bookstore/
├── .agents/                    # Reglas e instrucciones detalladas para Agentes de IA
│   └── AGENTS.md               # Definición de arquitectura limpia, DDD, SOLID y CQRS
├── Bookstore.Frontend/         # Cliente web Angular 18 SPA
│   ├── public/assets/i18n/     # Archivos JSON de traducción en/es
│   └── src/app/                # Componentes Standalone (features, shared, core)
├── Bookstore.InventoryService/ # Microservicio de Gestión de Inventario de Libros
│   ├── src/InventoryService/   # Código fuente de la API (.NET)
│   └── tests/                  # Pruebas unitarias xUnit
├── Bookstore.OrderService/     # Microservicio de Creación y Consulta de Pedidos
│   ├── src/OrderService/       # Código fuente de la API (.NET)
│   └── tests/                  # Pruebas unitarias xUnit
├── Bookstore.Shared/           # Biblioteca compartida (Eventos comunes como OrderCreatedEvent)
├── docker-compose.yml          # Coordinador de contenedores locales (Postgres, RabbitMQ, APIs)
└── deployment.md               # Documentación y URLs de despliegue en producción
```

---

## 📐 Directrices de Diseño y Arquitectura

El desarrollo sigue las reglas definidas en el manual interno de arquitectura [.agents/AGENTS.md](file:///c:/Users/miche/Desktop/Bookstore/.agents/AGENTS.md):

1. **Clean Architecture**:
   - **Backend**: Separación estricta de capas (`Domain` → `Application` → `Infrastructure` → `Presentation`).
   - **Frontend**: Separación en `Core` (Servicios HTTP y Estado en memoria como `CartService`), `Shared` (Componentes comunes sin estado de negocio) y `Features` (Pantallas y módulos específicos de negocio).
2. **Domain-Driven Design (DDD)**:
   - Entidades ricas con estado interno encapsulado (sin setters públicos).
   - Colecciones internas de agregados expuestas únicamente como de solo lectura (`IReadOnlyCollection`).
   - Señales mutables del frontend protegidas como privadas, exponiéndose de solo lectura (`.asReadonly()`).
3. **Principios SOLID**: Responsabilidad Única (SRP), Inversión de Dependencias (DIP) mediante inyección en constructores (`inject()`), y extensibilidad limpia.
4. **CQRS**: Separación física y semántica de las operaciones de escritura (Commands) y lectura (Queries).

---

## 🚀 Guía de Desarrollo Local

### 1. Requisitos Previos
- **Node.js**: v22 o superior.
- **.NET SDK**: v10 o superior.
- **Docker & Docker Compose** (instalado y corriendo).

### 2. Clonar los Repositorios del Proyecto
Este repositorio actúa como el orquestador central del proyecto. Para que funcione correctamente, debes clonar los siguientes repositorios de frontend, servicios y biblioteca compartida **dentro de la carpeta raíz de este proyecto** (la misma carpeta donde se encuentra este [README.md](file:///c:/Users/miche/Desktop/Bookstore/README.md) y [docker-compose.yml](file:///c:/Users/miche/Desktop/Bookstore/docker-compose.yml)).

Asegúrate de clonar cada uno con el nombre de carpeta exacto especificado a continuación para que la configuración de Docker Compose y el compilador de .NET puedan resolver las dependencias locales:

*   **Frontend (Angular SPA)**:
    *   **Repositorio**: `https://github.com/mhpm/BookStore.Frontend`
    *   **Comando**:
        ```bash
        git clone https://github.com/mhpm/BookStore.Frontend Bookstore.Frontend
        ```
    *   **Descripción**: La interfaz web interactiva para el usuario. Permite explorar libros en el catálogo, agregar y actualizar artículos del carrito de compras (con lógica reactiva mediante Angular Signals) y realizar el checkout.
*   **Inventory Service (Microservicio de Inventario)**:
    *   **Repositorio**: `https://github.com/mhpm/Bookstore.InventoryService`
    *   **Comando**:
        ```bash
        git clone https://github.com/mhpm/Bookstore.InventoryService Bookstore.InventoryService
        ```
    *   **Descripción**: Microservicio backend en .NET 10 encargado del catálogo de libros, almacén de stock y control de existencias. Escucha eventos asíncronos en RabbitMQ para decrementar el stock cuando se procesa una compra.
*   **Order Service (Microservicio de Pedidos)**:
    *   **Repositorio**: `https://github.com/mhpm/Bookstore.OrderService`
    *   **Comando**:
        ```bash
        git clone https://github.com/mhpm/Bookstore.OrderService Bookstore.OrderService
        ```
    *   **Descripción**: Microservicio backend en .NET 10 responsable de procesar los pedidos, registrar detalles de facturación/dirección, y publicar eventos del negocio como `OrderCreatedEvent` tras una compra exitosa.
*   **Shared Library (Biblioteca Compartida)**:
    *   **Repositorio**: `https://github.com/mhpm/Bookstore.Shared`
    *   **Comando**:
        ```bash
        git clone https://github.com/mhpm/Bookstore.Shared Bookstore.Shared
        ```
    *   **Descripción**: Biblioteca de clases en .NET que unifica la definición de eventos de integración compartidos entre los servicios de pedidos e inventario, permitiendo que la mensajería mediante MassTransit esté fuertemente tipada.

### 3. Levantar la Infraestructura Backend
Ejecuta el siguiente comando en la raíz del proyecto para iniciar las bases de datos locales, el broker de RabbitMQ y las APIs backend:

```bash
docker-compose up --build
```

Esto desplegará los siguientes servicios en tu máquina local:
- **PostgreSQL** (Puerto `5432` de desarrollo)
- **RabbitMQ Console** (Mensajería en `5672`, Consola administrativa en [http://localhost:15672](http://localhost:15672) con usuario `guest` / `guest`)
- **Inventory Service API** (Disponible en [http://localhost:8081](http://localhost:8081))
- **Order Service API** (Disponible en [http://localhost:8082](http://localhost:8082))

### 4. Levantar el Frontend Angular
En otra terminal, navega al directorio del cliente Angular e inicia el servidor de desarrollo:

```bash
cd Bookstore.Frontend
npm install
npm start
```

El frontend estará disponible en **[http://localhost:4200](http://localhost:4200)**, y apuntará automáticamente a las APIs locales configuradas en `src/environments/environment.development.ts`.

---

## 🧪 Ejecución de Pruebas

Para asegurar la calidad del código y evitar regresiones:

*   **Pruebas del Backend (.NET)**:
    ```bash
    dotnet test
    ```
*   **Pruebas del Frontend (Vitest)**:
    ```bash
    cd Bookstore.Frontend
    npm test
    ```

---

## ☁️ Información de Despliegue en Producción

La infraestructura en la nube está completamente configurada y automatizada en Render:

- **Frontend URL**: [https://bookstore-frontend-hv2i.onrender.com](https://bookstore-frontend-hv2i.onrender.com)
- **Inventory API URL**: [https://inventory-service-dj55.onrender.com](https://inventory-service-dj55.onrender.com)
- **Order API URL**: [https://order-service-cm22.onrender.com](https://order-service-cm22.onrender.com)

Para más detalles sobre las variables de entorno de producción y bases de datos alojadas en Supabase, consulte el archivo [deployment.md](file:///c:/Users/miche/Desktop/Bookstore/deployment.md).
