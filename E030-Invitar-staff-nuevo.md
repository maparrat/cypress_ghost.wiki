# Estrategia Datos conocidos
En esta estrategia vamos a invitar un staff a un correo que sabemos que exite en este caso vamos a invitar a "migue.parra@bizagi.com"
Aca encontramos la primera incidencia ya que arroja un error inesperado :
![image](https://github.com/maparrat/cypress_ghost/assets/53950824/3bc603bd-308c-475b-ae88-1de3a7b1e506)
PDT: Esta prueba tiene sentido si es la primera vez que se invita dicho usuario por primera vez, si se desea repetir se debe eliminar la invitacion del staff. de lo contrario saldra algo por el estilo


![image](https://github.com/maparrat/cypress_ghost/assets/53950824/c2142be1-6895-43b2-ac79-0d49287374d6)

# Estrategia datos Aleatorio Dinámico:
En esta estrategia vamos a registrar correos aleatorios pero que sabemos que son correos validos
esto lo hacemos con faker .email()
![image](https://github.com/maparrat/cypress_ghost/assets/53950824/9f99d943-7494-459c-a11a-865ffcf2543d)


# Estrategia datos totalmente aleatorios

En esta vamos a llenar el campo email con un dato totalmente aleatorio con faker. y debemos esperar este comprotamiento

![image](https://github.com/maparrat/cypress_ghost/assets/53950824/d1606335-9cd7-40de-b777-46ef2838548b)

# VIDEO
https://youtu.be/dVg8i1OOkB8


