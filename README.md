<div align="center">

# 🍔 Fastfood Service

**API REST para gestionar pedidos de comida rápida, construida con estructuras de datos propias en lugar de colecciones de Java.**

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)

</div>

---

## ✨ ¿Qué hace?

Permite **registrar, consultar, cancelar y despachar pedidos**, y además obtener estadísticas y **deshacer la última operación**. Lo interesante es cómo funciona por dentro: toda la lógica se apoya en estructuras de datos implementadas a mano.

| Estructura | Dónde se usa |
|---|---|
| 🔗 **Lista enlazada simple** (`SinglyLinkedList`) | Almacena todos los pedidos registrados |
| 🚶 **Cola** (`PedidoQueue`) | Orden de despacho: el primero en llegar es el primero en salir |
| 📚 **Pila** (`HistorialStack`) | Historial de operaciones para poder hacer *rollback* |
| 🔁 **Recursividad** | Cálculo del monto total de los pedidos |

```mermaid
flowchart LR
    C["Cliente HTTP"] --> CT["PedidoController"]
    CT --> S["PedidoService"]
    S --> L["Lista enlazada<br/>(todos los pedidos)"]
    S --> Q["Cola<br/>(pendientes de despacho)"]
    S --> P["Pila<br/>(historial / rollback)"]
```

El ciclo de un pedido: nace como `REGISTRADO` → pasa a `DESPACHADO` (sale de la cola) o a `CANCELADO`, y cada movimiento se guarda en la pila para poder revertirlo. Al registrar un pedido se valida que `nombreCliente` y `descripcion` no estén vacíos y que `monto` sea mayor a 0.

---

## 🔌 Endpoints

Base: `http://localhost:8080/api/pedidos`

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/` | Registrar un nuevo pedido |
| `GET` | `/` | Listar todos los pedidos |
| `GET` | `/{id}` | Obtener un pedido por id |
| `DELETE` | `/{id}` | Cancelar un pedido |
| `POST` | `/despachar` | Despachar el siguiente pedido de la cola |
| `GET` | `/estadisticas` | Totales, montos y conteo por estado |
| `GET` | `/total-recursivo` | Monto total calculado con recursividad |
| `POST` | `/rollback` | Deshacer la última operación |

**Ejemplo**

```bash
curl -X POST http://localhost:8080/api/pedidos \
  -H "Content-Type: application/json" \
  -d '{"nombreCliente": "Ana", "descripcion": "Combo doble con papas", "monto": 129.50}'
```

```json
{
  "id": 1,
  "nombreCliente": "Ana",
  "descripcion": "Combo doble con papas",
  "monto": 129.5,
  "estado": "REGISTRADO"
}
```

Los errores devuelven un cuerpo `{"error": "..."}` con el código adecuado: `400` (datos inválidos), `404` (pedido inexistente) y `409` (no hay pedidos por despachar o nada que revertir).

---

## 📖 Documentación interactiva

Con la app corriendo, la documentación de la API está disponible en:

- **Scalar UI:** <http://localhost:8080/scalar>
- **OpenAPI (JSON):** <http://localhost:8080/v3/api-docs>

---

## 🚀 Cómo ejecutarlo

**Requisitos:** JDK 21 y Maven (o el wrapper incluido).

```bash
git clone https://github.com/LeonardoDiazz/fastfood-service.git
cd fastfood-service
./mvnw spring-boot:run        # en Windows: mvnw.cmd spring-boot:run
```

La API queda en `http://localhost:8080`. Los datos viven **en memoria**: se reinician al detener la aplicación.

---

## 🗂️ Estructura

```text
src/main/java/com/example/fastfood_service/
├── controller/      PedidoController (endpoints REST)
├── service/         PedidoService (reglas de negocio)
├── datastructures/  SinglyLinkedList · PedidoQueue · HistorialStack
└── model/           Pedido · HistorialOperacion
```

---

## 🧠 Lo que practiqué

- Diseño de una **API REST** con Spring Boot (capas controller / service / model).
- Implementación manual de **lista enlazada, cola y pila**, y su uso en un caso real.
- **Rollback** de operaciones con una pila de historial.
- Manejo de errores HTTP con respuestas consistentes.
- Documentación de la API con **OpenAPI**.

---

## 👤 Autor

**Leonardo Díaz Espinosa** · Estudiante de Desarrollo de Software Multiplataforma, UTEZ
[GitHub](https://github.com/LeonardoDiazz)
