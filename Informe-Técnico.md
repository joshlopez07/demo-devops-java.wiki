# Informe Técnico: Implementación de CI/CD para Prueba Técnica DevOps Devsu.

## Introducción

En este informe quiero documentar el desarrollo y la implementación de un pipeline de CI/CD para una prueba técnica DevOps basado en Java, con integración de herramientas de calidad y automatización, utilizando Jenkins como plataforma central. Se incluye la provisión de infraestructura en AWS, pruebas de seguridad, rendimiento y despliegue automatizado en un clúster de Minikube. 

Todos los archivos generados y modificados durante la prueba se encuentran en el archivo Test-Joseph-López.zip.

## Preparación del Ambiente

Para llevar a cabo esta prueba técnica, se configuró un entorno en AWS compuesto por dos instancias EC2: una para ejecutar Jenkins, que se encarga de la integración continua, y otra para desplegar Minikube, que actúa como nuestro entorno de Kubernetes local.

## Configuración de la EC2 para Jenkins
Instancia: Se usó una instancia EC2 t2.medium en AWS con Amazon Linux 2 que ya se tenía previamente aprovisionada y configurada donde preparo pruebas de conceptos y otros proyectos personales.
Jenkins:
Jenkins se configuró para ejecutar pipelines que incluyen la clonación de repositorios, la ejecución de pruebas, análisis de código, construcción de imágenes Docker y despliegue de servicios en Minikube.
Requisitos previos:
Plugins de Jenkins: Se instalaron y configuraron varios plugins esenciales, como Git, Docker, SonarQube Scanner, OWASP ZAP, y otros para cubrir las necesidades del pipeline.
Acceso SSH: Se configuró el acceso SSH para poder realizar operaciones remotas desde Jenkins, como desplegar aplicaciones en la instancia de Minikube.

Imagen 1. Jenkins funcionando desde una instancia de EC2 en AWS.

## Configuración de la EC2 para Minikube
Instancia: Se aprovisionó una instancia EC2 t2.medium en AWS también con Amazon Linux 2, dedicada exclusivamente a ejecutar Minikube, que es una herramienta que permite correr un clúster de Kubernetes localmente.
Instalación y Configuración de Minikube:
Se instalaron las dependencias necesarias para Minikube, como Docker, Conntrack, Socat, y otros componentes de red.
Se configuró Minikube para ejecutarse con el driver none, que permite que Minikube se ejecute directamente sobre la instancia de EC2 sin necesidad de una máquina virtual adicional.
Acceso y Configuración de Kubernetes (kubectl):
Se instaló kubectl para interactuar con el clúster de Kubernetes administrado por Minikube.
Se configuró kubectl para acceder correctamente al clúster, ajustando los permisos y las rutas necesarias.
Se realizó la transferencia de los archivos de configuración (.kube/config) a la instancia de Jenkins para permitir que los despliegues se gestionen automáticamente desde Jenkins.


Imagen 2. Instancia creada para aprovisionar el minikube.


Imagen 3. Minikube funcionando en la instancia EC2 en AWS

## Despliegue y Acceso a Minikube
Una vez configuradas ambas instancias, Jenkins se utiliza para automatizar el despliegue de aplicaciones en Minikube. Esto incluye la construcción de imágenes Docker a partir del código fuente, su despliegue en el clúster de Kubernetes, y la exposición de los servicios para que sean accesibles externamente.

## Diagrama de la solución


Imagen 4. Diagrama de la solución implementada para la solución de la prueba técnica.

## Despliegue de la aplicación en ambiente local
Creación de Dockerfile y despliegue en Docker Desktop
El Dockerfile utilizado para la construcción de la imagen Docker está configurado en dos etapas: construcción de la aplicación y ejecución del contenedor, este dockerfile puede ser revisado en el repositorio de código compartido. La imagen generada se publica en Docker Hub.


Imagen 5. Creación de imagen en ambiente local para validar el correcto funcionamiento de la aplicación.


Imagen 6. Imagen docker en Docker Desktop.


Imagen 7. Captura de pantalla de la aplicación funcionando correctamente en local.


## Repositorios y Accesos

