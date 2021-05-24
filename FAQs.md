En esta página recopilaremos la solución a los problemas más habituales que vayan apareciendo a los usuarios de Minino-TDE

# Recuperar panel inferior

Si por error eliminas el panel inferior de Minino en el que, entre otros, se muestra el botón de menú, el de apagado y la hora, siempre puedes recuperarlo:

![](https://i.imgur.com/hBekTYS.png)



1. Abriendo una terminal (deberás pulsar simultáneamente `CTRL+ALT+F2`) 
1. Escribiendo el comando `minino-restore-defaults`
1. y pulsando Enter (o retorno de carro)

![](https://user-images.githubusercontent.com/604744/109041935-e0fe4480-76cf-11eb-8b80-e0870cad3d3c.png)

Pulsa el botón "Restaurar" y sigue las indicaciones que te aparecerán en pantalla.

Para que los cambios surtan efecto, deberás cerrar sesión y volver a entrar por lo que escribe (en la misma terminal que tienes abierta) un `lxde-logout`

![](https://user-images.githubusercontent.com/604744/109042085-1145e300-76d0-11eb-92a2-16a344b86145.png)

Cuando vuelvas a entrar, tendrás tu panel inferior en su sitio 👍🏻 

# Actualizar de una versión anterior a la versión Minino TDE Rolling (autoactualizable en el tiempo) 

1. Abrir una terminal y ejecutar el siguiente código, uno por línea:

`git clone https://github.com/aosucas499/minino-tde`

`cd minino-tde`

`./updateToRolling.sh`

![](https://user-images.githubusercontent.com/72696244/119392112-96409880-bccf-11eb-985c-840f87d89231.png)

2. Nos pedirá la contraseña del usuario que estamos utilizando, la introduciremos y pulsaremos la tecla "Enter".

![](https://user-images.githubusercontent.com/72696244/119392128-9b9de300-bccf-11eb-81a5-b8cfcad09fe4.png)

3. Nos preguntará si queremos actualizar a la nueva versión. Pulsaremos en "Sí".

![](https://user-images.githubusercontent.com/72696244/119392136-9e003d00-bccf-11eb-8d2a-757603e8609a.png)

4. Por último, nos avisará de que el equipo se va a reiniciar, dejamos que lo haga y a continuación iniciará el sistema totalmente actualizado a la versión "rolling".