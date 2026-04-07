# Urban Routes - QA Testing Project (Sprint 4: API Testing)

## 📋 Descripción
Este proyecto representa la fase de pruebas de interfaz de programación de aplicaciones (API) para el ecosistema de **Urban Routes**. En este cuarto sprint, el objetivo fue validar la comunicación entre el cliente y el servidor, asegurando que los endpoints procesen correctamente los datos de entrada, respeten las reglas de negocio y retornen los códigos de estado HTTP adecuados.

## 🛠️ Herramientas y Tecnicas
* **Protocolos:** HTTP/1.1 (REST).
* **Formatos de Datos:** JSON (JavaScript Object Notation).
* **Métodos Validados:** POST (Creación y consulta de recursos).
* **Validaciones Técnicas:** Códigos de estado (200 OK, 400 Bad Request, 404 Not Found), verificación de tipos de datos y límites de parámetros.

## 🗂️ Contenido del Repositorio
* `Pruebas de API_Ejercicio.csv`: Matriz detallada con 35 casos de prueba que cubren:
    * **Gestión de Kits:** Validación de adición de productos a kits existentes e inexistentes.
    * **Lógica de Delivery:** Pruebas del método `/order-and-go/v1/delivery` analizando tiempos de entrega, conteo de productos y peso total.
    * **Seguridad y Tipado:** Verificación de comportamiento ante campos vacíos, strings en campos numéricos y valores fuera de rango.

## 🧪 Cobertura de Pruebas
1.  **Validación de Endpoints:** Comprobación de rutas y parámetros de ruta (path params) para la gestión de productos.
2.  **Pruebas de Carga Negativa:** Envío de cuerpos (bodies) con formatos incorrectos o valores extremos para evaluar la robustez del servidor.
3.  **Lógica de Negocio en API:** Verificación de que el sistema bloquee entregas cuando el peso o el tiempo solicitado exceden los límites permitidos.
4.  **Integridad de JSON:** Aseguramiento de que las respuestas contengan los campos obligatorios y tipos de datos correctos.

## 🚀 Resultados Clave
* Identificación de discrepancias en la validación de campos con valores excesivamente altos.
* Detección de fallos en la lógica de horarios de entrega permitidos.
* Fortalecimiento de la documentación técnica para la integración frontend-backend.

---
*Proyecto especializado en Backend Testing y Validación de Microservicios.*
