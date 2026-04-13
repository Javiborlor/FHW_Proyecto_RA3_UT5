# Prueba ISO 02

## 1. Datos generales

* **Nombre de la ISO probada:** Q4OS 5.4 Aquarius - Trinity 64
* **Fecha:** 14 de abril de 2026
* **Software de virtualización:** Oracle VM VirtualBox 7.0.x

## 2. Configuración de la VM

* **CPU asignada:** 2 núcleos
* **RAM asignada:** 1024 MB
* **Disco virtual:** 250 GB ente)
* **Tipo de arranque configurado:** BIOS
* **Otras opciones relevantes:** Red en modo NAT; Controlador gráfico VMSVGA con 32 MB de memoria de vídeo.

## 3. Resultado del arranque

El menú de arranque inicial se muestra correctamente sin fallos gráficos. Al seleccionar la sesión "Live", el sistema carga el entorno de escritorio Trinity. Aunque el tiempo de carga es ligeramente superior al de antiX, una vez en el escritorio el sistema responde de forma ágil y destaca inmediatamente su gran similitud estética y funcional con las versiones clásicas de Windows.

## 4. Resultado del instalador

Desde el escritorio Live se ejecuta el instalador gráfico. El asistente es moderno, visual e intuitivo, lo que facilita enormemente la configuración de la zona horaria, teclado y el particionado automático en MBR. El proceso completo de copia de archivos al disco duro virtual se mantiene estable, confirmando que 1 GB de RAM puede sostener el instalador y el entorno visual a la vez sin colapsar.

## 5. Resultado final

La instalación finaliza con éxito en unos 12-15 minutos. Al extraer la ISO virtual y reiniciar, el sistema arranca desde el disco. En su primer inicio, salta el asistente "Desktop Profiler", donde es crucial seleccionar un perfil de software "Básico" para no saturar el equipo. Tras esta configuración, el sistema es totalmente funcional y el monitor de recursos indica un consumo en reposo de entre 200 y 250 MB de RAM.

## 6. Capturas relacionadas


## 7. Valoración

Es una distribución muy adecuada para el equipo real y se consolida como una excelente alternativa . Su principal punto fuerte es la curva de aprendizaje casi nula para los alumnos gracias a su interfaz tipo Windows. El único inconveniente es que consume entre 50 y 80 MB más de RAM inicial que antiX, lo que nos dejará un margen un poco más crítico al momento de abrir el navegador web en el HP dc7800.
