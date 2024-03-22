Welcome to the tusfotos wiki!

```{mermaid}
flowchart LR

  A[Home] --> B{Input Generador de Graficos}
  A --> C{Page Infografias}
  A --> D{Page Posts- Reportajes}
  A --> E{Page About}
  B --> F[(Database)]
  E --> G[contacto]


```

[![](https://mermaid.ink/img/pako:eNptkcFuwyAMhl8FcV2fIOdeu1XqTlt6cILbIYEdgdFWRXn3QpqxKCsHA5_Nb2OPumeDutG9gxj3Fq4BfEsqr5mod-gcjg-i1IslUZT8K3jcsiOGyHSAn4djWqu8BYPhT2UPgqqYSk4SLF2LzBy65d9gZUXnopQUW9kBKX2elc9bfF5apYZTed9Z5yrrmB0CqQGsefKBoj7-q3bdhYXJbcBtop4hyiYwl9ozCdLimPROeww-p8_TmFO1Wr4wZ9BNPhq8QHLS6pZKKCTh04163VzARdzpNJjcz2WAlQ5AH8y_9-kO0vGbMw?type=png)](https://mermaid.live/edit#pako:eNptkcFuwyAMhl8FcV2fIOdeu1XqTlt6cILbIYEdgdFWRXn3QpqxKCsHA5_Nb2OPumeDutG9gxj3Fq4BfEsqr5mod-gcjg-i1IslUZT8K3jcsiOGyHSAn4djWqu8BYPhT2UPgqqYSk4SLF2LzBy65d9gZUXnopQUW9kBKX2elc9bfF5apYZTed9Z5yrrmB0CqQGsefKBoj7-q3bdhYXJbcBtop4hyiYwl9ozCdLimPROeww-p8_TmFO1Wr4wZ9BNPhq8QHLS6pZKKCTh04163VzARdzpNJjcz2WAlQ5AH8y_9-kO0vGbMw)


![Mapa Git](/Imagenes/mapagit.jpeg){.lightbox}


/home/cath/Desktop/saudlari.github.io/Imagenes/about.png
![about](https://github.com/Cath2Bcn/tusfotos/assets/154472312/e1670c91-9ad5-45f1-a1a0-b70ea160fe5b)



# Estructura de proyecto Spring
![Start.spring.io](/Imagenes/startspringio.jpeg){.lightbox}

Pasos:

1. Architeture
2. Modelo Vista Controlador
3. Controller
4. Configuraciones:
  * (1)Project Structure 
  * (2)Dependencias
  * (3)Application properties
  * (4)JDK 
  * (5)pom.xml
5. DataBase

*TH: thymeleaf <https://www.thymeleaf.org/>

![Estructura de proyecto Spring](/Imagenes/EstructuradelProyectoSpring.png){.lightbox}

Cuando faltan dependencias por instalar, hay que buscar la carpeta pom.xml. 
![Gestor de dependencias](/Imagenes/dependencias.png){.lightbox}

Puede faltar la carpeta target
![Gestor de dependencias](/Imagenes/faltacarpetatarget.png){.lightbox}
Mirar como agregar la carpeta target (video Albert de la clase de hoy, minuto 25 aprox) <https://cifojava2024screenrecordings.s3.eu-central-1.amazonaws.com/CifjoJava-2024-03-12-1.mp4>


# RequestMapping en controller
![Gráfico Como funciona request mapping](/Imagenes/RequestMappingnController.jpeg){.lightbox}

# Modelo Vista Controlador en SpringBoot - detalles de hierramientas
 ![Gráfico Como funciona request mapping](/Imagenes/FrontAndBack.jpeg){.lightbox}


**SSR** Server-side rendering

**TH** Thymeleaf <https://www.thymeleaf.org/>

**@Service** las funcionalidades que son "core" se ponen en service

**@Manager** las funcionalidades que son más generales se ponen en manager. 