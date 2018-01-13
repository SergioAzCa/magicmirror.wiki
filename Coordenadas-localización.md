En primer lugar explicar que para  obtener el tiempo en una determinada ubicación por la API de Dark Sky, tenemos que añadir un registro de latitud y longitud en la base de datos.

Se ha creado un  **CRONTAB**:
`0 6 * * *  /usr/bin/python /home/pi/python/latlong.py`

Para lanzar un código en python que lee este registro de la base de datos y crea un archivo .txt en el repositorio de la RPI, así desde el JS de la aplicación poder leer las coordenadas automáticamente sin hacer falta AJAX.