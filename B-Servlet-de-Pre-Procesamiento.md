En este ejemplo, cada pagina esta acompañada por un servlet de pre y uno de post procesamiento que controlan su proceso (controller).<br>
El servlet de preprocesamiento es el que debe suministrarle a la pagina todo el contenido dinámico que ésta le mostrara al usuario.<br>
Tipicamente es el servlet de preprocesamiento el que accede al model (que en nuestro caso, es el facade) para obtener los conjuntos de valores que la página utilizará, por ejemplo en el armado de sus _combobox_.  <br>

Echo este resumen, podemos ver el codigo de este servlet en la ruta: <br>

https://github.com/jcarmonaedu/AdministradorCursos2/blob/master/src/java/app/client/controller/PreInscripcion.java <br>

La ultima línea que se escribió en el servlet redirecciona el request, ya que tiene asignadas las referencias hacia la página **inscripcion.jsp**. <br>

Cuando el sistema pase por estas lineas, la ejecución del programa continuara en la primera linea de la página **inscripcion.jsp**.