# Práctica 1.4 — Configuración de HTTPS con certificado autofirmado

## 1. Objetivo

Configurar Apache para servir una aplicación web mediante HTTPS utilizando un certificado SSL/TLS autofirmado generado con OpenSSL.

El proceso consiste en:
1. Preparar las variables del certificado.
2. Generar el certificado y su clave privada.
3. Configurar Apache para utilizar HTTPS.
4. Redirigir las peticiones HTTP a HTTPS.
5. Comprobar que el servidor funciona correctamente.

## 2. Requisitos

- Instancia EC2 Ubuntu ya preparada.
- Acceso SSH.
- Apache instalado y funcionando.
- OpenSSL instalado.
- Puertos 80 y 443 disponibles.
- Repositorio de la práctica.

> En esta práctica se parte de una máquina que ya tiene LAMP instalado. El script `install-lamp.sh` se utiliza únicamente si fuera necesario instalar el entorno desde cero.

## 3. Estructura del proyecto

```text
practica1.4Despliegue/
├── README.md
├── conf/
│   ├── 000-default.conf
│   └── default-ssl.conf
├── evidencias/
│   ├── 01-ejecucion-script-certificado.png
│   ├── 02-conexion-no-segura.png
│   └── 03-detalles-certificado.png
└── scripts/
    ├── .env
    ├── .env.example
    ├── install-lamp.sh
    └── setup_selfsigned_certificate.sh
```

## 4. Procedimiento de ejecución

### Paso 1. Descargar el repositorio

```bash
git clone https://github.com/IzanGarciaMartin/practica1.4Despliegue.git
cd practica1.4Despliegue
```

### Paso 2. Preparar las variables del certificado

Crear el archivo `.env` a partir de la plantilla:

```bash
cp scripts/.env.example scripts/.env
```

Editar el archivo:

```bash
nano scripts/.env
```

Rellenar las siguientes variables:

| Variable | Contenido |
|---|---|
| `OPENSSL_COUNTRY` | Código del país (ES). |
| `OPENSSL_PROVINCE` | Provincia. |
| `OPENSSL_LOCALITY` | Localidad. |
| `OPENSSL_ORGANIZATION` | Organización. |
| `OPENSSL_ORGUNIT` | Unidad organizativa. |
| `OPENSSL_COMMON_NAME` | IP pública o dominio utilizado para acceder a la web. |
| `OPENSSL_EMAIL` | Correo electrónico. |

**IMPORTANTE:** `OPENSSL_COMMON_NAME` debe coincidir con la dirección que se utilizará en el navegador.

El script genera automáticamente el SAN:
- Si se introduce una dirección IP, utiliza `IP:`.
- Si se introduce un dominio, utiliza `DNS:`.

Guardar con `Ctrl + O`, confirmar con Enter y salir con `Ctrl + X`.

### Paso 3. Ejecutar el script principal

```bash
sudo bash scripts/setup_selfsigned_certificate.sh
```

Este script realiza automáticamente las siguientes operaciones:

1. Comprueba que existe `scripts/.env`.
2. Carga y valida las variables necesarias.
3. Genera el certificado y la clave privada con OpenSSL.
4. Configura los permisos de ambos archivos.
5. Copia los archivos de configuración de Apache.
6. Habilita los módulos SSL y rewrite.
7. Habilita el sitio HTTPS.
8. Comprueba la configuración de Apache.
9. Recarga el servicio Apache.

**Archivos generados:**

| Archivo | Ubicación |
|---|---|
| Certificado | `/etc/ssl/certs/apache-selfsigned.crt` |
| Clave privada | `/etc/ssl/private/apache-selfsigned.key` |

El certificado tiene una validez de 365 días y utiliza RSA de 2048 bits.

## 5. Configuración de Apache

Los archivos de configuración se encuentran en `conf/`.

### 5.1. `000-default.conf`

Configura el sitio HTTP mediante el puerto 80.

Incluye una regla de redirección permanente (301) para enviar las peticiones HTTP a HTTPS.

### 5.2. `default-ssl.conf`

Configura el sitio HTTPS mediante el puerto 443.

Las directivas principales son:

```apache
SSLEngine on
SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```

Indican a Apache que active SSL y dónde encontrar el certificado y la clave privada.

## 6. Comprobaciones

### 6.1. Comprobar la sintaxis de Apache

```bash
sudo apache2ctl configtest
```

Resultado esperado:

```text
Syntax OK
```

### 6.2. Comprobar el estado de Apache

```bash
sudo systemctl status apache2 --no-pager
```

El servicio debe aparecer como `active (running)`.

### 6.3. Comprobar HTTPS

```bash
curl -k -I https://localhost
```

Se espera una respuesta HTTP correcta, normalmente `200 OK`.

La opción `-k` permite realizar la petición aunque el certificado no esté firmado por una autoridad certificadora de confianza.

### 6.4. Comprobar la redirección HTTP

```bash
curl -I http://localhost
```

Se espera una respuesta `301 Moved Permanently` que redirija a HTTPS.

### 6.5. Comprobar desde el navegador

Acceder a:

```text
https://IP_PUBLICA
```

O utilizar el dominio configurado en el certificado.

Al ser un certificado autofirmado, el navegador mostrará una advertencia de seguridad. Es normal: el certificado no ha sido emitido por una autoridad certificadora reconocida.

## 7. Problemas frecuentes

| Problema | Posible solución |
|---|---|
| No existe `scripts/.env` | Ejecutar `cp scripts/.env.example scripts/.env` y rellenarlo. |
| Faltan variables del certificado | Revisar los campos de `scripts/.env`. |
| Error en `apache2ctl configtest` | Revisar los archivos de configuración de Apache. |
| Apache no arranca | Consultar `sudo systemctl status apache2` y `sudo journalctl -u apache2 -n 50 --no-pager`. |
| No funciona HTTPS | Comprobar que SSL está habilitado y que existen el certificado y la clave privada. |
| El navegador muestra una advertencia | Es normal al utilizar un certificado autofirmado. |
| El certificado no coincide con la dirección | Revisar `OPENSSL_COMMON_NAME` y regenerar el certificado. |

## 8. Uso de inteligencia artificial

Durante la realización de esta práctica se ha utilizado inteligencia artificial como herramienta de apoyo para comprender los certificados autofirmados, revisar las configuraciones de Apache, preparar los scripts y resolver errores durante el proceso.

La configuración final y las comprobaciones se han realizado sobre la propia instancia EC2.

## 9. Evidencias

### Evidencia 1. Ejecución del script de generación del certificado

![Ejecución del script](evidencias/01-ejecucion-script-certificado.png)

### Evidencia 2. Advertencia del navegador al acceder mediante HTTPS

![Advertencia del navegador](evidencias/02-conexion-no-segura.png)

### Evidencia 3. Detalles del certificado autofirmado

![Detalles del certificado](evidencias/03-detalles-certificado.png)
