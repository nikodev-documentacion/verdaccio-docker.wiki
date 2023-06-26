Manifiesto

```yaml
version: "3"
services:
  psqldb:
    image: postgres:14
    restart: always
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_USER: verdaccio
      POSTGRES_DB: verdacciodb
    volumes:
      - ./postgres-data:/var/lib/postgresql/data

  verdaccio:
    image: verdaccio/verdaccio:5
    container_name: verdaccio-container
    restart: always
    environment:
      NODE_ENV: production
      DATABASE_TYPE: postgres
      DATABASE_USERNAME: verdaccio
      DATABASE_PASSWORD: verdaccio
      DATABASE_NAME: verdacciodb
      DATABASE_HOST: psqldb
    depends_on:
      - psqldb
    ports:
      - "4873:4873"
    volumes:
      - ./verdaccio/storage:/verdaccio/storage
      # - ./verdaccio/conf:/verdaccio/conf
```

Explicación

Para la implementación local se hace uso de 2 servicios: 
- Una BD PostgreSQL
- La imagen de verdaccio 5    

Se trabajará a partid de dos volumenes de host que contendrán la configuración general de la app de verdaccio. Para lo cual se debe crear una carpeta verdaccio con la subcarpeta storage.

```bash 

$ mkdir -p verdaccio/storage
$ sudo chmod -R 777 verdaccio/storage

```
Con esto daremos total acceso a dicha carpeta. Lo cual no es una buena idea si hablamos de seguridad, pero al levantar el container podremos ver el ID y Group que esta escribiendo sobre dicho directorio. 

```bash

$ docker compose up -d 

$ ll verdaccio
   drwxr-xr-x 3  20000  75532 4096 may  8 09:22 storage/

```

De esta manera logramos obtener la información que nencesitamos para que verdaccio pueda escribir sobre el directorio de persistencia. 

Además de esto vamos a copiar el archivo que se ha creado dentro del container en el path:
- verdaccio/conf/config.yaml
Por defecto /bin/bash no viene instalado en la imagen de Verdaccio pero podemos acceder a la información mediante el comando cat desde la shell

```bash

$ docker exec -ti verdaccio-container cat /verdaccio/conf/config.yaml

```

El contenido que arroja la consola lo copiaremos y pegaremos en un archivo config.yaml que crearemos dentro de /verdaccio/conf/config.yaml

```bash

$ sudo chown -R 20000:75532 verdaccio/
 
```


De estamanera la proxima vez que iniciemos nuestro contenedor desde cero tendremos toda la configuración inicial necesaria.

