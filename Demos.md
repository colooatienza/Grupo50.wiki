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
