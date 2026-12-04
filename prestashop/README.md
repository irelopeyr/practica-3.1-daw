# HTTPS con Let's Encrypt, Docker y Docker Compose
## 1. Introducción

En esta práctica se habilita el protocolo **HTTPS** en una tienda **PrestaShop** que se ejecuta en contenedores **Docker** sobre una instancia **EC2 de AWS**. El certificado lo emite **Let's Encrypt** y se obtiene y renueva de forma automática gracias a la imagen **HTTPS-PORTAL** (Nginx + Let's Encrypt).

## 2. Enlaces de entrega

- **Repositorio de GitHub:** `COMPLETAR: URL del repositorio`
- **Sitio web con HTTPS:** https://ilopeyr.serveftp.com

## 3. Entorno utilizado

| Elemento | Valor |
|---|---|
| Proveedor | Amazon Web Services (AWS), instancia EC2 |
| Sistema operativo | Ubuntu |
| Tipo de instancia / almacenamiento | `COMPLETAR` (recomendado: t2.small, 20 GB) |
| Puertos abiertos | 22/TCP (SSH), 80/TCP (HTTP), 443/TCP (HTTPS) |
| Dominio | `ilopeyr.serveftp.com` |
| IP pública de la instancia | `COMPLETAR` |

> [!NOTE]
> El puerto 80 debe estar abierto aunque el sitio final use HTTPS: Let's Encrypt lo necesita para validar que controlamos el dominio.

## 4. Configuración del archivo `docker-compose.yml`

El proyecto se despliega con cuatro servicios:

| Servicio | Imagen | Función |
|---|---|---|
| `mysql` | `mysql:9.1` | Base de datos de PrestaShop. Datos persistentes en el volumen `mysql_data`. |
| `phpmyadmin` | `phpmyadmin:5.2.1` | Gestión de la base de datos desde el navegador (puerto 8080). |
| `prestashop` | `prestashop/prestashop:8` | La tienda online. Se conecta a MySQL con `DB_SERVER=mysql`. Datos en el volumen `prestashop_data`. |
| `https-portal` | `steveltn/https-portal:1` | Proxy inverso con HTTPS. Es el **único** servicio que publica los puertos 80 y 443. |

```yaml
version: '3.4'

services:
  mysql:
    image: mysql:9.1
    ports:
      - 3306:3306
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_DATABASE=${MYSQL_DATABASE}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - backend-network
    restart: always

  phpmyadmin:
    image: phpmyadmin:5.2.1
    ports:
      - 8080:80
    environment:
      - PMA_ARBITRARY=1
    networks:
      - backend-network
      - frontend-network
    restart: always
    depends_on:
      - mysql

  prestashop:
    image: prestashop/prestashop:8
    environment:
      - DB_SERVER=mysql
    volumes:
      - prestashop_data:/var/www/html
    networks:
      - backend-network
      - frontend-network
    restart: always
    depends_on:
      - mysql

  https-portal:
    image: steveltn/https-portal:1
    ports:
      - 80:80
      - 443:443
    restart: always
    environment:
      DOMAINS: "${DOMAIN} -> http://prestashop:80"
      STAGE: 'production'
    networks:
      - frontend-network

volumes:
  mysql_data:
  prestashop_data:

networks:
  backend-network:
  frontend-network:
```

> [!WARNING]
> `COMPLETAR`: sustituye este bloque por tu `docker-compose.yml` real si difiere en algo (versiones, puertos, etc.).

### Puntos clave de la configuración

- **`DOMAINS: "${DOMAIN} -> http://prestashop:80"`**: todo lo que llegue por los puertos 80 y 443 al dominio se reenvía al servicio `prestashop`. El nombre de servicio funciona como nombre de host dentro de la red de Docker.
- **`STAGE`**: puede valer `local` (certificado autofirmado), `staging` (certificado de pruebas de Let's Encrypt) o `production` (certificado válido). Si no se indica, el valor por defecto es `staging`.
- **Dos redes**: `backend-network` aísla la base de datos y `frontend-network` conecta lo que debe ser accesible desde el proxy. `mysql` solo está en la red de backend, de modo que `https-portal` no tiene acceso directo a él.
- **`restart: always`**: los contenedores se reinician solos si se cae la instancia o el servicio.
- **Variables en `.env`**: las credenciales y el dominio no están escritas en el compose, sino en un archivo `.env` (`MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` y `DOMAIN`).

> [!TIP]
> Se recomienda usar `STAGE: 'staging'` mientras se prueba la configuración y pasar a `production` solo cuando todo funciona, porque Let's Encrypt limita el número de certificados válidos que emite por dominio.

## 5. Acciones realizadas durante la puesta en producción

1. **Creación de la instancia EC2** en AWS, con los puertos 22, 80 y 443 abiertos en el grupo de seguridad.
2. **Obtención de la IP pública** de la instancia.
3. **Registro del dominio** `ilopeyr.serveftp.com` en un proveedor de DNS gratuito.
4. **Configuración del DNS** para que el dominio resuelva hacia la IP pública de la instancia.
5. **Instalación de Docker y Docker Compose** en la instancia.
6. **Preparación del proyecto** en la carpeta `~/prestashop`: archivos `docker-compose.yml` y `.env`.
7. **Despliegue de los servicios** con Docker Compose:

   ```bash
   docker compose up -d
   ```

   Se levantan los cuatro contenedores correctamente:

   ![docker compose up -d](capturas/01-docker-compose-up.jpg)

8. **Comprobación del estado** de los servicios con:

   ```bash
   docker compose ps
   ```

   Los cuatro contenedores están en estado `Up`, y `https-portal` aparece como `healthy` con los puertos 80 y 443 publicados:

   ![docker compose ps](capturas/02-docker-compose-ps.jpg)

9. **Acceso al sitio web** desde el navegador mediante el dominio. HTTPS-PORTAL solicita el certificado a Let's Encrypt y lo renueva automáticamente.

## 6. Resultado final

El sitio PrestaShop está disponible en **https://ilopeyr.serveftp.com** con HTTPS habilitado:

![Sitio web con HTTPS](capturas/03-sitio-https.jpg)

## 7. Referencias

- [Enunciado de la práctica](https://josejuansanchez.org/iaw/practica-https-docker/index.html)
- [Let's Encrypt](https://letsencrypt.org/)
- [HTTPS-PORTAL en Docker Hub](https://hub.docker.com/r/steveltn/https-portal)