Diagrama de Caso de Uso
Un caso de uso es una clasificación de comportamiento que especifica una unidad de funcionalidad completa y que está realizada por uno o más sujetos que se relacionan con el caso de uso colaborando para ello con uno o más actores y que produce un resultado que tiene alguna utilidad para cualquier de esos actores
Cada caso de uso proporciona uno o más escenarios que indican cómo debería interactuar el sistema con el usuario o con otro sistema para conseguir un objetivo específico. Normalmente, en los casos de usos se evita el empleo de jergas técnicas, prefiriendo en su lugar un lenguaje más cercano al usuario final. En otras palabras, un caso de uso es una secuencia de interacciones que se desarrollarán entre un sistema y sus actores en respuesta a un evento que inicia un actor principal sobre el propio sistema. Los diagramas de casos de uso sirven para especificar la comunicación y el comportamiento de un sistema mediante su interacción con los usuarios y/u otros sistemas. O lo que es igual, un diagrama que muestra la relación entre los actores y los casos de uso en un sistema. Una relación es una conexión entre los elementos del modelo.
Comenzamos por mostrar los actores que intervienen en nuestro sistema (Fig. N°1), que son: Usuario Médico (UM), Usuario Paciente (UM), Usuario Secretaria  y Usuario Administrador (ADM). 

![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/106833817/ebffd5c5-ebc8-4baf-8e4f-55a49fd53d0c)



Para una mejor organización, los casos de uso se estructuraron en paquetes, de acuerdo a la funcionalidad por cada tipo de actor
 
USUARIO MÉDICO
En este trabajo el Usuario Médico (UM)  será el encargado de monitorear con los datos personales del mismo, creándose así un usuario para que luego pueda ingresar al sistema. Una vez registrado el paciente, deberá configurarlo, si lo desea podrá notificar modificar la configuración general del sistema, agregando o eliminando turnos.
Hay que tener en cuenta que los usuarios médicos solamente podrán ser creados por un administrador, que les asignará un nombre de usuario y contraseña.

![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/106833817/97255f01-3c17-4232-899f-793745b2b8ee)

USUARIO PACIENTE
En el caso del paciente, éste podrá ingresar al sistema luego de  crear una cuenta de usuario. Una vez que ha accedido puede visualizar su información personal,  si lo desea realizar cambios .
Por otra parte, el usuario paciente tiene la posibilidad de consultar días y horarios de médicos. Además se contempla la posibilidad de comunicar al paciente con el profesional, mediante un sistema de notificaciones.

![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/106833817/b8474d95-f44d-4a96-b1e7-40c5040275ff)

USUARIO ADMINISTRADOR
Dispone de las funcionalidades de gestión del sistema, añadiendo, listando o quitando médicos de nuestro listado, administración de categorías, pudiendo añadir nuevas categorías, listadas o bien eliminar alguna de ellas, gestión de usuarios, teniendo la posibilidad de realizar un listado de usuarios registrados además de poder borrarlos.

![image](https://github.com/melita-7/SALUS-aplic.movilesISPC-2023-c2/assets/106833817/9007136d-a10a-4627-829c-765fc98f58b0)




