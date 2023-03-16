<h1>Tareas de mantenimiento</h1>

<p>
<strong>Meta:</strong>
<br>Realizar las tareas de mantenimiento típicas de la plataforma IDM
</p>
<p>
<strong>Objetivos:</strong>
<br>- Recuperación de clave de admin
<br>- Respaldo y restauración
<br>- Actualización
</p>

<strong>Requisitos:</strong>
<br><strong>- Servidor IDM</strong>
<br><strong>- Cliente IDM</strong><br>
</p>

<h3><strong>## Recuperación de la clave de admin</strong></h3>

La recuperación de la clave de admin se realiza con un terminal de linux como root, siendo necesario la clave de Directory Manager el cual es un dato de instalación que debe ser documentado, para ello usamos el siguiente comando en el caso del domain01 (adaptar a su dominio)

```
# ldappasswd -D "cn=Directory Manager" -W -s <new_admin_password> -H ldaps://idm.domain01.net uid=admin,cn=users,cn=accounts,dc=domain01,dc=net
```

<h3><strong>## Respaldo y recuperación de plataforma</strong></h3>

El respaldo de la plataforma puede hacerse con un script automatizado
```
[root@idm ~]# ipa-backup
Preparing backup on idm.domain08.net
Stopping IPA services
Backing up ipaca in DOMAIN08-NET to LDIF
Backing up userRoot in DOMAIN08-NET to LDIF
Backing up DOMAIN08-NET
Backing up files
Starting IPA service
Backed up to /var/lib/ipa/backup/ipa-full-2023-03-15-21-55-55
The ipa-backup command was successful
```

El script de respaldo generara una carpeta con toda la información necesaria para restaurar la plataforma, por ello podemos borrar algunos elementos del IDM como usuarios o equipos, recuerde que para el procedimiento de restore debera contar con la contraseña de Directory Manager

```
[root@idm ~]# ipa-restore /var/lib/ipa/backup/ipa-full-2023-03-15-21-55-55
Directory Manager (existing master) password: *******

Preparing restore from /var/lib/ipa/backup/ipa-full-2023-03-15-21-55-55 on idm.domain08.net
Performing FULL restore from FULL backup
Temporary setting umask to 022
Restoring data will overwrite existing live data. Continue to restore? [no]: yes
Each master will individually need to be re-initialized or
re-created from this one. The replication agreements on
masters running IPA 3.1 or earlier will need to be manually
re-enabled. See the man page for details.
Disabling all replication.
Stopping IPA services
Systemwide CA database updated.
Restoring files
Systemwide CA database updated.
Restoring from userRoot in DOMAIN08-NET
Restoring from ipaca in DOMAIN08-NET
Restarting GSS-proxy
Starting IPA services
Restarting SSSD
Restarting oddjobd
Restoring umask to 18
The ipa-restore command was successful
```

<h3><strong>## Actualización de la plataforma</strong></h3>

Para actualizar la plataforma de IDM podemos apoyarnos en la suscripcion o en un repositorio con un nivel de actualizacion superior al que se tiene implementado, por ejemplo nuestro repositorio apunta al ISO de RHEL 8.2

```
# cat /etc/yum.repos.d/rhel.repo
[BaseOS]
name=BaseOS
enabled=1
baseurl=ftp://192.168.100.203/rhel82/BaseOS
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
###
[AppStream]
name=AppStream
enabled=1
baseurl=ftp://192.168.100.203/rhel82/AppStream
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

Antes de realizar cualquier mantenimiento se sugiere realizar respaldos de la plataforma a nivel de VM o una solucion de backup externa. Modificamos para que ahora apunte al RHEL 8.3
```
# vi /etc/yum.repos.d/rhel.repo
[BaseOS]
name=BaseOS
enabled=1
baseurl=ftp://192.168.100.203/rhel83/BaseOS
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
###
[AppStream]
name=AppStream
enabled=1
baseurl=ftp://192.168.100.203/rhel83/AppStream
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

Documentamos la version actual de IDM
```
# rpm -qa | grep ipa-server
ipa-server-dns-4.8.4-7.module+el8.2.0+6046+aaa49f96.noarch
ipa-server-common-4.8.4-7.module+el8.2.0+6046+aaa49f96.noarch
ipa-server-4.8.4-7.module+el8.2.0+6046+aaa49f96.x86_64
```

Realizamos la actualización de rpms

```
# yum update -y
```

Luego ejecutamos el comando ipa-upgrade

```
# ipa-upgrade
```

Finalmente en caso sea necesario, reiniciar el servidor(Actualizaciones de Kernel)
```
# reboot
```

Volver a validar el versionamiento del IDM y el status de los servicios

```
# rpm -qa | grep ipa-server
ipa-server-dns-4.8.4-7.module+el8.2.0+6046+aaa49f96.noarch
ipa-server-common-4.8.4-7.module+el8.2.0+6046+aaa49f96.noarch
ipa-server-4.8.4-7.module+el8.2.0+6046+aaa49f96.x86_64
$ ipactl status
```











