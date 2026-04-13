# Configuración de la máquina virtual

## Software utilizado

* **Aplicación:** Oracle VM VirtualBox
* **Versión:** 7.0.x

## Configuración aplicada

* **CPU:** 2 Procesadores. Se recomienda habilitar la opción "Habilitar PAE/NX" en la pestaña de procesador.
* **RAM:** 1024 MB.
* **Disco virtual:** 250 GB .
* **Controlador de almacenamiento:** Controlador SATA, coincidiendo con la tecnología de la placa base del equipo original.
* **Red:** 1 Adaptador habilitado usando el tipo de adaptador "Intel PRO/1000 MT Desktop" para emular la tarjeta Gigabit Ethernet.
* **Audio / vídeo / otros ajustes relevantes:** - **Firmware:** BIOS tradicional .
  * **Vídeo:** Controlador VMSVGA con 32 MB de memoria de vídeo. Aceleración 3D **desactivada** para simular la gráfica integrada básica del HP.

## Relación con el equipo real

Hemos simulado con exactitud los principales cuellos de botella del HP Compaq dc7800: la memoria RAM crítica, el número de núcleos y el entorno de arranque antiguo.

Sin embargo, hay dos factores que no se pueden reproducir fielmente en VirtualBox: la gráfica y el almacenamiento. La máquina virtual utiliza una tarjeta gráfica emulada que no refleja las verdaderas limitaciones de la Intel GMA 3100 original. Además, la velocidad de lectura/escritura de la VM será mucho mayor que la del equipo real, ya que el disco virtual se está ejecutando sobre el disco duro o SSD moderno de tu ordenador actual, enmascarando la lentitud del viejo disco mecánico de 2007.

## Observación importante

La máquina virtual sirve como **banco de pruebas previo** , pero no garantiza al 100 % el mismo comportamiento que el equipo real.
