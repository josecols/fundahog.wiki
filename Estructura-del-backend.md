El backend del sistema está programado en Python y hace uso del framework Web [Django](https://www.djangoproject.com/) para facilitar el desarrollo. La estructura del proyecto se conforma por tres aplicaciones desarrolladas específicamente para la fundación. Las mismas son:

* **Ayuda**. Contiene los componentes que le brindan soporte al usuario que se encarga de administrar la página. Es importante destacar que esta aplicación no debe orientarse para ofrecer temas de ayuda al desarrollador.
* **Blog**. En esta aplicación se encuentran únicamente los componentes que permiten la gestión de noticias (entradas) de la fundación.
* **Portal**. Es la aplicación principal del proyecto. Contiene las funciones que facilitan la comunicación con el cliente, la paginación, el manejo de archivos, entre otras, las cuales son usadas en las dos aplicaciones mencionadas anteriormente. Además, sus componentes permiten la administración de la mayor parte del sitio.

###[Ayuda](../tree/master/ayuda)
La aplicación de ayuda está compuesta por un solo [modelo](../tree/master/ayuda/models.py#L14), el modelo Seccion. Este modelo está definido de la siguiente manera:
####Seccion
* **Titulo**. Título de la sección de ayuda que será mostrado al usuario.
* **Contenido**. Contenido explicativo, soporta completamente HTML.
* **Video**. URL del vídeo explicativo, este debe estar alojado en youtube. (Opcional).
* **Archivo**. Archivo PDF de la sección de ayuda. Un futuro desarrollo podría ser su generación automática a partir del contenido. (Opcional).
* **Slug**. Título de la sección en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).
* **Editado**. Almacena la fecha en la cual se realizó la última modificación de la sección. (No modificable). 

###[Blog](../tree/master/blog)
Esta aplicación se compone por dos [modelos](../tree/master/blog/models.py). Los mismos se estructuran de la siguiente forma:

####Categoria
* **Descripcion**. La descripción permite agrupar entradas cuyo contenido tiene su idea principal en común.
* **Slug**. Descripción de la categoría en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).

####Entrada
* **Titulo**. Título de la publicación o noticia que será mostrado al usuario.
* **Contenido**. Contenido, soporta completamente HTML. El frontend ofrece una herramienta para agregar imágenes.
* **Categorias**. Categorías del blog en la que se ubica la entrada. Referencia al modelo definido arriba.
* **Importante**. Determina si la entrada es importante o no. La entrada más reciente, marcada como importante, se visualiza en todo el sitio.
* **Autor**. Usuario administrativo que realiza la publicación. (No modificable). (El usuario se extrae de la sesión).
* **Slug**. Título de la entrada en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).
* **Creado**. Almacena la fecha y hora en la cual se realizó publicación de la entrada. (No modificable). 

###[Portal](../tree/master/portal)
Esta aplicación se compone por doce [modelos](../tree/master/portal/models.py). Los mismos se definen de la siguiente forma:

####Evento
* **Titulo**. Título del evento que será mostrado al usuario.
* **Contenido**. Contenido, soporta completamente HTML. El frontend ofrece una herramienta para agregar imágenes.
* **Portada**. Imagen que acompaña el evento, es utilizada para estilizar la visualización de la lista de eventos. Debe poseer un ancho y un alto de al menos 200px.
* **Fecha**. Almacena la fecha y hora en la cual se va a realizar el evento.
* **Slug**. Título del evento en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).

####Seccion
* **Titulo**. Título de la sección que será mostrado al usuario.
* **Contenido**. Contenido, soporta completamente HTML. El frontend ofrece una herramienta para agregar imágenes.
* **Secciones**. Conjunto de subsecciones que integran y especifican la sección más general. (Opcional).
* **Slug**. Título de la sección en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).
* **Creado**. Almacena la fecha la cual se realizó publicación de la sección. (No modificable). 

####Imagen
* **Titulo**. Título de la imagen que será mostrado al usuario.
* **Imagen**. Archivo de la imagen en el servidor. En la base de datos se almacena la ruta al archivo.
* **Thumbnail**. Archivo del thumbnail de la imagen, su tamaño máximo es de 200x200 (px). La ruta estándar es la misma del atributo definido arriba, agregando al final del nombre (y antes de la extensión) `.thumbnail `. (No modificable). (Generado automáticamente a partir de la imagen).

####Album
* **Titulo**. Título del álbum que será mostrado al usuario.
* **Imagenes**. Conjunto de imágenes que asocia el álbum. Este campo referencia al modelo anterior.
* **Creado**. Almacena la fecha la cual se creó el álbum. (No modificable). 

####Galeria
* **Titulo**. Título de la galería que será mostrado al usuario.
* **Albumes**. Conjunto de álbumes que asocia la galería. Este campo referencia al modelo anterior. 

####Telefono
* **Telefono**. Cadena de caracteres del número telefónico. Se valida mediante la siguiente expresión regular `^\d{3}-\d{3}-\d{4}$`.
* **Principal**. Indica si el teléfono es un número principal. Un número marcado como principal aparecerá en la cabecera del sitio. 

####Correo
La razón del modelo con único campo es para permitir atributos `ManyToManyField` en otros modelos que requieran almacenar correos electrónicos.
* **Correo**. Correo electrónico, la validación del campo es realizada por Django.

####Organizacion
* **Site**. Relación uno a uno con el sitio para limitar el número de instancias del modelo a uno.
* **Direccion**. Almacena la dirección fiscal de la organización.
* **Telefonos**. Conjunto de teléfonos de contacto. Este atributo referencia al modelo `Telefono`.
* **Correos**. Conjunto de correos electrónicos de contacto. Este atributo referencia al modelo `Correo`.
* **Twitter**. URL del perfil de la organización en Twitter.
* **Facebook**. URL del perfil de la organización en Facebook.

####Categoria
Este modelo a pesar de tener los mismos atributos que el modelo `Categoria` de la aplicación `blog`, se maneja de forma separada para facilitar la expansión independiente de ambos. Ya que, el primer modelo es utilizado para agrupar entradas y este tiene el propósito de agrupar libros.

* **Descripcion**. La descripción permite agrupar libros cuyo contenido tiene su idea principal en común.
* **Slug**. Descripción de la categoría en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).

####Libro
* **Titulo**. Título del libro que será mostrado al usuario.
* **Descripcion**. Descripción breve del contenido del libro. No soporta texto HTML.
* **Categorias**. Categorías del libro en las que se encuentra clasificado. Referencia al modelo definido arriba.
* **Portada**. Imagen que acompaña la descripción del libro, es utilizada para estilizar la visualización de la lista de libros. Debe poseer un ancho y un alto de al menos 200px.
* **Archivo**. Documento del libro, no se realiza restricción por extensión del archivo.
* **Slug**. Título del libro en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).

####Programa
* **Titulo**. Título del programa que será mostrado al usuario.
* **Contenido**. Contenido, soporta completamente HTML. El frontend ofrece una herramienta para agregar imágenes.
* **Portada**. Imagen que acompaña la descripción del programa, es utilizada para estilizar la visualización de la lista de programas. Debe poseer un ancho y un alto de al menos 200px.
* **Archivo**. Documento del programa, no se realiza restricción por extensión del archivo. (Opcional).
* **Slug**. Título del programaen formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).

####Mensaje
* **Nombre**. Nombre del remitente que envía el mensaje, usuario de la página
* **Correo**. Corre electrónico del remitente, la validación del campo es realizada por Django.
* **Mensaje**. Mensaje del remitente.