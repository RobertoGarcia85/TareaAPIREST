# 📘 API REST de Estudiantes (Express.js)

## 📌 Descripción

Este proyecto consiste en la creación de una **API REST** utilizando **Node.js y Express.js**, la cual permite gestionar una lista de estudiantes almacenados en memoria (datos quemados en un array de JavaScript).

La API implementa operaciones CRUD completas mediante los métodos HTTP:

- GET (consultar)
- POST (crear)
- PUT (actualizar)
- DELETE (eliminar)

⚠️ **Importante:**  
No se utiliza base de datos. Cada vez que el servidor se reinicia, los datos vuelven a su estado inicial.

---

## 🚀 Cómo ejecutar el proyecto

### ✅ 1. Instalar dependencias
1. pnpm init o install
2. creación de carpeta: src
3. creación de archivo: src/index.js
4. agregar servidor express: pnpm add express
5. agregar otra dependencia para que el servidor actualice automaticamente los cambios:
    pnpm add -D nodemon
6. agregar una instrucción en el archivo package.json, en debug "start:" nodemon src/index.js
7. crear un archivo: nodemon.json con el siguien codigo:
    {
    "watch": ["src"],
    "ext": "js",
    "ignore": ["node_modules"],
    "exec": "node src/index.js"
}
8. ejecutar el servidor: pnpm start


## ENDPOINTS DISPONIBLES

| Método | Endpoint | Descripción |
|--------|---------|-------------|
| GET | `/students` | Obtener todos los estudiantes |
| GET | `/students/:id` | Obtener un estudiante por ID |
| POST | `/students` | Crear un nuevo estudiante |
| PUT | `/students/:id` | Actualizar un estudiante |
| DELETE | `/students/:id` | Eliminar un estudiante |

🛠️ Tecnologías usadas

Node.js
Express.js
pnpm
Nodemon
HTTPie

👨‍💻 Autor
Roberto Antonio Garcia Machado