Repositorio de GitHub (Público):
URL:[ https://github.com/joshlopez07/demo-devops-java.git](https://github.com/joshlopez07/demo-devops-java.git)

Jenkins:
URL: http://54.89.96.48:8080/job/Devsu/job/demo-devops-java/

Credenciales: 
user: devsu_user
pass: Devsu1234

Docker Hub:
URL: https://hub.docker.com/repository/docker/joshlopez07/demo-devops-java

Servicio Desplegado en Minikube:
URL: http://54.89.184.74:30007/api/swagger-ui/index.html

SonarCloud:
URL: https://sonarcloud.io/summary/overall?id=joshlopez07_demo-devops-java-devsu

## Desarrollo del Pipeline de Jenkins
### Configuración de Jenkins y Plugins
Jenkins se configuró como la herramienta central del pipeline de CI/CD, integrando los siguientes plugins clave:
Docker: Para la construcción de imágenes contenerizadas.
Git: Para utilizar comandos git y clonar el repositorio de código.
Maven: Para usar comandos mvn para construir artefactos java y sus pruebas unitarias.
OWASP Dependency-Check: Para análisis de seguridad en las dependencias del proyecto.
Trivy: Para escanear la imagen Docker en busca de vulnerabilidades.
SonarCloud: Para ejecutar pruebas de revisión de código y obtener cobertura de pruebas.
JMeter: Para ejecutar pruebas de carga y publicar informes generados.

Imagen 8. Stages ejecutados en Jenkins.

### Clonación del Código
La etapa inicial del pipeline clona el código fuente del repositorio de GitHub. Para esta prueba, se usó el repositorio demo-devops-java, que también está disponible en Bitbucket.


Imagen 9. Clonación del repositorio de código de Bitbucket a local.


Imagen 10. Repositorio de código en GitHub.


Imagen 11. Repositorio clonado visto desde Jenkins.

### Pruebas Unitarias y Análisis de Calidad de Código
Ejecución de Pruebas Unitarias
Las pruebas unitarias del proyecto se ejecutaron utilizando Maven con el comando “mvn clean test” como se indica en el archivo README.md. Este comando asegura que todas las pruebas definidas en el proyecto se ejecuten, verificando que la funcionalidad del código esté conforme a lo esperado antes de proceder con otras etapas del pipeline.


Imagen 12. Resultados de las pruebas unitarias vistas en Jenkins.

### Análisis de Calidad de Código y Cobertura con SonarCloud
SonarCloud se integró en el pipeline para realizar un análisis de calidad de código y medir la cobertura de las pruebas unitarias. SonarCloud ayuda a identificar posibles vulnerabilidades, problemas de estilo de código y otras métricas importantes que aseguran que el código del proyecto mantenga altos estándares de calidad.

Modificaciones en pom.xml:
Se añadió la configuración necesaria para integrar SonarCloud en el pipeline de Jenkins, permitiendo la recopilación de métricas de calidad y cobertura de código.


Imagen 13. Configuración de SonarCloud en el archivo pom.xml.


Imagen 14. Configuración de plugin jacoco en archivo pom.xml 
para validar cobertura de código probado.



Imagen 15 y 16. Pantallazos de SonarCloud evidenciando la revisión de Código y el Coverage.


### Análisis de Seguridad con OWASP Dependency-Check y Trivy Scan Docker Image
OWASP Dependency-Check
Se configuró el análisis de seguridad de dependencias mediante OWASP Dependency-Check. Además, se realizaron modificaciones en el archivo pom.xml para habilitar este análisis.

Modificaciones en pom.xml:
Se añadieron configuraciones para OWASP Dependency-Check.
Se actualizaron librerías y dependencias en las imágenes usadas para contenerizar la aplicación con el fin de remediar vulnerabilidades detectadas.


Imagen 17. Configuración de dependencia de OWASP en archivo pom.xml.


Imagen 18. Configuración de plugin de OWASP en archivo pom.xml.

Imagen 19. Resultados de las vulnerabilidades encontradas por OWASP.


Imagen 20. Trend de los resultados de las vulnerabilidades encontradas por OWASP.


### Trivy Scan Docker Image
Trivy se utilizó para escanear la imagen Docker generada. Este análisis detecta vulnerabilidades en la imagen y asegura que el contenedor desplegado cumpla con los estándares de seguridad.

Se actualizaron librerías y dependencias de las imágenes usadas para construir la imagen contenerizada para remediar vulnerabilidades.


Imagen 21. Resultados de las vulnerabilidades encontradas por Trivi.

Imagen 22. Configuración de apt-get update para remediar vulnerabilidades de Trivi.

### Pruebas de Carga con JMeter
Configuración de JMeter
JMeter se configuró para realizar pruebas de carga sobre los servicios REST expuestos por la aplicación. Se ajustó el archivo .jmx para asegurarse de que las peticiones GET se realizarán correctamente, incluyendo la configuración del header Content-Type.

Imagen 23. Parte del archivo demo-devops-java.jmx para ejecución de pruebas de carga con JMeter.


Imagen 24. Resultados de las pruebas de carga con JMeter.

Ejecución y Publicación de Resultados
Las pruebas se ejecutaron en modo no gráfico, generando reportes en HTML. Sin embargo, el Dashboard de JMeter en Jenkins no mostró gráficos, lo que requiere ajustes adicionales.


### Despliegue de la Aplicación
El despliegue se realizó en el clúster de Minikube configurado en la instancia EC2, este aprovisionamiento de infraestructura se hizo exclusivamente para esta prueba.
Utilizando kubectl en el pipeline para aplicar los manifiestos de Kubernetes, donde se usó (deployment, service y HorizontalPodAutoscaler) y se levantan las 2 réplicas como se solicita en la prueba.

En este caso, lo único que no logré configurar en el ambiente del mini kube fue lograr que funcionaran correctamente el liveness y readiness. En ambiente local con Docker Desktop si funcionó pero en mini kube el pod se reiniciaba, creo que puede ser por tema de recursos del mini kube (Monte una EC2 lo más pequeña posible para no incurrir en grandes gastos)


Imagen 25. Evidencias los pods levantados en el minikube.


Imagen 26. Evidencia de Liveness y Readiness en local.


Imagen 27. Evidencia de la aplicación funcionando desde el minikube.
## Conclusión
El proyecto consistió en la implementación de un pipeline de CI/CD utilizando herramientas y servicios que permiten automatizar y gestionar de manera eficiente todo el ciclo de vida de desarrollo de software. A lo largo del proceso, se desplegaron y configuraron múltiples herramientas en un entorno distribuido, aprovechando la flexibilidad y escalabilidad que ofrece AWS. Se cumplen los requerimientos de la prueba técnica y se aporta conocimiento adicional para la robustez final del servicio, quiero mencionar ítems importantes realizados durante la prueba.

### Configuración del Entorno:
Se utilizaron dos instancias EC2 en AWS: una para Jenkins y otra para Minikube. La instancia de Jenkins se configuró para gestionar los pipelines de CI/CD, ejecutando tareas que van desde la compilación del código hasta la ejecución de pruebas y despliegue de aplicaciones. La instancia de Minikube, por otro lado, permitió simular un entorno de Kubernetes, donde se desplegaron y probaron los servicios desarrollados. Las dos instancias fueron creadas y configuradas desde cero (Reitero que la instancia de Jenkins ya la tenía con anterioridad para uso personal).
### Pipeline de Jenkins:
Se diseñó un pipeline automatizado que abarca todas las etapas clave del desarrollo: clonación del código desde el repositorio Git, ejecución de pruebas unitarias con Maven, revisión de código estático con SonarCloud, análisis de seguridad con OWASP ZAP y Trivy, pruebas de carga con JMeter, construcción de imágenes Docker, y despliegue en Kubernetes mediante Minikube. Este enfoque garantiza que cualquier cambio en el código sea automáticamente validado, probado y desplegado de forma segura y eficiente. Siempre manteniendo como base los pilares de agilidad, calidad, seguridad y monitoreo continuo.

## Recomendaciones y Pasos Futuros
Para mejorar y continuar con el desarrollo de este pipeline, quedaron los siguientes ajustes:

### Optimizar el Dashboard de JMeter: 
Solucionar los problemas actuales de visualización para obtener reportes detallados y gráficos de rendimiento.
### Ampliar el Scope de Pruebas de Seguridad: 
Integrar más herramientas de análisis estático y dinámico de seguridad para cubrir más vectores de ataque.
### Explorar Chaos Engineering: 
Implementar prácticas de Chaos Engineering para probar la resiliencia de los servicios bajo condiciones adversas.
### Documentación y Monitorización Continua: 
Asegurar que todos los procesos están bien documentados y que se implementen soluciones de monitorización continua para detectar y resolver problemas en tiempo real.

Con este proyecto demuestro mis capacidades de integrar múltiples herramientas y tecnologías para crear un pipeline de CI/CD robusto y efectivo, proporcionando una base sólida para el despliegue y la gestión continua de aplicaciones en un entorno de producción.