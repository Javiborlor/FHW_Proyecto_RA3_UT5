# ENTREGA ÚNICA · Reto 01

> Este documento reúne toda la información necesaria para exportar la entrega final a PDF.

---

# Proyecto de FHW · RA3 · UT5

## Reto 01

# Selección de ISOs Linux ligeras para HP Compaq dc7800

**Alumno/a:** Javier Borrueco Lorite
**Grupo:** 3
**Curso:** 1º
**Fecha:** 14/04/2026

---

> En este reto se analiza un equipo real, se seleccionan 3 ISOs Linux adecuadas y se prueban las 3 en una máquina virtual antes de pasar al aula taller.

## 2. Introducción

En este reto se plantea una situación parecida a la de un taller técnico real: antes de instalar un sistema en un equipo antiguo, conviene preparar varias opciones y comprobarlas.

El equipo objetivo es un **HP Compaq dc7800**, un ordenador veterano que puede presentar limitaciones de hardware. Por ello, en lugar de apostar por una sola distribución, se seleccionan varias **ISOs Linux ligeras** y se validan previamente en una **máquina virtual**.

La idea es parecida a llevar tres llaves para una cerradura vieja: puede que la primera abra a la primera, puede que otra se atasque, y puede que una tercera sea la que finalmente permita trabajar sin problemas. Por eso en este reto se eligen **tres candidatas**, se comparan y se prueban.

Los objetivos concretos son:

- analizar el hardware del equipo real;
- seleccionar tres distribuciones Linux razonables;
- justificar técnicamente cada elección;
- probar las tres en una VM;
- documentar resultados con capturas;
- decidir un orden de instalación para el aula taller.

## 3. Análisis del equipo real

## 1. Identificación del equipo

* **Marca y modelo:** HP Compaq dc7800
* **Número o variante del equipo (si aparece):** 3
* **Ubicación o identificación en el aula:** *(Rellena esto con la mesa o taller exacto donde estéis)*

## 2. Procesador

* **Modelo de CPU:** Intel Core 2 Duo E6750
* **Número de núcleos:** 2 núcleos (Dual-Core)
* **Arquitectura observada o probable:** x86-64 (Procesador de 64 bits). Frecuencia base de 2.66 GHz, 4MB de Caché L2 y 1333 MHz de FSB.

## 3. Memoria RAM

* **Cantidad total instalada:** 1 GB
* **Tipo de memoria:** DDR2 a 667 MHz (Módulo exacto: Elpida EBE11UD8AGWA6E-E / 1GB 2Rx8 PC2-5300U).

## 4. Almacenamiento

* **Tipo de unidad (HDD/SSD):** HDD (Disco duro mecánico SATA). *Nota: Se identificó también la fuente de alimentación HP DPS-240MB-1 A.*
* **Capacidad:** 250 GB (248 GB de capacidad real utilizable).
* **Observaciones:** Se encuentra en buen estado físico y operativo.

## 5. Arranque y firmware

* **¿Se ha observado BIOS o UEFI?:** BIOS (Legacy). El equipo es anterior al estándar UEFI moderno.
* **Observaciones del menú de arranque:** Se tuvo que sustituir la pila CR2032 de la placa base (pila CMOS) porque el equipo no guardaba la configuración del sistema ni la fecha/hora.
* **Comentarios sobre el particionado previsto:** Al utilizar BIOS, la tabla de particiones del disco deberá ser MBR (Master Boot Record), no GPT. Se recomienda hacer una copia de seguridad previa.

## 6. Puertos y conectividad

* **USB disponibles:** 8 puertos USB 2.0 en total (generalmente 2 frontales y 6 traseros).
* **Red:** Sí, puerto Gigabit Ethernet (RJ-45).
* **Otros datos relevantes:** Dispone de salidas de vídeo VGA, puertos de audio (auriculares/micrófono) y puertos PS/2 para teclado y ratón antiguos.

## 7. Valoración inicial

