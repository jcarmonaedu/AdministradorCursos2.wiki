Como se vio en el ejercicio anterior AdministradorCursos1, tenemos una aplicacion que solo funciona mediante consola. Ahora veremos como implementar el front-end para generar un sitio.

La primera pantalla se implemento mediante un JSP de nombre inscripcion.jsp
        <h3>AdministradorCursos2/web/inscripcion.jsp</h3> <br>
Esta pagina le permite al usuario ingresar su nombre y numero de telefono, y expone dos listas con diferentes opciones de cursos y las modalidades de pago disponibles.

Noten que para poder generar la pagina, el backend nos debe de proveer los datos basicos para poder presentar al usuario y asi permitirle trabajar. En este modelo, el **facade** es el que nos provee del conjunto de datos a traves de sus metodos **obtenerCursos** y **obtenerFormasPago**. <br>

<h3>AdministradorCursos2/src/java/app/logical/Facade.java</h3> <br>

Para implementar esta pantalla, siguiendo los lineamientos MVC, ademas de la pagina **inscripcion.jsp**, se desarrollaron dos servlets **PostInscripcion.java** y **PreInscripcion.java**, cuyos path se definieron como /preInscripcion y /postInscripcion respectivamente.

El servlet preInscripcion es el que le pasa los datos principales a la pagina jsp para que se llenen las listas de cursos y formas de pago (los combos). El otro servlet postInscripcion es el encargado de procesar el requerimiento del usuario luego de presionar el boton **confirmar**.