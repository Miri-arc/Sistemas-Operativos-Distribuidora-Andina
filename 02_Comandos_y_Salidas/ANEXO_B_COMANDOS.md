# ANEXO B - COMANDOS Y CONFIGURACIONES REPRODUCIBLES



## Procedencia y alcance



Este documento organiza los extractos de comandos incluidos en el Anexo B del informe academico de Sistemas Operativos.



Los procedimientos corresponden a actividades realizadas o a reconstrucciones equivalentes documentadas para reproducir las pruebas. Por tanto, este archivo no constituye un registro original de terminal ni demuestra por si solo que cada comando haya sido ejecutado.



**Entorno previsto:** maquina virtual Ubuntu de laboratorio.



**Precauciones:**

- Verificar los PID, dispositivos, rutas y nombres antes de ejecutar comandos.

- No utilizar estos procedimientos en sistemas de produccion.

- Respaldar los archivos antes de modificar configuraciones.

- No repetir comandos destructivos ni cambios de cuentas sin revisar sus consecuencias.

- Los fragmentos no constituyen un instalador automatico completo.



---



## B.1 Inventario, servicios y diagnostico



### Informacion del sistema



```bash

cat /etc/os-release

nproc

free -h

df -h /

ip -br a

date

```



### Conectividad y actualizacion



```bash

ping -c 4 8.8.8.8

ping -c 4 google.com

sudo apt update

```



### Instalacion y activacion de servicios



```bash

sudo apt install apache2 mysql-server samba smbclient curl

sudo systemctl enable --now apache2 mysql smbd

ss -tuln

systemctl is-active apache2 mysql smbd

```



### Comprobacion de la base de datos



```bash

sudo mysql distribuidora_andina -e "SHOW TABLES;"

sudo mysql distribuidora_andina -e "SELECT COUNT(*) FROM ventas;"

```



### Herramientas de monitoreo y diagnostico



```bash

sudo apt install htop sysstat iotop stress-ng apache2-utils fio

mpstat -P ALL 2 3

uptime

ps -eo pid,user,comm,ni,%cpu,%mem --sort=-%cpu | head

ps -eo pid,user,comm,%mem,rss --sort=-%mem | head

free -h

vmstat 2 3

sysctl vm.swappiness

lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS

df -hT /

sudo du -sh /var/log /tmp

sudo ufw status

```



---



## B.2 Pruebas de CPU y servicios



### Carga de CPU



```bash

stress-ng --cpu 2 --cpu-load 100 --timeout 180s

```



Durante la carga, en otra terminal:



```bash

mpstat -P ALL 2 3

```



### Prueba HTTP con Apache



```bash

LC_ALL=C ab -n 1000 -c 40 http://127.0.0.1/

```



### Identificacion de trabajadores de prueba



```bash

ps -eo pid,ppid,ni,comm | grep stress-ng-cpu

```



El PID debe identificarse antes de aplicar el cambio de prioridad.



```bash

renice -n 15 -p PID_DEL_TRABAJADOR

```



### Nueva prueba HTTP



```bash

LC_ALL=C ab -n 1000 -c 40 http://127.0.0.1/

```



### Comprobacion de respuesta HTTP y servicios



```bash

curl -s -o /dev/null -w "HTTP: %{http_code} Tiempo: %{time_total}\\n" http://127.0.0.1/

systemd-analyze

systemctl list-units --type=service --state=running

```



**Observacion documental:** para una comparacion completa de CPU se deben registrar `mpstat`, `uptime` y el conteo de procesos en ambas condiciones. El informe indica que esta comparacion no debe declararse como realizada si no se dispone de sus registros.



---



## B.3 Memoria, procesos y concurrencia



### Configuracion de memoria virtual



```bash

sudo sysctl -w vm.swappiness=20

echo "vm.swappiness=20" | sudo tee /etc/sysctl.d/99-distribuidora-memoria.conf

```



### Prueba comparativa de swappiness



```bash

sudo sysctl -w vm.swappiness=60

stress-ng --vm 1 --vm-bytes 256M --vm-keep --timeout 25s &

CARGA=$!

sleep 5

free -h

vmstat 2 3

wait "$CARGA"

```



Segunda condicion:



```bash

sudo sysctl -w vm.swappiness=20

stress-ng --vm 1 --vm-bytes 256M --vm-keep --timeout 25s &

CARGA=$!

sleep 5

free -h

vmstat 2 3

wait "$CARGA"

```



### Identificacion de procesos zombie



