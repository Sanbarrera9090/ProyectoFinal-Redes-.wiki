#VIDEO
https://unisabanaedu-my.sharepoint.com/:v:/r/personal/juanmarlo_unisabana_edu_co/Documents/Recordings/Llamada%20con%20Cristian%20y%201%20m%C3%A1s-20221101_095254-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4?csf=1&web=1&e=zEgaZd

_Nota aclaratoria hubo un problema con el archivo final y es que algunas cosas se dañaron al momento de guardar entonces este video esta grabado antes de la tragedia _

# Síntesis de la metodología seguida para el montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer

***
* Se realizo la construccion de la topologia fisica de la red de area local. para esto ubicamos los PC's, seguido de esto los switches y por ultimo el server y un router. para la conexion se utilizo UTP(copper straight-Through y copper cross-over). 

![WhatsApp Image 2022-10-30 at 23 40 51](https://user-images.githubusercontent.com/78422799/198932749-d41ccd1a-223b-4f22-8c45-2d988abc3588.jpeg)

![WhatsApp Image 2022-10-30 at 23 42 11](https://user-images.githubusercontent.com/78422799/198933707-e764ec6d-6151-4c3f-9465-0aaee50adb25.jpeg)

![WhatsApp Image 2022-10-30 at 23 42 32](https://user-images.githubusercontent.com/78422799/198933714-b80b64a2-ab09-4cd3-83d0-cd07445c1ce0.jpeg)

![WhatsApp Image 2022-10-30 at 23 42 55](https://user-images.githubusercontent.com/78422799/198933761-904df3ce-d196-48a0-b875-cc887f6205de.jpeg)




* Se realizo el subneteo para los clientes que se requerian (254) por medio de VLAN basada en la IP dada.

![WhatsApp Image 2022-10-31 at 00 34 09](https://user-images.githubusercontent.com/78422799/198938578-ef4424e8-6c41-4320-81c3-4087e735e015.jpeg)

*Se utilizó como base el lab pasado*

* Los Switches se configuraron con las diferentes VLAN's teniendo en cuenta la tabla guia junto con el protocolo trunking. 

![WhatsApp Image 2022-10-31 at 00 35 11](https://user-images.githubusercontent.com/78422799/198938723-d311c9e1-6fdd-470c-b18a-3e28b82eb4a3.jpeg)

![WhatsApp Image 2022-10-31 at 00 36 27](https://user-images.githubusercontent.com/78422799/198938907-69e5730a-111e-43a7-af82-387566949a4d.jpeg)



* Configuramos el router creando subinterfaces para cada VLAN aplicándole una Gateway correspondiente a su subneteo.

![WhatsApp Image 2022-10-31 at 00 37 27](https://user-images.githubusercontent.com/78422799/198939096-538eeb40-08de-4183-976e-1a0e59de7af2.jpeg)


![WhatsApp Image 2022-10-31 at 00 37 41](https://user-images.githubusercontent.com/78422799/198939106-0c38421a-a6b9-4129-be43-b5f1a83756d1.jpeg)


* Se configuro la red "Servidores" iniciando con el Subneteo para 30 clientes utilizando la IP inicial y se realizo la correspondiente conexión utilizando cableado tipo UTP.

\
![images-2](https://user-images.githubusercontent.com/78422799/198939242-b1e0f76e-753c-4c3c-8faf-e6d6ad467ba3.jpeg)



