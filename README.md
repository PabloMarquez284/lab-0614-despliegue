# Despliegue Seguro en Capas con Docker Compose, Proxy Inverso HTTPS y Servidor de Aplicaciones

En el **entorno profesional actual**, la puesta en producción de microservicios requiere arquitecturas desacopladas, seguras y altamente reproducibles. En esta actividad, he actuado como **técnico de despliegue (DevOps / SysAdmin Junior)** encargado de **implementar la infraestructura de producción** para un microservicio de diagnóstico empresarial denominado **app.daw.local**. Para ello, he tenido que realizar un despliegue automatizado de una infraestructura web multicapa basada en contenedores Docker, compuesta por un **proxy inverso Nginx con terminación TLS** y un servidor de aplicaciones **Node.js/Express** aislado en una red interna.

El objetivo central de este laboratorio es **diseñar**, **orquestar**, **endurecer** y **verificar** una arquitectura en dos capas independientes mediante **Docker Compose**.


## 1. Arquitectura de la solución

La infraestructura se divide en dos contenedores independientes que se comunican entre sí de forma controlada mediante redes aisladas:

* **Proxy inverso (`daw0614_proxy`):** Es la única puerta de entrada desde el exterior. Recibe las peticiones en los puertos `80` (HTTP) y `443` (HTTPS), redirige todo el tráfico inseguro hacia HTTPS, gestiona el certificado SSL y añade cabeceras de seguridad antes de pasar la petición a la aplicación.
* **Servidor de aplicaciones (`daw0614_app`):** Ejecuta la API en Node.js/Express en el puerto `3000`. Por seguridad, este puerto no está abierto al exterior y el servicio corre con un usuario sin permisos de administrador (`node`).
* **Aislamiento de redes:**
  * `frontend_net`: Red externa que conecta al usuario con el proxy (`daw0614_proxy`).
  * `backend_net`: Red privada (`internal: true`) que conecta únicamente al proxy con la aplicación, impidiendo que nadie desde fuera pueda acceder directamente a Node.js.


## 2. Estructura del repositorio

```text
lab-0614-despliegue/
├── app/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── nginx/
│   ├── certs/
│   │   └── app.daw.local.crt
│   └── conf.d/
│       └── app.conf
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## 3. Instrucciones de despliegue

### Paso 1: Generación de certificados TLS autofirmados
En primer lugar, se generan localmente las claves criptográficas para el dominio virtual `app.daw.local`. El certificado debe ser RSA de 2048 bits, con una validez de 365 días y contener la extensión Subject Alternative Name (SAN) necesaria para evitar advertencias de seguridad en navegadores modernos.
La clave privada (`app.daw.local.key`) permanece excluida del control de versiones mediante `.gitignore` por seguridad. 

Comando de referencia para su generación:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/certs/app.daw.local.key \
  -out nginx/certs/app.daw.local.crt \
  -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" \
  -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
```

### Paso 2: Construcción y arranque de los servicios
En segundo lugar, se realiza el levantamiento de la infraestructura en segundo plano compilando la imagen de la aplicación:

```bash
docker compose up -d --build
```

---

## 4. Protocolo de verificación y evidencias

### Prueba 1: Estado y salud de los contenedores
Verificación de que `daw0614_app` alcanza el estado `healthy` y `daw0614_proxy` expone únicamente los puertos `80` y `443`.

```bash
docker compose ps
```
![Prueba 1 - Estado de los contenedores](docs/img/prueba1.png)

### Prueba 2: Redirección forzada HTTP -> HTTPS
Comprobación de que toda petición HTTP al puerto `80` recibe una respuesta `301 Moved Permanently` apuntando a `https://app.daw.local`. (En la captura aparece previamente el comando `nginx -s reload` utilizado para recargar en caliente la configuración de Nginx y aplicar el certificado TLS sin detener el contenedor)

```bash
curl -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/api/health
```

![Prueba 2 - Redirección forzada HTTP a HTTPS](docs/img/prueba2.png)

### Prueba 3: Handshake TLS, certificado y cabeceras de seguridad
Validación de la negociación TLS (`TLSv1.2`/`TLSv1.3`), el sujeto del certificado (`CN=app.daw.local`), la ocultación de versión de Nginx (`server: nginx`) y las cabeceras de endurecimiento (`HSTS`, `nosniff`, `DENY`).

```bash
curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health
```

![Prueba 3 - Handshake TLS, certificado y cabeceras de seguridad](docs/img/prueba3.png)

### Prueba 4: Cooperación Proxy -> App (propagación de cabeceras)
Verificación de que el backend Express reconoce el protocolo original (`https`) y la dirección del cliente mediante `X-Forwarded-Proto` y `X-Forwarded-For`.

```bash
curl -ks --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/info
```

![Prueba 4 - Cooperación Proxy y App](docs/img/prueba4.png)

### Prueba 5: Aislamiento de red y usuario sin privilegios
Comprobación de que el puerto `3000` del backend es inaccesible desde el host (`Connection refused`) y de que el proceso Node.js se ejecuta bajo el usuario `node`.

```bash
curl -I http://127.0.0.1:3000/api/health
docker exec daw0614_app whoami
```

![Prueba 5 - Aislamiento de red y usuario sin privilegios](docs/img/prueba5.png)

### Prueba 6: Registros estructurados en JSON
Inspección del fichero de acceso generado por Nginx comprobando el formato JSON estricto con métricas de rendimiento y *upstream*.

```bash
tail -n 5 logs/nginx/app_access.json.log
```

![Prueba 6 - Registros estructurados en JSON](docs/img/prueba6.png)
