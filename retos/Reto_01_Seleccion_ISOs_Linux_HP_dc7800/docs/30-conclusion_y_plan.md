# Conclusión final y plan de instalación

## 1. Resumen del análisis

Tras auditar el hardware del HP Compaq dc7800 y simular su comportamiento en máquina virtual, se confirma que el cuello de botella crítico del equipo es su escasa memoria RAM y la degradación natural de su disco duro mecánico. Sin embargo, las pruebas virtuales demuestran que el procesador Core 2 Duo aún es capaz de mover sistemas operativos de 64 bits de forma fluida, siempre y cuando se prescinda de entornos de escritorio pesados y de procesos en segundo plano innecesarios.

## 2. Decisión final

* **ISO elegida como opción principal:** antiX Linux 23.1 Base x64
* **ISO elegida como alternativa:** Q4OS 5.4 Aquarius - Trinity x64
* **ISO elegida como respaldo:** Puppy Linux 10.0.8 BookwormPup64

## 3. Justificación de la decisión

Este orden maximiza las posibilidades de éxito en el taller. **antiX** se corona como la opción principal porque es la que más memoria RAM libre deja al usuario, lo que es vital para poder abrir un navegador web moderno sin que el equipo colapse y empiece a usar la lenta memoria de intercambio.

**Q4OS** queda como alternativa directa; sacrificamos unos 50-80 MB extra de RAM respecto a antiX, pero ganamos una interfaz gráfica idéntica a Windows clásico, ideal si detectamos que los usuarios del aula tienen problemas para adaptarse al entorno de antiX. Finalmente, **Puppy Linux** es el respaldo perfecto de hardware: al cargarse por completo en la memoria RAM, nos garantiza que el equipo seguirá siendo útil mediante un pendrive USB incluso si el viejo disco mecánico del HP muere por completo.

## 4. Plan para el aula taller

1. **Fase 1 (Prueba de estrés):** Crear un USB booteable con antiX, arrancar en modo Live en el HP real y abrir el navegador web. Si el rendimiento es aceptable, proceder con la instalación en el disco duro.
2. **Fase 2 (Pivote por usabilidad):** Si antiX se instala bien pero resulta demasiado complejo de operar o configurar para las prácticas del taller, se formateará el equipo y se instalará Q4OS para priorizar la facilidad de uso.
3. **Fase 3 (Plan de contingencia):** Si durante la instalación de cualquiera de los anteriores el disco duro emite ruidos mecánicos, tarda horas en copiar archivos o da errores de lectura/escritura, se cancelará la instalación tradicional. Pasaremos a configurar Puppy Linux en un pendrive para que el equipo funcione como una estación de trabajo "Live" permanente.

## 5. Aprendizaje obtenido

En este reto hemos aprendido que un equipo catalogado como "obsoleto" no es necesariamente basura electrónica. Hemos comprendido de forma práctica la relación directa entre el hardware disponible y el consumo de recursos del software, aprendiendo a identificar cuellos de botella y a buscar soluciones técnicas específicas para darle una segunda vida útil al hardware dentro de un entorno educativo.
