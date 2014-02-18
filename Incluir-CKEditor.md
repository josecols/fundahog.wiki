###Incluir CKEditor en la aplicación admin de Django
CKEditor está configurado para sustituir el elemento con ID `id_contenido`. Por lo tanto al definir el modelo, el campo que se desea que tenga la capacidad ofrecida por este editor debe definirse de la siguiente forma:

`contenido = models.TextField()`

Además, se debe indicar qué media (archivos JavaScript) deben ser incluidos por la aplicación admin de Django para el funcionamiento de CKEditor. Para hacer esto se debe escribir en el archivo `admin.py` de la aplicación lo siguiente:
```python
class ModeloAdmin(admin.ModelAdmin):

    form = ModeloForm

    class Media:

        js = ('/static/js/ckeditor/ckeditor.js',
              '/static/js/ckeditor/init.js')


admin.site.register(Modelo, ModeloAdmin)
```

###Incluir CKEditor en el sistema administrativo de FUNDAHOG
El sistema administrativo desarrollado para este proyecto se activa automáticamente al visualizar la página como usuario con privilegios. 
![](http://imagenhost.com.ve/viewimage/299/)
