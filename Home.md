# Documento del Proyecto - Formula-Hub1

---

## Portada

**Nombre del Proyecto:** Formula-Hub1

**Curso Académico:** 2025/2026

**Grupo:** 3 (Tarde)

**Tutor:** Jose Angel Galindo

**Repositorio:** [https://github.com/Formula-hub1/formula-hub1](https://github.com/Formula-hub1/formula-hub1)

**Despliegue:** [https://formula-hub-latest-5981.onrender.com](https://formula-hub-latest-5981.onrender.com)

### Componentes del equipo

| Nº | Apellidos, Nombre |
|----|-------------------|
| 1 | García Sanz, Alberto |
| 2 | Cantalejo Gómez, Olga |
| 3 | de la Calle González, Marta |
| 4 | Baladrón Caballero, Álvaro |
| 5 | Parody Quirós, Alejandro |
| 6 | Gallero Rodríguez, Carlos |

---

## Indicadores del Proyecto

| Miembro | Horas | Commits | LoC App | LoC Test | LoC HTML | Tests | Issues | Work Item | Dificultad |
|---------|-------|---------|---------|----------|----------|-------|--------|-----------|------------|
| García Sanz, Alberto | 65 | 35 | 1,215 | 635 | 73 | 23 | 8 | Automatic dataset recommendations + CI/CD | H |
| Parody Quirós, Alejandro | 54 | 45 | 862 | 795 | 124 | 38 | 7 | Upload from GitHub/Zip + Fakenodo | H |
| Cantalejo Gómez, Olga | 63 | 20 | 1,347 | 545 | 417 | 29 | 9 | Advanced dataset search + newdataset + Despliegue | M |
| Gallero Rodríguez, Carlos | 53 | 15 | 119 | 396 | 98 | 12 | 8 | Comments on datasets + newdataset | L |
| Baladrón Caballero, Álvaro | 55 | 20 | 2,105 | 1,479 | 949 | 55 | 6 | Create communities + Community notifications | M |
| de la Calle González, Marta | 50 | 17 | 365 | 0 | 294 | 10 | 6 | Recover my password | L |

**Enlaces a evidencias:**
- [Commits del proyecto](https://github.com/Formula-hub1/formula-hub1/commits/trunk)
- [Issues del proyecto](https://github.com/Formula-hub1/formula-hub1/issues)
- [Insights de contribuidores](https://github.com/Formula-hub1/formula-hub1/graphs/contributors)

---

## Integración con otros equipos

No se ha realizado integración con otros equipos en este proyecto.

---

## Resumen Ejecutivo

Formula-Hub1 es una plataforma web especializada en la gestión y distribución de datasets de motorsport, desarrollada como evolución del proyecto base UVLHub. El sistema permite a investigadores y analistas de datos compartir, descubrir y gestionar conjuntos de datos estructurados en formato CSV relacionados con resultados de carreras, telemetría y estadísticas de competiciones de motor.

El proyecto ha sido desarrollado por un equipo de 6 personas durante el curso 2025/2026, acumulando un total de 340 horas de trabajo y 152 commits. Se han implementado 167 tests automatizados y gestionado 44 issues a través del sistema de seguimiento de GitHub.

El equipo ha completado exitosamente 8 Work Items que extienden significativamente la funcionalidad base. Entre las funcionalidades obligatorias se incluyen WI-newdataset, que transforma el hub genérico UVLHub en Formula-Hub, una plataforma especializada en datos de automovilismo con validación específica de estructura CSV para resultados de carreras, y WI-fakenodo, implementación de un servicio ficticio que simula la API de Zenodo permitiendo el desarrollo y testing sin dependencias externas.

Entre las funcionalidades de alta dificultad destacan el sistema de recomendación automática de datasets basado en el historial y preferencias del usuario, y la capacidad de importar datasets directamente desde repositorios de GitHub o archivos comprimidos ZIP.

Las funcionalidades de dificultad media incluyen la búsqueda avanzada de datasets con múltiples filtros y criterios de ordenación, y el sistema de notificaciones por email para gestión de comunidades, incluyendo avisos de nuevas propuestas, aprobaciones y rechazos.

Finalmente, las funcionalidades de baja dificultad comprenden el módulo completo de gestión de comunidades temáticas con roles, el sistema de comentarios en datasets con soporte para respuestas anidadas, y la funcionalidad de recuperación de contraseña mediante email.

El proyecto utiliza un stack tecnológico moderno basado en Python/Flask para el backend, con MariaDB como base de datos relacional. El frontend emplea Bootstrap 5 con templates Jinja2. La infraestructura incluye Docker para contenedorización, GitHub Actions para integración continua, y Render para el despliegue en producción.

La plataforma se encuentra desplegada y operativa en https://formula-hub-latest-5981.onrender.com, ofreciendo todas las funcionalidades implementadas de forma accesible para usuarios finales.

---

## Descripción del Sistema

### Visión funcional

Formula-Hub es una plataforma web que permite la gestión colaborativa de datasets de motorsport. Los usuarios pueden registrarse, subir datasets en formato CSV, organizarlos en comunidades temáticas y compartirlos con otros investigadores y analistas.

El módulo de autenticación y usuarios proporciona registro de usuarios con verificación de email, login/logout con sesiones seguras, recuperación de contraseña mediante token por email y perfiles de usuario personalizables.

El módulo de gestión de datasets permite la subida de datasets en formato CSV con validación de estructura, importación desde GitHub o archivos ZIP, metadatos completos incluyendo título, descripción, autores y licencia, generación automática de DOI mediante integración con Zenodo/Fakenodo, sistema de comentarios con respuestas anidadas y recomendaciones automáticas basadas en preferencias.

El módulo de comunidades ofrece creación de comunidades temáticas con nombre, descripción y logo, sistema de roles con Owner, Curator y Member, propuesta de datasets a comunidades, flujo de revisión con aprobación/rechazo y feedback, y notificaciones por email en cada etapa del proceso.

El módulo de búsqueda y descubrimiento incluye búsqueda básica por texto, búsqueda avanzada con filtros múltiples, exploración por comunidades y recomendaciones personalizadas.

### Visión arquitectónica

El sistema sigue una arquitectura MVC (Model-View-Controller) implementada mediante el framework Flask con el patrón de Blueprints para modularización. La estructura del proyecto organiza el código en módulos independientes para auth, dataset, community, profile, zenodo y fakenodo, cada uno con sus propios modelos, rutas, servicios y templates.

Los componentes técnicos incluyen Flask 2.x con extensiones como Flask-Login, Flask-Mail, Flask-SQLAlchemy y Flask-Migrate para el backend. La base de datos utiliza MariaDB/MySQL con SQLAlchemy como ORM. El frontend emplea Bootstrap 5, Feather Icons y JavaScript vanilla. El sistema de email usa SMTP con Gmail para notificaciones. El almacenamiento utiliza el sistema de archivos local para datasets y el despliegue se realiza mediante Docker y Render.com.

### Cambios desarrollados

El Work Item newdataset especializa la plataforma en datos de motorsport, modificando principalmente el módulo dataset. El Work Item fakenodo implementa un servicio mock de Zenodo en su propio módulo. El sistema de recomendaciones automáticas se implementa en los servicios del módulo dataset. La importación desde GitHub/Zip y la búsqueda avanzada se implementan en las rutas del módulo dataset. El módulo de comunidades completo se desarrolla en su propio módulo con modelos, rutas, servicios y templates. Las notificaciones de comunidad se implementan en los servicios y templates de emails. El sistema de comentarios se añade a los modelos y rutas del módulo dataset. La recuperación de contraseña se implementa en el módulo auth.

---

## Visión Global del Proceso de Desarrollo

El equipo ha seguido una metodología ágil adaptada, con iteraciones cortas y entregas incrementales alineadas con los milestones del curso M1, M2 y M3. Se han realizado reuniones semanales de seguimiento y coordinación a través de Discord.

Las herramientas utilizadas incluyen Git y GitHub para control de versiones y gestión del código fuente, GitHub Issues para seguimiento de tareas y bugs, GitHub Actions para integración y despliegue continuo, Discord para reuniones y coordinación, GitHub Wiki y Markdown para documentación técnica, Render.com para hosting de producción, y Docker para entorno de desarrollo consistente.

El proyecto utiliza un flujo basado en trunk-based development. La rama trunk es la principal de desarrollo e integración. Las ramas feature/* se usan para nuevas funcionalidades. Las ramas fix/* se usan para corrección de bugs. Las ramas document/* se usan para documentación.

A continuación se describe el proceso completo para implementar un nuevo cambio, usando como ejemplo la traducción al inglés del módulo de comunidades. Primero se crea una issue en GitHub con título descriptivo y etiquetas apropiadas. Luego se crea una rama de trabajo desde trunk actualizado. Se desarrolla el cambio modificando los archivos necesarios y ejecutando tests localmente. Se verifica la calidad del código con black y flake8. Se hace commit siguiendo la convención de conventional commits. Se hace push a la rama y se mergea a trunk. El CI/CD automático ejecuta tests y despliega a Render si pasan. Finalmente se verifica en producción que los cambios están aplicados.

El pipeline de CI incluye ejecución de tests unitarios con pytest, verificación de formato con black, análisis estático con flake8, build de la aplicación y despliegue automático a Render en pushes a trunk.

---

## Entorno de Desarrollo

Los requisitos del sistema incluyen Python 3.8 o superior, MariaDB/MySQL 10.x o superior, Git 2.x, y opcionalmente Docker y Docker Compose.

Para la instalación local se debe clonar el repositorio, crear un entorno virtual con python3 -m venv venv, activarlo con source venv/bin/activate, instalar dependencias con pip install -r requirements.txt, configurar variables de entorno copiando .env.example a .env, inicializar la base de datos con flask db upgrade y ejecutar el servidor de desarrollo con flask run. La aplicación estará disponible en http://localhost:5000.

Para la instalación con Docker se debe clonar el repositorio, configurar variables de entorno copiando .env.docker.example a .env.docker, y levantar contenedores con docker compose -f docker/docker-compose.dev.yml up.

Las versiones utilizadas son Python 3.11, Flask 2.3.x, SQLAlchemy 2.0.x, MariaDB 10.11, Bootstrap 5.3 y Docker 24.x.

Las variables de entorno necesarias incluyen configuración de base de datos (MARIADB_HOST, MARIADB_PORT, MARIADB_USER, MARIADB_PASSWORD, MARIADB_DATABASE), configuración de email (MAIL_SERVER, MAIL_PORT, MAIL_USE_SSL, MAIL_USERNAME, MAIL_PASSWORD) y configuración de aplicación (SECRET_KEY, FLASK_ENV).

Todos los miembros han utilizado el mismo stack tecnológico, con variaciones en el sistema operativo: 4 miembros en macOS, 1 miembro en Windows con WSL2 y 1 miembro en Linux Ubuntu 22.04.

---

## Ejercicio de Propuesta de Cambio

El escenario propuesto es añadir la posibilidad de subir imágenes asociadas a un dataset, permitiendo a los usuarios incluir capturas de pantalla, gráficos o visualizaciones junto con sus datos.

### Paso 1: Crear issue en GitHub

Se accede a la sección de Issues del repositorio en GitHub y se crea una nueva issue. Se establece como título "[FEAT] Upload images with dataset" y en la descripción se detalla que se desea permitir a los usuarios subir imágenes como capturas de pantalla, gráficos o visualizaciones al crear o editar un dataset. Se asignan las etiquetas "feature" y "enhancement", y se asigna la tarea al desarrollador responsable de implementarla.

### Paso 2: Crear rama de trabajo

El desarrollador se asegura de estar en la rama trunk y de tener la última versión del código haciendo pull del repositorio remoto. A continuación, crea una nueva rama llamada "feature/dataset-images" donde desarrollará la funcionalidad de forma aislada sin afectar al código principal.

### Paso 3: Implementar el cambio

La implementación se divide en varios pasos. Primero se crea un nuevo modelo llamado DatasetImage en el archivo models.py del módulo dataset. Este modelo contiene campos para el identificador, el nombre del archivo, la relación con el dataset al que pertenece y la fecha de subida.

A continuación se modifica el formulario de creación de datasets en forms.py para añadir un campo de tipo FileField que permita seleccionar múltiples imágenes. Se configura un validador para aceptar únicamente archivos con extensiones de imagen válidas como jpg, jpeg, png y gif.

Se modifica la ruta de creación de datasets en routes.py para procesar las imágenes subidas. Cuando se envía el formulario, se crea una carpeta específica para el dataset en el directorio de uploads estáticos y se guardan las imágenes con nombres seguros. Por cada imagen se crea un registro en la base de datos asociándola al dataset.

En el template de visualización del dataset se añade una sección de galería que muestra todas las imágenes asociadas en un grid responsive. Solo se muestra esta sección si el dataset tiene imágenes.

Finalmente se genera una migración de base de datos para crear la nueva tabla DatasetImage y se aplica a la base de datos de desarrollo.

### Paso 4: Crear tests

Se crea un archivo de tests para verificar la funcionalidad de subida de imágenes. El test simula la creación de un dataset con una imagen adjunta y verifica que la imagen se guarda correctamente y queda asociada al dataset.

### Paso 5: Verificar calidad del código

Se ejecuta el formateador black sobre los archivos modificados del módulo dataset para asegurar un estilo de código consistente. Luego se ejecuta flake8 para detectar posibles errores de sintaxis o problemas de estilo. Finalmente se ejecutan los tests del módulo para verificar que la nueva funcionalidad funciona correctamente y que no se han introducido regresiones.

### Paso 6: Commit y push

Una vez verificada la calidad del código, se añaden todos los archivos modificados al staging area de git: el modelo, el formulario, las rutas, el template, los tests y los archivos de migración. Se realiza un commit siguiendo la convención de Conventional Commits con el mensaje "feat(dataset): add image upload support for datasets". Se hace push de la rama al repositorio remoto.

### Paso 7: Integrar a trunk

El desarrollador cambia a la rama trunk y hace pull para asegurarse de tener la última versión. A continuación realiza un merge de la rama feature/dataset-images. Si no hay conflictos, se hace push de trunk al repositorio remoto, lo que dispara automáticamente el pipeline de CI/CD.

### Paso 8: Verificar CI/CD

Se accede a la sección de Actions en GitHub para monitorizar la ejecución del workflow. Se verifica que todos los tests pasan correctamente, que el análisis de código no reporta errores y que el build se completa sin problemas. Una vez superadas todas las verificaciones, Render despliega automáticamente la nueva versión a producción.

### Paso 9: Verificar en producción

Se accede a la URL de producción https://formula-hub-latest-5981.onrender.com y se navega a la página de creación de un nuevo dataset. Se verifica que aparece el nuevo campo para subir imágenes y se prueba subiendo una imagen de ejemplo. Se comprueba que la imagen se muestra correctamente en la vista del dataset una vez creado.

### Paso 10: Cerrar issue

Finalmente, se accede a la issue creada en el paso 1 y se cierra con un comentario que referencia el commit o commits que implementan la funcionalidad, quedando así documentado el trabajo realizado.

---

## Conclusiones y Trabajo Futuro

El desarrollo de Formula-Hub1 ha permitido al equipo poner en práctica los conceptos de Evolución y Gestión de la Configuración del Software de manera integral.

El uso de Git con un flujo trunk-based ha demostrado ser efectivo para equipos pequeños, permitiendo integración frecuente y reduciendo conflictos. La automatización de tests y despliegues mediante GitHub Actions ha mejorado significativamente la calidad del código y reducido el tiempo de entrega. La coordinación mediante issues, commits convencionales y reuniones periódicas ha sido fundamental para el éxito del proyecto. La implementación de 167 tests automatizados proporciona confianza en la estabilidad del sistema ante cambios. Mantener documentación actualizada facilita la incorporación de nuevos miembros y el mantenimiento a largo plazo.

Para futuras iteraciones del proyecto se proponen mejoras funcionales como sistema de valoración y rating de datasets, API REST pública, soporte para más formatos de datos, visualización de datos integrada y sistema de badges. También se proponen mejoras técnicas como migración a microservicios, implementación de caché con Redis, búsqueda con Elasticsearch, internacionalización completa y mejora de cobertura de tests al 90%. Finalmente se proponen mejoras de infraestructura como Kubernetes para escalabilidad, monitorización con Prometheus y Grafana, backups automatizados y CDN para archivos estáticos.

---


