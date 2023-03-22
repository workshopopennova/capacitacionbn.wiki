<strong>El instructor publicara el ejercicio de final de taller el ultimo día de clases</strong>

<br><strong>Instale el servicio IDM en su equipo 192.168.100.(10+X) bajo los siguientes requerimientos:</strong>
<br>Incluya el servicio DNS con forwarder a 192.168.100.200
<br>El servidor deberá sincronizar la hora del servidor NTP 192.168.100.200
<br>Los usuarios tengan el ID desde 70000 hasta 80000
<br><a href="idm02">- Apóyese en la siguiente documentación</a>


<br><strong>Cree los siguientes usuarios y grupos de usuarios:</strong>
<br>Cree al menos 7 usuarios personales de la forma Nombre.Apellido
<br>Los 7 usuarios deberán ser de ID consecutivo y con el shell /bin/bash
<br>Aplique a un usuario la autenticación del modo Password+OTP
<br>Cree el grupo administradores y agregue 2 de sus usuarios en ese grupo
<br>Cree el grupo operadores y agregue 2 de sus usuarios en ese grupo
<br>Cree el grupo soporte y agregue 2 de sus usuarios en ese grupo
<br><a href="idm03">- Apóyese en la siguiente documentación</a>


<br><strong>Modifique el servicio DNS de la siguiente forma:</strong>
<br>Incluir un segundo forwarder a 4.2.2.1
<br>Crear una zona directa e inversa opennovalabs.pe 172.16.0.0/24 con al menos el registro client 181
<br>Cree el registro MX que rediriga las peticiones de correo al registro mail(192.168.100.20+X) el cual también deberá crear en la zona default(domainX.net)
<br><a href="idm04">- Apóyese en la siguiente documentación</a>





<p><br><a href="idm">volver</a></p>