```bash

ps -eo pid,ppid,stat,comm | awk '$3 ~ /^Z/'

journalctl -u systemd-oomd --no-pager

```



### Reconstruccion documentada de la prueba de proceso huerfano



El informe describe una prueba Python que captura el PID del padre antes de crear el proceso hijo, termina el padre despues de un segundo y comprueba el PID adoptante desde el hijo despues de tres segundos.



Fragmento incluido en el informe:



```python

import os, time



parent = os.getpid()



if os.fork() == 0:

    time.sleep(3)

    print(os.getpid(), parent, os.getppid(), flush=True)

    os._exit(0)

else:

    time.sleep(1)

    os._exit(0)

```



**Prueba de interbloqueo:** el informe describe dos hilos que adquieren los recursos A y B en orden inverso y utilizan `acquire(timeout=...)` para detectar el bloqueo. Los recursos deben liberarse en `finally`.



No se incorpora un script completo de interbloqueo porque el informe no proporciona su codigo original.



---



## B.4 Entrada/salida y limpieza



### Prueba de entrada y salida



La prueba requiere verificar previamente que `/mnt/disco_prueba` este montado.



```bash

mountpoint -q /mnt/disco_prueba && sudo fio --name=prueba_io \

 --filename=/mnt/disco_prueba/prueba_io.dat --size=16M --bs=4k \

 --rw=randrw --rwmixread=70 --direct=1 --ioengine=sync \

 --iodepth=1 --runtime=20 --time_based --group_reporting --eta=never

```



### Verificacion de espacio



```bash

df -h /mnt/disco_prueba

```



### Respaldo y verificacion de archivos de prueba



```bash

sudo tar -czf /srv/laboratorio_so/respaldos/logs_respaldo.tar.gz -C /mnt/disco_prueba logs

sudo tar -tzf /srv/laboratorio_so/respaldos/logs_respaldo.tar.gz

```



La eliminacion de archivos debe realizarse solamente despues de verificar el respaldo y confirmar que se trata de archivos ficticios.



---



## B.5 Rotacion, cuotas y montaje



### Configuracion de Logrotate



Archivo de referencia: `/etc/logrotate.d/distribuidora-andina`.



```text

/mnt/disco_prueba/logs/*.log {

    daily

    rotate 7

    maxsize 10M

    compress

    missingok

    notifempty

    create 0640 root root

}

```



Verificacion:



```bash

sudo logrotate -f /etc/logrotate.d/distribuidora-andina

systemctl is-enabled logrotate.timer

```



### Activacion de cuotas en el volumen de laboratorio



```bash

sudo umount /mnt/disco_prueba

sudo tune2fs -O quota /srv/laboratorio_so/disco.img

sudo mount -o loop /srv/laboratorio_so/disco.img /mnt/disco_prueba

sudo quotaon -v -u /mnt/disco_prueba

```



### Asignacion de cuota



```bash

sudo setquota -u ventas01 40960 51200 0 0 /mnt/disco_prueba

sudo mkdir -p /mnt/disco_prueba/cuotas/ventas01

sudo chown ventas01:ventas /mnt/disco_prueba/cuotas/ventas01

sudo chmod 700 /mnt/disco_prueba/cuotas/ventas01

```



Prueba de escritura:



```bash

sudo -u ventas01 dd if=/dev/zero of=/mnt/disco_prueba/cuotas/ventas01/prueba.dat bs=1M count=60

sudo repquota -s /mnt/disco_prueba

```



El comando de escritura puede fallar al alcanzar el limite de cuota. El archivo de prueba debe eliminarse despues de verificar el resultado.



### Entrada persistente de montaje



Fragmento de `/etc/fstab`:



```text

/srv/laboratorio_so/disco.img /mnt/disco_prueba ext4 loop,nofail,usrquota,grpquota 0 0

```



Verificacion:



```bash

sudo findmnt --verify --verbose

findmnt /mnt/disco_prueba

sudo quotaon -p /mnt/disco_prueba

```



**Observacion:** el identificador del dispositivo loop puede cambiar despues de reiniciar. La ruta de montaje se mantiene como referencia estable.



---



## B.6 Usuarios, Samba, cortafuegos y parches



### Retiro de privilegios administrativos



```bash

sudo gpasswd -d ventas01 sudo

sudo gpasswd -d logistica01 sudo

sudo gpasswd -d admin01 sudo

```



### Permisos por grupos



