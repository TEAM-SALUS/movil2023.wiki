#34 Diagrama de Clases 
* IVAN DIDIER MEIER
![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/104035848/9c01a057-4711-4750-968f-360f892b31e7)

# Tareas #TK SPRINT 1 06/09/2023 - 29/09/2023
* IAN VÁZQUEZ - #TK20 Creo Diagrama Entidad-Relación 
![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/93283777/5f07c998-bbb6-45f2-ab2c-3a9db722d505)

* #TK18 Crear DER JEOrellano https://drive.google.com/file/d/1Yf3tGmtaZ3enE4xXPZ2tt9gEw7mK3vEj/view?usp=sharing
![DER_Martin_Odelpng](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/95329694/c6c7285c-80f6-4621-ab7e-e83b392b97b5)

#40 Casos de Uso 

Diagrama de Caso de Uso
Un caso de uso es una clasificación de comportamiento que especifica una unidad de funcionalidad completa y que está realizada por uno o más sujetos que se relacionan con el caso de uso colaborando para ello con uno o más actores y que produce un resultado que tiene alguna utilidad para cualquier de esos actores
Cada caso de uso proporciona uno o más escenarios que indican cómo debería interactuar el sistema con el usuario o con otro sistema para conseguir un objetivo específico. Normalmente, en los casos de usos se evita el empleo de jergas técnicas, prefiriendo en su lugar un lenguaje más cercano al usuario final. En otras palabras, un caso de uso es una secuencia de interacciones que se desarrollarán entre un sistema y sus actores en respuesta a un evento que inicia un actor principal sobre el propio sistema. Los diagramas de casos de uso sirven para especificar la comunicación y el comportamiento de un sistema mediante su interacción con los usuarios y/u otros sistemas. O lo que es igual, un diagrama que muestra la relación entre los actores y los casos de uso en un sistema. Una relación es una conexión entre los elementos del modelo.
Comenzamos por mostrar los actores que intervienen en nuestro sistema (Fig. N°1), que son: Usuario Médico (UM), Usuario Paciente (UM), Usuario Secretaria  y Usuario Administrador (ADM). 

![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/106833817/2e590b4c-71ec-4b31-9ae2-11ec4470139f)



Para una mejor organización, los casos de uso se estructuraron en paquetes, de acuerdo a la funcionalidad por cada tipo de actor
 
USUARIO MÉDICO
En este trabajo el Usuario Médico (UM)  será el encargado de monitorear con los datos personales del mismo, creándose así un usuario para que luego pueda ingresar al sistema. Una vez registrado el paciente, deberá configurarlo, si lo desea podrá notificar modificar la configuración general del sistema, agregando o eliminando turnos.
También autoriza los permisos para permitir la gestión o administración de turnos.
Hay que tener en cuenta que los usuarios médicos solamente podrán ser creados por un administrador, que les asignará un nombre de usuario y contraseña.
![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/106833817/a0c32fc0-71b7-4216-9f94-5b07b801d191)


USUARIO PACIENTE
En el caso del paciente, éste podrá ingresar al sistema luego de  crear una cuenta de usuario. Una vez que ha accedido puede visualizar su información personal,  si lo desea realizar cambios .
Por otra parte, el usuario paciente tiene la posibilidad de consultar días y horarios de médicos. Además se contempla la posibilidad de comunicar al paciente con el profesional, mediante un sistema de notificaciones.
![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/106833817/8f9d45aa-2231-47ef-9b5e-92f5d8a29d71)

USUARIO ADMINISTRADOR
Dispone de las funcionalidades de gestión del sistema, añadiendo, listando o quitando médicos de nuestro listado, administración de categorías, pudiendo añadir nuevas categorías, listadas o bien eliminar alguna de ellas, gestión de usuarios, teniendo la posibilidad de realizar un listado de usuarios registrados además de poder borrarlos.

![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/106833817/c538d5a8-2434-4e29-acc2-2f3fb8651ef4)

USUARIO SECRETARIA
En este trabajo el Usuario Secretaria (US)  será el encargado de monitorear con los datos personales del mismo, creándose así un usuario para que luego pueda ingresar al sistema. Una vez registrado , deberá configurarlo, si lo desea podrá realizar la gestión o administración de turnos y/o configuración general del sistema, si el usuario Medico (UM) la autorizo.
Hay que tener en cuenta que los usuarios secretaria solamente podrán ser autorizados por UM.

![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/106833817/687be21e-2626-41ba-b892-a346dd17007f)

* #TK19 Modelo relacional para documentar las tablas en la DB. JEOrellano https://drive.google.com/file/d/10n5hlUZPeInSc9wtpqLVYNno9a2AD2Rb/view?usp=sharing
![Modelo Relacional SALUS+](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/95329694/73e7e2dc-7be3-47ec-8240-ba057002ea13)

# Script SQL de la Base de Datos: **SALUS+**


[BD-Salus+.txt](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/files/12715464/BD-Salus%2B.txt)

# Maquetación en Figma SALUS+


[Maquetación](https://www.figma.com/community/file/1288630237371537586)


## DAILY MEETING:
El día 27/09/23 se realizó una reunión con los miembros del grupo para observar los avances del proyecto y la repartición de tareas para una mejor organización al momento de trabajar.

![Screenshot_20230927_233429_Discord](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/107162868/54663ec7-b57b-425c-a45e-c7c25ac74d1b)


## TK19 Modelo relacional para documentar las tablas en la DB - TK25 TK25 Activity Profesionales

* TK19 https://drive.google.com/file/d/10n5hlUZPeInSc9wtpqLVYNno9a2AD2Rb/view?usp=sharing
![Modelo Relacional SALUS+](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/95329694/699c0e49-e375-444e-b981-f15cb3f1c584)

* TK25
1. Video parte I Sugerencia hasta solucionar lo de SDK para que levante la versión del proyecto
https://youtu.be/hfIIIq9ya-U
2. Video parte 2 viendo navegabilidad entre activities
https://youtu.be/sszFul0Iaxo
3. Exportar y subir versión a GitHub en lo que solucionamos lo de SDK
https://youtu.be/_yqlBFbBgH4

# VIDEO - NAVEGABILIDAD
* https://drive.google.com/file/d/19hFhUzcVtTkA4l3ZOwkXHHg0q1X0d2in/view?usp=sharing

# Retrospectiva de Sprint 09/10/2023
![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/95329694/0fccba67-8984-432d-bfba-a4c998069c61)

* revisión de devolución de catedra sobre el DER y equilibro corrección con Modelo relacional
1. DER Martin y Odel https://drive.google.com/file/d/1Yf3tGmtaZ3enE4xXPZ2tt9gEw7mK3vEj/view?usp=sharing
![DER_Martin_Odelpng](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/95329694/d969c318-12a0-443c-82b8-2b971f353be8)
2. Modelo Relacional https://drive.google.com/file/d/10n5hlUZPeInSc9wtpqLVYNno9a2AD2Rb/view?usp=sharing
![Modelo Relacional SALUS+](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/95329694/1163a689-fc37-4c7d-b9ff-469d3dd2d456)
