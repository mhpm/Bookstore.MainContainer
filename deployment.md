# Documentación de Despliegue - Bookstore Application

Este documento describe la arquitectura y configuración de despliegue en producción de la aplicación Bookstore.

## Arquitectura de Despliegue en la Nube

La aplicación utiliza un esquema de arquitectura distribuida compuesto por microservicios en .NET, una interfaz en Angular y una cola de mensajería asíncrona.

```mermaid
graph TD
    Frontend[Angular Frontend<br/>Render.com] -->|HTTP Requests| Inventory[Inventory Service<br/>Render.com]
    Frontend -->|HTTP Requests| Order[Order Service<br/>Render.com]
    Order -->|Publica eventos| Rabbit[CloudAMQP<br/>RabbitMQ Managed]
    Rabbit -->|Consume eventos| Inventory
```

---

## 1. Cola de Mensajería: RabbitMQ (CloudAMQP)

Para la comunicación asíncrona y desacoplada entre microservicios (por ejemplo, el evento `OrderCreatedEvent` publicado por el `OrderService` para que el `InventoryService` decremente el stock), se utiliza **RabbitMQ** alojado en la plataforma de nube administrada **CloudAMQP**.

*   **Proveedor**: [CloudAMQP](https://www.cloudamqp.com/)
*   **Plan**: Plan Gratuito (*"Little Lemur"* / *"Loyal Lemming"*), que ofrece una instancia compartida ideal para desarrollo y pruebas.
*   **Protocolo**: AMQP / AMQPS (seguro).

---

## 2. Microservicios (Render.com)

Los microservicios backend en .NET se encuentran desplegados como **Web Services** independientes en la plataforma **Render.com**. Render compila el código fuente basándose en los `Dockerfile` del proyecto y expone los servicios de forma pública con certificados SSL automáticos.

*   **Servicio de Inventario (InventoryService)**
    *   **Plataforma**: Render.com (Web Service)
    *   **URL de Producción (API)**: [https://inventory-service-dj55.onrender.com](https://inventory-service-dj55.onrender.com)
*   **Servicio de Pedidos (OrderService)**
    *   **Plataforma**: Render.com (Web Service)
    *   **URL de Producción (API)**: [https://order-service-cm22.onrender.com](https://order-service-cm22.onrender.com)

---

## 3. Frontend Angular (Render.com)

El frontend de Angular (`Bookstore.Frontend`) se compila para producción e interactúa de forma directa con las APIs desplegadas. Está desplegado como un **Static Site** o **Web Service** en Render.

*   **Frontend (Bookstore.Frontend)**
    *   **Plataforma**: Render.com (Static Site / Web Service)
    *   **URL de Producción**: [https://bookstore-frontend-hv2i.onrender.com](https://bookstore-frontend-hv2i.onrender.com)

Las variables de entorno en producción apuntan dinámicamente a los servicios desplegados a través de `src/environments/environment.ts`.

---

## Desarrollo Local

### 1. Infraestructura Backend (Docker Compose)

Para levantar la base de datos y la cola de mensajería (y opcionalmente los microservicios backend) de forma local, ejecuta:

```bash
docker-compose up --build
```

Esto desplegará contenedores locales para:
*   **PostgreSQL** (puerto `5432`)
*   **RabbitMQ** (puertos `5672` de mensajería y `15672` de consola de administración con usuario/contraseña `guest` / `guest`)
*   **Inventory Service** (puerto `8081`)
*   **Order Service** (puerto `8082`)

### 2. Frontend Angular

Para ejecutar el frontend localmente y que apunte a tus servicios locales:

1. Abre una terminal y navega a la carpeta del frontend:
   ```bash
   cd Bookstore.Frontend
   ```
2. Instala las dependencias del proyecto:
   ```bash
   npm install
   ```
3. Ejecuta el servidor de desarrollo local:
   ```bash
   npm start
   ```

El servidor local se levantará por defecto en [http://localhost:4200](http://localhost:4200), y utilizará las variables definidas en `src/environments/environment.development.ts` para conectar con las APIs locales (`http://localhost:8081` y `http://localhost:8082`).
