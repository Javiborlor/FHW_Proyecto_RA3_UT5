# Prueba ISO 03

## 1. Datos generales

* **Nombre de la ISO probada:** Puppy Linux 10.0.8 64
* **Fecha:** 14 de abril de 2026
* **Software de virtualización:** Oracle VM VirtualBox 7.0.x

## 2. Configuración de la VM

* **CPU asignada:** 2 núcleos
* **RAM asignada:** 1024 MB
* **Disco virtual:** 250 GB
* **Tipo de arranque configurado:** BIOS
* **Otras opciones relevantes:** Red en modo NAT; Controlador gráfico VMSVGA con 32 MB de memoria de vídeo.

## 3. Resultado del arranque

Al iniciar la máquina virtual, aparece un menú de arranque básico. La principal diferencia observada respecto a las otras distribuciones es que el sistema indica en pantalla "Copying to RAM" . Tarda unos segundos en este proceso, pero una vez cargado el archivo principal en la memoria, el entorno de escritorio JWM aparece de forma casi instantánea y extremadamente rápida.

## 4. Resultado del instalador

En lugar de un instalador moderno guiado, se utiliza el Puppy Universal Installer. Su comportamiento es muy distinto: está basado en cuadros de diálogo de aspecto anticuado y ofrece realizar una instalación "Frugal". El instalador vuela y no consume recursos, pero la cantidad de texto técnico, menús y advertencias que muestra en pantalla lo hace bastante menos intuitivo y más confuso que los instaladores de antiX o Q4OS.

## 5. Resultado final

La instalación "Frugal" se completa en muy pocos minutos, tras lo cual se instala el gestor de arranque GRUB4DOS. Al apagar la máquina para retirar la ISO, Puppy pide crear un archivo de guardado para almacenar los cambios del usuario. Al reiniciar desde el disco duro virtual, el sistema arranca a una velocidad excelente. El consumo de RAM en reposo ronda los 150-180 MB y todo responde al instante.

## 6. Capturas relacionadas


## 7. Valoración

Es una ISO extremadamente adecuada y capaz para el hardware real del HP dc7800, pero se confirma que su rol debe ser el de respaldo. Aunque técnicamente puede ser la más ágil al ejecutarse íntegramente en la RAM, su sistema de instalación atípico, la gestión por archivos de sesión y el acceso *root* por defecto la hacen demasiado compleja para usarla como la opción principal de uso diario con alumnos.
