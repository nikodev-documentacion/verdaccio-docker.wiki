# **Virtual Host**

###### Configuración

Esta implementación está hecha con Apache httd 

-----

Hemos establecido la variable de entorno 


VERDACCIO_PUBLIC_URL: http://staging.smandes.gov.ar

y en el archivo config.yaml el prefijo 

- url_prefix: /verdaccio/

-----

Solamente nos queda configurar el virtual host 

```bash

$ sudo nano  /etc/httpd/sites-enabled/default.conf 

```

```bash

<VirtualHost *:80>
        ServerName staging.smandes.gov.ar
        ServerAlias staging.smandes.gov.ar
        
        ProxyRequests Off
        ProxyPreserveHost On

	
        AllowEncodedSlashes NoDecode
        ProxyPass /verdaccio http://staging.smandes.gov.ar
 nocanon
        ProxyPassReverse /verdaccio http://staging.smandes.gov.ar
	

</VirtualHost>

```

-----



Recarguemos httpd

```bash
	
    $ sudo systemctl reload httpd

```


-----



###### Acceso URL

Con esta configuración ya podemos acceder a:
- http://staging.smandes.gov.ar/verdaccio

<p align="center">
    <img alt="verdaccio" src="http://staging.smandes.gov.ar/gitea/Documentacion/verdaccio/raw/branch/main/images/welcome.png" width="800"/>
</p>



