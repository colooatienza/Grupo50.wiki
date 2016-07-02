### Demo 1
Presentamos la primer demo el viernes 3 de Junio, nos fue bien, las historias que hicimos fueron las siguientes:
- Alta de tipos de Couch
- Dar de baja un tipo de Couch
- Listado de tipos de Couch
- Iniciar sesion
- Cerrar sesion
- Registrarse en el sitio
- Mejorar a Premium
- Modificar un tipo de Couch
- Ver detalle de un Couch

Tuvimos solo una rechazada, "Modificar un tipo de Couch", que funcionaba correctamente pero lanzaba una excepcion por hacer session_start() 2 veces.
Además nos corrigieron algunos detalles que vamos a corregir para la siguiente demo:
- No mostrar la clave al terminar el registro de usuario
- Alertar cuando ingresa mal una clave
- En editar tipo de Couch, al traer el dato, configurarlo como UTF-8, para que tildes y letras 'ñ' se visualicen correctamente
- No permitir que el usuario administrador se convierta en premium




### Demo 2
 

 La Entrega del segundo Sprint tuvimos las siguientes historias aceptadas:
 
 *  "Modificar mis datos personales y contraseña"
 *  "Agregar un Couch"
 *  "Filtrar el listado de Couchs"
 *  "Ver Listado de Couchs"
 *  "Ver solicitudes de Couch"
 *  "Aceptar solicitudes"
 *  "Ver perfil de usuario"
 *  "Baja de un Couch"
 *  "Buscar un Couch"
 *  "Hacer un comentario en el detalle de un Couch"
 *  "Calificar a otro usuario como Coucher"
 
 En general la entrega fue regular porque tuvimos once historias aprobadas y seis historias rechazadas.

 *   Modificar un tipo de Couch  (rechazada porque permite nombres de tipo de Couch repetidos).
 *   Publicar o despublicar categorías de Couch  (rechazada por no funcionar)
 *   Solicitar un Couch (no funcionaba la fecha de inicio correctamente, causa de inconsistencias)
 *   Modificacion de un couch (no se podía acceder, falta del link)
  *   Calificar un usuario como viajero.
  *   Rechazar solicitud de reserva (esta historia y la anterior no tenían registros para probar).
 
 Causas en general que hicieron rechazar las historias fueron, diversas inconsistencias presentes en algunas consultas, altas y bajas a las tablas de las bases de datos Algunos inconvenientes con los links para acceder a las historias de usuario también causaron problemas., y falta de registros para probar historias en tiempo y forma. 
 También nos hicieron algunas correcciones respecto a la prolijidad y diseño en algunos lugares del sitio., y nos recomendaron mostrar más cantidad de registros para cada tabla. Mínimo seis registros por cada tabla., de esta manera se puede validar con mas seguridad cada historia de usuario y se evalúa mejor la aplicación. 
 Por último nos recomendaron no utilizar el acceso al servidor Phpmyadmin directamente porque eso no sirve para el cliente al que realizamos la aplicación.
 
 
 