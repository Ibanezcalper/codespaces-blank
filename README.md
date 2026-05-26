# Administración y automatización en AWS con Python

Este repositorio proporciona un entorno de desarrollo interactivo diseñado para aprender, practicar y desarrollar scripts de automatización en Amazon Web Services utilizando el lenguaje de programación Python y la biblioteca oficial de desarrollo boto3.

## Problema que resuelve

Al comenzar con el desarrollo en la nube y la infraestructura como código, los desarrolladores y administradores de sistemas a menudo enfrentan dificultades para configurar entornos locales, comprender el flujo de autenticación de AWS y estructurar scripts prácticos para tareas cotidianas. 

Este proyecto resuelve este problema al ofrecer:
- Un entorno preconfigurado con las herramientas de instalación necesarias para la interfaz de línea de comandos de AWS.
- Un conjunto estructurado de desafíos comunes de administración en la nube divididos en un cuaderno de Jupyter para facilitar el aprendizaje interactivo paso a paso.
- Ejemplos prácticos y estructurados que reducen la curva de aprendizaje de la biblioteca boto3.

## Tecnologías utilizadas

El proyecto está construido sobre las siguientes tecnologías y herramientas:
- **Python**: lenguaje de programación principal utilizado para escribir los scripts de automatización.
- **Boto3**: el SDK oficial de AWS para Python, que permite interactuar con los servicios de AWS como S3, EC2, IAM y CloudWatch.
- **Jupyter Notebook**: herramienta interactiva que permite ejecutar celdas de código individuales y documentar el proceso de desarrollo en tiempo real.
- **AWS CLI v2**: interfaz de línea de comandos de AWS, cuya versión empaquetada se incluye en el repositorio para facilitar la instalación en entornos locales o de contenedores.

## Casos de uso específicos

Este repositorio es ideal para los siguientes escenarios prácticos:
- **Respaldo de información**: creación de copias de seguridad automáticas de carpetas locales subiéndolas a buckets de Amazon S3 organizadas por fechas.
- **Monitoreo de recursos**: inspección y visualización del estado actual, tipo e direcciones IP de instancias virtuales Amazon EC2.
- **Mantenimiento y limpieza**: eliminación automática de objetos obsoletos o antiguos en Amazon S3 para optimizar costos de almacenamiento.
- **Gestión de identidad**: creación masiva de usuarios en AWS Identity and Access Management con asignación de políticas de seguridad y generación de llaves de acceso.
- **Auditoría e inventarios**: generación de reportes detallados en formato JSON con la lista completa de recursos activos en la cuenta de AWS.

## Cuándo usar este repositorio

Debe utilizar este repositorio si se encuentra en alguna de las siguientes situaciones:
- **Fase de aprendizaje**: desea aprender a utilizar el SDK de AWS para Python mediante ejercicios prácticos y guiados.
- **Preparación de plantillas**: necesita una base de código estructurada para escribir scripts de mantenimiento rápido en AWS.
- **Pruebas en entornos aislados**: está trabajando en entornos virtuales limitados como GitHub Codespaces o AWS Cloud9 y requiere instalar la CLI y dependencias de AWS de manera rápida.

## Estructura del repositorio

El repositorio cuenta con los siguientes componentes principales:
- **ejercicio.ipynb**: cuaderno de Jupyter que contiene la descripción y las celdas de código preparadas para resolver los siete ejercicios prácticos de automatización.
- **mex-30sdk.ipynb**: plantilla de cuaderno en blanco que puede utilizarse para pruebas personalizadas o notas adicionales.
- **aws**: carpeta que contiene los ejecutables y scripts necesarios para instalar la interfaz de línea de comandos de AWS en sistemas operativos compatibles.
- **awscliv2.zip**: archivo comprimido con la distribución oficial de la CLI de AWS lista para ser descomprimida e instalada.

## Instalación y configuración

Siga los siguientes pasos para configurar su entorno de desarrollo local o en la nube.

### Requisitos previos

Asegúrese de contar con lo siguiente en su sistema:
- Python 3.8 o superior instalado.
- Una cuenta activa de AWS con credenciales válidas que posean permisos de lectura y escritura para los servicios involucrados.

### Instalación de la interfaz de línea de comandos de AWS

Si no tiene instalada la CLI de AWS, puede utilizar el instalador local incluido en el repositorio:

1. Descomprima el archivo si es necesario o acceda a la carpeta:
   ```bash
   cd aws
   ```
2. Ejecute el script de instalación:
   ```bash
   sudo ./install
   ```
3. Verifique la instalación correcta de la herramienta:
   ```bash
   aws --version
   ```

### Instalación de dependencias de Python

Para ejecutar los cuadernos interactivos, instale la biblioteca boto3 y el entorno de Jupyter:

```bash
pip install boto3 notebook
```

### Configuración de credenciales de AWS

Antes de ejecutar los cuadernos, configure sus credenciales de acceso para que la biblioteca boto3 pueda autenticarse con AWS de forma segura:

```bash
aws configure
```

El comando le solicitará la siguiente información:
- AWS Access Key ID
- AWS Secret Access Key
- Default region name (por ejemplo, us-east-1)
- Default output format (por ejemplo, json)

### Uso de los cuadernos de Jupyter

Una vez configurado todo lo anterior, inicie el servidor de Jupyter en la raíz del repositorio:

```bash
jupyter notebook
```

Haga clic en el archivo `ejercicio.ipynb` en la interfaz de su navegador para comenzar a programar sus soluciones.

## Ejercicios incluidos

El archivo principal de prácticas incluye la resolución paso a paso de los siguientes desarrollos:

1. **Automatizador de subida de archivos a Amazon S3**: desarrollo de funciones para subir, listar y descargar archivos específicos.
2. **Sistema automático de respaldos a Amazon S3**: escaneo de un directorio local y subida de sus archivos a una ruta estructurada con la fecha actual.
3. **Monitor de instancias EC2**: obtención y visualización en formato legible de datos clave como el ID, estado, tipo e IP pública de las instancias de cómputo.
4. **Limpieza automática de buckets**: filtrado de objetos en S3 con una antigüedad superior a los 30 días para su posterior eliminación segura.
5. **Alertas con Amazon CloudWatch**: registro y envío de métricas de rendimiento o personalizadas directamente desde el código en Python.
6. **Generador automático de usuarios IAM**: aprovisionamiento automatizado de usuarios, vinculación de políticas de acceso y creación de llaves de seguridad para nuevos colaboradores.
7. **Inventario de recursos de AWS**: generación de un archivo detallado con el nombre `aws_inventory.json` que consolida las instancias EC2, buckets S3 y funciones Lambda de la cuenta.
