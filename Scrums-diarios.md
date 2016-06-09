### Martes 17 de Mayo
Planificamos las historias que nos comprometiamos a hacer para la primer demo, estas historias fueron las siguientes:
- Alta de tipos de Couch
- Dar de baja un tipo de Couch
- Listado de tipos de Couch
- Iniciar sesion
- Cerrar sesion
- Registrarse en el sitio
- Mejorar a Premium
- Modificar un tipo de Couch
- Modificar mis datos personales
- Ver detalle de un Couch

Además empezamos a estimar las historias, cada una con un valor del 1 al 8. Las estimaciones se encuentran disponibles en pivotal tracker.


### Martes 24 de Mayo
En la reunion del 24 de Mayo cada uno expreso los avances hechos, las dudas que teníamos cada uno, entre ellas:
- Cuales son los datos obligatorios al registrarse?
- Es necesario hacer un ABM de las tarjetas disponibles para elegir al mejorar a Premium?
- Charlamos sobre como encarar la simulacion del pago para mejorar a Premium


### Martes 31 de Mayo
En la reunion del 31 de Mayo los integrantes presentamos las historias en su mayoría finalizadas, solo quedaban detalles por corregir y estuvimos refinando para la primer demo. Los temas principales de la reunión fueron los siguientes:
- Hablamos de como seria la baja logica y la fisica de tipo de Couch
- Tambien discutimos diferentes cuestiones sobre el diseño y la parte estética de la pagina web. El concepto de simpleza a la hora de diseñar.


### Martes 7 de Junio
Hicimos la planificación para el Sprint 2, además discutimos sobre las estimaciones para determinadas historias. Nos comprometimos a desarrollar las siguientes historias para la segunda demo:
- Agregar Couch
- Baja de un Couch
- Listado de Couchs
- Buscar un Couch
- Filtrar el listado de Couchs
- Solicitar un Couch
- Aceptar una solicitud
- Rechazar una solicitud
- Ver solicitudes de Couch
- Calificar a un Coucher
- Calificar a un viajero
- Hacer comentarios en un Couch
- Ver perfil de un usuario
- Reentregar modificar un tipo de Couch
- La historia Modificar mis datos personales, que no llegamos a hacerla para el 1er sprint.
Además nos sacamos algunas dudas:

- Modelamos la base de datos con una tabla para provincias y otra para ciudades, 
ahora que tengo que hacer la historia "agregar couch" las ciudades son 28.000 y no las puedo cargar en un select, 
tendria que descartar cuando selecciono provincia o poner un input text. Decidimos hacerlo recargando la pagina, ya que ningun integrante del equipo tiene conocimientos de Ajax y un input text traeria problemas al filtrar en el listado de Couchs.
- Que datos del couch tienen que ser obligatorios?
- Al aceptar/rechazar la solicitud de reserva, se le debe informar al viajero? Como?