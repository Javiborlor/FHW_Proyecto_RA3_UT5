# Datos del HP Compaq dc7800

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
