# SampleVault

Basado en la [consigna de la cátedra](docs/CONSIGNA.md).

SampleVault es una aplicación web diseñada para la gestión profesional de librerías de sonido.

## Contexto
Proyecto académico grupal (equipo de tres personas), desarrollado sobre una base provista por la cátedra Tecnologías Informáticas B de la Facultad de Ingeniería, UNMdP.

El primer commit del historial contiene esa base, subida por uno de los integrantes al crear el repositorio. Por eso `git blame` le atribuye buena parte del código que en realidad proviene de la cátedra.

## Tecnologías utilizadas

### Backend
* Node.js & Express
* Multer - subida de archivos binarios
* MySQL/MariaDB

### Frontend
* Vanilla JavaScript
* W3.CSS - framework CSS ligero

### Seguridad

* JWT - autenticación de solicitudes al servidor

---

## Mi aporte

### Problema
*Referencia: [apiService.js](frontend/js/services/apiService.js)*
El sistema implementa un apiService propio para realizar las llamadas al servidor, que será utilizado por los controladores del frontend. El mismo arma la ruta a la que desea acceder el controlador, construye el objeto de configuración de la solicitud (método, encabezados, cuerpo) y recibe la respuesta.
El problema era que este servicio no manejaba de manera dedicada el caso en que el token fuera inválido o estuviera expirado, lo que implicaría un logout automático y un aviso por popup con redirección a ventana de login.

### Solución
Como se desarrolla en el archivo referido, había varias alternativas para manejar el correcto flujo de ejecución (debido a la asincronía de la respuesta y la necesidad de un logout con aviso sincrónico). Mi solución elegida fue lanzar un evento personalizado de token no autenticado que fuera manejado por un [handler global](frontend/js/components/unauthenticatedHandler.js) en el script principal del frontend, a la vez que se lanzaba una promesa vacía para frenar la ejecución asincrónica del request. Esta promesa no implica un memory leak: al no quedar referencias a ella, el garbage collector puede liberarla. Incluso sin contar con eso, el logout redirige al login y la recarga de la página destruye el contexto de ejecución actual, junto con la promesa.
Así, se logra centralizar el manejo de errores de autenticación sin acoplar el servicio a la navegación o a la UI.

### Corrección en la eliminación de usuarios
*Referencia: [userRepo.js](backend/repositories/userRepo.js)*

Leyendo el código base detecté que el método `delete` devolvía `true` de forma fija: eliminar un usuario inexistente se informaba como exitoso y la respuesta 404 del controlador nunca se ejecutaba. Lo cambié para que dependa de `affectedRows`. Mi primera versión leía mal la respuesta del driver y provocaba un error 500, que quedó resuelto en un commit posterior: cuando el procedimiento almacenado solo ejecuta un `DELETE`, la respuesta es un `ResultSetHeader` y no un arreglo de filas.

### Test de token modificado
*Referencia: [authTests.js](frontend/js/tests/authTests.js)*

Escribí una prueba que inicia sesión, altera el token agregándole un carácter y verifica que una ruta protegida responda 401, es decir, que el servidor rechace una firma inválida. Se ejecuta desde la página de pruebas (`NODE_ENV=testing`).

### Mejoras potenciales
* Implementar un refresh token mediante cookies.
* Proteger los audios: hoy `/uploads` se sirve como contenido estático sin verificar el token, por lo que cualquiera que conozca la URL de un archivo puede descargarlo. Como el elemento `<audio>` no envía el encabezado `Authorization`, se podría resolver con URLs firmadas de corta duración o con autenticación por cookies.

---

## Cómo ejecutarlo

### Requisitos
* Node.js 18 o superior (probado con Node.js 22)
* MySQL o MariaDB en ejecución (probado con MariaDB)

### 1. Base de datos
Desde la raíz del proyecto, abrir el cliente con un usuario administrador y ejecutar el script:

```bash
mysql -u root -p
```

```sql
SOURCE backend/config/init.sql;
```

> **Atención:** el script elimina y vuelve a crear la base `samplevault`.

### 2. Variables de entorno
Crear el archivo `backend/.env`:

```text
PORT=3000
DB_HOST=localhost
DB_USER=samplevault
DB_PASS=samplevault
DB_NAME=samplevault
JWT_SECRET=reemplazar_por_una_clave_larga_y_aleatoria
NODE_ENV=production
```

El frontend asume el puerto 3000 para reproducir los audios.

### 3. Servidor

```bash
cd backend
npm install
npm start
```

Abrir http://localhost:3000. El script crea dos usuarios de prueba, solo para desarrollo local: `admin` (administrador) y `pepe` (productor), ambos con contraseña `12345`.

Con `NODE_ENV=testing`, la página principal muestra las pruebas del frontend.
