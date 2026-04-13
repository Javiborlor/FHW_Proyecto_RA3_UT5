# Prueba ISO 01

## 1. Datos generales

* **Nombre de la ISO probada:** antiX Linux 23.1 Base x64
* **Fecha:** 14 de abril de 2026
* **Software de virtualización:** Oracle VM VirtualBox 7.0.x

## 2. Configuración de la VM

* **CPU asignada:** 2 núcleos
* **RAM asignada:** 1024 MB
* **Disco virtual:** 250 GB
* **Tipo de arranque configurado:** BIOS
* **Otras opciones relevantes:** Red en modo NAT; Controlador gráfico VMSVGA con 32 MB de memoria de vídeo.

## 3. Resultado del arranque

El sistema arrancó desde la ISO virtual mostrando el menú del gestor Syslinux de forma casi instantánea. Al elegir la opción por defecto, el núcleo se cargó sin mostrar errores de compatibilidad y levantó el entorno "Live" con el escritorio IceWM en menos de 30 segundos, demostrando ser muy ágil desde el primer momento.

## 4. Resultado del instalador

Se ejecutó el instalador propio de la distribución. El comportamiento fue muy fluido; no se apreció lentitud (lag) al cambiar de ventanas o configurar el teclado y la zona horaria, lo cual confirma que 1 GB de RAM es suficiente para este proceso. El particionado automático creó una tabla MBR correcta y la copia de archivos fluyó sin interrupciones ni cuelgues.

## 5. Resultado final

La instalación se completó con éxito en aproximadamente 10 minutos. Al retirar el medio de instalación virtual y reiniciar, la máquina virtual arrancó correctamente desde el disco duro a través de GRUB. El sistema es totalmente funcional y el consumo de memoria RAM en reposo comprobado es inferior a 200 MB.

## 6. Capturas relacionadas


## 7. Valoración

Totalmente adecuada y recomendada como opción principal para el HP Compaq dc7800. La simulación demuestra que el sistema operativo deja más de 800 MB de RAM libres, lo que dará margen real a los alumnos para abrir aplicaciones o un navegador web en el equipo físico.
