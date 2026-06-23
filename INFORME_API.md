# INFORME MONOGRÁFICO: Pruebas de API REST

**Sistema Analizado:** Módulo de Gestión de Usuarios/Estudiantes (Simulación con Reqres.in)
**Objetivo:** Validar el comportamiento del servidor ante peticiones CRUD mediante Postman y código automatizado.

## 1. Análisis y Documentación de Endpoints (Ejecución en Postman)

### Caso 01: Listar todos los estudiantes matriculados
* **URL del endpoint:** `https://reqres.in/api/users?page=1`
* **Método HTTP:** `GET`
* **Parámetros enviados:** `page=1` (Query Parameter)
* **Código de estado esperado:** `200 OK`
* **Respuesta obtenida:** Objeto JSON con el arreglo `data` conteniendo la lista de usuarios.

### Caso 02: Consultar detalle de un estudiante específico
* **URL del endpoint:** `https://reqres.in/api/users/2`
* **Método HTTP:** `GET`
* **Parámetros enviados:** Cabecera de autorización `x-api-key`.
* **Código de estado esperado:** `200 OK`
* **Respuesta obtenida:** JSON con los datos exactos del usuario con ID 2.

### Caso 03: Estudiante no encontrado (Validación de error)
* **URL del endpoint:** `https://reqres.in/api/users/999`
* **Método HTTP:** `GET`
* **Parámetros enviados:** Cabecera de autorización `x-api-key`.
* **Código de estado esperado:** `404 Not Found`
* **Respuesta obtenida:** `{}` (Objeto vacío, validando el correcto manejo de excepciones).

### Caso 04: Registrar un nuevo perfil de estudiante
* **URL del endpoint:** `https://reqres.in/api/users`
* **Método HTTP:** `POST`
* **Parámetros enviados (Body JSON):** ```json
  {
      "name": "Carlos Leonardo",
      "job": "Estudiante de Ingeniería de Sistemas"
  }