```bash

for grupo in ventas logistica administracion soporte; do

  sudo chown -R root:"$grupo" /srv/distribuidora_andina/"$grupo"

  sudo find /srv/distribuidora_andina/"$grupo" -type d -exec chmod 2770 {} +

  sudo find /srv/distribuidora_andina/"$grupo" -type f -exec chmod 660 {} +

done

```



### Usuarios Samba



```bash

sudo smbpasswd -a ventas01

sudo smbpasswd -a admin01

```



### Fragmento de configuracion Samba



Seccion de referencia para `/etc/samba/smb.conf`:



```ini

[DistribuidoraAndina]

   path = /srv/distribuidora_andina

   browseable = yes

   read only = no

   guest ok = no

   valid users = @ventas @logistica @administracion @soporte

   hosts allow = 127.0.0.1 ::1

   hosts deny = ALL

   create mask = 0660

   directory mask = 0770

   inherit permissions = yes

```



Verificacion y reinicio:



```bash

sudo testparm -s

sudo systemctl restart smbd

```



### Configuracion del cortafuegos



```bash

sudo ufw default deny incoming

sudo ufw default allow outgoing

sudo ufw allow 80/tcp

sudo ufw --force enable

```



### Desactivacion de servicios no requeridos en el laboratorio



```bash

sudo systemctl disable --now cups.service cups.socket cups.path

sudo systemctl disable --now avahi-daemon.service avahi-daemon.socket

```



### Antivirus y actualizaciones



```bash

sudo apt install clamav clamav-freshclam

clamscan --infected ~/prueba_antivirus/eicar.com.txt

sudo apt update

sudo apt upgrade

sudo dpkg --audit

```



**Precaucion:** EICAR es un archivo de prueba antivirus. Debe descargarse de su fuente oficial, analizarse sin ejecutarlo y retirarse al finalizar. No deben utilizarse contrasenas reales en comandos o capturas.



---



## B.7 Respaldos, restauracion y verificacion



### Script de referencia para respaldos



Ruta indicada en el informe: `/usr/local/sbin/respaldo_andina.sh`.



```bash

#!/bin/bash

set -e

umask 077



BASE=/srv/respaldos_andina

DESTINO="$BASE/$(date +%Y-%m-%d_%H%M%S)"



mkdir -p "$DESTINO"



mysqldump --single-transaction distribuidora_andina > "$DESTINO/base_datos.sql"



tar -czf "$DESTINO/intranet.tar.gz" -C / var/www/html etc/apache2

tar -czf "$DESTINO/archivos_samba.tar.gz" -C / srv/distribuidora_andina etc/samba

tar -czf "$DESTINO/configuraciones.tar.gz" -C / etc/ufw \

 etc/sysctl.d/99-distribuidora-memoria.conf etc/logrotate.d/distribuidora-andina



cd "$DESTINO"

sha256sum *.sql *.tar.gz > SHA256SUMS

sha256sum -c SHA256SUMS



echo "$(date) - Respaldo completado correctamente"

```



### Programacion mediante Cron



Fragmento de `/etc/cron.d/respaldo-andina`:



```cron

0 2 * * * root /usr/local/sbin/respaldo_andina.sh >> /var/log/respaldo_andina.log 2>&1

```



### Restauracion independiente



Los comandos siguientes requieren un respaldo previamente verificado y una base de restauracion que no exista.



```bash

mysql -e "CREATE DATABASE andina_restauracion;"

mysql andina_restauracion < "$DESTINO/base_datos.sql"



PRUEBA=$(mktemp -d /srv/restauracion_andina.XXXXXX)



tar -xzf "$DESTINO/archivos_samba.tar.gz" -C "$PRUEBA" srv/distribuidora_andina



diff -r /srv/distribuidora_andina "$PRUEBA/srv/distribuidora_andina"

```



### Verificacion final de servicios y configuraciones



```bash

systemctl is-active apache2 mysql smbd cron clamav-freshclam

sudo ufw status

sysctl vm.swappiness

findmnt /mnt/disco_prueba

```



**Limitaciones documentadas:** el script no implementa eliminacion automatica por retencion ni copia externa. La restauracion debe realizarse en un entorno independiente y no debe sobrescribir una base de datos existente sin autorizacion.



---



## Nota final sobre la procedencia



Este documento fue organizado a partir del Anexo B del informe academico. Los comandos y fragmentos de configuracion se presentan como material documental reproducible.



No se incluyen salidas de terminal inventadas. Las reconstrucciones equivalentes se distinguen de los registros originales y deben verificarse antes de utilizarse.