Se trata de un equipo antiguo con recursos extremadamente limitados para los estándares actuales, destacando especialmente el cuello de botella de tener **solo 1 GB de memoria RAM DDR2** y un disco duro mecánico. Por tanto, es inviable instalar sistemas operativos modernos pesados (como Windows 10/11 o Ubuntu estándar). Deberemos usar una imagen ISO de una distribución Linux catalogada como "muy ligera", con entornos de escritorio de bajo consumo de recursos (como XFCE, LXDE o manejadores de ventanas) para que el equipo sea funcional.

## 4. Selección de las 3 ISOs

### 4.1 Criterios usados

Las tres distribuciones seleccionadas responden al criterio técnico de maximizar el rendimiento y la vida útil de un equipo severamente limitado por 1 GB de memoria RAM y un disco duro mecánico antiguo. Se ha primado el uso de sistemas de 64 bits que prescinden de procesos en segundo plano pesados  o que utilizan entornos de escritorio de ultra bajo consumo para mantener el consumo de RAM en reposo por debajo de los 250 MB, garantizando así margen suficiente para ejecutar aplicaciones básicas en el aula.

### 4.2 Tabla comparativa


| **ISO**         | **Versión** | **Arquitectura** | **RAM mínima** | **Disco mínimo** | **Tamaño ISO** | **Ventajas**                                                        | **Inconvenientes**                                                         | **Decisión** |
| ----------------- | -------------- | ------------------ | ----------------- | ------------------- | ----------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------- | --------------- |
| **antiX Linux** | 23.1         | x64              | 256 MB          | 5 GB              | 1.0 GB          | Rendimiento extremo sin`systemd`; maximiza la memoria RAM libre.    | Entorno gráfico básico; mayor curva de aprendizaje inicial.              | Principal     |
| **Q4OS (TDE)**  | 5.4          | x64              | 128 MB          | 3 GB              | 1.1 GB          | Interfaz idéntica a Windows clásico; muy fácil para los alumnos. | Las aplicaciones modernas (navegadores) saturarán el equipo rápidamente. | Alternativa   |
| **Puppy Linux** | 10.0.8       | x64              | 512 MB          | < 1 GB            | ~600 MB         | Se carga 100% en la RAM; funciona aunque el disco duro esté roto.  | Gestión de archivos inusual; usa modo administrador (root) por defecto.   | Respaldo      |

## Resumen de la comparación

Tras analizar las tres opciones para el HP Compaq dc7800, antiX Linux se posiciona como la opción más fuerte y principal porque es la que ofrece mayor rendimiento técnico bruto al prescindir de procesos en segundo plano pesados, dejando la mayor cantidad de RAM libre posible para el usuario.

Por otro lado, Q4OS representa la opción más equilibrada para un aula taller; aunque técnicamente consuma recursos parecidos, su entorno de escritorio Trinity reduce drásticamente la fricción y el rechazo de los alumnos al ser casi idéntico visualmente a Windows. Finalmente, Puppy Linux queda como la red de seguridad perfecta: su capacidad para ejecutarse de forma "frugal" directamente desde la memoria RAM nos garantiza que el equipo seguirá siendo útil en clase incluso si su viejo disco duro mecánico falla de forma irreversible.

### 4.3 Ficha resumida de ISO 01

* **Distribución:** antiX Linux
* **Versión:** 23.1 Base x64
* **Motivo de elección:** Maximiza el rendimiento del equipo al prescindir de procesos pesados, dejando casi 800 MB de RAM libres para el usuario.
* **Papel dentro del plan:** Opción principal.

### 4.4 Ficha resumida de ISO 02

* **Distribución:** Q4OS
* **Versión:** 5.4 Aquarius - Edición Trinity
* **Motivo de elección:** Ofrece un entorno gráfico casi idéntico al Windows clásico, lo que reduce la curva de aprendizaje de los alumnos en el aula taller.
* **Papel dentro del plan:** Alternativa.

### 4.5 Ficha resumida de ISO 03

* **Distribución:** Puppy Linux
* **Versión:** 10.0.8 BookwormPup64
* **Motivo de elección:** Su capacidad para ejecutarse íntegramente desde la memoria RAM garantiza que el equipo funcione incluso si el disco duro mecánico original falla.
* **Papel dentro del plan:** Respaldo.

---

## 5. Configuración de la máquina virtual

Se ha utilizado **Oracle VM VirtualBox 7.0** configurando los parámetros para emular fielmente los cuellos de botella del equipo real. La configuración aplicada es:

