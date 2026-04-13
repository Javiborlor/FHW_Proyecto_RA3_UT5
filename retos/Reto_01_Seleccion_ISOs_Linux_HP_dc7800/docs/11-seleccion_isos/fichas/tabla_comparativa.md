# Tabla comparativa de ISOs


| **ISO**         | **Versión** | **Arquitectura** | **RAM mínima** | **Disco mínimo** | **Tamaño ISO** | **Ventajas**                                                        | **Inconvenientes**                                                         | **Decisión** |
| ----------------- | -------------- | ------------------ | ----------------- | ------------------- | ----------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------- | --------------- |
| **antiX Linux** | 23.1         | x64              | 256 MB          | 5 GB              | 1.0 GB          | Rendimiento extremo sin`systemd`; maximiza la memoria RAM libre.    | Entorno gráfico básico; mayor curva de aprendizaje inicial.              | Principal     |
| **Q4OS (TDE)**  | 5.4          | x64              | 128 MB          | 3 GB              | 1.1 GB          | Interfaz idéntica a Windows clásico; muy fácil para los alumnos. | Las aplicaciones modernas (navegadores) saturarán el equipo rápidamente. | Alternativa   |
| **Puppy Linux** | 10.0.8       | x64              | 512 MB          | < 1 GB            | ~600 MB         | Se carga 100% en la RAM; funciona aunque el disco duro esté roto.  | Gestión de archivos inusual; usa modo administrador (root) por defecto.   | Respaldo      |



## Resumen de la comparación

Tras analizar las tres opciones para el HP Compaq dc7800, antiX Linux se posiciona como la opción más fuerte y principal porque es la que ofrece mayor rendimiento técnico bruto al prescindir de procesos en segundo plano pesados, dejando la mayor cantidad de RAM libre posible para el usuario.

Por otro lado, Q4OS representa la opción más equilibrada para un aula taller; aunque técnicamente consuma recursos parecidos, su entorno de escritorio Trinity reduce drásticamente la fricción y el rechazo de los alumnos al ser casi idéntico visualmente a Windows. Finalmente, Puppy Linux queda como la red de seguridad perfecta: su capacidad para ejecutarse de forma "frugal" directamente desde la memoria RAM nos garantiza que el equipo seguirá siendo útil en clase incluso si su viejo disco duro mecánico falla de forma irreversible.
