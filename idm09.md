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
