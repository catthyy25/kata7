# Kata 7

## Objetivo de la entrega
El objetivo de esta entrega es practicar **DevOps con GitHub Actions**: automatizar la integración continua y la entrega continua de un proyecto Java. Cada vez que se sube código a GitHub, se ejecutan los tests automáticamente y 
al subir un tag de versión, se empaquetan los JAR y se publican en una *release*.
Para ello se reutiliza el proyecto de la Kata 5 (un servicio que calcula la serie de Fibonacci y un cliente que lo consume).

## Cómo compilar y ejecutar
El proyecto se gestiona con Maven. Para comprobar que todo funciona, basta con abrirlo en IntelliJ IDEA, dejar que Maven descargue las dependencias y ejecutar los tests:

Con el resultado esperado, de tener todos los tests de los dos módulos en verde.

## Dependencias y versiones de JDK
- Gestor de dependencias: Maven.
- JDK: 26.
- Librerías:
  - Javalin 7.2.4 (`io.javalin:javalin`): framework que proporciona el servidor del servicio.
  - Gson 2.14.0 (`com.google.code.gson:gson`): librería para serializar a JSON.
  - JUnit Jupiter 5.11.4 (`org.junit.jupiter:junit-jupiter`): tests (solo en el ámbito `test`).
- Plugins de Maven:
  - maven-compiler-plugin 3.14.1 y maven-surefire-plugin 3.5.4 (compilar y ejecutar los tests).
  - maven-shade-plugin 3.5.0 (JAR ejecutable con dependencias del servicio).
  - maven-jar-plugin 3.4.2 (JAR ejecutable del cliente).

## Estructura de la entrega y clases principales
```
kata7/
├── pom.xml                                   
├── .gitignore
├── README.md
├── .github/
│   └── workflows/
│       └── tests-and-release.yaml            # Workflow de GitHub Actions: test y release
└── applications/
    ├── fibonacci-service/
    │   ├── pom.xml
    │   └── src/
    │       ├── main/java/kata7/
    │       │   ├── Fibonacci.java            # Calcula la serie de Fibonacci
    │       │   ├── Main.java                 # Arranca el servicio con los argumentos
    │       │   └── Webservice.java           # Servidor Javalin (/, /health) y registro en Consul
    │       └── test/java/kata7/
    │           ├── FibonacciTest.java        # Tests del cálculo
    │           └── WebserviceTest.java       # Tests del servidor, /health, Consul y errores 400
    └── fibonacci-client/
        ├── pom.xml
        └── src/
            ├── main/java/kata7/
            │   ├── FibonacciClient.java      # Construye la petición y muestra la respuesta
            │   └── Main.java                 # Bucle que pide series aleatorias
            └── test/java/kata7/
                └── FibonacciClientTest.java  # Tests del cliente
```

## Descripción del workflow
El fichero `.github/workflows/tests-and-release.yaml` define dos jobs:

- **Cuándo se ejecuta**: en cada push a las ramas indicadas en `branches` (`master` y la rama de la repetición correspondiente) y cuando se sube un tag que empieza por `v` (por ejemplo `v1.0.0`).
- **Job `test`**: se ejecuta siempre.
- **Job `release`**: solo se ejecuta cuando se sube un tag nuevo y después de que `test` termine bien.
- **Permisos**: por defecto el workflow solo puede leer el repositorio (`contents: read`). El job `release` pide además `contents: write` para poder crear la release.

## Flujo de Git usado
El flujo de trabajo seguido en el repositorio incluye:

1. Creación del proyecto y configuración inicial (`pom.xml` y `.gitignore`).
2. Desarrollo de la kata paso a paso mediante commits.
3. Push de los commits al repositorio remoto en GitHub y comprobación del workflow en la pestaña Actions.
4. Creación de un tag de versión sobre el último commit y push del tag (con la opción *Push tags* de IntelliJ) para lanzar la release.

Commits principales (rama master):
- Project created
- Fibonacci modules created
- Fibonacci modules finished
- Workflow created

Ramas del repositorio:
- `master`: versión final evaluable de la kata (rama por defecto).
- `repetition1`, `repetition2`: repeticiones de la kata.
- `develop`: rama de desarrollo, mergeada con `master` (tercera repetición).

Tags y releases: `v1.0.0`, `v1.0.1` y `v1.0.2`, una por repetición, cada una con `fibonacci-client-1.0.jar` y `fibonacci-service-1.0.jar`.

## Repetición de la kata
La kata se repitió 3 veces manteniendo la misma estructura general (proyecto multimódulo, tests y workflow con los jobs `test` y `release`), cada una en su propia rama y con su propio tag.

## Cómo clonar y comprobar que compila
1. Abrir IntelliJ IDEA.
2. En la pantalla de inicio, seleccionar **Clone Repository**.
3. Pegar la URL del repositorio ([https://github.com/catthyy25/kata7]) y cambiar la carpeta de destino.
4. Esperar a que Maven descargue las dependencias y comprobar que todo salga en verde.

## Evidencias de verificación y pruebas
- Se comprobó que el proyecto compila y que los tests de los dos módulos pasan con `mvn test` o haciendo clic en `Run tests`.
- Se verificó en la pestaña **Actions** de GitHub que, en cada push a una rama, el job `test` termina en verde y el job `release` aparece como omitido (*skipped*), porque no hay tag.
- Se detectó y corrigió un fallo del workflow: el `pom.xml` compilaba con Java 26 y el workflow instalaba Java 25 (`release version 26 not supported`). Tras alinear la versión en los dos sitios, el job `test` pasó en verde.
- Se subió el tag `v1.0.0` y se comprobó que se ejecutaban `test` y después `release`, y que la release aparecía en GitHub con los dos JAR como *assets*.
- Se repitió el proceso con un tag nuevo en cada repetición (`v1.0.1`, `v1.0.2`).

## Atajos de teclado utilizados
| Atajo | Uso |
|---|---|
| Alt + Enter | Acciones rápidas del IDE: importar clases, crear métodos o clases. |
| Alt + Ins | Crear un nuevo package, clase o archivo. |
| Control + K | Abrir la ventana de commit para escribir el mensaje. |
| Control + Enter | Hacer un commit. |

## Información extra
**Creado por:** Cathaysa María Moreno Cabrera. 
