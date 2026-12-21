# IMPLEMENTACIÓN DE SUPABASE

Se ha decidido utilizar [Supabase](https://supabase.com) como gestor y almacenamiento de los distintos recursos del proyecto.

Se creó la organización y el nombre del proyecto y apartir de aquí empezamos a acotar las funciones de la herramienta.

---

## Decisiones técnicas

Aunque Supabase ofrece servicios como base de datos, solo vamos a utilizarla como almacenamiento de recursos / cloud, por lo tanto nos decantamos por utilizar Supabase Storage.

1. Creamos **2 buckets**, uno para el almacenamiento de imagenes y otro para documentos. Los configuramos y añadimos restricciones para añadirles unas capas de control y seguridad y acto seguido obtuvimos tanto la url del proyecto como los datos pertinentes para poder implementar el servicio dentro de nuestro backend.

![Supabase Buckets](/media/images/Supabase-buckets.jpg)

2. `.env.example`: Implementamos las claves secretas pertinentes para implementar el servicio, se adjunta el fichero de ejemplo.

![.env.example](./media/images/env.example.jpg)

3. `application.properties`: Configuramos las propiedades globales del proyecto para poder llamar a estas claves y definimos los multipart de spring para la subida de archivos.

**NOTA:** Como las propiedades supabase no son parte de Spring, tuvimos que definir estas propiedades en `META-INF/` para aplicar los metadatos y que no le resulten desconocidos. Se contempla utilizar @ConfigurationProperties.

**¿Por que los valores multipart difieren de los especificados en los supabase buckets?**

Porque trabajan en niveles diferentes. Cuando se programe el service de supabase se podrá añadir una validación especifica para que los límites sean configurables y coincidan con los de los buckets así que no genera ningun conflicto.

## Implementación de código

Después de pensar que acciones queriamos realizar en este storage, empezamos a definir la configuración inicial del mismo mediante unos ficheros globales que darán forma a las futuras funcionalidades del proyecto, situadas en `src\main\java\com\quadstacksolutions\lebastardo_food\config\supabase_config\storage`.   

Aqui definimos:
- `FileStorage`: Que operaciones queremos realizar en supabase. En este caso queremos:
    - Visualizar los ficheros.
    - Cargar ficheros nuevos.
    - Borrar ficheros existentes.
    - Renombrar los ficheros existentes.
    - Sustituir ficheros existentes (valorar su permanencia/integración)
    - Descargar los ficheros existentes.

- `FileUpload`: Agrupa los metadatos necesarios para subir o sustituir un fichero ya existente (bucket, ruta, tipo y contenido)
- `StoredFile`: Representa la referencia persistible de un fichero, con esto podremos identificarlo para listar, descargar, borrar, renombrar, etc.

De momento no poseemos los endpoints necesarios para conectar los servicios, así que creé un endpoint de prueba para validar la lógica inicial:

- `PublicImageController`: Recibimos la ruta de una imagen y devuelve su URL pública por HTTP.
- `PublicImageService`: Aquí conectamos el controlador con la abstracción que genera la URL.
- `SupabasePublicImageUrls`: Es el constructor de la URL pública de Supabase a partir del proyecto, el bucket y la ruta de la imagen.


`GET - localhost:8080/api/v1/images/url?path=Platos%2Fjammy-hendricks.jpeg` - Status 200, funcional.

![Supabase Endpoint](./media/images/supabase-endpoint-prueba.jpg)

Como para el MvP el administrador no debe gestionar el resto de servicios (upload, renombrar, sustituir, borrar), quedará en standby.

## Reglas
- Ver imágenes es ruta pública
- Subida, sustitución, renombrado y borrado solo para ADMIN

**Pendiente:**
- Errores: Acordar como debe responder si el archivo no existe, ruta ocupada o servicio de Supabase no disponible
- Referencias: Decidir que ocurre al renombrar o borrar una imagen que esté asociada a un producto o categoría.
- Validación: Definir formatos permitidos y tamaño máximo, además de comprobar el contenido recibido.