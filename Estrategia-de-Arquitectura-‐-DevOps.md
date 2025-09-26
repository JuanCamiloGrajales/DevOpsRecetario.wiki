## 1. Información del equipo de desarrollo.

| Proyecto  | Recetario |
|-----------|---------------|
| Grupo     | DevOps       |

### Integrantes

| Nombre       | Rol                    |
|--------------|------------------------|
| Juan Camilo Grajales Lasso | Lider de Squad           
| Isabela Giraldo Vargas | DevOps          |

## 2. Contexto del problema

La empresa 4201Software busca desarrollar “Recetario”, una aplicación para la gestión integral de recetas y platos en restaurantes. Actualmente, no existe una base funcional previa, por lo que el equipo debe construir la solución desde cero (from scratch).

El problema central identificado es que los restaurantes de la cadena no cuentan con una plataforma unificada que permita:

-	Gestionar recetas, ingredientes y preparaciones de forma centralizada.
-	Calcular costos, calorías y planificar menús adaptados al número de comensales.
-	Administrar múltiples restaurantes con distintos chefs, permitiendo compartir recetas entre ellos.
-	Optimizar la gestión de compras semanales, obteniendo automáticamente la lista de ingredientes y cantidades necesarias.
-	Analizar proveedores y costos de insumos, considerando calidad, disponibilidad y ubicación.

La solución esperada es un Producto Mínimo Viable (MVP) que integre estas funcionalidades, de manera que la aplicación sea usable y funcional para una cadena de restaurantes. El objetivo final es contar con una versión que pueda ser presentada a inversionistas en una ronda de financiación, mostrando tanto la viabilidad técnica como el valor de negocio.

El stack tecnológico definido contempla:

-	Backend: Java + Spring Boot
-	Frontend: Angular
-	Base de datos: PostgreSQL
-	Infraestructura: AWS (cloud management)
-	Control de versiones: GitHub (con GitHub Actions y Jenkins para CI/CD)
-	Gestión de proyecto: Jira
-	Documentación: Wiki de GitHub

## 3 Requerimientos

Los requerimientos funcionales del sistema de traducen en las siguientes historias de usuario:
 
- HU – 01: “Como administrador general, quiero registrar un nuevo restaurante para ampliar la cadena.” 
- HU – 02: “Como administrador general, quiero asignar administradores y chefs a cada restaurante para que gestionen las operaciones.” 
- HU – 03: “Como administrador general, quiero compartir recetas entre restaurantes para mantener la calidad y uniformidad en la cadena.” 
- HU – 04: “Como administrador de restaurante, quiero crear recetas para mantener actualizado el recetario.” 
- HU – 05: “Como administrador de restaurante, quiero editar recetas para mantener actualizado el recetario.” 
- HU – 06: “Como administrador de restaurante, quiero elimina recetas para mantener actualizado el recetario.” 
- HU – 07: “Como administrador de restaurante, quiero registrar ingredientes para tener control de inventario y costos.” 
- HU – 08: “Como administrador de restaurante, quiero calcular el costo y calorías de cada receta para optimizar precios y valor nutricional.” 
- HU – 09: “Como administrador de restaurante, quiero escalar recetas para ajustar cantidades de ingredientes según el número de comensales.” 
- HU – 10: “Como administrador de restaurante, quiero planificar el menú semanal para organizar la producción.” 
- HU – 11: “Como administrador de restaurante, quiero calcular automáticamente las cantidades necesarias de ingredientes para el menú semanal.” 
- HU – 12: “Como administrador de restaurante, quiero generar una lista de compras basada en el menú semanal para agilizar pedidos a proveedores.” 
- HU – 13: “Como administrador de restaurante, quiero registrar proveedores con sus datos para tener un directorio de contactos.” 
- HU – 14: “Como administrador de restaurante, quiero clasificar proveedores por calidad, costo y disponibilidad para seleccionar los más adecuados.” 
- HU – 15: “Como administrador de restaurante, quiero recibir recomendaciones de compras según ubicación y preferencias para reducir costos y tiempos de entrega.” 
- HU – 16: “Como chef, quiero crear recetas para mantener actualizado el recetario.” 
- HU – 17: “Como chef, quiero editar recetas para mantener actualizado el recetario.” 
- HU – 18: “Como chef, quiero eliminar recetas para mantener actualizado el recetario.” 
- HU – 20: “Como chef, quiero registrar ingredientes para que las recetas estén completas y actualizadas.” 
- HU – 21: “Como chef, quiero escalar recetas para ajustar cantidades según el número de personas.” 
- HU – 22: “Como proveedor, quiero actualizar mi catálogo de productos para que los restaurantes tengan información actualizada.” 
- HU – 23: “Como proveedor, quiero notificar la disponibilidad de ingredientes para evitar retrasos en los pedidos.”

## 5. Control de cambios:

| ID       | C1                                                                 |
|----------|---------------------------------------------------------------------|
| Tipo     | Infraestructura                                                         |
| Cambio   | Desplegar backend en AWS EC2 (t2.micro Free Tier) en lugar de Elastic Beanstalk.                 |
| Impacto  | Mayor control manual en configuración y despliegue, pero reducción de costos al mantenerse dentro del Free Tier.        |
| Decisión | Usar EC2 t2.micro con Spring Boot instalado directamente.    |

| ID       | C2                                                                 |
|----------|---------------------------------------------------------------------|
| Tipo     | Base de datos                                                         |
| Cambio   | Implementar RDS PostgreSQL en una sola AZ (Free Tier).                 |
| Impacto  | Riesgo de indisponibilidad si la zona falla, pero se asegura base de datos gestionada sin costos.       |
| Decisión | Mantener PostgreSQL en RDS Free Tier (db.t2.micro) como primera versión.   |

| ID       | C3                                                                 |
|----------|---------------------------------------------------------------------|
| Tipo     | DevOps / CI-CD                                                         |
| Cambio   | Eliminar Jenkins y usar solo GitHub Actions para automatizar pruebas y despliegues.                 |
| Impacto  | Menor flexibilidad frente a pipelines complejos, pero reducción de uso de instancias EC2 adicionales y cero costo.       |
| Decisión | Adoptar GitHub Actions como única herramienta de CI/CD en la versión inicial. |

| ID       | C4                                                                 |
|----------|---------------------------------------------------------------------|
| Tipo     | Almacenamiento                                                         |
| Cambio   | Utilizar AWS S3 Free Tier para imágenes de recetas.                 |
| Impacto  | Se agrega dependencia externa para manejo de imágenes, pero se obtiene almacenamiento escalable y gratuito.      |
| Decisión | Configurar bucket en S3 Free Tier (5 GB gratis) para la primera versión. |