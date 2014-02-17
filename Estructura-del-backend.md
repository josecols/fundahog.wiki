El backend del sistema está programado en Python y hace uso del framework Web [Django](https://www.djangoproject.com/) para facilitar el desarrollo. La estructura del proyecto se conforma por tres aplicaciones desarrolladas específicamente para la fundación. Las mismas son:

* **Ayuda**. Contiene los componentes que le brindan soporte al usuario que se encarga de administrar la página. Es importante destacar que esta aplicación no debe orientarse para ofrecer temas de ayuda al desarrollador.
* **Blog**. En esta aplicación se encuentran únicamente los componentes que permiten la gestión de noticias (entradas) de la fundación.
* **Portal**. Es la aplicación principal del proyecto. Contiene las funciones que facilitan la comunicación con el cliente, la paginación, el manejo de archivos, entre otras, las cuales son usadas en las dos aplicaciones mencionadas anteriormente. Además, sus componentes permiten la administración de la mayor parte del sitio.

###[Ayuda](/fundahog/master/tree/ayuda)