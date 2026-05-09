# Prueba 


1. Instala las dependencias de JavaScript (frontend):
   ```
   cd preuba-frontend
   npm install
   npm run dev
   ```
Configuracion del frontend
Crea un archivo .env y escribe la variable aPI_URL:
```
API_URL=http://prueba.test/api/ o http://localhost:8000/api/
```
Pasos para el backend
2. Copia el archivo de configuración de entorno:
   ```
   cp .env.example .env
   ```

5. Genera la clave de la aplicación:
   ```
   php artisan key:generate
   ```

6. Configura la base de datos en `.env` y ejecuta las migraciones:
   ```
   php artisan migrate
   ```

7. Ejecuta los seeders para poblar la base de datos:
   ```
   php artisan db:seed
   ```

8. Inicia el servidor de desarrollo:
   ```
   php artisan serve
   ```


