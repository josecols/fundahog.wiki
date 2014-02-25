El sistema está compuesto por varios módulos que permiten separar el desarrollo, especialmente en el frontend. A continuación, se define una tabla con los diferentes módulos y los componentes que integra tanto del backend como del frontend.

| Módulo    | Aplicación | Modelos               | Vistas                                                                                          | Templates                                     | Aplicaciones JS       |
|-----------|------------|-----------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------|
| Nosotros  | portal     | Seccion               | nosotros, seccion, seccion_agregar, seccion_modificar, seccion_borrar                           | nosotros.html, seccion.html                   | fundahog.nosotros.js  |
| Blog      | blog       | Entrada, Categoria    | index, entrada, busqueda, entrada_agregar, entrada_modificar, entrada_borrar, categoria_agregar | blog.html, blog-busqueda.html, entrada.html   | fundahog.blog.js      |
| Programas | portal     | Programa              | programas, programa, programa_agregar, programa_modificar, programa_borrar                      | programas.html, programa.html                 | fundahog.programas.js |
| Contacto  | portal     | Organizacion, Mensaje | contacto                                                                                        | contacto.html                                 |                       |
| Eventos   | portal     | Evento                | eventos, evento, evento_agregar, evento_modificar, evento_borrar                                | eventos.html, evento.html                     | fundahog.eventos.js   |
| Libros    | portal     | Libro, Categoria      | libros, libro, libros_busqueda, libro_agregar, libro_modificar, libro_borrar, categoria_agregar | libros.html, libros-busqueda.html, libro.html | fundahog.libros.js    |
| Galería   | portal     | Galeria, Imagen       | galeria, imagen_agregar, imagen_borrar                                                          | galeria.html                                  | fundahog.galeria.js   |
| Ayuda     | ayuda      | Seccion               | ayuda                                                                                           | ayuda.html                                    |                       |

Es importante destacar que la inclusión de archivos JavaScript varía si el usuario que visualiza la página es administrador. En el caso de que no sea administrador, todos los módulos incluyen únicamente `jquery-2.0.3.min.js` y `fundahog.js`.

###Vistas comunes a todos los módulos
Existen un conjunto de vistas que son utilizadas por todos los módulos del sistemas, estas se encuentran definidas en la aplicación `portal`, ya que es la aplicación principal. 

```python
def paginar(lista, pagina, cantidad):
    '''Retorna los @cantidad elementos correspondientes al número de página según la lista completa resultante de la consulta.
        @lista: Elementos que regresa la consulta a paginar.
        @pagina: Número de página que se quiere visualizar.
        @cantidad: Cantidad de elementos por página.'''

    paginator = Paginator(lista, cantidad)
    try:
        entradas = paginator.page(pagina)
    except PageNotAnInteger:
        entradas = paginator.page(1)
    except EmptyPage:
        entradas = paginator.page(paginator.num_pages)
    return entradas


def construir_data(flag, msg, datos=None):
    '''Retorna, según estándar diseñado, el JSON utilizado para la comunicación con el cliente.
        @flag: Bandera de estado en la comunicación. 0 es exitosa, -1 representa un error.
        @msg: Mensaje de éxito que se muestra al usuario en el cliente.
        @errores: Arreglo de errores, incluye campo y mensaje de error para el mismo.
        @data: Data resultante de la consulta utilizada en el cliente.'''

    data = {}
    if flag == 0:
        data['flag'] = 0
        data['msg'] = msg
    elif flag == -1:
        data['flag'] = -1
        data['errores'] = msg
    if isinstance(datos, QuerySet):
        datos = [model_to_dict(obj) for obj in datos]
    data['data'] = datos
    return simplejson.dumps(data)


def informacion_organizacion():
    '''Retorna dirección y teléfonos de la organización.'''

    try:
        organizacion = Organizacion.objects.all()[0]
        telefonos = organizacion.telefonos.filter(principal=True)
    except IndexError:
        return (None, None)
    return (organizacion.direccion, telefonos)


def entrada_importante(request):
    '''Retorna la entrada marcada como importante más reciente.'''

    try:
        entrada = \
            Entrada.objects.filter(importante=True).order_by('creado'
                ).reverse()[0]
    except IndexError:
        entrada = None

    return entrada
```