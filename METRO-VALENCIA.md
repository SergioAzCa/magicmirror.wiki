# Funcionamiento
El funcionamiento de la aplicación de MetroValencia es la siguiente:

Existe un **CRONTAB** en la raspberry:

`0 6 * * *  /usr/bin/python /home/pi/python/descargapdfMetro.py`

 el cual cada día a las 6:00 descargara un pdf ejecutando este código desde /home/pi/python/descargapdfMetro.py y guardandolo en /home/pi/PDF.

Este archivo lee el destino y el origen de las estaciones de la raspberry local en postgres.