* **CPU:** 2 núcleos.
* **RAM:** 1024 MB.
* **Disco virtual:** 250 GB dinámico.
* **Firmware:** BIOS.
* **Red y Gráficos:** Adaptador NAT; Controlador VMSVGA con 32 MB.

---

## 6. Resultados de las pruebas

### 6.1 ISO 01 (antiX Linux)

* **¿Arranca?:** Sí, carga el entorno "Live" de forma ágil y veloz en menos de 30 segundos.
* **¿Entra al instalador?:** Sí. El instalador nativo  es básico pero fluido y responde sin retrasos.
* **¿Se instala?:** Sí, el proceso de copia de archivos y particionado finaliza con éxito en unos 10 minutos.
* **¿Arranca después?:** Sí, arranca desde el disco virtual vía GRUB consumiendo menos de 200 MB de RAM en reposo.
* **Incidencias:** Ninguna destacable. La resolución de pantalla es básica en la VM por la falta de *Guest Additions* , pero no afectará al equipo físico.

### 6.2 ISO 02 (Q4OS Trinity)

* **¿Arranca?:** Sí, el escritorio Live carga correctamente y muestra su entorno visual tipo Windows clásico.
* **¿Entra al instalador?:** Sí. Usa el instalador gráfico moderno Calamares, facilitando enormemente el particionado.
* **¿Se instala?:** Sí, sin interrupciones y manteniendo la estabilidad del entorno con solo 1 GB de RAM.
* **¿Arranca después?:** Sí. Durante el primer arranque se debe configurar el perfil de escritorio.
* **Incidencias:** El consumo inicial de RAM es ligeramente superior al de antiX, dejando menos margen para navegadores web.

### 6.3 ISO 03 (Puppy Linux)

* **¿Arranca?:** Sí. Tarda unos segundos en copiar el sistema base a la memoria RAM, pero luego su ejecución es instantánea.
* **¿Entra al instalador?:** Sí, aunque utiliza el Universal Installer , que está basado en texto/cuadros de diálogo y resulta menos intuitivo.
* **¿Se instala?:** Sí, se realiza una instalación "Frugal" exitosa ocupando poquísimo espacio.
* **¿Arranca después?:** Sí. Requiere configurar un archivo de guardadobal apagar para mantener la persistencia de datos.
* **Incidencias:** La gestión de archivos y el uso por defecto del usuario administrador lo hacen inadecuado para el uso diario de los alumnos, confirmando su rol de sistema de emergencia.

---

## 7. Conclusión final

Tras el análisis y las simulaciones, **antiX Linux se establece como la opción principal** debido a su eficiencia imbatible en la gestión de 1 GB de RAM, garantizando el mejor rendimiento bruto. **Q4OS se designa como la alternativa** perfecta en caso de que los alumnos necesiten una interfaz más amigable e intuitiva. Finalmente, **Puppy Linux queda como opción de respaldo** , asegurando que el equipo seguirá siendo operativo arrancando desde un USB si el viejo disco duro físico presenta fallos irreparables.

---

## 8. Bibliografía

* antiX Linux. Página oficial e información general del proyecto. [https://antixlinux.com/about/](https://antixlinux.com/about/)
* antiX Linux. Página de descarga oficial. [https://antixlinux.com/download/](https://antixlinux.com/download/)
* Q4OS. Página oficial y documentación técnica del entorno Trinity. [https://q4os.org/](https://q4os.org/)
* Q4OS. Página de descarga oficial. [https://q4os.org/downloads1.html](https://q4os.org/downloads1.html)
* Puppy Linux. Página oficial y repositorio del proyecto. [https://puppylinux-woof-ce.github.io/](https://puppylinux-woof-ce.github.io/)
* Puppy Linux. Documentación oficial (Requisitos mínimos del sistema). [https://wikka.puppylinux.com/MinimumSystemRequirements](https://www.google.com/search?q=https://wikka.puppylinux.com/MinimumSystemRequirements&authuser=1)
* Oracle VM VirtualBox. Documentación técnica oficial (Manual de usuario). [https://www.virtualbox.org/manual/](https://www.virtualbox.org/manual/)
