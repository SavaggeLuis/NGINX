# Documentación de Instalación y Configuración de NGINX + PHP-FPM 8.4

## Portada 
Alumnos: 
Zavala Cobos Donovan Alexander
Mendoza Peña Luis Fernando
De la Cruz Paez Ian Rodrigo
Lopez Meza Uriel Abraham


## Objetivos generales.

Diseñar, compilar e implementar una infraestructura de servidor web de alto rendimiento sobre el sistema operativo AlmaLinux, utilizando la integración nativa de NGINX 1.31.0 y PHP-FPM 8.4 a través de sockets UNIX locales, garantizando el aislamiento de recursos mediante SystemD Slices y la persistencia automatizada del entorno ante reinicios del sistema.




## Objetivos específicos

Esta documentación describe el proceso completo de:

- Compilación e instalación de NGINX desde código fuente
- Compilación e instalación de PHP 8.4 con PHP-FPM
- Configuración de servicios systemd
- Configuración de sockets UNIX
- Ajustes de permisos
- Configuración de Firewall
- Verificación de funcionamiento

---

# 1. Compilación e Instalación de NGINX

## Entrar al directorio fuente

```bash
cd /usr/src/nginx-1.31.0
```

## Configurar compilación

```bash
./configure \
  --prefix=/srv/nginx \
  --user=nginx \
  --group=nginx \
  --with-http_ssl_module \
  --with-http_v2_module \
  --with-threads
```

## Compilar NGINX

```bash
make -j$(nproc)
```

## Instalar NGINX

```bash
make install
```

## Verificar versión instalada

```bash
/srv/nginx/sbin/nginx -v
```

---

# 2. Compilación e Instalación de PHP 8.4

## Entrar al directorio de fuentes

```bash
cd /usr/src
```

## Extraer código fuente

```bash
tar -xzvf php-8.4.1.tar.gz
```

## Configurar PHP

```bash
./configure \
  --prefix=/srv/nginx/php84 \
  --enable-fpm \
  --with-fpm-user=nginx \
  --with-fpm-group=nginx \
  --enable-intl \
  --with-mhash \
  --enable-mbstring \
  --enable-gd \
  --with-jpeg \
  --with-freetype \
  --enable-sockets
```

## Limpiar compilaciones anteriores

```bash
make clean
```

## Compilar PHP

```bash
make -j$(nproc)
```

## Instalar PHP

```bash
make install
```

---

# 3. Configuración de PHP-FPM

## Copiar php.ini

```bash
cp php.ini-development /srv/nginx/php84/lib/php.ini
```

## Copiar configuraciones por defecto

```bash
cp /srv/nginx/php84/etc/php-fpm.conf.default \
   /srv/nginx/php84/etc/php-fpm.conf

cp /srv/nginx/php84/etc/php-fpm.d/www.conf.default \
   /srv/nginx/php84/etc/php-fpm.d/www.conf
```

---

# 4. Configuración del Socket UNIX

## Definir socket

```bash
sed -i 's|^listen = .*|listen = /tmp/php84.sock|' \
/srv/nginx/php84/etc/php-fpm.d/www.conf
```

## Configurar permisos del socket

```bash
sed -i 's|^;listen.owner = .*|listen.owner = nginx|' \
/srv/nginx/php84/etc/php-fpm.d/www.conf

sed -i 's|^;listen.group = .*|listen.group = nginx|' \
/srv/nginx/php84/etc/php-fpm.d/www.conf

sed -i 's|^;listen.mode = .*|listen.mode = 0660|' \
/srv/nginx/php84/etc/php-fpm.d/www.conf
```

---

# 5. Creación de Servicios systemd

## Servicio NGINX

Archivo:

```bash
/etc/systemd/system/nginx.service
```

Contenido:

