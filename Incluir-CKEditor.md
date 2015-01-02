###Incluir CKEditor en la aplicación admin de Django
CKEditor está configurado para sustituir el elemento con ID `id_contenido`. Por lo tanto al definir el modelo, el campo que se desea que tenga la capacidad ofrecida por este editor debe definirse de la siguiente forma:

`contenido = models.TextField()`

Además, se debe indicar qué media (archivos JavaScript) debe ser incluida por la aplicación admin de Django para el funcionamiento de CKEditor. Para hacer esto se debe escribir en el archivo `admin.py` de la aplicación lo siguiente:
```python
class ModeloAdmin(admin.ModelAdmin):

    form = ModeloForm

    class Media:

        js = ('/static/js/ckeditor/ckeditor.js',
              '/static/js/ckeditor/init.js')


admin.site.register(Modelo, ModeloAdmin)
```

###Incluir CKEditor en el sistema administrativo de FUNDAHOG
El sistema administrativo desarrollado para este proyecto se activa automáticamente al visualizar la página como un usuario con privilegios. Este sistema ofrece dos modos de edición, el inline que es usado para modificar registros y el clásico que es usado para agregar registros (_Ver Figura 1_). Ambos modos incluyen una herramienta que facilita agregar imágenes al contenido, las mismas pueden ser cargadas desde el computador o desde un _smartphone_ (incluso desde la cámara). 

![](http://nuevo.imagenhost.com.ve/images/54a6cc479bf46/Captura.PNG)
_**Figura 1**. Sistema administrativo de FUNDAHOG, creación de una nueva entrada._

####Modo clásico
Para activar el editor en su modo clásico, primero se debe incluir el archivo JavaScript de CKEditor en el template de Django:
```html
<script defer src="{{STATIC_URL}}js/ckeditor/ckeditor.js"></script>
```
Luego en el archivo de la aplicación, que debe ser nombrado `fundahog.nombre_aplicacion.js`, se debe incluir el siguiente código JavaScript (todas las vistas incluyen jQuery):
```javascript
$(document).ready(function () {
    ckeditor = CKEDITOR.replace('id_del_elemento_a_reemplazar');
});
```
Donde `id_del_elemento_a_reemplazar` es el elemento cuyo contenido será editado con CKEditor (normalmente un `textarea`). Es importante mencionar que el campo del modelo debe manejarse teniendo en cuenta que su contenido es texto HTML.

####Modo inline
Este modo crea un editor sobre el contenido al hacer clic sobre el mismo. Al igual que en el modo clásico se debe incluir el archivo JavaScript de CKEditor en el template de Django:
```html
<script defer src="{{STATIC_URL}}js/ckeditor/ckeditor.js"></script>
```

Además, en el contenedor del _template_ el valor del atributo `contenteditable` debe ser `true`. P. ej.
```html
<div id="contenido" contenteditable="true">
    {{contenido|safe}}
</div>
```
Para que este editor sea más amigable al usuario y la implementación de la modificación de un modelo sea más sencilla para el desarrollador, se puede incluir el archivo `fundahog.edicion.js` el cual se encarga de manejar eventos y la consulta con el servidor para actualizar la tabla en la base de datos. Adicionalmente, se debe incluir la hoja de estilos `fundahog.inline.css`.