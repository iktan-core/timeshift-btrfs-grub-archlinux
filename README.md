# Respaldos automáticos del sistema en Arch Linux con TimeShift, Btrfs y hooks de pacman

Instantáneas Btrfs del sistema, tomadas automáticamente antes de cada operación de paquetes, restaurables desde GRUB sin medio externo.

---

En este repositorio documento mi configuración de TimeShift para la prevención y rescate ante desastres en mi sistema Arch Linux.

La idea es replicar el comportamiento de Snapper en openSUSE: que cada transacción de pacman se preceda automáticamente de una instantánea del sistema, de modo que siempre exista un punto de restauración exactamente en el estado previo a la operación. Sin AUR ni scripts de terceros: solo repos oficiales y un archivo `.hook`.

---

## Especificaciones

- Sistema Arch Linux con partición raíz formateada en Btrfs, con subvolúmenes `@` y `@home`
- Timeshift en modo BTRFS (solo respalda `@`; el hogar queda fuera deliberadamente: restaurar el sistema no debe borrar los archivos creados después de la instantánea)
- grub-btrfs, para poder arrancar directamente desde una instantánea desde el menú de GRUB

---

## Instalación de Timeshift y grub-btrfs

Todo viene de los repos oficiales:

```
sudo pacman -S grub-btrfs timeshift
```

El paquete `timeshift` arrastra `cronie` como dependencia, que es el planificador de las instantáneas programadas.

---

## Activar los servicios

```
sudo systemctl enable --now cronie
sudo systemctl enable --now grub-btrfsd
```

- `cronie`: ejecuta las instantáneas programadas dentro de TimeShift.
- `grub-btrfsd`: actualiza el menú de GRUB automáticamente cada vez que se crea una instantánea, para poder arrancar desde cualquiera de ellas.

---

## Configurar Timeshift

```
sudo timeshift-gtk
```

![seleccionamos BTRFS](/home/iktan-core/Im%C3%A1genes/Capturas%20de%20pantalla/Captura%20desde%202026-12-24%2019-34-45.png)

Timeshift detecta Btrfs automáticamente por el esquema de subvolúmenes. Verificar que el modo seleccionado sea BTRFS y no RSYNC.

En la programación yo elegí:

![descripción de la imagen](/home/iktan-core/Im%C3%A1genes/Capturas%20de%20pantalla/Captura%20desde%202026-12-24%2019-35-11.png)

- mensual con conservar 1
- semanal con conservar 3
- a diario con conservar 5

Crear la primera instantánea de inmediato con el botón Create, y regenerar GRUB para que aparezca como entrada de arranque:

```
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

---

## Creación del archivo .hook

Los `.hook` no son scripts: son archivos declarativos que pacman lee e interpreta. Pacman no ejecuta el archivo en sí; solo toma de él las acciones y las ejecuta en el momento indicado. Todo lo que esté en `/etc/pacman.d/hooks/` se activa sin registro adicional.

Esa ruta no existe por defecto; es el directorio designado para los hooks del administrador (los de los paquetes viven en `/usr/share/libalpm/hooks/`, y si un hook existe en ambas rutas gana el de `/etc`). La creamos si aún no existe:

```
sudo mkdir -p /etc/pacman.d/hooks
```

Luego creamos el archivo con nuestro editor favorito, por ejemplo `01-timeshift-pre.hook` (el `01-` es convención de orden: garantiza que esta instantánea se tome antes de que otros hooks hagan cambios):

```
sudo nano /etc/pacman.d/hooks/01-timeshift-pre.hook
```

Y pegamos lo siguiente:

```ini
[Trigger]
Operation = Install
Operation = Upgrade
Operation = Remove
Type = Package
Target = *

[Action]
Description = Creando instantánea TimeShift antes de la transacción
Depends = timeshift
When = PreTransaction
Exec = /usr/bin/timeshift --create --comments "antes de transacción de pacman"
AbortOnFail = False
```

Qué hace cada línea:

- `[Trigger]`: sección que define cuándo se dispara el hook.
- `Operation = Install / Upgrade / Remove`: una línea por cada tipo de transacción de paquetes que lo activa (instalar, actualizar o quitar). Con las tres, cualquier operación de pacman genera instantánea.
- `Type = Package`: el disparador aplica sobre paquetes individuales.
- `Target = *`: coincide con cualquier paquete. Combinado con lo anterior: se dispara en toda transacción que toque al menos un paquete.
- `[Action]`: sección que define qué hacer cuando el disparador actúa.
- `Description = ...`: el mensaje que pacman muestra en pantalla al ejecutar la acción (es la línea que veremos en la terminal).
- `Depends = timeshift`: solo intenta ejecutarse si el paquete `timeshift` está instalado; evita errores si algún día se desinstala.
- `When = PreTransaction`: momento de la ejecución: antes de que pacman toque el sistema. Es lo importante: la instantánea captura el estado exacto previo a la operación.
- `Exec = ...`: el comando que pacman ejecuta. Crea la instantánea con un comentario que la identifica en la interfaz de TimeShift.
- `AbortOnFail = False`: si la instantánea fallara, pacman continúa con la transacción normal en lugar de abortarla.

Guardamos y listo: no hay que darle permisos de ejecución ni registrar nada, pacman solo lee el archivo. Cualquier transacción mostrará esto antes de procesar los paquetes:

```
:: Ejecutando los «hooks» de preinstalación...
(1/1) Creando instantánea TimeShift antes de la transacción
```

---

## Verificación

Con cualquier operación de pacman, por pequeña que sea:

```
sudo pacman -Rs paquete
```

Debe verse la línea del hook antes de la descarga o el borrado, y la instantánea aparecer en TimeShift con su comentario `antes de transacción de pacman`.

---

## Notas

- Las instantáneas viven en el mismo disco que el sistema: protegen de actualizaciones o configuraciones rotas, no de una falla física del disco. al menos que eliga un disco aparte desde timeshift
- Las instantáneas son solo de `@`; home se respalda por otra vía (cifrado y copia externa).
- Para ver el espacio que ocupa cada instantánea en la interfaz: `sudo btrfs quota enable /` (opcional, solo informativo).