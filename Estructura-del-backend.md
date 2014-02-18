El backend del sistema está programado en Python y hace uso del framework Web [Django](https://www.djangoproject.com/) para facilitar el desarrollo. La estructura del proyecto se conforma por tres aplicaciones desarrolladas específicamente para la fundación. Las mismas son:

* **Ayuda**. Contiene los componentes que le brindan soporte al usuario que se encarga de administrar la página. Es importante destacar que esta aplicación no debe orientarse para ofrecer temas de ayuda al desarrollador.
* **Blog**. En esta aplicación se encuentran únicamente los componentes que permiten la gestión de noticias (entradas) de la fundación.
* **Portal**. Es la aplicación principal del proyecto. Contiene las funciones que facilitan la comunicación con el cliente, la paginación, el manejo de archivos, entre otras, las cuales son usadas en las dos aplicaciones mencionadas anteriormente. Además, sus componentes permiten la administración de la mayor parte del sitio.

+---.settings
+---ayuda
+---blog
|   \---templatetags
+---fundahog
|   +---media
|   |   \---uploads
|   |       +---eventos
|   |       +---imagenes
|   |       +---libros
|   |       |   \---portadas
|   |       \---programas
|   |           \---portadas
|   +---static
|   |   +---admin
|   |   |   +---css
|   |   |   +---img
|   |   |   |   \---gis
|   |   |   \---js
|   |   |       \---admin
|   |   +---css
|   |   +---fonts
|   |   +---img
|   |   |   \---fancybox
|   |   \---js
|   |       +---ckeditor
|   |       |   +---adapters
|   |       |   +---lang
|   |       |   +---plugins
|   |       |   |   +---a11yhelp
|   |       |   |   |   \---dialogs
|   |       |   |   |       \---lang
|   |       |   |   +---about
|   |       |   |   |   \---dialogs
|   |       |   |   |       \---hidpi
|   |       |   |   +---clipboard
|   |       |   |   |   \---dialogs
|   |       |   |   +---dialog
|   |       |   |   +---fakeobjects
|   |       |   |   |   \---images
|   |       |   |   +---image
|   |       |   |   |   +---dialogs
|   |       |   |   |   \---images
|   |       |   |   +---link
|   |       |   |   |   +---dialogs
|   |       |   |   |   \---images
|   |       |   |   |       \---hidpi
|   |       |   |   +---magicline
|   |       |   |   |   \---images
|   |       |   |   |       \---hidpi
|   |       |   |   +---pastefromword
|   |       |   |   |   \---filter
|   |       |   |   +---scayt
|   |       |   |   |   \---dialogs
|   |       |   |   +---specialchar
|   |       |   |   |   \---dialogs
|   |       |   |   |       \---lang
|   |       |   |   +---table
|   |       |   |   |   \---dialogs
|   |       |   |   +---tabletools
|   |       |   |   |   \---dialogs
|   |       |   |   +---wsc
|   |       |   |   |   \---dialogs
|   |       |   |   \---youtube
|   |       |   |       \---images
|   |       |   \---skins
|   |       |       \---moono
|   |       |           \---images
|   |       |               \---hidpi
|   |       \---datetimepicker
|   \---templates
|       \---admin
+---out
|   +---assets
|   |   +---css
|   |   +---img
|   |   +---js
|   |   \---vendor
|   |       \---prettify
|   +---classes
|   +---files
|   \---modules
\---portal
    \---fixtures

***

###[Ayuda](../tree/master/ayuda)
La aplicación de ayuda está compuesta por un sólo [modelo](../tree/master/ayuda/models.py#L14), el modelo Seccion. Este modelo está definido de la siguiente manera:
* **Titulo**. Título de la sección de ayuda que será mostrado al usuario.
* **Contenido**. Contenido explicativo, soporta completamente HTML.
* **Video**. URL del vídeo explicativo, este debe estar alojado en youtube. (Opcional).
* **Archivo**. Archivo PDF de la sección de ayuda. Un futuro desarrollo podría ser su generación automática a partir del contenido. (Opcional).
* **Slug**. Título de la sección en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).
* **Editado**. Almacena la fecha en la cual se realizó la última modificación de la sección. (No modificable). 

###[Blog](../tree/master/blog)
Esta aplicación se compone por dos [modelos](../tree/master/blog/models.py). Los mismos se estructuran de la siguiente forma:

####Categoria
* **Titulo**. Título de la publicación o noticia que será mostrado al usuario.
* **Contenido**. Contenido, soporta completamente HTML. El frontend ofrece una herramienta para agregar imágenes.
* **Categorias**. Categorías del blog en la que se ubica la entrada.
* **Importante**. Determina si la entrada es importante o no. La entrada más reciente, marcada como importante, se visualiza en todo el sitio.
* **Autor**. Usuario administrativo que realiza la publicación. (No modificable). (El usuario se extrae de la sesión).
* **Creado**. Almacena la fecha y fecha en la cual se realizó publicación de la entrada. (No modificable). 
* **Slug**. Título de la entrada en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).

####Entrada
* **Titulo**. Título de la publicación o noticia que será mostrado al usuario.
* **Contenido**. Contenido, soporta completamente HTML. El frontend ofrece una herramienta para agregar imágenes.
* **Categorias**. Categorías del blog en la que se ubica la entrada.
* **Importante**. Determina si la entrada es importante o no. La entrada más reciente, marcada como importante, se visualiza en todo el sitio.
* **Autor**. Usuario administrativo que realiza la publicación. (No modificable). (El usuario se extrae de la sesión).
* **Creado**. Almacena la fecha y fecha en la cual se realizó publicación de la entrada. (No modificable). 
* **Slug**. Título de la entrada en formato válido para URL, que mantiene las palabras claves en una forma amigable para los humanos. (No modificable). (Generado al crear una instancia del modelo).

###[Portal](../tree/master/portal)