# Mi Tienda AWS - Despliegue en Amazon S3

Aplicación web estática tipo tienda online desarrollada como práctica final del taller **"Microservicios serverless en AWS: tu código por las nubes"** (UPM - Next Digital).

## 📋 Descripción del proyecto

El proyecto consiste en una interfaz frontend sencilla que permite gestionar pedidos de forma interactiva:
* **Creación de pedidos:** Formulario para introducir el nombre del cliente y seleccionar un producto del catálogo.
* **Seguimiento de estado:** Listado dinámico donde cada pedido avanza de forma secuencial por los estados *En preparación* $\rightarrow$ *Enviado* $\rightarrow$ *Entregado* al hacer clic sobre su etiqueta.

## 📂 Estructura del repositorio

* `tienda-aws.html`: Página principal de la tienda online con la estructura HTML, estilos CSS y lógica en JavaScript.
* `error-aws.html`: Página personalizada de error 404 configurada para el alojamiento estático en S3.

## ☁️ Despliegue en AWS S3

La aplicación se ha desplegado utilizando **Amazon Simple Storage Service (S3)** con la siguiente configuración:
1. Creación del bucket en la región `us-east-1`.
2. Carga de los archivos `tienda-aws.html` y `error-aws.html`.
3. Desbloqueo del acceso público del bucket y aplicación de una política de lectura (`s3:GetObject`) sobre los objetos.
4. Activación de **Alojamiento de sitios web estáticos** (*Static website hosting*) estableciendo `tienda-aws.html` como documento de índice y `error-aws.html` como documento de error.

---
**Autora:** Sofía Merino  
**Curso / Taller:** AWS Cloud - UPM & Next Digital
