Como se vio en el ejercicio anterior AdministradorCursos1, tenemos una aplicacion que solo funciona mediante consola. Ahora veremos como implementar el front-end para generar un sitio.

La primera pantalla se implemento mediante un JSP de nombre inscripcion.jsp
        <h3>AdministradorCursos2/web/inscripcion.jsp</h3> <br>
Esta pagina le permite al usuario ingresar su nombre y numero de telefono, y expone dos listas con diferentes opciones de cursos y las modalidades de pago disponibles.

Noten que para poder generar la pagina, el backend nos debe de proveer los datos básicos para poder presentar al usuario y así permitirle trabajar. En este modelo, el **facade** es el que nos provee del conjunto de datos a traves de sus metodos **obtenerCursos** y **obtenerFormasPago**. <br>

<h3>AdministradorCursos2/src/java/app/logical/Facade.java</h3> <br>

Para implementar esta pantalla, siguiendo los lineamientos MVC, ademas de la pagina **inscripcion.jsp**, se desarrollaron dos servlets **PostInscripcion.java** y **PreInscripcion.java**, cuyos path se definieron como _/preInscripcion_ y _/postInscripcion_ respectivamente.

El servlet **preInscripcion** es el que le pasa los datos principales a la pagina jsp para que se llenen las listas de cursos y formas de pago (los combos). El otro servlet **postInscripcion** es el encargado de procesar el requerimiento del usuario luego de presionar el botón **confirmar**.

 <h1>Flujo de datos de una secuencia MVC</h1><br>
El usuario inicia el requerimiento de la pagina de inscripción, invocando a su servlet de _preprocesamiento_ (_/preInscripcion_). Este servlet invoca a los metodos obtenerCursos y obtenerFormasPago provistos por el facade y, gracias a esto, obtiene la listas de cursos y de formas de pago. Luego, redirecciona el request hacia la pagina **inscripcion.jsp** pasándole las dos listas con las cuales dicha pagina podrá preparar y exponer el formulario que el usuario debe completar.

Luego de que el usuario complete el formulario de inscripción con sus datos personales, curso y modalidad de pago  presionara el boton confirmar iniciando así una acción que procesara el servlet de _posprocesamiento_: **/postInscripcion**.

El servlet recibe todos los datos que el usuario ha ingresado y seleccionado en el formulario. Instancia un objeto **InscripcionDTO** y se lo pasa como parametro al metodo **registrarInscripcion**  provisto por el facade y como resultado obtiene el identificador de la inscripción, Este identificador se lo pasa al servlet de preprocesamiento de la siguiente pagina y asi sucesivamente.<br>



