# ISO 03

## 1. Identificación

* **Nombre de la distribución:** Puppy Linux
* **Versión:** 10.0.8 (BookwormPup64)
* **Edición o sabor:** 64-bit (basado en Debian 12 Bookworm)
* **Arquitectura:** x64 (64 bits)
* **Enlace oficial de descarga:** [Link](https://forum.puppylinux.com/viewtopic.php?t=8690)

## 2. Requisitos y características

* **RAM mínima indicada por la fuente:** 512 MB de RAM (1 GB recomendado)
* **Espacio en disco mínimo:** No requiere instalación tradicional completa (su instalación "frugal" ocupa menos de 1 GB).
* **Tipo de entorno de escritorio:** JWM (Joe's Window Manager)
* **Tamaño aproximado de la ISO:** ~600 MB

## 3. Motivos de selección

Su principal ventaja como opción de "respaldo" es su capacidad para cargarse completamente en la memoria RAM al arrancar. Funciona como un sistema "Live" de altísima velocidad y apenas toca el disco duro mecánico. Si el disco del HP dc7800 estuviera dañado, fuera muy lento o presentara fallos físicos (algo muy común en hardware de esta edad), Puppy Linux permite que el equipo siga siendo 100% operativo en el aula arrancando desde un simple pendrive USB.

## 4. Posibles riesgos o dudas

La filosofía de guardar las sesiones en archivos individuales en lugar de una partición tradicional resulta confusa al principio. Además, por defecto, el sistema funciona en modo administrador único (root). En un entorno de aula con alumnos, esto implica un riesgo de seguridad, ya que cualquier usuario podría borrar archivos críticos del sistema por error.

## 5. Papel dentro del plan

* [ ] Opción principal
* [ ] Alternativa
* [X] Respaldo

## 6. Fuente consultada

* **Web o documentación oficial:** [https://wikka.puppylinux.com/MinimumSystemRequirements](https://www.google.com/search?q=https://wikka.puppylinux.com/MinimumSystemRequirements&authuser=1)
