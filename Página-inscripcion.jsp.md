Cuando desde un servlet redireccionamos el control hacia cualquier otro recurso web, el request que recibe dicho recurso es el mismo. Por esto, los objetos que han sido adjuntados al request como atributos continuarán asignados aun luego del redireccionamiento. Esto nos permite compartir objetos entre los diferentes recursos o componentes Web que intervienen en el ida y vuelta del requerimiento. <br>

Analizaremos paso a paso el código de **inscripcion.jsp**<br>

https://github.com/jcarmonaedu/AdministradorCursos2/blob/master/web/inscripcion.jsp <br>

Comenzamos la pagina importando  las clases java que vamos a utilizar. Luego, dentro de un script, tomamos los atributos que nos ha enviado el servlet de preprocesamiento a través del objeto request.<br>

A continuación, comenzamos la sección de código HTML; particularmente con el armado del formulario que, en nuestro caso es el elemento principal de la página.<br>

Ls combobox con los cursos y las formas de pago se deben completar iterando respectivamente las listas de CursosDTO y FormaPagoDTO que obtuvimos al principio. Esto se hace intercalando código HTML con código java.
