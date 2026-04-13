# Plantilla de prueba en VM

## 1. Datos generales

* **Nombre de la ISO probada:** antiX Linux 23.1 Base x64
* **Fecha:** 14 de abril de 2026
* **Software de virtualización:** Oracle VM VirtualBox 7.0

## 2. Configuración de la VM

* **CPU asignada:** 2 núcleos
* **RAM asignada:** 1024 MB
* **Disco virtual:** 250 GB
* **Tipo de arranque configurado:** BIOS
* **Otras opciones relevantes:** Red en modo NAT; Controlador gráfico VMSVGA con 32 MB de VRAM.

## 3. Resultado del arranque

El sistema arranca de forma excepcionalmente rápida desde la ISO virtual. Aparece un menú de arranque (Syslinux) con opciones claras. Al seleccionar el arranque por defecto, el sistema no muestra errores gráficos y carga el entorno de escritorio en modo "Live" en menos de 30 segundos.

## 4. Resultado del instalador

Se ejecuta el instalador nativo del sistema. La interfaz es espartana y con un diseño antiguo, pero resulta muy intuitiva y no presenta retrasos al navegar por los menús con 1 GB de RAM. El particionado automático en MBR se realiza sin errores y la copia de archivos al disco duro virtual fluye a la perfección.

## 5. Resultado final

La instalación termina correctamente en aproximadamente 8-10 minutos. Tras apagar la máquina virtual, retirar la ISO virtual y reiniciar, el sistema instalado arranca directamente desde el disco duro. El entorno gráfico carga sin problemas y, al abrir el monitor del sistema, se verifica que el consumo en reposo es de apenas 160-180 MB de RAM .

## 6. Incidencias

La única incidencia destacable es que la resolución de pantalla inicial se ajustó por defecto a 800x600 o 1024x768. Al carecer del paquete de integración VirtualBox Guest Additions preinstalado, la pantalla no se redimensiona automáticamente al cambiar el tamaño de la ventana de VirtualBox, aunque esto es una limitación de la simulación y no del comportamiento que tendrá en el hardware real del HP dc7800.

## 7. Valoración

* **¿La recomendarías para el equipo real?** Totalmente. La prueba demuestra que los 1024 MB de RAM son suficientes para mover el sistema operativo base con gran agilidad, dejando más de 800 MB libres para que los alumnos abran un navegador web o utilicen herramientas del taller.
* **¿Con qué prioridad?** Opción principal.