```ini
[Unit]
Description=Servidor NGINX Compilado
After=network.target

[Service]
Type=forking
ExecStart=/srv/nginx/sbin/nginx
ExecReload=/srv/nginx/sbin/nginx -s reload
ExecStop=/srv/nginx/sbin/nginx -s quit
PrivateTmp=false
Slice=webserver.slice

[Install]
WantedBy=multi-user.target
```

## Servicio PHP-FPM 8.4

Archivo:

```bash
/etc/systemd/system/php-fpm8.4.service
```

Contenido:

```ini
[Unit]
Description=PHP 8.4 FastCGI Process Manager
After=network.target

[Service]
Type=simple
ExecStart=/srv/nginx/php84/sbin/php-fpm --nodaemonize
ExecReload=/bin/kill -USR2 $MAINPID
PrivateTmp=false
Slice=webserver.slice

[Install]
WantedBy=multi-user.target
```

---

# 6. Recargar systemd

```bash
systemctl daemon-reload
```

# 7. Habilitar Servicios

```bash
systemctl enable --now nginx.service
systemctl enable --now php-fpm8.4.service
```

---

# 8. Verificación de Configuración

```bash
/srv/nginx/sbin/nginx -t
```

```bash
systemctl status nginx.service
systemctl status php-fpm8.4.service
```

```bash
journalctl -xeu nginx.service --no-pager
```

---

# 9. Configuración de Permisos

```bash
chown -R nginx:nginx /srv/nginx
chmod -R 755 /srv/nginx
```

---

# 10. SELinux

```bash
setenforce 0
```

Editar:

```bash
/etc/selinux/config
```

---

# 11. Firewall

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

---

# 12. Verificar Puerto 80

```bash
ss -tulpn | grep :80
```

---

# 13. Configuración del Socket PHP

```bash
ls -la /tmp/php84.sock
chmod 666 /tmp/php84.sock
chown nginx:nginx /tmp/php84.sock
```

---

# 14. Página de Prueba PHP

```bash
echo "<?php phpinfo(); ?>" > /srv/nginx/html/phpinfo.php
```

```bash
chown -R nginx:nginx /srv/nginx/html/
```

---

# 15. Reinicio de Servicios

```bash
systemctl restart php-fpm8.4.service
systemctl restart nginx.service
```

---

# 16. Reinicio y Apagado

```bash
reboot
poweroff
```

---

# 17. Verificación Final

```bash
/srv/nginx/sbin/nginx -V
```

```bash
systemctl status nginx.service
systemctl status php-fpm8.4.service
```

---

# Rutas Importantes

| Componente | Ruta |
|---|---|
| NGINX | `/srv/nginx` |
| PHP 8.4 | `/srv/nginx/php84` |
| Configuración NGINX | `/srv/nginx/conf/nginx.conf` |
| Socket PHP | `/tmp/php84.sock` |
| HTML Público | `/srv/nginx/html` |

---

# Comandos Útiles

```bash
systemctl restart nginx
systemctl restart php-fpm8.4
```

```bash
journalctl -u nginx.service -f
journalctl -u php-fpm8.4.service -f
```

```bash
/srv/nginx/sbin/nginx -t
```

```bash
ps aux | grep nginx
ps aux | grep php-fpm
```

## Bibliografías

NGINX, Inc. (s.f.). Installing NGINX Open Source. NGINX Documentation. Recuperado el 25 de mayo de 2026, de NGINX Documentation

The PHP Group. (s.f.). PHP Manual – FastCGI Process Manager (FPM). PHP Documentation. Recuperado el 25 de mayo de 2026, de PHP Official Documentation

freedesktop.org. (s.f.). systemd.service — Service unit configuration. systemd Documentation. Recuperado el 25 de mayo de 2026, de systemd Official 

Documentation NGINX. (s.f.). NGINX Open Source Repository. GitHub. Recuperado el 25 de mayo de 2026, de NGINX GitHub Repository
Debian Project. (2025). systemd/Services. Debian Wiki. Recuperado el 25 de mayo de 2026, de Debian Wiki - systemd Services